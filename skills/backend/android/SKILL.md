---
name: sde-android
description: >-
  Android engineering workflow (Kotlin, Jetpack Compose, Coroutines/Flow,
  ViewModel, Room/Retrofit). Use when building UDF state architectures,
  handling lifecycle-aware coroutines, Gradle builds, or debugging ANRs and leaks.
---

# Android Back-End / Client Skill

## Core Mental Model
- **Unidirectional Data Flow (UDF)**: `UI (Compose/Views)` emits events → `ViewModel` processes via `Repository` → exposes immutable `StateFlow<UiState>` back to UI.
- **Lifecycle-aware concurrency**: never block the main thread (`Dispatchers.Main`); collect flows with `repeatOnLifecycle(STARTED)` or `collectAsStateWithLifecycle()`.

## Key Primitives & Workflows
1. **Architecture & DI**:
   - Use Hilt for dependency injection across `Data` (Room/Retrofit/DataStore), `Domain` (optional use cases), and `UI` (`ViewModel`).
   - Keep `ViewModel` free of `Context` / `View` references to survive configuration changes without leaks.
2. **Coroutines & Offline-First Data**:
   - Run network/DB work on `Dispatchers.IO` (or suspend-safe Retrofit/Room) and use `WorkManager` for guaranteed background tasks.
   - Model async states explicitly (`Loading`, `Success(data)`, `Error(message)`).
3. **UI & Performance**:
   - In Jetpack Compose, hoist state, pass stable immutable state/lambdas, and provide `key` in `LazyColumn`/`LazyRow`.
   - Profile startup, frame drops (JankStats), and memory leaks (`LeakCanary`) before release.

## Production Pitfalls
- **ANR (Application Not Responding)**: disk I/O, heavy JSON parsing, or `runBlocking` on the main thread (>5s timeout).
- **Flow collection leaks**: collecting `StateFlow` in `lifecycleScope.launch` without `repeatOnLifecycle` keeps collecting in background.
- **Process death state loss**: persist critical navigation/input state in `SavedStateHandle` or `Room`/`DataStore`.

## Verification Checklist
- [ ] `./gradlew testDebugUnitTest lintDebug` passes with zero errors.
- [ ] Configuration changes (rotation) and process death preserve screen state.
- [ ] StrictMode / LeakCanary report zero main-thread disk/network calls or Activity leaks.
