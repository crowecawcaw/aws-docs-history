

# Date parts for date or timestamp functions

The following table identifies the date part and time part names and abbreviations that the DATE\_PART and EXTRACT functions accept. Both functions accept these names, but they take the part in different ways:
+ DATE\_PART takes the part as a quoted string, for example `DATE_PART('year', event_time)`.
+ EXTRACT takes the part as an unquoted keyword, for example `EXTRACT(YEAR FROM event_time)`.

The day of week and day of year row labels are descriptive and aren't valid tokens. For those parts, pass `dayofweek`, `dow`, or `doy`.

**Note**  
The `qtr` abbreviation works only with DATE\_PART. With EXTRACT, use `quarter` instead.


| Date part or time part  | Names and abbreviations  | 
| --- | --- | 
| year, years  | y, yr, yrs  | 
| quarter  | qtr  | 
| month, months  | mon, mons  | 
| week, weeks  | w <br />Returns the ISO week number of the year. | 
| day of week  | dayofweek, dow <br />Returns an integer from 1 to 7, where Sunday is 1.  | 
| day of year  | doy  | 
| day, days  | d <br />Returns the day of the month. In DATE\_PART and EXTRACT, `D` is an abbreviation for the day of the month. In datetime format strings, the pattern letter `D` means the day of the year, and `d` means the day of the month. For more information, see [Datetime format strings](FORMAT_strings.md).   | 
| hour, hours  | h, hr, hrs  | 
| minute, minutes  | m, min, mins  | 
| second, seconds  | s, sec, secs <br />Returns a DECIMAL(8, 6) that includes the fractional seconds. All other parts return an INTEGER. | 

## Variations in results with seconds
<a name="Dateparts_for_datetime_functions-variations-in-results"></a>

The EXTRACT and DATE\_PART functions return an INTEGER for the specified date or time part. When the part is SECOND, they return a DECIMAL(8, 6) that includes the fractional seconds.