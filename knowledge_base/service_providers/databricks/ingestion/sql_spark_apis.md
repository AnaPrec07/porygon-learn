# Ingestion using SQL and Spark APIs

The following table describes the three layers of ingestion products, ordered from most customizable to most managed:
1. Structured Streaming: Apache Spark Structured Streaming is a streaming engine that offers end-to-end fault tolerance with exactly-once processing guarantees using Spark APIs.
2. Lakeflow pipelines: Lakeflow pipelines extend Structured Streaming, offering a declarative framework for creating data pipelines. You can define the transformations to perform on your data, and Lakeflow pipelines manage orchestration, monitoring, data quality, errors, and more. They offer more automation and less overhead than Structured Streaming.
3. Managed Connectors: Fully-managed connectors build on Lakeflow pipelines, offering even more automation for the most popular data sources. They extend Lakeflow pipelines functionality to also include source-specific authentication, CDC, edge case handling, long-term API maintenance, automated retries, automated schema evolution, and so on. Therefore, they offer even more automation for any supported data sources.

For a fully automated ingestion experience, use managed connectors instead of SQL and Spark APIs. I will only focus on S3.

| Source | More customization | Some customization | More automation |
|---|---|---|---|
| Cloud object storage | | | |
| [Auto Loader with Structured Streaming](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/unity-catalog) | | | ✓ Python<br>✓ Scala |
| [Auto Loader with Lakeflow pipelines](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/patterns#pipeline-syntax) | | | ✓ Python<br>✓ SQL |
| [Auto Loader with Databricks SQL](https://docs.databricks.com/aws/en/sql/mv-st/streaming#load-files-with-auto-loader) | | | ✓ SQL |

There are two configurations for ingestion pipelines:

| Use case | Pipeline mode |
|---|---|
| Batch ingestion | [Triggered](https://docs.databricks.com/aws/en/ldp/concepts/pipeline-mode#triggered): Processes new data on a schedule or when manually triggered. |
| Streaming ingestion | [Continuous](https://docs.databricks.com/aws/en/ldp/concepts/pipeline-mode#continuous): Processes new data as it arrives in the source. |