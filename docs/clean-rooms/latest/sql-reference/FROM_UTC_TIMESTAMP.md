

# FROM\_UTC\_TIMESTAMP function

The FROM\_UTC\_TIMESTAMP function converts the input date from UTC (Coordinated Universal Time) to the specified time zone.

This function is useful when you need to convert date and time values from UTC to a specific time zone. This can be important when working with data that originates from different parts of the world and needs to be presented in the appropriate local time.

## Syntax
<a name="FROM_UTC_TIMESTAMP-syntax"></a>

```sql
from_utc_timestamp(timestamp, timezone)
```

## Arguments
<a name="FROM_UTC_TIMESTAMP-arguments"></a>

*timestamp*  
A TIMESTAMP expression with a UTC timestamp.

*timezone*  
A STRING expression that is a valid timezone to which the input date or timestamp should be converted. 

## Returns
<a name="FROM_UTC_TIMESTAMP-returns"></a>

The FROM\_UTC\_TIMESTAMP function returns a TIMESTAMP.

## Example
<a name="FROM_UTC_TIMESTAMP-example"></a>

The `impressions` table has `event_time` values of `2024-03-01 08:15:30`, `2024-03-15 13:45:00`, and `2024-03-20 23:59:59` in UTC. The following example converts each timestamp to the `'Asia/Seoul'` time zone, which is 9 hours ahead of UTC.

```sql
SELECT user_id,
    FROM_UTC_TIMESTAMP(event_time, 'Asia/Seoul') AS seoul_time
FROM impressions;

user_id | seoul_time
--------+--------------------
u-100   | 2024-03-01 17:15:30
u-101   | 2024-03-15 22:45:00
u-103   | 2024-03-21 08:59:59
```