---
name: content-structure
description: Structure YouTube content into pillars, calendar, titles, hooks, and outlines. Use when user says "structure content", "plan videos", "content calendar".
triggers:
  - structure the content
  - plan my channel
  - content pillars
  - video ideas
inputs:
  - niche
  - audience
  - cadence
  - goals
outputs:
  - content/calendar.json
  - titles + hooks + outlines
---

# Skill: Content Structure

## When to Use
User wants to structure/plan channel content. First stage in pipeline. Always runs before validation.

## Procedure
1. Load `memory/user.md` + `memory/memory.md` + `data/channel.json` for niche, audience, voice.
2. Define 3-4 content pillars (e.g., Tutorials, Case Studies, News, Mindset).
3. For next 2 weeks (based on cadence), generate 4-8 video slots: `title` (<=60 chars, curiosity + benefit), `hook` (first 7 seconds), `outline` (Hook → 3 points → CTA), `pillar`, `keywords`, `target_length`.
4. SEO check: title includes primary keyword, no duplicate titles vs memory.md.
5. Write `content/calendar.json` with status `structured`. Do NOT proceed to validation automatically.
6. Update `memory/memory.md` with pillars.

## Validation
- Title length, hook present, pillar assigned. Fail if missing.

## Example Output
```json
{
  "week": "2026-W40",
  "videos": [
    {"id": "v001", "pillar": "Tutorial", "title": "Hermes Without Hermes: Build It Free", "hook": "You don't need $200/mo...", "outline": ["Hook","Pillar1","Pillar2","Demo","CTA"], "keywords": ["Hermes","AI Agent"], "status": "structured"}
  ]
}
```
