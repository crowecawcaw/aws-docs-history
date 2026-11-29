

# Supported data types in Aurora DSQL

Aurora DSQL supports a subset of the common PostgreSQL types.

**Topics**
+ [Numeric data types](#numeric-data-types)
+ [Character data types](#character-data-types)
+ [Date and time data types](#date-time-data-types)
+ [Network address data types](#network-address-data-types)
+ [Miscellaneous data types](#miscellaneous-data-types)
+ [Query runtime data types](#working-with-postgresql-compatibility-query-runtime)

## Numeric data types
<a name="numeric-data-types"></a>

Aurora DSQL supports the following PostgreSQL numeric data types.


| Name | Aliases | Range and precision | Storage size | Index support | 
| --- | --- | --- | --- | --- | 
| smallint | int2 | -32768 to \+32767 | 2 bytes | Yes | 
| `integer` | `int`, `int4` | -2147483648 to \+2147483647 | 4 bytes | Yes | 
| `bigint` | `int8` | -9223372036854775808 to \+9223372036854775807 | 8 bytes | Yes | 
| `real` | `float4` | 6 decimal digits precision | 4 bytes | Yes | 
| `double precision` | `float8` | 15 decimal digits precision | 8 bytes | Yes | 
| `numeric` [ `(`{{p}}, {{s}}`)` ] | `decimal` [ `(`{{p}}, {{s}}`)` ]<br />`dec`[ `(`{{p}},{{s}}`)`] | Exact numeric of selectable precision. The maximum precision is 1000 and scale can be between -1000 and 1000. <sup>1</sup> The default is `numeric (18,6)`. | 8 bytes \+ 2 bytes per group of 4 decimal digits. Maximum size is 510 bytes. | Yes | 

<sub>1</sub> – If you don't explicitly specify a size when you run `CREATE TABLE` or `ALTER TABLE ADD COLUMN`, Aurora DSQL enforces the defaults. Aurora DSQL applies limits when you run `INSERT` or `UPDATE` statements.

## Character data types
<a name="character-data-types"></a>

Aurora DSQL supports the following PostgreSQL character data types.


| Name | Aliases | Description | Aurora DSQL limit | Storage size | Index support | 
| --- | --- | --- | --- | --- | --- | 
| `character` [ `(`{{n}}`)` ] | `char` [ `(`{{n}}`)` ] | Fixed-length character string | 4096 bytes<sup>1,2</sup>  | Variable up to 4100 bytes | Yes | 
| `character varying` [ `(`{{n}}`)` ] | `varchar` [ `(`{{n}}`)` ] | Variable-length character string | 65535 bytes<sup>1,2</sup>  | Variable up to 65539 bytes | Yes | 
| `bpchar` [ `(`{{n}}`)` ] |  | If fixed length, this is an alias for `char`. If variable length, this is an alias for `varchar`, where trailing spaces are semantically insignificant. | 4096 bytes<sup>1,2</sup>  | Variable up to 4100 bytes | Yes | 
| `text` |  | Variable-length character string | 1 MiB<sup>1,2</sup>  | Variable up to 1 MiB | Yes | 

<sub>1</sub> – If you don't explicitly specify a size when you run `CREATE TABLE` or `ALTER TABLE ADD COLUMN`, then Aurora DSQL enforces the defaults. Aurora DSQL applies limits when you run `INSERT` or `UPDATE` statements.

<sub>2</sub> – Aurora DSQL automatically applies compression to large `text`, `varchar`, and `bpchar` values during `INSERT` and `UPDATE` operations. Aurora DSQL compresses these values only in columns that aren't part of a key. Values in primary key columns and in the key columns of a secondary index are always stored uncompressed.

To disable compression, use the `STORAGE` keyword. For more information, see [`CREATE TABLE`](create-table-syntax-support.md#create-table-storage) and [`ALTER TABLE`](alter-table-syntax-support.md#alter-table-description).

## Date and time data types
<a name="date-time-data-types"></a>

Aurora DSQL supports the following PostgreSQL date and time data types.


| Name | Aliases | Description | Range | Resolution | Storage size | Index support | 
| --- | --- | --- | --- | --- | --- | --- | 
| `date` |  | Calendar date (year, month, day) | 4713 BC – 5874897 AD | 1 day | 4 bytes | Yes | 
| `time` [ `(`{{p}}`)` ] [ `without time zone` ] |  | Time of day, with no time zone | 00:00:00 – 24:00:00 | 1 microsecond | 8 bytes | Yes | 
| `time` [ `(`{{p}}`)` ] `with time zone` | `timetz` | time of day, including time zone | 00:00:00\+1559 – 24:00:00 –1559 | 1 microsecond | 12 bytes | No | 
| `timestamp` [ `(`{{p}}`)` ] [ `without time zone` ] |  | Date and time, with no time zone | 4713 BC – 294276 AD | 1 microsecond | 8 bytes | Yes | 
| `timestamp` [ `(`{{p}}`)` ] `with time zone` | `timestamptz` | Date and time, including time zone | 4713 BC – 294276 AD | 1 microsecond | 8 bytes | Yes | 
| `interval` [ `fields` ] [ `(`{{p}}`)` ] |  | Time span | -178000000 years – 178000000 years | 1 microsecond | 16 bytes | No | 

## Network address data types
<a name="network-address-data-types"></a>

Aurora DSQL supports the following PostgreSQL network address data types.


| Name | Description | Storage size | Index support | 
| --- | --- | --- | --- | 
| `inet` | IPv4 or IPv6 host address, with an optional subnet | 10 or 22 bytes<sup>1</sup> | Yes | 
| `cidr` | IPv4 or IPv6 network in Classless Inter-Domain Routing (CIDR) format | 10 or 22 bytes<sup>1</sup> | Yes | 
| `macaddr` | Media access control (MAC) address in EUI-48 format | 6 bytes | Yes | 
| `macaddr8` | MAC address in EUI-64 format | 8 bytes | Yes | 

<sup>1</sup> – An IPv4 value uses 10 bytes and an IPv6 value uses 22 bytes. Each size includes a 4-byte header and 2 bytes for the address family and netmask length.

For more information, see [Network Address Types](https://www.postgresql.org/docs/16/datatype-net-types.html) in the PostgreSQL documentation.

### Network address functions and operators
<a name="network-address-functions-and-operators"></a>

Aurora DSQL supports the PostgreSQL network address functions and operators. For more information, see [Network Address Functions and Operators](https://www.postgresql.org/docs/16/functions-net.html) in the PostgreSQL documentation.

The following SQL example stores network addresses in a table that uses an `inet` primary key, and then finds the hosts in a subnet:

```sql
CREATE TABLE hosts (addr inet PRIMARY KEY, mac macaddr);
INSERT INTO hosts VALUES ('10.24.34.10', '08:00:2b:01:02:03'), ('2001:db8::5', '08:00:2b:01:02:04');
SELECT host(addr), mac FROM hosts WHERE addr << '10.24.34.0/24'::cidr;
```

The query returns the following output:

```
    host     |        mac
-------------+-------------------
 10.24.34.10 | 08:00:2b:01:02:03
(1 row)
```

## Miscellaneous data types
<a name="miscellaneous-data-types"></a>

Aurora DSQL supports the following miscellaneous PostgreSQL data types.


| Name | Aliases | Description | Aurora DSQL limit | Storage size | Index support | 
| --- | --- | --- | --- | --- | --- | 
| `boolean` | `bool` | Logical Boolean (true/false) |  | 1 byte | Yes | 
| `bytea` |  | Binary data ("byte array") | 1 MiB<sup>1</sup>  | Variable up to 1 MiB limit | No | 
| `UUID` |  | Universally unique identifier |  | 16 bytes | Yes | 
| `json` |  | JSON data | 1 MiB<sup>2</sup> | Variable up to 1 MiB limit.<sup>2</sup> | No | 
| `jsonb` |  | Binary JSON data | 1 MiB<sup>2</sup> | Variable up to 1 MiB limit.<sup>2</sup> | No | 

<sub>1</sub> – If you don't explicitly specify a size when you run `CREATE TABLE` or `ALTER TABLE ADD COLUMN`, then Aurora DSQL enforces the defaults. Aurora DSQL applies limits when you run `INSERT` or `UPDATE` statements.

<sub>2</sub> – Aurora DSQL automatically applies compression to large `json` and `jsonb` values during `INSERT` and `UPDATE` operations. The 1 MiB limit applies to the compressed size, so you can store `json` and `jsonb` values significantly larger than 1 MiB as long as they compress below the limit.

To disable compression, use the `STORAGE` keyword. For more information, see [`CREATE TABLE`](create-table-syntax-support.md#create-table-storage) and [`ALTER TABLE`](alter-table-syntax-support.md#alter-table-description).

### JSON functions and operators
<a name="json-functions-and-operators"></a>

Aurora DSQL supports all PostgreSQL JSON functions and operators from [section 9.16 JSON Functions and Operators](https://www.postgresql.org/docs/current/functions-json.html) with identical behavior.

**Note**  
The functions `json_populate_record`, `json_populate_recordset`, `jsonb_populate_record`, and `jsonb_populate_recordset` work with table and view row types, but not with custom composite types as Aurora DSQL doesn't currently support `CREATE TYPE`. 

The following examples show `json_populate_record` and `jsonb_populate_recordset` used with a table row type:

```sql
CREATE TABLE tt (c1 INT, c2 INT);
SELECT * FROM json_populate_record(null::tt, '{"c1": 1, "c2": 2}');
```

```
 c1 | c2
----+----
  1 |  2
(1 row)
```

```sql
SELECT * FROM jsonb_populate_recordset(null::tt, '[{"c1":1,"c2":2}, {"c1":3,"c2":4}]');
```

```
 c1 | c2 
----+----
  1 |  2
  3 |  4
(2 rows)
```

## Query runtime data types
<a name="working-with-postgresql-compatibility-query-runtime"></a>

Query runtime data types are internal data types used at query execution time. These types are distinct from the PostgreSQL-compatible types like `varchar` and `integer` that you define in your schema. Instead, these types are runtime representations that Aurora DSQL uses when processing a query.

The following data types are supported only during query runtime:

**Array type**  
Aurora DSQL supports arrays of the supported data types. For example, you can have an array of integers. The function `string_to_array` splits a string into a PostgreSQL-style array with the comma delimiter (`,`) as shown in the following example. You can use arrays in expressions, function outputs, or temporary computations during query execution.  

```sql
SELECT string_to_array('1,2', ',');
```
The function returns a response similar to the following:  

```
 string_to_array
-----------------
 {1,2}
(1 row)
```