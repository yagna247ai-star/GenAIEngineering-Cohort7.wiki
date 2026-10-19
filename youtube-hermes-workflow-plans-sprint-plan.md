# Sprint Plan — yagna akkisetty YouTube Hermes-free (Option A Free, 6-Agent Maestro)

**Channel:** `yagna akkisetty` `UCqEQ6U1Tg4KdDH-QEbhzP-g` — **Base:** `youtube-hermes-workflow/` — `TELEGRAM LIVE` `bangibot2bot→1088711951` — **Goal:** live `structure→validate→bring→avatar→post` with proper outputs visible (YouTube Studio + Telegram + files + Actions).

**Cadence:** 1-week sprints (Mon-Sun IST), 2 devs max, free tier only. **Velocity:** ~13 story points/sprint (mock pipeline 4/4 already done).

---

## Release Goal

**V1 Live (Sprint 1-2):** Mock → Live YouTube (`videos.insert` private) + Telegram LIVE verified + GitHub Actions green + 3-surface outputs visible via `demo_flow`.
**V2 Polish (Sprint 3):** Avatar live (HeyGen) + self-healing hardening + multi-channel expand.

---

## Epic & Backlog (Prioritized)

### Epic 1 — Make Live (YouTube)
- **US1** Auth helper — `src/youtube_automation/auth.py` + `google-api-python-client` (3 pts)
- **US2** Wire `pipeline.publish()` to real `videos.insert` (snippet,status, privacy:private, resumable) (5 pts)
- **US3** OAuth flow docs + `.env` + GitHub Secrets (2 pts)

### Epic 2 — Deploy Free 24/7
- **US4** Push `youtube-cron.yml` + `gh secret set` 5 secrets + `workflow_dispatch` green (3 pts)
- **US5** Telegram live permanent (already 1088711951, keep live) (1 pt — done)

### Epic 3 — Outputs Properly Visible
- **US6** 3-surface verification: Telegram 7 msgs + `calendar.json` + Studio private video (2 pts)
- **US7** `demo_flow` Maestro one-command live proof (1 pt — done mock, needs live)

### Epic 4 — Reliable / Self-Healing
- **US8** Gate `needs_revision` isolation test + retry/idempotent publish + `orchestrator.log.jsonl` (3 pts)
- **US9** Avatar mock→live toggle (`HEYGEN_API_KEY`, deferred) (2 pts)

---

## Sprint Breakdown

### Sprint 1 — YouTube Live Enable (Oct 6-12) — Goal: Local live publish to Studio private

| ID | Task | Owner | Pts | Done when |
|---|---|---|---|---|
| S1-T1 | `uv add google-api-python-client google-auth-oauthlib` + create `auth.py` InstalledAppFlow | Dev | 3 | `python -m youtube_automation.auth` prints auth URL |
| S1-T2 | Google Cloud Console: Enable YouTube Data API, OAuth consent External + Test user, Desktop Client ID | User + Dev | 2 | `YOUTUBE_CLIENT_ID/SECRET` in `.env` |
| S1-T3 | Run auth flow, save `YOUTUBE_REFRESH_TOKEN` to `.env` (redacted log) | User | 2 | `grep YOUTUBE_REFRESH_TOKEN .env` shows set |
| S1-T4 | Wire `pipeline.publish()` live `videos.insert` + keep `privacy:private` for first 3, mock fallback | Dev | 5 | `pipeline --stage publish` creates `publish.json` with `youtube_url: https://youtube.com/watch?v=<real>` and `via:live_youtube` |
| **Validation** | `set -a; source .env; .venv/bin/python -m youtube_automation.pipeline --stage publish` → Studio shows private video | | | Manual: Studio Content → private |

**Sprint 1 Demo:** One private live video on `yagna akkisetty` Studio, Telegram `[LIVE] Promoter 1` still mock avatar.

### Sprint 2 — Deploy Live + Outputs Visible (Oct 13-19) — Goal: Push to GitHub, see 3 surfaces live

