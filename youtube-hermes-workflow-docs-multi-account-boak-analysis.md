# Multi-Account + BOAK Key Analysis for YouTube Hermes Workflow

**User statement:** “I have a multi-account which is already operational behind the multi-account. I need to use that same BOAK key for this Hermes workflow.”

**Interpretation (BOAK = Bring-Own-API-Key gateway key):** You run a unified LLM gateway (e.g., OpenRouter / LiteLLM / custom proxy) where one `BOAK` key routes to many models/accounts (Mistral, Groq, OpenAI, Anthropic, etc.). You want the *same* BOAK key to power the Hermes-free YouTube workflow across multiple YouTube channels/workspaces, not a new per-channel key.

> No `BOAK` literal found in repo (grep confirms) — this doc treats BOAK as your existing unified LLM gateway key (same pattern as `OPENROUTER_API_KEY=sk-or-...` in BaseCamp).

---

## 1. Current Architecture (Single-Account Assumption)

- **Single channel:** `data/channel.json` → `UCqEQ6U1Tg4KdDH-QEbhzP-g` (yagna akkisetty)
- **Single LLM key:** `OPENAI_API_KEY=` in `youtube-hermes-workflow/.env.example` → read by `is_live_youtube()` / `is_live_avatar()` in `src/youtube_automation/config.py`
- **Single Telegram bot:** `TELEGRAM_BOT_TOKEN` + `TELEGRAM_USER_ID=1088711951` (bangibot2bot LIVE)
- **Pipeline:** `pipeline.py` gate `if not is_live_youtube(): mock` — no per-channel loop, one `content/calendar.json`

This is **Option A free** (Mac `.venv` + GitHub Actions) with mock-first.

---

## 2. Multi-Account Reality (What You Already Have Operational)

Your operational multi-account likely is:

- **LLM gateway (BOAK):** One key → many models. Example you already use: `BaseCamp1-EnvironmentSetup/3_api_keys.md` lists 5 providers (Mistral, Groq, OpenRouter, Serper, HF) — BOAK collapses them to one `OPENROUTER_API_KEY` that can call any.
- **YouTube multi-channel or multi-workspace:** Each channel has its own `YOUTUBE_CLIENT_ID/SECRET/REFRESH_TOKEN` (OAuth per channel), but *LLM* is shared.
- **Telegram multi-tenant:** One bot can serve many `chat_id`s or many bots behind same BOAK.

**Implication:** The YouTube workflow must become **multi-tenant on the write side (YouTube/Telegram) while sharing the read/inference side (LLM BOAK).** Same BOAK key ≠ same YouTube OAuth.

---

## 3. What Needs to Be Configured for YouTube Hermes Workflow

### A. LLM — Reuse Same BOAK Key (1 key, not N)

| File | Change | Value |
|---|---|---|
| `youtube-hermes-workflow/.env` | `OPENAI_API_KEY=` or `OPENROUTER_API_KEY=` | **Your BOAK key** (same as multi-account gateway) — e.g., `sk-or-...` |
| `src/youtube_automation/config.py` | Add alias `def is_live_llm(): return bool(os.getenv("BOAK_API_KEY") or os.getenv("OPENROUTER_API_KEY") or os.getenv("OPENAI_API_KEY"))` | Reads BOAK first |

- **No per-channel LLM key.** All 5 agents (Scout/Ideator/Sentinel/Scribe/Promoter) share BOAK. Model selection via `model="mistralai/..."` param, not key.
- **.env.example update:** Add `BOAK_API_KEY=` line (alias) — see patch below.
- **Secrets:** GitHub Actions `OPENROUTER_API_KEY` Secret = same BOAK key.

### B. YouTube — Per-Channel OAuth (Still Needed)

BOAK does **not** replace YouTube OAuth. For each channel:

- Google Cloud → one Project can have many OAuth clients, or reuse one client across channels but **each channel needs its own `REFRESH_TOKEN`** (authorize each channel’s Google account via `python -m youtube_automation.auth --channel <id>`).
- **New structure:** `data/channels.json` (array) instead of single `channel.json`:

```json
[
  {"channel_id":"UCqEQ6U1Tg4KdDH-QEbhzP-g","handle":"@yagnaakkisetty","refresh_token_env":"YOUTUBE_REFRESH_TOKEN_YAGNA"},
  {"channel_id":"UCxxxx...","handle":"@second","refresh_token_env":"YOUTUBE_REFRESH_TOKEN_SECOND"}
]
```

