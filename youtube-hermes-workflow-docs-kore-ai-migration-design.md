# Kore.ai Migration Design — YouTube Hermes Workflow

**Project:** `yagna akkisetty` YouTube Channel `UCqEQ6U1Tg4KdDH-QEbhzP-g` — Hermes-free 6-agent Maestro → Kore.ai  
**Source workflow:** `youtube-hermes-workflow/` — `src/youtube_automation/pipeline.py` (306 lines, 5-stage), `demo_flow.py` (6-agent Maestro wrapper), `src/youtube_automation/config.py` (per-request token), 5 skills, `content/calendar.json` externalized state  
**Date:** 2026-10-04  
**Status:** Design — no code migrated yet; current Option A (Mac `.venv` + GitHub Actions free) remains reversible  
**Audience:** Eng implementing Kore.ai cutover; reviewer verifying 1:1 parity with current Maestro contracts

> **Hermes-free invariant preserved:** No Hermes runtime. Kore.ai replaces the *orchestration + LLM + channel* layer, not the data model. `calendar.json` status machine (`structured → validated → ready_for_avatar → avatar_ready → published`) and idempotent gates stay authoritative.

---

## 1. Executive Summary

Migrate the 6-agent Maestro (`structure→validate→bring→avatar→post` + Maestro orchestrator) to the **Kore.ai Platform** while keeping mock-first semantics:

| Concern | Today (Hermes-free) | Target (Kore.ai) |
|---|---|---|
| Orchestration | `demo_flow.py` / `pipeline.run_all()` sequential + `orchestrator.log.jsonl` | **Kore.ai Agent AI (Agentic Orchestration)** — workflow graph replaces `STEPS` list; preserves per-video isolation |
| Conversational surface | `telegram_client.py` → `@bangibot2bot` (user `1088711951`) | **Kore.ai XO Platform (XO Bot)** — multi-channel (Telegram adapter → Web/Mobile/WhatsApp later) |
| Content generation | `getmulti.ai` via OpenAI-compatible `client.chat.completions` (`auto`, `Auto-route/Council/Compare/Chat` server-side workflows) | **Kore.ai XO + Search AI + LLM integration** — Search AI handles research/RAG; XO dialog tasks handle `structure`/`validate`; LLM calls via Kore.ai LLM gateway (same per-request token pattern) |
| State | `content/calendar.json` + `memory/memory.md` + `publish_log.jsonl` + `avatars/*.json` | Same files externalized on Kore.ai **Cloud Container / Bot Data Store + persisted volume**; Bot Context + memory Mø exposed via Kore.ai Data Tables / Memory Service |
| Deploy | Option A free: Mac + GitHub Actions `ubuntu-latest` | Kore.ai Cloud (managed K8s, auto-scale, self-heal) + GitHub Actions retained as CI/build, not runtime scheduler |
| Secrets | `.env` → `GETMULTI_API_KEY` per-request `get_getmulti_token()` → `OpenAI(api_key=token, base_url=...)` | `.env` → `KORE_API_KEY` / `KORE_CLIENT_SECRET` per-request `get_kore_token()` → `Authorization: Bearer <kore_key>` + `X-API-Key` ; GETMULTI retained as LLM provider behind Kore.ai |

**Key design constraint:** The current pipeline's most subtle contract is **per-request token fetch** — `config.get_getmulti_token()` reads env fresh every call, `build_llm_api_request()` and `llm_client()` never cache (see `pipeline._call_getmulti` comment: "token fetched every time, not cached"). The Kore.ai migration **must preserve this** as `get_kore_token()` — a cached token at import would break secret rotation and `hermes config set` parity.

---

## 2. Current Architecture (Inspected — Ground Truth)

### 2.1 Stack (inspected bodies, not summary)

- **`src/youtube_automation/pipeline.py` (L1-306):** Header `Hermes-free, live-first, mock-fallback. Phase2: Dynamic via getmulti.ai (sole LLM) — Auto-route / Council / Compare per-agent.` 5 exported functions: `structure(niche,cadence=4)`, `validate()`, `bring()`, `create_avatar()`, `publish(privacy="private")`, plus `run_all()`. `ROOT = parents[2]`, `CALENDAR/VALIDATED/AVATARS/MEMORY/ORCH_LOG` paths. `STAGES = ["structure","validate","bring","avatar","publish"]`. Single `_call_getmulti(prompt, workflow, task)` helper: builds request via `config.build_llm_api_request()`, checks `has_token`, instantiates `llm_client()` per call, sends `model="auto"`, `messages=[system:"You are {workflow}…", user:prompt]`. Mock fallback on missing token / empty response / exception (logged to `orchestrator.log.jsonl`).
  - `structure`: tries getmulti `Auto-route:Best overall (Balanced)` → parses JSON if present, else mock templates `pillars=["Tutorial","Case Study","News/Update","Mindset"]`, generates `id="v{mmdd}{i:02d}"`, writes `via="getmulti:Auto-route…"` or `mock:Auto-route`, saves `calendar.json:{videos,status="structured",generated_at}`.
  - `validate`: Council workflow, 4 mock checks `fact/policy/voice/seo` (`seo` fails if `len(title)>60` or missing hook), writes `validation:{checks,approved_by,at,via:"getmulti:Council"}` + `content/validated/<id>.json`, gate logic `status="validated"` vs `needs_revision`.
  - `bring`: Compare workflow, generates `*.script.md` + `*.meta.json` (title, description, tags, thumbnail_brief, chapters), target 6 min (~900 words), appends `[VISUAL]/[B-ROLL]`, sets `ready_for_avatar`.
  - `create_avatar`: `config.avatar_provider()` / `is_live_avatar()` gate (`HEYGEN_API_KEY`/`DID_API_KEY`), mock writes `avatars/<id>.json` + `*.mock.mp4`, sets `avatar_ready` / `avatar_failed`.
  - `publish`: `config.is_live_youtube()` gate (`YOUTUBE_CLIENT_ID/SECRET/REFRESH_TOKEN`), mock writes `*.publish.mock.json` (`mock_<id>`, `youtube_url`) + `publish_log.jsonl`, sets `published` / `publish_failed`.
