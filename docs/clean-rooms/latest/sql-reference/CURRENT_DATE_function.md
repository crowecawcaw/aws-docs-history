

# CURRENT\_DATE function

CURRENT\_DATE returns a date in the current session time zone (UTC by default) in the default format: YYYY-MM-DD.

## Syntax
<a name="CURRENT_DATE_function-syntax"></a>

```
CURRENT_DATE
```

## Return type
<a name="CURRENT_DATE_function-return-type"></a>

DATE

## Example
<a name="CURRENT_DATE_function-examples"></a>

The `impressions` table has three rows. The following example returns the user ID and the date the query ran. CURRENT\_DATE returns the same value for every row, so the output shows the date on which you run the query.

```sql
SELECT user_id,
    CURRENT_DATE AS run_date
FROM impressions;

user_id | run_date
--------+-----------
u-100   | 2026-11-19
u-101   | 2026-11-19
u-103   | 2026-11-19
```