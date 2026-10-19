# Plan: Make Live and See Outputs Properly — yagna akkisetty (Option A Free)

## Goal
Make the 6-agent Hermes-free YouTube workflow **live** (not mock) for `yagna akkisetty` channel `UCqEQ6U1Tg4KdDH-QEbhzP-g` on Mac Option A (free GitHub Actions) and make **outputs properly visible** — in YouTube Studio, Telegram `@bangibot2bot`, local `content/` files, and GitHub Actions logs — so a `structure→validate→bring→avatar→post` run from `demo_flow` shows as `[LIVE]` end-to-end instead of `[MOCK]`.

User request: “Give me a plan to make it live and see the outputs properly.”

## Success Criteria
- `TELEGRAM_BOT_TOKEN` + `TELEGRAM_USER_ID=1088711951` already live — every Maestro step sends `[LIVE TELEGRAM]` to `@bangibot2bot` (already verified).
- YouTube flips from `mock_youtube` (`https://youtube.com/watch?v=mock_...`, `privacy:private`, `content/*.publish.mock.json`) to **live `videos.insert`** (`https://youtube.com/watch?v=<realId>`, visible in Studio as Private, then Public) after `YOUTUBE_CLIENT_ID/SECRET/REFRESH_TOKEN` added.
- Avatar flips from `mock_avatar` (`avatars/*.json` placeholder) to **live HeyGen** (`avatars/<id>.mp4` real download) after `HEYGEN_API_KEY` added — optional for first live, can stay mock.
- GitHub Actions workflow `youtube-cron.yml` is **pushed and green** on `main` (free 24/7, `workflow_dispatch` + 3 crons), logs show same live outputs.
- User can see outputs properly via 3 surfaces: (1) Telegram live messages, (2) `content/calendar.json` + `content/orchestrator.log.jsonl` + `content/telegram.log.jsonl`, (3) YouTube Studio (private video) + GitHub Actions logs. One command `set -a; source .env; .venv/bin/python -m youtube_automation.demo_flow` proves it.

## Context And Current Facts
- **Current base:** `youtube-hermes-workflow/` — `pipeline.py` (9.3KB, 5 stages, `is_live_youtube()` checks 3 envs, `is_live_avatar()` checks `HEYGEN_API_KEY`, gate `needs_revision` blocks downstream, idempotent), `demo_flow.py` (Maestro orchestrates Scout+Ideator/Sentinel/Scribe/Clipper+Avatar/Promoter, logs to `content/orchestrator.log.jsonl`, notifies Telegram each step), `telegram_client.py` (mock→live via `TELEGRAM_BOT_TOKEN`/`TELEGRAM_USER_ID`, already `is_live()=True` after user sent `Hi` to `@bangibot2bot` → `chat_id=1088711951`, verified `[LIVE TELEGRAM] Sent`), `config.py` (`is_live_*`), `.venv` Python 3.12 (`uv sync` + `UV_CACHE_DIR=/tmp/uv-cache`), `.env.example` (all keys), `.env` currently has only `TELEGRAM_BOT_TOKEN=8950878960:***` + `TELEGRAM_USER_ID=1088711951`, others empty → pipeline runs mock (verified `{'structured':4,'validated':4,'brought':4,'avatars':4,'published':4}` with `avatars/*.json` 5, `content/validated/*.publish.mock.json` mock URLs), `.github/workflows/youtube-cron.yml` exists (3 crons: `0 0 * * *`, `30 3 * * 1`, `30 11 * * 2,5` + `workflow_dispatch`+`push`, secrets `YOUTUBE_*`, `HEYGEN_*`, `TELEGRAM_*`) but **not yet pushed** to remote, `content/calendar.json` 4 published (mock), `data/channel.json` `yagna akkisetty` `UCqEQ6U1Tg4KdDH-QEbhzP-g`, `docs/architecture.md` (self-healing) + `docs/desktop-app-setup.md` + `docs/arb-free-deploy-decision.md` (Option A).
- **External facts inspected:** `https://developers.google.com/youtube/v3/docs/videos/insert` (snippet,status, quota 100/day, unverified stays private until audit, resumable upload), HeyGen `https://docs.heygen.com/reference/create-an-avatar-video-v2` (create video via `avatar_id`/`voice_id`/`script`, poll, download — kept conditional/mock-first due redirect gap, but `heygen` CLI pattern verified via search), Telegram `https://api.telegram.org/bot<token>/sendMessage` (live verified), GitHub Actions `ubuntu-latest` + `setup-python@v5` + `uv` (free 2,000 min, our 3 jobs ~24 min). Prior `all-resources` API (`payloadcms.stayingahead.ai/api/videos` etc.) proved Hermes workflow ground truth.
- **Workspace constraints:** Project-local `.venv` only, never `/tmp`, `uv` managed, `.env` gitignored (hermes config set pattern), `pipeline.py` kept backward compat, `soul.md`/`memory.md` 5 Pillars.

