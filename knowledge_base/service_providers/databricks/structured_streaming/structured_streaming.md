# Structured Streaming

Auto Loader is a source — it plugs into Structured Streaming, which is the actual execution engine underneath essentially all streaming (and AvailableNow-triggered incremental batch) workloads in Databricks. It's worth understanding Structured Streaming's model directly, because it underlies Auto Loader, Kafka ingestion, and Lakeflow pipelines alike.

Structured Streaming's core idea, which was genuinely novel when Spark introduced it, is: treat a stream as an unbounded table, and let you write ordinary batch-style DataFrame transformations against it. You don't write special "streaming operators" for filtering, joining, or aggregating — you write the same select, filter, groupBy, and join you'd write against a static DataFrame, and the engine figures out how to execute that logic incrementally as new data arrives.

Under the hood, a Structured Streaming query executes as a series of micro-batches by default: the engine looks at what new data has arrived since the last micro-batch, processes exactly that increment through your transformation logic, and writes the result. Each micro-batch is itself an ordinary Spark job with its own plan, stages, and tasks — which is why the same Spark UI and the same debugging techniques you'd use for batch jobs apply directly to streaming jobs, and why Photon acceleration extends to streaming as well.

Checkpointing is the mechanism that makes all of this reliable. Every streaming query is configured with a checkpointLocation — a directory (in cloud storage, typically alongside or under your Delta tables) where the engine durably records two things:
- The offsets it has processed
- The state of any stateful operation

If a streaming query fails or a cluster is restarted, restarting the query against the same checkpoint location resumes exactly where it left off — no reprocessing, no gaps, no manual bookkeeping of "where did we get to."

This is the single most important operational rule for streaming on Databricks: never delete or reuse a checkpoint location across logically different queries.

