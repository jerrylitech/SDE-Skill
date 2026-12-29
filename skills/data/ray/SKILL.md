---
name: sde-ray
description: >-
  Ray distributed Python and data/ML compute workflow (Ray Core, Ray Data,
  Ray Actor pools). Use when scaling embarrassingly parallel tasks, streaming
  ETL/inference pipelines, stateful worker pools, or managing cluster resources.
---

# Ray Data Skill

## Core Mental Model
- **Tasks vs. Actors**: `@ray.remote` functions are stateless parallel tasks; `@ray.remote` classes are stateful **Actors** (ideal for holding loaded models, DB pools, or simulation sandboxes).
- **Ray Data for streaming pipelines**: `ray.data` executes lazy, streaming block-based map/filter/batch pipelines with bounded object-store memory, overlapping I/O, CPU preprocessing, and GPU inference.

## Key Primitives & Workflows
1. **Ray Core & Resource Scheduling**:
   - Declare explicit `num_cpus` / `num_gpus` / custom resources (`@ray.remote(num_gpus=1)`).
   - Use `ray.wait(refs, num_returns=...)` for backpressure and streaming completion instead of blocking on `ray.get(all_refs)` at once.
2. **Ray Data (`Dataset`)**:
   - Load with `ray.data.read_parquet(...)`, transform with `ds.map_batches(fn, batch_size=..., compute=ray.data.ActorPoolStrategy(size=N), num_gpus=1)` for high-throughput batch inference/synthesis.
   - Pass large shared read-only objects via `ray.put(obj)` once instead of capturing them by value in every remote task.
3. **Fault Tolerance & Sandboxing**:
   - Configure `max_retries` / `retry_exceptions` on transient tasks and `max_restarts` on stateful actors.
   - Isolate heavy external sandboxes (e.g., compilers/simulators) into dedicated CPU actor pools so GPU workers never stall.

## Production Pitfalls
- **Object store spilling / OOM**: holding too many unconsumed `ObjectRef`s in a loop causes plasma store spills; bound in-flight refs with `ray.wait`.
- **Closure capture bloat**: capturing large DataFrames/weights inside `@ray.remote` functions serializes them per task; use `ray.put()`.
- **Deadlocks from nested `ray.get`**: calling `ray.get` inside many tasks can exhaust worker slots if not yielding or sized properly.

## Verification Checklist
- [ ] In-flight `ObjectRef` queue is bounded via `ray.wait` or `ray.data` streaming execution.
- [ ] Ray Dashboard shows balanced CPU/GPU utilization and minimal object-store disk spill.
- [ ] Actor failures/timeouts recover cleanly without hanging the driver.
