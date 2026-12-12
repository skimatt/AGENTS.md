# AGENTS.md — Python + FastAPI Preset

> Copy this file to your project root as `AGENTS.md` alongside the `.docs/` folder.

## 1. Core Principle
Read relevant specs in `.docs/` before coding. Implement only the requested feature slice and update `.docs/11-progress.md` when done.

## 2. Tech Stack & Conventions
- **Framework:** FastAPI + Pydantic v2
- **Language:** Python 3.11+ with full type annotations
- **Structure:** Routers (`api/`), Schemas (`schemas/`), Services (`services/`), Models (`models/`)

## 3. Coding Rules
- Define explicit request and response Pydantic models for every endpoint (`.docs/06-api.md`).
- Never block the async event loop with synchronous I/O inside `async def` routes.
- Keep secrets in environment variables loaded via `pydantic-settings` (`.docs/09-security.md`).
- Write unit/integration tests with `pytest` + `httpx.AsyncClient` for every new endpoint.

## 4. Verification Commands
- `pytest`
- `ruff check .`
