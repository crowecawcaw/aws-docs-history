

# TO\_TIMESTAMP function

TO\_TIMESTAMP converts a string to a TIMESTAMP. When you provide a format, the string must match a Spark datetime pattern.

## Syntax
<a name="TO_TIMESTAMP-syntax"></a>

```
to_timestamp (timestamp)
```

```
to_timestamp (timestamp, format)
```

## Arguments
<a name="TO_TIMESTAMP-arguments"></a>

*timestamp*  
A timestamp string or a data type that can be cast into a timestamp string.

*format*  
A string literal that matches Spark's datetime patterns. For valid datetime patterns, see [Datetime Patterns for Formatting and Parsing](https://spark.apache.org/docs/latest/sql-ref-datetime-pattern.html). 

## Return type
<a name="TO_TIMESTAMP-return-type"></a>

TIMESTAMP

## Examples
<a name="TO_TIMESTAMP-examples"></a>

The `impressions` table has `event_time_text` values of `'2024-03-01 08:15:30'`, `'2024-03-15 13:45:00'`, and `'2024-03-20 23:59:59'`, stored as strings. The following example converts each string to a TIMESTAMP.

```sql
SELECT user_id,
    TO_TIMESTAMP(event_time_text) AS event_ts
FROM impressions;

user_id | event_ts
--------+--------------------
u-100   | 2024-03-01 08:15:30
u-101   | 2024-03-15 13:45:00
u-103   | 2024-03-20 23:59:59
```

The following example provides a Spark datetime pattern that matches the input strings.

```sql
SELECT user_id,
    TO_TIMESTAMP(event_time_text, 'yyyy-MM-dd HH:mm:ss') AS event_ts
FROM impressions;

user_id | event_ts
--------+--------------------
u-100   | 2024-03-01 08:15:30
u-101   | 2024-03-15 13:45:00
u-103   | 2024-03-20 23:59:59
```