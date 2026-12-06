

# Using materialized views with AWS Glue

AWS Glue version 5.1 and later supports creating and managing Apache Iceberg materialized views in the AWS Glue Data Catalog. A materialized view is a managed table that stores the precomputed result of a SQL query in Apache Iceberg format and incrementally updates as the underlying source tables change. You can use materialized views to simplify data transformation pipelines and accelerate query performance for complex analytical workloads.

When you create a materialized view using Spark in AWS Glue, the view definition and metadata are stored in the AWS Glue Data Catalog. The precomputed results are stored as Apache Iceberg tables in Amazon S3 Tables buckets or Amazon S3 general purpose buckets within your account. The AWS Glue Data Catalog automatically monitors source tables and refreshes materialized views using managed compute infrastructure.

With AWS Glue 6.1, incremental refresh is extended to materialized views that project, filter, and join data (not only those that aggregate). You can change a materialized view's definition in place with CREATE OR REPLACE MATERIALIZED VIEW, build materialized views on source tables governed by AWS Lake Formation fine-grained access control, and back Spark Declarative Pipelines materialized views with AWS Glue Iceberg materialized views so they refresh incrementally. The sections that follow describe these capabilities.

**Topics**
+ [How materialized views work with AWS Glue](#materialized-views-how-they-work)
+ [Prerequisites](#materialized-views-prerequisites)
+ [Configuring Spark to use materialized views](#materialized-views-configuring-spark)
+ [Creating materialized views](#materialized-views-creating)
+ [Querying materialized views](#materialized-views-querying)
+ [Refreshing materialized views](#materialized-views-refreshing)
+ [Changing a materialized view definition](#materialized-views-changing-definition)
+ [Materialized views on AWS Lake Formation fine-grained access control source tables](#materialized-views-lf-fgac)
+ [Materialized views in Spark Declarative Pipelines](#materialized-views-spark-declarative-pipelines)
+ [Managing materialized views](#materialized-views-managing)
+ [Permissions for materialized views](#materialized-views-permissions)
+ [Monitoring materialized view operations](#materialized-views-monitoring)
+ [Example: Complete workflow](#materialized-views-complete-workflow)
+ [System-managed materialized views](#materialized-views-system-managed)
+ [Considerations and limitations](#materialized-views-considerations-limitations)

## How materialized views work with AWS Glue
<a name="materialized-views-how-they-work"></a>

Materialized views integrate with AWS Glue through Apache Spark's Iceberg support in AWS Glue jobs and AWS Glue Studio notebooks. When you configure your Spark session to use the AWS Glue Data Catalog, you can create materialized views using standard SQL syntax. The Spark optimizer can automatically rewrite queries to use materialized views when they provide better performance, eliminating the need to manually modify application code.

The AWS Glue Data Catalog handles all operational aspects of materialized view maintenance, including:
+ Detecting changes in source tables. For Apache Iceberg source tables, change detection uses Apache Iceberg's metadata layer. For Apache Hive (non-Iceberg) source tables, change detection compares the ETags of the source data files against those recorded at the last refresh.
+ Scheduling and executing refresh operations using managed Spark compute
+ Determining whether to perform full or incremental refresh based on the data changes
+ Storing precomputed results in Apache Iceberg format for multi-engine access

You can query materialized views from AWS Glue using the same Spark SQL interfaces you use for regular tables. The precomputed data is also accessible from other services including Amazon Athena and Amazon Redshift.

Incremental refresh keeps a materialized view current by merging only the rows that changed since the last refresh, instead of recomputing the whole result. Materialized views that aggregate (`SUM`, `COUNT`) are maintained by updating the affected groups. Materialized views that project, filter, or inner-join data are maintained by tracking the source row that produced each materialized view row. On Apache Iceberg format version 3 source tables, this tracking uses row lineage, which stays valid across compaction. When a materialized view or a change does not qualify for incremental refresh, AWS Glue performs a full refresh instead, so the result is always correct.

## Prerequisites
<a name="materialized-views-prerequisites"></a>

To use materialized views with AWS Glue, you need:
+ An AWS account
+ AWS Glue version 5.1 or later. Incremental refresh of non-aggregate materialized views and the other AWS Glue 6.1 capabilities described in this topic require AWS Glue 6.1.
+ Source tables registered in the AWS Glue Data Catalog. Apache Iceberg source tables are supported on AWS Glue version 5.1 and later. Apache Hive (non-Iceberg) source tables with a PARQUET, ORC, CSV, or JSON provider are supported on AWS Glue version 6.0 and later. For incremental refresh of non-aggregate materialized views, Apache Iceberg format version 3 source tables are recommended.
+ An S3 Tables bucket or S3 general purpose bucket for storing materialized view data
+ An IAM role with permissions to access AWS Glue Data Catalog and Amazon S3
+ Permissions configured using one of the following models:
  + **IAM policies only** – Your IAM role needs CreateTable permissions on the AWS Glue database and read access to base tables (GetTables on the AWS Glue catalog and read access to underlying S3 locations). No AWS Lake Formation configuration required.
  + **AWS Lake Formation** – If you already use AWS Lake Formation to govern your data lake, configure AWS Lake Formation permissions on source tables and target databases, and register your S3 bucket with AWS Lake Formation.

## Configuring Spark to use materialized views
<a name="materialized-views-configuring-spark"></a>

To create and manage materialized views in AWS Glue, configure your Spark session with the required Iceberg extensions and catalog settings. The configuration method varies depending on whether you're using AWS Glue jobs or AWS Glue Studio notebooks.

### Configuring AWS Glue jobs
<a name="materialized-views-configuring-glue-jobs"></a>

When creating or updating an AWS Glue job, add the following configuration parameters as job parameters:

#### For S3 Tables buckets
<a name="materialized-views-s3-tables-buckets"></a>

```
job = glue.create_job(
    Name='materialized-view-job',
    Role='arn:aws:iam::111122223333:role/GlueServiceRole',
    Command={
        'Name': 'glueetl',
        'ScriptLocation': 's3://amzn-s3-demo-bucket/scripts/mv-script.py',
        'PythonVersion': '3'
    },
    DefaultArguments={
        '--enable-glue-datacatalog': 'true',
        '--conf': 'spark.sql.extensions=org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions '
        '--conf spark.sql.catalog.glue_catalog=org.apache.iceberg.spark.SparkCatalog '
                  '--conf spark.sql.catalog.glue_catalog.type=glue '
                  '--conf spark.sql.catalog.glue_catalog.warehouse=s3://amzn-s3-demo-bucket/warehouse '
                  '--conf spark.sql.catalog.glue_catalog.glue.region=us-east-1 '
                  '--conf spark.sql.catalog.glue_catalog.glue.id=111122223333 '
                  '--conf spark.sql.catalog.glue_catalog.glue.account-id=111122223333 '
                  '--conf spark.sql.catalog.s3t_catalog=org.apache.iceberg.spark.SparkCatalog '
                  '--conf spark.sql.catalog.s3t_catalog.type=glue '
                  '--conf spark.sql.catalog.s3t_catalog.glue.id=111122223333:s3tablescatalog/my-table-bucket '
                  '--conf spark.sql.catalog.s3t_catalog.glue.account-id=111122223333 '
                  '--conf spark.sql.catalog.s3t_catalog.warehouse=s3://amzn-s3-demo-bucket/mv-warehouse '
                  '--conf spark.sql.catalog.s3t_catalog.glue.region=us-east-1 '
                  '--conf spark.sql.defaultCatalog=s3t_catalog '
                  '--conf spark.sql.optimizer.answerQueriesWithMVs.enabled=true '
                  '--conf spark.sql.materializedViews.metadataCache.enabled=true'
    },
    GlueVersion='5.1'
)
```

If you use AWS Lake Formation to govern access to your data lake, add the following setting to each catalog configuration:

```
--conf spark.sql.catalog.glue_catalog.glue.lakeformation-enabled=true
```

#### For S3 general purpose buckets
<a name="materialized-views-s3-general-purpose-buckets"></a>

```
job = glue.create_job(
    Name='materialized-view-job',
    Role='arn:aws:iam::111122223333:role/GlueServiceRole',
    Command={
        'Name': 'glueetl',
        'ScriptLocation': 's3://amzn-s3-demo-bucket/scripts/mv-script.py',
        'PythonVersion': '3'
    },
    DefaultArguments={
        '--enable-glue-datacatalog': 'true',
        '--conf': 'spark.sql.extensions=org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions '
                  '--conf spark.sql.catalog.glue_catalog=org.apache.iceberg.spark.SparkCatalog '
                  '--conf spark.sql.catalog.glue_catalog.type=glue '
                  '--conf spark.sql.catalog.glue_catalog.warehouse=s3://amzn-s3-demo-bucket/warehouse '
                  '--conf spark.sql.catalog.glue_catalog.glue.region=us-east-1 '
                  '--conf spark.sql.catalog.glue_catalog.glue.id=111122223333 '
                  '--conf spark.sql.catalog.glue_catalog.glue.account-id=111122223333 '
                  '--conf spark.sql.defaultCatalog=glue_catalog '
                  '--conf spark.sql.optimizer.answerQueriesWithMVs.enabled=true '
                  '--conf spark.sql.materializedViews.metadataCache.enabled=true'
    },
    GlueVersion='5.1'
)
```

If you use AWS Lake Formation to govern access to your data lake, add the following setting to each catalog configuration:

```
--conf spark.sql.catalog.glue_catalog.glue.lakeformation-enabled=true
```

### Configuring AWS Glue Studio notebooks
<a name="materialized-views-configuring-glue-studio-notebooks"></a>

In AWS Glue Studio notebooks, configure your Spark session using the %%configure magic command at the beginning of your notebook:

```
%%configure
{
    "conf": {
        "spark.sql.extensions": "org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions",
        "spark.sql.catalog.glue_catalog": "org.apache.iceberg.spark.SparkCatalog",
        "spark.sql.catalog.glue_catalog.type": "glue",
        "spark.sql.catalog.glue_catalog.warehouse": "s3://amzn-s3-demo-bucket/warehouse",
        "spark.sql.catalog.glue_catalog.glue.region": "us-east-1",
        "spark.sql.catalog.glue_catalog.glue.id": "111122223333",
        "spark.sql.catalog.glue_catalog.glue.account-id": "111122223333",
        "spark.sql.defaultCatalog": "glue_catalog",
        "spark.sql.optimizer.answerQueriesWithMVs.enabled": "true",
        "spark.sql.materializedViews.metadataCache.enabled": "true"
    }
}
```

If you use AWS Lake Formation, add the following line to the `conf` block:

```
"spark.sql.catalog.glue_catalog.glue.lakeformation-enabled": "true"
```

### Enabling incremental refresh
<a name="materialized-views-enabling-incremental-refresh"></a>

To enable incremental refresh optimization, add the following configuration properties to your job parameters or notebook configuration:

```
--conf spark.sql.optimizer.incrementalMVRefresh.enabled=true
```

On AWS Glue 6.1 and later, when incremental refresh is enabled, it covers both aggregate and non-aggregate materialized views. To restrict incremental refresh to aggregate materialized views only, set `spark.sql.optimizer.incrementalMVRefresh.nonAggregate.enabled=false`.

By default, AWS Glue checks how much data changed before each refresh, and runs a full refresh instead when an incremental refresh is likely to be slower. Setting `spark.sql.optimizer.incrementalMVRefresh.deltaThresholdCheckEnabled=false` turns off these checks, so the refresh runs incrementally even when a full refresh would be faster. We recommend keeping the default.

### Configuration parameters
<a name="materialized-views-configuration-parameters"></a>

The following configuration parameters control materialized view behavior:
+ `spark.sql.extensions` – Enables Iceberg Spark session extensions required for materialized view support.
+ `spark.sql.catalog.glue_catalog.glue.lakeformation-enabled` – Optional. Set to `true` only if you use AWS Lake Formation to govern access to your data lake. When omitted or set to `false`, IAM policies are used for authorization.
+ `spark.sql.optimizer.answerQueriesWithMVs.enabled` – Enables automatic query rewrite to use materialized views. Set to true to activate this optimization.
+ `spark.sql.materializedViews.metadataCache.enabled` – Enables caching of materialized view metadata for query optimization. Set to true to improve query rewrite performance.
+ `spark.sql.optimizer.incrementalMVRefresh.enabled` – Enables incremental refresh optimization. Set to true to process only changed data during refresh operations.
+ `spark.sql.optimizer.incrementalMVRefresh.nonAggregate.enabled` – Default `true`. Allows incremental refresh for materialized views with no aggregation (projection, filter, inner join). Set to `false` to use incremental refresh for aggregate materialized views only. Has no effect unless `spark.sql.optimizer.incrementalMVRefresh.enabled` is `true`. Available on AWS Glue version 6.1 and later.
+ `spark.sql.materializedView.v1SourceTables.enabled` – Allows Apache Hive (non-Iceberg) tables with a PARQUET, ORC, CSV, or JSON provider in the AWS Glue Data Catalog to be used as source tables for a materialized view. Set to true to create materialized views over Hive source tables. Available on AWS Glue version 6.0 and later.
+ `spark.sql.materializedView.v1ETagVersioning.enabled` – Set to true to detect changes in Apache Hive (non-Iceberg) source tables by comparing the ETags of the source data files. This is required to refresh a materialized view that references Hive source tables. Available on AWS Glue version 6.0 and later.
+ `spark.sql.optimizer.answerQueriesWithMVs.decimalAggregateCheckEnabled` – Controls validation of decimal aggregate operations in query rewrite. Set to false to disable certain decimal overflow checks.

## Creating materialized views
<a name="materialized-views-creating"></a>

You create materialized views using the CREATE MATERIALIZED VIEW SQL statement in AWS Glue jobs or notebooks. The view definition specifies the transformation logic as a SQL query that references one or more source tables. Use fully qualified table names with the three-part naming convention in the view definition.

### Creating a basic materialized view in AWS Glue jobs
<a name="materialized-views-creating-basic-glue-jobs"></a>

The following example demonstrates creating a materialized view in a AWS Glue job script, use fully qualified table names with three part naming convention in view definition:

```
from awsglue.context import GlueContext
from pyspark.context import SparkContext

sc = SparkContext()
glueContext = GlueContext(sc)
spark = glueContext.spark_session

# Create materialized view
spark.sql("""
    CREATE MATERIALIZED VIEW customer_orders
    AS 
    SELECT 
        customer_name, 
        COUNT(*) as order_count, 
        SUM(amount) as total_amount 
    FROM glue_catalog.sales.orders
    GROUP BY customer_name
""")
```

### Creating a non-aggregate materialized view
<a name="materialized-views-creating-non-aggregate"></a>

With AWS Glue 6.1, incremental refresh covers materialized views that project, filter, and inner-join data, not only those that aggregate. You can build a transformation stage that cleans and conforms raw data into a derived table as a materialized view, so each refresh merges only the rows that changed instead of recomputing the whole table.

Incremental refresh of a non-aggregate materialized view works on Apache Iceberg format version 2 and format version 3 source tables. Format version 3 is recommended, because its row lineage stays valid across compaction. The following example creates a non-aggregate materialized view over two Iceberg source tables:

```
spark.sql("""
    CREATE MATERIALIZED VIEW completed_orders
    AS
    SELECT o.order_id, o.customer_name, c.region, o.amount
    FROM glue_catalog.sales.orders o
    JOIN glue_catalog.sales.customers c ON o.customer_id = c.customer_id
    WHERE o.status = 'complete'
""")
```

Incremental refresh of non-aggregate materialized views tracks individual rows. Every materialized view row traces back to the source row that produced it. On format version 3 source tables this uses Iceberg row lineage. On format version 2 source tables it uses the row's data file and position. For an inner join, rows are tracked from all source tables, and a materialized view row is removed when any contributing source row is deleted.

Non-aggregate materialized views have the following limitations:
+ On format version 2 source tables, a compaction or other rewrite of a source table since the last refresh causes the next refresh to be full. Format version 3 source tables don't have this limitation once row lineage is populated for all rows. A table upgraded from format version 2 doesn't add row lineage to its existing rows, so the limitation still applies until those rows are rewritten.
+ Joins refresh incrementally for inner joins without join hints. By default, if more than one source table changed since the last refresh, the refresh falls back to full.
+ On a cluster that enforces AWS Lake Formation fine-grained access control, non-aggregate materialized views always refresh in full. For more information, see [Materialized views on AWS Lake Formation fine-grained access control source tables](#materialized-views-lf-fgac).
+ The `spark.sql.optimizer.incrementalMVRefresh.nonAggregate.enabled` parameter (default `true`) controls incremental refresh for non-aggregate materialized views. It has no effect unless `spark.sql.optimizer.incrementalMVRefresh.enabled` is `true`.

### Creating a materialized view with automatic refresh
<a name="materialized-views-creating-automatic-refresh"></a>

To configure automatic refresh, specify a refresh schedule when creating the view, using fully qualified table names with three part naming convention in view definition:

```
spark.sql("""
    CREATE MATERIALIZED VIEW customer_orders
    SCHEDULE REFRESH EVERY 1 HOUR
    AS 
    SELECT 
        customer_name, 
        COUNT(*) as order_count, 
        SUM(amount) as total_amount 
    FROM glue_catalog.sales.orders
    GROUP BY customer_name
""")
```

### Creating a materialized view with cross-catalog references
<a name="materialized-views-creating-cross-catalog"></a>

When your source tables are in a different catalog than your materialized view, use fully qualified table names with three-part naming convention in both view name and view definition:

```
spark.sql("""
    CREATE MATERIALIZED VIEW s3t_catalog.analytics.customer_summary
    AS 
    SELECT 
        customer_name, 
        COUNT(*) as order_count, 
        SUM(amount) as total_amount 
    FROM glue_catalog.sales.orders
    GROUP BY customer_name
""")
```

### Creating materialized views in AWS Glue Studio notebooks
<a name="materialized-views-creating-glue-studio-notebooks"></a>

In AWS Glue Studio notebooks, you can use the %%sql magic command to create materialized views, using fully qualified table names with three part naming convention in view definition:

```
%%sql
CREATE MATERIALIZED VIEW customer_orders
AS 
SELECT 
    customer_name, 
    COUNT(*) as order_count, 
    SUM(amount) as total_amount 
FROM glue_catalog.sales.orders
GROUP BY customer_name
```

## Querying materialized views
<a name="materialized-views-querying"></a>

After creating a materialized view, you can query it like any other table using standard SQL SELECT statements in your AWS Glue jobs or notebooks.

### Querying in AWS Glue jobs
<a name="materialized-views-querying-glue-jobs"></a>

```
from awsglue.context import GlueContext
from pyspark.context import SparkContext

sc = SparkContext()
glueContext = GlueContext(sc)
spark = glueContext.spark_session

# Query materialized view
result = spark.sql("SELECT * FROM customer_orders")
result.show()
```

### Querying in AWS Glue Studio notebooks
<a name="materialized-views-querying-glue-studio-notebooks"></a>

```
%%sql
SELECT * FROM customer_orders
```

### Automatic query rewrite
<a name="materialized-views-automatic-query-rewrite"></a>

When automatic query rewrite is enabled, the Spark optimizer analyzes your queries and automatically uses materialized views when they can improve performance. For example, if you execute the following query:

```
result = spark.sql("""
    SELECT 
        customer_name, 
        COUNT(*) as order_count, 
        SUM(amount) as total_amount 
    FROM orders
    GROUP BY customer_name
""")
```

The Spark optimizer automatically rewrites this query to use the customer\_orders materialized view instead of processing the base orders table, provided the materialized view is current.

### Verifying automatic query rewrite
<a name="materialized-views-verifying-automatic-query-rewrite"></a>

To verify whether a query uses automatic query rewrite, use the EXPLAIN EXTENDED command:

```
spark.sql("""
    EXPLAIN EXTENDED
    SELECT customer_name, COUNT(*) as order_count, SUM(amount) as total_amount 
    FROM orders
    GROUP BY customer_name
""").show(truncate=False)
```

In the execution plan, look for the materialized view name in the BatchScan operation. If the plan shows BatchScan glue\_catalog.analytics.customer\_orders instead of BatchScan glue\_catalog.sales.orders, the query has been automatically rewritten to use the materialized view.

Note that automatic query rewrite requires time for the Spark metadata cache to populate after creating a materialized view. This process typically completes within 30 seconds.

## Refreshing materialized views
<a name="materialized-views-refreshing"></a>

You can refresh materialized views using two methods: full refresh or incremental refresh. Full refresh recomputes the entire materialized view from all base table data, while incremental refresh processes only the data that has changed since the last refresh. Incremental refresh covers aggregate materialized views (`SUM`, `COUNT`) and, on AWS Glue 6.1, non-aggregate materialized views (projection, filter, inner join).

### Manual full refresh in AWS Glue jobs
<a name="materialized-views-manual-full-refresh-glue-jobs"></a>

To perform a full refresh of a materialized view:

```
spark.sql("REFRESH MATERIALIZED VIEW customer_orders FULL")

# Verify updated results
result = spark.sql("SELECT * FROM customer_orders")
result.show()
```

### Manual incremental refresh in AWS Glue jobs
<a name="materialized-views-manual-incremental-refresh-glue-jobs"></a>

To perform an incremental refresh, ensure incremental refresh is enabled in your Spark session configuration, then execute:

```
spark.sql("REFRESH MATERIALIZED VIEW customer_orders")

# Verify updated results
result = spark.sql("SELECT * FROM customer_orders")
result.show()
```

The AWS Glue Data Catalog automatically determines whether incremental refresh is applicable based on the view definition and the amount of changed data. If incremental refresh is not possible, the operation falls back to full refresh. A refresh that falls back to full records a reason in the Spark event log, for example too many rows or data files changed, more than one source table changed, an expired source snapshot, or an explicit full-refresh request. For more information, see [Considerations and limitations](#materialized-views-considerations-limitations).

### Refreshing in AWS Glue Studio notebooks
<a name="materialized-views-refreshing-glue-studio-notebooks"></a>

In notebooks, use the %%sql magic command:

```
%%sql
REFRESH MATERIALIZED VIEW customer_orders FULL
```

### Verifying incremental refresh execution
<a name="materialized-views-verifying-incremental-refresh"></a>

To confirm that incremental refresh executed successfully, enable debug logging in your AWS Glue job:

```
from awsglue.context import GlueContext
from pyspark.context import SparkContext
import logging

sc = SparkContext()
glueContext = GlueContext(sc)
spark = glueContext.spark_session

# Enable debug logging
logger = logging.getLogger('org.apache.spark.sql')
logger.setLevel(logging.DEBUG)

# Execute refresh
spark.sql("REFRESH MATERIALIZED VIEW customer_orders")
```

Search for the following message in the AWS Glue job logs:

```
DEBUG RefreshMaterializedViewExec: Executed Incremental Refresh
```

You can also run `DESCRIBE TABLE EXTENDED customer_orders` and inspect `lastRefreshType` (`INCREMENTAL` or `FULL`).

## Changing a materialized view definition
<a name="materialized-views-changing-definition"></a>

With AWS Glue 6.1, you can change a materialized view's definition in place with CREATE OR REPLACE MATERIALIZED VIEW, without dropping it. This updates the SQL and runs a full refresh that recomputes the data from the new definition. The materialized view keeps its name and grants.

```
spark.sql("""
    CREATE OR REPLACE MATERIALIZED VIEW customer_orders
    AS
    SELECT
        customer_name,
        channel,
        COUNT(*) as order_count,
        SUM(amount) as total_amount
    FROM glue_catalog.sales.orders
    GROUP BY customer_name, channel
""")
```

Use CREATE OR REPLACE MATERIALIZED VIEW to include a column that a source table added, to add a join or change an aggregation, or to re-expand `SELECT *` after a source widened.

Changing a definition has the following limitations:
+ CREATE OR REPLACE MATERIALIZED VIEW runs a full refresh. It is not an incremental operation.
+ A materialized view defined with an explicit column list keeps working with no action when a source adds a column, but it doesn't include the new column until you restate it with CREATE OR REPLACE MATERIALIZED VIEW.
+ `OR REPLACE` can't be combined with `IF NOT EXISTS`.
+ Use ALTER MATERIALIZED VIEW only for operational changes such as the refresh schedule, not for definition changes.

## Materialized views on AWS Lake Formation fine-grained access control source tables
<a name="materialized-views-lf-fgac"></a>

With AWS Glue 6.1, on a cluster that enforces AWS Lake Formation fine-grained access control (FGAC), you can create, read, refresh, and drop materialized views directly on governed source tables. The materialized view contains only the rows and columns that the user who ran CREATE or REFRESH is permitted to see. AWS Lake Formation applies the same row filters and column masks that it applies to a direct read. On an incremental refresh, the change data read for the refresh has the same row filters and column masks applied as a full read.


| Operation | Supported | 
| --- | --- | 
| Create, read, full refresh, drop | Yes | 
| Incremental refresh | Aggregate materialized views (SUM or COUNT) over a single Iceberg source table, with no joins | 
| Automatic query rewrite | No | 

Materialized views on FGAC source tables have the following limitations:
+ On an FGAC cluster, incremental refresh is supported only for aggregate materialized views (`SUM` or `COUNT`) over a single Iceberg source table. If the row filters and column masks can't be applied to the change data read, the refresh falls back to a full refresh.
+ The following conditions always cause a full refresh on an FGAC cluster:
  + Non-aggregate materialized views (projections, filters, and joins with no `GROUP BY`), even when no source table has a row filter or column mask.
  + Materialized views with a join, including an aggregation over a join.
  + Materialized views over Apache Hive (non-Iceberg) source tables.
  + A base table whose fine-grained access control policy changed since the last refresh. The next refresh is full, under the current policy.
+ Apache Iceberg format version 3 materialized views can't be created or refreshed on an FGAC cluster. Create FGAC materialized views with Iceberg format version 2.
+ A materialized view contains only what the user who ran CREATE or REFRESH can see. Whoever runs a full refresh determines the contents. A user with a different policy replaces the contents with their own view, so run refreshes as a consistent principal.
+ Permissions on a materialized view are set separately from permissions on its base tables. Grant access on the materialized view directly.
+ Automatic query rewrite is turned off on FGAC clusters.

## Materialized views in Spark Declarative Pipelines
<a name="materialized-views-spark-declarative-pipelines"></a>

In a Spark Declarative Pipeline (SDP), you declare the datasets you want and the SQL that defines each one, and the pipeline resolves the dependency graph and runs it. By default, a materialized view in an SDP pipeline is a plain Iceberg table that the pipeline rebuilds in full on every run. For more information about SDP, see [Spark Declarative Pipelines](spark-declarative-pipelines.md).

With AWS Glue 6.1, you can route an SDP materialized view to a AWS Glue Iceberg materialized view. The declared view is then backed by a materialized view that records its sources and the snapshot it last read. When `spark.sql.optimizer.incrementalMVRefresh.enabled` is `true`, a pipeline run can skip a materialized view whose definition and sources didn't change, and can merge only the delta when a source changed and the change is eligible for incremental refresh. A changed definition, a requested full refresh, or a change that isn't eligible refreshes the materialized view in full. The incremental refresh limitations in this topic apply. When it is `false` (the default), each run fully recomputes the materialized view. Set the routing mode with `spark.sql.pipelines.materializedView.implWithGlueIcebergMVMode` in the pipeline spec:


| Mode | When AWS Glue can back the materialized view | When AWS Glue can't | 
| --- | --- | --- | 
| GLUE\_ICEBERG\_MV\_PREFERRED | AWS Glue Iceberg materialized view | Plain AWS Glue Iceberg table, reason logged | 
| GLUE\_ICEBERG\_MV\_ONLY | AWS Glue Iceberg materialized view | Pipeline run fails | 
| NO\_GLUE\_ICEBERG\_MV (default) | Plain AWS Glue Iceberg table | Plain AWS Glue Iceberg table | 

A routed materialized view's sources and the materialized view itself must be Iceberg tables in a AWS Glue catalog in the same Region and account. A routed materialized view is a managed artifact of the pipeline. It refreshes only when the pipeline runs, and it doesn't support standalone REFRESH, scheduled automatic refresh, or automatic query rewrite. For a full walkthrough, see [Spark Declarative Pipelines with Iceberg materialized views](sdp-iceberg-materialized-views.md).

## Managing materialized views
<a name="materialized-views-managing"></a>

AWS Glue provides SQL commands for managing the lifecycle of materialized views in your jobs and notebooks.

### Describing a materialized view
<a name="materialized-views-describing"></a>

To view metadata about a materialized view, including its definition, refresh status, and last refresh timestamp:

```
spark.sql("DESCRIBE EXTENDED customer_orders").show(truncate=False)
```

### Altering a materialized view
<a name="materialized-views-altering"></a>

To modify the refresh schedule of an existing materialized view:

```
spark.sql("""
    ALTER MATERIALIZED VIEW customer_orders 
    ADD SCHEDULE REFRESH EVERY 2 HOURS
""")
```

To remove automatic refresh:

```
spark.sql("""
    ALTER MATERIALIZED VIEW customer_orders 
    DROP SCHEDULE
""")
```

The schedule interval can be at most 90 days. The minimum is 10 minutes on AWS Glue 6.0 and later, and one hour on earlier versions. Use ALTER MATERIALIZED VIEW for the refresh schedule. To change the view definition, use CREATE OR REPLACE MATERIALIZED VIEW. For more information, see [Changing a materialized view definition](#materialized-views-changing-definition).

### Dropping a materialized view
<a name="materialized-views-dropping"></a>

To delete a materialized view:

```
spark.sql("DROP MATERIALIZED VIEW customer_orders")
```

This command removes the materialized view definition from the AWS Glue Data Catalog and deletes the underlying Iceberg table data from your S3 bucket.

### Listing materialized views
<a name="materialized-views-listing"></a>

To list all materialized views in a database:

```
spark.sql("SHOW VIEWS FROM analytics").show()
```

## Permissions for materialized views
<a name="materialized-views-permissions"></a>

To create and manage materialized views, you must configure permissions for the IAM role that creates the view (the definer role). AWS Glue supports two permission models:
+ **IAM policies only** – If you manage your AWS Glue Data Catalog tables with IAM policies, no AWS Lake Formation configuration is required.
+ **AWS Lake Formation** – If you already use AWS Lake Formation to govern your data lake, you can configure AWS Lake Formation permissions for materialized views.

### Required permissions for the definer role
<a name="materialized-views-required-permissions-definer-role"></a>

**If using IAM policies only:**

The definer role must have the following IAM permissions:
+ On the AWS Glue Data Catalog – GetTable, GetTables, and CreateTable API permissions
+ On the target database – CreateTable permission
+ On source table S3 locations – Read access (s3:GetObject, s3:ListBucket)

When you create a materialized view, the definer role's ARN is stored in the view definition. The AWS Glue Data Catalog assumes this role when executing automatic refresh operations. If the definer role loses access to source tables, refresh operations will fail until permissions are restored.

**If using AWS Lake Formation:**

The definer role must have the following AWS Lake Formation permissions:
+ On source tables – SELECT or ALL permissions without row, column, or cell filters. For fine-grained access control source tables, see [Materialized views on AWS Lake Formation fine-grained access control source tables](#materialized-views-lf-fgac).
+ On the target database – CREATE\_TABLE permission
+ On the AWS Glue Data Catalog – GetTable and CreateTable API permissions

When you create a materialized view, the definer role's ARN is stored in the view definition. The AWS Glue Data Catalog assumes this role when executing automatic refresh operations. If the definer role loses access to source tables, refresh operations will fail until permissions are restored.

### IAM permissions for AWS Glue jobs
<a name="materialized-views-iam-permissions-glue-jobs"></a>

Your AWS Glue job's IAM role requires the following permissions:

```
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "glue:GetCatalog",
                "glue:GetCatalogs",
                "glue:GetTable",
                "glue:GetTables",
                "glue:CreateTable",
                "glue:UpdateTable",
                "glue:DeleteTable",
                "glue:GetDatabase",
                "glue:GetDatabases",
                "cloudwatch:PutMetricData"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject"
            ],
            "Resource": [
                "arn:aws:s3:::amzn-s3-demo-bucket/*"
            ]
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::amzn-s3-demo-bucket"
            ]
        },
        {
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents"
            ],
            "Resource": [
                "arn:aws:logs:*:*:*:/aws-glue/*"
            ]
        }
    ]
}
```

If you use AWS Lake Formation, also add the following permission:

```
{
    "Effect": "Allow",
    "Action": [
        "lakeformation:GetDataAccess"
    ],
    "Resource": "*"
}
```

The role you use for Materialized View auto-refresh must have the iam:PassRole permission on the role.

```
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iam:PassRole"
      ],
      "Resource": [
        "arn:aws:iam::111122223333:role/materialized-view-role-name"
      ]
    }
  ]
}
```

To let AWS Glue automatically refresh the materialized view for you, the role must also have the following trust policy that enables the service to assume the role.

```
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "glue.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

If the Materialized View is stored in S3 Tables Buckets, you also need to add the following permission to the role.

```
{
  "Version": "2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3tables:PutTableMaintenanceConfiguration"
      ],
      "Resource": "arn:aws:s3tables:*:123456789012:*"
    }
  ]
}
```

### Granting access to materialized views
<a name="materialized-views-granting-access"></a>

**If using IAM policies only:**

Any IAM identity with GetTable permission on the materialized view can query it. Users can query the materialized view without requiring direct access to the underlying source tables.

**If using AWS Lake Formation:**

To grant other users access to query a materialized view, use AWS Lake Formation to grant SELECT permission on the materialized view table. Users can query the materialized view without requiring direct access to the underlying source tables.

For detailed information about configuring AWS Lake Formation permissions, see Granting and revoking permissions on Data Catalog resources in the AWS Lake Formation Developer Guide.

## Monitoring materialized view operations
<a name="materialized-views-monitoring"></a>

The AWS Glue Data Catalog publishes metrics and logs for materialized view refresh operations to Amazon CloudWatch. You can monitor refresh status, duration, and data volume processed through CloudWatch metrics.

### Viewing job logs
<a name="materialized-views-viewing-job-logs"></a>

To view logs for AWS Glue jobs that create or refresh materialized views:

1. Open the AWS Glue console.

1. Choose Jobs from the navigation pane.

1. Select your job and choose Runs.

1. Select a specific run and choose Logs to view CloudWatch logs.

### Setting up alarms
<a name="materialized-views-setting-up-alarms"></a>

To receive notifications when refresh operations fail or exceed expected duration, create CloudWatch alarms on materialized view metrics. You can also configure Amazon EventBridge rules to trigger automated responses to refresh events.

## Example: Complete workflow
<a name="materialized-views-complete-workflow"></a>

The following example demonstrates a complete workflow for creating and using a materialized view in AWS Glue.

### Example AWS Glue job script
<a name="materialized-views-example-glue-job-script"></a>

```
import sys
from awsglue.transforms import *
from awsglue.utils import getResolvedOptions
from pyspark.context import SparkContext
from awsglue.context import GlueContext
from awsglue.job import Job

args = getResolvedOptions(sys.argv, ['JOB_NAME'])
sc = SparkContext()
glueContext = GlueContext(sc)
spark = glueContext.spark_session
job = Job(glueContext)
job.init(args['JOB_NAME'], args)

# Create database and base table
spark.sql("CREATE DATABASE IF NOT EXISTS sales")
spark.sql("USE sales")

spark.sql("""
    CREATE TABLE IF NOT EXISTS orders (
        id INT,
        customer_name STRING,
        amount DECIMAL(10,2),
        order_date DATE
    )
""")

# Insert sample data
spark.sql("""
    INSERT INTO orders VALUES 
        (1, 'John Doe', 150.00, DATE('2024-01-15')),
        (2, 'Jane Smith', 200.50, DATE('2024-01-16')),
        (3, 'Bob Johnson', 75.25, DATE('2024-01-17'))
""")

# Create materialized view
spark.sql("""
    CREATE MATERIALIZED VIEW customer_summary
    AS 
    SELECT 
        customer_name, 
        COUNT(*) as order_count, 
        SUM(amount) as total_amount 
    FROM glue_catalog.sales.orders
    GROUP BY customer_name
""")

# Query the materialized view
print("Initial materialized view data:")
spark.sql("SELECT * FROM customer_summary").show()

# Insert additional data
spark.sql("""
    INSERT INTO orders VALUES 
        (4, 'Jane Smith', 350.00, DATE('2024-01-18')),
        (5, 'Bob Johnson', 100.25, DATE('2024-01-19'))
""")

# Refresh the materialized view
spark.sql("REFRESH MATERIALIZED VIEW customer_summary FULL")

# Query updated results
print("Updated materialized view data:")
spark.sql("SELECT * FROM customer_summary").show()

job.commit()
```

### Example AWS Glue Studio notebook
<a name="materialized-views-example-glue-studio-notebook"></a>

```
%%configure
{
    "conf": {
        "spark.sql.extensions": "org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions",
        "spark.sql.catalog.glue_catalog": "org.apache.iceberg.spark.SparkCatalog",
        "spark.sql.catalog.glue_catalog.type": "glue",
        "spark.sql.catalog.glue_catalog.warehouse": "s3://amzn-s3-demo-bucket/warehouse",
        "spark.sql.catalog.glue_catalog.glue.region": "us-east-1",
        "spark.sql.catalog.glue_catalog.glue.id": "111122223333",
        "spark.sql.catalog.glue_catalog.glue.account-id": "111122223333",
        "spark.sql.defaultCatalog": "glue_catalog",
        "spark.sql.optimizer.answerQueriesWithMVs.enabled": "true",
        "spark.sql.materializedViews.metadataCache.enabled": "true"
    }
}
```

```
%%sql
CREATE DATABASE IF NOT EXISTS sales
```

```
%%sql
USE sales
```

```
%%sql
CREATE TABLE IF NOT EXISTS orders (
    id INT,
    customer_name STRING,
    amount DECIMAL(10,2),
    order_date DATE
)
```

```
%%sql
INSERT INTO orders VALUES 
    (1, 'John Doe', 150.00, DATE('2024-01-15')),
    (2, 'Jane Smith', 200.50, DATE('2024-01-16')),
    (3, 'Bob Johnson', 75.25, DATE('2024-01-17'))
```

```
%%sql
CREATE MATERIALIZED VIEW customer_summary
AS 
SELECT 
    customer_name, 
    COUNT(*) as order_count, 
    SUM(amount) as total_amount 
FROM glue_catalog.sales.orders
GROUP BY customer_name
```

```
%%sql
SELECT * FROM customer_summary
```

```
%%sql
INSERT INTO orders VALUES 
    (4, 'Jane Smith', 350.00, DATE('2024-01-18')),
    (5, 'Bob Johnson', 100.25, DATE('2024-01-19'))
```

```
%%sql
REFRESH MATERIALIZED VIEW customer_summary FULL
```

```
%%sql
SELECT * FROM customer_summary
```

## System-managed materialized views
<a name="materialized-views-system-managed"></a>

A system-managed materialized view is a materialized view that only AWS Glue can write. AWS Glue writes both its data and its definition, and no other engine or user can modify it. This protects the materialized view from unintended changes, so you can share it as a trusted, consistent dataset. AWS Glue stores the materialized view as a standard Apache Iceberg table in an Amazon S3 Tables bucket within your account.

System-managed materialized views require AWS Glue 6.0 or later. To create one, set the Spark session configuration `spark.sql.mv.managed.enabled` to `true`. System-managed materialized views are stored only in Amazon S3 Tables; Amazon S3 general purpose buckets are not supported.

### Creating a system-managed materialized view
<a name="materialized-views-system-managed-creating"></a>

Create the materialized view from Spark with the MANAGED keyword, in a session that has `spark.sql.mv.managed.enabled=true`:

```
spark.sql("""
    CREATE MANAGED MATERIALIZED VIEW s3t_catalog.analytics.customer_summary
    AS
    SELECT
        customer_name,
        COUNT(*) as order_count,
        SUM(amount) as total_amount
    FROM glue_catalog.sales.orders
    GROUP BY customer_name
""")
```

AWS Glue computes and writes the materialized view for you; your Spark session does not write it directly. The CREATE MANAGED MATERIALIZED VIEW statement waits until AWS Glue finishes creating the materialized view before it returns, so it can take longer than creating a regular materialized view.

### How system-managed materialized views work
<a name="materialized-views-system-managed-how-it-works"></a>

When you create a system-managed materialized view, AWS Glue creates an empty table in Amazon S3 Tables for the materialized view, and then runs the defining query to populate it. To track creation progress, call the `GetTable` API with `IncludeStatusDetails=true` to see the status of the create job. If creation fails, the failure reason is included in the table status error message. Refreshes are tracked the same way as for other materialized views.

### Write protection
<a name="materialized-views-system-managed-write-protection"></a>

Only AWS Glue writes the materialized view's data and its metadata, such as its schema and storage location. Any attempt to change these is rejected, whether it comes from another query engine, a direct AWS Glue `UpdateTable` call, or a direct write to the underlying Apache Iceberg table.

You can still perform the following operations on a system-managed materialized view:
+ Refresh the materialized view. AWS Glue runs the refresh and writes the results for you.
+ Change the refresh schedule and table properties.
+ Drop the materialized view, if you have permission to drop it.

Schema evolution is not supported for a system-managed materialized view. To change the materialized view's SQL definition, drop the materialized view and create it again.

## Considerations and limitations
<a name="materialized-views-considerations-limitations"></a>

Consider the following when using materialized views with AWS Glue:
+ Materialized views require AWS Glue version 5.1 or later. The AWS Glue 6.1 capabilities described in this topic require AWS Glue 6.1. These are incremental refresh of non-aggregate materialized views, CREATE OR REPLACE MATERIALIZED VIEW, AWS Lake Formation fine-grained access control source tables, and Spark Declarative Pipelines routing.
+ Source tables must be Apache Iceberg or Apache Hive tables registered in the AWS Glue Data Catalog. Apache Hudi and Linux Foundation Delta Lake tables are not supported.
+ Source tables must reside in the same Region and account as the materialized view.
+ Materialized views cannot reference AWS Glue Data Catalog views, multi-dialect views, or other materialized views as source tables.
+ The view definer role must have full read access on all source tables. For customers using IAM policies, this means GetTables permission on the AWS Glue catalog and read access to underlying S3 locations. For customers using AWS Lake Formation, this means SELECT or ALL permission. Fine-grained access control on source tables is supported as described in [Materialized views on AWS Lake Formation fine-grained access control source tables](#materialized-views-lf-fgac).
+ Materialized views are eventually consistent with source tables. During the refresh window, queries may return stale data. Execute manual refresh for immediate consistency.
+ The automatic refresh interval can be at most 90 days. The minimum is 10 minutes on AWS Glue 6.0 and later, and one hour on earlier versions. This applies to all materialized views, including system-managed materialized views.
+ Incremental refresh of aggregations covers `SUM` and `COUNT`. `AVG`, `MIN`, `MAX`, and `DISTINCT` aggregates refresh in full.
+ Outer, cross, semi, and anti joins; `UNION` and other set operations; subqueries (including `IN (SELECT ...)`); `DISTINCT`; window functions; and `LIMIT` or `ORDER BY` always refresh in full. This applies to aggregate and non-aggregate materialized views.
+ Incremental refresh of non-aggregate materialized views (projection, filter, inner join) works on Apache Iceberg format version 2 and format version 3 source tables. On format version 2, a compaction or rewrite of a source table since the last refresh forces a full refresh, so format version 3 is recommended.
+ A materialized view over Apache Hive (non-Iceberg) source tables refreshes in full by default. A materialized view that mixes Hive and Iceberg source tables always refreshes in full.
+ An eligible materialized view still falls back to a full refresh in cases such as the following. The reason is recorded in the Spark event log.
  + Too many rows or data files changed in a source table.
  + More than one source table changed.
  + A format version 2 source table was compacted or rewritten.
  + A AWS Lake Formation policy on a source table changed.
  + A source snapshot expired.
  + The session time zone changed since create.
  + A full refresh is requested.
  + The materialized view's integrity check fails.
+ A materialized view records the Spark version, the `spark.sql.ansi.enabled` setting, and the session time zone it was computed with. Refreshing with a different Spark version, including a different patch version, or a different ANSI setting is blocked, and query rewrite doesn't use the materialized view. To refresh, use the same Spark version and ANSI setting, or drop and re-create the materialized view. Refreshing from a different time zone runs in full.
+ Incremental refresh does not support user-defined functions or certain built-in functions. Only a subset of Spark SQL built-in functions are supported.
+ Automatic query rewrite only considers materialized views whose definitions belong to a restricted SQL subset. It applies to SELECT statements only (not DML or DDL), and it isn't available on AWS Lake Formation fine-grained access control clusters.
+ Identifiers containing special characters other than alphanumeric characters and underscores are not supported in CREATE MATERIALIZED VIEW queries. This applies to all identifier types including catalog/namespace/table names, column and struct field names, CTEs, and aliases.
+ Materialized view columns whose names start with `__ivm_` are reserved for system use. When incremental refresh is enabled, the materialized view table contains these columns, and other readers such as Amazon Athena can see them. Don't query or change them. Amazon reserves the right to modify or remove these columns in future releases.
+ The SORT BY, LIMIT, OFFSET, CLUSTER BY, and ORDER BY clauses are not supported in materialized view definitions.
+ Cross-Region and cross-account source tables are not supported.
+ Don't write to a materialized view table directly. Direct writes break the integrity check and force a full refresh or recreation.
+ Tables referenced in the view query must use three-part naming convention (e.g., glue\_catalog.my\_db.my\_table) because automatic refresh does not use default catalog and database settings.
+ Full refresh operations override the entire table and make previous snapshots unavailable.
+ Non-deterministic functions such as rand() or current\_timestamp() are not supported in materialized view definitions.