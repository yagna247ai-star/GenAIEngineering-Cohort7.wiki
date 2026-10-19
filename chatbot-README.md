# Chatbot

A session-based chatbot: a plain HTML page in your browser and a FastAPI backend that calls an LLM.
It remembers a conversation for as long as its session lives, with guardrails before and after the model call.

> Screenshot placeholder — drop a `docs/screenshot.png` here once you have run the page.

## Quick start

You need [uv](https://docs.astral.sh/uv/getting-started/installation/) installed.

Create `.venv` and install everything:

```bash
uv sync --all-groups
```

Copy the settings file:

```bash
cp backend/.env.example backend/.env
```

Open `backend/.env` and set the API key for the provider named in `LAB_MODEL` (for example `GROQ_API_KEY` when `LAB_MODEL=groq:llama-3.3-70b-versatile`). Real keys live only in `backend/.env`.

Start the backend in a first terminal:

```bash
cd backend
uv run uvicorn main:app --reload
```

Open the Swagger UI at <http://localhost:8000/docs> and try the endpoints there.

Start the chat page in a second terminal:

```bash
cd frontend
python3 -m http.server 5500
```

Open <http://localhost:5500> in your browser. Use that address exactly: CORS only allows the origin `http://localhost:5500`, not `127.0.0.1` and not `file://`.

Stop with `Ctrl+C` in each terminal. Restarting the backend forgets every session — the page notices (404) and starts a new one for you.

## Configuration

All settings come from `backend/.env`. Copy it from `backend/.env.example`; never commit real keys.

| Variable | Default | Meaning |
| --- | --- | --- |
| `OPENAI_API_KEY` | — | Key for the `openai` provider. |
| `ANTHROPIC_API_KEY` | — | Key for the `anthropic` provider. |
| `GEMINI_API_KEY` | — | Key for the `gemini` provider. |
| `GROQ_API_KEY` | — | Key for the `groq` provider. |
| `MISTRAL_API_KEY` | — | Key for the `mistral` provider. |
| `OPENROUTER_API_KEY` | — | Key for the `openrouter` provider. |
| `LAB_MODEL` | `groq:llama-3.3-70b-versatile` | `provider:model` used for chat and for the topic judge. Only the key of this provider is required. |
| `MAX_HISTORY_TURNS` | `10` | How many past turns (one user + one assistant message) are sent to the model. |
| `GUARDRAILS_FILE` | `guardrails.json` | Guardrail config file. A relative path is resolved inside `backend/`. |
| `FRONTEND_ORIGIN` | `http://localhost:5500` | The only browser origin the API accepts (CORS). |
| `PROMPTS_FILE` | `backend/prompts.json` | Prompt file. Optional — this is already the default, so it is not in `.env.example`. |

### backend/guardrails.json

The guardrail settings. The backend reads the file on every `/chat`, so a change applies immediately.
Read it with `GET /guardrails` and replace it with `PUT /guardrails`. If the file is missing, the built-in defaults from `backend/guardrails.py` are used.

| Field | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Master switch. `false` lets every message and reply through untouched. |
| `max_input_chars` | `2000` | Longer messages are blocked. Values must be 1–4000. |
| `block_injection` | `true` | Switch the injection phrase check on or off. |
| `injection_phrases` | `ignore previous instructions`, `reveal your system prompt`, `you are now`, `developer mode` | A message containing any of these (case-insensitive) is blocked. |
| `mask_pii` | `true` | Replaces emails with `[EMAIL]` and phone numbers with `[PHONE]` before the message reaches the model. |
| `topic_check` | `false` | Asks the model to judge the message against `allowed_topic` (YES/NO). Costs one extra LLM call per message. |
| `allowed_topic` | `""` | The topic the judge checks against. |
| `max_output_words` | `500` | Replies longer than this are blocked. `0` turns the check off. |
| `banned_output_words` | `[]` | A reply containing any of these is blocked. An empty list turns the check off. |
| `blocked_message` | friendly one-liner | What a blocked message is answered with; nothing is saved in that case. |

### backend/prompts.json

All prompt text lives here, never in Python.

| Key | Meaning |
| --- | --- |
| `chat-assistant` | System prompt for every `/chat` reply. |
| `topic-judge` | Question sent to the judge, with `{allowed_topic}` and `{message}` placeholders. |
| `topic-judge-system` | System prompt for the judge: answer with exactly YES or NO. |

## Project layout

```
chatbot/
├── backend/
│   ├── main.py            FastAPI app: the 7 endpoints + CORS
│   ├── models.py          Pydantic request/response models
│   ├── services.py        sessions in memory, prompt building, chat flow
│   ├── guardrails.py      input and output checks
│   ├── settings.py        reads .env once, exposes constants
│   ├── llm_client.py      given, never edited: ask_llm() and MODEL
│   ├── prompts.json       all prompt text
│   ├── guardrails.json    guardrail settings
│   ├── .env               your keys (git-ignored)
│   └── tests/test_api.py  27 tests with a fake model
├── frontend/
│   ├── index.html         chat page
│   ├── style.css          layout and bubbles
│   └── app.js             fetch calls, session recovery, rendering
├── specs/chatbot.md       the specification
└── docs/                  API reference, decisions, diagrams
```

## Running tests

From the repository root:

```bash
uv run pytest -q
```

Every test uses a fake model, so no API key is needed and nothing costs money.

## Documentation

- [API reference](docs/API.md) — every endpoint with real request and response examples
- [Decisions](docs/DECISIONS.md) — choices that were not in the spec, and what the diagram review found
- [Architecture diagram](docs/architecture.drawio) — context, components, run view (open with draw.io)
- [Request flows](docs/sequence.md) — session, chat, guardrails and error paths as sequence diagrams
- [Prompt log](docs/PROMPT_LOG.md)