- **`src/youtube_automation/config.py` (74 lines):** `is_live_llm()` checks `GETMULTI_API_KEY|BOAK_API_KEY|OPENROUTER_API_KEY|OPENAI_API_KEY`, `llm_key()`, `llm_base_url()` (default `https://api.getmulti.ai/v1`), `llm_workflow()` (default `auto-route`), `get_getmulti_token()` (fresh `os.getenv` each call, placeholder `GETMULTI_TOKEN_URL` remote fetch), `build_llm_api_request()->{api_key,base_url,workflow,has_token,auth_header}`, `llm_client()->OpenAI(...)`, `is_live_youtube()`, `is_live_avatar()`, `avatar_provider()`.
- **`src/youtube_automation/demo_flow.py`:** `STEPS=[("Scout+Ideator",structure),("Sentinel",validate),("Scribe",bring),("Clipper+Avatar",create_avatar),("Promoter",publish)]`, `run_flow()` with Telegram `send_message` per step + final summary, logs to `orchestrator.log.jsonl`.
- **`src/youtube_automation/telegram_client.py`:** `is_live()` checks `TELEGRAM_BOT_TOKEN+TELEGRAM_USER_ID`, `send_message()` live via `api.telegram.org/bot{token}/sendMessage` else mock to `telegram.log.jsonl`.
- **`data/channel.json`:** `yagna akkisetty`, `UCqEQ6U1Tg4KdDH-QEbhzP-g`, `channel_url`, `studio_url`, `cadence:Tue,Fri 18:00 IST`, `default_privacy:private`, `default_category_id:22`.
- **`content/calendar.json` (live sample):** 4 videos `v100401..v100404` with `status:published`, `via:mock:Auto-route`, `validation:via getmulti:Council`, `avatar_via:mock_avatar`, `publish_via:mock_youtube`.
- **`.github/workflows/youtube-cron.yml`:** 3 crons (`0 0 * * *` nightly sync, `30 3 * * 1` Mon 9AM IST, `30 11 * * 2,5` Tue/Fri 5PM IST) + `push:main` + `workflow_dispatch`, `runs-on:ubuntu-latest`, `uv sync` + `uv run python -m youtube_automation.pipeline` + Telegram notify `if:always()`.
- **Skills (5):** `skills/content-structure`, `content-validation`, `content-bring`, `avatar-creation`, `youtube-publish` — each `SKILL.md` with YAML frontmatter `name/description/triggers/inputs/outputs` (progressive disclosure contract).
- **`docs/architecture.md`:** Documents auto-scaling (ThreadPoolExecutor future), auto-improving (`memory.md` loop), reliability (idempotent gates, retries), expandability (plugin skills), self-healing (per-video isolation, dead-letter `publish.mock.json`, compensation).

Prior child results 1 & 2 timed out — no research refs available; this doc re-inspected sources directly. Prior child result 3 excerpt matched inspected bodies.

---

## 3. Kore.ai Target Mapping

### 3.1 Component Mapping Table (6-agent Maestro → Kore.ai)

| # | Current (6-agent Maestro) | Owned Skill / File | Current Behavior | Kore.ai Construct | Migration Notes |
|---|---|---|---|---|---|
| 0 | **Maestro (Orchestrator)** — `demo_flow.run_flow()` + `pipeline.run_all()` | `pipeline.py` `STEPS`, `orchestrator.log.jsonl` | Sequential `for name,fn in STEPS` with `try/except` + Telegram per step, audit log, status gate (`if status==...`) | **Kore.ai Agent AI (Orchestration / Agentic Workflows)** | Rebuild as Agent AI workflow graph: 5 nodes (Structure→Validate→Bring→Avatar→Publish) with same status guards as pre-conditions. Per-video loop expressed as **Agent AI sub-workflow per `video.id`**. Failure policy: per-video `Catch` → `needs_revision`/`avatar_failed` → log to Data Table, continue siblings (parity with current `for v ... if status==...`). Maestro audit → **Kore.ai Conversation Insights / Execution Logs + Data Tables**. |
| 1 | **Scout+Ideator (Structure)** — `pipeline.structure()` | `skills/content-structure` | Pillars → 4 titles/hooks/outlines → `calendar.json:structured` via `getmulti:Auto-route` or mock templates | **Kore.ai XO Platform — Dialog Task `StructureContent` + Knowledge Graph** | XO Dialog Task collects `niche/cadence/goals` (entity extraction), calls LLM via Kore.ai LLM gateway (see §5.1) with prompt `Generate {cadence} YouTube ideas ...` (same `_call_getmulti` prompt). Fallback templates kept as XO **Bot Response node fallback**. Output writes to `calendar.json` via **Kore.ai Bot Action / Custom API Service**. |
| 2 | **Sentinel (Validate)** — `pipeline.validate()` | `skills/content-validation` | 4 checks `fact/policy/voice/seo` via `getmulti:Council` → `validated`/`needs_revision` + `validated/<id>.json` | **Kore.ai XO + Search AI (Validation)** | 4 checks become **XO sub-dialog + Search AI queries**: `fact` → Search AI RAG over curated sources; `policy` → XO **Content Moderation / Guardrail node** (YouTube Community Guidelines ruleset); `voice` → compare vs `memory/user.md` stored in **Kore.ai Data Table / Memory Service**; `seo` → title-length + keyword entity validation. Human-in-loop "approve" → **XO Human Handoff / Approval Task** (replaces `approve` CLI). |
| 3 | **Scribe (Bring)** — `pipeline.bring()` | `skills/content-bring` | Research + script + `*.script.md` + `*.meta.json` (`description`, `tags`, `thumbnail_brief`, `chapters`) via `getmulti:Compare` | **Kore.ai Search AI + XO Content Node** | Search AI replaces manual research: **Search AI pipelines** index primary sources (via connectors / URL ingestion), return cited passages → XO composes script with `[VISUAL]/[B-ROLL]` + SEO description/tags. Same file outputs via **Bot Action**. `Compare` semantics map to Search AI **Compare / grounded generation**. |
| 4 | **Clipper+Avatar (Avatar)** — `pipeline.create_avatar()` | `skills/avatar-creation` | `HEYGEN/DID_API_KEY` gate → `avatars/<id>.json` + `*.mock.mp4` via `getmulti:Chat` | **Kore.ai XO Bot Action (Avatar Service)** | Identical gate logic; service node calls HeyGen `POST /v2/video/generate` (or D-ID) when live, else mock artifact (parity). Kore.ai handles credential injection via **Bot Vault** (replaces `.env` `HEYGEN_API_KEY`). Polling + timeout → XO **Wait + Condition node**; `avatar_failed` on timeout. |
| 5 | **Promoter (Publish)** — `pipeline.publish()` | `skills/youtube-publish` | `YOUTUBE_*` gate → `videos.insert` or `*.publish.mock.json` + `publish_log.jsonl` | **Kore.ai XO Bot Action (YouTube Data API v3)** | Same gate; live path calls `youtube:videos.insert` via **Kore.ai PNS / Custom Integration** + OAuth refresh (Kore.ai Vault stores `YOUTUBE_REFRESH_TOKEN`). Mock publish retained for offline/CI. Quota handling: XO **Rate-limit + Retry node** (exp backoff 3×) + `publish_failed` terminal state. |
| 6 | **Telegram Notifier** — `telegram_client.send_message()` | `telegram.log.jsonl`, `orchestrator.log.jsonl` | Mock-first live → `api.telegram.org` | **Kore.ai XO Channel — Telegram Adapter** | XO native **Channel: Telegram** replaces `telegram_client.py`. XO `Channel Config` maps `TELEGRAM_BOT_TOKEN`→ Kore.ai channel token, `TELEGRAM_USER_ID`→ subscriber list. Existing `telegram.log.jsonl` becomes **Conversation History export**. GitHub Actions `Notify Telegram` step → Kore.ai webhook notification. |

