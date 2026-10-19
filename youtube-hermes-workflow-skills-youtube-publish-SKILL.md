---
name: youtube-publish
description: Post validated avatar video to YouTube via Data API v3. Final gate.
triggers:
  - post to youtube
  - publish video
  - upload to channel
inputs:
  - avatars/<id>.mp4 (status=avatar_ready)
  - content/validated/<id>.meta.json
outputs:
  - YouTube video URL + content/calendar.json status=published
---

# Skill: YouTube Publish

## When to Use
Only when status `avatar_ready`. Final stage.

## Procedure
1. Load `avatars/<id>.mp4` + `meta.json` + `data/channel.json` + `.env` keys.
2. Pre-flight:
   - Check `YOUTUBE_CLIENT_ID`, `YOUTUBE_CLIENT_SECRET`, `YOUTUBE_REFRESH_TOKEN` present. If missing → `via: mock_youtube`, write `content/validated/<id>.publish.mock.json` with what *would* be uploaded, status `ready_to_publish` (no real post).
   - Verify title <=100 chars, description <=5000, tags <=500 chars, video < 256GB / 12h.
3. Live path (`live`):
   - OAuth2 refresh → access token
   - `videos.insert` with `snippet` (title, description, tags, categoryId), `status` (privacy: private|public|unlisted, publishAt if scheduled), `selfDeclaredMadeForKids:false`
   - Poll upload until `uploaded`, set `youtube_url`, `video_id`
4. Mock path (`mock`): simulate upload, return `https://youtube.com/watch?v=mock_<id>` with `via: mock_youtube`.
5. On success: update `content/calendar.json` status `published`, append to `memory/memory.md` under What Works, log to `content/publish_log.jsonl`.
6. On failure: status `publish_failed`, keep video, notify user, never mark as published.

## Security
YouTube keys isolated to this skill. Never log refresh token. Use `YOUTUBE_REFRESH_TOKEN` from `hermes config set` pattern → stored in `.env` inside container, not chat history.

## Scheduling
Respect `memory/user.md` cadence. Default privacy `private` for first 3 videos until user says "go public".

## Output
```json
{"id":"v001","via":"live|mock_youtube","youtube_url":"https://...","video_id":"abc123","published_at":"2026-10-04T18:30:00Z"}
```
