# Overview

The table lineage system table includes a record for each read or write event on a Unity Catalog table or path. This includes, but is not limited to, job runs, notebook runs, and dashboards updated with the read or write event.

## Note on limitations
Databricks records lineage events from Lakeflow pipelines, notebooks, jobs, Databricks SQL queries, dashboards, Genie Agents, and alerts. Events from other entities aren't supported.



## Relevant columns
- `entity_type`: The type of entity associated with teh lineage record, if any. The value is:
    - `NOTEBOOK`,
    - `JOB`
    - `PIPELINE`
    - `DASHBOARD_V3`
    - `DBSQL_QUERY`
    - `NULL`
    Note: please see the `entity_metadata` column for information on all entities invovled in the lineage record. 
    You also have the fiels: `entity_id` and `entity_run_id` that can help you gather more details on them. 

- `statement_id`: The unique ID of a query statement that generated the lineage event. This is a foreign key to join with query history system table. This value is set when the query is run from a SQL warehouse or serverless compute.
- `direct_access`: Whether the source is directly referenced by the query's target. When true, the source is directly connected to the query's target. When false, the source is an intermediate dependency discovered through view expansion. For example, if a query reads from a view, the lineage record for the view's underlying base table is recorded with direct_access = false.