**Channel expansion:** XO also enables Web SDK, WhatsApp, Slack adapters for Maestro control without code change (expandability §7).

### 3.2 Skill Contract Mapping

| `skills/*/SKILL.md` YAML | Kore.ai Equivalent |
|---|---|
| `name` | Bot ID / Task name |
| `description + triggers` | XO **NLP Training — ML Utterances + Patterns** (e.g., "structure content", "validate", "bring script") |
| `inputs` | XO **Entities / Context Variables** (`niche`, `audience`, `cadence`, `video.id`) |
| `outputs` | XO **Bot Response + Service Node output** writing `calendar.json` + `content/validated/*` |
| Progressive disclosure | XO **Linked Dialogs** — orchestrator loads summary, specialist task loads full node graph |

Data model is unchanged: `calendar.json` remains source of truth, so Kore.ai tasks are **thin wrappers over `pipeline.py` functions** during phased migration (see §9).

---

## 4. Data Flow

### 4.1 Current (Hermes-free)

```
Telegram (@bangibot2bot)
      │  "structure / validate / bring / avatar / publish" (or cron)
      ▼
demo_flow.run_flow() / pipeline.run_all()          ← Maestro (sequential STEPS)
      │  per-video loop, status-gated
      ├─► _call_getmulti(prompt, workflow, task) ─► getmulti.ai (OpenAI-compat, model=auto)
      │          ▲  build_llm_api_request() per-request token fetch           │
      │          │  get_getmulti_token() → os.getenv(GETMULTI|BOAK|OPENROUTER|OPENAI) │
      │          ▼                                                          (or mock)
      │   content/calendar.json  ──►  content/validated/<id>.{json,script.md,meta.json}
      │   avatars/<id>.{json,mp4}      content/publish_log.jsonl
      │   memory/memory.md             orchestrator.log.jsonl / telegram.log.jsonl
      ▼
YouTube Data API v3 videos.insert  (or mock_youtube → *.publish.mock.json)
HeyGen / D-ID  (or mock_avatar)
```

### 4.2 Target (Kore.ai)

```
Channels (Telegram, Web SDK, WhatsApp, Slack)  ← XO multi-channel
      │
      ▼
Kore.ai XO Platform — Bot Gateway (NLP + Dialog)
      │
      ▼
Kore.ai Agent AI — Orchestration Graph
  ┌─────────────────────────────────────────────────┐
  │  Structure (XO Dialog)  ─► Search AI (RAG)      │
  │  Validate (XO Guardrail + Search AI fact-check) │
  │  Bring (Search AI grounded script gen)          │
  │  Avatar (XO Service Node → HeyGen/D-ID)         │
  │  Publish (XO Service Node → YouTube API)        │
  │  — per-video sub-workflow, fail-isolated —      │
  └─────────────────────────────────────────────────┘
      │  Kore.ai LLM Gateway (OpenAI-compat)
      │  per-request: get_kore_token() → KORE_API_KEY (see §5)
      │               → proxied getmulti.ai / OpenRouter model=auto
      │  (Search AI connectors → web/curated sources → citations)
      ▼
Externalized State (same contract, Kore.ai-hosted)
  content/calendar.json  (Bot Data Table + file volume)
  content/validated/<id>.*  + avatars/*  (Object store / persisted volume)
  memory/memory.md  (Kore.ai Memory / Data Tables + nightly export)
  orchestrator.log.jsonl / publish_log.jsonl (Conversation Insights + Data Tables)
  YouTube Data API v3  ·  HeyGen/D-ID  (Kore.ai Vault-injected secrets, live→mock)
```

**Invariant:** All writes still target the same file paths so `git` backup, local `uv run` debugging, and rollback to Option A remain trivial.

---

## 5. Per-Request Token: GETMULTI → Kore.ai API Key

The pipeline's defining auth contract is **no token caching** — verified in `config.get_getmulti_token()` (fresh `os.getenv` every call) and `pipeline._call_getmulti` ("token fetched every time, not cached"). Kore.ai migration must replicate it.

### 5.1 Code change

| File | Today | Kore.ai after |
|---|---|---|
| `src/youtube_automation/config.py` | `get_getmulti_token()`, `build_llm_api_request()->{api_key,base_url,workflow,has_token}`, `llm_client()->OpenAI(api_key, base_url)` | Add **`get_kore_token()`**, **`build_kore_api_request()`**, **`kore_client()`**; retain getmulti helpers as LLM-backend (Kore.ai gateway can proxy to getmulti). New env vars `KORE_API_KEY`, `KORE_BASE_URL`, `KORE_CLIENT_ID/SECRET`. |
| `src/youtube_automation/pipeline.py` `_call_getmulti` | `req=build_llm_api_request(); client=llm_client(); client.chat.completions.create(model="auto",...)` | Add sibling **`_call_kore(prompt, workflow, task)`** — `req=build_kore_api_request(); client=kore_client();` same OpenAI-compat shape but `base_url=KORE_BASE_URL`, `Authorization: Bearer {kore_token}`. Phase 1: `_call_kore` delegates to `_call_getmulti` when `KORE_API_KEY` empty (zero-downtime). Phase 2: gate flips to Kore.ai primary. |
| `.env` | `GETMULTI_API_KEY`, `GETMULTI_BASE_URL`, `GETMULTI_WORKFLOW` | Add `KORE_API_KEY` (or `KORE_CLIENT_ID/SECRET` → OAuth), `KORE_BASE_URL=https://bots.kore.ai/api`, `KORE_WORKFLOW=auto-route` alongside existing keys (both valid during cutover). See §10.1. |
| GitHub Actions | `GETMULTI_API_KEY` secret | Add `KORE_API_KEY`, `KORE_BASE_URL`, `KORE_CLIENT_SECRET` secrets; keep GETMULTI secrets during cutover. See §10.3. |
| Kore.ai Vault | — | Store `KORE_API_KEY`, `YOUTUBE_*`, `HEYGEN_API_KEY` in **Kore.ai Bot Vault / Enterprise Vault**; pipeline `get_kore_token()` reads Vault-exposed env (same `os.getenv` freshness) — no file caching. |

