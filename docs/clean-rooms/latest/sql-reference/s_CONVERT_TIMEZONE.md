

# CONVERT\_TIMEZONE function

CONVERT\_TIMEZONE converts a timestamp from one time zone to another. The function automatically adjusts for daylight saving time.

## Syntax
<a name="s_CONVERT_TIMEZONE-syntax"></a>

```sql
CONVERT_TIMEZONE( [ 'source_timezone', ] 'target_timezone', timestamp)
```

## Arguments
<a name="s_CONVERT_TIMEZONE-arguments"></a>

*source\_timezone*  
(Optional) The time zone of the current timestamp. The default is UTC. 

*target\_timezone*   
The time zone for the new timestamp. 

*timestamp*   
A timestamp column or an expression that implicitly converts to a timestamp.

## Return type
<a name="s_CONVERT_TIMEZONE-return-type"></a>

TIMESTAMP

## Examples
<a name="s_CONVERT_TIMEZONE-examples"></a>

The `impressions` table has `event_time` values of `2024-03-01 08:15:30`, `2024-03-15 13:45:00`, and `2024-03-20 23:59:59`, in UTC. The following example converts each timestamp to the Asia/Tokyo time zone. When you omit the source time zone, the function treats the timestamp as UTC.

```sql
SELECT user_id,
    CONVERT_TIMEZONE('Asia/Tokyo', event_time) AS tokyo_time
FROM impressions;

user_id | tokyo_time
--------+--------------------
u-100   | 2024-03-01 17:15:30
u-101   | 2024-03-15 22:45:00
u-103   | 2024-03-21 08:59:59
```

The following example includes the source time zone and converts each timestamp from UTC to the America/New\_York time zone. The function adjusts for daylight saving time, so the first timestamp uses a -5 hour offset and the later timestamps use a -4 hour offset.

```sql
SELECT user_id,
    CONVERT_TIMEZONE('UTC', 'America/New_York', event_time) AS ny_time
FROM impressions;

user_id | ny_time
--------+--------------------
u-100   | 2024-03-01 03:15:30
u-101   | 2024-03-15 09:45:00
u-103   | 2024-03-20 19:59:59
```