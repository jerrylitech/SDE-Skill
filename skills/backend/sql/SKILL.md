---
name: sde-sql
description: >-
  Relational database and SQL engineering workflow (PostgreSQL/MySQL). Use when
  designing normalized schemas, composite indexes, migrations, debugging slow
  queries with EXPLAIN ANALYZE, or handling transactions, locks, and deadlocks.
---

# SQL Back-End Skill

## Core Mental Model
- **Index for access patterns, not every column**: composite B-Tree index column order follows **equality (`=`) first, then range (`>`, `<`, `BETWEEN`) or `ORDER BY`**.
- **Transactions protect invariants**: keep transactions as short as possible and lock rows in a deterministic order to prevent deadlocks.

## Key Primitives & Workflows
1. **Schema & Migrations**:
   - Use explicit `NOT NULL`, foreign keys, `CHECK` constraints, and `TIMESTAMPTZ` (UTC).
   - Write backward-compatible, forward-only migrations (add nullable column → backfill → add constraint) for zero-downtime deploys.
2. **Query Optimization (`EXPLAIN (ANALYZE, BUFFERS)`)**:
   - Look for `Seq Scan` on large tables, `Rows Removed by Filter`, nested-loop blowups, and disk spills (`Sort Method: external merge`).
   - Replace `OFFSET` pagination on deep pages with **keyset (cursor) pagination** (`WHERE (created_at, id) < ($1, $2)`).
3. **Concurrency & Isolation**:
   - Understand `READ COMMITTED` vs `REPEATABLE READ` / `SERIALIZABLE`.
   - Use `SELECT ... FOR UPDATE SKIP LOCKED` for safe concurrent job queues, and `INSERT ... ON CONFLICT DO UPDATE/NOTHING` for idempotent upserts.

## Production Pitfalls
- **Non-sargable predicates**: wrapping indexed columns in functions (`WHERE DATE(created_at) = ...`) disables index usage; use half-open ranges (`>= '2026-01-01' AND < '2026-01-02'`).
- **N+1 queries** and **`SELECT *`**: fetch only needed columns and batch lookups with `WHERE id = ANY($1)` / `JOIN`.
- **Missing index on foreign keys**: causes slow parent deletes/updates and table-wide lock contention.

## Verification Checklist
- [ ] Critical queries verified with `EXPLAIN ANALYZE` against realistic row counts.
- [ ] Migrations are idempotent/safe for rolling deployments (`CONCURRENTLY` for large indexes).
- [ ] Concurrent write paths use `ON CONFLICT` or explicit locking without deadlocks.
