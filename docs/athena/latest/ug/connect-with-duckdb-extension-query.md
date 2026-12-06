

# Run queries with the extension

These examples use `ath`, the catalog alias created when you attached your workgroup in [Install the extension](connect-with-duckdb-extension-download-and-install.md). The alias is one you choose when you attach, so substitute the alias you used. Qualify a table as `<catalog alias>.<database>.<table>`, or run the following commands to select a database and query a table. Replace {{my\_database}} and {{my\_table}} with your database and table.

Direct Athena table references support one database or schema level, such as `ath.my_database.my_table`. Nested schema paths are not supported. To select a different remote catalog, use the `Catalog` option on `ATTACH` instead of adding another component to the table path. A quoted S3 Tables schema containing a dot is one schema component; see [Connect to Athena with ATTACH](connect-with-duckdb-extension-attach.md).

```sql
USE ath.{{my_database}};
SELECT * FROM {{my_table}} LIMIT 10;
RESET schema;
```

`RESET schema` clears the explicit selection and returns name resolution to the connection defaults. To restore a custom catalog or schema you selected earlier, select that catalog or schema explicitly instead.

To reuse a database-qualified query from the Athena console, select the attached catalog with `USE ath`. The following example reads a table in {{my\_database}} without adding the local catalog alias to the query.

```sql
-- Select the attached catalog for database-qualified names.
USE ath;
SELECT * FROM {{my_database}}.{{my_table}} LIMIT 10;
-- Clear the explicit selection before creating local objects.
RESET schema;
```

The attachment alias is the catalog's name in your local DuckDB client. Before using a query that references it in the Athena console or an API request, adapt its table names to the remote catalog and database names. For those names, see [Work with the AWS Glue Data Catalog](duckdb-glue-catalog.md).

The following commands use `information_schema.tables` to list tables in a database and `DESCRIBE` to inspect a table.

```sql
SELECT table_name FROM information_schema.tables
WHERE table_catalog = 'ath' AND table_schema = '{{my_database}}';
DESCRIBE ath.{{my_database}}.{{my_table}};
```

A catalog-wide listing reads table metadata for every database. On a large catalog, filter the listing to the database you need.

You can also list tables with `duckdb_tables()` or send `SHOW TABLES` and `DESCRIBE` to Athena through `athena_query`.

```sql
SELECT schema_name, table_name FROM duckdb_tables()
WHERE database_name = 'ath' AND schema_name = '{{my_database}}';
FROM athena_query('ath', 'SHOW TABLES FROM {{my_database}}');
FROM athena_query('ath', 'DESCRIBE {{my_database}}.{{my_table}}');
```

Direct table references let the extension plan eligible operations for Athena. `athena_query` sends its SQL to Athena as written. For local joins or queries that cannot be pushed as a whole statement, eligible filters can still be included in individual table reads. Other operations run locally, and a table read without a remote filter can transfer the whole table. Use `EXPLAIN` and extension logging to inspect the query before running it on a large table.

## Understand where a query runs
<a name="connect-with-duckdb-extension-pushdown"></a>

A query using only tables from one attached catalog can run on Athena as one statement, including joins across its databases. A join across attached catalogs or with local data runs in the local DuckDB session. Each Athena table is read separately with its required columns, and eligible filters can be included in those reads.

When whole-statement pushdown is disabled, reads run locally over individual Athena table reads. Setting `athena_enable_remote_pushdown` to `false` before `ATTACH` can refuse writes that contain queries that remain local. Disabling the DuckDB `remote_pushdown` optimizer also causes writes to attached Athena catalogs to be refused.

Use the `sales` catalog from [Connect to Athena with ATTACH](connect-with-duckdb-extension-attach.md) for the following `EXPLAIN` example. The example table has `region`, `revenue`, and `units` columns; substitute table and column names that match your data. A query pushed to Athena as a whole statement has a single Athena scan.

```sql
EXPLAIN
SELECT region, sum(revenue) AS revenue
FROM sales.{{retail}}.{{widget_sales}}
WHERE units > 50
GROUP BY region
ORDER BY revenue DESC;
```

To make sure a statement runs only on Athena, use the `athena_query` function, which sends its SQL to Athena exactly as written. The following example uses the `ath` catalog from the installation procedure.

```sql
FROM athena_query('ath', 'SELECT [1, 2, 3] AS list_value');
```

The following commands enable extension logging and inspect `duckdb_logs`. For Arrow results, a `fragment streamed` message records SQL pushed as a whole statement, and a `table scan streamed` message records a single-table read. For S3 result files, the corresponding messages are `fragment as csv` and `table scan as csv`. Reads ending in `LIMIT 0` request column types.

```sql
CALL enable_logging('athena', storage := 'memory');
SELECT message FROM duckdb_logs;
```