## Constraints And Non-goals
- Must stay **free** (Option A) — no Hostinger KVM2 cost, no paid HeyGen required for first live (avatar can stay mock, YouTube can be live with free OAuth).
- Must keep **mock-first safety** — missing keys → mock, not crash; first 3 YouTube lives stay `private` until user says “go public” (audit rule).
- Must keep **secrets out of chat/git** — `.env` + GitHub Secrets only, redacted logs (`895...***`).
- Must keep **Mac parity** — same command works locally and in Actions (`set -a; source .env; .venv/bin/python -m youtube_automation.demo_flow`).
- Non-goals: Not training custom HeyGen avatar (needs photo/voice consent), not YouTube Analytics, not VPS, not 88k hub import, not rewriting pipeline.

## Key Decisions
1. **YouTube live via `videos.insert` with OAuth Desktop + `YOUTUBE_REFRESH_TOKEN`** — Inspected via `https://developers.google.com/youtube/v3/docs/videos/insert` (quota 100, private restriction). Rejected unofficial libs. Use `google-api-python-client` + `google-auth-oauthlib` resumable upload, store refresh token in `.env` + GitHub Secrets, default `privacy:private` for first 3. Alternative rejected: service account (not supported for uploads).
2. **Avatar stays mock for first live** — Keep `HEYGEN_API_KEY` optional. Reason: HeyGen free trial requires cc and docs redirect prevented full fetch, so keep `mock_avatar` as valid live proof; add live later via `HEYGEN_API_KEY` without code change. Alternative rejected: forcing HeyGen now would block YouTube live demo.
3. **Telegram already live — keep as primary output surface** — `bangibot2bot` → `1088711951` verified `[LIVE]`. Rejected: adding Discord/Slack now (extra scope).
4. **GitHub Actions as 24/7 live runner** — `youtube-cron.yml` with 3 schedules + `workflow_dispatch` + `push`. Secrets `TELEGRAM_*`/`YOUTUBE_*`/`HEYGEN_*` mirror `.env`. Rejected: Hostinger VPS (paid) and local cron only (not 24/7 when lid closed).
5. **Outputs visibility via 3 surfaces, not dashboard build** — (1) Telegram live messages (already 7 per run), (2) local `content/calendar.json` + `orchestrator.log.jsonl` + `telegram.log.jsonl` + `publish_log.jsonl` + `validated/*.script.md`, (3) YouTube Studio private video. Rejected: building custom web dashboard now (extra, not needed to see live).
6. **One-command live proof: `demo_flow`** — Wraps `pipeline` 5 steps + Telegram each step, already used for mock live. Keep as live orchestrator, not new `orchestrator.py` (avoids duplicate).

## Recommended Approach
Make Telegram live permanent (already), then make YouTube live with free OAuth, keep avatar mock, push to GitHub free, and document 3-surface output viewing. Minimal diff: add `youtube-hermes-workflow/.env` YouTube keys + GitHub Secrets + optional `src/youtube_automation/auth.py` helper for refresh token, then one live `demo_flow` run shows `[LIVE TELEGRAM]` + real `youtube.com/watch?v=<id>` + local files + Actions logs.

