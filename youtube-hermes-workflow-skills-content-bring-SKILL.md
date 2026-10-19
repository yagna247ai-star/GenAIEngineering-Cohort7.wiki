---
name: content-bring
description: Bring proper content — research, full script, description, tags, thumbnail brief. Use after validation passes.
triggers:
  - bring the content
  - create script
  - fetch proper content
inputs:
  - content/validated/<id>.json (status=validated)
outputs:
  - content/validated/<id>.script.md
  - content/validated/<id>.meta.json (description, tags, thumbnail brief, chapters)
---

# Skill: Content Bring (Proper Content Assembly)

## When to Use
Only for `validated` videos. This is the heavy research + writing stage.

## Procedure
1. Load validated entry + `memory/user.md` voice.
2. Research: use search/web tools for 2-3 primary sources per video (if new topic). Cite sources in script footer.
3. Write full script:
   - Structure: Cold Hook (0-7s) → Intro (15s) → 3 Value Blocks → CTA → Outro
   - Word count: ~150 words/min × target_length
   - Include `[VISUAL]` and `[B-ROLL]` cues for avatar stage
4. Generate `meta.json`:
   - `description` (first 2 lines hook + 3 paragraphs + chapters + links)
   - `tags` (3-5 keywords from calendar + 2 long-tail)
   - `thumbnail_brief` ("Face + big text: 'FREE HERMES' + arrow + dark bg")
   - `chapters` timestamps
5. SEO: description contains primary keyword in first 100 chars.
6. Save `content/validated/<id>.script.md` + `content/validated/<id>.meta.json`, set status `ready_for_avatar`.
7. Append source list to memory.md learnings.

## Guardrails
- No plagiarism. Synthesize, don't copy.
- If research fails → mock with flagged `needs_source` and block avatar.

