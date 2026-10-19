# Plan: YouTube Channel Maintenance — 6-Agent Hermes-Free Orchestration

## Goal
Maintain `yagna akkisetty` YouTube channel (UCqEQ6U1Tg4KdDH-QEbhzP-g) end-to-end WITHOUT Hermes agent: **structure → validate → bring → avatar → post**, under a **6-agent system** (1 orchestrator + 5 specialists) that mirrors the complete Hermes resource model (Staying Ahead / Nate Herk guide) and runs mock-first, live-flips when keys are added.

User request: "go through complete resources come up with plan for a channel maintenance there are almost 6 agents one will do the orchestration please revalidate this workflow with that"

## Success Criteria
- 6-agent architecture documented and wired: Orchestrator coordinates 5 specialists, each with isolated skill + memory contract, no silent skip.
- Single command `python -m youtube_automation.orchestrator run` executes full pipeline for UCqEQ6U1Tg4KdDH-QEbhzP-g via orchestrator; stage-by-stage also works.
- Each specialist enforces its gate: validation failure blocks avatar/publish; mock fallback when keys missing; `content/calendar.json` status transitions are `structured → validated → ready_for_avatar → avatar_ready → published` and stored in `memory/memory.md`.
- Channel-specific personalization: `data/channel.json` points to real channel, `memory/user.md` holds yagna akkisetty context, crons align to Tue/Fri 18:00 IST.
- Live-ready: adding `HEYGEN_API_KEY` flips Avatar Agent to live; adding `YOUTUBE_CLIENT_ID/SECRET/REFRESH_TOKEN` flips Publisher to `videos.insert`. Verified via YouTube Data API v3 docs.
- Revalidation passes: existing `youtube-hermes-workflow/` demo (4 videos) re-run under new orchestrator with identical outputs + audit log.

## Context And Current Facts
- **Complete Hermes resources inspected**: `assets.skool.com/.../8f33a...` PDF "Hermes Agent: From Zero to Your Own Personal AI Assistant" (Nate Herk, 8 pages, Staying Ahead AI Automation Society Plus). Extracted text via pymupdf: 91 built-in skills, 520+ community skills, 5 Pillars (Memory: user.md+memory.md, Skills: skill.md+YAML progressive disclosure, Soul: soul.md, Crons: CONTEXTFROM/WORKDIR/NOAGENT, Self-Improving Loop), WAT framework, Hostinger VPS Docker, Telegram BotFather, `hermes config set GITHUB_TOKEN`, nightly `nightly-github-sync` skill, principle of least privilege, `agents.md` = project context.
- **Second source**: `hermes-teamos/docs/source-materials/learning-artifact-claude-code.md` (Vaibhav Sisinty "Claude Code Can Build Anything") — confirms plan-mode before build, permission modes, briefing pattern.
- **Current workflow**: `youtube-hermes-workflow/` already scaffolded with 5 skills (`content-structure`, `content-validation`, `content-bring`, `avatar-creation`, `youtube-publish`) + `pipeline.py` orchestrator in `src/youtube_automation/pipeline.py` + `memory/`, `soul.md`, `AGENTS.md`, `.agents/crons.json`, `.venv` (Python 3.12, uv), mock fallback for avatar/youtube, verified run: `{'structured':4,'validated':4,'brought':4,'avatars':4,'published':4}` producing `content/calendar.json`, `content/validated/*.script.md`, `avatars/*.json`, `*.publish.mock.json`. Channel now linked: `data/channel.json` → yagna akkisetty UCqEQ6U1Tg4KdDH-QEbhzP-g (title "yagna akkisetty" confirmed via curl + fetch), `memory/user.md` updated.
- **External APIs researched**: YouTube Data API v3 `videos.insert` — uploads require `snippet,status`, quota 100 uploads/day, unverified projects restricted to private until audit (Revision History 2020-07-28). HeyGen — `create_video` with `avatar_id`, `voice_id`, `script`, poll then download; official docs at developers.heygen.com / docs.heygen.com. Both support mock fallback.
- **Workspace constraints**: Project-local `.venv` required (python-env skill), no system pip, uv-managed. `marketing-pipeline-mvp/.venv` exists separately — do not reuse.
- **Channel fact**: Public fetch of `https://www.youtube.com/channel/UCqEQ6U1Tg4KdDH-QEbhzP-g` returns only generic HTML (YouTube renders via JS), but curl extraction confirms title "yagna akkisetty". Studio URL `https://studio.youtube.com/channel/UCqEQ6U1Tg4KdDH-QEbhzP-g` is user-provided, channel_id is reliable. Niche not yet confirmed — placeholder "Personal / Lifestyle".

