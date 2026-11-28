# Overview

Governed tags are account-level tags with built-in rules for consistency and control. When you create a governed tag, you also define a tag policy. 

hat policy enforces how the tag can be used. Governed tags can be applied to Unity Catalog objects such as tables and catalogs and workspace objects such as Databricks apps, dashboards, Genie Agents, and notebooks.

Governed tags cannot be applied to compute resources, like SQL warehouses, or jobs, which use a separate tagging mechanism. Governed tags ensure that tags are consistently applied and conform to organizational standards. They help prevent inconsistent naming, unauthorized tag assignments, or incorrect tag values.

## Benefits

Governed tags allow administrators to:
- Mark specific tag keys as governed.
- Define the set of allowed values for each governed tag.
- Control which users and groups can assign governed tags and manage their definitions.

When a tag is governed, it can still be applied to any applicable object. However, the policy ensures that only users with the appropriate permissions can assign values to that tag, and only from a predefined set of allowed values. This governance helps maintain consistency, security, and compliance across metadata tagging in your account.

### What they enable

Governed tags enable a wide range of governance and operational use cases, including:

- Data classification: Enforce the use of standardized tags for sensitive data, regulatory compliance, or business domains.
- Attribute-based access control (ABAC): Use governed tags as attributes in access policies to enforce fine-grained, dynamic permissions based on data classification. See Attribute-based access control in Unity Catalog.
- Cost management: Require cost center or project tags on resources to enable accurate chargeback and reporting.
- Resource discovery: Improve searchability and organization by ensuring consistent tagging across catalogs, schemas, tables, and other assets.
- Certify trusted data: Mark assets that meet your readiness criteria as certified, so data consumers know they can rely on them. See Flag data as certified or deprecated.
- Deprecate stale data: Flag assets that are outdated or no longer maintained as deprecated, so consumers avoid building on stale data. See Flag data as certified or deprecated.


``` 
NOTE: If you create a governed tag with the same key as tags that are already assigned to objects, all existing tag assignments with that key automatically become governed. 
THIS IS SO NICE.
```

[SKIPPED]: For now I am skipping the manage governed tag permissions section, but it will likely be relevant later. You can find it here: https://docs.databricks.com/aws/en/admin/governed-tags/manage-permissions.



## Manual vs. automated tagging

- Manual tagging applies a tag to one object at a time in Catalog Explorer or with SQL. Use it for individual objects or one-off changes. 
- Automated tagging assigns governed tags across many assets for you. Databricks offers several auto-tagging features, each suited to a different job.

### Conceptual

An automation encodes your business rules by conditions you set, then assigns or removes governed tags on the matching assets. After you enable an automation, its runs update the tags as your data and metadata change.

### Automated tagging features:
- Data Classification:
    - what it does: Detects sensitive data using built-in classifiers, such as class.email_address, and tags the columns that match.
    - what it tags: Columns
    - how it works: AI and regular expressions, evaluated against your data
- Custom Classifiers:
    - what it does: Detects data types that are specific to your organization, such as employee IDs or partner codes.
    - what it tags: Columns
    - how it works: AI and regular expressions, evaluated against your data
- Automated Governed Tag Assignemnt:
    - what it does: Certifies and deprecates assets, flags missing required tags, and assigns sensitivity tiers, based on rules you define.
    - what it tags: Tables, columns, and volumes
    - how it works: Deterministic rules, evaluated against metadata
- Tag Propagation:
    - what it does: Copies a governed tag from a source table or column to the derived objects built from it, so classification stays consistent as data moves.
    - What it tags: Tables and columns
    - how it works: Lineage, evaluated when a supported operation runs.

### Sensitive data tagging usecase
To automatically detect and tag sensitive data in columns, use Data Classification instead. 

Examples of good use cases for this include: 
- certify tables that meet your readiness criteria
    - To certify tables that pass your quality bar, create an automation that assigns the certification tag to every table that matches:
        1. For Condition, select Match all and add criteria so that only ready tables match:
            - The owner is one of the principals responsible for production data.
            - The table has a description.
            - The table had more than 100 read queries in the last 30 days.
        2. For Action, assign the system.certification_status tag with the value certified.
