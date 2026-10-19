# ARB Analysis — Best Free Deploy Decision for yagna akkisetty YouTube Workflow

**Channel:** yagna akkisetty `UCqEQ6U1Tg4KdDH-QEbhzP-g` — **Goal:** 6-agent Hermes-free `structure→validate→bring→avatar→post` on Mac, 100% free.

## Options Evaluated

| # | Option | Cost | 24/7 | What You Get | Free Limits |
|---|--------|------|------|--------------|-------------|
| **A** | **Mac + GitHub Actions (RECOMMENDED FREE)** — our parity | **$0** | ✅ via Actions | Local `.venv` + mock pipeline + Jobs as GitHub cron | Actions free 2,000 min/mo (Linux), enough for 3 crons × ~2 min = ~24 min/mo |
| B | Hostinger VPS KVM2 | $100/yr (or $80 with STAYINGAHEAD 20%) | ✅ | Real 24/7, Docker, OpenClaw/Paperclip | Paid — rejected for free goal |
| C | Hermes Desktop App binary (Method 3) | $0 app + API costs | ⚠️ only when Mac on | GUI, 88k hub, but same local limit as A | Needs OpenRouter key (pay-per-use) |
| D | Local Mac only (no Actions) | $0 | ❌ when lid closed | Simple, but Jobs miss when sleeping | Not 24/7 — rejected |

## ARB Decision: **A — Mac + GitHub Actions Free**

**Why:**
- Guide’s Method 3 Desktop App and KVM2 VPS both aim for 24/7. **A achieves 24/7 without paying** — GitHub Actions runs `nightly-github-sync`, `weekly-content-structure` (Mon 9AM IST), `daily-publish-queue` (Tue/Fri 5PM IST) even when your Mac sleeps. Local Mac alone (D) fails this.
- Cost: **$0 forever** vs KVM2 $80-100/yr. For yagna akkisetty cadence (2×/week), free Actions quota is <2% used.
- No vendor lock: keeps `.venv` project-local, mock-first (`mock_youtube`/`mock_avatar`) works offline, flips to live only when you add free-tier keys (OpenRouter free credits, YouTube OAuth free, HeyGen free trial).
- Matches Hermes 5 Pillars: Memory `user.md`/`memory.md`, Skills YAML, Soul `soul.md`, Jobs `.agents/crons.json`, Swarm `agents/` — all run in Actions Terminal, Kanban = `calendar.json`.

**Rejected:**
- **B Hostinger:** Best for true 24/7 with Docker, but violates “free” constraint. Keep as optional `docs/hostinger-option.md` if you later want it. 20% code `STAYINGAHEAD` still costs.
- **C Desktop App binary:** Free download but same “only when Mac on” gap as D unless you add Actions — then it’s just A with extra GUI. Use if you love GUI, but not needed for free 24/7.
- **D Local only:** Fails Jobs when Mac sleeps — loses Hermes Jobs 7AM Trend Radar parity.

## Free Deployment Architecture (Method 3 Parity)

```
Mac (dev) — uv venv, pipeline mock, .env gitignored
   ↓ git push
GitHub (free) — Actions runs 3 crons from .agents/crons.json
   ├─ 0 0 * * * → nightly-github-sync (NOAGENT, git push)
   ├─ 0 9 * * 1 Asia/Kolkata → python -m youtube_automation.pipeline --stage structure
   └─ 0 17 * * 2,5 Asia/Kolkata → python -m youtube_automation.pipeline --stage publish
   ↓ mock → live when keys added
YouTube Data API v3 videos.insert (free, quota 100/day, private until audit)
HeyGen free trial / OpenRouter free tier
```

## What to Do Now (Free, 5 mins)

```bash
cd youtube-hermes-workflow
./scripts/setup-desktop.sh              # already green: 4 videos mock
# Go free-live:
# 1. OpenRouter — create free key at openrouter.ai → paste to .env as OPENROUTER_API_KEY
# 2. YouTube — Google Cloud free project → Enable Data API → OAuth Desktop →paste YOUTUBE_CLIENT_ID/SECRET/REFRESH_TOKEN to .env
# 3. Telegram (optional free) — BotFather → token to .env
# 4. Push to GitHub free repo → Add .github/workflows/youtube-cron.yml from template → Actions runs free 24/7
```

**Verification (free):**
```bash
UV_CACHE_DIR=/tmp/uv-cache uv run python -m youtube_automation.pipeline  # expect 4 mock publishes
cat content/calendar.json | python3 -m json.tool
cat .agents/crons.json | python3 -m json.tool
```

## Risks & Mitigations (Free)

- **Actions quota:** 2,000 min free — our 3 jobs use ~24 min/mo → safe 98% headroom.
- **YouTube private restriction:** Unverified inserts stay `private` until audit — we default `private` for first 3 (as guide), mock until you audit → free.
- **HeyGen cost:** Keep `mock_avatar` until you want free trial; no block.
- **Secrets:** `.env` gitignored, never in chat (hermes config set pattern).

## Recommendation

**Deploy A now.** No Hostinger, no payment. You get Method 3 Desktop App experience on Mac + true 24/7 via free GitHub Actions — best free decision per ARB.

If you later want Hostinger KVM2 for heavier load, coupon `STAYINGAHEAD` saves 20%, but not needed to start.

Next: push this repo to GitHub and enable Actions, or tell me your GitHub repo name and I’ll generate the `youtube-cron.yml` for you.
