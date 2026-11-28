# Ingest data from cloud object storage

With Auto Loader in Lakeflow pipelines, you can ingest new files incrementally while pipelines manage schema and checkpoint settings. On serverless compute, Databricks also manages the compute infrastructure.

## Auto Loader 
Auto Loader incrementally and efficiently processes new data files as they arrive in cloud storage without additional setup. Auto Loader provides a Structured Streaming source called cloudFiles. Given an input directory path on the cloud file storage, the cloudFiles source automatically processes new files as they arrive, with the option of also processing existing files in that directory.

## COPY INTO
With COPY INTO, SQL users can idempotently and incrementally ingest data from cloud object storage into Delta tables. You can use COPY INTO in Databricks SQL, notebooks, and Lakeflow Jobs.

## When to use COPY INTO and when to use Auto Loader

1. If you're going to ingest files in the order of thousands over time, you can use COPY INTO. If you are expecting files in the order of millions or more over time, use Auto Loader. Auto Loader requires fewer total operations to discover files compared to COPY INTO and can split the processing into multiple batches, which means that Auto Loader is less expensive and more efficient at scale.
2. If your data schema is going to evolve frequently, Auto Loader provides better primitive data types around schema inference and evolution. See Configure schema inference and evolution in Auto Loader for more details.
3. Loading a subset of re-uploaded files can be a bit easier to manage with COPY INTO. With Auto Loader, it's harder to reprocess a select subset of files. However, you can use COPY INTO to reload the subset of files while an Auto Loader stream is running simultaneously. [note: this is a good idea for setup.]
4. For an even more scalable and robust file ingestion experience, Auto Loader enables SQL users to leverage streaming tables.

If your data arrives once per day you can run auto loader in batch mode with the `trigger_once` parameter set to `true`. In this mode, `AutoLoader` still keeps track of new files even when there's not an active cluster running. It just waits to actually process them until you run the AutoLoader code agian manually or as part of a scheduled job. [this means something else needs to trigger it].

You can simplify deployment of scalable, incremental ingestion infrastructure with Auto Loader and Lakeflow pipelines. Lakeflow pipelines do not use the standard interactive execution found in notebooks; instead, they emphasize deployment of infrastructure ready for production.
