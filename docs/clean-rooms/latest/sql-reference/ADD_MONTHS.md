

# ADD\_MONTHS function

ADD\_MONTHS adds the specified number of months to a date value or expression. The [DATE\_ADD](DATE_ADD_function.md) function provides similar functionality. 

## Syntax
<a name="ADD_MONTHS-synopsis"></a>

```sql
ADD_MONTHS(date, integer)
```

## Arguments
<a name="ADD_MONTHS-arguments"></a>

 *date*   
A DATE column or expression, or a string that represents a date, such as `'2024-03-31'`. If the result month has fewer days than the day of *date*, the result is the last day of that month. Otherwise, the result has the same day number as *date*. For example, adding 1 month to `2024-03-31` returns `2024-04-30`, and adding 1 month to `2024-04-30` returns `2024-05-30`.

 *integer*   
A positive or negative integer. Use a negative number to subtract months from dates. 

## Return type
<a name="ADD_MONTHS-return-type"></a>

DATE

## Example
<a name="ADD_MONTHS-example"></a>

The `purchases` table has `purchase_date` values of `2024-03-31`, `2024-03-10`, and `2024-03-12`. The following example adds 1 month to each date. Because April has 30 days, adding 1 month to `2024-03-31` returns `2024-04-30`.

```sql
SELECT user_id,
    ADD_MONTHS(purchase_date, 1) AS plus_one_month
FROM purchases;

user_id | plus_one_month
--------+---------------
u-100   | 2024-04-30
u-103   | 2024-04-10
u-101   | 2024-04-12
```