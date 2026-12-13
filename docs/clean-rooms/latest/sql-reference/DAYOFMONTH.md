

# DAYOFMONTH function

The DAYOFMONTH function returns the day of month of the date/timestamp (a value between 1 and 31, depending on the month and year).

The DAYOFMONTH function is similar to the DAY function, but they have slightly different names and slightly different behavior. The DAY function is more commonly used, but the DAYOFMONTH function can be used as an alternative. This type of query can be useful when you need to perform date-based analysis or filtering on a table that contains date or timestamp data, such as extracting specific components of a date for further processing or reporting.

## Syntax
<a name="DAYOFMONTH-syntax"></a>

```
dayofmonth(date)
```

## Arguments
<a name="DAYOFMONTH-arguments"></a>

*date*  
A DATE or TIMESTAMP expression.

## Returns
<a name="DAYOFMONTH-returns"></a>

The DAYOFMONTH function returns an INTEGER.

## Example
<a name="DAYOFMONTH-example"></a>

The `impressions` table has `event_date` values of `2024-03-01`, `2024-03-15`, and `2024-03-20`. The following example returns the day of the month from each date.

```sql
SELECT user_id,
    DAYOFMONTH(event_date) AS day_of_month
FROM impressions;

user_id | day_of_month
--------+-------------
u-100   | 1
u-101   | 15
u-103   | 20
```