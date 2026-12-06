

# Other AWS services

Through AWS Glue Data Catalog, AWS Context discovers resources and their metadata from other AWS services. Agents can use this metadata to answer questions, but they can’t query the data in these services. These services need no data access role and no AWS Glue connection.

These services come through the same AWS Glue Data Catalog connection as AWS Glue tables, with the default catalog ARN as `dataSource.location.arn`, and the same ingestion role. They have the same auto-discovery prerequisite as [AWS Glue tables and Amazon S3 Tables](glue-data-catalog-source.md). AWS Glue sends their metadata to AWS Context; there’s no manual import.

To include a service, add a selector with a `glueService` segment whose `id` is the service ID. The following table lists each service, its `glueService` id, and what AWS Context receives.


| Service |  `glueService` id | What AWS Context receives | 
| --- | --- | --- | 
| Amazon Athena |  `ATHENA`  | Workgroups: status, engine, output location, and the per-query bytes-scanned limit. | 
| Amazon S3 general purpose buckets |  `S3`  | Buckets. A bucket is one asset; individual objects aren’t ingested. | 
| Amazon SageMaker AI |  `SAGEMAKER_AI`  | Models, model versions, deployable models (endpoints), datasets and dataset versions, evaluators and evaluator versions, and feature groups. | 
|  AWS Glue Schema Registry |  `GLUE_SCHEMA_REGISTRY`  | Registries, schemas, and schema versions. | 
| Amazon MSK |  `MSK`  | Clusters and topics. | 
| Amazon Kinesis Data Streams |  `KINESIS`  | Streams. | 
| Amazon Data Firehose |  `FIREHOSE`  | Firehose streams (delivery streams). | 
| Amazon RDS for PostgreSQL, Amazon RDS for MySQL, Amazon RDS for MariaDB, and Amazon RDS for SQL Server |  `RDS`  | Databases, schemas, tables, and views. Metadata only; you can’t map an AWS Glue connection to them. | 

The metadata-only engines are Amazon RDS for PostgreSQL, Amazon RDS for MySQL, Amazon RDS for MariaDB, and Amazon RDS for SQL Server. They use the same `glueService` id, `RDS`, as the queryable Aurora PostgreSQL and RDS for Oracle engines.

A selector whose `path` is `[ { "level": "glueService", "id": "ATHENA" } ]` includes every Amazon Athena workgroup in the catalog. In the AWS Context console, these services appear under **Available data**, organized by service.

 **Data lineage** 

 AWS Context also receives the data lineage that AWS Glue records. For more information, see [Data lineage](gdc-lineage.md).

## Permissions for other AWS services
<a name="metadata-only-permissions"></a>

These services need only the ingestion role, which AWS Glue assumes to send their metadata to AWS Context. They come through the same AWS Glue Data Catalog connection and ingestion role as AWS Glue tables. For the ingestion role’s trust policy and permissions policy, see [Permissions for AWS Glue tables and Amazon S3 Tables](glue-data-catalog-source.md#glue-tables-permissions). These services don’t use a data access role, because agents can’t query their data.