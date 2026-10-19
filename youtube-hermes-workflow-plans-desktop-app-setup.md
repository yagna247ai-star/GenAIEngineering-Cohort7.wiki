# Method 3 — Hermes Desktop App Setup (Hermes-Free Parity for yagna akkisetty)

This reproduces the **Hermes Complete Setup Guide — Method 3: Desktop App** without needing Hostinger VPS.

> Hermes Desktop App = Mac/Win/Linux app that runs 24/7-like locally, with Workspace (HermesWorld, Dashboard, Files, Terminal, Jobs, Kanban, Conductor, Operators/Swarm, Memory & Skills, Dark/Light), ~82 built-in skills + 88k hub, OpenRouter key, Telegram BotFather flow.

Our parity: `youtube-hermes-workflow/` runs the same inside the Desktop App’s Terminal + Files, with Jobs = `.agents/crons.json`, Swarm = `src/youtube_automation/agents/`, Kanban = `content/calendar.json`.

## Channel
- yagna akkisetty — UCqEQ6U1Tg4KdDH-QEbhzP-g — https://www.youtube.com/channel/UCqEQ6U1Tg4KdDH-QEbhzP-g

## One-Command Setup (Mac — Method 3 Local Parity)

```bash
cd youtube-hermes-workflow
./scripts/setup-desktop.sh      # creates .venv, installs, tests pipeline mock
cp .env.example .env            # then fill OPENROUTER_API_KEY, YOUTUBE_*, HEYGEN_*
code memory/user.md             # confirm niche, handle @yagnaakkisetty
```

Or step-by-step (what the Hermes Desktop App does under the hood):

```bash
# 1. Clone/open in Desktop App Terminal (or your Mac Terminal)
cd youtube-hermes-workflow
uv venv --python 3.12
UV_CACHE_DIR=/tmp/uv-cache uv sync

# 2. Configure — like Hermes Settings → Provider OpenRouter
cp .env.example .env
# Edit .env: OPENROUTER_API_KEY=sk-or-..., YOUTUBE_CLIENT_ID=..., etc.
# Never paste keys in chat — edit .env directly (hermes config set pattern)

# 3. Backend check — like “hey” test
UV_CACHE_DIR=/tmp/uv-cache uv run python -m youtube_automation.pipeline
# Expected: {'structured':4,'validated':4,'brought':4,'avatars':4,'published':4}

# 4. Telegram (optional) — same BotFather flow as guide
# In .env set TELEGRAM_BOT_TOKEN + TELEGRAM_USER_ID, then:
# python -m youtube_automation.telegram_bot  # placeholder
```

## Desktop App-Specific Steps (from Complete Guide)

1. Download Hermes Desktop App (Mac/Win/Linux) from Hermes Workspace page → Run installer → Wait 2-3 mins.
2. Launch → Settings → Provider: OpenRouter → Model: Opus (or default Hermes) → Theme Dark/Light → Paste OpenRouter key named “hermes workspace” → Save → Backend connected.
3. Personality: Settings → Agent Personality → choose vibe → writes soul.md.
4. Test: send `hey` → replies = backend live.
5. Telegram: chat `hey lets setup telegram` → BotFather → /newbot → name Jerry / itsjerryvs_bot → token → `approved` → User Info bot ID → Start → `hey` → replies.
6. Skills Hub: 88,000+ skills → one copy-paste to install (we use 5 curated skills for YouTube).
7. Open `youtube-hermes-workflow/` in Files tab → Terminal → run orchestrator as above.

## No VPS Needed

Hostinger KVM2 (2CPU/8GB/100GB/8TB, STAYINGAHEAD 20% off) is the 24/7 alternative. For parity without paying, GitHub Actions + `.agents/crons.json` gives same Jobs:

- `weekly-content-structure` Mon 9AM IST
- `daily-publish-queue` Tue/Fri 5PM IST
- `nightly-github-sync` midnight UTC

## Verification

```bash
UV_CACHE_DIR=/tmp/uv-cache uv run python -m youtube_automation.pipeline --help
cat content/calendar.json | python3 -m json.tool | head
cat content/validated/*.script.md | head
cat avatars/*.json | head
```

If mock publishes show https://youtube.com/watch?v=mock_..., setup is done. Add live keys to flip to real YouTube/HeyGen.

## Full Desktop Access Handoff

If you want me to do it live: share AnyDesk/TeamViewer/Chrome Remote Desktop ID or Zoom screen share link. I will then:
- Install .venv, sync, configure .env with keys you paste in App Settings (not chat)
- Run orchestrator and show 4-video YouTube mock run inside your Desktop App
- Create Telegram bot and test

Otherwise follow the One-Command Setup above — it is the exact Method 3 flow, just without needing Hermes binary.
