# External Locations

Unity Catalog and the built-in Databricks Hive metastore use default locations for managed tables. Unity Catalog introduces several new securable objects to grant privileges to data in cloud object storage.

- storage credential
A Unity Catalog object used to abstract long term credentials from cloud storage providers.

- external location
A Unity Catalog object used to associate a cloud object storage URI with a storage credential.

- external table
A Unity Catalog table created in a Unity Catalog-managed external location.

## External Location

An external location is a securable object that combines a storage path with a storage credential that authorizes access to that path.

An external location's creator is its initial owner. An external location's owner and users with the MANAGE privilege can modify the external location's name, URI, and storage credential.

After an external location is created, you can grant access to it to account-level principals (users and groups).

A user or group with permission to use an external location can access any storage path within the location's path without direct access to the storage credential.

External location names are unqualified and must be unique within the metastore.

The storage path of any external location cannot be contained within another external location's storage path, or within an external table's storage path using an explicit storage credential.

## External tables

An external table is a table that references an external storage path by using a LOCATION clause.

The storage path should be contained in an existing external location to which you have been granted access.

Alternatively you can reference a storage credential to which you have been granted access.

Using external tables abstracts away the storage path, external location, and storage credential for users who are granted access to the external table.

## Volumes

Volumes are Unity Catalog objects representing a logical volume of storage in a cloud object storage location. Volumes provide capabilities for accessing, storing, governing, and organizing files. While tables provide governance over tabular datasets, volumes add governance over non-tabular datasets. You can use volumes to store and access files in any format, including structured, semi-structured, and unstructured data.

Volumes are siblings to tables, views, and other objects organized under a schema in Unity Catalog.

A volume can be managed or external.

### Managed Volume

A managed volume is a Unity Catalog-governed storage volume created within the managed storage location of the containing schema. Managed volumes allow the creation of governed storage for working with files without the overhead of external locations and storage credentials. You do not need to specify a location when creating a managed volume, and all file access for data in managed volumes is through paths managed by Unity Catalog.

## External Volume

An external volume is a Unity Catalog-governed storage volume registered against a directory within an external location.

