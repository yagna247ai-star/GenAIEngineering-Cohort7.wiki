# Request flows

How the app actually behaves, drawn from the code in `backend/` and `frontend/`.
The backend is uvicorn on `http://localhost:8000`, the page is served on `http://localhost:5500`.
One diagram per flow: starting a session, sending a message, changing the guardrails, error paths.

## Starting a session

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Browser app.js
    participant API as FastAPI
    participant Svc as services.py
    participant Mem as SESSIONS in memory

    alt first visit — nothing in sessionStorage
        UI->>API: POST /sessions
        API->>Svc: create_session()
        Svc->>Mem: SESSIONS[uuid4().hex[:8]] = []
        Svc-->>API: session_id
        API-->>UI: 200 {session_id}
        UI->>UI: sessionStorage.setItem session_id
    else page refresh — session_id stored
        UI->>API: GET /sessions/{session_id}
        API->>Svc: get_messages(session_id)
        Svc->>Mem: read the stored messages
        alt session still in memory
            Svc-->>API: list of messages
            API-->>UI: 200 {session_id, messages}
            UI->>UI: rebuild the chat bubbles
        else server restarted, session gone
            Svc-->>API: raise 404
            API-->>UI: 404 Unknown session
            UI->>API: POST /sessions — automatic recovery
            API-->>UI: 200 {session_id}
        end
    end
    Note over UI: New chat button
    User->>UI: Clicks New chat
    UI->>API: DELETE /sessions/{old_session_id}
    API-->>UI: 200 {session_id, status: deleted}
    UI->>API: POST /sessions
    API-->>UI: 200 {session_id}
```

## Sending a message

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Browser app.js
    participant API as FastAPI
    participant Svc as services.py
    participant Gr as guardrails.py
    participant File as guardrails.json
    participant LLM as LLM provider

    User->>UI: Types a message, presses Enter
    UI->>UI: user bubble + thinking… bubble
    UI->>API: POST /chat {session_id, message}
    API->>Svc: chat(session_id, message)
    Svc->>Svc: look up session — 404 if unknown
    Svc->>File: load_guardrails()
    Svc->>Gr: check_input(message, config)
    alt input blocked
        Gr-->>Svc: false, reason, e.g. blocked: injection
        Svc-->>API: blocked_message + reason, metrics 0, nothing saved
        API-->>UI: 200 {reply, guardrail: blocked: injection}
    else input allowed
        Gr-->>Svc: true, cleaned text, masked: email or null
        Note over Svc: prompt = Conversation so far + User/Assistant lines of the last 2 × MAX_HISTORY_TURNS messages, then the new User line with the cleaned text
        Svc->>LLM: ask_llm(prompt, model=MODEL, system=prompts.json chat-assistant)
        LLM-->>Svc: text, input/output tokens, seconds, cost
        Svc->>Gr: check_output(reply, config)
        alt output blocked — too long or banned word
            Svc-->>API: blocked_message + reason, real metrics, nothing saved
            API-->>UI: 200 {reply, guardrail: blocked: output too long}
        else output allowed
            Svc->>Svc: append cleaned user message + reply to the session
            Svc-->>API: reply, metrics, guardrail reason or null
            API-->>UI: 200 {reply, input_tokens, output_tokens, seconds, cost, turns_in_memory, guardrail}
        end
    end
    UI->>UI: replace thinking… with reply bubble, grey meta line, amber note if guardrail is set
```

## Changing the guardrails

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Swagger UI on /docs
    participant API as FastAPI
    participant Svc as services.py
    participant File as guardrails.json

    User->>UI: Opens GET /guardrails
    UI->>API: GET /guardrails
    API->>Svc: load_guardrails()
    Svc->>File: read the whole file
    File-->>Svc: config dict
    Svc-->>API: config dict
    API-->>UI: 200 GuardrailsConfig
    User->>UI: Changes a value, runs PUT /guardrails
    UI->>API: PUT /guardrails with all ten fields
    alt body invalid, e.g. max_input_chars = -1
        API-->>UI: 422 field error, file untouched
    else body valid
        API->>Svc: save_guardrails(config)
        Svc->>File: write guardrails.json.tmp, rename to guardrails.json
        API-->>UI: 200 GuardrailsConfig
        Note over Svc: the next POST /chat reads the file again, so the new settings apply immediately
    end
```

## Error paths

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Browser app.js
    participant API as FastAPI
    participant LLM as LLM provider

    rect rgb(235, 245, 255)
        Note over User,API: Liveness — the page never calls it, curl does
        User->>API: GET /health
        API-->>User: 200 {status: ok}
    end

    rect rgb(253, 236, 236)
        Note over UI,API: Backend down — fetch itself fails
        UI->>API: POST /chat {session_id, message}
        API-->>UI: no answer, connection refused
        UI->>UI: grey pill in the chat: Can't reach the server. Is the backend running?
    end

    rect rgb(255, 244, 229)
        Note over UI,API: Unknown id — server restarted, memory wiped
        UI->>API: POST /chat with the stored session_id
        API-->>UI: 404 Unknown session
        UI->>API: POST /sessions
        API-->>UI: 200 {session_id}
        UI->>API: POST /chat — same text, retried once
        API-->>UI: 200 {reply, metrics}
    end

    rect rgb(243, 232, 255)
        Note over UI,LLM: LLM failure — 502
        UI->>API: POST /chat
        API->>LLM: ask_llm(prompt, model=MODEL, system)
        LLM--xAPI: provider error
        API-->>UI: 502 LLM call failed: provider error
        UI->>UI: grey pill with the message, nothing saved in the session
    end

    rect rgb(240, 240, 240)
        Note over UI,API: Bad input — 422 from Pydantic before any logic runs: empty message or more than 4000 characters
        UI->>API: POST /chat {message: ""}
        API-->>UI: 422 field error
    end
```

## How to view

- On GitHub the `.md` file renders the diagrams automatically.
- In VS Code with the "Markdown Preview Mermaid Support" extension, open the preview.
- Or paste one block into https://mermaid.live.
