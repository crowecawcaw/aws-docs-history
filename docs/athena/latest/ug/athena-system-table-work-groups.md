

# work\_groups (Preview)

**Note**  
The `work_groups` system table is available in Preview and is subject to change.

The `work_groups` system table contains the settings of your DuckDB workgroups. Unlike the other Athena system tables, the `work_groups` table is created and managed by the AWS Glue Data Catalog, not by Athena. You enable it through the Data Catalog metadata export rather than through Athena system tables.

Because the `query_executions` table records the workgroup of every completed query, you can join the two tables to relate workgroup settings to the queries that run in them. The `work_group_name` column in `query_executions` matches the `resource_name` column in `work_groups` within an account and Region.

For more information about workgroups and their settings, see [Use workgroups to control query access and costs](workgroups-manage-queries-control-costs.md) and [Workgroups and query controls](duckdb-workgroups.md).

## Enabling the table
<a name="athena-system-table-work-groups-enabling"></a>

You enable the `work_groups` table through the AWS Glue Data Catalog metadata export to Amazon S3 Tables. Enabling Athena system tables does not enable this table, and the account-level Athena system tables configuration does not cover it. For more information about enabling the table, including the IAM, encryption, and query setup steps, see [Export metadata to S3 Tables](https://docs.aws.amazon.com/glue/latest/dg/catalog-export-s3-tables.html) in the *AWS Glue Developer Guide*.

## Table location
<a name="athena-system-table-work-groups-location"></a>

The AWS Glue Data Catalog stores the `work_groups` table in the `athena` namespace of an S3 Tables bucket named `aws-catalog` in your account and Region, organized as follows:

```
aws-catalog/            # S3 Tables bucket (one per account per Region)
  +-- athena/           # Namespace
      +-- work_groups/  # Table (Preview)
```

You can query the table like any other S3 table. The following SQL query uses its fully qualified name:

```sql
SELECT *
FROM "s3tablescatalog/aws-catalog"."athena"."work_groups"
LIMIT 10
```

## Columns
<a name="athena-system-table-work-groups-columns"></a>

The following table describes the columns in the `work_groups` system table.


| Column | Type | Description | 
| --- | --- | --- | 
| id | string | The identifier of the workgroup asset, which is the workgroup ARN. | 
| ingestion\_time | timestamptz | When this record was ingested into the system table (UTC). | 
| update\_time | timestamptz | When the workgroup was last updated in the AWS Glue Data Catalog (UTC). | 
| schema\_version | string | Version identifier for the system table schema. | 
| created\_time | timestamptz | When the workgroup was created (UTC). | 
| name | string | The business name for the workgroup that you add in the AWS Glue Data Catalog. | 
| description | string | The business description for the workgroup that you add in the AWS Glue Data Catalog. | 
| resource\_name | string | The workgroup name. This value matches the work\_group\_name column in the query\_executions table within an account and Region. | 
| resource\_description | string | The workgroup's description. | 
| bytes\_scanned\_cutoff\_per\_query | long | The per-query data scanned limit, in bytes. A query in the workgroup that scans more data than this limit is canceled. In the console, this is Data scanned limit. NULL when the workgroup has no per-query limit. | 
| effective\_engine\_version | string | The engine version that runs queries in the workgroup. | 
| enforce\_work\_group\_configuration\_status\_enum | string | Whether the workgroup settings override client-side settings for queries that run in the workgroup. In the console, this is Override client-side settings. Valid values are Enabled and Disabled. | 
| managed\_query\_results\_kms\_key\_arn | string | The AWS KMS key that encrypts query results in Athena managed storage. | 
| managed\_query\_results\_status\_enum | string | Whether query results are stored in Athena managed storage. Valid values are Enabled and Disabled. | 
| minimum\_encryption\_status\_enum | string | Whether the workgroup enforces a minimum level of encryption for query results. Valid values are Enabled and Disabled. | 
| publish\_cloudwatch\_metrics\_status\_enum | string | Whether the workgroup publishes query metrics to CloudWatch. In the console, this is Publish query metrics to CloudWatch. Valid values are Enabled and Disabled. | 
| query\_results\_encryption\_option\_enum | string | The type of encryption used for query results written to the output location when the workgroup uses customer managed storage. Valid values are SSE\_S3, SSE\_KMS, and CSE\_KMS. | 
| query\_results\_expected\_bucket\_owner | string | The ID of the AWS account that is expected to own the Amazon S3 bucket of the query results output location when the workgroup uses customer managed storage. In the console, this is Expected bucket owner. | 
| query\_results\_kms\_key\_arn | string | The AWS KMS key that encrypts query results written to the output location when the workgroup uses customer managed storage. | 
| query\_results\_output\_location | string | The Amazon S3 location where query results are stored when the workgroup uses customer managed storage. | 
| query\_results\_s3\_acl\_option\_enum | string | The Amazon S3 canned ACL that Athena applies to query results written to the output location when the workgroup uses customer managed storage. Valid value is BUCKET\_OWNER\_FULL\_CONTROL. | 
| requester\_pays\_status\_enum | string | Whether queries in the workgroup can read data in Amazon S3 Requester Pays buckets. When enabled, the account that runs the query pays the data access and transfer charges. When disabled, queries on Requester Pays buckets fail. Valid values are Enabled and Disabled. | 
| selected\_engine\_version | string | The engine version requested for the workgroup. | 
| state\_enum | string | The state of the workgroup. Queries cannot run in a disabled workgroup. Valid values are Enabled and Disabled. | 

## Example queries
<a name="athena-system-table-work-groups-examples"></a>

The following examples use DuckDB's SQL dialect. Run them in a DuckDB workgroup. For more information, see [SQL reference](duckdb-sql-reference.md).

### Workgroups that scanned the most data in the past 30 days
<a name="athena-system-table-work-groups-examples-most-scanned"></a>

The following SQL query aggregates query activity per workgroup over the past 30 days, and then joins the result to the `work_groups` table to show each workgroup's per-query data scanned limit:

```sql
WITH scanned AS (
    SELECT
        work_group_name,
        count(*) AS query_count,
        sum(data_scanned_size) / power(1024.0, 4) AS tb_scanned
    FROM "s3tablescatalog/aws-athena".metadata.query_executions
    WHERE submission_date_time >= current_timestamp - INTERVAL 30 DAY
    GROUP BY work_group_name
)
SELECT
    w.resource_name AS work_group_name,
    w.bytes_scanned_cutoff_per_query,
    s.query_count,
    s.tb_scanned
FROM scanned s
JOIN "s3tablescatalog/aws-catalog".athena.work_groups w
    ON s.work_group_name = w.resource_name
ORDER BY s.tb_scanned DESC
LIMIT 10
```

### Workgroups without overrides or minimum encryption
<a name="athena-system-table-work-groups-examples-weak-controls"></a>

The following SQL query returns the workgroups that do not override client-side settings or do not enforce a minimum level of encryption for query results:

```sql
SELECT
    resource_name AS work_group_name,
    enforce_work_group_configuration_status_enum,
    minimum_encryption_status_enum
FROM "s3tablescatalog/aws-catalog".athena.work_groups
WHERE enforce_work_group_configuration_status_enum = 'Disabled'
    OR minimum_encryption_status_enum = 'Disabled'
```