

# Example queries

The database, table, and column names in these examples are placeholders; replace them with names in your data. The `ath` alias refers to your workgroup. Before using the `sales` alias, attach your table bucket by following [Connect to Athena with ATTACH](connect-with-duckdb-extension-attach.md).

## Bind parameters
<a name="connect-with-duckdb-extension-examples-parameters"></a>

Use DuckDB `PREPARE`, `EXECUTE`, and `DEALLOCATE` with tables in an attached catalog. For a statement pushed to Athena, the extension puts the bound values in the SQL that Athena runs. The following example uses the `product` and `units` columns of your {{widget\_sales}} table.

```sql
PREPARE top_products AS
    SELECT product, units FROM sales.{{retail}}.{{widget_sales}}
    WHERE units > $1 ORDER BY units DESC;
EXECUTE top_products(50);
EXECUTE top_products(100);
DEALLOCATE top_products;
```

You can also use named parameters. This example reads the `o_orderkey` and `o_totalprice` columns of your {{tpch\_orders}} table.

```sql
PREPARE order_totals AS
    SELECT count(*) AS n, max(o_totalprice) AS largest_price
    FROM ath.{{my_database}}.{{tpch_orders}}
    WHERE o_orderkey < $lo;
EXECUTE order_totals(lo := 1000);
DEALLOCATE order_totals;
```

Prepared statements can run with both managed query results and workgroups that write result files to S3. Use a separate catalog alias for each workgroup.

## Read Athena results in Python
<a name="connect-with-duckdb-extension-examples-python"></a>

