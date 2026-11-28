# Lakeflow Pipelines

You can simplify deployment of scalable, incremental ingestion infrastructure with Auto Loader and Lakeflow pipelines. Lakeflow pipelines do not use the standard interactive execution found in notebooks; instead, they emphasize deployment of infrastructure ready for production.

A Lakeflow pipeline is defined as a set of table and view declarations, typically written in PySpark or SQL, that reference each other.

## Commands

The @dlt.table decorator declares a table; dlt.read_stream(...) declares a streaming dependency on another table in the same pipeline. Note what's absent from this code compared to the raw Structured Streaming version earlier: no checkpointLocation, no explicit writeStream, no manual toTable call. The pipeline runtime manages checkpoints for every table in the pipeline automatically, infers the dependency graph from which tables reference which other tables, and orchestrates execution in the correct order.