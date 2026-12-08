# Python + FastAPI Production Agent Rules

## API Design & Typing
- Use Pydantic v2 models for all request bodies, query params, and response schemas.
- Never return raw SQLAlchemy/ORM instances from endpoints; map explicitly to response DTOs.
- Type-annotate all function parameters and return values (`from __future__ import annotations`).

## Async & Database Safety
- Never perform blocking I/O (`requests.get`, heavy disk sync) inside `async def` routes; use `httpx.AsyncClient` or `def` threadpool routes.
- Always use parameterized queries; never format user input into SQL strings.
- Wrap multi-step database writes in explicit transactions with clean rollback handling.

## Verification
- Add `pytest` unit/API tests for every bug fix and new endpoint (`TestClient` / `AsyncClient`).
- Run `ruff check . && pytest` before finishing.
