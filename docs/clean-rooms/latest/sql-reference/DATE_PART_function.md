

# DATE\_PART function

DATE\_PART extracts the value of a date or time part, such as a year, month, or day, from a date or timestamp expression.

## Syntax
<a name="DATE_PART_function-synopsis"></a>

```sql
date_part(field, source)
```

## Arguments
<a name="DATE_PART_function-arguments"></a>

 *field*   
The part of the source to extract, given as a quoted string, such as `'year'`. For the accepted names and abbreviations, see [Date parts for date or timestamp functions](Dateparts_for_datetime_functions.md).

*source*  
A DATE or TIMESTAMP column or expression from which to extract *field*.

## Return type
<a name="DATE_PART_function-return-type"></a>

INTEGER, except when *field* is SECOND, which returns a DECIMAL(8, 6).

## Example
<a name="DATE_PART_function-examples"></a>

The `impressions` table has `event_date` values of `2024-03-01`, `2024-03-15`, and `2024-03-20`. The following example extracts the day of the year from each date. Because 2024 is a leap year, March 1 is the 61st day of the year.

```sql
SELECT user_id,
    DATE_PART('DOY', event_date) AS day_of_year
FROM impressions;

user_id | day_of_year
--------+------------
u-100   | 61
u-101   | 75
u-103   | 80
```