

# TO\_CHAR

TO\_CHAR converts a numeric expression to a character string.

## Syntax
<a name="TO_CHAR-synopsis"></a>

```sql
TO_CHAR (numeric_expression, 'format')
```

## Arguments
<a name="TO_CHAR-arguments"></a>

 *numeric\_expression*   
An expression that results in a numeric data type value or a value that can implicitly be coerced to a numeric type. For more information, see [Numeric types](Numeric_types.md). When the format has more 9 positions than the number has digits, TO\_CHAR fills each unused position with a space.  
TO\_CHAR doesn't support 128-bit DECIMAL values. 

 *format*   
The format for the new value. For valid formats, see [Numeric format strings](Numeric_formating.md).

## Return type
<a name="TO_CHAR-return-type"></a>

VARCHAR

## Examples
<a name="TO_CHAR-examples"></a>

**Note**  
TO\_CHAR formats numbers only. To parse a string into a date or timestamp, use [TO\_DATE function](TO_DATE_function.md) or [TO\_TIMESTAMP function](TO_TIMESTAMP.md).

The `impressions` table has `spend` values of `150`, `90`, and `220`. The following example formats each value with two decimal places. Each 9 with no digit to fill becomes a space, so TO\_CHAR pads shorter numbers on the left. For example, 90 with `'999D99'` returns ` 90.00`.

```sql
SELECT spend,
    TO_CHAR(spend, '999D99') AS formatted_spend
FROM impressions;

spend | formatted_spend
------+----------------
150   | 150.00
90    |  90.00
220   | 220.00
```

The following example formats each value as a currency amount by adding the dollar sign.

```sql
SELECT spend,
    TO_CHAR(spend, '$999D99') AS formatted_spend
FROM impressions;

spend | formatted_spend
------+----------------
150   | $150.00
90    | $ 90.00
220   | $220.00
```