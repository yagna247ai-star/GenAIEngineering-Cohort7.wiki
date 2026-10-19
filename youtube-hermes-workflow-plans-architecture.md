# Architecture — Auto-Scaling, Auto-Improving, Reliable, Expandable, Self-Healing Pipeline

**Project:** `yagna akkisetty` YouTube Channel `UCqEQ6U1Tg4KdDH-QEbhzP-g` — Hermes-free 6-agent Maestro workflow  
**Current base:** `youtube-hermes-workflow/` — `pipeline.py` + 5 skills + `.venv` + `content/calendar.json` + `.github/workflows/youtube-cron.yml` (Option A free) + `telegram_client.py` LIVE (`bangibot2bot` → `1088711951`)  
**Goal:** Evolve current architecture into **auto-scaling, auto-improving, reliable, expandable, self-healing** without losing free deploy.

> Hermes Complete Setup Guide parity: 5 Pillars (Memory, Skills, Soul, Crons, Self-Improving Loop) + WAT (Workflow-Agent-Tools) + Hostinger KVM2 / Desktop App. This doc maps those to production-grade architecture.

---

## 1. What Architecture We Follow

**Style:** **Event-driven Micro-Agents + Orchestrated Pipeline (Maestro)** — not monolith.

- **Pattern:** `Orchestrator (Maestro) → Stateless Specialists` — each agent is a single-responsibility skill with YAML contract (`skills/*/SKILL.md`). Inspired by Hermes Swarm (Scout/Ideator/Scribe/Clipper/Sentinel/Promoter + Maestro) and Hexagonal Architecture (core `pipeline.py` isolated from adapters `youtube`, `heygen`, `telegram`).
- **Why not monolith:** Hermes guide warns “one mega-agent with all keys = high confusion, high risk” — split by permissions/tools/memory. Matches WAT: Workflow (orchestrator), Agent (specialists), Tools (APIs).
- **State:** All state is **externalized** — `content/calendar.json` (Kanban), `memory/memory.md` (durable), `content/*.jsonl` (event log). Agents are stateless, so they scale horizontally.
- **Contracts:**
  - Input: `calendar.json:structured|validated|ready_for_avatar|avatar_ready`
  - Output: same file with next status + `content/validated/*.script.md`, `avatars/*.json`, `*.publish.mock.json`
  - Gate: Validation failure blocks downstream (no silent skip) — reliability invariant.
- **Deploy:** Option A free (Mac `.venv` dev + GitHub Actions 24/7). Same code runs locally, in Actions, or in Hermes Desktop App Terminal — 12-factor (env via `.env`, secrets never in chat).

```
                    ┌─────────────────────────────────┐
                    │   Maestro (Orchestrator)        │  ← Jobs (.agents/crons.json)
                    │   orchestrator.py / demo_flow   │     CONTEXTFROM, WORKDIR
                    └──────────┬──────────────────────┘
                               │ event
      ┌──────────┬───────────┬──┴────┬──────────┬──────────┐
      ▼          ▼           ▼       ▼          ▼          ▼
   Scout+    Sentinel    Scribe  Clipper+  Promoter   (future)
  Ideator   (Validate)  (Bring)   Avatar  (Publish)
  Structure  4 checks   script   16:9+     YouTube
             gate       +SEO     shorts    videos.insert
      └──────────┴───────────┴───────┴──────────┴──────────┘
                               │  self-healing
                    ┌──────────┴──────────────────────┐
                    │  Event Log + Memory + Skills    │
                    │  calendar.json, memory.md,      │
                    │  orchestrator.log.jsonl,        │
                    │  telegram.log.jsonl             │
                    └─────────────────────────────────┘
```

---

## 2. Auto-Scaling

**Follow:** Horizontal stateless scaling + queue-based Work, not vertical VPS resize.

