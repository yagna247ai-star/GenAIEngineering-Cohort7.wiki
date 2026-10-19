# Decisions

Everything on this list was a choice, not something `specs/chatbot.md` asked for. The last section lists what the diagram review found that does not match the spec.

## 2026-10-18 — Backend core

### Session ids are 8 hex characters

`POST /sessions` answers `uuid4().hex[:8]`, for example `75fd075c`.

Why: short enough to paste into curl or Swagger, long enough to guess. The spec only says `session_id`.

Alternatives considered: full 32-character uuid (ugly in the URL), sequential numbers (guessable and restart-unsafe).

### The prompt is a plain "Conversation so far" block

The model gets `Conversation so far:` with `User:` and `Assistant:` lines of the kept turns, a blank line, then `User: <your message>`. The system prompt comes from `prompts.json` under `chat-assistant`.

Why: the spec fixes which turns are sent but not how they are written down. One flat text block works with every provider `llm_client.py` supports, and prompt text stays out of Python.

Alternatives considered: OpenAI-style message arrays (only the OpenAI path understands them), JSON-encoded history (wastes tokens and confuses small models).

### `turns_in_memory` counts pairs after the call

One user message plus one assistant message is one turn, so the number is `len(messages) // 2`.

Why: it matches `MAX_HISTORY_TURNS`, which is also counted in turns. The spec names the field but not its counting rule.

Alternatives considered: counting single messages (would disagree with `MAX_HISTORY_TURNS`).

### A blocked message still answers `200`

The body is the `blocked_message` with zero metrics (`cost: null`) and the reason in `guardrail`. Nothing is saved. When the *reply* is blocked, the metrics of the model call are reported, because you already paid for them.

Why: the spec says `guardrail` is "null or the reason" on `/chat`, which only makes sense on a successful answer. It never mentions an error status for a block.

Alternatives considered: `403` for blocked (would make the page treat a rule hit like a failure), no `reply` field at all (the UI has nothing to show).

### Guardrail reasons read `blocked: …` and `masked: …`

Examples: `blocked: injection`, `masked: email, phone`.

Why: one short prefix per outcome, easy to show as a note under a bubble and easy to assert in tests. The spec leaves the reason text open.

Alternatives considered: numeric rule ids (unreadable), full sentences (too long for one line).

### CORS allows exactly one origin

`main.py` allows only `FRONTEND_ORIGIN` from `.env` (`http://localhost:5500`).

Why: the page runs on a fixed port, so a wildcard would only add risk. CORS is not mentioned in the spec at all; the browser needs it because page and API live on different ports.

Alternatives considered: `allow_origins=["*"]` (any website could drive your API with your keys).

### `backend/requirements.txt` sits next to uv

`pyproject.toml` and `uv.lock` stay the source of truth (`uv sync --all-groups`), and `backend/requirements.txt` repeats the same eight packages.

Why: you asked for it explicitly, even though `AGENTS.md` says not to add one. You approved keeping both.

Alternatives considered: deleting it and using uv only (chosen then reversed), pip installs from it (would drift from the lockfile).

## 2026-10-18 — Guardrails

### PUT /guardrails replaces the whole config

You always send all ten fields; the file is rewritten with what you send.

Why: it is the simplest rule to explain and to test, and the browser can read with GET, change one value, and write everything back.

Alternatives considered: partial updates that merge into the old config (more useful later, but harder to reason about now).

### A blocked exchange saves nothing

Whether the input or the reply is blocked, neither the user message nor the reply goes into the history, and `turns_in_memory` stays as it was.

Why: the spec says blocked messages are not saved, and keeping history in strict user/assistant pairs makes the next prompt easy to build.

Alternatives considered: saving the user message and only blocking the reply (leaves a dangling user message with no answer).

### Masked text is what gets stored

The session keeps `ada@example.com` only until the guardrail runs; the stored message already says `[EMAIL]`.

Why: history is rebuilt into the prompt on every call, so keeping the original address would send it to the model again on the next turn and masking would be pointless.

Alternatives considered: storing the original and masking at prompt time (masking would have to run twice, on history and on the new message).

### Missing guardrails.json falls back to code defaults

If the file is gone, `services.load_guardrails()` returns `DEFAULT_CONFIG` from `guardrails.py` instead of failing. PUT always writes a real file.

