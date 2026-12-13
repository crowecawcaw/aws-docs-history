

# DATE\_DIFF function

DATE\_DIFF returns the number of days between two date expressions. It subtracts *startDate* from *endDate*, so the result is negative when *endDate* is earlier than *startDate*.

## Syntax
<a name="DATE_DIFF_function-synopsis"></a>

```
date_diff(endDate, startDate)
```

## Arguments
<a name="DATE_DIFF_function-arguments"></a>

 *endDate*   
A DATE expression.

*startDate*  
A DATE expression.

## Return type
<a name="DATE_DIFF_function-return-type"></a>

INTEGER

## Example
<a name="DATE_DIFF_function-examples"></a>

The `impressions` table has `event_date` values of `2024-03-01`, `2024-03-15`, and `2024-03-20`. The `purchases` table has `purchase_date` values of `2024-03-31`, `2024-03-10`, and `2024-03-12`. The following example joins the two tables on `user_id` and finds the number of days between each user's impression date and purchase date.

```sql
SELECT i.user_id,
    DATE_DIFF(p.purchase_date, i.event_date) AS days_to_purchase
FROM impressions i
    JOIN purchases p
        ON i.user_id = p.user_id
ORDER BY i.user_id;

user_id | days_to_purchase
--------+-----------------
u-100   | 30
u-101   | -3
u-103   | -10
```