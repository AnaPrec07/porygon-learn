# Overview

Every Lakehouse claim you've heard — "ACID transactions on your data lake," "time travel for your tables," "one copy of data for BI and AI" — rests on a surprisingly modest piece of engineering: a folder of Parquet files sitting next to a folder of JSON.

That's Delta Lake, stripped of marketing. There is no proprietary database engine hiding underneath, no special block storage, no exotic file format you need a Databricks cluster to read. It is an open-source storage format and protocol, built on commodity object storage (S3, ADLS, GCS) and the Parquet columnar format, augmented with a transaction log that turns a directory of immutable files into something that behaves like a table.

We'll start from the file format at the very bottom of the stack — Parquet — and build upward through the transaction log, the ACID protocol, time travel and retention, schema governance, layout optimization, interoperability, and change data capture. By the end, you should be able to open a _delta_log directory in a terminal and read it like a story.

## Structure

A Parquet file has internal structure worth knowing: 

- Row groups: A Parquet file is divided into one or more row groups, each holding a horizontal slice of rows (commonly on the order of tens to low hundreds of megabytes of data). Row groups are the unit of parallelism for readers — a query engine can assign different row groups to different tasks. 

- Column chunks: Within a row group, data is further split by column, and each column chunk is stored contiguously, enabling the columnar reads described above. 

- Pages: Column chunks are broken into pages, the smallest unit of encoding and compression. Pages carry encoded values plus, critically, statistics: min/max value and null count.

- Footer: At the end of the file sits a footer containing the schema, row group offsets, and per-column statistics for each row group. A reader opens a Parquet file by seeking to the footer first, then decides which row groups and column chunks it actually needs to fetch — this is what makes Parquet "self-describing" and enables predicate pushdown (the engine evaluates WHERE-clause filters as early as possible, at the storage layer, instead of reading everything and filtering afterward) and column pruning (reading only the columns a query actually references) without a separate catalog.

## Parquet Properties

Two properties of Parquet matter enormously for Delta Lake:
- Parquet files are immutable: Once written, a Parquet file is never edited in place. Any change to the logical data — an update, a delete, a schema change — is implemented by writing new Parquet files and, in Delta's case, recording in the log that the old files are no longer part of the table's current state.
- Statistics enable data skipping: Delta Lake collects and stores min/max statistics for a configurable number of leading columns directly in the transaction log (not just in the Parquet footer), so the query planner can decide which files to skip before it opens a single file.

Delta adds nothing to the Parquet file itself — a .parquet file inside a Delta table directory is completely standard and can be opened by any Parquet reader, including pandas, DuckDB, or a plain Spark job with no knowledge of Delta. What makes it a Delta table is entirely the log sitting alongside it.

## The _delta_log transaction log structure

The _delta_log directory is the entire brain of the table. Everything else is just data. A given Parquet file may or may not be "part of the table" at any given version.

Note that the book expands on commit directories inside the delta log, but I consider that to be out-of-scope for this read through. The `_commits/` directory is optional becuase it only appears on tables using **coordianted commits**, and coordinated commits its out of scope. Too advanced and not relevant a the moment. 

