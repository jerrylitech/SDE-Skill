---
name: sde-redis
description: >-
  Redis in-memory data store and caching workflow. Use when designing cache
  strategies (cache-aside, TTL jitter), distributed locks, rate limiters,
  Streams/PubSub queues, or diagnosing hot keys, big keys, and eviction.
---

# Redis Back-End Skill

## Core Mental Model
- **Single-threaded command execution**: O(1) operations are blazingly fast, while one O(N) command (`KEYS *`, huge `SMEMBERS` / `HGETALL`, `DEL` on a million-element key) stalls the entire event loop.
- **Cache is not source of truth**: design for cache misses, cold starts, and evictions gracefully with bounded DB fallback.

## Key Primitives & Workflows
1. **Caching Patterns**:
   - Use **cache-aside** with explicit TTL + random jitter (`ttl + rand(0, 10%)`) to prevent **cache avalanche** (mass simultaneous expiry).
   - Guard against **cache penetration** (non-existent IDs) with short-TTL null placeholders or Bloom filters, and **cache breakdown** (hot-key expiry) with singleflight/mutex rebuilds.
2. **Data Structures & Atomicity**:
   - Strings/Hashes for objects, Sorted Sets (`ZSET`) for leaderboards/delayed queues, `SET ... NX EX` for leases, and **Redis Streams** (`XADD`/`XREADGROUP`/`XACK`) for durable consumer groups.
   - Use **Lua scripts** (`EVALSHA`) or `MULTI/EXEC` for atomic multi-step updates (e.g., sliding-window rate limiting, check-and-release lock token).
   - Use pipelining (`pipeline()`) to batch round trips without blocking other clients.
3. **Memory & Deletion**:
   - Use `SCAN` (never `KEYS *`) for key iteration and `UNLINK` (async free) instead of `DEL` on large keys.
   - Configure `maxmemory-policy` (`allkeys-lru` / `volatile-ttl`) explicitly for cache vs. queue workloads (`noeviction` for Celery/Streams).

## Production Pitfalls
- **Big keys & hot keys**: multi-MB values or single-key >10k QPS saturate single-shard bandwidth; shard hot keys or compress/split payloads.
- **Unsafe distributed locks**: `DEL` without checking the owner token can delete another worker's lock after TTL expiry—release via Lua (`if redis.call("get", k) == v then return redis.call("del", k) end`).
- **Mixing cache & queue in one instance**: `allkeys-lru` eviction can silently drop Celery/Stream state; separate instances or use `noeviction` for queues.

## Verification Checklist
- [ ] Zero `KEYS *` or unbounded `HGETALL`/`SMEMBERS` in production code paths.
- [ ] All cache keys have TTL + jitter and safe miss/fallback handling.
- [ ] `INFO memory`, `SLOWLOG`, and eviction/hit-rate metrics monitored.