- roll up column sensitivity to a table-level sensitivity tier: 
    - To keep table-level classification in sync with sensitive columns found by Data Classification, create an automation that tags a table when any of its columns carries a sensitivity tag
        1. For Condition, select Match any and add Column tag criteria so that a table matches if any of its columns carries class.us_driver_license, class.us_passport, class.us_ssn, or class.us_itin.
        2. For Action, assign your table-level sensitivity tier tag with the value restricted, and select Override existing value so that tables carrying a lower tier are updated.

I will apply both as a test drive. In testing them, I found that the conditions are quite limited and probably not the best thing to use when you want to have a fast response for readiness. Likewise, the tags use the automatic tags by databricks and I didnt actually test for them in this time around because I dind'thave somethign PII in my tables. 

Here is the summary of the tags conditions: 

| Condition | What it matches | Examples |
|---|---|---|
| **Tag** and **Tag value** | Existing governed tags on the asset. Select from the governed tags in your account. | `cost_center` equals `finance`. To match a family of tag keys, such as every `class.` tag, use the **starts with** operator and enter `class.` |
| **Column tag** and **Column tag value** | Governed tags on the table's columns. **Column tag** matches a tag key, and **Column tag value** matches a tag key with a specific value. A table matches when any of its columns carries the tag. Applies to tables only. | Any column carries `class.email_address` or `class.us_ssn`, or any column has `sensitivity` equal to `restricted` |
| **Upstream tag** and **Upstream tag value** | Governed tags on the asset's direct upstream sources in [lineage](https://docs.databricks.com/aws/en/data-governance/unity-catalog/data-lineage): the tables that a table is derived from, or the columns that a column is derived from. Sources can be in any catalog or schema in the metastore, but the automation tags only assets in its scope. Applies to tables and columns. | A direct upstream table carries `pii`, or a direct upstream column has `sensitivity` equal to `restricted` |
| **Read query count** and **Write query count** | The number of queries against the asset in the last 30 days. Applies to tables only. The read query count includes every read of the table, not just user queries. | Read query count equals `0` to find tables with no recorded reads, or is greater than `100` to find heavily used ones |
| **Last queried** | The number of days since the asset was last read or written. Every read of the table is counted, not just user queries. Applies to tables only. | Last queried more than `90` days ago |
| **Created date** and **Last updated** | The number of days since the asset was created or last altered. | Last updated more than `90` days ago, or within the last `30` days |
| **Owner** | The asset's owner, matched against principals you select with **is one of** or **is not one of**. Matching is on the owner itself, so selecting a group matches only assets owned by that group, not assets owned by its members. | Owner **is one of** your data platform admins |
| **Description** | Whether the asset has a description, using **exists** or **does not exist**. | Description **does not exist**, to flag undocumented tables |
| **Column description** | Whether the table's top-level columns have descriptions, using **is present on all columns**, **is missing on 1+ columns**, or **is missing on all columns**. An empty description counts as missing, and a table without columns doesn't match. Applies to tables only. | Column description **is missing on 1+ columns**, to flag tables with undocumented columns |
| **Name** | Whether the asset's name contains a string, using **contains** or **does not contain**. | Name contains `_staging` |
| **Overall status** | Whether all [anomaly detection](https://docs.databricks.com/aws/en/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/) checks passed in the table's most recent scan, using **is healthy** or **is unhealthy**. Applies to tables only. | Overall status **is healthy**, to require tables that pass every check |
| **Freshness** | Whether the table was updated as recently as anomaly detection expects, using **is healthy** or **is unhealthy**. Applies to tables only. | Freshness **is unhealthy**, to flag stale tables |
| **Completeness** | Whether the table received the number of rows that anomaly detection expects, using **is healthy** or **is unhealthy**. Applies to tables only. | Completeness **is unhealthy**, to flag tables that received fewer rows than expected |


