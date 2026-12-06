

# Amazon MSK system tables

AWS services offer system tables: read-only Apache Iceberg tables in your account that hold data about your resources and activity, which you can query with SQL. For an overview, see [Working with system tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/working-with-system-tables.html) in the *Amazon S3 User Guide*.

With system tables for Amazon MSK, an inventory of your clusters and topics is stored in tables that you can query to review configuration across your streaming resources. The tables are stored as fully managed Amazon S3 Tables, in Apache Iceberg format. You can query them with Amazon Athena, Amazon Redshift, or any other engine that is compatible with Apache Iceberg.

With these tables, you can do the following:
+ Review clusters by public access and encryption in transit.
+ Find topics with a replication factor below 3.

**Topics**
+ [How Amazon MSK system tables work](#msk-system-tables-how-it-works)
+ [Supported system tables](#msk-system-tables-supported)
+ [Enabling system tables](#msk-system-tables-enabling)
+ [Schema and example queries](#msk-system-tables-schema-link)
+ [Amazon MSK system tables schema and example queries](msk-system-tables-schema.md)

## How Amazon MSK system tables work
<a name="msk-system-tables-how-it-works"></a>

Glue Data Catalog writes Amazon MSK system tables to the `aws-catalog` table bucket in your account and Region. After you turn on auto-discovery and metadata export in Glue Data Catalog, it writes an inventory of your Amazon MSK resources and keeps it up to date as your resources change.

AWS manages the tables for you, including the schemas, partitioning, compaction, and snapshots. The tables are read-only. You control who can read them.

For how system tables work across AWS services, see [Working with system tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/working-with-system-tables.html) in the *Amazon S3 User Guide*.

### Storage location
<a name="msk-system-tables-storage-location"></a>

The tables are stored in the `aws-catalog` table bucket, in the `msk` namespace. Other AWS services store their resource system tables in the same bucket, each in its own namespace.

```
aws-catalog/                  # S3 Tables bucket (one per account and Region)
  +-- msk/                    # Namespace
        +-- clusters/         # Table
        +-- topics/           # Table
```

The following query returns 10 rows from the `clusters` table.

```
SELECT * FROM "s3tablescatalog/aws-catalog"."msk"."clusters" LIMIT 10;
```

## Supported system tables
<a name="msk-system-tables-supported"></a>

Amazon MSK has the following system tables:
+ `clusters`: one row for each cluster in your account and Region.
+ `topics`: one row for each topic in your account and Region.

## Enabling system tables
<a name="msk-system-tables-enabling"></a>

To turn on and query the tables, see Turning on resource system tables and Permissions for querying system tables in [Working with system tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/working-with-system-tables.html) in the *Amazon S3 User Guide*.

## Schema and example queries
<a name="msk-system-tables-schema-link"></a>

For the columns and example queries of each table, see [Amazon MSK system tables schema and example queries](msk-system-tables-schema.md).