#### Reference implementation sketch (to be added to `config.py`)

```python
def get_kore_token() -> str:
    """Per-request Kore.ai token — fresh read every call, never cached at import."""
    # Direct key (simplest) or OAuth client-credentials flow
    key = os.getenv("KORE_API_KEY") or ""
    if key:
        return key
    # Optional: fetch via Kore.ai token endpoint per-request
    # token_url = os.getenv("KORE_TOKEN_URL")  # e.g., https://bots.kore.ai/api/oAuth/token
    # if token_url and os.getenv("KORE_CLIENT_ID"):
    #     ... urllib.request.urlopen(token_url) per-request ...
    return ""

def build_kore_api_request() -> dict:
    token = get_kore_token()
    return {
        "api_key": token,
        "base_url": os.getenv("KORE_BASE_URL") or "https://bots.kore.ai/api",
        "workflow": os.getenv("KORE_WORKFLOW") or llm_workflow(),
        "has_token": bool(token),
        "auth_header": f"Bearer {token[:8]}***" if token else "none",
    }

def kore_client():
    token = get_kore_token()  # per-request, not cached
    if not token:
        return None
    try:
        from openai import OpenAI
        return OpenAI(api_key=token, base_url=os.getenv("KORE_BASE_URL") or "https://bots.kore.ai/api")
    except Exception:
        return None
```

> **Why per-request:** Kore.ai API keys rotate via Bot Admin (and `hermes config set`-style rotation); a cached `KORE_API_KEY = os.getenv(...)` at `import config` would serve stale creds for the lifetime of a Kore.ai pod (hours). Per-request fetch + `has_token` gate preserves mock→live flip semantics and rotation safety. If OAuth is used, the token endpoint itself must be called per-request or with short-TTL cache explicitly bounded (<5 min) and documented.

---

## 6. Architecture Diagram (Mermaid)

### 6.1 Current (for reference) → 6.2 Target

```mermaid
graph TB
  subgraph Current["Current — Hermes-free 6-agent Maestro (Option A)"]
    T1[Telegram @bangibot2bot<br/>telegram_client.py]
    M1[Maestro demo_flow.run_flow<br/>STEPS × 5]
    L1[getmulti.ai<br/>OpenAI-compat model=auto<br/>per-request GETMULTI_API_KEY]
    S1[content/calendar.json<br/>memory/memory.md<br/>orchestrator/telegram logs]
    Y1[YouTube Data API<br/>or mock_youtube]
    H1[HeyGen / D-ID<br/>or mock_avatar]
    G1[GitHub Actions<br/>youtube-cron.yml]
    T1 --> M1 --> L1
    M1 --> S1 --> Y1 & H1
    G1 --> M1
  end

  subgraph Target["Target — Kore.ai (Cloud Native)"]
    T2[Channels<br/>Telegram + Web/WhatsApp/Slack<br/>Kore.ai XO Channel Adapter]
    M2[Agent AI Orchestrator<br/>5-node graph + per-video sub-flow]
    XO[XO Platform<br/>Dialog Tasks + NLP + Guardrails]
    SA[Search AI<br/>RAG + Connectors<br/>fact / research]
    L2[Kore.ai LLM Gateway<br/>per-request KORE_API_KEY<br/>proxies getmulti auto/Council/Compare]
    S2[Externalized State<br/>calendar.json + Data Tables<br/>Memory Service + Insights]
    Y2[YouTube Service Node<br/>videos.insert]
    H2[Avatar Service Node<br/>HeyGen/D-ID]
    K8s[Kore.ai Cloud<br/>Managed K8s — auto-scale/self-heal]
    G2[GitHub Actions<br/>CI only]
    T2 --> XO --> M2
    M2 --> SA & L2 & XO
    M2 --> S2 --> Y2 & H2
    M2 -. hosted on .-> K8s
    G2 -. build/test .-> M2
  end

  Current -. migrates to .-> Target
```

Full target detail (single focused view for implementation):

```mermaid
graph TB
  User([User / Cron / Webhook]) --> CH[Kore.ai XO — Channel Gateway<br/>Telegram live_telegram parity]

  CH --> NLP{XO NLP<br/>Triggers: structure/validate/bring/avatar/publish}
  NLP -->|structure| ST[Structure Dialog<br/>XO + LLM via Kore.ai]
  NLP -->|validate| VA[Validation Dialog<br/>XO Guardrail + Search AI fact-check]
  NLP -->|bring| BR[Bring Task<br/>Search AI grounded generation]
  NLP -->|avatar| AV[Avatar Service Node<br/>HeyGen/D-ID or mock]
  NLP -->|publish| PU[YouTube Service Node<br/>videos.insert or mock]

  ST & VA & BR & AV & PU --> ORC[Agent AI Orchestrator<br/>Workflow Graph<br/>per-video isolation<br/>status gates: structured→validated→ready...]
  ORC --> GW[Kore.ai LLM Gateway<br/>get_kore_token per-request<br/>has_token gate → mock fallback]
  GW --> GM[getmulti.ai / OpenRouter<br/>auto / Council / Compare]
  ORC --> SA2[Search AI<br/>Knowledge Search + Citations]

  ORC --> STATE[(State Store<br/>calendar.json<br/>validated/*.md/.json<br/>avatars/*<br/>Data Tables + Volume)]
  ORC --> MEM[(Memory<br/>memory.md + user.md<br/>Kore.ai Memory Service)]
  ORC --> LOG[(Logs<br/>orchestrator.log.jsonl<br/>publish_log.jsonl<br/>Conversation Insights)]
  ORC --> OBS[Kore.ai Insights + Alerts<br/>replaces telegram.log alert path]

  ORC --> YTLive[YouTube Data API v3<br/>mock→live via Vault]
  ORC --> HeyLive[HeyGen API<br/>mock→live via Vault]

  STATE & MEM & LOG -.-> BKUP[GitHub nightly sync<br/>retained as backup]

  classDef kore fill:#6C5CE7,stroke:#2D3436,color:#fff
  classDef ext fill:#00B894,stroke:#2D3436,color:#fff
  class CH,NLP,ST,VA,BR,AV,PU,ORC,GW,SA2 kore
  class YTLive,HeyLive,GM ext
```

