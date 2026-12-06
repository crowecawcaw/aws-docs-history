

# File reader functions

Use these functions to read Parquet, CSV, JSON, and Avro files in Amazon S3 as rows, or to read each file whole as one text or binary value.

You can also detect the format and column types of a CSV file before you read it. To list the files that a glob pattern matches, use the [`glob` table function](duckdb-functions-utility-file-listing.md#athena-duckdb-functions-utility-glob).

For a description of the sample tables and files that the examples on this page use, see [Table functions in DuckDB](duckdb-functions-table.md).

## `read_avro` function
<a name="athena-duckdb-functions-table-read-avro"></a>

Reads one or more Avro object container files and returns one row for each record, with one column for each field of the record schema. The function reads each Avro type as the matching type. For example, it reads `int` as `INTEGER`, `long` as `BIGINT`, `string` as `VARCHAR`, a nested record as a `STRUCT`, and an array as a list. A field whose type is a union with `null` can hold `NULL`.

Pass an Amazon S3 path, a path with wildcards, or a list of paths. When you read several files, the result has the columns of the first file. Directories in the form `{{key}}={{value}}` in the paths add a column for each key. To read the header of an Avro file instead of its records, use the [`avro_metadata` function](duckdb-functions-table-file-metadata.md#athena-duckdb-functions-table-avro-metadata).

### Syntax
<a name="athena-duckdb-functions-table-read-avro-syntax"></a>

```sql
read_avro({{path}} [, {{parameter}} := {{value}} [, ...] ])
```

### Arguments
<a name="athena-duckdb-functions-table-read-avro-arguments"></a>

The `read_avro` function takes the following arguments:

**{{path}}**  
The Amazon S3 location of the Avro files: a `VARCHAR` path that can contain wildcards, such as `*`, or a list of such paths (`VARCHAR[]`).

**{{filename}}**  
An option that adds a column with the path of the file that each row came from. It takes a `BOOLEAN` or `VARCHAR` value. With `true`, the function adds a `VARCHAR` column named `filename`. A `VARCHAR` value adds the same column with that name. This argument is optional.

**{{union\_by\_name}}**  
Not supported by `read_avro`. A call that sets it to `true` fails.

**{{hive\_partitioning}}**  
An option that controls whether the function adds a column for each `{{key}}={{value}}` directory in the paths, as a `BOOLEAN` value. With `true`, it adds these columns, and with `false`, it does not. By default, the function adds these columns when the paths contain such directories. This argument is optional.

**{{hive\_types}}**  
The types of the partition columns, as a `STRUCT` that maps partition column names to type names, such as `{'year': 'INTEGER'}`. This argument is optional.

**{{hive\_types\_autocast}}**  
An option that controls whether the function detects the types of partition values, as a `BOOLEAN` value. With `true` (the default), partition values that look like numbers or dates are read as numbers or dates. With `false`, they are read as `VARCHAR`. This argument is optional.

**{{schema}}**  
The columns to return and their types, as a `MAP`. Each key is either a field ID (`INTEGER`), to match the columns of the files by field ID, or a column name (`VARCHAR`), to match them by name. Each value is a `STRUCT` with the fields `name`, `type`, and `default_value`. This argument is optional.

**{{column\_statistics}}**  
The column statistics that the engine cannot read from the files, as a `MAP` from column name to a `MAP` of statistic names to values. The statistic names are `min`, `max`, `count`, `null_count`, and `distinct_count`. This argument is optional.

**{{allow\_empty}}**  
An option that controls what happens when no file matches `path`, as a `BOOLEAN` value. With `true`, the function returns no rows instead of an error. The default is `false`. This argument is optional.

**{{file\_row\_number}}**  
Not supported by `read_avro`. A call that sets it fails.

### Return type
<a name="athena-duckdb-functions-table-read-avro-return-type"></a>

A table with one column for each field of the Avro record schema, read as the matching types, such as `BIGINT` for `long` and `STRUCT` for a nested record. After these columns come the file name and partition columns that you ask for or that the paths provide.

### Examples
<a name="athena-duckdb-functions-table-read-avro-examples"></a>

The following SQL query reads an Avro file, the current manifest list of the Iceberg table `orders_iceberg`. Each record describes one manifest file of the table: the sequence number at which it was added, its length in bytes, and the number of rows that it added.

```sql
SELECT
    sequence_number,
    manifest_length,
    added_rows_count
FROM read_avro(
    's3://amzn-s3-demo-bucket/tables/orders_iceberg/metadata/snap-2323752575342560560-64614ed3-6f3b-4f64-b8f0-f49b1fdef438.avro'
)
ORDER BY sequence_number
```

The query returns the following results.


| sequence\_number | manifest\_length | added\_rows\_count | 
| --- | --- | --- | 
| `1` | `3444` | `2` | 
| `2` | `3431` | `1` | 

The following SQL query reads both manifest lists of the table with a wildcard. It sets `filename := true` to add a column with the path of each record's file, and then counts the distinct files and the records.

```sql
SELECT
    count(DISTINCT filename) AS files,
    count(*) AS records
FROM read_avro(
    's3://amzn-s3-demo-bucket/tables/orders_iceberg/metadata/snap-*.avro',
    filename := true
)
```

The query returns the following result.


| files | records | 
| --- | --- | 
| `2` | `3` | 

### Considerations
<a name="athena-duckdb-functions-table-read-avro-considerations"></a>

The columns come from the first file, so a column that only some of the files have can be left out of the result. The `read_avro` function does not support `union_by_name := true`, and a call that sets it fails.

## `read_blob` function
<a name="athena-duckdb-functions-table-read-blob"></a>

Reads one or more files and returns one row for each file. The `content` column holds the whole file as one `BLOB` value, `size` holds its size in bytes, `filename` holds its path, and `last_modified` holds the time it was last changed.

Pass an Amazon S3 path, a path with a wildcard such as `*`, or a list of paths. Unlike `read_text`, `read_blob` does not require the files to hold UTF-8 text, so you can read any file, such as a Parquet file.

### Syntax
<a name="athena-duckdb-functions-table-read-blob-syntax"></a>

```sql
read_blob({{path}})
```

### Arguments
<a name="athena-duckdb-functions-table-read-blob-arguments"></a>

The `read_blob` function takes the following argument:

**{{path}}**  
The file to read, as a `VARCHAR` Amazon S3 path that can contain wildcards, or a list of such paths (`VARCHAR[]`).

### Return type
<a name="athena-duckdb-functions-table-read-blob-return-type"></a>

A table with the columns `filename` (`VARCHAR`), `content` (`BLOB`), `size` (`BIGINT`), and `last_modified` (`TIMESTAMP WITH TIME ZONE`).

### Examples
<a name="athena-duckdb-functions-table-read-blob-examples"></a>

The following SQL query reads the data files of a Parquet table and returns their first four bytes. Every Parquet file starts with the same four bytes, `PAR1`.

```sql
SELECT DISTINCT
    left(CAST(content AS VARCHAR), 4) AS magic
FROM read_blob(
    's3://amzn-s3-demo-bucket/tables/sales_parquet/*'
)
```

The query returns the following result.


| magic | 
| --- | 
| `PAR1` | 

The following SQL query reads the files in one partition directory of the `sales_csv` table and checks that the `size` column equals the number of bytes in `content`.

```sql
SELECT
    count(*) > 0 AS has_files,
    bool_and(
        size = octet_length(content)
    ) AS size_is_byte_count
FROM read_blob(
    's3://amzn-s3-demo-bucket/tables/sales_csv/region=east/*'
)
```

The query returns the following result.


| has\_files | size\_is\_byte\_count | 
| --- | --- | 
| `true` | `true` | 

The following SQL query returns the data type of each column that `read_blob` returns.

```sql
SELECT
    typeof(filename) AS filename_type,
    typeof(content) AS content_type,
    typeof(size) AS size_type,
    typeof(last_modified) AS last_modified_type
FROM read_blob(
    's3://amzn-s3-demo-bucket/tables/sales_parquet/*'
)
LIMIT 1
```

The query returns the following result.


| filename\_type | content\_type | size\_type | last\_modified\_type | 
| --- | --- | --- | --- | 
| `VARCHAR` | `BLOB` | `BIGINT` | `TIMESTAMP WITH TIME ZONE` | 

### Considerations
<a name="athena-duckdb-functions-table-read-blob-considerations"></a>

To convert the content of a text file to `VARCHAR`, pass it to `decode`, or read the file with `read_text` instead.

## `read_csv` function
<a name="athena-duckdb-functions-table-read-csv"></a>

Reads one or more delimited text files, such as CSV files, and returns one row for each data line. Unless you set them yourself, `read_csv` detects the delimiter, the quote and escape characters, and the line ending from a sample of the data. In the same way, it detects a type for each column and whether the first line is a header.

Pass one Amazon S3 path, a glob pattern such as `'s3://amzn-s3-demo-bucket/orders/*.csv'`, or a list of paths and patterns. The files are read as one table. In a glob pattern, `*` matches any characters within one directory level, and `**` matches any number of directory levels. When the paths contain Hive-style `{{key}}={{value}}` directories, the function adds a column for each key, with the value from the directory name.

Use named parameters, written as `{{parameter}} := {{value}}`, to set options, including options that detection would otherwise choose. `read_csv_auto` takes the same arguments and returns the same result. To see what detection finds for a file without reading all of it, use the [`sniff_csv` function](#athena-duckdb-functions-table-sniff-csv).

### Syntax
<a name="athena-duckdb-functions-table-read-csv-syntax"></a>

```sql
read_csv({{path}} [, {{parameter}} := {{value}} [, ...] ])
```

### Arguments
<a name="athena-duckdb-functions-table-read-csv-arguments"></a>

The `read_csv` function takes the following arguments:

**{{path}}**  
The files to read, as a `VARCHAR` Amazon S3 path of a file or a glob pattern, or a `VARCHAR[]` list of such values, such as `['s3://amzn-s3-demo-bucket/a/*.csv', 's3://amzn-s3-demo-bucket/b/*.csv']`.

**{{header}}**  
An option that controls whether the first line of each file holds column names, as a `BOOLEAN` value. With `true`, the function reads the first line as column names, and with `false`, it reads the line as data. By default, the function detects this. This argument is optional.

**{{delim}}**  
The field delimiter, as a `VARCHAR` value, such as `','`, `'|'`, or `';'`. By default, it is detected. Other names for this parameter are `sep`, `delimiter`, and `separator`. This argument is optional.

**{{quote}}**  
The quote character, as a `VARCHAR` value, such as `'"'`. By default, it is detected. This argument is optional.

**{{escape}}**  
The character that escapes a quote character inside a quoted field, as a `VARCHAR` value. By default, it is detected. This argument is optional.

**{{new\_line}}**  
The line ending, as a `VARCHAR` value, such as `'\n'` or `'\r\n'`. By default, it is detected. This argument is optional.

**{{comment}}**  
The comment character, a `VARCHAR` value with one character, such as `'#'`. A line that starts with this character is skipped. On other lines, the character and the rest of the line are ignored, unless the character is inside a quoted field. By default, it is detected. This argument is optional.

**{{skip}}**  
The number of lines to skip at the start of each file, as a `BIGINT` value. This argument is optional.

**{{columns}}**  
The names and types of the columns, as a `STRUCT` that maps each column name to a type name, such as `{'order_id': 'INTEGER', 'amount': 'DECIMAL(10,2)'}`. The fields of each line are read into these columns in order, and column detection is turned off. This argument is optional.

**{{names}}**  
The column names to use, as a `VARCHAR[]` list. The function uses them in order instead of the names from the header line or the generated names. If the list is shorter than the number of columns, the other columns keep their names. Another name for this parameter is `column_names`. This argument is optional.

**{{types}}**  
The types of some or all columns, with detection choosing the rest. Pass a `STRUCT` that maps column names to type names, such as `{'amount': 'DECIMAL(10,2)'}`, or a `VARCHAR[]` list of type names in column order. Other names for this parameter are `dtypes` and `column_types`. This argument is optional.

**{{all\_varchar}}**  
An option that controls the types of the columns, as a `BOOLEAN` value. With `true`, the function reads every column as `VARCHAR`. This argument is optional.

**{{auto\_detect}}**  
An option that turns detection on or off, as a `BOOLEAN` value. The default is `true`. With `false`, you must give the columns in `columns`, and options that you do not set keep their defaults instead of being detected. This argument is optional.

**{{auto\_type\_candidates}}**  
The type names that detection can choose from, as a `VARCHAR[]` list, such as `['BIGINT', 'DOUBLE', 'VARCHAR']`. This argument is optional.

**{{sample\_size}}**  
The number of rows that detection reads, as a `BIGINT` value. A value of `-1` reads every row. This argument is optional.

**{{nullstr}}**  
The strings to read as `NULL`, as a `VARCHAR` value or a `VARCHAR[]` list of values, such as `'NA'` or `['NA', '']`. By default, an empty field is read as `NULL`. Another name for this parameter is `null`. This argument is optional.

**{{dateformat}}**  
The format of `DATE` values, as a `VARCHAR` format string, such as `'%m/%d/%Y'`. Another name for this parameter is `date_format`. This argument is optional.

**{{timestampformat}}**  
The format of `TIMESTAMP` values, as a `VARCHAR` format string, such as `'%Y-%m-%d %H:%M:%S'`. Another name for this parameter is `timestamp_format`. This argument is optional.

**{{decimal\_separator}}**  
The character between the whole and fractional parts of a number, as a `VARCHAR` value, such as `','`. The default is `'.'`. This argument is optional.

**{{thousands}}**  
The thousands separator in numbers, as a `VARCHAR` value, such as `'.'` together with `decimal_separator := ','`. This argument is optional.

**{{normalize\_names}}**  
An option that controls whether the function changes the column names from the header line into lowercase identifiers. It takes a `BOOLEAN` value. With `true`, spaces at the start and end are removed, and each run of spaces inside the name becomes one underscore. Other characters that are not letters, digits, or underscores are removed. A name that starts with a digit, or that is one of many SQL keywords, gets an underscore in front. These keywords include `name`, `value`, `year`, and `order`. For example, a header `Name` becomes the column `_name`. This argument is optional.

**{{null\_padding}}**  
An option that controls how the function reads a line that has fewer fields than the other lines, as a `BOOLEAN` value. With `true`, it reads such a line with `NULL` for the missing fields. This argument is optional.

**{{ignore\_errors}}**  
An option that controls how the function handles errors in the data, as a `BOOLEAN` value. With `true`, it skips lines whose fields cannot be read or converted to the column types, instead of failing the query. This argument is optional.

**{{max\_line\_size}}**  
The longest line, in bytes, that the function reads, as a `BIGINT` value. A longer line fails the query. Another name for this parameter is `maximum_line_size`. This argument is optional.

**{{compression}}**  
The compression of the files, as a `VARCHAR` value: `'auto'` (the default), `'none'`, `'gzip'`, or `'zstd'`. With `'auto'`, the function detects the compression from the file name extension, such as `.gz`. This argument is optional.

**{{encoding}}**  
The character encoding of the files, as a `VARCHAR` value, such as `'utf-8'` (the default), `'latin-1'`, or `'utf-16'`. This argument is optional.

**{{filename}}**  
An option that adds a column with the path of the file that each row came from. It takes a `BOOLEAN` or `VARCHAR` value. With `true`, the function adds a `VARCHAR` column named `filename`. A `VARCHAR` value adds the same column with that name. This argument is optional.

**{{hive\_partitioning}}**  
An option that controls whether the function adds a column for each `{{key}}={{value}}` directory in the paths, as a `BOOLEAN` value. With `true`, it adds these columns, and with `false`, it does not. By default, the function adds these columns when the paths contain such directories. This argument is optional.

**{{hive\_types}}**  
The types of the partition columns, as a `STRUCT` that maps partition column names to type names, such as `{'year': 'INTEGER'}`. This argument is optional.

**{{hive\_types\_autocast}}**  
An option that controls whether the function detects the types of partition values, as a `BOOLEAN` value. With `true` (the default), partition values that can be read as a date, a timestamp, or a whole number are read as `DATE`, `TIMESTAMP`, or `BIGINT`. Other values are read as `VARCHAR`. With `false`, they are read as `VARCHAR`. This argument is optional.

**{{union\_by\_name}}**  
An option that controls how the function matches the columns of different files, as a `BOOLEAN` value. With `true`, it matches them by name instead of by position, and fills a column that a file does not have with `NULL`. This argument is optional.

**{{allow\_quoted\_nulls}}**  
An option that controls whether a quoted value can be read as `NULL`, as a `BOOLEAN` value. With `true` (the default), a quoted value that matches `nullstr`, such as `""` for an empty string, is read as `NULL`. With `false`, quoted values are never read as `NULL`. This argument is optional.

### Return type
<a name="athena-duckdb-functions-table-read-csv-return-type"></a>

A table with one column for each field in the files, followed by the file name and partition columns that you ask for or that the paths provide. Detection gives each column a type such as `BIGINT`, `DOUBLE`, `DATE`, `TIMESTAMP`, or `VARCHAR`. Without a header line, the columns are named `column0`, `column1`, and so on.

### Examples
<a name="athena-duckdb-functions-table-read-csv-examples"></a>

The following SQL query reads the CSV files in one partition directory. The files have no header line, so `read_csv` names the columns `column0`, `column1`, and `column2`, and the query renames them with `AS`. The `region` column comes from the `region=east` directory name.

```sql
SELECT
    column0 AS order_id,
    column1 AS customer,
    column2 AS amount,
    region
FROM read_csv(
    's3://amzn-s3-demo-bucket/tables/sales_csv/region=east/*'
)
ORDER BY column0
```

The query returns the following results.


| order\_id | customer | amount | region | 
| --- | --- | --- | --- | 
| `1` | `alice` | `120.5` | `east` | 
| `3` | `carol` | `42.25` | `east` | 

The following SQL query names the columns and sets their types with `columns`, so `amount` is read as `DECIMAL(10,2)` instead of the detected `DOUBLE`.

```sql
SELECT
    order_id,
    customer,
    amount,
    typeof(amount) AS amount_type
FROM read_csv('s3://amzn-s3-demo-bucket/tables/sales_csv/region=east/*',
    header := false,
    columns := {
        'order_id': 'INTEGER', 'customer': 'VARCHAR',
        'amount': 'DECIMAL(10,2)'
    })
ORDER BY order_id
```

The query returns the following results.


| order\_id | customer | amount | amount\_type | 
| --- | --- | --- | --- | 
| `1` | `alice` | `120.50` | `DECIMAL(10,2)` | 
| `3` | `carol` | `42.25` | `DECIMAL(10,2)` | 

The following SQL query reads every partition directory with one glob pattern and names the columns with `names`. It returns the number of orders and the total amount for each value of the `region` partition column.

```sql
SELECT region, count(*) AS orders, sum(amount) AS total
FROM read_csv('s3://amzn-s3-demo-bucket/tables/sales_csv/*/*',
    header := false,
    names := ['order_id', 'customer', 'amount'])
GROUP BY region
ORDER BY region
```

The query returns the following results.


| region | orders | total | 
| --- | --- | --- | 
| `east` | `2` | `162.75` | 
| `north` | `1` | `310.0` | 
| `west` | `1` | `75.0` | 

### Considerations
<a name="athena-duckdb-functions-table-read-csv-considerations"></a>

`read_csv` detects whether the first line is a header line. If detection gets this wrong, set `header`. A file without a header line gets the column names `column0`, `column1`, and so on. To choose the column names, set `names` or `columns`.

When you set `nullstr`, an empty field is no longer read as `NULL`. To keep that, list the empty string as well, for example `nullstr := ['NA', '']`.

If no file matches `path`, the query fails.

These reads do not go through the AWS Glue Data Catalog, so AWS Glue and Lake Formation permissions do not apply to them. Your IAM permissions for Amazon S3 do. For more information about these permissions, see [Reading files by Amazon S3 path](duckdb-permissions.md#athena-duckdb-permissions-reading-files-by-amazon-s3-path).

A view cannot call `read_csv`. For more information about what a view can read, see [What a view can read](duckdb-views.md#athena-duckdb-views-what-a-view-can-read).

## `read_json` function
<a name="athena-duckdb-functions-table-read-json"></a>

Reads one or more JSON files and returns one row for each top-level JSON object, with one column for each key. The `read_json` function detects the layout of the files, the keys, and a type for each key, including `STRUCT` types for nested objects and list types for arrays.

The files can hold newline-delimited JSON, with one object on each line, as in the files of a Hive JSON table. They can also hold a top-level JSON array whose elements become the rows, or JSON values in any layout, such as one object written over many lines. Pass one Amazon S3 path, a glob pattern, or a list of paths and patterns. The files are read as one table, and Hive-style `{{key}}={{value}}` directories in the paths add a column for each key, as with `read_csv`.

`read_json_auto` takes the same arguments and returns the same result. `read_ndjson` reads newline-delimited JSON only. To get each object as one `JSON` value instead of as columns, use the [`read_json_objects` function](#athena-duckdb-functions-table-read-json-objects).

### Syntax
<a name="athena-duckdb-functions-table-read-json-syntax"></a>

```sql
read_json({{path}} [, {{parameter}} := {{value}} [, ...] ])
```

### Arguments
<a name="athena-duckdb-functions-table-read-json-arguments"></a>

The `read_json` function takes the following arguments:

**{{path}}**  
The files to read, as a `VARCHAR` Amazon S3 path of a file or a glob pattern, or a `VARCHAR[]` list of such values.

**{{columns}}**  
The keys to read and their types, as a `STRUCT` that maps each key to a type name, such as `{'order_id': 'INTEGER', 'amount': 'DECIMAL(10,2)'}`. The function returns only these columns, with these types, and does not detect others. This argument is optional.

**{{format}}**  
The layout of the files, as a `VARCHAR` value. The default, `'auto'`, detects the layout. With `'newline_delimited'` (or `'nd'`), the files hold one JSON value on each line. With `'array'`, they hold a top-level JSON array whose elements are the rows. With `'unstructured'`, they hold JSON values in any layout. This argument is optional.

**{{records}}**  
An option that controls whether each object is split into columns: `'auto'` (the default), `true`, or `false`. With `true`, each object becomes a row with a column for each key. With `false`, each value is returned whole in one column named `json`. This argument is optional.

**{{auto\_detect}}**  
An option that turns detection on or off, as a `BOOLEAN` value. The default is `true`. With `false`, you must give the columns in `columns`. This argument is optional.

**{{sample\_size}}**  
The number of JSON values that detection reads, as a `BIGINT` value. A value of `-1` reads every value. This argument is optional.

**{{maximum\_depth}}**  
The number of nesting levels that detection gives types to, as a `BIGINT` value. Values nested deeper are returned as `JSON`. For example, `maximum_depth := 1` returns every column as `JSON`. This argument is optional.

**{{dateformat}}**  
The format of `DATE` values in strings, as a `VARCHAR` format string, such as `'%m/%d/%Y'`. Another name for this parameter is `date_format`. This argument is optional.

**{{timestampformat}}**  
The format of `TIMESTAMP` values in strings, as a `VARCHAR` format string, such as `'%Y-%m-%d %H:%M:%S'`. Another name for this parameter is `timestamp_format`. This argument is optional.

**{{ignore\_errors}}**  
An option that controls how the function handles errors in the data, as a `BOOLEAN` value. With `true`, a line of newline-delimited JSON that is not valid JSON becomes a row of `NULL` values instead of failing the query. With `true`, a value that cannot be converted to its column type also becomes `NULL`. In the other layouts, JSON that is not valid still fails the query. This argument is optional.

**{{case\_insensitive\_keys}}**  
An option that controls how the function reads keys that differ only in case, as a `BOOLEAN` value. With `true`, such keys, for example `ID` and `id`, are read into one column. This argument is optional.

**{{convert\_strings\_to\_integers}}**  
An option that controls the type that detection gives to strings that hold whole numbers, as a `BOOLEAN` value. With `true`, string values that hold whole numbers, such as `"12"`, are detected as `BIGINT` instead of `VARCHAR`. This argument is optional.

**{{compression}}**  
The compression of the files, as a `VARCHAR` value: `'auto'` (the default), `'none'`, `'gzip'`, or `'zstd'`. With `'auto'`, the function detects the compression from the file name extension, such as `.gz`. This argument is optional.

**{{maximum\_object\_size}}**  
The largest size, in bytes, of one JSON value, as a `UINTEGER` value. The default is `16777216` (16 MB). A JSON value that is larger fails the query. You can raise this limit, but a value smaller than the default has no effect. This argument is optional.

**{{filename}}**  
An option that adds a column with the path of the file that each row came from. It takes a `BOOLEAN` or `VARCHAR` value. With `true`, the function adds a `VARCHAR` column named `filename`. A `VARCHAR` value adds the same column with that name. This argument is optional.

**{{hive\_partitioning}}**  
An option that controls whether the function adds a column for each `{{key}}={{value}}` directory in the paths, as a `BOOLEAN` value. With `true`, it adds these columns, and with `false`, it does not. By default, the function adds these columns when the paths contain such directories. This argument is optional.

**{{hive\_types}}**  
The types of the partition columns, as a `STRUCT` that maps partition column names to type names, such as `{'year': 'INTEGER'}`. This argument is optional.

**{{hive\_types\_autocast}}**  
An option that controls whether the function detects the types of partition values, as a `BOOLEAN` value. With `true` (the default), partition values that can be read as a date, a timestamp, or a whole number are read as `DATE`, `TIMESTAMP`, or `BIGINT`. Other values are read as `VARCHAR`. With `false`, they are read as `VARCHAR`. This argument is optional.

**{{union\_by\_name}}**  
An option that controls how the function combines files that have different keys, as a `BOOLEAN` value. With `true`, it combines their keys, and fills a column that a file does not have with `NULL`. This argument is optional.

### Return type
<a name="athena-duckdb-functions-table-read-json-return-type"></a>

A table with one column for each key of the JSON objects, followed by the file name and partition columns that you ask for or that the paths provide. Detection gives each column a type such as `BIGINT`, `DOUBLE`, `VARCHAR`, `BOOLEAN`, `DATE`, `TIMESTAMP`, a `STRUCT`, or a list type such as `VARCHAR[]`. A key whose values have different types, such as a number in one object and a string in another, gets the type `JSON`.

### Examples
<a name="athena-duckdb-functions-table-read-json-examples"></a>

The following SQL query reads the newline-delimited JSON files of a Hive JSON table. Each key becomes a column.

```sql
SELECT order_id, customer, amount
FROM read_json(
    's3://amzn-s3-demo-bucket/tables/sales_json/*'
)
ORDER BY order_id
```

The query returns the following results.


| order\_id | customer | amount | 
| --- | --- | --- | 
| `1` | `alice` | `120.5` | 
| `2` | `bob` | `75.0` | 

The following SQL query sets the columns and their types with `columns`, so `amount` is read as `DECIMAL(10,2)` instead of the detected `DOUBLE`.

```sql
SELECT order_id, amount, typeof(amount) AS amount_type
FROM read_json('s3://amzn-s3-demo-bucket/tables/sales_json/*',
    columns := {
        'order_id': 'INTEGER', 'customer': 'VARCHAR',
        'amount': 'DECIMAL(10,2)'
    })
ORDER BY order_id
```

The query returns the following results.


| order\_id | amount | amount\_type | 
| --- | --- | --- | 
| `1` | `120.50` | `DECIMAL(10,2)` | 
| `2` | `75.00` | `DECIMAL(10,2)` | 

The following SQL query reads the metadata file of the Iceberg table `orders_iceberg` and returns two of its fields. The metadata file is a JSON document that holds one object. To select a key that contains a hyphen, such as `format-version`, put the key in double quotes. The result shows that the table uses format version 2 and has two snapshots.

```sql
SELECT
    "format-version" AS format_version,
    len(snapshots) AS snapshot_count
FROM read_json(
    's3://amzn-s3-demo-bucket/tables/orders_iceberg/metadata/00003-7f27ce45-a215-4b96-aa29-cfc276a81182.metadata.json'
)
```

The query returns the following result.


| format\_version | snapshot\_count | 
| --- | --- | 
| `2` | `2` | 

### Considerations
<a name="athena-duckdb-functions-table-read-json-considerations"></a>

Detection reads a sample of the JSON values. If a key first appears after the sample, a query that reads every column, such as `SELECT *`, fails. A query that reads only some of the columns ignores the key. To read it, list the key in `columns`, or raise `sample_size`.

Keys are case-sensitive by default, so `ID` and `id` become two columns, and the second one gets a suffix, such as `id_1`. To read them into one column, set `case_insensitive_keys := true`.

These reads do not go through the AWS Glue Data Catalog, so AWS Glue and Lake Formation permissions do not apply to them. Your IAM permissions for Amazon S3 do. For more information about these permissions, see [Reading files by Amazon S3 path](duckdb-permissions.md#athena-duckdb-permissions-reading-files-by-amazon-s3-path).

A view cannot call `read_json`. For more information about what a view can read, see [What a view can read](duckdb-views.md#athena-duckdb-views-what-a-view-can-read).

## `read_json_objects` function
<a name="athena-duckdb-functions-table-read-json-objects"></a>

Returns one row for each top-level JSON value in the files, in a single column named `json` of type `JSON`. Unlike `read_json`, it does not split objects into columns or detect types, so objects with different keys can share the files. To read fields, use the JSON functions and operators on the `json` column, such as `->>` and `json_extract`.

It detects the layout of the files: newline-delimited JSON, a top-level JSON array whose elements become the rows, or JSON values in any layout. The `read_json_objects_auto` function takes the same arguments and returns the same result, and `read_ndjson_objects` reads newline-delimited JSON only.

### Syntax
<a name="athena-duckdb-functions-table-read-json-objects-syntax"></a>

```sql
read_json_objects({{path}} [, {{parameter}} := {{value}} [, ...] ])
```

### Arguments
<a name="athena-duckdb-functions-table-read-json-objects-arguments"></a>

The `read_json_objects` function takes the following arguments:

**{{path}}**  
The files to read, as a `VARCHAR` Amazon S3 path of a file or a glob pattern, or a `VARCHAR[]` list of such values.

**{{format}}**  
The layout of the files, as a `VARCHAR` value: `'auto'` (the default), `'newline_delimited'` (or `'nd'`), `'array'`, or `'unstructured'`, as for `read_json`. This argument is optional.

**{{ignore\_errors}}**  
An option that controls how the function handles errors in the data, as a `BOOLEAN` value. With `true`, a line that is not valid JSON returns `NULL` instead of failing the query. This argument is optional.

**{{compression}}**  
The compression of the files, as a `VARCHAR` value: `'auto'` (the default), `'none'`, `'gzip'`, or `'zstd'`. With `'auto'`, the function detects the compression from the file name extension. This argument is optional.

**{{maximum\_object\_size}}**  
The largest size, in bytes, of one JSON value, as a `UINTEGER` value. The default is `16777216` (16 MB). A JSON value that is larger fails the query. You can raise this limit, but a value smaller than the default has no effect. This argument is optional.

**{{filename}}**  
An option that adds a column with the path of the file that each row came from. It takes a `BOOLEAN` or `VARCHAR` value. With `true`, the function adds a `VARCHAR` column named `filename`. A `VARCHAR` value adds the same column with that name. This argument is optional.

**{{hive\_partitioning}}**  
An option that controls whether the function adds a column for each `{{key}}={{value}}` directory in the paths, as a `BOOLEAN` value. With `true`, it adds these columns, and with `false`, it does not. By default, the function adds these columns when the paths contain such directories. This argument is optional.

### Return type
<a name="athena-duckdb-functions-table-read-json-objects-return-type"></a>

A table with a column named `json` of type `JSON`, followed by the file name and partition columns that you ask for or that the paths provide.

### Examples
<a name="athena-duckdb-functions-table-read-json-objects-examples"></a>

The following SQL query reads each JSON object whole and extracts two fields with the `->>` operator.

```sql
SELECT
    CAST(json ->> 'order_id' AS INTEGER) AS order_id,
    json ->> 'customer' AS customer
FROM read_json_objects(
    's3://amzn-s3-demo-bucket/tables/sales_json/*'
)
ORDER BY order_id
```

The query returns the following results.


| order\_id | customer | 
| --- | --- | 
| `1` | `alice` | 
| `2` | `bob` | 

The following SQL query counts all objects and the objects that have a `discount` key. No object has that key, so `->>` returns `NULL` for every row and the second count is `0`.

```sql
SELECT
    count(*) AS orders,
    count(json ->> 'discount') AS orders_with_discount
FROM read_json_objects(
    's3://amzn-s3-demo-bucket/tables/sales_json/*'
)
```

The query returns the following result.


| orders | orders\_with\_discount | 
| --- | --- | 
| `2` | `0` | 

### Considerations
<a name="athena-duckdb-functions-table-read-json-objects-considerations"></a>

A key that an object does not have returns `NULL` from `->>`, so you can read files whose objects have different keys without errors.

## `read_ndjson` function
<a name="athena-duckdb-functions-table-read-ndjson"></a>

Reads files that hold one JSON value on each line, such as the files of a Hive JSON table. It returns one row for each line, with a column for each key. It works like `read_json` with `format := 'newline_delimited'`, and it takes the same path argument and named parameters as `read_json`.

`read_ndjson_auto` takes the same arguments and returns the same result. For more information about the named parameters, see [`read_json` function](#athena-duckdb-functions-table-read-json).

### Syntax
<a name="athena-duckdb-functions-table-read-ndjson-syntax"></a>

```sql
read_ndjson({{path}} [, {{parameter}} := {{value}} [, ...] ])
```

### Arguments
<a name="athena-duckdb-functions-table-read-ndjson-arguments"></a>

The `read_ndjson` function takes the following arguments:

**{{path}}**  
The files to read, as a `VARCHAR` Amazon S3 path of a file or a glob pattern, or a `VARCHAR[]` list of such values.

**{{parameter}}**  
A named parameter, written as `{{parameter}} := {{value}}`. It can be any named parameter of `read_json`, such as `columns`, `ignore_errors`, or `sample_size`. This argument is optional.

### Return type
<a name="athena-duckdb-functions-table-read-ndjson-return-type"></a>

A table with one column for each key of the JSON objects, as for `read_json`. Detection gives each column a type such as `BIGINT`, `DOUBLE`, `VARCHAR`, or a `STRUCT`.

### Examples
<a name="athena-duckdb-functions-table-read-ndjson-examples"></a>

The following SQL query reads the newline-delimited JSON files of a Hive JSON table.

```sql
SELECT order_id, customer, amount
FROM read_ndjson(
    's3://amzn-s3-demo-bucket/tables/sales_json/*'
)
ORDER BY order_id
```

The query returns the following results.


| order\_id | customer | amount | 
| --- | --- | --- | 
| `1` | `alice` | `120.5` | 
| `2` | `bob` | `75.0` | 

The following SQL query counts the lines, one for each JSON object.

```sql
SELECT count(*) AS orders
FROM read_ndjson(
    's3://amzn-s3-demo-bucket/tables/sales_json/*'
)
```

The query returns the following result.


| orders | 
| --- | 
| `2` | 

### Considerations
<a name="athena-duckdb-functions-table-read-ndjson-considerations"></a>

`read_ndjson` does not look for a top-level JSON array. A file that holds one array on one line, even an array of objects, is read as one value. The result is one row with a single column named `json` that holds the whole array as a list. An array written over several lines fails the query, because each line must be a complete JSON value. To read the elements as rows, use the [`read_json` function](#athena-duckdb-functions-table-read-json).

## `read_ndjson_objects` function
<a name="athena-duckdb-functions-table-read-ndjson-objects"></a>

Returns one row for each line of the files, with the JSON value on that line in a single column named `json` of type `JSON`. It works like `read_json_objects` with `format := 'newline_delimited'`, and it takes the same arguments as `read_json_objects`.

For more information about the arguments, see [`read_json_objects` function](#athena-duckdb-functions-table-read-json-objects).

### Syntax
<a name="athena-duckdb-functions-table-read-ndjson-objects-syntax"></a>

```sql
read_ndjson_objects({{path}} [, {{parameter}} := {{value}}
    [, ...] ])
```

### Arguments
<a name="athena-duckdb-functions-table-read-ndjson-objects-arguments"></a>

The `read_ndjson_objects` function takes the following arguments:

**{{path}}**  
The files to read, as a `VARCHAR` Amazon S3 path of a file or a glob pattern, or a `VARCHAR[]` list of such values.

**{{parameter}}**  
A named parameter, written as `{{parameter}} := {{value}}`. It can be any named parameter of `read_json_objects`, such as `ignore_errors` or `compression`. This argument is optional.

### Return type
<a name="athena-duckdb-functions-table-read-ndjson-objects-return-type"></a>

A table with a column named `json` of type `JSON`, as for `read_json_objects`.

### Examples
<a name="athena-duckdb-functions-table-read-ndjson-objects-examples"></a>

The following SQL query reads each line as a `JSON` value and extracts the `amount` field as a `DOUBLE`.

```sql
SELECT
    json ->> 'customer' AS customer,
    CAST(json -> 'amount' AS DOUBLE) AS amount
FROM read_ndjson_objects(
    's3://amzn-s3-demo-bucket/tables/sales_json/*'
)
ORDER BY customer
```

The query returns the following results.


| customer | amount | 
| --- | --- | 
| `alice` | `120.5` | 
| `bob` | `75.0` | 

### Considerations
<a name="athena-duckdb-functions-table-read-ndjson-objects-considerations"></a>

A file that holds one top-level JSON array on one line returns one row, with the whole array as one `JSON` value. An array written over several lines fails the query, because each line must be a complete JSON value. To get the elements as rows, use the [`read_json_objects` function](#athena-duckdb-functions-table-read-json-objects).

## `read_parquet` function
<a name="athena-duckdb-functions-table-read-parquet"></a>

Reads one or more Apache Parquet files and returns their rows, with the column names and types that are stored in the files. Nothing is detected from the data, because a Parquet file records its own schema.

Pass one Amazon S3 path, a glob pattern such as `'s3://amzn-s3-demo-bucket/orders/*.parquet'`, or a list of paths and patterns. The files are read as one table. By default, the columns come from the first file, and every other file must have those columns. To combine files whose columns differ, set `union_by_name := true`. Hive-style `{{key}}={{value}}` directories in the paths add a column for each key, as with `read_csv`.

`parquet_scan` is an alias of `read_parquet`.

### Syntax
<a name="athena-duckdb-functions-table-read-parquet-syntax"></a>

```sql
read_parquet({{path}} [, {{parameter}} := {{value}} [, ...] ])
```

### Arguments
<a name="athena-duckdb-functions-table-read-parquet-arguments"></a>

The `read_parquet` function takes the following arguments:

**{{path}}**  
The files to read, as a `VARCHAR` Amazon S3 path of a file or a glob pattern, or a `VARCHAR[]` list of such values.

**{{binary\_as\_string}}**  
An option that controls how the function reads Parquet binary columns that have no string annotation, as a `BOOLEAN` value. With `true`, it reads them as `VARCHAR` instead of `BLOB`. This argument is optional.

**{{filename}}**  
An option that adds a column with the path of the file that each row came from. It takes a `BOOLEAN` or `VARCHAR` value. With `true`, the function adds a `VARCHAR` column named `filename`. A `VARCHAR` value adds the same column with that name. This argument is optional.

**{{file\_row\_number}}**  
An option that adds a column with the position of each row in its file, as a `BOOLEAN` value. With `true`, the function adds a `BIGINT` column named `file_row_number`. The positions start at `0`. This argument is optional.

**{{hive\_partitioning}}**  
An option that controls whether the function adds a column for each `{{key}}={{value}}` directory in the paths, as a `BOOLEAN` value. With `true`, it adds these columns, and with `false`, it does not. By default, the function adds these columns when the paths contain such directories. This argument is optional.

**{{hive\_types}}**  
The types of the partition columns, as a `STRUCT` that maps partition column names to type names, such as `{'year': 'INTEGER'}`. This argument is optional.

**{{hive\_types\_autocast}}**  
An option that controls whether the function detects the types of partition values, as a `BOOLEAN` value. With `true` (the default), partition values that can be read as a date, a timestamp, or a whole number are read as `DATE`, `TIMESTAMP`, or `BIGINT`. Other values are read as `VARCHAR`. With `false`, they are read as `VARCHAR`. This argument is optional.

**{{union\_by\_name}}**  
An option that controls how the function combines files whose columns differ, as a `BOOLEAN` value. With `true`, it returns every column of every file, and fills a column that a file does not have with `NULL`. This argument is optional.

### Return type
<a name="athena-duckdb-functions-table-read-parquet-return-type"></a>

A table with the columns stored in the Parquet files, with types such as `INTEGER`, `BIGINT`, `DECIMAL`, `DOUBLE`, `VARCHAR`, `DATE`, `TIMESTAMP`, and `BLOB`. After these columns come the file name, row number, and partition columns that you ask for or that the paths provide.

### Examples
<a name="athena-duckdb-functions-table-read-parquet-examples"></a>

The following SQL query reads the Parquet files of a Hive table and returns the orders for one region. One order has no amount, so its `amount` is `NULL`.

```sql
SELECT order_id, customer, amount
FROM read_parquet(
    's3://amzn-s3-demo-bucket/tables/sales_parquet/*'
)
WHERE region = 'east'
ORDER BY order_id
```

The query returns the following results.


| order\_id | customer | amount | 
| --- | --- | --- | 
| `1` | `alice` | `120.50` | 
| `3` | `carol` | `42.25` | 
| `6` | `frank` | `NULL` | 

The following SQL query counts the orders and adds up the amounts for each region. `sum` skips the `NULL` amount.

```sql
SELECT region, count(*) AS orders, sum(amount) AS total
FROM read_parquet(
    's3://amzn-s3-demo-bucket/tables/sales_parquet/*'
)
GROUP BY region
ORDER BY region
```

The query returns the following results.


| region | orders | total | 
| --- | --- | --- | 
| `east` | `3` | `162.75` | 
| `north` | `1` | `310.00` | 
| `west` | `2` | `93.75` | 

### Considerations
<a name="athena-duckdb-functions-table-read-parquet-considerations"></a>

By default, the result has the columns of the first file, and the columns of each other file are matched to them by name. If another file does not have one of those columns, the query fails. A column that only other files have is left out of the result without an error. To read every column of every file, set `union_by_name := true`.

You can also read a Parquet file by putting its quoted Amazon S3 path in place of a table name, as in `FROM 's3://amzn-s3-demo-bucket/data/orders.parquet'`. To set options, such as `filename` or `union_by_name`, call `read_parquet` instead. For more information about the sources that a `FROM` clause can read, see [`FROM` clause](duckdb-statement-select-from.md).

These reads do not go through the AWS Glue Data Catalog, so AWS Glue and Lake Formation permissions do not apply to them. Your IAM permissions for Amazon S3 do. For more information about these permissions, see [Reading files by Amazon S3 path](duckdb-permissions.md#athena-duckdb-permissions-reading-files-by-amazon-s3-path).

A view cannot call `read_parquet`. For more information about what a view can read, see [What a view can read](duckdb-views.md#athena-duckdb-views-what-a-view-can-read).

## `read_text` function
<a name="athena-duckdb-functions-table-read-text"></a>

Reads one or more files as text and returns one row for each file. The `content` column holds the whole file as one `VARCHAR` value, `size` holds its size in bytes, `filename` holds its path, and `last_modified` holds the time it was last changed.

Pass an Amazon S3 path, a path with a wildcard such as `*`, or a list of paths. To split the content into lines or fields, combine `read_text` with string functions such as `string_split`. For more information about string functions, see [String functions and operators in DuckDB](duckdb-functions-string.md).

### Syntax
<a name="athena-duckdb-functions-table-read-text-syntax"></a>

```sql
read_text({{path}})
```

### Arguments
<a name="athena-duckdb-functions-table-read-text-arguments"></a>

The `read_text` function takes the following argument:

**{{path}}**  
The file to read, as a `VARCHAR` Amazon S3 path that can contain wildcards, or a list of such paths (`VARCHAR[]`).

### Return type
<a name="athena-duckdb-functions-table-read-text-return-type"></a>

A table with the columns `filename` (`VARCHAR`), `content` (`VARCHAR`), `size` (`BIGINT`), and `last_modified` (`TIMESTAMP WITH TIME ZONE`).

### Examples
<a name="athena-duckdb-functions-table-read-text-examples"></a>

The following SQL query reads the files in one partition directory of the `sales_csv` table and returns one row for each line of their content. The expression `chr(10)` returns the newline character. The `rtrim` function removes the newline at the end of each file, and `string_split` splits the rest of the content at each newline.

```sql
SELECT line
FROM (
    SELECT
        unnest(
            string_split(
                rtrim(content, chr(10)), chr(10)
            )
        ) AS line
    FROM read_text(
        's3://amzn-s3-demo-bucket/tables/sales_csv/region=east/*'
    )
)
ORDER BY line
```

The query returns the following results.


| line | 
| --- | 
| `1,alice,120.5` | 
| `3,carol,42.25` | 

The following SQL query returns the data type of each column that `read_text` returns.

```sql
SELECT
    typeof(filename) AS filename_type,
    typeof(content) AS content_type,
    typeof(size) AS size_type,
    typeof(last_modified) AS last_modified_type
FROM read_text(
    's3://amzn-s3-demo-bucket/tables/sales_csv/region=east/*'
)
LIMIT 1
```

The query returns the following result.


| filename\_type | content\_type | size\_type | last\_modified\_type | 
| --- | --- | --- | --- | 
| `VARCHAR` | `VARCHAR` | `BIGINT` | `TIMESTAMP WITH TIME ZONE` | 

### Considerations
<a name="athena-duckdb-functions-table-read-text-considerations"></a>

Each file must contain valid UTF-8 text. If a file does not, the query fails. To read binary files, use the [`read_blob` function](#athena-duckdb-functions-table-read-blob).

## `sniff_csv` function
<a name="athena-duckdb-functions-table-sniff-csv"></a>

Reads the start of one delimited text file and returns one row that describes it. The row gives the delimiter, the quote and escape characters, the line ending, the comment character, and the number of lines skipped. It also shows whether the file has a header line, and gives the columns, their types, and the date and timestamp formats. These are the options that `read_csv` detects for the same file.

Pass any CSV parameter of `read_csv` to set that option yourself. `sniff_csv` then detects only the rest, and the `UserArguments` column lists what you set. If you set `columns` and its types differ from the detected types, or the file has a header line whose names differ from the names in `columns`, the query fails. To get a row anyway, set `force_match := false`. The `Prompt` column holds a `read_csv` call with every option written out, which you can reuse to read the file without detection.

### Syntax
<a name="athena-duckdb-functions-table-sniff-csv-syntax"></a>

```sql
sniff_csv({{path}} [, {{parameter}} := {{value}} [, ...] ])
```

### Arguments
<a name="athena-duckdb-functions-table-sniff-csv-arguments"></a>

The `sniff_csv` function takes the following arguments:

**{{path}}**  
The file to read, as a `VARCHAR` Amazon S3 path of one file or a glob pattern that matches one file.

**{{parameter}}**  
A CSV parameter of `read_csv`, such as `delim`, `header`, `names`, or `sample_size`, written as `{{parameter}} := {{value}}`. For more information about these parameters, see [`read_csv` function](#athena-duckdb-functions-table-read-csv). This argument is optional.

### Return type
<a name="athena-duckdb-functions-table-sniff-csv-return-type"></a>

A table with one row and these columns, in this order: `Delimiter`, `Quote`, `Escape`, `NewLineDelimiter`, `Comment`, `SkipRows`, `HasHeader`, `Columns`, `DateFormat`, `TimestampFormat`, `UserArguments`, and `Prompt`. `SkipRows` is a `UINTEGER`, `HasHeader` is a `BOOLEAN`, and `Columns` is a list of `STRUCT(name VARCHAR, type VARCHAR)` values, one for each column in the file. The other columns are `VARCHAR`.

### Examples
<a name="athena-duckdb-functions-table-sniff-csv-examples"></a>

The following SQL query detects the delimiter, whether there is a header line, and the number of columns of a CSV file.

```sql
SELECT
    Delimiter AS delimiter,
    HasHeader AS has_header,
    len(Columns) AS column_count
FROM sniff_csv(
    's3://amzn-s3-demo-bucket/tables/sales_csv/region=east/*'
)
```

The query returns the following result.


| delimiter | has\_header | column\_count | 
| --- | --- | --- | 
| `,` | `false` | `3` | 

The following SQL query returns one row for each detected column, with its name and type.

```sql
SELECT c.name AS column_name, c.type AS column_type
FROM (SELECT unnest(Columns) AS c
      FROM sniff_csv(
          's3://amzn-s3-demo-bucket/tables/sales_csv/region=east/*'
      ))
ORDER BY column_name
```

The query returns the following results.


| column\_name | column\_type | 
| --- | --- | 
| `column0` | `BIGINT` | 
| `column1` | `VARCHAR` | 
| `column2` | `DOUBLE` | 

The following SQL query sets the column names with `names`. The detected columns take those names, so the first column is `order_id` instead of the generated name `column0`.

```sql
SELECT
    HasHeader AS has_header,
    Columns[1].name AS first_column
FROM sniff_csv('s3://amzn-s3-demo-bucket/tables/sales_csv/region=east/*',
    names := ['order_id', 'customer', 'amount'])
```

The query returns the following result.


| has\_header | first\_column | 
| --- | --- | 
| `false` | `order_id` | 

### Considerations
<a name="athena-duckdb-functions-table-sniff-csv-considerations"></a>

A glob pattern that matches more than one file fails the query. Point `sniff_csv` at one file.

An option that the file does not use, such as a quote character in a file without quotes, is shown as the string `(empty)`.

The `Prompt` text starts with `FROM read_csv(` and ends with a semicolon.