## Constraints And Non-goals
- **Constraints**: No Hermes install, no VPS required; must keep 5-pillar contract; mock-first must work offline; secrets never in chat (`.env` gitignored, `hermes config set` pattern); first 3 publishes stay `private` until user says "go public"; stale `memory.md` is #1 bug source → validate memory before publish.
- **Non-goals**: Not building Hermes itself, not deploying VPS/Telegram for this plan (can be added later), not importing private Skool paywalled videos beyond inspected PDF, not handling YouTube Analytics API, not auto-generating HeyGen avatar training (requires user photo/voice consent).
- **Compatibility**: Keep existing `skills/*/SKILL.md` and `pipeline.py` — add orchestrator wrapper, don't break mock demo.

## Key Decisions
1. **6-Agent Topology: 1 Orchestrator + 5 Specialists** — Rejected 1 monolithic agent (violates Hermes "split by vertical/permissions" decision tree: bad pattern mega-agent vs good pattern split agents). Recommended because Hermes guide explicitly warns "one mega-agent with all keys = high confusion, high risk" and decision tree says split when needs different permissions/tools/memory. YouTube stages need different secrets (avatar vs YouTube) and memory slices.
   - Alternative rejected: 5 agents no orchestrator (no single source of truth, crons would duplicate logic).
2. **Orchestrator = `src/youtube_automation/orchestrator.py` + `AGENTS.md`** — Reuses `pipeline.py` functions but adds state machine, `CONTEXTFROM` chaining, audit log, and human-in-loop gates. Not a separate process — aligns with Hermes crons: fresh isolated session per cron, results sent back to original chat.
3. **Skill-per-Agent, 1:1 mapping** — Each specialist owns exactly one `skills/<name>/SKILL.md` (already exists). Progressive disclosure: orchestrator loads only skill name + inputs/outputs, specialist loads full skill. Prevents context bloat (Hermes guide).
4. **Live-first, mock-fallback per agent** — Avatar specialist checks `HEYGEN_API_KEY`/`DID_API_KEY`; Publisher checks `YOUTUBE_CLIENT_ID/SECRET/REFRESH_TOKEN`. If missing, writes `*.mock.json` + `via: mock_*` and still updates calendar. Ensures offline validation and tests pass.
5. **Memory Contract: Shared `memory.md` + Isolated Skill State** — All agents read `memory/user.md` + `memory/memory.md` at session start; only Orchestrator writes `What Works/What Failed/Learnings` to avoid races. Specialists append to `content/calendar.json` status only for their stage.
6. **YouTube Publisher uses YouTube Data API v3 `videos.insert` with `snippet,status`** — Inspected via `https://developers.google.com/youtube/v3/docs/videos/insert` (quota 100/day, private restriction for unverified projects). Rejected unofficial uploader libs that scrape. `google-api-python-client` + resumable upload for live path.
7. **Avatar uses HeyGen v2 `create_an_avatar_video`** — Inspected via search results pointing to `https://docs.heygen.com` / `https://developers.heygen.com`. Rejected D-ID as primary but kept as fallback provider flag. Mock fallback generates placeholder mp4 + json.
8. **Cron = GitHub Actions + `.agents/crons.json`** — Maps to Hermes crons: `WORKDIR=youtube-hermes-workflow`, `CONTEXTFROM` for bring→avatar chaining, `NOAGENT` for nightly-github-sync. Rejected Hostinger VPS cron for now (can be added without code change).
9. **Validation Gate Blocks Downstream** — `content-validation` specialist is hard gate; orchestrator refuses to call `bring`/`avatar`/`publish` for `needs_revision`/`rejected`. Human override via `approve` command logs to memory.

## Recommended Approach
Revalidate current 5-stage pipeline against 6-agent spec, then promote `pipeline.py` to orchestrator + 5 thin specialist wrappers that delegate to existing skill logic. No new vendor, no rewrite: add `orchestrator.py` that imports `pipeline.py` functions as agent actions, adds state machine, audit trail, and explicit `via` logging. Update `AGENTS.md` to document 6-agent topology, update `.agents/crons.json` to call orchestrator, and add `docs/validation.md` checklist. Keep mock demo green throughout.