Use the DuckDB 2.0.1 Python client and an Athena extension build for that version and platform. Configure usable credentials for the default credential chain. For a named profile, adapt the secret using [Use a named profile](connect-with-duckdb-extension-authentication.md#connect-with-duckdb-extension-authentication-profile).

The following Python example opens a new session, creates a temporary refreshable secret, attaches a workgroup, reads an existing table, and closes the session. Replace the Region, workgroup, database, and table with your values.

```python
import duckdb

con = duckdb.connect()
try:
    # Load the installed extension and create the signing secret.
    con.execute("LOAD athena FROM aws.amazon.com")
    con.execute("""
        CREATE SECRET athena_creds
        (TYPE aws, PROVIDER credential_chain,
         REGION '{{us-west-2}}', REFRESH 'auto')
    """)
    # Attach the workgroup on this connection.
    con.execute("""
        ATTACH 'athena://{{us-west-2}}/{{my-duckdb-workgroup}}' AS ath
        (TYPE athena, Secret 'athena_creds')
    """)
    # Fetch the result into Python.
    rows = con.execute(
        "SELECT * FROM ath.{{my_database}}.{{my_table}} LIMIT 10"
    ).fetchall()
    print(rows)
finally:
    con.close()
```

## Combine Athena and Redshift results
<a name="connect-with-duckdb-extension-examples-redshift"></a>

Install both extensions for the DuckDB version and platform in use. For Redshift installation, authentication, and endpoint requirements, see [Redshift extension for DuckDB](https://docs.aws.amazon.com/redshift/latest/mgmt/duckdb-redshift-extension.html) in the *Amazon Redshift Management Guide*.

Run the following SQL commands in a new session with autocommit enabled. Use existing tables that your identity can read in both services, with compatible numeric `id` columns. Replace the Regions, Athena workgroup, Redshift endpoint and database, and table names with your values. The Redshift endpoint must be reachable from your host.

```sql
-- Load the installed extensions and select one signing secret.
LOAD athena FROM aws.amazon.com;
LOAD redshift FROM aws.amazon.com;
CREATE SECRET aws_main
    (TYPE aws, PROVIDER credential_chain, REGION '{{us-west-2}}', REFRESH 'auto');
-- Attach an Athena catalog and a Redshift handle.
ATTACH 'athena://{{us-west-2}}/{{my-duckdb-workgroup}}' AS ath_join
    (TYPE athena, Secret 'aws_main');
ATTACH 'redshift://{{my-workgroup}}.111122223333.{{us-west-2}}.redshift-serverless.amazonaws.com/{{dev}}'
    AS rs (TYPE redshift, SECRET 'aws_main');
-- Reduce the Redshift result in its SQL and join the results locally.
SELECT r.id, r.redshift_rows, a.athena_rows
FROM redshift_query('rs',
    'SELECT id, count(*) AS redshift_rows
     FROM {{public}}.{{redshift_events}}
     WHERE id BETWEEN 1 AND 10 GROUP BY id') r
JOIN (
    SELECT id, count(*) AS athena_rows
    FROM ath_join.{{my_database}}.{{athena_events}}
    WHERE id BETWEEN 1 AND 10
    GROUP BY id
) a USING (id)
ORDER BY r.id;
-- Clean up the handles and temporary secret created by this example.
DETACH rs;
DETACH ath_join;
DROP SECRET aws_main;
```

The Redshift SQL runs through `redshift_query`; the outer join runs locally. Use each Redshift handle once per DuckDB statement and keep the example outside an explicit local transaction. A Redshift attachment does not support `READ_ONLY`; use database grants to restrict its access.

## Join across databases
<a name="connect-with-duckdb-extension-examples-databases"></a>

A join between databases in the same attached catalog can run as one Athena statement. The following example joins two tables with `id` and `name` columns.

```sql
SELECT t.id, t.name, i.name AS other_name
FROM ath.{{first_database}}.{{first_table}} t
JOIN ath.{{second_database}}.{{second_table}} i USING (id)
ORDER BY id;
```

## Combine attached catalogs
<a name="connect-with-duckdb-extension-examples-catalogs"></a>

A join across two attached catalogs runs in the local DuckDB session. The following example joins a Glue table through `ath` with an S3 Tables table through `sales`. Both example tables have `id` and `name` columns.

```sql
SELECT g.id, g.name, s.name AS table_bucket_name
FROM ath.{{my_database}}.{{my_table}} g
JOIN sales.{{retail}}.{{my_s3_table}} s USING (id)
ORDER BY id;
```

## Join Glue and S3 Tables in one catalog
<a name="connect-with-duckdb-extension-examples-glue-s3"></a>

Use `S3Tables` to expose a table bucket alongside Glue databases in one attached catalog. The following join can then run on Athena as a single scan. Both tables have `id` and `name` columns.

```sql
ATTACH 'athena://{{us-west-2}}/{{my-duckdb-workgroup}}' AS joined_lake
    (TYPE athena, S3Tables '{{amzn-s3-demo-table-bucket}}', Secret 'athena_creds');
SELECT g.id, g.name, s.name AS table_bucket_name
FROM joined_lake.{{my_database}}.{{my_table}} g
JOIN joined_lake."s3tablescatalog/{{amzn-s3-demo-table-bucket}}.{{retail}}".{{my_s3_table}} s USING (id);
```

## Combine Athena tables with local data
<a name="connect-with-duckdb-extension-local-data"></a>

Use the `sales` catalog from [Connect to Athena with ATTACH](connect-with-duckdb-extension-attach.md) for the following example. Replace {{retail}} and {{widget\_sales}} with your namespace and table, and use column names matching your data. The commands create the local `regions` table and join it with an Athena table using `region` and `units` columns. The join and aggregation run locally.

```sql
CREATE TABLE regions AS
    SELECT * FROM (VALUES ('us-west', 'Oregon'), ('us-east', 'Virginia'))
    t(region, site);
SELECT site, sum(units) AS units
FROM sales.{{retail}}.{{widget_sales}}
JOIN regions USING (region)
GROUP BY site
ORDER BY site;
```

## Join a local Parquet file
<a name="connect-with-duckdb-extension-examples-parquet"></a>

Run the local-data example first to create `regions`. The following commands write those local rows to a Parquet file and join the file with your Athena table. The join runs locally.

```sql
COPY regions TO 'regions.parquet';
SELECT site, sum(units) AS units
FROM read_parquet('regions.parquet')
JOIN sales.{{retail}}.{{widget_sales}} USING (region)
GROUP BY site ORDER BY site;
```

## Keep a local copy or write Parquet
<a name="connect-with-duckdb-extension-examples-local-copy"></a>

The following commands read your Athena table into a local temporary table and export the local copy to Parquet.

```sql
CREATE OR REPLACE TEMP TABLE local_copy AS
    SELECT * FROM ath.{{my_database}}.{{my_table}};
COPY local_copy TO '{{local_copy.parquet}}' (FORMAT parquet);
```

## Read a table created after ATTACH
<a name="connect-with-duckdb-extension-examples-new-tables"></a>

The following example attaches the same workgroup as `ddl` to create a database and Iceberg table after `ath` has been attached. The prepared query then reads the new table through `ath`. Use an S3 location that you can write to for the table.

```sql
ATTACH 'athena://{{us-west-2}}/{{my-duckdb-workgroup}}' AS ddl
    (TYPE athena, Secret 'athena_creds');
CALL athena_execute('ddl', 'CREATE SCHEMA late_demo');
CALL athena_execute('ddl', $$CREATE TABLE late_demo.late_counts (id BIGINT, n BIGINT)
    WITH (type = 'ICEBERG', location = 's3://{{amzn-s3-demo-bucket}}/{{my-prefix}}/late_demo/late_counts/')$$);
CALL athena_execute('ddl', 'INSERT INTO late_demo.late_counts VALUES (1, 10), (2, 20), (3, 30), (4, 40)');
CALL athena_clear_cache();
PREPARE late_counts AS
    SELECT count(*) AS c, sum(n) AS s FROM ath.late_demo.late_counts WHERE id >= $1;
EXECUTE late_counts(2);
DEALLOCATE late_counts;
CALL athena_execute('ddl', 'DROP TABLE late_demo.late_counts');
CALL athena_execute('ddl', 'DROP SCHEMA late_demo');
CALL athena_clear_cache();
DETACH ddl;
```

The drops in this Glue-catalog example leave the table files in S3. Remove those files before reusing the same S3 location for another `CREATE TABLE AS` example.