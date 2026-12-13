

# Writing data quality results to Data Catalog tables

You can configure AWS Glue Data Quality evaluation runs to automatically write results to Apache Iceberg tables in the AWS Glue Data Catalog. After you enable results output, you can query your data quality results directly using , build dashboards with visualization tools, and maintain a centralized history of data quality outcomes across your account.

You can write the following types of data quality results to Data Catalog tables:
+ **Rule results** – The pass or fail outcome for each rule in your ruleset, including the evaluated metrics and failure reasons
+ **Profiling results** – Scalar statistics gathered by analyzers, such as mean and standard deviation
+ **Distribution results** – Histograms and value distributions gathered by the Distribution analyzer, with one row for each bin
+ **Row-level results** – Per-record evaluation outcomes that identify which specific rows in your dataset passed or failed each rule
+ **Observation results** – Anomaly detection predictions, including expected values, prediction bounds, and whether the actual value was flagged as an anomaly

## Prerequisites
<a name="data-quality-results-catalog-tables-prereqs"></a>

To write data quality results to Data Catalog tables, the IAM role you use for the evaluation run must have the following permissions:
+ Permission to create and update databases and tables in the AWS Glue Data Catalog
+ Permission to write to the Amazon S3 location where Iceberg table data is stored

The evaluation run uses the IAM role you specify to write to the results tables. This is the same role that has access to the source data table.

## Configuring results output
<a name="data-quality-results-catalog-tables-config"></a>

You configure data quality results output using the `--additional-run-options` parameter of the `StartDataQualityRulesetEvaluationRun` API or the `additional_options` parameter in AWS Glue ETL jobs. By default, AWS Glue Data Quality does not write results to Data Catalog tables. You must explicitly enable each result type that you want to write.

Each result type has its own configuration block with a shared `CatalogTableConfig` structure. If you do not provide a `CatalogTableConfig`, AWS Glue Data Quality derives default values automatically, including the table name and Amazon S3 path.

The `CatalogTableConfig` structure contains the following fields:
+ **DatabaseName** (optional) – The name of the catalog database for the target table. If not specified, a default database is created.
+ **TableName** (optional) – The name of the target table. If not specified, a default table name is used.
+ **S3Location** (optional) – The Amazon S3 location where table data is stored. Format: `s3://{{amzn-s3-demo-bucket}}/{{prefix}}/`. If not specified, results are stored in a default location.
+ **CatalogId** (optional) – The ID of the AWS Glue Data Catalog in which to create the table. If not specified, the AWS account ID is used by default.

**Example – Configure all result types**

The following example writes every result type to tables in the `quality_results` database.

```bash
aws glue start-data-quality-ruleset-evaluation-run \
  --data-source '{
    "GlueTable": {
      "DatabaseName": "my_database",
      "TableName": "my_table"
    }
  }' \
  --role "arn:aws:iam::123456789012:role/GlueServiceRole" \
  --ruleset-names '["my_ruleset"]' \
  --additional-run-options '{
    "ObservationScope": "ALL",
    "DataQualityRuleResults": {
      "WriteDataQualityRuleResultsEnabled": true,
      "CatalogTableConfig": {
        "DatabaseName": "quality_results",
        "TableName": "rule_results"
      }
    },
    "ProfilingResults": {
      "WriteProfilingResultsEnabled": true,
      "CatalogTableConfig": {
        "DatabaseName": "quality_results",
        "TableName": "profiles"
      },
      "DistributionResults": {
        "WriteDistributionResultsEnabled": true,
        "CatalogTableConfig": {
          "DatabaseName": "quality_results",
          "TableName": "distributions"
        }
      }
    },
    "RowLevelResults": {
      "MaxRowsToWrite": 5000,
      "ResultType": "FAILED_ONLY",
      "CatalogTableConfig": {
        "DatabaseName": "quality_results",
        "TableName": "row_level_results"
      }
    },
    "ObservationResults": {
      "WriteObservationResultsEnabled": true,
      "CatalogTableConfig": {
        "DatabaseName": "quality_results",
        "TableName": "observation_results"
      }
    }
  }'
```