Phases:
- Phase 1: Document 6-agent architecture (this plan + updated AGENTS.md)
- Phase 2: Extract 5 specialists into `src/youtube_automation/agents/` + `orchestrator.py` wrapper (preserves `pipeline.py` for backward compat)
- Phase 3: Revalidate with existing channel data (yagna akkisetty) — run orchestrator full and per-stage, diff outputs
- Phase 4: Wire crons to orchestrator and add nightly backup skill doc

Smallest viable proof: Phase 2 + 3 — one file `orchestrator.py` + 5 agent shims, re-run shows same 4 videos but via 6-agent calls with orchestrator audit log.

## Work Plan

### Phase 0 — Ground Truth (done, no code)
- Owners: Hermes resources (PDF), channel fetch, existing workflow files
- Done: PDF extracted (8 pages), channel_id verified (UCqEQ6U1Tg4KdDH-QEbhzP-g, title "yagna akkisetty"), pipeline mock run verified.

### Phase 1 — Update Architecture Docs (1 file, no code execution)
- `AGENTS.md` → rewrite to 6-agent section: list Orchestrator + 5 specialists, their owned skill, inputs/outputs, owned secrets, and `CONTEXTFROM` flow.
- `README.md` → add 6-agent diagram and "Talk like Hermes" examples per agent.
- `.agents/crons.json` → keep but document that orchestrator is caller.
- Validation: `cat AGENTS.md` shows 6-agent table, `cat .agents/crons.json` still valid JSON.

### Phase 2 — 6-Agent Code Extraction (code, reversible)
- `src/youtube_automation/agents/__init__.py`
- `src/youtube_automation/agents/structure_agent.py` → wraps `pipeline.structure()`, owns `skills/content-structure`, reads `memory/user.md`, writes `calendar.json:structured`
- `src/youtube_automation/agents/validation_agent.py` → wraps `pipeline.validate()`, owns `skills/content-validation`, gate logic
- `src/youtube_automation/agents/bring_agent.py` → wraps `pipeline.bring()`, owns `skills/content-bring`
- `src/youtube_automation/agents/avatar_agent.py` → wraps `pipeline.create_avatar()`, owns `skills/avatar-creation`, checks `HEYGEN_API_KEY`
- `src/youtube_automation/agents/publish_agent.py` → wraps `pipeline.publish()`, owns `skills/youtube-publish`, checks YouTube creds, uses `videos.insert` contract
- `src/youtube_automation/orchestrator.py` → state machine: `run_all()` → sequential calls with `CONTEXTFROM` (validated ids → bring), audit log to `content/orchestrator.log.jsonl`, `memory.md` writes, human gate pause, `run --stage X` dispatch. Keeps `pipeline.py` as library (no deletion) for backward compat.
- `src/youtube_automation/config.py` → no change (already has `is_live_*`)
- Validation: `UV_CACHE_DIR=/tmp/uv-cache uv run python -m youtube_automation.orchestrator --help` succeeds; `uv run python -m youtube_automation.orchestrator run` produces same 4 mock publishes as pipeline but via orchestrator log.

### Phase 3 — Revalidation on Real Channel (no secrets needed)
- Reset `content/calendar.json` to empty, run orchestrator with `data/channel.json` = yagna akkisetty, assert `channel_id` propagates to `*.meta.json` and `publish.mock.json`.
- Per-stage: run orchestrator `--stage structure` → validate → bring → avatar → publish, assert status transitions and that `validation` failure blocks next stage (inject one failing title, confirm blocked).
- Cross-check: diff `pipeline.py` vs `orchestrator.py` outputs for same inputs → identical aside from audit log.
- Update `memory/memory.md` with revalidation stamp.
- Validation: `cat content/calendar.json | jq .videos[].status` shows `published` for all 4; `cat content/orchestrator.log.jsonl` shows 6-agent trace.

### Phase 4 — Crons + Backup Skill (config only)
- `.agents/crons.json` → change commands from `python -m youtube_automation.pipeline` to `python -m youtube_automation.orchestrator` with `--stage` and `contextFrom`.
- Add `skills/nightly-github-sync/SKILL.md` (mirrors Hermes guide: daily sync skill) and `.github/workflows/youtube-cron.yml` template (optional, not executed in plan validation).
- Validation: `cat .agents/crons.json | python -m json.tool` valid; `ls skills/nightly-github-sync/SKILL.md` exists.

### Dependencies
- Phase 1 → Phase 2 → Phase 3 → Phase 4 linear. Phase 1 is docs-only so can be approved before code.

### PR / Commit Split (if publishing)
- Commit 1: docs (AGENTS.md, README.md, this plan file) — no code
- Commit 2: agents + orchestrator (Phase 2)
- Commit 3: revalidation artifacts + crons (Phases 3-4)
- Do not squash; publish in order per plan skill.

