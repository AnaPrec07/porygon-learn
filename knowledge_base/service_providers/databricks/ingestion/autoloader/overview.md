# AutoLoader Overview

## The problem it solves:

The problem Auto Loader solves is deceptively hard to solve well by hand: given a directory that continuously accumulates new files (possibly across a deep partition hierarchy, possibly at a rate of thousands of files per hour), how do you reliably discover only the new files since the last time you processed the directory, without re-listing and re-scanning the entire directory tree every time — an operation that gets slower and more expensive as the directory grows? A naive approach that lists the full directory on every run works fine at a few hundred files and becomes a serious bottleneck at hundreds of thousands. Auto Loader solves this with a structured streaming source, cloudFiles, that maintains its own durable, incremental record of which files it has already processed. It uses either directory listing mode or file notification mode to discover new files.

## How does Auto Loader track ingestion progress?

As files are discovered, their metadata is persisted in a scalable key-value store (RocksDB) in the checkpoint location of your Auto Loader pipeline. This key-value store ensures that data is processed exactly once.

Databricks recommends Auto Loader in Lakeflow pipelines for incremental data ingestion. You do not need to provide a schema or checkpoint location because Lakeflow pipelines automatically manage these settings for your pipelines.

Auto Loader does not guarantee the order in which files are discovered or processed, regardless of whether you use directory listing or file notification mode. Use the following strategies to design your pipelines to handle out-of-order file arrivals.

## File notification mode

File notification mode is the scalable answer for high-volume directories. Instead of listing the directory, Auto Loader configures the cloud provider's native event notification service to push a message every time a new file lands — S3 Event Notifications routed through SQS, or ADLS Gen2 events routed through Azure Event Grid and a Queue Storage queue, or Pub/Sub notifications. Auto Loader then simply drains that queue to discover new files, which scales to very high file counts and very deep partition trees without the cost of repeated directory listings. The tradeoff is that file notification mode requires cloud-provider permissions to create and manage these notification resources (event grid subscriptions, queues, topics), which is a real setup cost — usually a one-time infrastructure task handled by whoever owns cloud IAM in your organization.

# Benefits of Auto Loader over using Structured Streaming directly on files

In Apache Spark, you can read files incrementally using spark.readStream.format(fileFormat).load(directory). Auto Loader provides the following benefits over the file source:

- Scalability: Auto Loader can discover billions of files efficiently. Backfills can be performed asynchronously to avoid wasting any compute resources.
- Performance: The cost of discovering files with Auto Loader scales with the number of files that are being ingested instead of the number of directories that the files may land in. See Configure Auto Loader streams in directory listing mode.
- Schema inference and evolution support: Auto Loader can detect schema drifts, notify you when schema changes happen, and rescue data that would have been otherwise ignored or lost. See How does Auto Loader schema inference work?.
- Cost: Auto Loader uses native cloud APIs to get lists of files that exist in storage. In addition, Auto Loader's file notification mode can help reduce your cloud costs further by avoiding directory listing altogether. Auto Loader can automatically set up file notification services on storage to make file discovery much cheaper.

## Use Auto Loader to load to a Unity Catalog external table

To keep data in a specific storage location, use a Unity Catalog external table instead of a managed table. For example, use an external table to share data with non-Databricks clients or to register existing data. With external tables, you set the storage path. 
To use Auto Loader with a Unity Catalog external table, first register the table with CREATE TABLE ... LOCATION, then stream into it by name. The table location must be inside an external location where you have CREATE EXTERNAL TABLE permissions. The checkpoint location must also live in a Unity Catalog-managed external location. 

## Configure schema inference and evolution in Auto Loader

You can configure Auto Loader to automatically detect the schema of loaded data, allowing you to initialize tables without explicitly declaring the data schema and evolve the table schema as new columns are introduced. This eliminates the need to manually track and apply schema changes over time.

Auto Loader can also "rescue" data that was unexpected (for example, of differing data types) in a JSON blob column, which you can choose to view later using the semi-structured data access APIs.

### Syntax for schema inference and evolution

Specifying a target directory for the cloudFiles.schemaLocation option enables schema inference and evolution. You can choose to use the same directory you specify for the checkpointLocation. If you use Lakeflow pipelines, Databricks manages schema location and other checkpoint information automatically.

### How does Auto Loader schema inference work?

To infer the schema when first reading data, Auto Loader samples the first 50 GB or 1000 files that it discovers, whichever limit is crossed first. Auto Loader stores the schema information in a directory _schemas at the configured cloudFiles.schemaLocation to track schema changes to the input data over time.

