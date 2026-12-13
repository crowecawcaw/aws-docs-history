

# DAY function

The DAY function returns the day of month of the date/timestamp.

Date extraction functions are useful when you need to work with specific components of a date or timestamp, such as when performing date-based calculations, filtering data, or formatting date values.

## Syntax
<a name="DAY-syntax"></a>

```
day(date)
```

## Arguments
<a name="DAY-arguments"></a>

*date*  
A DATE or TIMESTAMP expression.

## Returns
<a name="DAY-returns"></a>

The DAY function returns an INTEGER.

## Example
<a name="DAY-example"></a>

The `impressions` table has `event_date` values of `2024-03-01`, `2024-03-15`, and `2024-03-20`. The following example returns the day of the month from each date.

```sql
SELECT user_id,
    DAY(event_date) AS day_of_month
FROM impressions;

user_id | day_of_month
--------+-------------
u-100   | 1
u-101   | 15
u-103   | 20
```