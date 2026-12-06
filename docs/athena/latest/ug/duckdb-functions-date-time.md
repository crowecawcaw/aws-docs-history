

# Date and time functions and operators in DuckDB

Use date and time functions and operators to get the current date and time and to read parts of a value, such as the year or the hour. You can also truncate values to a unit, add intervals, and count the units between two values.

The main date and time types in DuckDB are `DATE`, `TIME`, `TIME WITH TIME ZONE`, `TIMESTAMP`, `TIMESTAMP WITH TIME ZONE`, and `INTERVAL`. A `DATE` is a calendar date. A `TIME` is a time of day without a date. A `TIME WITH TIME ZONE`, which you can also write as `TIMETZ`, is a time of day that keeps the UTC offset that you write. A `TIMESTAMP` is a date and time without a time zone. A `TIMESTAMP WITH TIME ZONE`, which you can also write as `TIMESTAMPTZ`, is an instant in time. An `INTERVAL` is a length of time. Write literals with the type name, as in `DATE '2026-11-18'`, `TIME '10:30:00'`, `TIMESTAMP '2026-11-18 10:30:00'`, `TIMESTAMPTZ '2026-11-18 10:30:00-08'`, `INTERVAL 90 MINUTE`, and `INTERVAL '2 hours 30 minutes'`. The date and time functions do not convert a `VARCHAR` value, such as a string column, to a date for you. They convert a string literal such as `'2026-11-18'` only in some calls where another argument already has a date or time type, as in `date_diff('day', DATE '2026-11-01', '2026-11-18')`. Write a typed literal or cast the string, as in `CAST({{order_day}} AS DATE)`.

The session time zone is UTC, and you cannot change it. A `TIMESTAMP WITH TIME ZONE` value does not keep the offset that it was written with. It is returned in UTC, and functions that read its parts, such as the day or the hour, read them in UTC. The functions that return the current date or time also use UTC.

Functions such as `date_part`, `date_trunc`, `date_diff`, and `date_sub` take the part as a string, such as `'year'`, `'quarter'`, `'month'`, `'week'`, `'day'`, `'hour'`, `'minute'`, `'second'`, `'millisecond'`, or `'microsecond'`. All four also accept `'decade'`, `'century'`, and `'millennium'`. The `date_part` function also accepts `'era'`, `'dow'` (the day of the week, with Sunday as 0), and `'doy'` (the day of the year). For ISO weeks, it accepts `'isodow'` (the ISO day of the week, with Monday as 1 and Sunday as 7), `'isoyear'`, and `'yearweek'`. It also accepts `'epoch'` (seconds since 1970-01-01 00:00:00 UTC), `'julian'`, and `'timezone'`. Part names are not case-sensitive, and plural and short forms such as `'days'`, `'d'`, and `'mon'` also work.

Use `+` and `-` to add and subtract intervals. A `DATE` plus or minus an `INTERVAL` returns a `TIMESTAMP`. A `DATE` plus or minus an `INTEGER` returns the `DATE` that many days later or earlier. The difference of two `DATE` values is a number of days as a `BIGINT`. The difference of two `TIMESTAMP` values is an `INTERVAL`. To add a `BIGINT` number of days to a `DATE`, cast it to `INTEGER` first. When you add months or years and the day does not exist in the resulting month, the result is the last day of that month. For example, `DATE '2026-01-31' + INTERVAL 1 MONTH` returns `2026-02-28 00:00:00`.

An `INTERVAL` keeps its months, days, and time of day separately, so `INTERVAL 36 HOUR` is not changed to 1 day and 12 hours. Hive tables and Iceberg tables cannot store `INTERVAL` values, so convert an interval before you write it to a table, for example to a number of seconds with `date_part('epoch', {{interval}})`.

**Topics**
+ [Current time](duckdb-functions-date-time-current.md)
+ [Date parts](duckdb-functions-date-time-parts.md)
+ [Weeks](duckdb-functions-date-time-weeks-and-weekdays.md)
+ [Format and parse](duckdb-functions-date-time-formatting-and-parsing.md)
+ [Arithmetic](duckdb-functions-date-time-arithmetic.md)
+ [Truncation](duckdb-functions-date-time-truncation.md)
+ [Intervals](duckdb-functions-date-time-intervals.md)
+ [Construction](duckdb-functions-date-time-construction.md)
+ [Epochs](duckdb-functions-date-time-epoch-conversion.md)
+ [Time zones](duckdb-functions-date-time-time-zones.md)

The following table lists the date and time functions and operators, with a link to the description of each one.