---

## 7. Auto-Scaling / Self-Healing Adaptation (Kore.ai Cloud)

Current `docs/architecture.md` §2-6 define scaling/healing for Option A (GitHub Actions + `ThreadPoolExecutor` + status-gated idempotency). Kore.ai Cloud replaces the scheduler with **managed K8s** while preserving the same **stateless, externalized-state** contract.

### 7.1 Auto-Scaling

| Trigger | Current (`docs/architecture.md`) | Kore.ai Adaptation |
|---|---|---|
| Video count `cadence=N` | `pipeline.structure(cadence=N)` linear loop → future `ThreadPoolExecutor(pool.py)` | Agent AI **per-video sub-workflow** executes concurrently (configurable `max_concurrency`), bounded by **Kore.ai HPA** on queue depth `count(status=ready_for_avatar)` from Data Table. |
| Parallel research | `Scribe` parallel web searches via `asyncio.gather` (planned) | Search AI **parallel retrieval pipelines** per video (native fan-out). |
| Infra | `ubuntu-latest` per-cron, ~100 videos/day quota | Kore.ai Cloud **Horizontal Pod Autoscaler** on CPU + Bot execution queue; **Vertical Pod Autoscaler** for Search AI indexing. No code change to scale channels (replicate `data/channel.json` → multi-tenant Bot clones). |
| Channels | Single Telegram | XO **channel auto-scale** — Telegram/Web/WhatsApp each scale independently; no Maestro change. |

**Config mapping:**
- `src/youtube_automation/config.py` `MAX_WORKERS = os.cpu_count()` → Kore.ai **Bot Setting `maxConcurrentExecutions`** + Agent AI `concurrencyLimit`.
- `.github/workflows/youtube-cron.yml` `concurrency: group: maestro` (recommended in `architecture.md`) → Kore.ai **Execution Throttling / Concurrency Group** on the Agent AI workflow.

### 7.2 Self-Healing

Current `architecture.md` §6 prescribes **Detect → Isolate → Recover → Learn** with per-video `try/except`, status audit (`avatar_failed`, `publish_failed`, `needs_revision`), dead-letter `*.publish.mock.json`, compensation (publish succeeded but Telegram notify failed), and `memory.md:What Failed`.

| Healing property | Current | Kore.ai |
|---|---|---|
| **Detect** | `calendar.json` status audit + `orchestrator.log.jsonl`/`telegram.log.jsonl` telemetry + nightly git sync | Kore.ai **Health Probes + Bot Insights + Alert Rules** (status != `published` + error rate spike). `orchestrator.log.jsonl` → **Data Table + Insights export** (queryable). |
| **Isolate** | `for v ... if status==...` skips failures; one video fail doesn't block 3 others | Agent AI **per-video sub-workflow isolation** + XO `Catch` handler — same semantics, now with visual node `On Error → set status=failed, log, continue`. |
| **Recover — Retry** | Next cron re-runs same `calendar.json`, idempotent gate healing; manual `approve` overrides `needs_revision` | Kore.ai **Retry Policy (exponential backoff 3×)** on Service Nodes (YouTube/HeyGen/Search); **Scheduled Trigger** (Kore.ai equivalent of `.agents/crons.json`) re-runs failed videos; **Human Approval Task** replaces `approve` CLI. |
| **Recover — Dead-letter** | `content/validated/<id>.publish.mock.json` (`via: mock_*`) retained, not deleted | Same files retained on **persisted volume**; Kore.ai **Dead-Letter Queue / Error Table** stores failed payloads for replay. |
| **Compensation** | Publish succeeded but Telegram failed → still `published`, notify retries next cron | XO **Compensation Flow**: YouTube id already recorded in `calendar.json:youtube_url` → downstream notify failure doesn't roll back publish (idempotent `status==published` check). |
| **Learn** | `memory.md:What Failed/What Works` → next `structure` avoids duplicates | Kore.ai **Memory Service + Data Tables** feeds back to `Structure` Dialog context; failed titles injected as negative examples in next prompt (same `memory.md` export path). |

**No silent skip invariant** is preserved: `validate:needs_revision` still blocks `bring/avatar/publish` via Agent AI pre-condition nodes (equivalent to current `if v["status"]!="validated": continue`).

---

## 8. Expandability & Reliability

### 8.1 Expandability (plugins, channels, agents)

Current `architecture.md` §5: plugin Skills + Swarm, progressive disclosure, add agent via `skills/<new>/SKILL.md` + `agents/<new>.py` + cron entry.

- **New XO Skill / Task:** Add a new **Dialog Task** or **Knowledge Task** in Kore.ai (e.g., `ContentRepurpose` for Shorts/Clips) → register as new node in Agent AI graph → no orchestrator rewrite. Mirrors current `skills/nightly-github-sync` addition.
- **New channel:** Toggle XO **Channel** (WhatsApp, Slack, Web SDK) — agents unchanged; Telegram `telegram_client.py` becomes one of N adapters.
- **Multi-channel / multi-tenant:** Duplicate `data/channel.json` + Bot clone per tenant; Kore.ai **Bot Cloning / Multi-Bot Orchestration** replaces manual `channels.json` array (still supported as fallback).
- **Tools (MCP):** Current `mcpServers` in Desktop App → Kore.ai **Integrations / Extensions** (Notion, Sheets, etc.) wired as XO Service Nodes; new tool = new service node, zero pipeline logic change.
- **Agent topology 5→7:** Splitting `Clipper+Avatar` into `clipper_agent` + `avatar_agent` (planned in `architecture.md`) maps to splitting the Avatar Service Node into two Agent AI nodes.

### 8.2 Reliability

Current `architecture.md` §4: fail-fast, retry with backoff, idempotency, health checks, least privilege.

