# API reference

Base URL: `http://localhost:8000` (uvicorn). Every request and answer is JSON.
CORS allows exactly one origin: `http://localhost:5500`.

The chat answers below were captured from the running app with a stubbed model, so the metrics are realistic but cost nothing. Your own replies depend on the model in `LAB_MODEL`.

Interactive copy of everything: <http://localhost:8000/docs>.

## Errors

| Status | When |
| --- | --- |
| `404` | Unknown or deleted session. |
| `422` | Bad input — validated by Pydantic before any logic runs, or by `PUT /guardrails`. |
| `502` | The LLM call failed; `detail` contains the provider's own message. |

`404` and `502` look like this:

```json
{ "detail": "Unknown session 'deadbeef'." }
```

```json
{ "detail": "LLM call failed: provider is down" }
```

## GET /health

Liveness check for curl and monitoring. The chat page does not call it.

```bash
curl http://localhost:8000/health
```

`200`:

```json
{
  "status": "ok"
}
```

## POST /sessions

Starts an empty conversation and returns its id. The page stores this id in `sessionStorage`, so a refresh keeps the chat.

```bash
curl -X POST http://localhost:8000/sessions
```

`200`:

```json
{
  "session_id": "75fd075c"
}
```

Errors: none — a new id is `uuid4().hex[:8]`, always 8 characters.

## POST /chat

Sends one message: runs the input guardrails, builds the prompt from the last `MAX_HISTORY_TURNS` turns, calls the model, runs the output guardrails, then saves both messages. Blocked messages are not saved.

Request:

```json
{
  "session_id": "d4e96e62",
  "message": "Hello! What can you help me with?"
}
```

| Field | Rules |
| --- | --- |
| `session_id` | 1–64 characters, must exist (else `404`). |
| `message` | 1–4000 characters (else `422`); the guardrail `max_input_chars` may block earlier. |

First message, `200`:

```json
{
  "reply": "Hello! How can I help you today?",
  "input_tokens": 18,
  "output_tokens": 12,
  "seconds": 0.42,
  "cost": 0.00021,
  "turns_in_memory": 1,
  "guardrail": null
}
```

Second message in the same session — the first message and the first reply are now part of the prompt, and `turns_in_memory` counts the pairs in memory, `200`:

```json
{
  "reply": "Hello! How can I help you today?",
  "input_tokens": 18,
  "output_tokens": 12,
  "seconds": 0.42,
  "cost": 0.00021,
  "turns_in_memory": 2,
  "guardrail": null
}
```

Input guardrail blocked the message — friendly reply, zero metrics, nothing saved, `200`:

```json
{
  "reply": "I can't help with that. Let's keep this conversation friendly and on topic.",
  "input_tokens": 0,
  "output_tokens": 0,
  "seconds": 0.0,
  "cost": null,
  "turns_in_memory": 0,
  "guardrail": "blocked: injection"
}
```

PII masked before the model saw it — the stored message keeps the masked text, `200`:

```json
{
  "reply": "Hello! How can I help you today?",
  "input_tokens": 18,
  "output_tokens": 12,
  "seconds": 0.42,
  "cost": 0.00021,
  "turns_in_memory": 1,
  "guardrail": "masked: email"
}
```

`guardrail` is `null` or one of: `blocked: too long`, `blocked: injection`, `blocked: topic`, `blocked: output too long`, `blocked: banned word`, `masked: email`, `masked: phone`, `masked: email, phone`.

Errors:

```bash
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"session_id": "deadbeef", "message": "Hi"}'
```

`404`:

```json
{ "detail": "Unknown session 'deadbeef'." }
```

`422` for an empty message:

```json
{
  "detail": [
    {
      "type": "string_too_short",
      "loc": ["body", "message"],
      "msg": "String should have at least 1 character",
      "input": "",
      "ctx": { "min_length": 1 }
    }
  ]
}
```

`502` when the model call fails — the session is unchanged:

```json
{ "detail": "LLM call failed: provider is down" }
```

## GET /sessions/{session_id}

Returns the messages so far, in order. Only `role` and `content` are stored — token counts, cost and the guardrail reason of past replies are not part of the history.

```bash
curl http://localhost:8000/sessions/d4e96e62
```

`200`:

```json
{
  "session_id": "d4e96e62",
  "messages": [
    { "role": "user", "content": "Hello! What can you help me with?" },
    { "role": "assistant", "content": "Hello! How can I help you today?" },
    { "role": "user", "content": "Thanks, that helps." },
    { "role": "assistant", "content": "Hello! How can I help you today?" }
  ]
}
```

`404` for an unknown or already deleted session:

```json
{ "detail": "Unknown session 'deadbeef'." }
```

## DELETE /sessions/{session_id}

Forgets the session and everything in it.

```bash
curl -X DELETE http://localhost:8000/sessions/d4e96e62
```

`200`:

```json
{
  "session_id": "d4e96e62",
  "status": "deleted"
}
```

`404` when the session does not exist (deleting twice):

```json
{ "detail": "Unknown session 'd4e96e62'." }
```

## GET /guardrails

Reads the current guardrail settings from `backend/guardrails.json`.

```bash
curl http://localhost:8000/guardrails
```

`200`:

```json
{
  "enabled": true,
  "max_input_chars": 2000,
  "block_injection": true,
  "injection_phrases": [
    "ignore previous instructions",
    "reveal your system prompt",
    "you are now",
    "developer mode"
  ],
  "mask_pii": true,
  "topic_check": false,
  "allowed_topic": "",
  "max_output_words": 500,
  "banned_output_words": [],
  "blocked_message": "I can't help with that. Let's keep this conversation friendly and on topic."
}
```

## PUT /guardrails

Replaces the settings. Send all ten fields; the file is rewritten whole (temp file + rename) and the next `/chat` already uses the new values.

```bash
curl -X PUT http://localhost:8000/guardrails \
  -H "Content-Type: application/json" \
  -d '{"enabled": true, "max_input_chars": 1500, "block_injection": true,
       "injection_phrases": ["ignore previous instructions", "reveal your system prompt", "you are now", "developer mode"],
       "mask_pii": true, "topic_check": false, "allowed_topic": "",
       "max_output_words": 500, "banned_output_words": [],
       "blocked_message": "I can'"'"'t help with that. Let'"'"'s keep this conversation friendly and on topic."}'
```

`200` with exactly what you sent:

```json
{
  "enabled": true,
  "max_input_chars": 1500,
  "block_injection": true,
  "injection_phrases": [
    "ignore previous instructions",
    "reveal your system prompt",
    "you are now",
    "developer mode"
  ],
  "mask_pii": true,
  "topic_check": false,
  "allowed_topic": "",
  "max_output_words": 500,
  "banned_output_words": [],
  "blocked_message": "I can't help with that. Let's keep this conversation friendly and on topic."
}
```

`422` for an invalid value, and the file stays untouched:

```json
{
  "detail": [
    {
      "type": "greater_than_equal",
      "loc": ["body", "max_input_chars"],
      "msg": "Input should be greater than or equal to 1",
      "input": -1,
      "ctx": { "ge": 1 }
    }
  ]
}
```

## See also

- [README](../README.md) — setup and configuration
- [Decisions](DECISIONS.md) — why the API looks the way it does
- [Request flows](sequence.md) — the same endpoints as diagrams
