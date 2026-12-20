

# Asset types for AWS services

This topic describes the assets that participating AWS services make available in AWS Glue Data Catalog, including what each asset contains and how it links to other assets. It also shows how to look up the details stored on each asset by using API operations, and lists the asset types that each service publishes.

To make assets from participating AWS services available in the Data Catalog for your account, see [Enabling auto-discovery in AWS Glue Data Catalog](catalog-auto-discovery.md).

## What an asset contains
<a name="aws-service-assets-concepts"></a>

An asset in the Data Catalog is a record of a resource's metadata. Every asset has an asset type, which identifies the kind of resource that the asset describes. Asset types use the format `namespace::Type`. For example, an AWS Glue table has the asset type `amazon.glue::Table`.

An asset's metadata is organized into fields, and each field holds one value, such as a table's storage format. Related fields are grouped into forms, and each asset type is made up of several forms. For example, an AWS Glue table has a form named `amazon.glue::GlueTable`. This form contains the fields `databaseName` and `lakeFormationRegistration`, among others.

### Fields on every asset
<a name="aws-service-assets-common-fields"></a>

Assets from every service include the following fields.


| Field | Description | 
| --- | --- | 
| Id | The identifier of the asset. For most AWS resources, the identifier is the resource ARN. | 
| AssetTypeId | The asset type, for example amazon.glue::Table. | 
| Name | The name of the asset. | 

### Relationships with other assets
<a name="aws-service-assets-relationships"></a>

Assets link to other assets based on how their underlying resources relate. A resource can belong to another resource, or it can work with or depend on another resource. For example, a table belongs to its database, and a DB cluster depends on its writer DB instance. If a service's assets link to other assets, its section includes a Relationships table with the following columns.


| Column | Description | 
| --- | --- | 
| Belongs to | The parent of the asset. For example, an AWS Glue table belongs to its database, and a schema version belongs to its schema. | 
| Also linked to | Other assets that the resource works with or depends on, other than its parent. For example, a DB cluster depends on its writer DB instance. | 

In the API, these links are stored in the `catalog::RelatedTo` form, as `belongsTo`, `versionOf`, or `relatedTo`.

## Finding asset fields
<a name="aws-service-assets-api-fields"></a>

You can use API operations to find the fields of an asset type, read their values, and filter search results on them.

**To find and use the fields of an asset type**

1. To list the forms of an asset type, call `GetAssetType`.

1. To view the fields in a form, call `GetFormType`. The response includes each field's description and whether you can search or filter on it.

1. To get the field values of an asset, grouped by form, call `GetAsset`. For an AWS Glue table, the identifier is the table ARN.

1. To get a list of items in an asset, such as the columns of a table, call `ListIterableForms`. To get the fields of specific items, call `BatchGetIterableForms`.

1. To filter search results on a field, call `SearchAssets` and specify the field as `form.field`.

### Example: Finding the fields of an AWS Glue table
<a name="aws-service-assets-api-fields-example"></a>

The following example walks through these steps for the AWS Glue table `quarterly_revenue` in the `walkthrough_db` database.

1. To list the forms of the `amazon.glue::Table` asset type, call `GetAssetType`.

   ```bash
   aws glue get-asset-type \
       --identifier "amazon.glue::Table"
   ```

   Example output:

   ```json
   {
       "Id": "amazon.glue::Table",
       "Name": "Table",
       "Forms": {
           "amazon.glue::GlueTable": {
               "FormTypeIdentifier": "amazon.glue::GlueTable"
           },
           "amazon::GlueBasic": {
               "FormTypeIdentifier": "amazon::GlueBasic"
           },
           "amazon::Table": {
               "FormTypeIdentifier": "amazon::Table"
           },
           "catalog::Resource": {
               "FormTypeIdentifier": "catalog::Resource"
           }
       }
   }
   ```

