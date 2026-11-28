# Data Quality Resources in Bundles

To add data quality to tables in your bundle, add the resource. No code needed in the actual creation pipeline. 


## Code examples

This deploys alongside your pipeline but runs independently after the table exists.
````
resources:
  quality_monitors:
    bronze_events_monitor:
      table_name: ${var.catalog}.${var.schema}.bronze_events
      assets_dir: /Workspace/Shared/monitors/bronze_events
      output_schema_name: ${var.catalog}.${var.schema}
      time_series:
        timestamp_col: ingestion_time
        granularities: ["1 day"]
````