- Pipeline then loops: `for ch in channels: os.environ["YOUTUBE_REFRESH_TOKEN"]=os.getenv(ch["refresh_token_env"]) → publish()`
- **Current single-channel fallback:** If `channels.json` missing, use existing `data/channel.json` — no break.

### C. Telegram — Same Bot, Multi-Chat

- Keep `TELEGRAM_BOT_TOKEN` (bangibot2bot) same BOAK-style single bot.
- For multi-account routing: store `TELEGRAM_USER_ID` as comma list or `telegram_chats.json` `{"yagna":"1088711951","second":"..."}`
- Notify per channel: `telegram_client.send_message(chat_id=ch["telegram_id"], text=summary)` — one bot, many chats.

### D. Storage — Per-Channel Isolation for Self-Healing

- `content/<channel_id>/calendar.json`, `content/<channel_id>/validated/`, `avatars/<channel_id>/` — prevents one channel’s `needs_revision` from blocking another’s `published`.
- Orchestrator log adds `channel_id` field for audit (`content/orchestrator.log.jsonl`).

### E. Scaling / Rate Limits

- **LLM BOAK:** One key → shared quota. For 4 videos × 5 stages × 2 calls = ~40 LLM calls/run — well within free tier. If multi-channel × N, add `OPENROUTER_API_KEY` rate-limit handling (429 retry in `config.py`).
- **YouTube:** 100 `videos.insert`/day per OAuth client — shard by channel or request quota increase if >100.
- **GitHub Actions:** 2,000 min free — multi-channel multiplies by N (e.g., 3 channels × 24 min = 72 min/mo still safe).

---

## 4. Configuration Checklist (What You Can Look For / Do)

**To reuse your BOAK:**

- [ ] Copy BOAK key into `youtube-hermes-workflow/.env` as `BOAK_API_KEY=sk-or-...` (or `OPENROUTER_API_KEY`) — same value as your operational multi-account gateway
- [ ] Add same to GitHub Secrets: `gh secret set BOAK_API_KEY` (and `OPENROUTER_API_KEY` alias)
- [ ] Verify: `set -a; source .env; .venv/bin/python -c "import os; print('BOAK live:', bool(os.getenv('BOAK_API_KEY')))"`
- [ ] Keep `TELEGRAM_BOT_TOKEN/USER_ID` as is (already live)
- [ ] For each extra YouTube channel: run `python -m youtube_automation.auth --channel <new_id>` → new `YOUTUBE_REFRESH_TOKEN_<NAME>` → add to `data/channels.json` + `.env` + GitHub Secrets
- [ ] Test multi-channel dry run: `python -m youtube_automation.demo_flow --channels data/channels.json` → expect 4 videos per channel, Telegram 7×N messages

**Files to inspect:**

- `youtube-hermes-workflow/.env.example` — add BOAK line (patch below)
- `youtube-hermes-workflow/src/youtube_automation/config.py` — add `is_live_llm()` alias
- `youtube-hermes-workflow/data/channel.json` → migrate to `data/channels.json` when ready
- `youtube-hermes-workflow/.github/workflows/youtube-cron.yml` — add `BOAK_API_KEY` to env

---

## 5. Minimal Patch (So Same BOAK Works Now)

`.env.example` add:

```ini
# LLM — BOAK unified gateway (same as your multi-account)
BOAK_API_KEY=
OPENROUTER_API_KEY= # alias for BOAK
OPENAI_API_KEY=     # alias for BOAK
```

`config.py` add:

```python
def is_live_llm() -> bool:
    return bool(os.getenv("BOAK_API_KEY") or os.getenv("OPENROUTER_API_KEY") or os.getenv("OPENAI_API_KEY"))

def llm_key() -> str:
    return os.getenv("BOAK_API_KEY") or os.getenv("OPENROUTER_API_KEY") or os.getenv("OPENAI_API_KEY") or ""
```

No other code must change to be BOAK-ready — pipeline already mock-first, will flip to live when key present.

---

## 6. Risks

- **BOAK key leak across channels:** One key compromise = all channels. Mitigation: scope BOAK to inference only, keep YouTube OAuth separate, rotate via gateway.
- **Quota sharing:** Multi-channel × LLM calls share BOAK quota — monitor via gateway dashboard.
- **YouTube OAuth still per-channel:** BOAK does not bypass Google OAuth — each channel still needs its refresh token.

---

## 7. Next Step

Tell me your BOAK provider (OpenRouter, LiteLLM proxy, custom?) and how many YouTube channels you want to run — I’ll generate `data/channels.json` + patched `config.py`/`.env.example` and verify `demo_flow` with your BOAK key live.