1. To view the fields in the `amazon.glue::GlueTable` form, call `GetFormType`.

   ```bash
   aws glue get-form-type \
       --identifier "amazon.glue::GlueTable"
   ```

   Example output:

   ```json
   {
       "Id": "amazon.glue::GlueTable",
       "Name": "GlueTable",
       "Schema": "$version: \"2.0\"\n\nnamespace amazon.glue\n\n@documentation(\"Glue Data Catalog specific metadata for a table.\")\nstructure GlueTable {\n\n    @documentation(\"The database this table belongs to.\")\n    @required\n    @amazon.glue#searchable(modes: [\"TECHNICAL\"])\n    @amazon.glue#filterable\n    databaseName: String\n\n    @documentation(\"The Hadoop input format class.\")\n    inputFormat: String\n\n    @documentation(\"The Hadoop output format class.\")\n    outputFormat: String\n\n    @documentation(\"The serialization/deserialization library class.\")\n    serdeLibrary: String\n\n    @documentation(\"The table owner as reported by the Glue catalog.\")\n    @amazon.glue#searchable\n    owner: String\n\n    @documentation(\"The retention period for the table data, in days.\")\n    retention: Integer\n\n    @documentation(\"Whether this is a multi-dialect view.\")\n    @amazon.glue#filterable\n    multiDialectViewStatus: MultiDialectViewStatus\n\n    @documentation(\"Whether this table is a materialized view.\")\n    @amazon.glue#filterable\n    materializedViewStatus: MaterializedViewStatus\n\n    @documentation(\"Whether this table is registered with Lake Formation.\")\n    @amazon.glue#filterable\n    lakeFormationRegistration: LakeFormationRegistration\n\n}\n\nenum MultiDialectViewStatus {\n    ENABLED = \"Enabled\"\n    DISABLED = \"Disabled\"\n}\n\nenum MaterializedViewStatus {\n    MATERIALIZED_VIEW = \"MaterializedView\"\n    NOT_MATERIALIZED_VIEW = \"NotMaterializedView\"\n}\n\nenum LakeFormationRegistration {\n    REGISTERED = \"Registered\"\n    NOT_REGISTERED = \"NotRegistered\"\n}\n"
   }
   ```

1. To get the field values of the `quarterly_revenue` table, grouped by form, call `GetAsset` with the table ARN.

   ```bash
   aws glue get-asset \
       --identifier "arn:aws:glue:us-east-1:111122223333:table/walkthrough_db/quarterly_revenue"
   ```

   Example output:

   ```json
   {
       "Id": "arn:aws:glue:us-east-1:111122223333:table/walkthrough_db/quarterly_revenue",
       "Name": "quarterly_revenue",
       "Description": "Quarterly recurring revenue by region",
       "CreatedAt": "2026-10-25T15:47:37.633000-07:00",
       "UpdatedAt": "2026-10-25T15:47:37.633000-07:00",
       "AssetTypeId": "amazon.glue::Table",
       "GlossaryTerms": [],
       "Forms": {
           "amazon.glue::GlueTable": {
               "FormTypeId": "GlueTable",
               "Content": "{\"lakeFormationRegistration\":\"NotRegistered\",\"materializedViewStatus\":\"NotMaterializedView\",\"databaseName\":\"walkthrough_db\",\"multiDialectViewStatus\":\"Disabled\",\"retention\":0}"
           },
           "amazon::Table": {
               "FormTypeId": "Table",
               "Content": "{\"dataLocation\":\"s3://amzn-s3-demo-bucket/quarterly_revenue/\"}"
           },
           "catalog::RelatedTo": {
               "FormTypeId": "RelatedTo",
               "Content": "{\"belongsTo\":\"arn:aws:glue:us-east-1:111122223333:database/walkthrough_db\"}"
           },
           "catalog::Resource": {
               "FormTypeId": "Resource",
               "Content": "{\"accountId\":\"111122223333\",\"name\":\"quarterly_revenue\",\"description\":\"Quarterly recurring revenue by region\",\"region\":\"us-east-1\"}"
           }
       },
       "Attachments": {},
       "IterableForms": {
           "columns": {
               "FormTypeId": "amazon.glue::GlueColumn"
           }
       }
   }
   ```

