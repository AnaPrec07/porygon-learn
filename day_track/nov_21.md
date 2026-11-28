# Record for Nov 21 2026

## Goals
- Finish a small data pipeline following certain design principles in databricks to better understand orchestration. 

### Topics
- Designs:
    - Delarative Pipelines
    - Config file driven orchestration
- Databricks resources
    - Pipelines
    - Jobs
    - Auotloader
    - Data Classification and Taggin
    - Data Wuality 
    - Asset Bundles
- Design Principles:
    - Stateful?: Depend on committed state, never on raw arrival. A file landing in S3 means a writer has started or finished, and you can't tell which. A table version, manifest or commit is the only signal that data is complete and visible. Every trigger and every dependency should point at one of these.
    - Model the system as data assets, not tasks. Define what each dataset is and what it depends on, and let the system work out what must run. A task graph says what to execute, and it drifts from the data over time. Declarative pipelines (DLT/Spark Declarative Pipelines) and Airflow's asset model both move this way.
    - Treat completeness as a decision you make explicitly. For each source, decide what "all of it has arrived" means: an expected-files manifest, a watermark, a row-count check or a deadline. Without that decision, "the data is here" is a guess that happens to work until it doesn't.
    - Process only the change. Cost and latency should scale with how much data changed, not with how much exists. Late data is then a normal case you merge in, not an exception that triggers a full rerun.
    - Make every step idempotent and keyed to its input version. Running a step twice on the same input version must give the same result. That makes retries, backfills and replays safe, and it is what lets you give each run an ID tied to code plus input data.
    - Publish a whole run atomically, or not at all. Today's table formats give you transactions per table, not across tables. If consumers must never see half of a run, you need an explicit publish step, such as a branch merge or a pointer swap, that exposes all outputs together.
    - Separate coordination from computation. The orchestrator decides when and in what order. The compute engine decides how. An orchestrator that moves or transforms data becomes a bottleneck and a second place for bugs.
    - Put contracts at every boundary between sources. Schema, types and semantics get checked where data enters, because incorrect types were a leading root cause of data issues in the pipeline-quality study. Silent quality failures in interdependent pipelines are worse than loud ones.
    - Keep physical layout out of the logical dependency graph. Compaction, file sizing and clustering change the files but not the meaning of the data. Run them as independent maintenance on their own schedule, and never let a downstream job wait on them.
    - Design for observability and recovery, not just the happy path. Every dataset should answer three questions: what version is this, what produced it, and what is it waiting on. Failures should be resumable from the last good version, with lineage and run IDs that make them explainable.

## What I'm building (happily change between them as best fit the learning process)
- Ecommerce pipeline for wonderbricks
- RSS for myself 
- Research pipeline for myself

## Resources
- https://community.databricks.com/t5/technical-blog/dynamic-workflow-creation-using-a-config-driven-approach/ba-p/119839

### Time
- 5 hours

