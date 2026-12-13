

# CURRENT\_TIMESTAMP function

CURRENT\_TIMESTAMP returns the current date and time, including the date, time, and (optionally) the milliseconds or microseconds.

This function is useful when you need to get the current date and time, for example, to record the timestamp of an event, to perform time-based calculations, or to populate date/time columns.

## Syntax
<a name="CURRENT_TIMESTAMP-syntax"></a>

```
current_timestamp()
```

## Return type
<a name="CURRENT_TIMESTAMP-return-type"></a>

The CURRENT\_TIMESTAMP function returns a TIMESTAMP.

## Example
<a name="CURRENT_TIMESTAMP-example"></a>

The `impressions` table has three rows. The following example returns the user ID and the date and time the query ran. CURRENT\_TIMESTAMP returns the same value for every row, so the output shows when you run the query.

```sql
SELECT user_id,
    CURRENT_TIMESTAMP AS run_time
FROM impressions;

user_id | run_time
--------+---------------------------
u-100   | 2026-11-19 15:49:11.914000
u-101   | 2026-11-19 15:49:11.914000
u-103   | 2026-11-19 15:49:11.914000
```