

# YEAR function

The YEAR function is a date extraction function that takes a date or timestamp as input and returns the year component (a four-digit number).

## Syntax
<a name="YEAR-syntax"></a>

```
year(date)
```

## Arguments
<a name="YEAR-arguments"></a>

*date*  
A DATE or TIMESTAMP expression.

## Returns
<a name="YEAR-returns"></a>

The YEAR function returns an INTEGER.

## Example
<a name="YEAR-example"></a>

The `impressions` table has `event_date` values of `2024-03-01`, `2024-03-15`, and `2024-03-20`. The following example returns the year from each date.

```sql
SELECT user_id,
    YEAR(event_date) AS event_year
FROM impressions;

user_id | event_year
--------+-----------
u-100   | 2024
u-101   | 2024
u-103   | 2024
```