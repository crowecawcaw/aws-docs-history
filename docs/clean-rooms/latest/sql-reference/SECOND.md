

# SECOND function

The SECOND function is a time extraction function that takes a timestamp as input and returns the second component (a value between 0 and 59).

## Syntax
<a name="SECOND-syntax"></a>

```
second(timestamp)
```

## Arguments
<a name="SECOND-arguments"></a>

*timestamp*  
A TIMESTAMP expression.

## Returns
<a name="SECOND-returns"></a>

The SECOND function returns an INTEGER.

## Example
<a name="SECOND-example"></a>

The `impressions` table has `event_time` values of `2024-03-01 08:15:30`, `2024-03-15 13:45:00`, and `2024-03-20 23:59:59`. The following example returns the seconds from each timestamp.

```sql
SELECT user_id,
    SECOND(event_time) AS event_second
FROM impressions;

user_id | event_second
--------+-------------
u-100   | 30
u-101   | 0
u-103   | 59
```