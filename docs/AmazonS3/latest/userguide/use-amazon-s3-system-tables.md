

# Use Amazon S3 system tables

AWS services offer system tables: read-only Apache Iceberg tables in your account that hold data about your resources and activity, which you can query with SQL. For an overview, see [Working with system tables](working-with-system-tables.md).

Amazon S3 system tables include an inventory of your general purpose buckets, table buckets, and vector buckets. They also include metadata for the objects in your buckets, your storage metrics, and the requests made to your buckets.

With these tables, you can do the following:
+ List your general purpose buckets, table buckets, and vector buckets.
+ Find objects by storage class, encryption type, or tags.
+ Track storage usage and activity over time.
+ See who is accessing your buckets and which requests fail.

## How Amazon S3 system tables work
<a name="s3-system-tables-how-they-work"></a>

Amazon S3 system tables are stored in three AWS managed table buckets in your account and Region.


| Table bucket | Contains | 
| --- | --- | 
| aws-catalog | Inventories of your general purpose buckets, table buckets, and vector buckets | 
| aws-s3 | Object metadata and storage metrics | 
| aws-cloudwatch | Server access logs | 

For how AWS creates and maintains system tables, see [How system tables work](working-with-system-tables.md#system-tables-how-they-work).

### Storage location
<a name="s3-system-tables-storage-location"></a>

Each group of tables has its own namespace. Amazon S3 Metadata uses one namespace for each source bucket, and Amazon S3 Storage Lens uses one namespace for each Storage Lens configuration.

```
aws-catalog/
  +-- s3/                             # General purpose buckets
  |   +-- buckets/
  +-- s3tables/                       # S3 Tables
  |   +-- buckets/
  |   +-- namespaces/
  |   +-- tables/
  |   +-- table_columns/
  +-- s3vectors/                      # S3 Vectors
      +-- buckets/
      +-- indexes/
aws-s3/
  +-- b_<bucket-name>/                # S3 Metadata, one per source bucket
  |   +-- journal/
  |   +-- inventory/
  |   +-- annotation/
  +-- lens_<config-id>_exp[_<hash>]/  # S3 Storage Lens, one per configuration
      +-- default_storage_metrics/
      +-- default_activity_metrics/
      +-- expanded_prefixes_storage_metrics/
      +-- expanded_prefixes_activity_metrics/
      +-- bucket_property_metrics/
aws-cloudwatch/
  +-- logs/
      +-- amazon_s3__server_access/
```

The following query returns 10 rows from the general purpose buckets table.

```sql
SELECT * FROM "s3tablescatalog/aws-catalog"."s3"."buckets" LIMIT 10;
```

## Supported system tables
<a name="s3-system-tables-supported"></a>

Amazon S3 has the following system tables, from an inventory of your buckets to the requests made to them:


| What you can query | Tables | Table bucket and namespace | More information | 
| --- | --- | --- | --- | 
| General purpose buckets: an inventory of your general purpose buckets | buckets | aws-catalog / s3 | [Amazon S3 system tables schema and example queries](s3-system-tables-schema.md) | 
| Amazon S3 Tables: an inventory of your table buckets, namespaces, tables, and columns | buckets, namespaces, tables, table\_columns | aws-catalog / s3tables | [Amazon S3 system tables schema and example queries](s3-system-tables-schema.md) | 
| Amazon S3 Vectors: an inventory of your vector buckets and vector indexes | buckets, indexes | aws-catalog / s3vectors | [Amazon S3 system tables schema and example queries](s3-system-tables-schema.md) | 
| Amazon S3 Metadata: change events, current state, and annotations for the objects in a general purpose bucket | journal, inventory, annotation | aws-s3 / b\_<bucket-name> | [Discovering your data with S3 Metadata tables](metadata-tables-overview.md) | 
| Amazon S3 Storage Lens: storage, activity, prefix, and bucket property metrics | default\_storage\_metrics, default\_activity\_metrics, expanded\_prefixes\_storage\_metrics, expanded\_prefixes\_activity\_metrics, bucket\_property\_metrics | aws-s3 / lens\_<config-id>\_exp[\_<hash>] | [Viewing metrics in AWS managed S3 Tables](storage-lens-s3-tables.md) | 
| Server access logs: the requests made to your buckets | amazon\_s3\_\_server\_access | aws-cloudwatch / logs | [Querying access logs in S3 Tables](sal-cw-querying-s3tables.md) | 

## Enabling system tables
<a name="s3-system-tables-enabling"></a>

You turn on each group of tables separately:
+ **General purpose buckets, S3 Tables, and S3 Vectors:** turn on auto-discovery and metadata export in AWS Glue Data Catalog. For steps, see [Turning on resource system tables](working-with-system-tables.md#system-tables-turning-on-resource-tables).
+ **S3 Metadata:** create a metadata table configuration for each general purpose bucket. For steps, see [Discovering your data with S3 Metadata tables](metadata-tables-overview.md).
+ **S3 Storage Lens:** turn on export to S3 Tables in your Storage Lens configuration. For steps, see [Viewing metrics in AWS managed S3 Tables](storage-lens-s3-tables.md).
+ **Server access logs:** deliver your server access logs to Amazon CloudWatch Logs and turn on the S3 Tables integration. For steps, see [Querying access logs in S3 Tables](sal-cw-querying-s3tables.md).

For the permissions to query the tables, see [Permissions for querying system tables](working-with-system-tables.md#system-tables-query-permissions).

## Schema and example queries
<a name="s3-system-tables-schema-queries"></a>

For the columns and example queries of the general purpose bucket, S3 Tables, and S3 Vectors tables, see [Amazon S3 system tables schema and example queries](s3-system-tables-schema.md). For the S3 Metadata, S3 Storage Lens, and server access log tables, see the page for each feature listed in [Supported system tables](#s3-system-tables-supported).

## Querying Amazon S3 system tables with AI agents
<a name="s3-system-tables-ai-agents"></a>

AI agents that are compatible with the Model Context Protocol (MCP) can query Amazon S3 system tables. The [Agent Toolkit for AWS](https://github.com/aws/agent-toolkit-for-aws) includes the following system table skills for Amazon S3:
+ [`querying-aws-s3`](https://github.com/aws/agent-toolkit-for-aws/tree/main/skills/specialized-skills/system-table-skills/querying-aws-s3): S3 Metadata and S3 Storage Lens tables
+ [`querying-aws-cloudwatch`](https://github.com/aws/agent-toolkit-for-aws/tree/main/skills/specialized-skills/system-table-skills/querying-aws-cloudwatch): server access logs, through the Amazon CloudWatch Logs tables

To use a skill, download it from GitHub and add it to your agent's skills directory.

**Topics**
+ [How Amazon S3 system tables work](#s3-system-tables-how-they-work)
+ [Supported system tables](#s3-system-tables-supported)
+ [Enabling system tables](#s3-system-tables-enabling)
+ [Schema and example queries](#s3-system-tables-schema-queries)
+ [Querying Amazon S3 system tables with AI agents](#s3-system-tables-ai-agents)
+ [Amazon S3 system tables schema and example queries](s3-system-tables-schema.md)