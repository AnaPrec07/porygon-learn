# Pyspark Pipelines sdk

This section is to try to understand the actual code decorators of the pyspark pipelines. 
WHat I see is that you have an sdk available with the code of `form pyspark import pipelines as dp` and `dp` has a large number of decorators to use. 

This is the reference: https://docs.databricks.com/aws/en/ldp/developer/ldp-python-ref-table

## Decorators
This section focuses on the decorators

### @dp.table
supports these parameteres:
- name="<name>",
- comment="<comment>",
- spark_conf={"<key>" : "<value>", "<key>" : "<value>"},
- table_properties={"<key>" : "<value>", "<key>" : "<value>"},
- path="<storage-location-path>",
- partition_cols=["<partition-column>", "<partition-column>"],
- cluster_by_auto = False,
- cluster_by = ["<clustering-column>", "<clustering-column>"],
- schema="schema-definition",
- row_filter = "row-filter-clause",
- private = False,
- replace_using = ["<key-column>", "<key-column>"],
- sequence_by = "<sequence-column>"

Note: There is no `tags` parameter so UC governed tags can’t be set inline here.


I will skip all them for now and focus eon the most relevant for me at this moment, which are: 
- name
- comment
- table_properties: referes to Delta table metadata, not UC tags. 

