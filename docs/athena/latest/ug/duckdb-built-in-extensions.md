

# Built-in extensions

Amazon Athena, powered by DuckDB includes a fixed set of built-in DuckDB extensions that are already installed and loaded. These extensions provide the file formats, catalog integration, and functions that your queries use. You cannot install or load other extensions. For the statements that Amazon Athena, powered by DuckDB does not support, see [How queries run](duckdb-sql-reference.md#athena-duckdb-sql-how-queries-run).

The following extensions are built in:

`core_functions`  
Provides the standard library of scalar and aggregate SQL functions, such as string, numeric, date, and list functions. For more information, see [Functions and operators in DuckDB](duckdb-functions.md).

`icu`  
Provides time zone conversions, collations, and the `TIMESTAMP WITH TIME ZONE` data type. The session time zone is fixed to UTC. For more information, see [Date and time functions and operators in DuckDB](duckdb-functions-date-time.md) and [Data types in DuckDB](duckdb-data-types.md).

`json`  
Provides the `JSON` data type and functions, reads JSON files with `read_json`, and writes results with `COPY ... TO`. For more information, see [JSON functions and operators in DuckDB](duckdb-functions-json.md) and [Table formats, file formats, and SerDes in DuckDB](duckdb-data-formats.md).

`parquet`  
Reads Apache Parquet files with `read_parquet`, provides Parquet metadata functions, and writes results with `COPY ... TO`. For more information, see [Table formats, file formats, and SerDes in DuckDB](duckdb-data-formats.md) and [Table functions in DuckDB](duckdb-functions-table.md).

`httpfs`  
Provides access to data in Amazon S3 by `s3://` path. It adds no functions of its own. For more information, see [Table formats, file formats, and SerDes in DuckDB](duckdb-data-formats.md).

`avro`  
Reads Apache Avro files with `read_avro`, provides `avro_metadata`, and writes results with `COPY ... TO`. For more information, see [Table formats, file formats, and SerDes in DuckDB](duckdb-data-formats.md) and [Table functions in DuckDB](duckdb-functions-table.md).

`nanoarrow`  
Reads Arrow IPC files with `read_arrow` and writes results with `COPY ... TO`. For more information, see [Table formats, file formats, and SerDes in DuckDB](duckdb-data-formats.md).

`iceberg`  
Provides access to Apache Iceberg tables with `iceberg_scan` and Iceberg metadata functions. For more information, see [Iceberg functions in DuckDB](duckdb-functions-iceberg.md) and [Table formats, file formats, and SerDes in DuckDB](duckdb-data-formats.md).

`glue`  
Provides access to tables in the AWS Glue Data Catalog with `hive_scan` and the `glue_*` partition and table functions. For more information, see [AWS Glue Data Catalog functions in DuckDB](duckdb-functions-glue.md) and [Work with the AWS Glue Data Catalog](duckdb-glue-catalog.md).