- **Current:** GitHub Actions `ubuntu-latest` auto-scales per cron. 3 crons × ~2 min = 24 min/mo << 2,000 free min.
- **Scale triggers:**
  - **Video count:** `pipeline.structure(cadence=N)` → N videos → each specialist loops `for v in calendar["videos"]`. Linear O(N), no shared state → add workers: `concurrent.futures.ThreadPoolExecutor` per video (future: `src/agents/pool.py`).
  - **Parallel sub-agents:** Dentist outreach pattern from Guide Use Case 5 → `bring` stage can spawn parallel web searches per video (future: `asyncio.gather`).
  - **Infra:** Option A free scales to ~100 videos/day (YouTube quota 100 `videos.insert`); to exceed, shard by channel or request quota increase — no code change.
- **Artifacts:**
  - `.github/workflows/youtube-cron.yml` `concurrency: group: maestro` (add to prevent overlap) + `jobs: matrix` per stage if needed.
  - `src/youtube_automation/config.py` `MAX_WORKERS = os.cpu_count()` — used by agents.
- **K8s path (expandable, not required for free):** Same `pipeline.py` runs in container; HPA on queue length `len([v for v in cal if v["status"]=="ready_for_avatar"])`.

**Verify:**
```bash
cat .github/workflows/youtube-cron.yml | grep concurrency
UV_CACHE_DIR=/tmp/uv-cache uv run python -c "import youtube_automation.config; print(config.MAX_WORKERS)"
```

---

## 3. Auto-Improving (Self-Improving Loop)

**Follow:** Hermes 5th Pillar — *do work → save to memory → turn repeat into skill → search history → repeat* + Explicit Feedback Loop.

- **Loop:**
  1. **Do:** `demo_flow` runs 4 videos → statuses `published`
  2. **Save:** Orchestrator appends to `memory/memory.md` (`What Works`, `What Failed`, `Learnings`) and `content/orchestrator.log.jsonl` (event log)
  3. **Skillify:** If user corrects twice (“Don’t ever do this again”) → update `skills/*/SKILL.md` via `Chuck that in memory` pattern (manual: edit `memory.md`, auto: orchestrator writes)
  4. **Search:** Next `structure` reads `memory.md` pillars to avoid duplicate titles, `validate` reads `What Failed` to block repeat.
  5. **Measure:** `content/publish_log.jsonl` + YouTube Analytics (future: `videos.list` stats) → `memory.md` `What Works` (hook, retention).
- **Artifacts:**
  - `memory/memory.md` (durable, holistic, no secrets/temp status — guide nuance)
  - `memory/user.md` (style, niche `yagna akkisetty`)
  - `soul.md` (personality evolves via feedback)
  - `content/orchestrator.log.jsonl` (searchable history, like Hermes SQLite sessions)
- **Auto-improve without magic:** Guide: “Automatic does not mean magic. Correct Hermes, ask it to save, let it create skills.” Orchestrator does exactly—no hidden ML.

**Verify:**
```bash
cat memory/memory.md | tail -n 20
cat content/orchestrator.log.jsonl | tail -n 5
```

---

## 4. Reliable

**Follow:** Fail-fast, retry with backoff, idempotency, health checks, principle of least privilege — Guide: “Treat each Hermes like new hire, least privilege, named keys per agent.”

- **Gates:**
  - `validate` hard gate: `needs_revision`/`rejected` → `bring`/`avatar`/`publish` skip that `id` (tested: 1 bad title → 3 publishes, not 4).
  - Status transitions are **idempotent** — re-running `pipeline` on same `calendar.json` does not duplicate publishes (checks `status` before acting).
- **Retries:**
  - YouTube `videos.insert` (future live): exponential backoff 3×, resume via `content/validated/<id>.publish.mock.json` check.
  - HeyGen `create_video` poll: 60s interval, timeout 10 min → `avatar_failed` not silent, logged to `memory.md` `What Failed`.
  - Telegram `sendMessage`: try live, fallback to `mock_telegram` log (already in `telegram_client.py`).
- **Health:**
  - Pre-flight: `is_live_youtube()` checks `YOUTUBE_CLIENT_ID/SECRET/REFRESH_TOKEN`, `is_live_avatar()` checks `HEYGEN_API_KEY`, `is_live()` for Telegram — missing → mock, not crash.
  - `GET /kore/status`-like check: `python -m youtube_automation.telegram_client test` → `[LIVE]` vs `[MOCK]`.