1. To list the columns of the table, call `ListIterableForms`.

   ```bash
   aws glue list-iterable-forms \
       --asset-identifier "arn:aws:glue:us-east-1:111122223333:table/walkthrough_db/quarterly_revenue" \
       --iterable-form-name "columns"
   ```

   Example output:

   ```json
   {
       "Items": [
           {
               "ItemId": "arn:aws:glue:us-east-1:111122223333:table/walkthrough_db/quarterly_revenue#region",
               "ItemName": "region",
               "GlossaryTerms": []
           },
           {
               "ItemId": "arn:aws:glue:us-east-1:111122223333:table/walkthrough_db/quarterly_revenue#recurring_revenue",
               "ItemName": "recurring_revenue",
               "GlossaryTerms": []
           }
       ]
   }
   ```

   To get the fields of the `region` and `recurring_revenue` columns, call `BatchGetIterableForms`.

   ```bash
   aws glue batch-get-iterable-forms \
       --asset-identifier "arn:aws:glue:us-east-1:111122223333:table/walkthrough_db/quarterly_revenue" \
       --iterable-form-name "columns" \
       --item-identifiers "region" "recurring_revenue"
   ```

   Example output:

   ```json
   {
       "Items": [
           {
               "ItemId": "arn:aws:glue:us-east-1:111122223333:table/walkthrough_db/quarterly_revenue#region",
               "ItemName": "region",
               "GlossaryTerms": [],
               "Forms": {
                   "GlueColumn": {
                       "FormTypeId": "GlueColumn",
                       "Content": "{\"type\":\"string\",\"isPartitionKey\":false}"
                   }
               },
               "Attachments": {}
           },
           {
               "ItemId": "arn:aws:glue:us-east-1:111122223333:table/walkthrough_db/quarterly_revenue#recurring_revenue",
               "ItemName": "recurring_revenue",
               "GlossaryTerms": [],
               "Forms": {
                   "GlueColumn": {
                       "FormTypeId": "GlueColumn",
                       "Content": "{\"type\":\"double\",\"isPartitionKey\":false}"
                   }
               },
               "Attachments": {}
           }
       ],
       "Errors": []
   }
   ```

1. To find the AWS Glue tables in the `walkthrough_db` database, call `SearchAssets` and filter on `amazon.glue::GlueTable.databaseName` equal to `walkthrough_db`.

   ```bash
   aws glue search-assets \
       --filter-clause '{
           "AndAllFilters": [
               {"AttributeFilter": {"Attribute": "namespace", "Operator": "equals", "Value": {"StringValue": "amazon.glue"}}},
               {"AttributeFilter": {"Attribute": "amazon.glue::GlueTable.databaseName", "Operator": "equals", "Value": {"StringValue": "walkthrough_db"}}}
           ]
       }'
   ```

   Example output:

   ```json
   {
       "Items": [
           {
               "Id": "arn:aws:glue:us-east-1:111122223333:table/walkthrough_db/quarterly_revenue",
               "AssetName": "quarterly_revenue",
               "AssetDescription": "Quarterly recurring revenue by region",
               "UpdatedAt": "2026-10-25T15:47:37.633000-07:00",
               "AssetTypeId": "amazon.glue::Table"
           }
       ]
   }
   ```

## Asset types by service
<a name="aws-service-assets-by-service"></a>

The following table lists the asset types that each service publishes. The sections after the table describe each asset type.


