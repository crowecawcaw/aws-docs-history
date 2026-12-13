

# TIMESTAMP function

The TIMESTAMP function converts a value to the TIMESTAMP data type. The value can be a number of seconds since the Unix epoch (1970-01-01 00:00:00 UTC) or a string that represents a date and time.

This function is useful when you need to convert a value, such as a number of seconds since the Unix epoch or a string that represents a date and time, to the TIMESTAMP data type.

## Syntax
<a name="TIMESTAMP-syntax"></a>

```
timestamp(expr)
```

## Arguments
<a name="TIMESTAMP-arguments"></a>

*expr*  
Any expression that can be cast to TIMESTAMP.

## Returns
<a name="TIMESTAMP-returns"></a>

The TIMESTAMP function returns a TIMESTAMP.

## Example
<a name="TIMESTAMP-example"></a>

The `impressions` table has `event_time_text` values of `'2024-03-01 08:15:30'`, `'2024-03-15 13:45:00'`, and `'2024-03-20 23:59:59'`, stored as strings. The following example converts each string to a TIMESTAMP.

```sql
SELECT user_id,
    TIMESTAMP(event_time_text) AS event_timestamp
FROM impressions;

user_id | event_timestamp
--------+--------------------
u-100   | 2024-03-01 08:15:30
u-101   | 2024-03-15 13:45:00
u-103   | 2024-03-20 23:59:59
```

The `impressions` table also has `event_epoch` values of `1709280930`, `1710510300`, and `1710979199`, stored as the number of seconds since the Unix epoch. The following example converts each value to a TIMESTAMP.

```sql
SELECT user_id,
    TIMESTAMP(event_epoch) AS event_timestamp
FROM impressions;

user_id | event_timestamp
--------+--------------------
u-100   | 2024-03-01 08:15:30
u-101   | 2024-03-15 13:45:00
u-103   | 2024-03-20 23:59:59
```