Each block is independent, so you can include only the result types that you need. The following notes apply to specific blocks:
+ `DistributionResults` goes inside the `ProfilingResults` block. If you omit its `CatalogTableConfig`, AWS Glue Data Quality uses the profiling table settings with a `_distributions` suffix. For example, a profiling table named `profiles` produces a distribution table named `profiles_distributions`. AWS Glue Data Quality stores it next to the profiling table in Amazon S3. To write only distribution results, set `WriteProfilingResultsEnabled` to `false`.
+ `RowLevelResults` accepts `MaxRowsToWrite`, the maximum number of rows to write, and `ResultType`, the type of records to include.
+ `ObservationResults` requires anomaly detection, which `ObservationScope: ALL` turns on.

The `ResultType` parameter accepts the following values:
+ `FAILED_ONLY` – Write only rows that failed at least one data quality rule.
+ `PASSED_ONLY` – Write only rows that passed all data quality rules.
+ `ALL` – Write all rows with their evaluation results.

**Example – Configure in AWS Glue ETL jobs**

In AWS Glue ETL jobs, you configure results output using the `additional_options` parameter with dot-notation keys:

```python
result = EvaluateDataQuality.process_rows(
    frame=dynamic_frame,
    ruleset=ruleset,
    publishing_options={
        "dataQualityEvaluationContext": "my_context",
        "enableDataQualityResultsPublishing": True
    },
    additional_options={
        "observations.scope": "ALL",
        "dataQualityResultsPublishing.strategy": "BEST_EFFORT",
        "dataQualityResultsPublishing.resultsFormat.profilingResults.writeProfilingResultsEnabled": "true",
        "dataQualityResultsPublishing.resultsFormat.profilingResults.catalogTableConfig.databaseName": "my_db",
        "dataQualityResultsPublishing.resultsFormat.profilingResults.catalogTableConfig.tableName": "profiling_results",
        "dataQualityResultsPublishing.resultsFormat.profilingResults.catalogTableConfig.s3Location": "s3://amzn-s3-demo-bucket/profiling/",
        "dataQualityResultsPublishing.resultsFormat.profilingResults.catalogTableConfig.catalogId": "123456789012"
    }
)
```

## Table schemas
<a name="data-quality-results-catalog-tables-schemas"></a>

AWS Glue Data Quality writes each result type to a separate Iceberg table. The rule results, profiling results (including the separate distribution results table), and observation results tables are partitioned by `catalog_id`, `database_name`, `table_name`, and `day(stored_on)` to enable efficient querying. You can filter on `stored_on` directly for time-based queries and Iceberg handles partition pruning automatically.

### Rule results table
<a name="data-quality-results-catalog-tables-rule-results"></a>

The rule results table stores the pass or fail outcome for each rule evaluated during a data quality run.


| Column | Type | Description | 
| --- | --- | --- | 
| dq\_result\_id | STRING | Unique identifier for the data quality result. | 
| rule\_name | STRING | Name of the rule (for example, Rule\_1). | 
| rule\_description | STRING | The DQDL expression for the rule. | 
| rule\_result | STRING | The evaluation result: PASS or FAIL. | 
| evaluation\_message | STRING | A message describing the reason for failure, if applicable. | 
| evaluated\_metrics | MAP<STRING, DOUBLE> | The metrics evaluated by the rule. | 
| catalog\_id | STRING | The catalog ID of the source table. | 
| database\_name | STRING | The database name of the source table. | 
| table\_name | STRING | The name of the source table. | 
| ruleset\_evaluation\_run\_id | STRING | The ID of the evaluation run. | 
| started\_on | TIMESTAMP | When the evaluation started. | 
| completed\_on | TIMESTAMP | When the evaluation completed. | 
| evaluated\_rule | STRING | The evaluated rule expression after operand resolution. | 
| ruleset\_name | STRING | Name of the ruleset that produced this result. | 

### Profiling results table
<a name="data-quality-results-catalog-tables-profiling"></a>

The following table describes the columns in the profiling results table. This table stores scalar statistics gathered by analyzers and rules (such as `Mean`, `StandardDeviation`, and `Completeness`). AWS Glue Data Quality stores distribution statistics in a separate distribution results table. The profiling results table keeps one row for each distribution statistic, with `statistics_value` set to NULL, so you can join the two tables on `statistic_id`.


