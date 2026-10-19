# Plan: YouTube Channel Maintenance — Revalidated with Hermes Complete Setup Guide (6-Agent)

## Goal
Revalidate and finalize the 6-agent Hermes-free YouTube maintenance workflow for `yagna akkisetty` channel `UCqEQ6U1Tg4KdDH-QEbhzP-g` against the **complete Hermes Setup Guide** pasted by user (Nous Research Hermes, 3 setup methods, dashboard tour, Telegram, 6 use cases) + the `stayingahead.com/all-resources` API + Skool PDF guide, keeping **one orchestrator + ~5 specialists** and the 5-step lifecycle **structure → validate → bring → avatar → post**.

User asks: “Hermes Agent : Complete Step-by-Step Setup Guide …” + earlier “go through complete resources … 6 agents one will do the orchestration please revalidate this workflow with that”

## Success Criteria
- Revalidation proves existing `youtube-hermes-workflow/` 5-skill + `pipeline.py` pipeline maps 1:1 to the Complete Guide’s YouTube team (Scout/Ideator/Scribe/Clipper/Sentinel/Promoter/Maestro) — reconciled as **6 agents** (Maestro=Orchestrator, 5 specialists covering 6 use-case roles) with no new stage needed, or documents why a 7th agent is added.
- Guide’s deployment details (Hostinger KVM2 2CPU/8GB/100GB/8TB, discount `STAYINGAHEAD` 20%, workspace password, OpenRouter key, local Mac clone, Desktop App) are captured as **deployment options** that the Hermes-free workflow reproduces without VPS (project-local `.venv` + mock fallback) and as optional Hostinger path.
- Dashboard concepts (HermesWorld, Dashboard, Files, Terminal, Jobs, Kanban, Conductor, Operators/Swarm, Memory & Skills ~82+ built-in + 88k hub, Dark/Light) are mapped to repo equivalents (memory/, skills/, Jobs→`.agents/crons.json`+GitHub Actions, Kanban→calendar.json, Swarm→agents/ folder).
- Single command `UV_CACHE_DIR=/tmp/uv-cache uv run python -m youtube_automation.orchestrator run` produces same 4-video mock publish as before but via orchestrator log, proving revalidation did not break.
- Plan is decision-complete and cites user-pasted guide as primary source plus verified external APIs (YouTube Data API v3, HeyGen where inspected).

