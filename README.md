# SDE-Skill

Structured **Agent Skills** (`SKILL.md`) covering Software Development Engineering workflows across **Back-End**, **Front-End**, and **Data**.

## Structure

```text
SDE-Skill/
├── README.md
└── skills/
    ├── backend/
    │   ├── python/SKILL.md
    │   ├── cpp/SKILL.md
    │   ├── c/SKILL.md
    │   ├── java/SKILL.md
    │   ├── spring/SKILL.md
    │   ├── redis/SKILL.md
    │   ├── android/SKILL.md
    │   └── swift/SKILL.md
    ├── frontend/
    │   ├── html/SKILL.md
    │   ├── css/SKILL.md
    │   ├── javascript/SKILL.md
    │   ├── typescript/SKILL.md
    │   └── vue/SKILL.md
    └── data/
        ├── sql/SKILL.md
        ├── spark/SKILL.md
        └── ray/SKILL.md
```

## Skill Index

| Category | Skill | Name | Scope | Last Audited |
|---|---|---|---|---|
| **Back-End** | [Python](skills/backend/python/SKILL.md) | `sde-python` | Typing, async/await, FastAPI/Celery services, pytest, packaging | Pending |
| **Back-End** | [C++](skills/backend/cpp/SKILL.md) | `sde-cpp` | Modern C++20 RAII, smart pointers, concurrency, CMake, sanitizers | Pending |
| **Back-End** | [C](skills/backend/c/SKILL.md) | `sde-c` | Explicit memory ownership, POSIX I/O, ABI boundaries, Valgrind/ASan | Pending |
| **Back-End** | [Java](skills/backend/java/SKILL.md) | `sde-java` | Concurrency/virtual threads, JVM tuning, records, Maven/Gradle | Pending |
| **Back-End** | [Spring](skills/backend/spring/SKILL.md) | `sde-spring` | Spring Boot IoC, `@Transactional` boundaries, JPA/Testcontainers | Pending |
| **Back-End** | [Redis](skills/backend/redis/SKILL.md) | `sde-redis` | Cache-aside, distributed locks, rate limiting, Streams, Lua | Pending |
| **Back-End** | [Android](skills/backend/android/SKILL.md) | `sde-android` | Kotlin, Jetpack Compose, UDF/ViewModel, Coroutines/Flow, Room | Pending |
| **Back-End** | [Swift](skills/backend/swift/SKILL.md) | `sde-swift` | Swift 6 concurrency/actors, value types, SwiftUI, URLSession, ARC | Pending |
| **Front-End** | [HTML](skills/frontend/html/SKILL.md) | `sde-html` | Semantic landmarks, forms, ARIA accessibility, SEO & security | Pending |
| **Front-End** | [CSS](skills/frontend/css/SKILL.md) | `sde-css` | Design tokens, Grid/Flexbox, responsive layout, cascade & specificity | Pending |
| **Front-End** | [JavaScript](skills/frontend/javascript/SKILL.md) | `sde-javascript` | Event loop, async/fetch, DOM state, ES modules, Vitest/Playwright | Pending |
| **Front-End** | [TypeScript](skills/frontend/typescript/SKILL.md) | `sde-typescript` | Strict types, discriminated unions, boundary validation, `tsc` | Pending |
| **Front-End** | [Vue](skills/frontend/vue/SKILL.md) | `sde-vue` | Vue 3 Composition API, `<script setup>`, Pinia, Vue Router, Vitest | Pending |
| **Data** | [SQL](skills/data/sql/SKILL.md) | `sde-sql` | Schema design, indexing, `EXPLAIN ANALYZE`, transactions & isolation | Pending |
| **Data** | [Spark](skills/data/spark/SKILL.md) | `sde-spark` | PySpark/SQL ETL, Parquet/Iceberg, AQE, shuffle & skew tuning | Pending |
| **Data** | [Ray](skills/data/ray/SKILL.md) | `sde-ray` | Ray Core, Ray Data streaming, actor pools, resource scheduling | Pending |

## Usage as Agent Skills

Copy or symlink any skill directory into your workspace `.agents/skills/` or global `~/.gemini/config/skills/` (or `~/.claude/skills/`):

```bash
ln -s "$(pwd)/skills/backend/python" ~/.gemini/config/skills/sde-python
```
