

# MINUTE function

The MINUTE function is a time extraction function that takes a timestamp as input and returns the minute component (a value between 0 and 59).

## Syntax
<a name="MINUTE-syntax"></a>

```
minute(timestamp)
```

## Arguments
<a name="MINUTE-arguments"></a>

*timestamp*  
A TIMESTAMP expression.

## Returns
<a name="MINUTE-returns"></a>

The MINUTE function returns an INTEGER.

## Example
<a name="MINUTE-example"></a>

The `impressions` table has `event_time` values of `2024-03-01 08:15:30`, `2024-03-15 13:45:00`, and `2024-03-20 23:59:59`. The following example returns the minute from each timestamp.

```sql
SELECT user_id,
    MINUTE(event_time) AS event_minute
FROM impressions;

user_id | event_minute
--------+-------------
u-100   | 15
u-101   | 45
u-103   | 59
```