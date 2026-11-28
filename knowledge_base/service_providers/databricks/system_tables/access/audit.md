# Audit 

## Schema of interest

- `request_params`: Map of key values containing all the request parameters. Depends on request type. For some events, keys that contain SQL definitions are omitted unless you are an account admin or a member of the databricks_pii_access group.


## Considerations

To access and query your account's audit logs, use the audit log system table (Public Preview). Databricks highly discourages you from moving this data outside the platform because it can expose sensitive data and put your deployment at risk. Due to the nature of audit log contents, you are reminded that you are responsible for maintaining the security and preventing misuse of any exported audit logs.

## Actions per event service and category 

### Dashboards
These events are logged at hte worksapce level. HTis sercice includes events related to AI/BI dashboards. 
These events are logged under the `service_name` of `dashboards`.

- Actions related to viweing dashboards (or its details): `getDashboard`, `getPublishedDashboard`, `getDashboardDetails`.
- [Sus]: Actions related to executing queries from dashboards: `executeQuery`, `cancelQuery`, `getQueryResult`
    - Note that while tehy vary, all these have a `dashboard_id` and `statement_id` in the request params.
    - This makes sense because the statement ID is referent to a query executed in an SQL warehouse or a serverless cluster. I believe on-demand clusters don't require the statement id. 
- Actions related to snapshots: `triggerDashboardSnapshot`, `sendDashboardSnapshot`.
    - These are PDF snapshots. 
    - In the first a user downloads a PDF snapshot of a dashboard.
    - In the second A PDF snapshot of a dashboard is sent through a scheduled email or notification destination.
- Other actions:
    - Otehr actions pertain to developing dashboards: trashing, restoring, updating, creating, cloning, publishing, unpublishing, restoring and migrating dashboards. 
    - Other actions partain to scheduling dashboards: create schedule, update schedule, delte schedule. 
    - [Sus] Other actions pertain t subscribig to dashboards: `createSubscription`, `deleteSubscription`.

### Genie One:

[standby]

### Agent Events:
[standby]

## Job Events:
These service includes events related to jobs. These events are logged under the `service_name` of jobs. 
- Job runs: 
    - `cancel`, `cancelAllRuns`, `create`, `delete`, `deleteRun`, `deleteTaskValues`, `repairRun`, `reset`, `runCommand`, `runFailed`, `runNow`, `runSucceeded`, `runStart`, `runSucceeded`, `runTriggered`, `sendRunWebhook`, `setTaskValue`, `submitRun`, `update`.
    - on `runCommand`: Available when verbose audit logs are enabled. Emitted after a command in a notebook is executed by a job run. A command corresponds to a cell in a notebook. Job events don't have `statement_id` in the request_params. 
    - [Sus]:
        - on `runNow`: A user triggers an on-demand job run. Does not have statement_id. 
        - submitRun
    - `runStart`:
        - Emitted when a job run starts after validation and cluster creation. The request parameters emitted from this event depend on the type of tasks in the job. In addition to the parameters listed, they can include:
            - dashboardId (for a SQL dashboard task)
            - filePath (for a SQL file task)
            - notebookPath (for a notebook task)
            - mainClassName (for a Spark JAR task)
            - pythonFile (for a Spark JAR task)
            - projectDirectory (for a dbt task)
            - commands (for a dbt task)
            - packageName (for a Python wheel task)
            - entryPoint (for a Python wheel task)
            - pipelineId (for a pipeline task)
            - queryIds (for a SQL query task)
            - alertId (for a SQL alert task)
    - [Sus] Permissions on jobs: `changeJobAcl`, `resetJobAcl`
    - [sus] `submitRun`: a user submits a one-time run via the API.
- Downlaods: 
    - `getRunOutput`:

## I will skip lakeflow pipeline events
The only I will keep forbeing sus is `changePipelineAcls`.

## I will skip database instance events
Databas instance events are service_name databaseInstance.
The only one I will keep for being sus is the `changeDatabaseInstanceAcl`
That and maybe creating databses in case they can cerate the databse to write using the sesnitive tables. 