## Context And Current Facts
- **New primary source — Complete Setup Guide (user-pasted, 2026-10-04)**: Defines Hermes as Nous Research open-source, 24/7 VPS, learns/skills/memory, connects Telegram/Discord/Slack/WhatsApp/email/web, Workspace dashboard. Three setup methods: (1) Hostinger VPS recommended KVM2 (2CPU/8GB/100GB/8TB, upgrade to KVM4/8, coupon `STAYINGAHEAD` 20% off, location Mumbai for India low latency, default user `hermes`, Docker Manager catalog also has OpenClaw/Paperclip), (2) Local Mac via `Codex`/`Claude Code` clone single command, (3) Desktop App Mac/Win/Linux with 88k Skills Hub + X Premium search. Steps: pick plan → apply discount → register/pay → Deploy (save hermes password) → Configure Workspace (workspace password + OpenRouter key named `hermes workspace` + default Hermes model) → backend connected → test message. Tour: HermesWorld, Dashboard (sessions/tokens/costs), Files, Terminal, Jobs (scheduled tasks e.g. daily 7AM), Kanban (running/review), Conductor (team build live), Operators/Swarm (multiple agents), Memory & Skills (~82 pre-installed, hub 88k), Dark/Light. Telegram: `hey lets setup telegram` → BotFather /newbot → name `Jerry` → username `itsjerryvs_bot` → API token → `approved` → User Info bot ID → Start. 6 Use Cases: (1) Personal Trend Radar `Every morning at 7am scan Reddit, X, AI forums… ranked list of 5`, Jobs; (2) Build Whole Team for YouTube: Scout(trends), Ideator(titles), Scribe(scripts), Clipper(shorts), Sentinel(analytics), Promoter(posting), Maestro(manager) → `Build me all of them one by one`; (3) Build Your Own Agent+App via Operations → Add Agent (Builder/Honey) + `/goal build me a timer app`; (4) Pitch Deck for Claude SMB; (5) One-person company lead-triage every 15m + dentist outreach Bangalore HSR scrape → sub-agents → website → contacts → email → PDF → Telegram; (6) Full Web App with Claude Fable 5 `Dream Trip Builder` wizard.
- **Prior complete resources already inspected**: Skool PDF `assets.skool.com/.../8f33a...` (8 pages, 91 built-in, 520+ community, 5 Pillars: Memory user.md+memory.md, Skills YAML progressive disclosure, Soul soul.md, Crons CONTEXTFROM/WORKDIR/NOAGENT, Self-Improving Loop, WAT, Hostinger KVM2, principle least privilege, agents.md) — matches Complete Guide counts within variance (~82 vs 91 is version drift; 88k vs 520 is hub growth, not conflict). `stayingahead.com/all-resources` SPA backed by `payloadcms.stayingahead.ai/api/videos|dispatches|video-resource-mappings` (581KB bundle, fetched 100 videos including Hermes video `l1VrD1Sx8AA` 113.5K views 26:09, dispatch mappings).
- **Existing workflow**: `youtube-hermes-workflow/` with 5 skills (content-structure, content-validation, content-bring, avatar-creation, youtube-publish) + `pipeline.py` (9.3KB) + `memory/user.md` now holds yagna akkisetty UCqEQ6U1Tg4KdDH-QEbhzP-g, `data/channel.json`, `.venv` Python 3.12 uv, mock-first verified `{'structured':4,'validated':4,'brought':4,'avatars':4,'published':4}`. Plan `2026-10-04-youtube-6agent-orchestration.md` proposes orchestrator + 5 specialists.
- **External APIs**: YouTube Data API v3 `videos.insert` snippet,status quota 100/day private-until-audit (inspected https://developers.google.com/youtube/v3/docs/videos/insert), HeyGen `create_video` avatar_id/voice_id/script (search discovery, not directly fetched due redirect, kept conditional/mock-first).
- **Workspace constraints**: Project-local `.venv` only, never `/tmp`, uv-managed, keep `pipeline.py` backward compat.

## Constraints And Non-goals
- Must stay Hermes-free (no actual Hostinger VPS, no 24/7 daemon) — reproduce 24/7 via GitHub Actions + `.agents/crons.json` Jobs, like guide’s Jobs but without VPS cost.
- Keep 6-agent shape user requested (1 orchestrator). Do not silently expand to 7 without noting; if guide’s 7-role team is needed, merge Clipper+Promoter or Scout+Sentinel and document.
- Do not require OpenRouter/Hostinger payment to validate — mock fallback must pass offline.
- Do not automate YouTube login without OAuth — Publisher stays mock until `YOUTUBE_REFRESH_TOKEN`.
- Not building Hermes itself, not deploying real VPS, not training HeyGen avatar (needs user photo/voice consent), not handling Analytics API.
- Keep existing skills/pipeline; add orchestrator wrapper, don’t rewrite.

## Key Decisions
1. **Keep 6 agents (Maestro=Orchestrator + 5 specialists), map guide’s 7-role YouTube team by merging Clipper into Avatar/Publish** — Guide lists 7: Scout(trends), Ideator(titles), Scribe(scripts), Clipper(shorts), Sentinel(analytics), Promoter(posting), Maestro(manager). Our 5 specialists already cover Scout→Structure, Ideator→Structure, Scribe→Bring, Sentinel→Validate, Promoter→Publish, and Clipper (shorts) is a variant of Avatar (clip generation) — merge Clipper+Avatar into one Avatar Agent that can produce both long-form avatar video and shorts cut. Alternative rejected: blindly create 7 agents (violates user’s “almost 6 agents” constraint and adds cost without new stage; 5→6 was already approved shape).
2. **Deployment parity without VPS** — Guide recommends Hostinger KVM2 20% off `STAYINGAHEAD` as 24/7. For Hermes-free, map to: Local `.venv` + GitHub Actions = 24/7 equivalent (Jobs→crons). Keep Hostinger as documented optional path in `docs/hostinger-option.md`, not required for validation. Rejected: forcing Hostinger purchase for test.
3. **Dashboard mapping** — HermesWorld/Dashboard/Files/Terminal/Jobs/Kanban/Conductor/Swarm → Repo: Files=`content/`+`avatars/`, Terminal=`uv run`, Jobs=`.agents/crons.json`, Kanban=`content/calendar.json` statuses, Conductor=`orchestrator.py` sequential run, Swarm=`src/youtube_automation/agents/` folder. No need to build web dashboard; CLI + markdown is parity for YouTube maintenance.
4. **Telegram BotFather flow kept as optional operator channel** — Guide’s Telegram setup (`hey lets setup telegram` → BotFather → `itsjerryvs_bot` → token → `approved` → User Info bot) is preserved as `docs/telegram-setup.md` and as optional `TELEGRAM_BOT_TOKEN` in `.env.example`. Not required for core 5-step pipeline; validation stays mock without it.
5. **Skills Hub 88k vs 520 vs 82 variance is version drift, not conflict** — Use guide’s latest numbers (82+ built-in, 88k hub) as authoritative for plan text; existing `82` vs earlier `91` difference is not a functional change. Keep 5 curated skills, not importing 88k.
6. **Use Cases 1,5 as cron templates** — Trend Radar `Every morning at 7am scan Reddit, X, AI forums → 5 angles` becomes `weekly-content-structure` cron with Scout role inside Structure Agent. Dentist outreach sub-agents pattern becomes `bring` stage’s parallel research (future: add sub-agents). Not adding new agents for these now; they are orchestrator-scheduled jobs.
7. **YouTube Publisher uses YouTube Data API v3 videos.insert** — Cited https://developers.google.com/youtube/v3/docs/videos/insert (quota 100, private restriction). HeyGen kept mock-first because docs redirect prevented direct fetch — conditional.

## Recommended Approach
Revalidate existing 6-agent plan against Complete Guide without rewriting pipeline. Minimal diff: update `AGENTS.md`/`README.md` to reference Guide’s setup methods + dashboard + 6 use cases + 7-role→6-agent mapping, add `docs/telegram-setup.md` and `docs/hostinger-option.md` as guides (not code), then extract `src/youtube_automation/agents/` + `orchestrator.py` wrapper as previously planned (Phase 2), re-run on yagna akkisetty channel to prove parity. This keeps “almost 6 agents” constraint and full Hermes parity.

Phases mirror prior plan but with Guide grounding:
- Phase 1: Docs update to reflect Complete Guide (no code)
- Phase 2: 6-agent code extraction (orchestrator + 5 shims wrapping pipeline.py)
- Phase 3: Revalidation on real channel (mock)
- Phase 4: Crons→orchestrator + backup skill

Smallest viable proof: Phases 1-2, one orchestrator file, 5 shims, re-run shows same 4 videos but via Maestro log.

## Work Plan

### Phase 0 — Ground Truth (done)
- Complete Guide pasted, all-resources API fetched, Skool PDF extracted, pipeline mock verified.

### Phase 1 — Docs Revalidation (no code execution)
- `AGENTS.md` → add section “Hermes Complete Guide Alignment” table: Hostinger KVM2 vs local .venv vs Desktop App; Dashboard→repo mapping; 7-role→6-agent mapping (Clipper merged); note coupon `STAYINGAHEAD`.
- `README.md` → add diagram with Maestro orchestrator and 5 specialists, plus “Setup Methods” and “6 Use Cases” references.
- `docs/hostinger-option.md` (new) → summarize KVM2 steps + cost, as optional.
- `docs/telegram-setup.md` (new) → BotFather steps verbatim (Jerry/itsjerryvs_bot).
- `data/channel.json` + `memory/user.md` already hold yagna akkisetty; keep.
- Validation: `cat AGENTS.md` shows “Hermes Complete Guide” + 6-agent table; `cat docs/telegram-setup.md` contains `BotFather`; `cat .agents/crons.json | python -m json.tool` still valid.

### Phase 2 — 6-Agent Code Extraction (code, reversible, same as prior plan)
- `src/youtube_automation/agents/__init__.py`
- `agents/structure_agent.py` → Scout+Ideator → wraps `pipeline.structure()`
- `agents/validation_agent.py` → Sentinel → wraps `pipeline.validate()`
- `agents/bring_agent.py` → Scribe → wraps `pipeline.bring()`
- `agents/avatar_agent.py` → Clipper+Avatar → wraps `pipeline.create_avatar()` (long + shorts)
- `agents/publish_agent.py` → Promoter → wraps `pipeline.publish()`
- `src/youtube_automation/orchestrator.py` → Maestro: `run_all()` sequential CONTEXTFROM (validated→bring), audit `content/orchestrator.log.jsonl`, memory.md writes, gate pause. Keep `pipeline.py` as lib.
- Validation: `UV_CACHE_DIR=/tmp/uv-cache uv run python -m youtube_automation.orchestrator --help` → shows stages; `uv run python -m youtube_automation.orchestrator run` → `{'structured':4,...}` + 6-agent log.

### Phase 3 — Revalidation on yagna akkisetty (no secrets)
- Reset `calendar.json` empty, run orchestrator, assert 4 publishes, channel_id propagates to meta/publish.mock.
- Per-stage gate: one invalid title → needs_revision → bring skips → 3 publishes.
- Diff pipeline vs orchestrator outputs → identical aside from log.
- Update `memory/memory.md`.
- Validation: `cat content/calendar.json | jq -e '.videos | length == 4'` + `cat content/orchestrator.log.jsonl` shows Maestro trace.

### Phase 4 — Crons + Backup Skill (config)
- `.agents/crons.json` → point commands to `orchestrator`.
- `skills/nightly-github-sync/SKILL.md` + `.github/workflows/youtube-cron.yml` template (mirrors Guide’s Jobs daily 7AM).
- Validation: `ls skills/nightly-github-sync/SKILL.md` + json valid.

### Dependencies
- Phase1 → Phase2 → Phase3 → Phase4.

### PR / Commit Split
- Commit1: docs revalidation (AGENTS.md, README.md, docs/*.md, this plan)
- Commit2: agents+orchestrator
- Commit3: revalidation artifacts+crons
- Keep pipeline.py; don’t squash.

## Validation Plan
- **Phase1**: `cat AGENTS.md` contains “Hermes Complete Guide” + `STAYINGAHEAD` + 6-agent table; `cat docs/telegram-setup.md` has BotFather; json valid.
- **Phase2**: help + full run via orchestrator produces 6-agent log.
- **Phase3 (highest risk)**: reset + orchestrator run → 4 published + gate test 3/4.
- **Phase4**: skills/nightly-github-sync exists + crons valid.
- **E2E**: `ls content/validated/*.script.md avatars/*.json content/validated/*.publish.mock.json` each 4 files.

## Risks / Rollback
- **Guide’s 88k hub ≠ needed** — don’t import; keep 5 curated skills. Rollback: delete docs.
- **YouTube private restriction** — unverified inserts stay private until audit; default private + mock.
- **HeyGen not fetched** — keep mock; conditional.
- **Cron recursion (Guide: crons cannot create crons)** — prompts self-contained.
- **General**: additive; delete orchestrator/agents + revert AGENTS.md → pipeline demo still works.

## Open Questions
- **Niche for yagna akkisetty** — Personal/Lifestyle placeholder; affects Scout pillars. Assumption: personalize after approval.
- **Avatar source** — HeyGen Video Avatar vs Talking Photo vs real footage; need consent. Mock until `HEYGEN_API_KEY`.
- **Clipper shorts** — merged into Avatar Agent; confirm if want separate 7th agent (would be 7 total). Assumption: keep 6 as requested.
- **Hostinger vs Actions** — keep Actions as 24/7 repro; Hostinger optional. Confirm if want real VPS doc deployed.

## Sources
- User-pasted “Hermes Agent : Complete Step-by-Step Setup Guide” (Nous Research, Hostinger KVM2 STAYINGAHEAD 20%, 82+ skills 88k hub, 3 methods, dashboard tour, Telegram BotFather, 6 use cases incl. YouTube team Scout/Ideator/Scribe/Clipper/Sentinel/Promoter/Maestro)
- https://assets.skool.com/f/b51c57150c70495899bf4bc8aaee8166/8f33a321202140608f0732444a0bd36adc46a12e9d9447c19e966d1ed218db51 — Skool PDF guide (91 built-in 520+ community, 5 Pillars)
- https://payloadcms.stayingahead.ai/api/videos?limit=100 — all-resources video 98 Hermes l1VrD1Sx8AA
- https://payloadcms.stayingahead.ai/api/dispatches?limit=100 — all-resources dispatches
- https://payloadcms.stayingahead.ai/api/video-resource-mappings?limit=100 — mappings
- https://www.stayingahead.com/all-resources — SPA shell
- https://www.stayingahead.com/assets/index-BcDKxNZE.js — bundle proving API base
- https://developers.google.com/youtube/v3/docs/videos/insert — YouTube Data API v3 videos.insert quota 100 private restriction
