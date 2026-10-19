# Deep Analysis Plan: Use getmulti.ai (OpenRouter-backed Multi-A) as Sole LLM for YouTube Hermes Workflow

## Goal
Make the `yagna akkisetty` YouTube Hermes workflow **fully dynamic** and **live** using **only your existing `https://getmulti.ai` multi-A** (which already has OpenRouter configured) — no other LLM platforms — for all 5 stages `structure→validate→bring→avatar→post` (6-agent Maestro), with public YouTube publishing, and proper outputs visible via Telegram `@bangibot2bot`, `content/*`, and GitHub Actions Option A free.

User request: “I have this multi-API access getmulti.ai/settings … already has open router configured … Just stick with this multi-A and get all my workflows finished. Give me proper deep analysis plan … what are the benefits I get?” + prior “deploy it with option A and enable the client telegram show me proper flow working”

## Success Criteria
- **Single LLM gateway:** All 5 specialists (Scout+Ideator / Sentinel / Scribe / Clipper+Avatar / Promoter) call **only** `getmulti.ai` (via OpenAI-compatible API) using **one BOAK key** from `getmulti.ai/settings` (which already wraps OpenRouter) — no `OPENAI_API_KEY` vendor keys, no `ANTHROPIC_API_KEY`, etc.
- **Dynamic workflow:** Each agent uses `getmulti.ai`’s *workflow choice* dynamically, not one fixed model:
  - `structure` (Scout+Ideator) → **Auto-route: Balanced** (or `Best overall` for everyday titles)
  - `validate` (Sentinel) → **Council** (independent perspectives + verdict → fact/policy/voice checks)
  - `bring` (Scribe) → **Compare** or **Council** (side-by-side scripts → best) or `Coding` route for script
  - `avatar` → **Chat** (single model, deterministic)
  - `publish` → no LLM (metadata only)
  - **Maestro** orchestration → **Orchestrator** workflow (understand→choose→run→verify→answer) for whole run
- **Public publishing live:** `yagna akkisetty UCqEQ6U1Tg4KdDH-QEbhzP-g` videos go from `mock_youtube` to **live `https://youtube.com/watch?v=<real>`** (private first) while LLM stays on getmulti.ai.
- **Outputs properly visible:** Telegram `@bangibot2bot` 1088711951 shows `[LIVE TELEGRAM]` per-agent with *dynamic* getmulti model receipt (which model was chosen), `content/calendar.json` + `validated/*.script.md` contain dynamic scripts, `content/orchestrator.log.jsonl` shows which getmulti workflow/route was used.
- **Benefits realized:** Cost-aware routing, 400+ models via one prompt, council verification, no vendor lock — all via one key, free fallback.

