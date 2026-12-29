---
name: sde-python
description: >-
  Production Python backend engineering workflow. Use when building FastAPI or
  async services, Celery/Redis workers, typed data models (Pydantic/dataclasses),
  pytest suites, or diagnosing GIL, async blocking, and dependency issues.
---

# Python Back-End Skill

## Core Mental Model
- **Explicit types & boundaries**: validate untrusted I/O at the edge (Pydantic / TypedDict), keep core domain logic pure and typed (`mypy` / `pyright`).
- **Concurrency model**: use `asyncio` for high-concurrency I/O, `multiprocessing` / native extensions for CPU-bound work, and durable task queues (Celery/Redis) for long-running or billable jobs.

## Key Primitives & Workflows
1. **Project & Environment**:
   - Manage dependencies and virtualenvs with `uv` or `pyproject.toml`; pin lockfiles for reproducible builds.
   - Enforce `ruff check` + `ruff format` in pre-commit/CI.
2. **API & Async Services (FastAPI)**:
   - Use dependency injection for DB sessions, auth, and rate limits.
   - Never run blocking sync calls (`requests`, heavy CPU, sync DB drivers) inside `async def` routes—offload via `asyncio.to_thread` or use async clients (`httpx`, `asyncpg`).
3. **Reliability & Idempotency**:
   - Use idempotency keys, bounded retries with exponential backoff + jitter, and explicit timeouts on every external HTTP/DB call.
4. **Testing (`pytest`)**:
   - Isolate external services with dependency overrides / mock providers; test edge cases, concurrency, and failure paths.

## Production Pitfalls
- **Mutable default arguments** (`def f(x=[])`) and **late-binding closures** inside loops.
- **Swallowed exceptions** (`except Exception: pass`) hiding partial state corruption; always log structured context or re-raise.
- **Event loop starvation**: one synchronous `time.sleep` or large JSON parse blocks all concurrent coroutines.

## Verification Checklist
- [ ] `ruff check` and `pyright`/`mypy` pass with zero errors.
- [ ] `pytest` covers happy path, validation errors, timeouts, and idempotent retries.
- [ ] Every external call has an explicit timeout and structured error handling.
