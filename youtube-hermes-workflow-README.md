# YouTube Channel — Hermes-Free Workflow
**Your Hermes, without Hermes.** 5-stage pipeline that maintains your YouTube channel end-to-end.

> Built from Vibhav Sisinty / Staying Ahead Hermes Agent guide (`Hermes Agent: From Zero to Your Own Personal AI Assistant` by Nate Herk) — rebuilt with Muse + Python, no Hermes agent, no VPS required.

## Workflow

```
STRUCTURE → VALIDATE → BRING → AVATAR → POST
   ↓           ↓         ↓        ↓       ↓
 calendar   gate 4   script+   HeyGen  YouTube
  .json    checks  meta.json  /D-ID   Data API v3
                     + SEO   mock→live mock→live
```

Each stage is a **Skill** (`skills/*/SKILL.md` with YAML frontmatter, progressive disclosure) + code in `src/youtube_automation/pipeline.py`.

## 5 Pillars (Hermes-parity)

| Pillar | Hermes | This Repo |
|---|---|---|
| Memory | `user.md` + `memory.md` | `memory/user.md` + `memory/memory.md` |
| Skills | `skill.md` | `skills/*/SKILL.md` |
| Soul | `soul.md` | `soul.md` |
| Crons | `crons` in Hermes | `.agents/crons.json` + GitHub Actions |
| Loop | auto-learn | `memory.md` updates after each stage |

## Quick Start (I'm your Hermes — tell me what to do)

### 1. Fill who you are (30 sec)
```bash
code memory/user.md      # channel name, niche, audience, voice
code data/channel.json   # channel_id, handle, privacy
cp .env.example .env     # leave empty for mock, fill for live
```

### 2. Run the pipeline (mock mode works offline)
```bash
# One command — does all 5 stages mock-to-publish
python -m youtube_automation.pipeline

# Or stage by stage (Hermes-style: "structure the content" → "validate" → etc.)
python -m youtube_automation.pipeline --stage structure
python -m youtube_automation.pipeline --stage validate
python -m youtube_automation.pipeline --stage bring
python -m youtube_automation.pipeline --stage avatar
python -m youtube_automation.pipeline --stage publish
```

Check outputs:
```bash
cat content/calendar.json
cat content/validated/v*.script.md
cat avatars/*.json
cat content/validated/*.publish.mock.json
```

### 3. Go live (when ready)
- **Avatar**: Add `HEYGEN_API_KEY` to `.env` → provider flips from `mock` to `heygen` live
- **YouTube**: Create OAuth app (Google Cloud → YouTube Data API v3), run `python -m youtube_automation.auth` to get `YOUTUBE_REFRESH_TOKEN`, add to `.env` → `publish` flips to live upload (default `private` for first 3 videos)
- **LLM**: Add `OPENAI_API_KEY` for real research/script generation

### 4. Crons (like Hermes: "Every Monday at 9 AM do X")
Configured in `.agents/crons.json`:
- `nightly-github-sync` — midnight UTC → `git push`
- `weekly-content-structure` — Mon 9 AM IST → structure next week
- `daily-publish-queue` — Tue/Fri 5 PM IST → publish `avatar_ready` videos

Install as GitHub Actions or local cron:
```bash
# GitHub Actions: copy .agents/crons.json → .github/workflows/youtube-cron.yml (template included)
# Local: crontab -e and add: 0 9 * * 1 cd /path/to/youtube-hermes-workflow && python -m youtube_automation.pipeline --stage structure
```

## Talk to me like Hermes

- "Structure my content for next week" → I run `structure`
- "Validate these titles" → I run `validate` gate
- "Bring the proper content for v001" → I research + script
- "Create avatar for v001" → I call HeyGen/D-ID or mock
- "Post v001 to YouTube as private" → I upload via API
- "Chuck that in memory" → I update `memory/memory.md`
- "Every Monday at 6 AM do X" → I create a cron in `.agents/crons.json`

## Security (Hermes pattern)
- Never paste keys in chat — edit `.env` directly (gitignored)
- `YOUTUBE_REFRESH_TOKEN` via `hermes config set` pattern
- Principle of least privilege: avatar service never sees YouTube keys
- Nightly backup cron mirrors Hermes private GitHub repo pattern

## What You Get
- `skills/` — 5 reusable skills you can edit or move between agents
- `memory/` — durable channel brain that grows
- Mock-first: works without any API keys, flips to live when keys added
- No vendor lock: move `skills/` + `memory/` to any agent (Claude Code, Muse) — same GitHub repo sync pattern Hermes uses

## Next
Tell me your channel name, niche, and upload cadence — I'll structure your first 4 videos right now.
