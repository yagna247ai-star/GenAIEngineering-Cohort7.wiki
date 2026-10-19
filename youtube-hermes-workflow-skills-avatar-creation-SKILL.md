---
name: avatar-creation
description: Create avatar video from validated script. Supports HeyGen, D-ID, or mock render.
triggers:
  - create avatar
  - generate avatar video
  - based on content create avatar
inputs:
  - content/validated/<id>.script.md (status=ready_for_avatar)
  - avatars/config.json (avatar_id, voice_id, provider)
outputs:
  - avatars/<id>.mp4 (or avatars/<id>.mock.mp4 + avatars/<id>.json)
---

# Skill: Avatar Creation

## When to Use
After `content-bring` produces `ready_for_avatar`. Never from unvalidated content.

## Procedure
1. Load script + `avatars/config.json` (provider: heygen | did | mock).
2. Provider logic:
   - **live (heygen/did)**: call API with `avatar_id`, `voice_id`, `script` (strip [VISUAL] cues for TTS, keep for render). Poll until `done`, download to `avatars/<id>.mp4`.
   - **mock (no keys)**: generate `avatars/<id>.json` with `script_preview`, `duration_estimate`, `visual_cues`, and write placeholder `avatars/<id>.mock.mp4` (text file). Set `via: mock_avatar`.
3. Validate: video exists, duration within ±10% of target_length, no API error.
4. Update calendar status `avatar_ready` or `avatar_failed` with reason.
5. If `avatar_failed` → do NOT auto-publish, notify user.

## Config
`avatars/config.json`:
```json
{"provider":"mock","avatar_id":"default","voice_id":"en-IN-male","background":"studio_dark"}
```
Set `HEYGEN_API_KEY` or `DID_API_KEY` in `.env` to go live.

## Principle of Least Privilege
Avatar service gets only script + avatar_id, not YouTube keys.
