# Project rules

- Read and follow `specs/chatbot.md` before implementing application behavior.
- Always make a plan before changing files, and show the plan first.
- Keep API keys only in `backend/.env`; never put real keys in source, documentation, prompts, or Git.
- Keep prompt text only in `backend/prompts.json`.
- Never edit `backend/llm_client.py`; use its `ask_llm()` function and `MODEL`.
- Keep the frontend as plain HTML, CSS, and JavaScript, served on port 5500.
- Use uv for Python environments, dependency management, lockfiles, and running project commands; do not add `requirements.txt` or pip-based setup instructions.

## Skills

- `fastapi-backend`: use when building or changing FastAPI endpoints, backend models, settings, services, LLM integration, errors, CORS, or backend tests.
- `html-frontend`: use when building or changing the plain HTML, CSS, or JavaScript user interface in `frontend/`.
- `python-venv`: use when creating, activating, repairing, or installing packages in the project virtual environment, or when writing Python requirements.
- `markdown-docs`: use when writing or updating project documentation in Markdown.
- `mermaid-sequence`: use when creating or updating request-flow sequence diagrams in `docs/sequence.md`.
- `drawio-architecture`: use when creating or updating the solution architecture diagram in `docs/architecture.drawio`.
- `git-workflow`: use for Git or GitHub tasks, including initialization, ignore rules, staging, commits, remotes, and repository creation or push.
