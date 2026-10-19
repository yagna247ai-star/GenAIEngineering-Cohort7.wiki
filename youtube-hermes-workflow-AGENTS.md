# YouTube Hermes-Free Workflow — AGENTS.md
# Project-level context file (Hermes `agents.md` / Claude `claude.md` equivalent)

## Project Goal
Maintain a YouTube channel end-to-end WITHOUT Hermes agent:
Structure → Validate → Bring → Avatar → Post, with self-improving memory/skills/crons.

## How I Work (as your Hermes)
- I load `memory/user.md` + `memory/memory.md` + `soul.md` every session.
- Skills are in `skills/<name>/SKILL.md` with YAML frontmatter (progressive disclosure).
- Crons are in `.agents/crons.json` and GitHub Actions `.github/workflows/youtube-cron.yml` — natural language: "Every Monday 9 AM do X".
- I push nightly to GitHub as backup.

## Directory Contract
```
youtube-hermes-workflow/
├── memory/user.md          # who you are, channel niche, style
├── memory/memory.md        # durable channel context, past videos, learnings
├── soul.md                 # personality
├── skills/*/SKILL.md       # procedural memory (5 skills)
├── src/youtube_automation/ # Python pipeline (orchestrator + tools)
├── content/calendar.json   # structured content plan
├── content/validated/      # validated scripts
├── avatars/                # generated avatar renders
├── .env.example            # keys: OPENAI, YOUTUBE, HEYGEN/D-ID
├── .agents/crons.json      # cron definitions
└── data/channel.json       # channel id, niche, audience
```

## Rules
- Never paste secrets in chat. Use `config set KEY <value>` pattern → writes to `.env` (gitignored).
- When user repeats instruction twice → create/update a skill.
- When validation fails → stop pipeline, ask human, save learning to memory.md.
- All 5 stages must pass before publish. No silent skip.

## The 5-Stage Pipeline
1. STRUCTURE  → `skills/content-structure` → topic pillars → titles, hooks, outline → `content/calendar.json`
2. VALIDATE   → `skills/content-validation` → fact-check, policy, brand voice, YouTube guidelines → approval gate
3. BRING      → `skills/content-bring` → research, script, thumbnail brief, SEO, assets
4. AVATAR     → `skills/avatar-creation` → generate avatar video from validated script (HeyGen/D-ID/mock)
5. POST       → `skills/youtube-publish` → YouTube Data API v3 upload, description, tags, schedule
