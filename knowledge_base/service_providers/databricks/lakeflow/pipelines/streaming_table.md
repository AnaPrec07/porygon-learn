# Streaming Table

A streaming table is a Delta table with additional support for streaming or incremental data processing. A streaming table can be targeted by one or more flows in a pipeline.

Streaming tables are owned and updated by a single pipeline. You explicitly define streaming tables in the source code of the pipeline. Tables defined by a pipeline can't be changed or updated by any other pipeline. You can define multiple flows to append to a single streaming table.

## Streaming tables for ingestion

Streaming tables are designed for append-only data sources and process inputs only once. This makes them well-suited for ingestion workloads where data arrives continuously and must be reliably captured without reprocessing existing records. Databricks supports ingesting into streaming tables from cloud object storage (using Auto Loader) and from streaming message buses such as Apache Kafka, Azure Event Hubs, and Google Pub/Sub. For ingestion how-tos and code examples, see Load data in pipelines.