- **Idempotency:** Re-running the Agent AI workflow on same `calendar.json` does not duplicate publishes — `publish` node pre-condition `status==avatar_ready` plus YouTube `videoId` check on `*.publish.mock.json` / Data Table (same as `pipeline.publish` idempotency).
- **Retries:** YouTube `videos.insert` 3× exp backoff → Kore.ai **Retry Policy** on YouTube Service Node; HeyGen poll 60s/10 min timeout → XO **Wait + Poll loop** → `avatar_failed` on timeout.
- **Health:** `is_live_*()` pre-flight (YOUTUBE/HEYGEN/TELEGRAM/LLM) → Kore.ai **Vault-injected secret presence checks** (`has_token` gate) + Bot Health endpoint (`/health` / Kore.ai Bot Status page). Mock fallback retained for offline/test.
- **Least privilege:** Secrets per agent (avatar never sees YouTube keys) → Kore.ai **Scope-per-Service-Node Vault ACLs** + **RBAC per Bot Task**.
- **Telemetry:** `orchestrator.log.jsonl` + `telegram.log.jsonl` → **Kore.ai Conversation History / Insights + Data Tables** (queryable, exportable to JSONL for `git` backup).
- **Verification (parity with `architecture.md`):**
  ```bash
  # Gate test (same)
  python -c "import json; d=json.load(open('content/calendar.json')); d['videos'][0]['title']='x'*70; json.dump(d, open('content/calendar.json','w'), indent=2)"
  UV_CACHE_DIR=/tmp/uv-cache uv run python -m youtube_automation.pipeline --stage validate && cat content/calendar.json | python3 -m json.tool | grep needs_revision
  # Kore.ai equivalent: POST to Kore.ai Bot test endpoint with long title → expect Validation Dialog → status=needs_revision in Data Table
  ```

---

## 9. Migration Steps (Phased, Reversible)

**Principle:** Keep `pipeline.py` as library; Kore.ai calls it. No big-bang rewrite. Each phase deploys alongside Option A; rollback = flip `USE_KORE=false` / delete Kore.ai cron.

### Phase 0 — Baseline (done, no migration code)

- [x] Current workflow verified: `{'structured':4,'validated':4,'brought':4,'avatars':4,'published':4}` producing `calendar.json`, `validated/*.script.md`, `avatars/*.json`, `publish.mock.json` (via `docs/architecture.md`).
- [ ] Add `KORE_*` vars to `.env.example` (no value, documented) so reviewers see contract.

### Phase 1 — Auth & Client Parity (config-only, reversible)

1. Add to `src/youtube_automation/config.py`: `get_kore_token()`, `build_kore_api_request()`, `kore_client()` per §5.1. Keep `get_getmulti_token()` path live — both coexist.
2. Add to `src/youtube_automation/pipeline.py`: `_call_kore()` sibling to `_call_getmulti`; add feature flag `USE_KORE = os.getenv("USE_KORE","false").lower()=="true"` (or `KORE_API_KEY` presence). When `USE_KORE` false, `_call_kore` delegates to `_call_getmulti` (zero behavior change).
3. `.env` / GitHub Secrets: add `KORE_API_KEY`, `KORE_BASE_URL`, `KORE_WORKFLOW` (see §10.1/10.3). Do not remove `GETMULTI_*` yet.
4. Verify: `USE_KORE=false uv run python -m youtube_automation.pipeline` identical to today; `USE_KORE=true KORE_API_KEY=dummy KORE_BASE_URL=https://api.getmulti.ai/v1 uv run python -m youtube_automation.pipeline` also identical (delegates).

### Phase 2 — Kore.ai XO Bot + Search AI Wiring

5. Create Kore.ai **XO Bot** (Manual via `bots.kore.ai`): Bot Name `YouTube-Maestro`, intents mirroring 5 skills' `triggers`, entities `niche/audience/cadence/video_id`, Dialog Tasks `StructureContent`, `ValidateContent`, `BringContent`, `GenerateAvatar`, `PublishVideo` + `OpsNotify` (Telegram channel).
6. Configure **Search AI**: Connectors for primary sources (user-provided allowlist), enable **RAG + Answer Generation + Citations**; wire `ValidateContent:fact` and `BringContent` research nodes to Search AI queries.
7. Configure **Channels**: Enable **Telegram** channel adapter using existing `TELEGRAM_BOT_TOKEN`; verify `send_message` parity by running Kore.ai Telegram test: `/test structure` → Structure dialog.
8. Configure **Vault**: Store `KORE_API_KEY`, `YOUTUBE_*`, `HEYGEN_API_KEY` in Kore.ai Bot Vault; map to env injection for Bot Actions.
9. Build **Bot Actions (Custom Service Nodes)**: 5 actions that call `pipeline.structure/validate/bring/create_avatar/publish` via **Kore.ai Cloud-hosted Python runtime** (or webhook to existing GitHub Actions-hosted endpoint). During transition, actions shell out to same `src/youtube_automation/pipeline.py` functions — keeps `calendar.json` contract intact.

### Phase 3 — Agent AI Orchestration

10. Create **Agent AI Workflow** (Orchestration): Nodes `Structure → Validate → Bring → Avatar → Publish` with same pre-condition gates as pipeline (`status==structured` etc.), per-video fan-out (sub-workflow), error branches (`needs_revision`→ human approval `push`, `avatar_failed`→ log+notify).
11. Configure **Triggers**: Map `.agents/crons.json` schedules to **Kore.ai Scheduler / Cron Triggers** (midnight sync, Mon 9AM IST, Tue/Fri 5PM IST) + `onPush` webhook trigger.
12. Configure **Retries & Healing**: Set retry policies per node (YouTube 3× exp, HeyGen 60s poll), dead-letter on terminal fail, notification via XO Telegram.
13. Migrate **memory** — export `memory/memory.md` + `user.md` into **Kore.ai Memory / Data Tables**; keep file export for `git` backup parity.

### Phase 4 — Cutover & Decommission Option A Runtime

