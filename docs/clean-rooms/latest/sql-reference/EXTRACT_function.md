

# EXTRACT function

The EXTRACT function returns a date or time part from a DATE or TIMESTAMP value, such as a day, month, year, hour, minute, or second.

## Syntax
<a name="EXTRACT_function-synopsis"></a>

```
EXTRACT(datepart FROM source)
```

## Arguments
<a name="EXTRACT_function-arguments"></a>

 *datepart*   
The subfield of a date or time to extract, given as an unquoted keyword, such as `YEAR`, `MONTH`, `DAY`, `HOUR`, `MINUTE`, or `SECOND`. For the accepted keywords, see [Date parts for date or timestamp functions](Dateparts_for_datetime_functions.md).

 *source*   
A column or expression that evaluates to a DATE or TIMESTAMP data type.

## Return type
<a name="EXTRACT_function-return-type"></a>

INTEGER, except when *datepart* is SECOND, which returns a DECIMAL(8, 6).

## Example
<a name="EXTRACT_function-examples-time"></a>

The `impressions` table has `event_time` values of `2024-03-01 08:15:30`, `2024-03-15 13:45:00`, and `2024-03-20 23:59:59`. The following example extracts the hour from each timestamp.

```sql
SELECT user_id,
    EXTRACT(HOUR FROM event_time) AS event_hour
FROM impressions;

user_id | event_hour
--------+-----------
u-100   | 8
u-101   | 13
u-103   | 23
```