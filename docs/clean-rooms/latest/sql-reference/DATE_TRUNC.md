

# DATE\_TRUNC function

The DATE\_TRUNC function truncates a timestamp expression or literal based on the date part that you specify, such as hour, day, or month. 

## Syntax
<a name="DATE_TRUNC-synopsis"></a>

```
date_trunc(format, datetime) 
```

## Arguments
<a name="DATE_TRUNC-arguments"></a>

 *format*   
The format representing the unit to be truncated to. Valid formats are as follows:   
+ "YEAR", "YYYY", "YY" - truncate to the first date of the year that the ts falls in, the time part will be zero out
+ "QUARTER" - truncate to the first date of the quarter that the ts falls in, the time part will be zero out
+ "MONTH", "MM", "MON" - truncate to the first date of the month that the ts falls in, the time part will be zero out
+ "WEEK" - truncate to the Monday of the week that the ts falls in, the time part will be zero out
+ "DAY", "DD" - zero out the time part
+ "HOUR" - zero out the minute and second with fraction part
+ "MINUTE"- zero out the second with fraction part
+ "SECOND" - zero out the second fraction part
+ "MILLISECOND" - zero out the microseconds
+ "MICROSECOND" - everything remains

 *datetime*   
A datetime value

## Return type
<a name="DATE_TRUNC-return-type"></a>

Returns timestamp *datetime* truncated to the unit specified by the format model

## Examples
<a name="DATE_TRUNC-example"></a>

The `impressions` table has `event_date` values of `2024-03-01`, `2024-03-15`, and `2024-03-20`. The following example truncates each date to the beginning of its year.

```sql
SELECT DATE_TRUNC('YEAR', event_date) AS year_start
FROM impressions;

year_start
-------------------
2024-01-01 00:00:00
2024-01-01 00:00:00
2024-01-01 00:00:00
```