Phases are linear, each with live verification.

## Work Plan

### Phase 0 — Ground Truth (done, no code)
- Telegram live verified (`getMe` bangibot2bot, `getUpdates` 1088711951, `test` → `[LIVE TELEGRAM]`), pipeline mock 4/4, workflow yml exists.

### Phase 1 — YouTube Live Enable (local, free)
- **Surface:** `src/youtube_automation/auth.py` (new helper, ~50 lines, uses `google-auth-oauthlib` `InstalledAppFlow` for Desktop app, prints `https://accounts.google.com/o/oauth2/auth?client_id=...`, exchanges code for `refresh_token`, writes to `.env`), `requirements` add `google-api-python-client google-auth-oauthlib` via `uv add`.
- **Steps for user:** Google Cloud Console → New Project → Enable YouTube Data API v3 → OAuth consent (External, Test users add self) → Create OAuth Client ID (Desktop) → copy `CLIENT_ID`/`SECRET` → run `set -a; source .env; .venv/bin/python -m youtube_automation.auth` → paste auth URL → authorize → copy code → refresh token auto-saved to `.env` (redacted log).
- **Code change:** `src/youtube_automation/pipeline.py` `publish()` already has `is_live_youtube()` gate + comment `# live YouTube Data API v3 upload would happen here` → wire real `videos.insert` resumable upload (snippet,status,privacy:private) when live, else mock. Keep `privacy:private` for first 3.
- **Owner:** `auth.py` + `pipeline.py` (small edit), `pyproject.toml` deps.
- **Non-code:** Guide user through Cloud Console clicks (docs update to `docs/live-setup.md`).

### Phase 2 — GitHub Actions Live Deploy (free 24/7)
- **Surface:** `youtube-hermes-workflow/.github/workflows/youtube-cron.yml` (already correct) → **push to GitHub** free repo (`git remote add + push`), add Secrets via `gh secret set` or UI: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_USER_ID`, `YOUTUBE_CLIENT_ID`, `YOUTUBE_CLIENT_SECRET`, `YOUTUBE_REFRESH_TOKEN` (optional `HEYGEN_API_KEY`, `OPENROUTER_API_KEY`).
- **Steps:** `gh auth login`, `gh repo create yagna-youtube-hermes --public --source=. --push`, `gh secret set TELEGRAM_BOT_TOKEN --body 895...` etc., then `gh workflow run youtube-cron.yml` or `workflow_dispatch` in UI.
- **Owner:** GitHub CLI/`gh`, no code, just push + secrets.

### Phase 3 — Outputs Properly Visible (3 surfaces, no code)
- **Surface 1 — Telegram (live):** Every Maestro step → `@bangibot2bot` live message (already 7 per run). Verify: phone shows `🚀 Maestro started`, `✅ Scout+Ideator 4`, `✅ Sentinel 4`, `✅ Scribe 4`, `✅ Clipper+Avatar 4`, `✅ Promoter 4`, `🎉 Flow complete`.
- **Surface 2 — Local files (always):** `content/calendar.json` (statuses), `content/validated/<id>.script.md` (full script), `content/validated/<id>.meta.json` (description/tags/thumbnail brief), `avatars/<id>.json` or `.mp4`, `content/validated/<id>.publish.mock.json` or real `{"youtube_url":"https://youtube.com/watch?v=<realId>"}`, `content/orchestrator.log.jsonl` + `content/telegram.log.jsonl` + `content/publish_log.jsonl`. All `cat`able.
- **Surface 3 — YouTube Studio + Actions logs:** After live `publish`, Studio → Content → private video appears (audit link), Actions → workflow run → logs show same live outputs + Telegram `if: always()` notify step.
- **Owner:** No code, just `cat` + UI checks.

### Phase 4 — Avatar Live (optional, deferred)
- Keep mock for first live. When ready, add `HEYGEN_API_KEY` to `.env` + Secrets, `pipeline.create_avatar()` flips to `heygen` `create_video` (avatar_id, voice_id, script). Not required to prove live.

### Dependencies
- Phase1 → Phase2 → Phase3 linear. Phase4 independent.

### PR / Commit Split (if publishing)
- Commit1: `auth.py` + `pyproject.toml` + `pipeline.py` YouTube live wiring + `docs/live-setup.md`
- Commit2: push + GitHub Secrets (no code, just remote)
- Commit3: live verification logs (calendar, telegram.log live entries) — docs only
- Keep `pipeline.py` backward compat, don’t squash.

## Validation Plan
- **Phase1 (YouTube live, highest risk):** `set -a; source .env; .venv/bin/python -m youtube_automation.auth` → prints auth URL, after user authorize `grep YOUTUBE_REFRESH_TOKEN .env | sed 's/.*/REDACTED/'` shows set; then `set -a; source .env; .venv/bin/python -m youtube_automation.pipeline --stage publish` → `content/validated/<id>.publish.json` (not `.mock.json`) with `youtube_url: https://youtube.com/watch?v=<real>` and `via: live_youtube`; manual check: YouTube Studio → private video appears.
- **Phase2 (Actions live):** `gh workflow view` shows `youtube-cron.yml`, `gh secret list` shows 5 secrets, `gh run list --limit 1` shows success, `gh run view --log` contains `[LIVE TELEGRAM] Sent to 1088711951` and `published` 4.
- **Phase3 (outputs properly):** `cat content/telegram.log.jsonl | tail -n 7 | grep live_telegram` → 7 live entries; `cat content/calendar.json | python3 -m json.tool | grep published` → 4; `cat content/validated/v100401.publish.json | python3 -m json.tool | grep youtube_url` → real URL; manual: phone shows 7 Telegram messages, Studio shows video.
- **E2E:** `set -a; source .env; .venv/bin/python -m youtube_automation.demo_flow` → 7 `[LIVE TELEGRAM]` + `{'structured':4,'validated':4,'brought':4,'avatars':4,'published':4}` + 3-surface outputs.