Why: the app keeps working after an accidental delete, and tests never depend on the file existing.

Alternatives considered: a 404/500 when the file is missing (loud, but stops all chatting).

### The topic judge failing is a 502

If `ask_llm` raises inside `topic_check`, you get the same 502 with the provider's message as a failing chat call.

Why: a broken judge means you cannot decide, and silently allowing the message through would quietly turn the guardrail off.

Alternatives considered: allow the message and log nothing (unsafe), block it with `blocked: topic` (hides an outage as a content block).

### max_output_words and banned_output_words switch themselves off

`max_output_words: 0` skips the length check, an empty `banned_output_words` list skips the word check.

Why: the two rules need a way to be turned off without touching `enabled`, which would also switch off input checks.

Alternatives considered: separate on-off flags for each rule (more fields to explain and validate).

## 2026-10-18 — Frontend

### The session id lives in `sessionStorage`

`app.js` stores the id under `chatSessionId` and, on load, asks the server for the history with `GET /sessions/{session_id}`.

Why: a refresh keeps your chat, and closing the tab ends the session. Nothing in the spec says how the page should behave across reloads.

Alternatives considered: no storage (a refresh would always start over), `localStorage` (sessions would follow you to other tabs forever).

### A 404 means "server restarted", not "show an error"

On a chat 404 the page clears the screen, starts a new session and sends your text again, once. On a history 404 it does the same minus the retry.

Why: the backend keeps sessions in memory, so every restart makes every stored id 404. Retrying once is enough — a second 404 falls through to a normal error message.

Alternatives considered: showing the raw 404 and asking you to reload (bad first impression after every restart).

### Backend down is a grey pill in the chat

`api()` turns a failed `fetch` into "Can't reach the server. Is the backend running?" and the message is added to the chat like any other note. No alerts, no blank screen.

Why: it puts the explanation where you are already looking, and it is the only thing the page can do without a server.

Alternatives considered: `alert()` (blocked by the frontend rules and interrupts you).

### The metrics line only exists on freshly received replies

`GET /sessions/{session_id}` returns `role` and `content` only, so a reloaded chat shows bubbles without token/cost lines.

Why: the spec defines the history endpoint as "the messages so far" and never asks to store metrics. Storing them would mean growing state the spec does not describe.

Alternatives considered: storing metrics per message in the session (more memory, not requested).

## 2026-10-18 — Found during the diagram review

Checked against `specs/chatbot.md` while drawing `architecture.drawio` and `sequence.md`. Listed here, not fixed.

### The usable message length is 1–2000, not 1–4000

The spec says `/chat` accepts 1–4000 characters and `ChatRequest` allows exactly that, but the shipped `guardrails.json` has `max_input_chars: 2000`. A message of 2001–4000 characters passes validation and is then always answered with `blocked: too long`.

Why it matters: the top half of the range in the spec never reaches the model unless you lower `max_input_chars` with `PUT /guardrails`.

Status: open. It is the shipped config choice, not a code bug.

### README claimed the app was not built

The old README said "The application is not implemented yet."

Why it matters: it contradicted the working code and tests.

Status: fixed — this docs pass rewrote the README.

### .env.example does not mention PROMPTS_FILE

`settings.py` reads `PROMPTS_FILE` and resolves a relative `GUARDRAILS_FILE` against `backend/`, neither of which the example file documents.

Why it matters: someone changing the prompt path has no example line to copy, and the relative-path rule is invisible.

Status: open. The variable is documented in the README configuration table; `.env.example` itself is unchanged.

### The package list exists twice

`backend/requirements.txt` and `pyproject.toml` both list fastapi, uvicorn, pydantic, python-dotenv, openai, anthropic, pytest and httpx, while `AGENTS.md` forbids `requirements.txt`.

Why it matters: adding a package in one place and forgetting the other gives two different installs.

Status: open, approved by you as an explicit exception. Keep both in step.

### Two spec items are there but unused or invisible

`GET /health` exists and works, but no code calls it — it is for curl and monitoring. Reopened chats show no cost or token lines, because the history endpoint returns only `role` and `content`.

Why it matters: both match the spec; they just look like omissions at first glance.

Status: noted, nothing to fix.
