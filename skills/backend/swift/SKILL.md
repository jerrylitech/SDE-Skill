---
name: sde-swift
description: >-
  Swift and Apple-platform engineering workflow (Swift 6 concurrency, SwiftUI,
  URLSession, SwiftData/CoreData). Use when writing actors/async-await, value
  types, protocol-oriented modules, or debugging retain cycles and data races.
---

# Swift Back-End / Client Skill

## Core Mental Model
- **Value types by default**: model domain data with immutable `struct` + `enum` (with associated values); reserve `class` for reference semantics and `actor` for isolated mutable state.
- **ARC & Sendability**: avoid strong reference cycles (`[weak self]` in escaping closures/delegates) and enforce Swift 6 strict concurrency (`Sendable`, `@MainActor`) at compile time.

## Key Primitives & Workflows
1. **Structured Concurrency**:
   - Use `async/await`, `TaskGroup` for parallel fan-out, and `actor` to protect shared mutable caches/connections.
   - Annotate UI-bound view models (`@Observable` / `ObservableObject`) with `@MainActor`, and cancel in-flight `Task`s on view disappearance (`.task { ... }`).
2. **Networking & Persistence**:
   - Decode JSON safely with `Codable` (`CodingKeys`) over `URLSession.shared.data(for:)`; validate HTTP status codes explicitly before decoding.
   - Store secrets/tokens in Keychain, never `UserDefaults`.
3. **Testing & Tooling**:
   - Write unit tests with `Swift Testing` (`@Test`, `#expect`) or `XCTest` using protocol-injected mock services.

## Production Pitfalls
- **Retain cycles in closures**: capturing `self` strongly inside stored callbacks, timers, or Combine `sink` pipelines leaks view controllers/models.
- **Force unwrapping (`!`) & `try!`**: crashes in production on unexpected `nil` or malformed payloads; use `guard let` / `throws`.
- **Main-actor UI violations**: mutating published UI state from background `Task.detached` threads.

## Verification Checklist
- [ ] Builds cleanly with Swift strict concurrency checking enabled (zero data-race warnings).
- [ ] `swift test` / `xcodebuild test` passes across happy, error, and cancellation paths.
- [ ] Instruments (Leaks / Time Profiler) shows zero retain cycles and smooth main-thread responsiveness.
