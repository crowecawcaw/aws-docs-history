

# MONTH function

The MONTH function is a date extraction function that takes a date or timestamp as input and returns the month component (a value between 1 and 12).

## Syntax
<a name="MONTH-syntax"></a>

```
month(date)
```

## Arguments
<a name="MONTH-arguments"></a>

*date*  
A DATE or TIMESTAMP expression.

## Returns
<a name="MONTH-returns"></a>

The MONTH function returns an INTEGER.

## Example
<a name="MONTH-example"></a>

The `impressions` table has `event_date` values of `2024-03-01`, `2024-03-15`, and `2024-03-20`. The following example returns the month from each date.

```sql
SELECT user_id,
    MONTH(event_date) AS event_month
FROM impressions;

user_id | event_month
--------+------------
u-100   | 3
u-101   | 3
u-103   | 3
```