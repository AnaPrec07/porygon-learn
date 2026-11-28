# Bronze

The bronze layer's job is narrow and non-negotiable: capture source data with as little interpretation as possible, and preserve it durably. Bronze is not where you fix data quality problems, resolve schema disagreements, or make business judgment calls. It is the layer that answers the question "what did the source system actually send us, and when?" — a question you will be grateful you can still answer six months after a silver-layer bug is discovered.

Three principles define a well-built bronze layer: 

1. Structural fidelity, not business fidelity. The one thing bronze is allowed to add is provenance metadata: an ingestion timestamp, a source file name or Kafka offset, a batch or pipeline run ID, and increasingly a _rescued_data column that captures any fields Auto Loader or the ingestion job encountered but didn't expect — schema drift you want visibility into, not data you want silently dropped.

Bronze ingestion should be boring, mechanical, and resilient. On Databricks this almost always means landing files or streaming events into Delta tables using Auto Loader(cloudFiles) for file-based sources, or a streaming connector for Kafka/Kinesis/Event Hubs, writing into Delta with schema evolution enabled so that new source fields don't break the pipeline. 

A useful test for whether something belongs in bronze: could you regenerate this table purely from the source system's raw output plus a timestamp? If the answer requires a lookup table, a business rule, or a judgment call, it belongs downstream. Under Unity Catalog, bronze schemas are also a natural boundary for access control — bronze tables often contain unmasked PII or raw event payloads that only a narrow set of engineering roles should query directly, enforced through Unity Catalog grants, row filters, and column masks rather than through convention alone.