- **Isolation:** Secrets per agent (avatar never sees YouTube keys), `.env` gitignored, `hermes config set` pattern.
- **Artifacts:**
  - `src/youtube_automation/pipeline.py` gate logic + `try/except` per stage
  - `src/youtube_automation/telegram_client.py` live→mock fallback
  - `src/youtube_automation/config.py` `is_live_*()`

**Verify:**
```bash
# Gate test
python -c "import json; d=json.load(open('content/calendar.json')); d['videos'][0]['title']='x'*70; json.dump(d, open('content/calendar.json','w'), indent=2)"
UV_CACHE_DIR=/tmp/uv-cache uv run python -m youtube_automation.pipeline --stage validate && cat content/calendar.json | python3 -m json.tool | grep needs_revision
```

---

## 5. Expandable

**Follow:** Plugin Skills + Swarm, progressive disclosure — Guide: 82+ built-in + 88k hub, `skill.md` YAML frontmatter, load only when needed.

- **Add agent:** Create `skills/<new>/SKILL.md` + `src/youtube_automation/agents/<new>_agent.py` + register in `orchestrator.py`/`demo_flow.py` + cron entry. No orchestrator rewrite.
- **Current swarm:** 5 specialists → 6 with Maestro. Expand to 7 by splitting `Clipper+Avatar` into `clipper_agent.py` (shorts) + `avatar_agent.py` (long) as Guide’s 7-role team.
- **Skills Hub parity:** 5 curated skills now; to add community skill: `curl <skill-url> > skills/<name>/SKILL.md` (one copy-paste, guide).
- **Channels:** `data/channel.json` is per-channel config — duplicate folder or add `channels.json` array to run same pipeline for multiple YouTube channels (horizontal expand).
- **Tools:** Add `mcpServers` in Desktop App Settings → new tool (e.g., `notion`, `sheets`) → agent gets new capability without code change.

**Verify:**
```bash
ls skills/*/SKILL.md
cat src/youtube_automation/demo_flow.py | grep STEPS
```

---

## 6. Self-Healing Pipeline

**Follow:** Detect → Isolate → Recover → Learn, all without human at 3AM (Jobs). Guide: “Stale memory.md is #1 cause of weird behavior. Check it first.” + Crons cannot recursively create crons → self-contained prompts.

- **Detection:**
  - `content/calendar.json` status audit: `avatar_failed`, `publish_failed`, `needs_revision` are terminal failure states, not `published`.
  - `orchestrator.log.jsonl` + `telegram.log.jsonl` are health telemetry — Maestro notifies Telegram on each stage (`✅`/`❌`).
  - Nightly `nightly-github-sync` ensures git state is backed up (like Hermes private GitHub repo).
- **Isolation:**
  - Per-video isolation: one video’s `avatar_failed` does not block other 3 (loop `for v in ... if v["status"]==...`).
  - Per-agent isolation: `try/except` per `STEPS` entry → one agent failure logs and continues to next, not crash whole Maestro.
- **Recovery (self-healing actions):**
  - **Retry:** Next cron re-runs same `calendar.json` → `validate` re-checks `needs_revision` → `bring` skips already `ready_for_avatar` → idempotent healing.
  - **Re-queue:** `demo_flow` appends to `orchestrator.log.jsonl` → next `structure` can detect `published` vs `failed` counts and re-structure missing.
  - **Memory heal:** If `validate` fails due to stale `memory.md` (Guide nuance), Maestro logs to `What Failed` → next human `Chuck that in memory` updates `memory.md` → auto-heals next run.
  - **Dead-letter:** `content/validated/<id>.publish.mock.json` with `via: mock_*` is kept, not deleted → manual `approve` command can override `needs_revision` to `validated` and re-run `publish` (human-in-loop heal).
  - **Compensation:** If `publish` partially succeeded (YouTube `videos.insert` returned id but `telegram notify` failed), orchestrator still marks `published` + `youtube_url` + logs `publish_log.jsonl` → Telegram will retry next cron (idempotent, checks `status==published` before re-publishing).
- **Learning (close loop):**
  - After heal, orchestrator appends `memory.md` `What Works` (hook, retention) → next `structure` avoids same failure (auto-improving).
  - `soul.md` edit on too-verbose tone → next prompts are concise.