| Column | Type | Description | 
| --- | --- | --- | 
| profile\_id | STRING | Unique identifier for the data quality profile. | 
| statistic\_id | STRING | Unique identifier for the statistic. | 
| statistic\_name | STRING | Name of the statistic (for example, Mean, Completeness) | 
| evaluation\_level | STRING | The level at which the statistic is evaluated: Dataset, Column, or Multicolumn. | 
| statistics\_value | DOUBLE | The scalar value of the statistic. | 
| statistic\_properties | MAP<STRING, STRING> | Additional properties of the statistic. | 
| columns\_referenced | ARRAY<STRING> | The columns referenced by the statistic. | 
| referenced\_datasets | ARRAY<STRING> | Referenced datasets for the statistic. | 
| column\_name | STRING | The target column name. | 
| dq\_result\_id | STRING | Data quality result identifier. | 
| started\_on | TIMESTAMP | When the evaluation started. | 
| completed\_on | TIMESTAMP | When the evaluation completed. | 
| stored\_on | TIMESTAMP | When the record was written to the table. | 
| catalog\_id | STRING | Catalog ID of the source table. | 
| database\_name | STRING | Database name of the source table. | 
| table\_name | STRING | Name of the source table. | 
| region | STRING | AWS Region. | 
| account\_id | STRING | AWS account ID. | 
| ruleset\_evaluation\_run\_id | STRING | The ID of the evaluation run. | 

### Distribution results table
<a name="data-quality-results-catalog-tables-distribution"></a>

The following table describes the columns in the distribution results table. Distribution results are stored separately from scalar profiling statistics, with one row per bin or category. You can configure this table within the `ProfilingResults.DistributionResults` block.


| Column | Type | Description | 
| --- | --- | --- | 
| statistic\_id | STRING | Unique identifier for the distribution statistic. | 
| column\_name | STRING | The source column (for example, "age" or "department"). | 
| data\_type | STRING | The data type of the column (for example, "LongType", "StringType"). | 
| num\_bins | INT | Number of bins used for the distribution. | 
| bin\_index | INT | 0-based position of the bin. | 
| bin\_label | STRING | For categorical columns: the distinct value. NULL for numeric columns. | 
| bin\_lower\_bound | STRING | For numeric columns: the lower edge of the bin. NULL for categorical columns. | 
| bin\_upper\_bound | STRING | For numeric columns: the upper edge of the bin. NULL for categorical columns. | 
| bin\_count | INT | Frequency count for this bin. | 
| profile\_id | STRING | Profile identifier. | 
| dq\_result\_id | STRING | Data quality result identifier. | 
| ruleset\_evaluation\_run\_id | STRING | Evaluation run identifier. | 
| started\_on | TIMESTAMP | When the evaluation started. | 
| completed\_on | TIMESTAMP | When the evaluation completed. | 
| stored\_on | TIMESTAMP | When the record was written to the table. | 
| catalog\_id | STRING | Catalog ID of the source table. | 
| database\_name | STRING | Database name of the source table. | 
| table\_name | STRING | Name of the source table. | 
| region | STRING | AWS Region. | 
| account\_id | STRING | AWS account ID. | 

### Row-level results table
<a name="data-quality-results-catalog-tables-row-level"></a>

The following table describes the columns in the row-level results table. You can use this table to identify the specific records that failed your data quality rules.


| Column | Type | Description | 
| --- | --- | --- | 
| Source columns | Varies | All columns from the original source data. | 
| data\_quality\_rules\_pass | ARRAY<STRING> | Rules that passed for this record. | 
| data\_quality\_rules\_fail | ARRAY<STRING> | Rules that failed for this record. | 
| data\_quality\_rules\_skip | ARRAY<STRING> | Rules that were skipped for this record. | 
| data\_quality\_evaluation\_result | STRING | The overall evaluation result for this record: Passed or Failed. | 
| dq\_result\_id | STRING | Unique identifier for the data quality result. | 
| ruleset\_evaluation\_run\_id | STRING | The ID of the evaluation run. | 
| started\_on | TIMESTAMP | When the evaluation started. | 
| completed\_on | TIMESTAMP | When the evaluation completed. | 
| stored\_on | TIMESTAMP | When the record was written to the table. | 
| catalog\_id | STRING | Catalog ID of the source table. | 
| database\_name | STRING | Database name of the source table. | 
| table\_name | STRING | Name of the source table. | 
| region | STRING | AWS Region. | 
| account\_id | STRING | AWS account ID. | 