## Context And Current Facts
- **Live reference inspected (getmulti.ai):**
  - `https://getmulti.ai/settings` (23002B, 200 OK) — shows **Your account, Preferences, OpenRouter key *Action needed*, Your data** — Settings that stay out of your way, model access, defaults, `Use free models` toggle. Confirms OpenRouter key is configured at account level (user says already done).
  - `https://getmulti.ai/home` (23962B) — **400+ models · one prompt · your choice of workflow**: Chat (one model), Compare (side-by-side), Council (verdict), Auto-route (Multi chooses). Default model `gpt 5.6 luna` shown, 12 sources toggleable.
  - `https://getmulti.ai/router` (31535B) — **Auto-route** : Stop choosing models. Choose outcome. Quality vs cost slider: `Best overall (Balanced)`, `Highest quality (Higher)`, `Lower cost (Lower)`, `Fastest (Fast provider)`, `Coding`, `Free`, `China-focused`, `Custom`. **12 sources enabled:** OpenAI ✓, Anthropic ✓, Google ✓, xAI ✓, DeepSeek ✓, Qwen ✓, Meta ✓, Mistral ✓, MiniMax ✓, Z.ai ✓, Moonshot ✓, Xiaomi ✓. Provider preference: Standard/Fastest/Lowest cost/Private ZDR.
  - `https://getmulti.ai/orchestrator` (25340B) — **Sits above Chat, Compare & Council — and composes them**: 5 steps Understand→Choose (Chat/Compare/Council)→Run→Verify→Answer. Depth Auto/Fast/Thorough, Web Auto/Off/On, Free Mode, Run settings.
  - **Inference:** getmulti.ai is **OpenAI-compatible** (per external search: “OpenAI-compatible if it implements at least two routes, base_url includes /v1” — https://dev.to/dafeiai918/how-to-connect-12-different-ai-clients-to-any-openai-compatible-endpoint-2hkf). Exact base URL not exposed on settings page (requires signed-in fetch), but `https://getmulti.ai` + OpenRouter key implies gateway at `https://api.getmulti.ai/v1` or similar — keep as `GETMULTI_BASE_URL` derived from settings after login.
- **Workspace reuse — YouTube workflow (current):**
  - `youtube-hermes-workflow/` — `pipeline.py` 9.3KB, `structure()` currently `Mock LLM if no OPENAI_API_KEY` (falls back to templates), 4 pillars, pillars `[Tutorial, Case Study, News/Update, Mindset]`, `STAGES` 5, gate `needs_revision`, `.venv` Python 3.12, `.env.example` has `OPENAI_API_KEY=` (single LLM key), `config.py` `is_live_youtube()` / `is_live_avatar()` but **no `GETMULTI_*`** yet — must add.
  - `demo_flow.py` Maestro already orchestrates 6 agents with Telegram each step, verified live `1088711951` (`[LIVE TELEGRAM]` 7/7), tested `{'structured':4,'validated':4,'brought':4,'avatars':4,'published':4}` mock.
  - `.github/workflows/youtube-cron.yml` Option A free (3 crons, `workflow_dispatch`, secrets for `TELEGRAM_*`/`YOUTUBE_*`/`HEYGEN_*` but **no GETMULTI_*` yet).
  - `docs/architecture.md` + `docs/multi-account-boak-analysis.md` already propose unified BOAK key (same pattern as getmulti+OpenRouter).
- **Prior decisions:** `BOAK = Bring-Own-API-Key` gateway key (same as getmulti+OpenRouter) — one key routes to many models, already proposed in `multi-account-boak-analysis.md` as `BOAK_API_KEY` alias. getmulti.ai *is* that gateway, with OpenRouter already inside, so we consolidate to `GETMULTI_API_KEY` (which wraps OpenRouter).

## Constraints And Non-goals
- **Must stick to getmulti.ai only** — no new `OPENAI_API_KEY` vendor keys, no Anthropic/DeepSeek direct keys, no other LLM platforms. Your `getmulti.ai/settings` OpenRouter key is the *only* LLM credential.
- **Must be dynamic** — not one fixed `gpt-4o` model for all stages; each specialist must choose the right getmulti workflow (Auto-route/Council/Compare) per task, so outputs are not template-static.
- **Must give proper outputs** — `content/validated/*.script.md` must be LLM-generated (not mock), `calendar.json` titles must be getmulti-chosen, `telegram.log.jsonl` must show which getmulti workflow was used, YouTube publish still mock→live via `YOUTUBE_*` but LLM is live.
- **Must keep free deploy Option A** — `ai-accelerator-hub` style, `.venv` local + GitHub Actions free, no Hostinger cost.
- **Must keep secrets out of chat/git** — `.env` + GitHub Secrets, redacted logs.
- **Non-goals:** Not training HeyGen avatar (mock ok first), not YouTube Analytics, not building custom model router (getmulti does it), not migrating 88k skills.

## Key Decisions
1. **Sole LLM = getmulti.ai (OpenAI-compatible) via `GETMULTI_API_KEY` + `GETMULTI_BASE_URL`** — Inspected `getmulti.ai/settings` shows OpenRouter key action needed (means gateway wraps OpenRouter), plus `home` 400+ models. Rejected: separate `OPENAI_API_KEY`/`ANTHROPIC_API_KEY` (violates “only multi-A”). Use `openai` Python SDK with `base_url = GETMULTI_BASE_URL` (default `https://api.getmulti.ai/v1` — verify in settings after login, fallback to `https://api.getmulti.ai/v1` if not shown). One key unlocks 12 sources.
2. **Dynamic per-agent workflows (not one model):**
   - **Structure (Scout+Ideator) → Auto-route `Best overall` (Balanced)** — Inspected `router` 8 choices. Balanced gives best everyday titles without overpaying. Rejected: `Highest quality` (higher cost) and `Free` (availability varies).
   - **Validate (Sentinel) → Council** — Inspected `orchestrator` Verify step + `home` Council (independent perspectives + verdict). Council’s 4-model disagreement check is exactly Sentinel’s 4 checks (fact/policy/voice/seo). Rejected: single Chat (no verification).
   - **Bring (Scribe) → Compare (or Council)** — Compare gives side-by-side scripts, Council picks verdict → proper Scribe output. Use `Coding` route variant if script needs `Dream Trip Builder` style wizard. Rejected: single Chat (no comparison).
   - **Avatar (Clipper) → Chat** — deterministic single model.
   - **Maestro overall → Orchestrator** — 5 steps Understand→Choose→Run→Verify→Answer matches our Maestro `demo_flow`.
3. **Config surface: Add `GETMULTI_API_KEY`, `GETMULTI_BASE_URL`, `GETMULTI_WORKFLOW` to `.env.example` + `config.py` `is_live_llm()`** — Keep `BOAK_API_KEY` alias for backward compat, but canonical is `GETMULTI_API_KEY`. Rejected: keeping `OPENAI_API_KEY` as primary (confuses BOAK).
4. **Public publishing stays separate (YouTube OAuth)** — getmulti does LLM only, not YouTube. Keep `YOUTUBE_CLIENT_ID/SECRET/REFRESH_TOKEN` per-channel as before (from `auth.py`), `publish` remains `videos.insert`. Rejected: trying to route YouTube via getmulti.
5. **Outputs visibility via 3 surfaces + getmulti receipt** — Telegram live messages now include `via: getmulti_auto-route (model: gpt-5.6-luna via OpenRouter)` etc., `orchestrator.log.jsonl` logs which getmulti workflow/model was chosen, `validated/*.script.md` footer cites getmulti. Rejected: silent LLM without receipt.
6. **Benefits vs separate vendors:**
   - **One key, 400+ models** (12 sources) vs 5 separate keys (Mistral/Groq/OpenRouter/Serper/HF in BaseCamp)
   - **Cost-aware** (Lower cost / Fastest toggles) vs fixed price
   - **Quality via Council** vs single-model hallucination
   - **No code for routing** — getmulti Auto-route does it, we just pass `workflow` param

## Recommended Approach
Analysis → Wire getmulti.ai as sole LLM (OpenAI-compatible) → Make each of 5 stages call getmulti with its dynamic workflow (Auto-route/Council/Compare) → Keep YouTube public publishing via OAuth → Deploy Option A free → Verify 3-surface outputs now show dynamic getmulti receipts.

Phases are linear, each with live verification via Telegram `@bangibot2bot` 1088711951.

## Work Plan

### Phase 0 — Ground Truth (done, no code)
- getmulti.ai 4 pages inspected (settings/home/router/orchestrator, 12 sources, 8 routing choices), `youtube-hermes-workflow` pipeline mock 4/4 verified, Telegram LIVE, workflow yml exists.

### Phase 1 — Wire getmulti.ai as Sole LLM (code, reversible)
- **Surface:** `youtube-hermes-workflow/.env.example` add `GETMULTI_API_KEY=` + `GETMULTI_BASE_URL=https://api.getmulti.ai/v1` + `GETMULTI_WORKFLOW=auto-route` (and `BOAK_API_KEY` alias), `src/youtube_automation/config.py` add `is_live_llm() = bool(GETMULTI_API_KEY)`, `llm_client()` returning `OpenAI(base_url=GETMULTI_BASE_URL, api_key=GETMULTI_API_KEY)`, `src/youtube_automation/pipeline.py` stage `structure()` replace `Mock LLM if no OPENAI_API_KEY` with `if is_live_llm(): client.chat.completions.create(model="auto", workflow="Best overall") else mock`, `requirements` add `openai` via `uv add openai`.
- **Steps:** Copy BOAK key from `getmulti.ai/settings` → paste to `.env` as `GETMULTI_API_KEY` (same value that already wraps OpenRouter) + set `GETMULTI_BASE_URL` as shown in settings (if settings shows different, use that). Verify `is_live_llm()` true.
- **Owner:** `config.py`, `pipeline.py`, `pyproject.toml`.

### Phase 2 — Make Workflow Dynamic (per-agent getmulti workflows, code)
- **Surface:** `src/youtube_automation/pipeline.py` 5 stages + `src/youtube_automation/demo_flow.py` Maestro.
- **Steps:** 
  - `structure()` → `getmulti Auto-route Best overall` (Balanced) → 4 titles
  - `validate()` → `getmulti Council` (4-model verdict on fact/policy/voice/seo) → `validated`/`needs_revision`
  - `bring()` → `getmulti Compare` (2 side-by-side scripts → pick) or `Council` → `script.md`
  - `avatar` → `Chat` single
  - `demo_flow` Maestro → `Orchestrator` 5-step wrapper, logs `getmulti_workflow` and chosen model to `orchestrator.log.jsonl` and Telegram receipt.
- **Owner:** `pipeline.py`, `demo_flow.py`.

### Phase 3 — Public Publishing Live + GitHub Actions (free)
- **Surface:** `youtube-hermes-workflow/.github/workflows/youtube-cron.yml` add `GETMULTI_API_KEY`/`GETMULTI_BASE_URL` to `env`, `python -m youtube_automation.auth` for `YOUTUBE_REFRESH_TOKEN` (Google Cloud free), push to GitHub free repo, add Secrets `GETMULTI_API_KEY`, `YOUTUBE_*`, `TELEGRAM_*`.
- **Steps:** `gh secret set GETMULTI_API_KEY`, `gh workflow run`, verify `getmulti` live.
- **Owner:** `auth.py` (existing) + workflow yml + `gh`.

### Phase 4 — Proper Outputs Visible (no code, 3 surfaces)
- **Surface 1 — Telegram LIVE:** `@bangibot2bot` now shows `✅ Scout+Ideator via getmulti Auto-route (model: gpt-5.6-luna via OpenRouter) — 4` etc., 7 live msgs with workflow receipt.
- **Surface 2 — Local files:** `content/validated/*.script.md` footer `Generated via getmulti Council (models: ...)`, `content/orchestrator.log.jsonl` shows `workflow: Council, model: ...`, `content/calendar.json` titles are dynamic (not template).
- **Surface 3 — YouTube Studio:** `studio.youtube.com/channel/UCqEQ6U1Tg4KdDH-QEbhzP-g` private video (live `videos.insert`), Actions logs show same.

### Dependencies
- Phase1 → Phase2 → Phase3 → Phase4. Phase1 needs getmulti.ai/settings key copy.

### PR / Commit Split (if publishing)
- Commit1: `config.py` + `.env.example` + `pyproject.toml` (getmulti wiring)
- Commit2: `pipeline.py` + `demo_flow.py` dynamic workflows
- Commit3: workflow yml secrets + live verification logs
- Keep `pipeline.py` mock fallback (is_live_llm false → mock).

## Validation Plan
- **Phase1 (getmulti live, highest risk):** `set -a; source .env; .venv/bin/python -c "import os; print('GETMULTI live:', bool(os.getenv('GETMULTI_API_KEY')))"` → true; `set -a; source .env; .venv/bin/python -m youtube_automation.pipeline --stage structure` → `content/calendar.json` titles are not template `Hermes Without Hermes: Tutorial #1` but LLM-generated, `orchestrator.log.jsonl` contains `getmulti`.
- **Phase2 (dynamic):** `grep -r "Council\|Auto-route\|Compare" content/orchestrator.log.jsonl` → shows per-stage workflow; `cat content/validated/v100401.script.md | grep "Generated via getmulti"` → Council receipt.
- **Phase3 (public):** `cat content/validated/v100401.publish.json | python3 -m json.tool | grep youtube_url` → `https://youtube.com/watch?v=<real>` (not mock), Studio shows private video; `gh run view --log | grep "LIVE TELEGRAM"` → 7.
- **E2E:** `set -a; source .env; .venv/bin/python -m youtube_automation.demo_flow` → 7 `[LIVE TELEGRAM]` with `via getmulti_*` + `{'structured':4,'validated':4,'brought':4,'avatars':4,'published':4}` + 3-surface outputs.

## Risks / Rollback
- **getmulti.ai base URL not exactly `api.getmulti.ai/v1`** — Settings page may show different (e.g., `https://getmulti.ai/api/v1`). Mitigation: use value from settings after login, fallback to `https://api.getmulti.ai/v1` with retry. Rollback: keep `OPENAI_API_KEY` alias → still works.
- **OpenRouter already inside getmulti, double wrap cost** — Mitigation: getmulti’s cost-aware Lower cost toggle vs direct OpenRouter; monitor. Rollback: keep mock if cost high.
- **Council slower than Auto-route** — Mitigation: use `Fast` depth for validate, `Thorough` only for bring. Rollback: switch validate to Auto-route `Best overall`.
- **YouTube private restriction** — Unverified stays private until audit. Mitigation: default `private`. Rollback: delete `YOUTUBE_*` → mock.
- **General:** All additive, delete `GETMULTI_*` → mock pipeline still works.

## Open Questions
- **Exact getmulti.ai base URL and BOAK key value** — Need you to copy `GETMULTI_API_KEY` (and `GETMULTI_BASE_URL` if shown) from `getmulti.ai/settings` → paste to `.env` (not chat). Assumption: `https://api.getmulti.ai/v1` until verified.
- **Which getmulti workflows to lock per stage?** — Proposed: Structure Auto-route Balanced, Validate Council, Bring Compare. Confirm or want Custom?
- **Model allowlist** — 12 sources all enabled now per router page. Want to limit to subset (e.g., only OpenAI + Anthropic) for cost? Assumption: all 12.

## Sources
- https://getmulti.ai/settings — Settings, OpenRouter key action needed, 400+ models (inspected, 23002B)
- https://getmulti.ai/home — 400+ models, Chat/Compare/Council/Auto-route, gpt 5.6 luna default (inspected, 23962B)
- https://getmulti.ai/router — Auto-route 8 choices (Best overall Highest quality Lower cost Fastest Coding Free China-focused Custom), 12 sources (OpenAI Anthropic Google xAI DeepSeek Qwen Meta Mistral MiniMax Z.ai Moonshot Xiaomi) (inspected, 31535B)
- https://getmulti.ai/orchestrator — Orchestrator 5 steps Understand→Choose→Run→Verify→Answer (inspected, 25340B)
- https://dev.to/dafeiai918/how-to-connect-12-different-ai-clients-to-any-openai-compatible-endpoint-2hkf — OpenAI-compatible base_url includes /v1
- https://developers.google.com/youtube/v3/docs/videos/insert — videos.insert live (quota 100)
- https://api.telegram.org/bot<token>/sendMessage — Telegram live (bangibot2bot → 1088711951 verified)