| Service | Asset types | 
| --- | --- | 
| [AWS Glue Data Catalog](#aws-service-assets-glue) | Catalog, Database, Table, Reference link | 
| [Amazon Redshift](#aws-service-assets-redshift) | Namespace, Database, Schema, Relation | 
| [Amazon Athena](#aws-service-assets-athena) | Workgroup | 
| [Amazon OpenSearch Service](#aws-service-assets-opensearch) | OpenSearch Service: Domain; OpenSearch Serverless: Collection, Index | 
| [Amazon Simple Storage Service (Amazon S3)](#aws-service-assets-s3) | General purpose bucket; S3 Tables: Table bucket, Namespace, Table; S3 Vectors: Vector bucket, Index | 
| [Amazon Relational Database Service (Amazon RDS) and Amazon Aurora](#aws-service-assets-rds) | DB cluster, DB instance, Database, Schema, Table, View, Materialized view, Foreign table | 
| [Amazon DynamoDB](#aws-service-assets-dynamodb) | Table, Table schema | 
| [Amazon DocumentDB (with MongoDB compatibility)](#aws-service-assets-documentdb) | DB cluster, DB instance | 
| [Amazon Keyspaces (for Apache Cassandra)](#aws-service-assets-keyspaces) | Keyspace, Table, Table schema | 
| [Amazon Neptune](#aws-service-assets-neptune) | Neptune Analytics: Graph; Neptune Database: DB cluster, DB instance | 
| [Amazon ElastiCache](#aws-service-assets-elasticache) | Cache cluster, Replication group, Serverless cache | 
| [Amazon Timestream for InfluxDB](#aws-service-assets-timestream) | DB cluster, DB instance | 
| [AWS Glue Schema Registry](#aws-service-assets-schema-registry) | Schema registry, Schema, Schema version | 
| [Amazon Managed Streaming for Apache Kafka (Amazon MSK)](#aws-service-assets-msk) | Cluster, Topic | 
| [Amazon Kinesis Data Streams](#aws-service-assets-kinesis) | Data stream | 
| [Amazon Data Firehose](#aws-service-assets-firehose) | Firehose stream | 
| [Amazon SageMaker AI](#aws-service-assets-sagemaker) | Model, Model version, Deployable model, Feature group, Dataset, Dataset version, Evaluator, Evaluator version | 

## AWS Glue Data Catalog
<a name="aws-service-assets-glue"></a>

The Data Catalog publishes the following asset types.


| Asset type | Description | 
| --- | --- | 
| Catalog (amazon.glue::Catalog) | A native catalog, a catalog federated from another source, or a resource link to another catalog. Includes its catalog type, storage location, and federation source or link target. | 
| Database (amazon.glue::Database) | A native database, a database federated from another source, or a resource link to another database. Includes its database type, storage location, and federation source or link target. | 
| Table (amazon.glue::Table) | A table or view in a Data Catalog database. Includes its columns, owner, storage format, and AWS Lake Formation registration. | 
| Reference link (amazon::ReferenceLink) | A link to documentation, usage rules, query patterns, or other content. Includes its content URI. | 

### Relationships
<a name="aws-service-assets-glue-relationships"></a>

The following table shows how Data Catalog assets link to other assets.


| Asset type | Belongs to | Also linked to | 
| --- | --- | --- | 
| Catalog | For a nested catalog, its parent catalog | Its root catalog. For a resource link, its target catalog. For a federated catalog, its source in another service, for example Amazon S3 Tables. | 
| Database | Its catalog | For a resource link, its target database. For a federated database, its source in another service, for example Amazon S3 Tables. | 
| Table | Its database | None | 

## Amazon Redshift
<a name="aws-service-assets-redshift"></a>

Amazon Redshift publishes the following asset types.


| Asset type | Description | 
| --- | --- | 
| Namespace (amazon.redshift::Namespace) | A provisioned cluster namespace or an Amazon Redshift Serverless namespace. Includes its namespace ARN and ID. | 
| Database (amazon.redshift::Database) | An Amazon Redshift database, other than a database created from a datashare or from the Data Catalog. Includes its encoding, and its namespace ARN and ID. | 
| Schema (amazon.redshift::Schema) | An Amazon Redshift schema, other than an external schema. Includes its database name, and its namespace ARN and ID. | 
| Relation (amazon.redshift::Relation) | An Amazon Redshift table, view, late-binding view, or materialized view. Includes its columns, owner, distribution style, and sort keys. | 

For the fields of each asset type, see [Amazon Redshift asset types and fields in the AWS Glue Data Catalog](https://docs.aws.amazon.com/redshift/latest/mgmt/metadata-discovery-assets.html) in the *Amazon Redshift Management Guide*.

### Relationships
<a name="aws-service-assets-redshift-relationships"></a>

The following table shows how Amazon Redshift assets link to other assets.


| Asset type | Belongs to | Also linked to | 
| --- | --- | --- | 
| Database | Its namespace | None | 
| Schema | Its database | None | 
| Relation | Its schema | None | 

## Amazon Athena
<a name="aws-service-assets-athena"></a>

Athena publishes the following asset type.


| Asset type | Description | 
| --- | --- | 
| Workgroup (amazon.athena::WorkGroup) | An Athena workgroup. Includes its query engine version, query result settings, and query controls. | 

**Note**  
Workgroup assets are in preview and are available in the following AWS Regions: US East (N. Virginia), US East (Ohio), US West (Oregon), Asia Pacific (Tokyo), and Europe (Ireland).

## Amazon OpenSearch Service
<a name="aws-service-assets-opensearch"></a>

OpenSearch Service publishes the following asset types.


| Asset type | Description | 
| --- | --- | 
| OpenSearch Service domain (amazon.opensearch::Domain) | An OpenSearch Service domain. Includes its engine version, endpoint, network access, node configuration, and encryption and access control settings. | 
| OpenSearch Serverless collection (amazon.opensearch::Collection) | An Amazon OpenSearch Serverless collection. Includes its collection type, collection group name, endpoint, and status. | 
| OpenSearch Serverless index (amazon.opensearch::Index) | An index in an OpenSearch Serverless collection. Includes its fields and their types, and its index settings. | 

### Relationships
<a name="aws-service-assets-opensearch-relationships"></a>

The following table shows how OpenSearch Service assets link to other assets.


| Asset type | Belongs to | Also linked to | 
| --- | --- | --- | 
| OpenSearch Serverless index | Its collection | None | 

## Amazon S3
<a name="aws-service-assets-s3"></a>

Amazon S3 publishes asset types for general purpose buckets, Amazon S3 Tables, and Amazon S3 Vectors.

### General purpose buckets
<a name="aws-service-assets-s3-general-purpose"></a>

The following table describes the asset type for general purpose buckets.


| Asset type | Description | 
| --- | --- | 
| General purpose bucket (amazon.s3::Bucket) | An Amazon S3 general purpose bucket. Includes whether its name is unique across all of Amazon S3 or only within your account and Region. | 

### Amazon S3 Tables
<a name="aws-service-assets-s3-tables"></a>

S3 Tables publishes the following asset types.


| Asset type | Description | 
| --- | --- | 
| Table bucket (amazon.s3tables::Bucket) | An Amazon S3 Tables table bucket. Includes whether it's customer managed or AWS managed, and its default encryption type, AWS Key Management Service (AWS KMS) key, and storage class. | 
| Namespace (amazon.s3tables::Namespace) | A namespace that groups tables in a table bucket. Includes its namespace ID. | 
| Table (amazon.s3tables::Table) | An Apache Iceberg table in a table bucket, including S3 Metadata tables and other tables that AWS manages. Includes its table bucket, namespace, columns, and compaction setting. | 

#### Relationships
<a name="aws-service-assets-s3-tables-relationships"></a>

The following table shows how S3 Tables assets link to other assets.


| Asset type | Belongs to | Also linked to | 
| --- | --- | --- | 
| Namespace | Its table bucket | None | 
| Table | Its namespace | For a replica, its source table | 

### Amazon S3 Vectors
<a name="aws-service-assets-s3-vectors"></a>

S3 Vectors publishes the following asset types.


| Asset type | Description | 
| --- | --- | 
| Vector bucket (amazon.s3vectors::Bucket) | An Amazon S3 Vectors vector bucket. Includes its creation time. | 
| Index (amazon.s3vectors::Index) | A vector index in an S3 Vectors vector bucket. Includes its dimensions, distance metric, data type, and index mode. | 

#### Relationships
<a name="aws-service-assets-s3-vectors-relationships"></a>

The following table shows how S3 Vectors assets link to other assets.


| Asset type | Belongs to | Also linked to | 
| --- | --- | --- | 
| Index | Its vector bucket | None | 

## Amazon RDS and Amazon Aurora
<a name="aws-service-assets-rds"></a>

Amazon RDS and Aurora publish the following asset types.


| Asset type | Description | 
| --- | --- | 
| DB cluster (amazon.rds::DbCluster) | An Aurora DB cluster or an Amazon RDS Multi-AZ DB cluster. Includes its engine and version, endpoints, and encryption, deletion protection, and backup settings. | 
| DB instance (amazon.rds::DbInstance) | An Amazon RDS or Aurora DB instance, either standalone or in a DB cluster. Includes its DB instance class, engine and version, endpoint, and Availability Zone. For a standalone DB instance, also includes whether it's a Multi-AZ deployment. | 
| Database (amazon.rds::Database) | A logical database. Includes its character set and collation. For Amazon Aurora PostgreSQL-Compatible Edition, also includes its owner and installed extensions. | 
| Schema (amazon.rds::Schema) | A schema in a database. For Amazon RDS for Oracle, a database user. Includes its owner. | 
| Table (amazon.rds::Table) | A table in a schema. Includes its columns, keys and constraints, indexes, partitioning, and row-level security settings. | 
| View (amazon.rds::View) | A view in a schema. Includes its columns and security context. | 
| Materialized view (amazon.rds::MaterializedView) | A materialized view in a schema. Includes its columns, indexes, and whether it's populated. | 
| Foreign table (amazon.rds::ForeignTable) | A PostgreSQL foreign table or an Oracle external table, which stores its data outside the database. Includes its columns and access mechanisms. | 

For the fields of each asset type and eligible clusters, see [Preparing metadata for Data Catalog](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.GlueDataCatalog.html) in the *Amazon Aurora User Guide* and [Preparing metadata for Data Catalog](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/RDS.GlueDataCatalog.html) in the *Amazon RDS User Guide*.

### Relationships
<a name="aws-service-assets-rds-relationships"></a>

The following table shows how Amazon RDS and Aurora assets link to other assets.


| Asset type | Belongs to | Also linked to | 
| --- | --- | --- | 
| DB cluster | None | Its writer DB instance and its read replicas | 
| DB instance | For a DB instance in a DB cluster, its DB cluster | Its read replicas. For a read replica, its source DB instance. | 
| Database | Its DB cluster or DB instance | None | 
| Schema | Its database | None | 
| Table | Its schema | The tables that its foreign keys reference | 
| View | Its schema | The tables and views that its query reads directly | 
| Materialized view | Its schema | The tables and views that its query reads directly | 
| Foreign table | Its schema | None | 

A standalone DB instance doesn't belong to a DB cluster. Relationships don't include links to objects that aren't published as assets, such as system schemas and objects that an extension owns.

**Note**  
Schema metadata describes the objects inside a database, such as its schemas, tables, views, and columns. Schema metadata for Aurora PostgreSQL and RDS for Oracle is in preview and is available in the following AWS Regions: US East (N. Virginia), US East (Ohio), US West (Oregon), Asia Pacific (Malaysia), Asia Pacific (Mumbai), Asia Pacific (Thailand), Asia Pacific (Tokyo), Europe (Ireland), and Europe (Spain).

## Amazon DynamoDB
<a name="aws-service-assets-dynamodb"></a>

DynamoDB publishes the following asset types.


| Asset type | Description | 
| --- | --- | 
| Table (amazon.dynamodb::Table) | A DynamoDB table. Includes its billing mode, table class, and encryption, deletion protection, and point-in-time recovery settings. | 
| Table schema (amazon.dynamodb::TableSchema) | The schema of a DynamoDB table. Includes its key attributes and their data types, and its secondary and vector indexes. | 

### Relationships
<a name="aws-service-assets-dynamodb-relationships"></a>

The following table shows how DynamoDB assets link to other assets.


| Asset type | Belongs to | Also linked to | 
| --- | --- | --- | 
| Table schema | Its table | None | 

**Note**  
Table schema assets are in preview and are available in the following AWS Regions: US East (N. Virginia), US East (Ohio), US West (Oregon), Asia Pacific (Malaysia), Asia Pacific (Mumbai), Asia Pacific (Thailand), Asia Pacific (Tokyo), Europe (Ireland), and Europe (Spain).

## Amazon DocumentDB
<a name="aws-service-assets-documentdb"></a>

Amazon DocumentDB publishes the following asset types.


| Asset type | Description | 
| --- | --- | 
| DB cluster (amazon.docdb::DbCluster) | An Amazon DocumentDB DB cluster. Includes its endpoints, engine version, and encryption, deletion protection, and backup settings. | 
| DB instance (amazon.docdb::DbInstance) | A DB instance in an Amazon DocumentDB DB cluster. Includes its DB instance class, Availability Zone, and endpoint. | 

### Relationships
<a name="aws-service-assets-documentdb-relationships"></a>

The following table shows how Amazon DocumentDB assets link to other assets.


| Asset type | Belongs to | Also linked to | 
| --- | --- | --- | 
| DB cluster | None | Its writer DB instance | 
| DB instance | Its DB cluster | None | 

## Amazon Keyspaces
<a name="aws-service-assets-keyspaces"></a>

Amazon Keyspaces publishes the following asset types.


| Asset type | Description | 
| --- | --- | 
| Keyspace (amazon.cassandra::Keyspace) | An Amazon Keyspaces keyspace. Includes its replication strategy and the AWS Regions that it's replicated to. | 
| Table (amazon.cassandra::Table) | A table in a keyspace. Includes its capacity mode, default time to live, and encryption, deletion protection, and point-in-time recovery settings. | 
| Table schema (amazon.cassandra::TableSchema) | The schema of an Amazon Keyspaces table. Includes its columns and their CQL data types, and its partition and clustering keys. | 

### Relationships
<a name="aws-service-assets-keyspaces-relationships"></a>

The following table shows how Amazon Keyspaces assets link to other assets.


| Asset type | Belongs to | Also linked to | 
| --- | --- | --- | 
| Table | Its keyspace | None | 
| Table schema | Its table | None | 

## Amazon Neptune
<a name="aws-service-assets-neptune"></a>

Neptune publishes the following asset types.


| Asset type | Description | 
| --- | --- | 
| Neptune Analytics graph (amazon.neptune::Graph) | An Amazon Neptune Analytics graph. Includes its endpoint, provisioned memory, replica count, and whether vector search is enabled. | 
| DB cluster (amazon.neptune::DbCluster) | A Neptune DB cluster. Includes its endpoints, engine version, and encryption, deletion protection, and backup settings. | 
| DB instance (amazon.neptune::DbInstance) | A DB instance in a Neptune DB cluster. Includes its DB instance class, Availability Zone, endpoint, and whether it's publicly accessible. | 

### Relationships
<a name="aws-service-assets-neptune-relationships"></a>

The following table shows how Neptune assets link to other assets.


| Asset type | Belongs to | Also linked to | 
| --- | --- | --- | 
| DB cluster | None | Its writer DB instance | 
| DB instance | Its DB cluster | None | 

## Amazon ElastiCache
<a name="aws-service-assets-elasticache"></a>

ElastiCache publishes the following asset types.


| Asset type | Description | 
| --- | --- | 
| Cache cluster (amazon.elasticache::CacheCluster) | A Memcached cluster, a single-node Valkey or Redis OSS cluster, or a node in a replication group. Includes its engine and version, node type, and number of nodes. | 
| Replication group (amazon.elasticache::ReplicationGroup) | A Valkey or Redis OSS cluster of one or more shards with replicas. Includes its engine and version, cluster mode, Multi-AZ setting, and automatic failover setting. | 
| Serverless cache (amazon.elasticache::ServerlessCache) | An ElastiCache serverless cache. Includes its engine and version, endpoints, and limits on stored data and processing units. | 

### Relationships
<a name="aws-service-assets-elasticache-relationships"></a>

The following table shows how ElastiCache assets link to other assets.


| Asset type | Belongs to | Also linked to | 
| --- | --- | --- | 
| Cache cluster | For a member of a replication group, its replication group | None | 

## Amazon Timestream for InfluxDB
<a name="aws-service-assets-timestream"></a>

Timestream for InfluxDB publishes the following asset types.


| Asset type | Description | 
| --- | --- | 
| DB cluster (amazon.timestream::DbCluster) | A Timestream for InfluxDB DB cluster. Includes its engine type, deployment type, endpoints, and failover mode. | 
| DB instance (amazon.timestream::DbInstance) | A standalone Timestream for InfluxDB DB instance. Includes its instance type, deployment type, and endpoint. | 

**Note**  
Amazon Timestream for InfluxDB resources aren't available in the following AWS Regions: Africa (Cape Town), Asia Pacific (Hong Kong), Asia Pacific (Hyderabad), Asia Pacific (Melbourne), Asia Pacific (Seoul), Asia Pacific (Thailand), Europe (Zurich), and Israel (Tel Aviv).

## AWS Glue Schema Registry
<a name="aws-service-assets-schema-registry"></a>

AWS Glue Schema Registry publishes the following asset types.


| Asset type | Description | 
| --- | --- | 
| Schema registry (amazon.glue::Registry) | A registry in AWS Glue Schema Registry. Includes its status. | 
| Schema (amazon.glue::Schema) | A schema for streaming records. Includes its data format, compatibility mode, latest version, and fields. | 
| Schema version (amazon.glue::SchemaVersion) | A version of a schema. Includes its schema definition, data format, status, and fields. | 

### Relationships
<a name="aws-service-assets-schema-registry-relationships"></a>

The following table shows how AWS Glue Schema Registry assets link to other assets.


| Asset type | Belongs to | Also linked to | 
| --- | --- | --- | 
| Schema | Its schema registry | None | 
| Schema version | Its schema | None | 

## Amazon MSK
<a name="aws-service-assets-msk"></a>

Amazon MSK publishes the following asset types.


| Asset type | Description | 
| --- | --- | 
| Cluster (amazon.msk::Cluster) | A provisioned Amazon MSK cluster. Includes its Apache Kafka version, broker configuration, and authentication and encryption settings. | 
| Topic (amazon.msk::Topic) | An Apache Kafka topic in an Amazon MSK cluster. Includes its partition count, replication factor, and retention settings. | 

### Relationships
<a name="aws-service-assets-msk-relationships"></a>

The following table shows how Amazon MSK assets link to other assets.


| Asset type | Belongs to | Also linked to | 
| --- | --- | --- | 
| Topic | Its cluster | None | 

## Amazon Kinesis Data Streams
<a name="aws-service-assets-kinesis"></a>

Kinesis Data Streams publishes the following asset type.


| Asset type | Description | 
| --- | --- | 
| Data stream (amazon.kinesis::Stream) | A Kinesis data stream. Includes its status, capacity mode, retention period, and encryption settings. | 

## Amazon Data Firehose
<a name="aws-service-assets-firehose"></a>

Firehose publishes the following asset type.


| Asset type | Description | 
| --- | --- | 
| Firehose stream (amazon.firehose::DeliveryStream) | A Firehose stream. Includes its status, source, destination, and encryption settings. | 

### Relationships
<a name="aws-service-assets-firehose-relationships"></a>

The following table shows how Firehose assets link to other assets.


| Asset type | Belongs to | Also linked to | 
| --- | --- | --- | 
| Firehose stream | None | Its source, either a Kinesis data stream or an Amazon MSK cluster and topic. Its destination, for example a general purpose bucket, an Amazon Redshift table, an OpenSearch index, or an Apache Iceberg table. | 

## Amazon SageMaker AI
<a name="aws-service-assets-sagemaker"></a>

SageMaker AI publishes the following asset types.


| Asset type | Description | 
| --- | --- | 
| Model (amazon.sagemakerai::Model) | A SageMaker AI model or model package group that groups model versions. Includes its Amazon SageMaker Studio domain. | 
| Model version (amazon.sagemakerai::ModelVersion) | A version of a model, logged from a training run or registered in a model registry. Includes its approval status, model artifacts, and model card. | 
| Deployable model (amazon.sagemakerai::DeployableModel) | A model that's ready to deploy for inference. Includes its inference containers and whether network isolation is enabled. | 
| Feature group (amazon.sagemakerai::FeatureGroup) | A group of machine learning features. Includes its feature definitions, status, and online and offline stores. | 
| Dataset (amazon.sagemakerai::DataSet) | A SageMaker AI dataset that groups dataset versions. Includes its SageMaker Studio domain. | 
| Dataset version (amazon.sagemakerai::DataSetVersion) | A version of a dataset that contains synthetic data or data that you provide. Includes its file format, Amazon S3 location, and data quality evaluation. | 
| Evaluator (amazon.sagemakerai::Evaluator) | A SageMaker AI evaluator that groups evaluator versions. Includes its SageMaker Studio domain. | 
| Evaluator version (amazon.sagemakerai::EvaluatorVersion) | A version of an evaluator. This is either a code-based reward function or a prompt-based evaluator that uses a large language model (LLM) as a judge. Includes its evaluator type. | 

### Relationships
<a name="aws-service-assets-sagemaker-relationships"></a>

The following table shows how SageMaker AI assets link to other assets.


| Asset type | Belongs to | Also linked to | 
| --- | --- | --- | 
| Model version | Its model | None | 
| Deployable model | None | Its model version and its model | 
| Feature group | None | The AWS Glue table of its offline store | 
| Dataset version | Its dataset | Its source feature groups | 
| Evaluator version | Its evaluator | None | 