### Observation results table
<a name="data-quality-results-catalog-tables-observations"></a>

The observation results table stores anomaly detection predictions for each statistic on every evaluation run. The table includes all prediction outcomes: anomalies, normal values, and skipped predictions. This lets you render continuous trend charts with prediction bands.


| Column | Type | Description | 
| --- | --- | --- | 
| statistic\_id | STRING | Identifier for the statistic being monitored. | 
| statistic\_name | STRING | Name of the monitored statistic. | 
| prediction\_outcome | STRING | The anomaly detection result: ANOMALY, NOT\_ANOMALY, or SKIPPED. | 
| expected\_value | DOUBLE | The predicted expected value. NULL when prediction is skipped. | 
| lower\_bound | DOUBLE | The lower bound of the predicted range. NULL when prediction is skipped. | 
| upper\_bound | DOUBLE | The upper bound of the predicted range. NULL when prediction is skipped. | 
| observation\_message | STRING | A description of the anomaly, if detected. | 
| training\_input | STRING | Whether this data point is included in the anomaly detection model: INCLUDED or EXCLUDED. | 
| ruleset\_evaluation\_run\_id | STRING | The ID of the evaluation run. | 
| recorded\_on | TIMESTAMP | When the observation was recorded. | 
| stored\_on | TIMESTAMP | When the record was written to the table. | 
| actual\_value | DOUBLE | The actual observed value for the statistic. | 
| training\_status | STRING | Status of the anomaly detection model training (for example, PENDING, COMPLETED). | 
| recommended\_rules | STRING | Rules recommended based on the anomaly detection prediction. | 
| modified\_rules | STRING | Rules modified with updated thresholds based on predictions. | 
| catalog\_id | STRING | Catalog ID of the source table. | 
| database\_name | STRING | Database name of the source table. | 
| table\_name | STRING | Name of the source table. | 

**Note**  
The observation results table uses an append-only write model. When you exclude a data point using the `BatchPutDataQualityStatisticAnnotation` API, a new row is appended with `training_input` set to `EXCLUDED`. To query the latest state of each observation, use the `stored_on` timestamp to identify the most recent row for each statistic and run combination.

**Note**  
This table also stores distribution overflow observations, generated when more than 2% of values fall outside frozen bin boundaries. These rows have `statistic_name = 'Distribution'` and `prediction_outcome` is NULL. The `observation_message` field contains the overflow description.

## Querying results with
<a name="data-quality-results-catalog-tables-querying"></a>

After your data quality evaluation completes, you can query the results tables directly using . The following examples demonstrate common query patterns.

**Example: Find failed rules for a specific run**

```sql
SELECT rule_name, rule_description, evaluation_message, evaluated_metrics
FROM quality_results.rule_results
WHERE ruleset_evaluation_run_id = 'dqr-12345678'
  AND rule_result = 'FAIL'
ORDER BY rule_name;
```

**Example: View profiling statistics over time**

```sql
SELECT stored_on, statistics_value
FROM quality_results.profiles
WHERE database_name = 'my_database'
  AND table_name = 'my_table'
  AND statistic_name = 'Mean'
  AND columns_referenced = ARRAY['salary']
ORDER BY stored_on;
```

**Example – Identify rows that failed a specific rule**

```sql
SELECT *
FROM quality_results.row_level_results
WHERE data_quality_evaluation_result = 'Failed'
  AND contains(data_quality_rules_fail, 'IsComplete "email"');
```

**Example – View a numeric histogram**

```sql
SELECT bin_index, bin_lower_bound, bin_upper_bound, bin_count
FROM quality_results.distributions
WHERE column_name = 'salary'
  AND ruleset_evaluation_run_id = 'dqrun-abc123'
ORDER BY bin_index;
```

