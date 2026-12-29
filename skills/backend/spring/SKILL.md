---
name: sde-spring
description: >-
  Spring Boot / Spring Framework engineering workflow. Use when designing REST
  APIs, dependency injection, Spring Data JPA/MyBatis persistence, @Transactional
  boundaries, Spring Security, or actuator/observability and MockMvc tests.
---

# Spring Back-End Skill

## Core Mental Model
- **IoC & explicit boundaries**: wire dependencies via constructor injection (`final` fields), separate `@RestController` (DTO validation + HTTP mapping), `@Service` (domain logic + `@Transactional`), and `Repository` (data access).
- **Proxy-aware design**: `@Transactional`, `@Async`, `@Cacheable`, and `@Retryable` rely on Spring AOP proxies—internal `this.method()` calls bypass them.

## Key Primitives & Workflows
1. **Web & Validation**:
   - Use `@RestControllerAdvice` + `@ExceptionHandler` to map domain exceptions to consistent RFC 7807 `ProblemDetail` responses.
   - Validate request DTOs with `@Valid` and Jakarta Validation annotations.
2. **Persistence & Transactions**:
   - Annotate read-only queries with `@Transactional(readOnly = true)` to skip dirty-checking overhead.
   - Keep `@Transactional` strictly around DB work; never call external HTTP/RPC inside a transaction.
3. **Configuration & Observability**:
   - Bind typed config via `@ConfigurationProperties` (with `@Validated`), expose `/actuator/health` & Prometheus metrics, and trace requests with Micrometer/MDC.
4. **Testing**:
   - Use `@WebMvcTest` for controller slices, `@DataJpaTest` / Testcontainers for real DB queries, and `@SpringBootTest` sparingly for integration smoke tests.

## Production Pitfalls
- **Open-Session-in-View (`spring.jpa.open-in-view=true`)**: keeps DB connections open during view/JSON serialization and hides N+1 queries; set `false` and fetch explicitly.
- **Self-invocation bypassing `@Transactional` / `@Async`**: extract to a separate bean instead of calling `this.foo()`.
- **Swallowed `RestClient` / `WebClient` timeouts**: always configure connect + read timeouts on HTTP client beans.

## Verification Checklist
- [ ] `spring.jpa.open-in-view=false` and zero N+1 queries on hot endpoints.
- [ ] Global `@RestControllerAdvice` handles validation and unexpected errors cleanly.
- [ ] Slice tests (`@WebMvcTest`) and repository/Testcontainers tests pass.
