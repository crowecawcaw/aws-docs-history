

# Use Amazon OpenSearch Service system tables

AWS services offer system tables: read-only Apache Iceberg tables in your account that hold data about your resources and activity, which you can query with SQL. For an overview, see [Working with system tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/working-with-system-tables.html) in the Amazon S3 User Guide.

With system tables for Amazon OpenSearch Service, an inventory of your domains, OpenSearch Serverless collections, and indexes is stored in tables that you can query to review configuration across your search resources. The tables are stored as fully managed Amazon S3 Tables, in Apache Iceberg format. You can query them with Amazon Athena, Amazon Redshift, or any other engine that is compatible with Apache Iceberg.

With these tables, you can do the following:
+ Review domains by encryption at rest and audit logging.
+ Review collections by type, deletion protection, and standby replicas.

## How Amazon OpenSearch Service system tables work
<a name="opensearch-system-tables-how-it-works"></a>

AWS Glue Data Catalog writes Amazon OpenSearch Service system tables to the `aws-catalog` table bucket in your account and Region. After you turn on [auto-discovery](https://docs.aws.amazon.com/glue/latest/dg/catalog-auto-discovery.html) and [metadata export](https://docs.aws.amazon.com/glue/latest/dg/catalog-system-tables.html) in AWS Glue Data Catalog, it writes an inventory of your Amazon OpenSearch Service resources and keeps it up to date as your resources change.

AWS manages the tables for you, including the schemas, partitioning, compaction, and snapshots. The tables are read-only. You control who can read them.

For how system tables work across AWS services, see [Working with system tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/working-with-system-tables.html) in the Amazon S3 User Guide.

### Storage location
<a name="opensearch-system-tables-storage-location"></a>

The tables are stored in the `aws-catalog` table bucket, in the `opensearch` namespace. Other AWS services store their resource system tables in the same bucket, each in its own namespace.

```text
aws-catalog/                      # S3 Tables bucket (one per account and Region)
  +-- opensearch/                 # Namespace
      +-- domains/                # Table
      +-- collections/            # Table
      +-- indexes/                # Table
```

The following query returns 10 rows from the `domains` table:

```sql
SELECT * FROM "s3tablescatalog/aws-catalog"."opensearch"."domains" LIMIT 10;
```

## Supported system tables
<a name="opensearch-system-tables-supported"></a>

Amazon OpenSearch Service has the following system tables:
+ `domains`: one row for each domain in your account and Region.
+ `collections`: one row for each Serverless collection in your account and Region.
+ `indexes`: one row for each index in your account and Region.

## Enabling system tables
<a name="opensearch-system-tables-enabling"></a>

To turn on and query the tables, see Turning on resource system tables and Permissions for querying system tables in [Working with system tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/working-with-system-tables.html) in the Amazon S3 User Guide.

## Schema and example queries
<a name="opensearch-system-tables-schema-queries"></a>

For the columns and example queries of each table, see [Amazon OpenSearch Service system tables schema and example queries](opensearch-system-tables-schema.md).