## Validation Plan
- **Phase 1**: `cat youtube-hermes-workflow/AGENTS.md` contains "6-Agent" + table of Orchestrator + 5 specialists with skill mapping; `cat .agents/crons.json | python -m json.tool` succeeds.
- **Phase 2**: `UV_CACHE_DIR=/tmp/uv-cache uv run python -m youtube_automation.orchestrator --help` → shows `run`, `--stage {structure,validate,bring,avatar,publish}`; `uv run python -m youtube_automation.orchestrator run 2>&1 | tail` → `{'structured':4,...}` and `content/orchestrator.log.jsonl` has 6 entries.
- **Phase 3 (highest risk)**: Reset + run orchestrator full mock: `echo '{"week":"2026-W40","generated_at":"...","status":"empty","videos":[]}' > content/calendar.json && UV_CACHE_DIR=/tmp/uv-cache uv run python -m youtube_automation.orchestrator run && cat content/calendar.json | jq -e '.videos | length == 4 and (.[].status == "published")'` + per-stage gate test: create one invalid title (>60 chars) → `validate` marks `needs_revision` → `bring` skips it → `avatar`/`publish` counts 3 not 4.
- **Phase 4**: `ls skills/nightly-github-sync/SKILL.md` and `python -m json.tool .agents/crons.json` both succeed.
- **E2E black-box**: `UV_CACHE_DIR=/tmp/uv-cache uv run pytest -q` if tests added, else `ls content/validated/*.script.md avatars/*.json content/validated/*.publish.mock.json` each has 4 files.

## Risks / Rollback
- **Risk: YouTube quota / private restriction** — Unverified `videos.insert` stays private until audit (docs). Mitigation: default `private`, mock fallback, and docs warn. Rollback: keep mock, don't request audit until 3-video approval.
- **Risk: HeyGen cost / avatar training consent** — Requires user photo/voice. Mitigation: mock avatar until `HEYGEN_API_KEY` + explicit avatar_id. Rollback: stay mock.
- **Risk: Over-permissive orchestrator writes `memory.md`** — Mitigation: only orchestrator writes memory, specialists write only calendar slice. Rollback: revert to `pipeline.py` (kept).
- **Risk: Cron recursion (Hermes guide: crons cannot create crons)** — Mitigation: cron prompts self-contained, `orchestrator.py` checks not called from cron session recursively. Rollback: remove cron, keep manual `run`.
- **Rollback general**: All phases additive; delete `orchestrator.py` + `agents/` and revert `AGENTS.md` → original `pipeline.py` demo still works. No secrets migrated.

## Open Questions
- **Q1: Niche for yagna akkisetty** — Placeholder "Personal / Lifestyle" used. Need user confirmation: Lifestyle/Vlog vs Education vs AI? Affects pillars (Tutorial/Case Study vs Daily Vlog/Mindset) and `memory/user.md` voice. Assumption: personalize after approval, not blocking plan.
- **Q2: Avatar source** — Use HeyGen Video Avatar (needs no image) vs Talking Photo (needs portrait) vs real footage? Need user photo/voice consent for live. Assumption: mock until user provides `HEYGEN_API_KEY` + avatar choice.
- **Q3: Publish cadence and privacy** — Current `Tue,Fri 18:00 IST` and `private` for first 3. Confirm if want `public`/`scheduled` immediately. Assumption: keep `private` gate.
- **Q4: Channel handle** — Inferred `@yagnaakkisetty`, not verified via API. Confirm handle. Not blocking — `data/channel.json` handle is display only.

## Sources
- https://assets.skool.com/f/b51c57150c70495899bf4bc8aaee8166/8f33a321202140608f0732444a0bd36adc46a12e9d9447c19e966d1ed218db51 — Hermes Agent guide PDF (Nate Herk, 8 pages, 91 skills, 520+ community, 5 pillars, WAT, Hostinger Docker, nightly-github-sync)
- https://github.com/akhilkumar-git/hermes-teamos/blob/HEAD/docs/source-materials/learning-artifact-claude-code.md — Vaibhav Sisinty Claude Code artifact
- https://developers.google.com/youtube/v3/docs/videos/insert — YouTube Data API v3 videos.insert (quota 100/day, private restriction, snippet,status)
- Search discovery for HeyGen (developers.heygen.com / docs.heygen.com) — not directly fetched due to redirect, kept conditional; Avatar skill kept mock-first to avoid unverified claim.