By default, Auto Loader schema inference seeks to avoid schema evolution issues due to type mismatches. For formats that don't encode data types (JSON, CSV, and XML), Auto Loader infers all columns as strings (including nested fields in JSON files). For formats with typed schema (Parquet and Avro), Auto Loader samples a subset of files and merges the schemas of individual files. 

### How does AutoLoader schema evolution work?

When Auto Loader detects a new column, the stream stops with an UnknownFieldException. Before your stream throws this error, Auto Loader performs schema inference on the latest micro-batch of data and updates the schema location with the latest schema by merging new columns to the end of the schema. The data types of existing columns remain unchanged.

Databricks recommends configuring Auto Loader streams with Lakeflow Jobs to restart automatically after such schema changes.

### How do partitions work with Auto Loader?

Auto Loader attempts to infer partition columns from the underlying directory structure of the data if the data is laid out in Hive style partitioning. For example, the file path base_path/event=click/date=2021-04-01/f0.json results in the inference of date and event as partition columns. If the underlying directory structure contains conflicting Hive partitions or doesn't contain Hive style partitioning, Auto Loader ignores partition columns.

Auto Loader does not consider partition columns for schema evolution. If you had an initial directory structure like base_path/event=click/date=2021-04-01/f0.json, and then start receiving new files as base_path/event=click/date=2021-04-01/hour=01/f1.json, Auto Loader ignores the hour column. To capture information for new partition columns, set cloudFiles.partitionColumns to a comma-separated list of column names, such as event,date,hour. Auto Loader only parses columns that exist as key=value pairs in your directory structure.

### What is the rescued data column?

When Auto Loader infers the schema, Auto Loader automatically adds a rescued data column to your schema as _rescued_data. You can rename the column or include it when you provide a schema by setting the rescuedDataColumn option.

The rescued data column ensures that Auto Loader rescues columns that don't match the schema instead of dropping them. The rescued data column contains any data that isn't parsed for the following reasons:

- The column is missing from the schema
- Type mismatches
- Case mismatches

The JSON and CSV parsers support three modes when parsing records: PERMISSIVE, DROPMALFORMED, and FAILFAST. When used together with rescuedDataColumn, data type mismatches do not cause Auto Loader to drop records in DROPMALFORMED mode or throw an error in FAILFAST mode. Only corrupt records fail or throw errors, such as incomplete or malformed JSON or CSV. If you use badRecordsPath when parsing JSON or CSV, Auto Loader does not treat data type mismatches as bad records when using the rescuedDataColumn. Auto Loader stores only incomplete and malformed JSON or CSV records in badRecordsPath.

### Override schema inference with schema hints

You can use schema hints to enforce the schema information that you know and expect on an inferred schema. When you know that a column is of a specific data type, or if you want to choose a more general data type (for example, a double instead of an integer), you can provide an arbitrary number of hints for column data types as a string using SQL schema specification syntax.

If a column is not present at the start of the stream, you can also use schema hints to add that column to the inferred schema.

## Monitor and observe Auto Loader

Auto Loader pipelines require active monitoring to detect issues like growing backlogs, schema drift, corrupt data, and stalled streams before they affect downstream consumers. This page describes how to monitor key metrics, query file-level state, build observability dashboards, and troubleshoot common issues.

For production configuration details, see Configure Auto Loader for production workloads. For configuration best practices, see Auto Loader best practices.

## Monitor Auto Loader in Lakeflow pipelines

Databricks recommends using Lakeflow pipelines for production Auto Loader pipelines. To take advantage of its built-in monitoring capabilities:

Store the Lakeflow pipelines event log in a Delta table so it can be queried for observability data. Configure this through the pipeline's advanced settings or the API. For details, see Pipeline event log.

Structure your pipeline for observability. A well-structured Auto Loader pipeline in Lakeflow pipelines includes a {table}_source view (the Auto Loader source definition), a {table}_bronze streaming table (raw data ingestion with _rescued_data and _corrupt_record columns), a corrupt_records_sink that quarantines rows with unparsable data, and a {table} clean view for downstream consumption.

Set expectations on your bronze streaming tables to monitor for schema drift and data corruption. _rescued_data IS NULL detects unexpected schema changes and _corrupt_record IS NULL detects unparsable data. Lakeflow pipelines evaluate these expectations as data arrives and generate an observability trail. You can configure expectations to warn, drop rows, or fail the pipeline.

After creating the event_log_raw view for your pipeline, use the following queries for Auto Loader-specific metrics.