**Example – View a categorical value distribution**

```sql
SELECT bin_label, bin_count
FROM quality_results.distributions
WHERE column_name = 'department'
  AND ruleset_evaluation_run_id = 'dqrun-abc123'
ORDER BY bin_count DESC;
```

**Example – Find the top categories**

```sql
SELECT bin_label, bin_count
FROM quality_results.distributions
WHERE column_name = 'department'
  AND bin_label IS NOT NULL
  AND ruleset_evaluation_run_id = 'dqrun-abc123'
ORDER BY bin_count DESC
LIMIT 5;
```

**Example – Find bins with more than 100 values**

```sql
SELECT column_name, bin_index, bin_lower_bound, bin_upper_bound, bin_label, bin_count
FROM quality_results.distributions
WHERE ruleset_evaluation_run_id = 'dqrun-abc123'
  AND bin_count > 100
ORDER BY column_name, bin_index;
```

**Example – Find empty bins in numeric histograms**

```sql
SELECT column_name, bin_index, bin_lower_bound, bin_upper_bound
FROM quality_results.distributions
WHERE ruleset_evaluation_run_id = 'dqrun-abc123'
  AND bin_label IS NULL
  AND bin_count = 0
ORDER BY column_name, bin_index;
```

**Example – Combine a histogram with the column mean**

The two tables share `profile_id` and `column_name`, so you can show a scalar statistic next to each bin:

```sql
SELECT d.column_name, d.bin_index, d.bin_lower_bound, d.bin_upper_bound, d.bin_count,
       p.statistics_value AS mean
FROM quality_results.distributions d
JOIN quality_results.profiles p
  ON d.profile_id = p.profile_id
  AND d.column_name = p.column_name
WHERE d.ruleset_evaluation_run_id = 'dqrun-abc123'
  AND d.column_name = 'salary'
  AND p.statistic_name = 'Mean'
ORDER BY d.bin_index;
```

**Example – Track category frequency over time**

```sql
SELECT started_on, bin_count
FROM quality_results.distributions
WHERE column_name = 'status' AND bin_label = 'active'
ORDER BY started_on;
```

**Example: View anomaly detection trends with prediction bands**

```sql
SELECT o.recorded_on, 
       p.statistics_value AS actual_value,
       o.expected_value, 
       o.lower_bound, 
       o.upper_bound,
       o.prediction_outcome
FROM quality_results.profiles p
JOIN quality_results.observation_results o
  ON p.statistic_id = o.statistic_id
  AND p.ruleset_evaluation_run_id = o.ruleset_evaluation_run_id
WHERE p.database_name = 'my_database'
  AND p.table_name = 'my_table'
  AND p.statistic_name = 'RowCount'
  AND p.stored_on >= DATE '2025-03-01'
ORDER BY p.stored_on;
```

**Example – Query latest observation state after annotations**

Because the observation results table uses an append-only model, exclusion annotations add new rows. Use a deduplication query to get the latest state for each observation:

```sql
SELECT statistic_id, statistic_name, prediction_outcome, 
       expected_value, lower_bound, upper_bound, training_input, stored_on
FROM (
  SELECT *, ROW_NUMBER() OVER (
    PARTITION BY statistic_id, ruleset_evaluation_run_id 
    ORDER BY stored_on DESC
  ) AS rn
  FROM quality_results.observation_results
  WHERE database_name = 'my_database'
    AND table_name = 'my_table'
)
WHERE rn = 1
ORDER BY stored_on;
```

## Considerations
<a name="data-quality-results-catalog-tables-considerations"></a>

Keep the following considerations in mind when writing data quality results to Data Catalog tables:
+ AWS Glue Data Quality stores results in Apache Iceberg format, which supports efficient time-travel queries and partition pruning.
+ A single results table can store results from multiple source tables. Use the `catalog_id`, `database_name`, and `table_name` partition columns to filter results for a specific source.
+ AWS Glue Data Quality writes observation results asynchronously after the evaluation run completes. There might be a brief delay before observations appear in the table.
+ For distribution statistics in the distribution results table, each bin or category is stored as a separate row. For example, a histogram with 20 bins generates 20 rows in the table for that statistic.