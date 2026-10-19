---
name: content-validation
description: Validate structured content for facts, policy, brand voice, and YouTube guidelines. Gate before "bring" stage.
triggers:
  - validate content
  - check video ideas
  - approval gate
inputs:
  - content/calendar.json (status=structured)
outputs:
  - content/calendar.json (status=validated or rejected)
  - content/validated/<id>.json with validation report
---

# Skill: Content Validation

## When to Use
After structure, before bringing full assets. Human-in-loop gate.

## Procedure
1. Load each `structured` video from `content/calendar.json`.
2. Run 4 checks:
   a) **Fact Check**: claims verifiable? No hallucinated stats. Flag needs-source.
   b) **Policy**: YouTube Community Guidelines — no hate, misinfo, spam, copyrighted text.
   c) **Brand Voice**: matches `memory/user.md` voice? No "don't do" violations.
   d) **SEO/Title**: <60 chars, 1 keyword, no clickbait without payoff.
3. Score: pass / needs_revision / rejected with reason.
4. For `pass`: set status `validated`, write `content/validated/<id>.json` with validation_report.
5. For `needs_revision`/`rejected`: keep status, write reason, STOP pipeline for that video, notify user, append to `memory/memory.md` under What Failed.
6. Never auto-promote rejected to next stage.

## Rules
- Validation failure blocks avatar + publish. No silent skip.
- If user says "approve" → override to validated and log.

## Output
```json
{"id":"v001","validation":{"status":"pass","checks":{"fact":"pass","policy":"pass","voice":"pass","seo":"pass"},"approved_by":"agent+human","at":"2026-10-04T18:00:00Z"}}
```
