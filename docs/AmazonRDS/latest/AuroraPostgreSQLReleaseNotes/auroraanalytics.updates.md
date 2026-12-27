

# Aurora PostgreSQL analytics updates

The analytics feature in Aurora PostgreSQL lets you query Apache Iceberg and Apache Parquet data in your data lake directly from your Aurora PostgreSQL DB cluster, alongside your operational data. It is available on Aurora PostgreSQL 17.11 and higher, and 18.6 and higher. For more information, see [Querying Apache Iceberg and Parquet data directly in Aurora PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/query-iceberg-and-parquet-data.html) in the *Amazon Aurora User Guide*.

**Topics**
+ [PostgreSQL 18 versions](#auroraanalytics-version18)
+ [PostgreSQL 17 versions](#auroraanalytics-version17)

## PostgreSQL 18 versions
<a name="auroraanalytics-version18"></a>

**Topics**
+ [Analytics updates for Aurora PostgreSQL 18.7, December 23, 2026](#auroraanalytics-version18-187)

### Analytics updates for Aurora PostgreSQL 18.7, December 23, 2026
<a name="auroraanalytics-version18-187"></a>

These analytics updates are included in Aurora PostgreSQL 18.7.

**New features**
+ Added support for RANK window function in full query pushdown.

**Critical stability enhancements**
+ Fixed an issue where comparisons on bpchar values could return incorrect results.
+ Fixed an issue where a filter combining IS NULL or IS NOT NULL with another comparison could fail with the error message "operator does not exist" or return incorrect results when a foreign table query also reads a local table.
+ Fixed an issue where a filter that applies NOT inside a comparison or an IS [NOT] DISTINCT FROM expression could return incorrect rows when a foreign table query also reads a local table.
+ Fixed an issue where an IN list mixing numeric and real values could match rows that PostgreSQL does not match, returning incorrect results in a foreign table query.
+ Fixed an issue where a foreign table query that reads a local table could incorrectly return no rows when the query used ORDER BY with DESC and LIMIT.
+ Fixed an issue where a canceled foreign table query could appear to succeed while returning or saving incomplete results. Canceled queries now report an error and leave no partial data behind.
+ Fixed an issue where a foreign table query on an Iceberg table containing both position delete files and equality delete files could return rows that had already been deleted.
+ Fixed an issue where prepared statements with foreign tables did not reflect data changes.
+ Fixed an issue where MIN and MAX on text columns could return truncated values for strings longer than 8 characters in a foreign table query.
+ Fixed an issue where ROW\_NUMBER() over computed columns in a subquery could return the original column values instead of the computed values in a foreign table query.
+ Fixed an issue where a window frame defined as RANGE BETWEEN 0 PRECEDING AND 0 PRECEDING left out peer rows in a foreign table query.
+ Fixed an issue where zero decimal values stored as empty byte arrays in Parquet files could be read as negative values in a foreign table query.
+ Fixed an issue where a read from Amazon S3 that timed out could return empty values instead of an error in a foreign table query.

**General enhancements**
+ Fixed an issue where `CREATE FOREIGN TABLE ... (LIKE ...)` accepted unsupported column types, so later queries on the table failed with unclear errors. It now rejects them with the same error as an explicit column list.
+ Fixed an issue where canceling a foreign table query could have no effect, leaving the query running until it finished on its own. Cancellations and timeouts now stop these queries promptly.
+ Fixed an issue where a trigger function that joins a trigger transition table with a foreign table failed with an error.
+ Improved EXPLAIN output for a foreign table query to show the full operator entry under unsupported pushdown expressions.
+ Fixed an issue where casting a decimal value to a lower precision failed with an out-of-range error in a foreign table query, even when the rounded value fit.
+ Fixed an issue where a foreign table on a Parquet file with an empty MAP or LIST schema element failed with an internal error.
+ Fixed an issue where a large aggregation under memory pressure could cause unexpected restart.
+ Fixed an issue where a foreign table query that skipped Parquet files could leak file handles and connections.

## PostgreSQL 17 versions
<a name="auroraanalytics-version17"></a>

**Topics**
+ [Analytics updates for Aurora PostgreSQL 17.12, December 23, 2026](#auroraanalytics-version17-1712)

### Analytics updates for Aurora PostgreSQL 17.12, December 23, 2026
<a name="auroraanalytics-version17-1712"></a>

These analytics updates are included in Aurora PostgreSQL 17.12.

**New features**
+ Added support for RANK window function in full query pushdown.

**Critical stability enhancements**
+ Fixed an issue where comparisons on bpchar values could return incorrect results.
+ Fixed an issue where a filter combining IS NULL or IS NOT NULL with another comparison could fail with the error message "operator does not exist" or return incorrect results when a foreign table query also reads a local table.
+ Fixed an issue where a filter that applies NOT inside a comparison or an IS [NOT] DISTINCT FROM expression could return incorrect rows when a foreign table query also reads a local table.
+ Fixed an issue where an IN list mixing numeric and real values could match rows that PostgreSQL does not match, returning incorrect results in a foreign table query.
+ Fixed an issue where a foreign table query that reads a local table could incorrectly return no rows when the query used ORDER BY with DESC and LIMIT.
+ Fixed an issue where a canceled foreign table query could appear to succeed while returning or saving incomplete results. Canceled queries now report an error and leave no partial data behind.
+ Fixed an issue where a foreign table query on an Iceberg table containing both position delete files and equality delete files could return rows that had already been deleted.
+ Fixed an issue where prepared statements with foreign tables did not reflect data changes.
+ Fixed an issue where MIN and MAX on text columns could return truncated values for strings longer than 8 characters in a foreign table query.
+ Fixed an issue where ROW\_NUMBER() over computed columns in a subquery could return the original column values instead of the computed values in a foreign table query.
+ Fixed an issue where a window frame defined as RANGE BETWEEN 0 PRECEDING AND 0 PRECEDING left out peer rows in a foreign table query.
+ Fixed an issue where zero decimal values stored as empty byte arrays in Parquet files could be read as negative values in a foreign table query.
+ Fixed an issue where a read from Amazon S3 that timed out could return empty values instead of an error in a foreign table query.

**General enhancements**
+ Fixed an issue where canceling a foreign table query could have no effect, leaving the query running until it finished on its own. Cancellations and timeouts now stop these queries promptly.
+ Fixed an issue where a trigger function that joins a trigger transition table with a foreign table failed with an error.
+ Improved EXPLAIN output for a foreign table query to show the full operator entry under unsupported pushdown expressions.
+ Fixed an issue where casting a decimal value to a lower precision failed with an out-of-range error in a foreign table query, even when the rounded value fit.
+ Fixed an issue where a foreign table on a Parquet file with an empty MAP or LIST schema element failed with an internal error.
+ Fixed an issue where a large aggregation under memory pressure could cause unexpected restart.
+ Fixed an issue where a foreign table query that skipped Parquet files could leak file handles and connections.