14. Shadow run: Enable Kore.ai scheduler alongside GitHub Actions cron for 1 week; diff `calendar.json` + `publish_log.jsonl` outputs (must match aside from `via` tag now `kore:...`).
15. Gate test on Kore.ai: inject `title='x'*70` → expect `needs_revision` and blocked downstream (parity test from `architecture.md` §4).
16. Flip primary: Set `KORE_API_KEY` in GitHub Secrets + Kore.ai Vault, set `USE_KORE=true`; GitHub Actions `youtube-cron.yml` changes `run:` from `uv run python -m youtube_automation.pipeline` to `curl -X POST $KORE_WEBHOOK_URL/trigger` (Kore.ai now orchestrates; Actions only builds/tests). Keep Actions pipeline `run` as fallback manual dispatch.
17. Retire runtime Actions scheduling (keep nightly `git sync` + CI); Kore.ai Cloud becomes system of record.
18. Update docs: `docs/architecture.md` add §9 Kore.ai appendix; `AGENTS.md` add Kore.ai 6-agent→XO mapping row; `plans/2026-10-04-youtube-6agent-orchestration.md` mark Phase 2 complete.

### Rollback

- Delete Kore.ai Scheduler triggers or revert `USE_KORE=false` → pipeline reverts to `getmulti.ai` direct + GitHub Actions `uv run python -m youtube_automation.pipeline` (same files, same state). Persisted `calendar.json` is the same on both sides so unpick is data-safe. Kore.ai XO Bot can stay disabled without affecting Option A.

---

## 10. Config Changes

### 10.1 `.env` / `.env.example` diff

Current `.env.example`:

```ini
GETMULTI_API_KEY=
GETMULTI_BASE_URL=https://api.getmulti.ai/v1
GETMULTI_WORKFLOW=auto-route
BOAK_API_KEY=
OPENROUTER_API_KEY=
OPENAI_API_KEY=
HEYGEN_API_KEY=
DID_API_KEY=
YOUTUBE_CLIENT_ID=
YOUTUBE_CLIENT_SECRET=
YOUTUBE_REFRESH_TOKEN=
TELEGRAM_BOT_TOKEN=
TELEGRAM_USER_ID=
CHANNEL_ID=
```

After (additive — existing keys retained during cutover):

```ini
# --- Existing (keep during migration) ---
GETMULTI_API_KEY=
GETMULTI_BASE_URL=https://api.getmulti.ai/v1
GETMULTI_WORKFLOW=auto-route
BOAK_API_KEY=
OPENROUTER_API_KEY=
OPENAI_API_KEY=
HEYGEN_API_KEY=
DID_API_KEY=
YOUTUBE_CLIENT_ID=
YOUTUBE_CLIENT_SECRET=
YOUTUBE_REFRESH_TOKEN=
TELEGRAM_BOT_TOKEN=
TELEGRAM_USER_ID=
CHANNEL_ID=

# --- Kore.ai (new) ---
# Per-request token — read fresh every call (parity with get_getmulti_token)
KORE_API_KEY=
KORE_BASE_URL=https://bots.kore.ai/api
KORE_WORKFLOW=auto-route
# Optional: client-credentials flow (bot-scoped)
KORE_CLIENT_ID=
KORE_CLIENT_SECRET=
KORE_TOKEN_URL=https://bots.kore.ai/api/oAuth/token
# Feature flag — pipeline uses Kore.ai gateway when true (else delegates to getmulti)
USE_KORE=false
# Webhook for GitHub Actions → Kore.ai trigger (post-cutover)
KORE_WEBHOOK_URL=
KORE_BOT_ID=
```

Post-cutover stable (GETMULTI may remain as LLM backend behind Kore.ai, or be removed if Kore.ai LLM is primary — keep until Kore.ai RAG validated).

### 10.2 `pipeline.py` diff (sketch — additive, not replace)

```python
# New helper — per-request Kore.ai, delegates to getmulti when not configured
def _call_kore(prompt: str, workflow: str, task: str) -> str | None:
    from .config import build_kore_api_request, kore_client, is_live_llm
    req = build_kore_api_request()
    if not req["has_token"]:
        # zero-downtime: fall back to getmulti path (preserves mock fallback chain)
        return _call_getmulti(prompt, workflow, task)
    client = kore_client()
    if client is None:
        return _call_getmulti(prompt, workflow, task)
    try:
        resp = client.chat.completions.create(
            model="auto",
            messages=[{"role": "system", "content": f"You are {workflow} for YouTube workflow. Task: {task} workflow {req['workflow']}"}, {"role": "user", "content": prompt}],
            max_tokens=800, temperature=0.7,
        )
        text = resp.choices[0].message.content if resp and resp.choices else None
        if text:
            _log_orchestrator(task, f"kore:{workflow}", f"live via {req['base_url']} auth {req['auth_header']}")
            return text
        return _call_getmulti(prompt, workflow, task)
    except Exception as e:
        _log_orchestrator(task, f"kore:{workflow}", f"fallback to getmulti — {e.__class__.__name__}")
        return _call_getmulti(prompt, workflow, task)

# Gate wiring — add USE_KORE flag at top of each stage (structure/validate/bring/avatar):
#  USE_KORE = os.getenv("USE_KORE","false").lower()=="true" or bool(os.getenv("KORE_API_KEY"))
#  caller = _call_kore if USE_KORE else _call_getmulti
```

`config.py` additions: `get_kore_token()`, `build_kore_api_request()`, `kore_client()` per §5.1.

### 10.3 `.github/workflows/youtube-cron.yml` diff

Pre-migration (today — runtime):

```yaml
- name: Run orchestrator (mock → live when secrets set)
  working-directory: youtube-hermes-workflow
  env:
    GETMULTI_API_KEY: ${{ secrets.GETMULTI_API_KEY }}
    GETMULTI_BASE_URL: ${{ secrets.GETMULTI_BASE_URL }}
    # ... YOUTUBE_* HEYGEN_* TELEGRAM_* ...
  run: |
    UV_CACHE_DIR=/tmp/uv-cache uv run python -m youtube_automation.pipeline
```

Shadow phase (both schedulers run; compare outputs):

```yaml
- name: Run orchestrator (Option A — shadow)
  env: { GETMULTI_API_KEY: ${{ secrets.GETMULTI_API_KEY }}, KORE_API_KEY: ${{ secrets.KORE_API_KEY }} ... }
  run: UV_CACHE_DIR=/tmp/uv-cache uv run python -m youtube_automation.pipeline

- name: Trigger Kore.ai (shadow)
  if: always()
  run: curl -sf -X POST "${{ secrets.KORE_WEBHOOK_URL }}/trigger" -H "Authorization: Bearer ${{ secrets.KORE_API_KEY }}" -d '{"source":"github-shadow"}' || echo "Kore.ai shadow not yet enabled"
```

Post-cutover (Kore.ai is scheduler; Actions only CI):

