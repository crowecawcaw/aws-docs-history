

# Example lineage queries

The following examples use Amazon Athena SQL. In Spark SQL, use `array_contains` instead of `contains` and `get_json_object` instead of `json_extract`. In Spark SQL, quote the hyphenated name with backticks. Replace the table ARN with your own. Always filter on `event_time`.

A dataset ID in `input_dataset_ids`, `output_dataset_ids`, and the column maps is the AWS Glue table ARN when the engine reports the dataset as a Glue table. Otherwise it is the dataset's namespace and name, for example an `s3://` path.

## Who wrote to a table
<a name="catalog-lineage-system-table-examples-write"></a>

```sql
SELECT execution_role, on_behalf_of, statement_type, event_time
FROM "s3tablescatalog/aws-catalog"."lineage"."events"
WHERE event_time > current_timestamp - interval '30' day
  AND event_type_enum = 'COMPLETE'
  AND statement_type IN ('INSERT', 'MERGE', 'UPDATE', 'DELETE', 'CREATE_TABLE_AS_SELECT', 'REPLACE_TABLE')
  AND contains(output_dataset_ids, 'arn:aws:glue:us-east-1:111122223333:table/sales_db/orders')
ORDER BY event_time DESC;
```

## Who changed a table's schema
<a name="catalog-lineage-system-table-examples-schema-change"></a>

```sql
SELECT event_time, execution_role, on_behalf_of, platform, query_text
FROM "s3tablescatalog/aws-catalog"."lineage"."events"
WHERE event_time > current_timestamp - interval '30' day
  AND statement_type IN ('CREATE_TABLE', 'CREATE_TABLE_AS_SELECT', 'REPLACE_TABLE', 'DROP', 'OTHER')
  AND event_type_enum IN ('COMPLETE', 'FAIL')
  AND contains(output_dataset_ids, 'arn:aws:glue:us-east-1:111122223333:table/sales_db/orders')
ORDER BY event_time DESC;
```

## Which columns of a table were written
<a name="catalog-lineage-system-table-examples-columns-written"></a>

```sql
SELECT execution_role, event_time,
       output_columns_accessed['arn:aws:glue:us-east-1:111122223333:table/sales_db/customer_pii'] AS columns_written
FROM "s3tablescatalog/aws-catalog"."lineage"."events"
WHERE event_time > current_timestamp - interval '7' day
  AND event_type_enum = 'COMPLETE'
  AND contains(output_dataset_ids, 'arn:aws:glue:us-east-1:111122223333:table/sales_db/customer_pii');
```

## Writes to a table by engine
<a name="catalog-lineage-system-table-examples-by-engine"></a>

```sql
SELECT platform, count(*) AS writes
FROM "s3tablescatalog/aws-catalog"."lineage"."events"
WHERE event_time > current_timestamp - interval '30' day
  AND event_type_enum = 'COMPLETE'
  AND contains(output_dataset_ids, 'arn:aws:glue:us-east-1:111122223333:table/sales_db/orders')
  AND statement_type IN ('INSERT', 'MERGE', 'UPDATE', 'DELETE', 'CREATE_TABLE_AS_SELECT', 'REPLACE_TABLE')
GROUP BY platform
ORDER BY writes DESC;
```

## Failed runs
<a name="catalog-lineage-system-table-examples-failed-runs"></a>

```sql
SELECT event_time, platform, platform_resource_id, platform_run_id, job_id, error_message
FROM "s3tablescatalog/aws-catalog"."lineage"."events"
WHERE event_time > current_timestamp - interval '1' day
  AND event_type_enum IN ('FAIL', 'ABORT')
ORDER BY event_time DESC;
```

## Metrics for a run
<a name="catalog-lineage-system-table-examples-metrics"></a>

```sql
SELECT run_id, job_id, event_time,
       cast(metrics['rowsWritten'] AS bigint) AS rows_written,
       cast(metrics['bytesWritten'] AS bigint) AS bytes_written,
       cast(metrics['totalExecutorRunTimeMs'] AS bigint) AS executor_run_time_ms
FROM "s3tablescatalog/aws-catalog"."lineage"."events"
WHERE event_time > current_timestamp - interval '7' day
  AND platform_run_id = 'jr_abc123def456'
  AND event_type_enum = 'COMPLETE';
```

`rowsRead`, `bytesRead`, `rowsWritten`, and `bytesWritten` are totals across the run's datasets. Other keys, such as `totalExecutorRunTimeMs`, are Spark metrics and keep the names the engine sends.

## All tables an Amazon EMR step read and wrote
<a name="catalog-lineage-system-table-examples-emr-step"></a>

```sql
SELECT run_id, event_time, query_text, input_dataset_ids, output_dataset_ids
FROM "s3tablescatalog/aws-catalog"."lineage"."events"
WHERE event_time > current_timestamp - interval '7' day
  AND platform_resource_id = 'j-ABC123CLUSTER'
  AND platform_run_id = 's-XYZ789STEPID'
  AND event_type_enum = 'COMPLETE';
```

## Latest state of each run
<a name="catalog-lineage-system-table-examples-latest-state"></a>

```sql
SELECT *
FROM (
  SELECT *, row_number() OVER (PARTITION BY run_id ORDER BY event_time DESC) AS rn
  FROM "s3tablescatalog/aws-catalog"."lineage"."events"
  WHERE event_time > current_timestamp - interval '1' day
    AND run_id IS NOT NULL
)
WHERE rn = 1;
```

## Functions used by a run
<a name="catalog-lineage-system-table-examples-functions"></a>

```sql
SELECT run_id, event_time,
       json_extract(event_payload_json, '$.job.facets.spark_activityMetadata.functions') AS functions_used
FROM "s3tablescatalog/aws-catalog"."lineage"."events"
WHERE event_time > current_timestamp - interval '7' day
  AND platform_run_id = 'jr_abc123def456';
```