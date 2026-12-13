

# DAYOFWEEK function

The DAYOFWEEK function takes a date or timestamp as input and returns the day of the week as a number (1 for Sunday, 2 for Monday, ..., 7 for Saturday).

This date extraction function is useful when you need to work with specific components of a date or timestamp, such as when performing date-based calculations, filtering data, or formatting date values.

## Syntax
<a name="DAYOFWEEK-syntax"></a>

```
dayofweek(date)
```

## Arguments
<a name="DAYOFWEEK-arguments"></a>

*date*  
A DATE or TIMESTAMP expression.

## Returns
<a name="DAYOFWEEK-returns"></a>

The DAYOFWEEK function returns an INTEGER where

1 = Sunday

2 = Monday

3 = Tuesday

4 = Wednesday

5 = Thursday

6 = Friday

7 = Saturday

## Examples
<a name="DAYOFWEEK-example"></a>

The `impressions` table has `event_date` values of `2024-03-01`, `2024-03-15`, and `2024-03-20`. The following example returns the day of the week from each date. March 1 and March 15, 2024 are Fridays (6), and March 20, 2024 is a Wednesday (4).

```sql
SELECT user_id,
    DAYOFWEEK(event_date) AS day_of_week
FROM impressions;

user_id | day_of_week
--------+------------
u-100   | 6
u-101   | 6
u-103   | 4
```