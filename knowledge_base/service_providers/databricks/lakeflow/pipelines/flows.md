# Laflow Pipepeline Flos

Data is processed in pipelines through flows. Each flow consists of a query and, typically, a target. The flow processes the query, either as a batch, or incrementally as a stream of data into the target. A flow lives within a Lakeflow pipeline.

Typically, flows are defined automatically when you create a query in a pipeline that updates a target, but you can also explicitly define additional flows for more complex processing, such as appending to a single target from multiple sources.

When you create a query in a pipeline that updates a target, a default flow is defined automatically. For a streaming table, the default flow is an append flow that adds new rows with each update, and it has the same name as the target. Creating a flow and its target in a single step is the most common way to use pipelines, and you can use it to ingest or transform data.