---
name: sde-spark
description: >-
  Apache Spark distributed data processing workflow (PySpark/Spark SQL). Use
  when building ETL pipelines, Parquet/Iceberg lakehouse tables, tuning shuffles
  and partitions, or debugging data skew, OOMs, and spill in Spark jobs.
---

# Spark Data Skill

## Core Mental Model
- **Minimize shuffles, maximize partition balance**: narrow transformations (`map`, `filter`, `withColumn`) pipeline without network I/O; wide transformations (`groupBy`, `join`, `repartition`) trigger shuffle boundaries.
- **DataFrame / Spark SQL over RDDs**: Catalyst optimizer + Tungsten whole-stage codegen only optimize DataFrame/SQL plans—avoid Python UDFs in hot paths.

## Key Primitives & Workflows
1. **Storage & Formats**:
   - Store intermediate/lakehouse tables in **Parquet** (or **Iceberg/Delta**) with ZSTD/Snappy compression, partitioning on low-cardinality date/region keys, and predicate pushdown.
2. **Join & Shuffle Optimization**:
   - Use `broadcast(small_df)` for dimension tables under threshold to eliminate large shuffles.
   - Enable Adaptive Query Execution (`spark.sql.adaptive.enabled=true`, `coalescePartitions.enabled=true`, `skewJoin.enabled=true`).
3. **Python / Vectorized UDFs**:
   - Replace row-by-row Python `@udf` with built-in `pyspark.sql.functions` or Arrow-backed `@pandas_udf` (`Iterator[pd.Series]`).
4. **Sizing & Partitioning**:
   - Target ~128 MB–256 MB per partition after shuffle; use `coalesce(n)` to shrink partitions without a full shuffle and `repartition(n, col)` when redistributing skew.

## Production Pitfalls
- **Data skew (99% tasks done, 1 task stuck)**: a hot `NULL` or default key stalls one executor; filter/salt skewed keys or enable AQE skew join.
- **Small-file explosion**: writing thousands of tiny Parquet files kills downstream read planning; `repartition` or `coalesce` before `write`.
- **Driver OOM (`collect()` / large `broadcast()`)**: never call `.collect()` on unbounded DataFrames in production; write to object storage or `.take(n)`.

## Verification Checklist
- [ ] `df.explain("formatted")` confirms filter pushdown and expected join strategy (`BroadcastHashJoin` vs `SortMergeJoin`).
- [ ] Spark UI Stages show balanced task durations and zero excessive disk spill.
- [ ] Pipeline runs idempotently on rerun (overwrite partition / atomic table commit).
