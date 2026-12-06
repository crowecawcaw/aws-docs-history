

# AWS native structured sources

 AWS Context connects AWS native structured sources through AWS Glue Data Catalog. AWS Glue sends the sources' metadata to AWS Context. AWS Context groups these sources into three categories:
+  [AWS Glue tables and Amazon S3 Tables](glue-data-catalog-source.md) – Agents discover and query the data.
+  [Amazon Redshift, DynamoDB, Aurora PostgreSQL, and RDS for Oracle](aurora-redshift-rds-source.md) – Agents discover and query the data through an AWS Glue connection.
+  [Other AWS services](aws-metadata-only-sources.md) – Agents discover metadata only; they can’t query the data.

The following table lists the supported AWS native sources, the category each one belongs to, and how AWS Context retrieves and authorizes data for it.


| Source | Category |  AWS Glue connection | Data retrieval | Authentication for data retrieval | Data access role | Release stage | 
| --- | --- | --- | --- | --- | --- | --- | 
|  AWS Glue tables (Apache Hive, Apache Iceberg, Parquet, CSV) |  [AWS Glue tables and S3 Tables](glue-data-catalog-source.md)  | Not needed | Yes – `ExecuteSql` and agentic retrieval | IAM and AWS Lake Formation | Optional | GA | 
| Amazon S3 Tables |  [AWS Glue tables and S3 Tables](glue-data-catalog-source.md)  | Not needed | Yes – `ExecuteSql` and agentic retrieval | IAM and AWS Lake Formation | Optional | GA | 
| Amazon Redshift provisioned clusters and Amazon Redshift Serverless |  [Databases](aurora-redshift-rds-source.md)  | Required (`REDSHIFT`) | Yes – agentic retrieval |  AWS Secrets Manager or IAM | Optional | GA | 
| Amazon DynamoDB |  [Databases](aurora-redshift-rds-source.md)  | Required (`DYNAMODB`); the connection’s data source | Yes – agentic retrieval | IAM | Optional | GA | 
| Amazon Aurora PostgreSQL-Compatible Edition |  [Databases](aurora-redshift-rds-source.md)  | Required (`POSTGRESQL`) | Yes – agentic retrieval |  AWS Secrets Manager or IAM | Optional | GA | 
| Amazon RDS for Oracle |  [Databases](aurora-redshift-rds-source.md)  | Required (`ORACLE`) | Yes – agentic retrieval |  AWS Secrets Manager | Optional | GA | 
| Amazon RDS for PostgreSQL, Amazon RDS for MySQL, Amazon RDS for MariaDB, Amazon RDS for SQL Server |  [Other AWS services](aws-metadata-only-sources.md)  | Not used | No – metadata only | Not applicable | Not used | Preview | 
| Amazon Athena (workgroups) |  [Other AWS services](aws-metadata-only-sources.md)  | Not used | No – metadata only | Not applicable | Not used | GA | 
| Amazon S3 general purpose buckets |  [Other AWS services](aws-metadata-only-sources.md)  | Not used | No – metadata only | Not applicable | Not used | GA | 
| Amazon SageMaker AI |  [Other AWS services](aws-metadata-only-sources.md)  | Not used | No – metadata only | Not applicable | Not used | Preview | 
|  AWS Glue Schema Registry |  [Other AWS services](aws-metadata-only-sources.md)  | Not used | No – metadata only | Not applicable | Not used | Preview | 
| Amazon MSK |  [Other AWS services](aws-metadata-only-sources.md)  | Not used | No – metadata only | Not applicable | Not used | Preview | 
| Amazon Kinesis Data Streams |  [Other AWS services](aws-metadata-only-sources.md)  | Not used | No – metadata only | Not applicable | Not used | Preview | 
| Amazon Data Firehose |  [Other AWS services](aws-metadata-only-sources.md)  | Not used | No – metadata only | Not applicable | Not used | Preview | 

Every source in the preceding table supports metadata discovery. For business context from AWS Glue Data Catalog, such as business glossaries and metadata forms, see [Business context from AWS Glue Data Catalog](gdc-sources.md).

**Topics**
+ [AWS Glue tables and S3 tables](glue-data-catalog-source.md)
+ [Amazon Redshift, DynamoDB, Aurora PostgreSQL, and RDS for Oracle](aurora-redshift-rds-source.md)
+ [Other AWS services](aws-metadata-only-sources.md)