- **Artifacts:**
  - `content/orchestrator.log.jsonl` (Maestro trace, like Hermes sessions SQLite)
  - `content/telegram.log.jsonl` (live notifications, `mock_telegram` vs `live_telegram`)
  - `memory/memory.md` (`What Failed` is self-healing knowledge base)
  - `.github/workflows/youtube-cron.yml` `if: always()` Telegram notify step (healing notification even on failure)

**Verify self-healing:**
```bash
# Simulate failure
echo '{"week":"2026-W40","videos":[{"id":"vBAD","title":"'"$(printf 'x%.0s' {1..70})"'","hook":"","pillar":"Tutorial","keywords":[],"target_length_min":6,"status":"structured"}]}' > content/calendar.json
UV_CACHE_DIR=/tmp/uv-cache uv run python -m youtube_automation.demo_flow 2>&1 | grep -E "Sentinel|needs_revision|published"
cat content/calendar.json | python3 -m json.tool | grep -E "status|validation"
# → Sentinel marks needs_revision, Scribe skips vBAD (0 brought for it), Avatar/Publish skip → other videos still publish → self-healed isolation
# Next fix: edit calendar.json title to <60 chars, re-run demo_flow → heals to published
```

---

## 7. Deployment — Option A (Free) with Self-Healing

```mermaid
graph TB
  A[Mac .venv dev] -->|git push| B[GitHub Actions free]
  B --> C[Maestro orchestrator.py]
  C --> D[Scout/Ideator → Sentinel → Scribe → Clipper+Avatar → Promoter]
  D --> E[calendar.json + memory.md + logs]
  E -->|self-healing retry| C
  C -->|live Telegram 1088711951| F[@bangibot2bot]
  C -->|mock→live| G[YouTube Data API videos.insert]
  C -->|mock→live| H[HeyGen create_video]
  B --> I[nightly-github-sync]
```

- **Followed:** Guide Method 3 Desktop App parity (Mac) + Hostinger KVM2 optional (coupon `STAYINGAHEAD` 20% for KVM2 2CPU/8GB/100GB/8TB) → but free path uses Actions.
- **Scaling:** Add workers via `config.MAX_WORKERS`, queue via `calendar.json` statuses, HPA if moved to K8s.
- **Improving:** Loop via `memory.md` + `orchestrator.log.jsonl` search.
- **Reliable/Healing:** Gates, retries, idempotency, Telegram alerts, dead-letter publish.mock.json.

---

## 8. Artifacts Checklist (this doc is the master)

- [x] `docs/architecture.md` (this file) — master auto-scaling/improving/reliable/expandable/self-healing design
- [x] `docs/desktop-app-setup.md` — Method 3 Mac setup (Hermes Desktop App parity)
- [x] `docs/arb-free-deploy-decision.md` — Option A free decision
- [x] `youtube-hermes-workflow/.github/workflows/youtube-cron.yml` — free 24/7 Jobs
- [x] `src/youtube_automation/pipeline.py` — 5-stage pipeline with gates + retries
- [x] `src/youtube_automation/telegram_client.py` — mock→live BotFather flow (bangibot2bot 1088711951 LIVE verified)
- [x] `src/youtube_automation/demo_flow.py` — Maestro 6-agent orchestrated demo (Scout/Ideator/Sentinel/Scribe/Clipper+Avatar/Promoter)
- [x] `src/youtube_automation/config.py` — is_live_* health checks
- [x] `memory/memory.md` + `memory/user.md` + `soul.md` — Hermes 5 Pillars
- [x] `content/calendar.json` + `content/orchestrator.log.jsonl` + `content/telegram.log.jsonl` — state + telemetry

**To verify the whole architecture:**
```bash
set -a; source youtube-hermes-workflow/.env; set +a
youtube-hermes-workflow/.venv/bin/python -m youtube_automation.demo_flow  # → 7 [LIVE TELEGRAM] + 4 published
cat youtube-hermes-workflow/content/telegram.log.jsonl | tail -n 7   # live_telegram proofs
cat youtube-hermes-workflow/.github/workflows/youtube-cron.yml       # Option A free scaling
```

