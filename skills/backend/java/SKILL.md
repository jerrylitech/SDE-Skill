---
name: sde-java
description: >-
  Java backend engineering workflow (Spring Boot, JVM, Maven/Gradle). Use when
  building REST/gRPC microservices, tuning HikariCP/JVM GC, handling
  concurrency (CompletableFuture/Virtual Threads), or writing JUnit 5 tests.
---

# Java Back-End Skill

## Core Mental Model
- **Layered separation**: `Controller` (HTTP/validation) → `Service` (business logic & `@Transactional` boundaries) → `Repository` (persistence), using immutable DTOs (`record`) at API boundaries.
- **Explicit resource & thread bounds**: bound thread pools, DB connection pools (`HikariCP`), HTTP client timeouts, and queue capacities—unbounded executors fail catastrophically under backpressure.

## Key Primitives & Workflows
1. **Modern Java & Spring Boot**:
   - Use Java 17/21 `record` for DTOs, `Optional` only for return types (never fields/params), and constructor injection (`final` fields) instead of field `@Autowired`.
   - Validate inputs with Jakarta Bean Validation (`@Valid`, `@NotBlank`).
2. **Transactions & Persistence**:
   - Keep `@Transactional` short and strictly around DB operations—never hold a DB connection open across external HTTP/RPC calls.
   - Avoid N+1 queries in JPA/Hibernate via `JOIN FETCH` or `@EntityGraph`.
3. **Concurrency & JVM**:
   - Prefer Java 21 Virtual Threads (`Executors.newVirtualThreadPerTaskExecutor()`) for blocking I/O workloads; avoid `synchronized` pinning around long I/O (use `ReentrantLock`).
   - Use `ZGC` or `G1GC` with explicit `-Xms`/`-Xmx` container-aware limits.

## Production Pitfalls
- **`@Transactional` self-invocation**: calling a `@Transactional` method from inside the same class bypasses the Spring proxy.
- **ThreadLocal leaks** in pooled threads (especially MDC/auth context if not cleared in `finally`).
- **Connection pool exhaustion**: `HikariPool` timeouts caused by long transactions or missing query indexes.

## Verification Checklist
- [ ] `mvn test` / `./gradlew test` passes with JUnit 5 + Mockito/Testcontainers.
- [ ] `@Transactional` methods make zero external network calls.
- [ ] Connection pool sizes, HTTP timeouts, and JVM heap flags are explicitly configured.
