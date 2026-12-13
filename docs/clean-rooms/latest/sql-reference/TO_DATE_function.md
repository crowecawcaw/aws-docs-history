

# TO\_DATE function

TO\_DATE converts a date represented by a character string to a DATE data type. 

## Syntax
<a name="TO_DATE_function-synopsis"></a>

```
TO_DATE (date_str)
```

```
TO_DATE (date_str, format)
```

## Arguments
<a name="TO_DATE_function-arguments"></a>

 *date\_str*   
A date string or a data type that can be cast into a date string. 

 *format*   
A string literal that matches Spark's datetime patterns. For valid datetime patterns, see [Datetime Patterns for Formatting and Parsing](https://spark.apache.org/docs/latest/sql-ref-datetime-pattern.html). 

## Return type
<a name="TO_DATE_function-return-type"></a>

TO\_DATE returns a DATE, depending on the *format* value. 

TO\_DATE returns NULL if the string isn't a valid date or doesn't match the format.

## Examples
<a name="TO_DATE_function-example"></a>

The `impressions` table has `event_time_text` values of `'2024-03-01 08:15:30'`, `'2024-03-15 13:45:00'`, and `'2024-03-20 23:59:59'`, stored as strings. The following example converts each string to a DATE.

```sql
SELECT user_id,
    TO_DATE(event_time_text) AS event_day
FROM impressions;

user_id | event_day
--------+-----------
u-100   | 2024-03-01
u-101   | 2024-03-15
u-103   | 2024-03-20
```

The following example provides a Spark datetime pattern that matches the input strings.

```sql
SELECT user_id,
    TO_DATE(event_time_text, 'yyyy-MM-dd HH:mm:ss') AS event_day
FROM impressions;

user_id | event_day
--------+-----------
u-100   | 2024-03-01
u-101   | 2024-03-15
u-103   | 2024-03-20
```