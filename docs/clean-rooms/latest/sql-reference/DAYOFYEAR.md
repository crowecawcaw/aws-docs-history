

# DAYOFYEAR function

The DAYOFYEAR function is a date extraction function that takes a date or timestamp as input and returns the day of the year (a value between 1 and 366, depending on the year and whether it's a leap year).

This function is useful when you need to work with specific components of a date or timestamp, such as when performing date-based calculations, filtering data, or formatting date values.

## Syntax
<a name="DAYOFYEAR-syntax"></a>

```
dayofyear(date)
```

## Arguments
<a name="DAYOFYEAR-arguments"></a>

*date*  
A DATE or TIMESTAMP expression.

## Returns
<a name="DAYOFYEAR-returns"></a>

The DAYOFYEAR function returns an INTEGER (between 1 and 366, depending on the year and whether it's a leap year). 

## Examples
<a name="DAYOFYEAR-example"></a>

The `impressions` table has `event_date` values of `2024-03-01`, `2024-03-15`, and `2024-03-20`. The following example returns the day of the year from each date. Because 2024 is a leap year, March 1 is the 61st day of the year.

```sql
SELECT user_id,
    DAYOFYEAR(event_date) AS day_of_year
FROM impressions;

user_id | day_of_year
--------+------------
u-100   | 61
u-101   | 75
u-103   | 80
```