---
name: sde-javascript
description: >-
  Modern JavaScript (ES2022+) frontend engineering workflow. Use when managing
  DOM state, async fetch/SSE streams, event delegation, debouncing/aborting,
  or writing Vitest unit tests and Playwright E2E tests.
---

# JavaScript Front-End Skill

## Core Mental Model
- **State drives DOM**: keep a single source of truth in JS state, derive DOM updates deterministically, and prefer `textContent` / `createElement` over `innerHTML` to eliminate XSS.
- **Async cancellation & cleanup**: every network request, timer, and global listener needs an explicit lifecycle (`AbortController`, `removeEventListener`, `clearTimeout`).

## Key Primitives & Workflows
1. **Async & Network (`fetch` / Streaming)**:
   - Always check `response.ok` (since `fetch` only rejects on network failure, not HTTP 4xx/5xx).
   - Pass `AbortController.signal` with explicit timeouts (`AbortSignal.timeout(ms)`) and cancel superseded in-flight requests (e.g., search/chat).
   - Handle SSE (`text/event-stream`) incrementally via `response.body.getReader()` + `TextDecoder({ stream: true })`.
2. **Events & Performance**:
   - Use **event delegation** (`container.addEventListener("click", e => { const btn = e.target.closest("[data-action]"); ... })`) for dynamic lists.
   - Use `IntersectionObserver` for reveal/lazy behaviors instead of heavy `scroll` listeners; debounce resize/input handlers.
3. **Testing (`Vitest` & `Playwright`)**:
   - Unit-test pure state/parser/formatter modules with `Vitest`.
   - Verify critical user journeys (navigation, theme/i18n toggle, forms, modals, error fallbacks) end-to-end with `Playwright`.

## Production Pitfalls
- **Race conditions on rapid user input**: old `fetch` responses resolving after newer ones overwrite fresh UI state unless aborted or sequence-checked.
- **XSS via `innerHTML`**: always escape HTML entities or build DOM nodes directly when rendering user input or LLM markdown output.
- **Silent failure states**: always handle offline/5xx responses with a deterministic UI fallback (`disabled` reset, clear error state, retry path).

## Verification Checklist
- [ ] `AbortController` cancels stale requests and `try/finally` always resets loading/busy flags.
- [ ] Zero uncaught console errors or unhandled promise rejections across key flows.
- [ ] `Vitest` unit tests and `Playwright` smoke tests pass against local preview server.