| Function | Description | 
| --- | --- | 
| [age](duckdb-functions-date-time-arithmetic.md#athena-duckdb-functions-date-time-age) | Returns the time between two timestamps as an interval in years, months, and days. | 
| [ago](duckdb-functions-date-time-current.md#athena-duckdb-functions-date-time-ago) | Returns the current date and time minus an interval. | 
| [century](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-century) | Returns the century of a date, a timestamp, or an interval. | 
| [current\_date](duckdb-functions-date-time-current.md#athena-duckdb-functions-date-time-current-date) | Returns the current date in UTC. | 
| [current\_localtime](duckdb-functions-date-time-current.md#athena-duckdb-functions-date-time-current-localtime) | Returns the current time of day in UTC, without a time zone. | 
| [current\_localtimestamp](duckdb-functions-date-time-current.md#athena-duckdb-functions-date-time-current-localtimestamp) | Returns the current date and time in UTC, without a time zone. | 
| [date\_add](duckdb-functions-date-time-arithmetic.md#athena-duckdb-functions-date-time-date-add) | Adds an interval to a date, a timestamp, or a time. | 
| [date\_diff](duckdb-functions-date-time-arithmetic.md#athena-duckdb-functions-date-time-date-diff) | Counts how many times the span from one date or timestamp to another crosses the start of a unit, such as a month or an hour. | 
| [date\_part](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-date-part) | Returns a part of a date, a time, a timestamp, or an interval, such as the year or the hour. | 
| [date\_sub](duckdb-functions-date-time-arithmetic.md#athena-duckdb-functions-date-time-date-sub) | Counts the whole units, such as whole months or whole hours, that fit in the span from one date or timestamp to another. | 
| [date\_trunc](duckdb-functions-date-time-truncation.md#athena-duckdb-functions-date-time-date-trunc) | Truncates a date, a timestamp, or an interval to the start of a part, such as the month or the hour. | 
| datediff | Alias of [date\_diff](duckdb-functions-date-time-arithmetic.md#athena-duckdb-functions-date-time-date-diff). | 
| datepart | Alias of [date\_part](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-date-part). | 
| datesub | Alias of [date\_sub](duckdb-functions-date-time-arithmetic.md#athena-duckdb-functions-date-time-date-sub). | 
| datetrunc | Alias of [date\_trunc](duckdb-functions-date-time-truncation.md#athena-duckdb-functions-date-time-date-trunc). | 
| [day](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-day) | Returns the day of the month of a date or a timestamp, or the days part of an interval. | 
| [dayname](duckdb-functions-date-time-weeks-and-weekdays.md#athena-duckdb-functions-date-time-dayname) | Returns the day of the week of a date or a timestamp as an English word, such as `Monday`. | 
| dayofmonth | Alias of [day](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-day). | 
| [dayofweek](duckdb-functions-date-time-weeks-and-weekdays.md#athena-duckdb-functions-date-time-dayofweek) | Returns the day of the week as a number from 0 for Sunday to 6 for Saturday. | 
| [dayofyear](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-dayofyear) | Returns the day of the year, from 1 to 366, of a date or timestamp. | 
| [days\_in\_month](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-days-in-month) | Returns the number of days in the month of a date or timestamp. | 
| [decade](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-decade) | Returns the decade of a date or timestamp, which is the year divided by 10. | 
| [epoch](duckdb-functions-date-time-epoch-conversion.md#athena-duckdb-functions-date-time-epoch) | Returns the number of seconds since 1970-01-01 00:00:00 UTC, or the length of an interval in seconds. | 
| [epoch\_ms](duckdb-functions-date-time-epoch-conversion.md#athena-duckdb-functions-date-time-epoch-ms) | Returns the number of milliseconds since 1970-01-01 00:00:00 UTC, or converts a number of milliseconds to a timestamp. | 
| [epoch\_ns](duckdb-functions-date-time-epoch-conversion.md#athena-duckdb-functions-date-time-epoch-ns) | Returns the number of nanoseconds since 1970-01-01 00:00:00 UTC, or the length of an interval in nanoseconds. | 
| [epoch\_us](duckdb-functions-date-time-epoch-conversion.md#athena-duckdb-functions-date-time-epoch-us) | Returns the number of microseconds since 1970-01-01 00:00:00 UTC, or the length of an interval in microseconds. | 
| [era](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-era) | Returns the era of a date or timestamp: 1 for AD and 0 for BC. | 
| [get\_current\_time](duckdb-functions-date-time-current.md#athena-duckdb-functions-date-time-get-current-time) | Returns the current time of day with a time zone. | 
| [get\_current\_timestamp](duckdb-functions-date-time-current.md#athena-duckdb-functions-date-time-get-current-timestamp) | Returns the current date and time with a time zone. | 
| [hour](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-hour) | Returns the hour, from 0 to 23, of a time or timestamp. | 
| [isodow](duckdb-functions-date-time-weeks-and-weekdays.md#athena-duckdb-functions-date-time-isodow) | Returns the ISO 8601 day of the week, from 1 for Monday to 7 for Sunday. | 
| [isoyear](duckdb-functions-date-time-weeks-and-weekdays.md#athena-duckdb-functions-date-time-isoyear) | Returns the ISO 8601 week-numbering year of a date or timestamp. | 
| [julian](duckdb-functions-date-time-epoch-conversion.md#athena-duckdb-functions-date-time-julian) | Converts a date or timestamp to its Julian day number, with the time of day as a fraction. | 
| [last\_day](duckdb-functions-date-time-truncation.md#athena-duckdb-functions-date-time-last-day) | Returns the date of the final day in the month that contains a date or timestamp. | 
| [make\_date](duckdb-functions-date-time-construction.md#athena-duckdb-functions-date-time-make-date) | Builds a date from a year, month, and day, from a struct of those parts, or from a number of days since 1970-01-01. | 
| [make\_time](duckdb-functions-date-time-construction.md#athena-duckdb-functions-date-time-make-time) | Builds a time of day from an hour, a minute, and seconds. | 
| [make\_timestamp](duckdb-functions-date-time-construction.md#athena-duckdb-functions-date-time-make-timestamp) | Builds a timestamp from its date and time parts, or from a number of microseconds since 1970-01-01 00:00:00. | 
| [make\_timestamp\_ms](duckdb-functions-date-time-epoch-conversion.md#athena-duckdb-functions-date-time-make-timestamp-ms) | Converts a number of milliseconds since 1970-01-01 00:00:00 to a timestamp. | 
| [make\_timestamp\_ns](duckdb-functions-date-time-epoch-conversion.md#athena-duckdb-functions-date-time-make-timestamp-ns) | Converts a number of nanoseconds since 1970-01-01 00:00:00 to a nanosecond-precision timestamp. | 
| [make\_timestamptz](duckdb-functions-date-time-construction.md#athena-duckdb-functions-date-time-make-timestamptz) | Builds a timestamp with time zone from its date and time parts and an optional time zone, or from a number of microseconds since 1970-01-01 00:00:00 UTC. | 
| [microsecond](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-microsecond) | Returns the seconds and fractional seconds of a timestamp, time, or interval, in microseconds. | 
| [millennium](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-millennium) | Returns the millennium, counted from year 1, that a date or timestamp falls in, or the number of whole millennia in an interval. | 
| [millisecond](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-millisecond) | Returns the seconds and fractional seconds of a timestamp, time, or interval, in milliseconds. | 
| [minute](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-minute) | Returns the minute of a timestamp or time, or the minutes part of an interval. | 
| [month](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-month) | Returns the number of the month, from `1` to `12`, that a date or timestamp falls in, or the months part of an interval. | 
| [monthname](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-monthname) | Returns the month of a date or timestamp as a full English word, such as `September`. | 
| [nanosecond](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-nanosecond) | Returns the seconds and fractional seconds of a timestamp, time, or interval, in nanoseconds. | 
| [normalized\_interval](duckdb-functions-date-time-intervals.md#athena-duckdb-functions-date-time-normalized-interval) | Rewrites an interval so that whole 24-hour periods become days and whole 30-day periods become months. | 
| now | Alias of [get\_current\_timestamp](duckdb-functions-date-time-current.md#athena-duckdb-functions-date-time-get-current-timestamp). | 
| [pg\_timezone\_names](duckdb-functions-date-time-time-zones.md#athena-duckdb-functions-date-time-pg-timezone-names) | Returns one row for each time zone name that you can use, with its abbreviation, current UTC offset, and daylight saving time flag. | 
| [quarter](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-quarter) | Returns the quarter of the year, from `1` to `4`, for a date or timestamp. | 
| [second](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-second) | Returns the seconds part of a time, timestamp, or interval, without the fraction of a second. | 
| [strftime](duckdb-functions-date-time-formatting-and-parsing.md#athena-duckdb-functions-date-time-strftime) | Formats a date or timestamp as a string by using format specifiers such as `%Y` and `%m`. | 
| [strptime](duckdb-functions-date-time-formatting-and-parsing.md#athena-duckdb-functions-date-time-strptime) | Parses a string into a timestamp by using a format string, and fails when the string does not match. | 
| [time\_bucket](duckdb-functions-date-time-truncation.md#athena-duckdb-functions-date-time-time-bucket) | Rounds a date, time, or timestamp down to the start of a fixed-width interval, such as 15 minutes or 1 week. | 
| [timezone](duckdb-functions-date-time-time-zones.md#athena-duckdb-functions-date-time-timezone) | Converts between an instant and the local time in a time zone, or returns the UTC offset of a value in seconds. | 
| [timezone\_hour](duckdb-functions-date-time-time-zones.md#athena-duckdb-functions-date-time-timezone-hour) | Returns the hours part of the UTC offset of a time or timestamp. | 
| [timezone\_minute](duckdb-functions-date-time-time-zones.md#athena-duckdb-functions-date-time-timezone-minute) | Returns the minutes part of the UTC offset of a time or timestamp. | 
| [to\_centuries](duckdb-functions-date-time-intervals.md#athena-duckdb-functions-date-time-to-centuries) | Returns an interval of a given number of centuries. | 
| [to\_days](duckdb-functions-date-time-intervals.md#athena-duckdb-functions-date-time-to-days) | Returns an interval of a given number of days. | 
| [to\_decades](duckdb-functions-date-time-intervals.md#athena-duckdb-functions-date-time-to-decades) | Returns an interval of a given number of decades. | 
| [to\_hours](duckdb-functions-date-time-intervals.md#athena-duckdb-functions-date-time-to-hours) | Returns an interval of a given number of hours. | 
| [to\_microseconds](duckdb-functions-date-time-intervals.md#athena-duckdb-functions-date-time-to-microseconds) | Returns an interval of a given number of microseconds. | 
| [to\_millennia](duckdb-functions-date-time-intervals.md#athena-duckdb-functions-date-time-to-millennia) | Returns an interval of a given number of millennia. | 
| [to\_milliseconds](duckdb-functions-date-time-intervals.md#athena-duckdb-functions-date-time-to-milliseconds) | Returns an interval of a given number of milliseconds, which can include a fraction of a millisecond. | 
| [to\_minutes](duckdb-functions-date-time-intervals.md#athena-duckdb-functions-date-time-to-minutes) | Returns an interval of a given number of minutes. | 
| [to\_months](duckdb-functions-date-time-intervals.md#athena-duckdb-functions-date-time-to-months) | Returns an interval of a given number of months. | 
| [to\_quarters](duckdb-functions-date-time-intervals.md#athena-duckdb-functions-date-time-to-quarters) | Returns an interval of a given number of quarters, where each quarter is three months. | 
| [to\_seconds](duckdb-functions-date-time-intervals.md#athena-duckdb-functions-date-time-to-seconds) | Returns an interval of a given number of seconds, which can include a fraction of a second. | 
| [to\_timestamp](duckdb-functions-date-time-epoch-conversion.md#athena-duckdb-functions-date-time-to-timestamp) | Returns the `TIMESTAMP WITH TIME ZONE` value that is a given number of seconds after the Unix epoch. | 
| [to\_weeks](duckdb-functions-date-time-intervals.md#athena-duckdb-functions-date-time-to-weeks) | Returns an interval of a given number of weeks. | 
| [to\_years](duckdb-functions-date-time-intervals.md#athena-duckdb-functions-date-time-to-years) | Returns an interval of a given number of years. | 
| [today](duckdb-functions-date-time-current.md#athena-duckdb-functions-date-time-today) | Returns the current date in UTC. | 
| transaction\_timestamp | Alias of [get\_current\_timestamp](duckdb-functions-date-time-current.md#athena-duckdb-functions-date-time-get-current-timestamp). | 
| [try\_strptime](duckdb-functions-date-time-formatting-and-parsing.md#athena-duckdb-functions-date-time-try-strptime) | Parses a string into a timestamp by using a format string, and returns `NULL` when the string does not match. | 
| [week](duckdb-functions-date-time-weeks-and-weekdays.md#athena-duckdb-functions-date-time-week) | Returns the ISO 8601 week number of a date or timestamp. | 
| weekday | Alias of [dayofweek](duckdb-functions-date-time-weeks-and-weekdays.md#athena-duckdb-functions-date-time-dayofweek). | 
| weekofyear | Alias of [week](duckdb-functions-date-time-weeks-and-weekdays.md#athena-duckdb-functions-date-time-week). | 
| [year](duckdb-functions-date-time-parts.md#athena-duckdb-functions-date-time-year) | Returns the year of a date or timestamp, or the number of whole years in an interval. | 
| [yearweek](duckdb-functions-date-time-weeks-and-weekdays.md#athena-duckdb-functions-date-time-yearweek) | Returns the ISO 8601 year and week of a date or timestamp as one number in the form `YYYYWW`. | 