| ID | Task | Owner | Pts | Done when |
|---|---|---|---|---|
| S2-T1 | `gh repo create yagna-youtube-hermes --public --source=. --push` | Dev | 2 | `gh repo view` shows remote |
| S2-T2 | `gh secret set` 5 secrets: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_USER_ID=1088711951`, `YOUTUBE_CLIENT_ID`, `YOUTUBE_CLIENT_SECRET`, `YOUTUBE_REFRESH_TOKEN` | User + Dev | 2 | `gh secret list` shows 5 |
| S2-T3 | `gh workflow run youtube-cron.yml` → green, logs show `[LIVE TELEGRAM] Sent` + `published 4` | Dev | 3 | `gh run view --log` has 7 live entries |
| S2-T4 | 3-surface check: `cat content/telegram.log.jsonl | grep live_telegram` (7), `cat calendar.json | grep published` (4), Studio private video, Actions log | Dev + User | 2 | All 3 surfaces show live |
| **Validation** | `set -a; source .env; .venv/bin/python -m youtube_automation.demo_flow` → 7 `[LIVE TELEGRAM]` + `{'structured':4,'validated':4,'brought':4,'avatars':4,'published':4}` + Studio private |

**Sprint 2 Demo:** End-to-end live Maestro run, outputs visible on phone (Telegram), Studio, local files, Actions — proper flow complete.

### Sprint 3 — Polish & Expand (Oct 20-26) — Goal: Avatar live + self-healing hardening

| ID | Task | Owner | Pts | Done when |
|---|---|---|---|---|
| S3-T1 | Add `HEYGEN_API_KEY` to `.env` + Secrets, flip `create_avatar()` to `heygen create_video` poll→download `.mp4` | Dev | 3 | `avatars/<id>.mp4` real download |
| S3-T2 | Self-healing test: inject 1 bad title (70 chars) → `needs_revision` → re-queue isolation → next `demo_flow` heals to `published` | Dev | 3 | Gate test 3/4 → 4/4 |
| S3-T3 | Expand: split `Clipper+Avatar` to 2 agents if shorts needed (7-agent), or multi-channel `channels.json` | Dev | 2 | `skills/clipper/SKILL.md` exists or `channels.json` array |
| **Validation** | `avatars/*.mp4` exists, `orchestrator.log.jsonl` shows retry, `cat plans/architecture.md` self-healing section verified |

---

## Dependencies & Risks

- **Dep:** Sprint1 needs user Google Cloud clicks (test user). Mitigation: docs `live-setup.md` + screen share.
- **Risk:** YouTube unverified stays `private` until audit — keep `private` for first 3, mock fallback. Rollback: delete `YOUTUBE_*` → mock.
- **Risk:** GitHub Secrets typo → Actions red. Mitigation: `workflow_dispatch` live test. Rollback: local live still works.
- **Capacity:** Free Actions 2,000 min, we use ~24 min/mo — safe.

---

## How to See Outputs Properly (Every Sprint Demo)

1. **Telegram:** Phone `@bangibot2bot` → 7 live msgs per run (`🚀 Maestro started` + 5 agents + `🎉 Flow complete`)
2. **Local:** `cat content/calendar.json | python3 -m json.tool` + `cat content/validated/v100401.script.md` + `cat content/telegram.log.jsonl | tail -n 7` + `cat content/publish_log.jsonl`
3. **YouTube Studio:** `studio.youtube.com/channel/UCqEQ6U1Tg4KdDH-QEbhzP-g` → Content → private video (after Sprint1)
4. **Actions:** `gh run view --log` or GitHub UI → Actions → `youtube-cron.yml` → logs

**One-command live proof (Sprint 2+):**
```bash
set -a; source youtube-hermes-workflow/.env; set +a
youtube-hermes-workflow/.venv/bin/python -m youtube_automation.demo_flow
```

---

## Next Action

Approve this sprint plan → Start **Sprint 1 T1** (`uv add` + `auth.py`). Need your Google Cloud project name to guide OAuth (or I can screen-share and do it with you).