## What are commits 
Note that commits is not the same as coordianted commits. Commits are part of the delta log. Commits are numbered json files. 
Every write to a Delta table — an INSERT, an UPDATE, a MERGE, a schema change, an OPTIMIZE — produces one new JSON file in _delta_log, named with a zero-padded, monotonically increasing version number.
Each JSON file contains a sequence of newline-delimited JSON records called **actions**.
The core action types are: 
1. `metaData`: the table's schema, partition columns, and configuration properties. Written on table creation and whenever schema evolves.
2. `add`
3. `remove`
4. `commitInfo`: metadata about the operation itself: the operation name (WRITE, MERGE, DELETE, OPTIMIZE, …), the user, timestamp, and operation metrics (rows added, rows removed, etc.) — this is what powers DESCRIBE HISTORY.
5. `protocol`: Declares the minimum reader and writer protocol versions required to correctly interpret the table, gating which table features (column mapping, deletion vectors, liquid clustering, etc.) a client must support.
6. `txn`: records idempotent transaction identifiers, used to make streaming writes (e.g., from Structured Streaming or Lakeflow Declarative Pipelines — Databricks' declarative pipeline framework, formerly known as Delta Live Tables/DLT) exactly-once even across job retries.

THe current state of a table is the replay of all commits. To know which files exist "right now," a reader doesn't need every JSON file ever written from the beginning of time — but conceptually, the table state at version N is defined as: start from version 0, apply every add and remove action in order through version N, and the surviving set of add-ed-but-not-yet-remove-d files is the table. Replaying thousands of JSON files for every query would be slow, which is why Delta periodically writes checkpoints. 

Checkpoints are Parquet snapshots of the log itself. By default, every 10 commits (configurable via delta.checkpointInterval), the engine writes a `<version>.checkpoint.parquet` file that contains the fully materialized set of active add actions and current metaData/protocol state as of that version, encoded as Parquet rows rather than JSON. A _last_checkpoint file records which checkpoint is most recent. A reader opening the table then only needs: the latest checkpoint, plus any JSON commits written after it, to reconstruct current state — turning an O(N) replay into an O(checkpoint interval) one.

Note: Saying that it has "jsut the active adds" is a simplified version, but we'lkl keep it for now. Expanding on `VACUUM`, `remove` and `txn` is out of scope for the moment. 

For very high-commit-rate tables the mechanics evolve, but the core idea is unchanged: JSON is the source of truth for individual commits, Parquet checkpoints are a materialized cache of that truth for fast reads. I am having `delete vectors` to be out of scope at the moment as well. 

## ACID Guarantees and Optimistic Concurrencty Control

- Atomicity: In the delta lake, the atomicity comes from the fact that a single commit is a single new file in the `_delta_log`. A writer never mutates existing JSON files or existing Parquet files; it only ever proposes a brand-new file with the next sequential version number. If that file write succeeds, the commit is atomic and visible; if it fails partway (job crashes, network drops), no partial state is ever visible to readers because the JSON file either exists in full or doesn't exist at all from the perspective of anyone listing the directory.
- Consistency: It is enforced because every commit must pass schema and protocol validation before it's accepted — you cannot commit a version that violates the table's schema or that a client's protocol version can't safely interpret. 
- Isolation: This is achieved via optimistic concurrency control (OCC), and this is the part worth understanding mechanically, because it explains real production failure modes (ConcurrentAppendException, ConcurrentDeleteReadException, etc.) that you will eventually see in job logs. [`OUT OF SCOPE`].
- Durability: Is inherited from the underlying object store: once a Parquet file or JSON commit is written and acknowledged, it benefits from whatever redundancy guarantees S3/ADLS/GCS provide (typically 99.999999999%-class durability), the same guarantee any other object in that bucket enjoys.

## Time travel, VACUUM, and retention

Because remove actions never actually delete bytes at commit time, and because the log is an ordered, replayable history of every commit, Delta Lake can reconstruct the table exactly as it existed at any prior version or timestamp. This is time travel, and it is a direct, almost free consequence of the log design rather than a bolted-on feature.

Time Travel has real, everyday uses beyond disaster recovery: 
1. Reproducible ML training
2. Debugging pipeline regressions
3. Undoing Mistakes

Time travel is bounded, however, by two retention mechanisms working together, and understanding the interplay is essential for compliance-sensitive architectures.

1. Log retention
2. Deleted file retention: governed in practice by the VACUUM command, controls how long Parquet files that are no longer referenced by the current table version (i.e., files touched by a remove action) are kept on disk before being physically deleted from storage.

The default retention threshold for VACUUM is 7 days (168 hours), and Databricks enforces this as a safety floor by default: you cannot casually vacuum with a shorter window without explicitly disabling the safety

## Schema Evolution

Because the table's schema is itself just a field in the metaData action of the log, schema is a first-class, versioned, transactional property of a Delta table. 

Schema enforcement means that by default, any write that doesn't match the target table's schema is rejected before it's committed, rather than silently succeeding and corrupting downstream readers with mismatched or null-shifted columns.

Schema evolution is the escape hatch: when you do want the table's schema to grow to accommodate new columns.

- `mergeSchema`: permits additive evolution — new nullable columns can appear, and they'll be backfilled as NULL for all previously written rows — but it does not permit destructive or ambiguous changes like dropping a column or narrowing a type.

### The case of MERGE INTO:
Merge into is a psecial case. `MERGE INTO` has no per-statement option equivalent to mergeSchema; the session-wide spark.databricks.delta.schema.autoMerge.enabled conf introduced above is the sole lever that governs whether a MERGE is allowed to evolve the target schema. Without it enabled, a MERGE whose INSERT/UPDATE clauses reference a new source column that doesn't exist in the target will fail — which is usually the correct, safe default for a slowly-changing-dimension pipeline you don't want silently growing new columns from an upstream schema change you haven't

The practical implication: because it's a session-level (or cluster/notebook-level) setting rather than a per-statement option, turning it on to let one MERGE evolve its target also loosens schema enforcement for every other batch write and MERGE running in that same session until it's turned back off — so treat it as a scoped, temporary toggle around the specific statement that needs it, not a setting to leave on globally.

### Column mapping: 

A related but distinct capability is column mapping(delta.columnMapping.mode = 'name'), which decouples a column's logical name from its physical storage location in the underlying Parquet files. This is what allows renaming and dropping columns without rewriting every Parquet file in the table, and it's a prerequisite table feature for several newer capabilities (including some Iceberg/UniForm interoperability paths discussed below). 

Schema changes show up in DESCRIBE HISTORY like any other commit, giving you a change log for the table's structure, not just its data — and combined with Unity Catalog's centralized schema and lineage tracking (covered in depth in Chapter 4), this becomes the backbone of a genuine data contract discipline across an organization.

### Takeaway for the architect:
Enforcement-by-default plus explicit, auditable evolution is exactly the balance you want at the boundary between "many independent teams write to shared tables" and "downstream consumers need a stable contract.

## Optimize

LEFT unmanaged, a Delta table accumulates a large number of small files — every micro-batch streaming write, every small ad hoc job, every partial MERGE contributes new Parquet files, and small files are the classic performance killer in any distributed engine, because the per-file overhead (opening a file, reading its footer, scheduling a task) starts to dominate actual data-processing time. Delta Lake provides OPTIMIZE specifically to address this, along with two complementary strategies for physically arranging data to accelerate selective queries.

- Optimize (bin-packing/compaction): At its simplest, OPTIMIZE rewrites a table's small files into fewer, larger files, committing the new, larger files via ordinary add/remove actions — this operation is just another transaction in the log, subject to the same OCC rules as any write. The target file size is tunable via delta.targetFileSize and historically defaulted to a flat target around 1 GB.

- Z-ordering: on top of compaction. Ordinary Hive-style partitioning physically segregates data into separate directories by a partition column (e.g., transaction_date=2026-07-18/), which is excellent for skipping entire directories when a query filters on that column, but poor for high-cardinality columns and useless for accelerating filters on non-partition columns.

[LO VOY A DEJAR HASTA AQUÍ POR AHORA].

