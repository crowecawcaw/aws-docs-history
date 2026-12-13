

# HOUR function

The HOUR function is a time extraction function that takes a timestamp as input and returns the hour component (a value between 0 and 23).

This time extraction function is useful when you need to work with specific components of a timestamp, such as when performing time-based calculations, filtering data, or formatting time values.

## Syntax
<a name="HOUR-syntax"></a>

```
hour(timestamp)
```

## Arguments
<a name="HOUR-arguments"></a>

*timestamp*  
A TIMESTAMP expression.

## Returns
<a name="HOUR-returns"></a>

The HOUR function returns an INTEGER.

## Example
<a name="HOUR-example"></a>

The `impressions` table has `event_time` values of `2024-03-01 08:15:30`, `2024-03-15 13:45:00`, and `2024-03-20 23:59:59`. The following example returns the hour from each timestamp.

```sql
SELECT user_id,
    HOUR(event_time) AS event_hour
FROM impressions;

user_id | event_hour
--------+-----------
u-100   | 8
u-101   | 13
u-103   | 23
```