## Risks / Rollback
- **YouTube quota/audit (private restriction)** — Unverified stays private until audit (docs). Mitigation: default `private`, keep mock until audit, free. Rollback: delete `YOUTUBE_*` from `.env` → mock.
- **OAuth consent test user** — External consent needs test user added; free but user must add self. Mitigation: docs step. Rollback: mock.
- **HeyGen not live yet** — Keep mock_avatar, not blocking YouTube live. Rollback: stay mock.
- **GitHub Secrets typo** — Actions fails. Mitigation: `gh secret list` + `workflow_dispatch` live test. Rollback: local live still works.
- **General:** All additive, delete `auth.py` + `YOUTUBE_*` → mock pipeline still works (`pipeline.py` gate).

## Open Questions
- **YouTube channel handle confirmation** — Inferred `@yagnaakkisetty`, not via API. Display only, not blocking live.
- **Avatar source** — HeyGen Video Avatar vs Talking Photo vs real footage; need photo/voice consent. Assumption: keep mock for first live.
- **Niche for yagna akkisetty** — Placeholder Personal/Lifestyle; affects Scout pillars. Assumption: personalize after live verify.

## Sources
- https://developers.google.com/youtube/v3/docs/videos/insert — videos.insert snippet,status quota 100 private restriction (inspected, 16KB)
- https://developers.google.com/youtube/v3/guides/authentication — OAuth 2.0 for TV and Limited-Input Device (Installed App flow)
- https://docs.heygen.com/reference/create-an-avatar-video-v2 — create video (redirect, kept conditional)
- https://api.telegram.org/bot<token>/sendMessage — Telegram sendMessage (verified live bangibot2bot → 1088711951)
- User-pasted Hermes Complete Setup Guide (Nous Research, Hostinger KVM2 STAYINGAHEAD, 3 methods, Telegram BotFather)
- https://assets.skool.com/... — Skool PDF guide (5 Pillars)
- https://payloadcms.stayingahead.ai/api/videos?limit=100 — all-resources Hermes video l1VrD1Sx8AA
