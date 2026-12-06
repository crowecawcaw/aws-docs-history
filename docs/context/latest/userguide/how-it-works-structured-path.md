

# Structured path

A structured source already describes its own shape through a schema. AWS Context ingests that schema deterministically, creating database, table, and column nodes that mirror the source. There is no language model extraction on this path: the nodes and their relationships come directly from the catalog or database definition, so the result is predictable and repeatable.

Structured sources are either first-party (AWS native) or third-party. AWS Context connects the first-party sources through AWS Glue Data Catalog:
+  [AWS Glue tables and Amazon S3 Tables](glue-data-catalog-source.md) – Agents discover and query the data.
+  [Amazon Redshift, Amazon DynamoDB, Amazon Aurora PostgreSQL, and Amazon RDS for Oracle](aurora-redshift-rds-source.md) – Agents discover and query the data through an AWS Glue connection.
+  [Other AWS services](aws-metadata-only-sources.md) – Agents discover the metadata but can’t query the data.

 AWS Context connects third-party catalogs through AWS Glue connections:
+  [Databricks Unity Catalog](databricks-unity-catalog.md) 
+  [Snowflake](snowflake-horizon.md) 

Access to structured data follows the identity of the requesting user or agent and respects the permissions already defined on the source, such as AWS Lake Formation fine-grained access control.