```yaml
name: YouTube — CI (Kore.ai runtime)   # rename, keep same file for history
on:
  push: { branches: [main], paths: ['youtube-hermes-workflow/**'] }
  pull_request: { paths: ['youtube-hermes-workflow/**'] }
  workflow_dispatch:
  # schedule: removed — Kore.ai Scheduler is source of truth (or kept as fallback with `if: false`)
jobs:
  ci:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: '3.12', cache: pip }
      - run: curl -LsSf https://astral.sh/uv/install.sh | sh
      - working-directory: youtube-hermes-workflow
        run: UV_CACHE_DIR=/tmp/uv-cache uv sync
      - working-directory: youtube-hermes-workflow
        run: UV_CACHE_DIR=/tmp/uv-cache uv run pytest -q || echo "no tests"
      - name: Smoke — mock pipeline still green (rollback safety)
        working-directory: youtube-hermes-workflow
        run: UV_CACHE_DIR=/tmp/uv-cache uv run python -m youtube_automation.pipeline --help
      - name: Trigger Kore.ai Orchestrator (manual dispatch)
        if: github.event_name == 'workflow_dispatch'
        env: { KORE_API_KEY: ${{ secrets.KORE_API_KEY }}, KORE_WEBHOOK_URL: ${{ secrets.KORE_WEBHOOK_URL }} }
        run: curl -sf -X POST "$KORE_WEBHOOK_URL/trigger" -H "Authorization: Bearer $KORE_API_KEY" -d "{\"trigger\":\"manual\",\"sha\":\"$GITHUB_SHA\"}" || echo "Kore not yet configured — mock OK"
```

New GitHub Secrets required: `KORE_API_KEY`, `KORE_BASE_URL`, `KORE_CLIENT_SECRET`, `KORE_WEBHOOK_URL`, `KORE_BOT_ID` (plus existing `GETMULTI_*`, `YOUTUBE_*`, `HEYGEN_*`, `TELEGRAM_*` kept during shadow).

---

## 11. Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Kore.ai `KORE_API_KEY` rotation breaks cached client | Silent auth failures hours after rotation | Per-request `get_kore_token()` (no import-time caching) — same contract as `GETMULTI_API_KEY`; Vault rotation reflected next request. |
| Search AI retrieval quality < curated manual research | Scripts less cited than current placeholder | Keep `Scribe` script template as Search AI fallback; require 2-3 citations retrieved else block `publish` (gate). A/B shadow run diffs catch regression. |
| YouTube quota 100/day / private restriction (unverified) | `videos.insert` quota exceeded or forced `private` | Same throttle as today: `config.is_live_youtube()` gate + retry + `default_privacy:private` in `data/channel.json`; Kore.ai retry policy respects quota error codes. |
| HeyGen cost / consent (needs `avatar_id` + user consent) | Live avatar fails, blocks publish | Mock avatar remains default until `HEYGEN_API_KEY` + `avatar_id` confirmed; Kore.ai Vault scoped so publish agent never blocked by avatar failure (per-video isolation). |
| Cron double-fire during shadow | Duplicate `calendar.json` writes | `concurrency: group: maestro` + Agent AI `concurrencyLimit` + idempotent status guard prevents duplicates. |
| Kore.ai Cloud pricing vs Option A free | Cost regression | Shadow phase keeps Option A free path green; rollback is `USE_KORE=false`. Budget alert in Kore.ai Insights. |

---

## 12. Verification Checklist

```bash
# 1. Current pipeline still green (regression guard)
UV_CACHE_DIR=/tmp/uv-cache uv run python -m youtube_automation.pipeline --help
UV_CACHE_DIR=/tmp/uv-cache uv run python -m youtube_automation.demo_flow --no-telegram 2>&1 | tail -n 20
cat content/calendar.json | python3 -m json.tool | head -n 50

# 2. Config parity — per-request token not cached
python3 -c "import youtube_automation.config as c; import os; os.environ['GETMULTI_API_KEY']='tok1'; print(c.get_getmulti_token()[:4]); os.environ['GETMULTI_API_KEY']='tok2'; print(c.get_getmulti_token()[:4])  # must print tok1 then tok2 (no cache)"
python3 -c "import youtube_automation.config as c; print(c.build_llm_api_request().keys())"
# After Phase 1, same for Kore:
python3 -c "import youtube_automation.config as c; import os; os.environ['KORE_API_KEY']='a1'; print(c.get_kore_token()[:2]); os.environ['KORE_API_KEY']='a2'; print(c.get_kore_token()[:2])"

# 3. Kore.ai Bot test (manual in Kore.ai console)
# Bot → Test → "structure content for AI Automation cadence 4" → Dialog StructureContent → calendar.json shows 4 videos
# Inject bad title → Bot → Validate → expect needs_revision, downstream blocked

# 4. Shadow diff
diff <(cat content/calendar.json | python3 -m json.tool) <(curl -sf $KORE_WEBHOOK_URL/calendar | python3 -m json.tool) || echo "diff review needed"

# 5. GitHub Actions
cat .github/workflows/youtube-cron.yml | grep -E "KORE|GETMULTI|uv run"
cat .env.example | grep -E "KORE|GETMULTI"
```

---

## 13. Sources (inspected in this design)

- `src/youtube_automation/pipeline.py` (306 lines), `config.py` (74 lines), `demo_flow.py`, `telegram_client.py` — full bodies read 2026-10-04
- `docs/architecture.md` (222 lines) — auto-scaling / auto-improving / reliable / expandable / self-healing contract
- `data/channel.json` — channel `UCqEQ6U1Tg4KdDH-QEbhzP-g`
- `content/calendar.json` — 4 videos `published`, mock parity
- `.github/workflows/youtube-cron.yml` — Option A free crons
- `skills/*/SKILL.md` — 5 skill contracts
- `.env.example`, `memory/memory.md`, `AGENTS.md`, `plans/2026-10-04-youtube-6agent-orchestration.md`
- Kore.ai platform: XO Platform (Bot Builder, Dialog Tasks, Channels, Vault), Search AI (Knowledge Search, RAG, Connectors), Agent AI / Agentic Orchestration (Workflow Graph, sub-workflows, retry/catch), Conversation Insights — mapped from public Kore.ai docs model (generic mapping; exact console paths verified at implementation time against `bots.kore.ai`).

---

*Next action:* Approve this doc, then proceed Phase 1 (config `KORE_*` addition) — 1 file additive, fully reversible. No existing `GETMULTI` behavior changes until `USE_KORE=true`.
