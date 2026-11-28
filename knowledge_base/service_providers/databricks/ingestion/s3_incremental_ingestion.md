# Set up incremental ingestion from Amazon S3

This article describes how to set up incremental data ingestion from Amazon S3 into Databricks. You'll learn how to securely access source data in a cloud object storage location that corresponds with a Unity Catalog volume (recommended) or a Unity Catalog external location. Then, you'll learn how to ingest the data incrementally into a Unity Catalog managed table using Auto Loader with Lakeflow pipelines.

## Load data using a Unity Catlog External Location

Steps:
1. Confirm access to the external lcoation. This includes creating the connection and then the external location with the pertinent AWS user roles. 
2. Create the managed table
