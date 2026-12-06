

# Bitwise operators and functions

Use these operators and the `xor` function to combine, invert, and shift the bits of integers and bitstrings. To combine the bits of many rows, see [Boolean and bitwise aggregate functions](duckdb-functions-aggregate-boolean-and-bitwise.md).

## `&` (bitwise AND) operator
<a name="athena-duckdb-functions-numeric-bitwise-and-operator"></a>

Compares the bits of `x` and `y`, and returns a value whose bits are 1 only where both operands have a 1 bit. For example, `12 & 10` returns `8`: 12 is `1100` in binary, 10 is `1010`, and only the bit with the value 8 is set in both. If either operand is `NULL`, the result is `NULL`.

You can also pass two bitstrings of the same length, and the result is a bitstring of that length. A bitstring is a `BIT` value, such as `'1010'::BIT`, which casts the string `'1010'` to `BIT`. Use `&` with a mask to test or keep selected bits, as in `({{flags}} & 4) <> 0`.

### Syntax
<a name="athena-duckdb-functions-numeric-bitwise-and-operator-syntax"></a>

```sql
{{x}} & {{y}}
```

### Arguments
<a name="athena-duckdb-functions-numeric-bitwise-and-operator-arguments"></a>

The `&` (bitwise AND) operator takes the following arguments:

**{{x}}**  
The first value whose bits are compared, as a value of any integer type, such as `INTEGER` or `BIGINT`, or a `BIT` value.

**{{y}}**  
The second value whose bits are compared, of the same kind as `x`. Two `BIT` values must have the same length.

### Return type
<a name="athena-duckdb-functions-numeric-bitwise-and-operator-return-type"></a>

The common integer type of the operands, for example `INTEGER`, or `BIT` for two `BIT` values.

### Examples
<a name="athena-duckdb-functions-numeric-bitwise-and-operator-examples"></a>

The following SQL query returns the bitwise AND of two integers.

```sql
SELECT 91 & 15 AS result
```

The query returns the following result.


| result | 
| --- | 
| `11` | 

The following SQL query returns the bitwise AND of `12` and `10`, and shows that a `NULL` operand returns `NULL`.

```sql
SELECT 12 & 10 AS integers, 5 & NULL AS null_operand
```

The query returns the following result.


| integers | null\_operand | 
| --- | --- | 
| `8` | `NULL` | 

The following SQL query returns the bitwise AND of two bitstrings.

```sql
SELECT '1010'::BIT & '0110'::BIT AS result
```

The query returns the following result.


| result | 
| --- | 
| `0010` | 

The following SQL query shows that `|` and `&` are applied from left to right, and uses parentheses to apply `&` first.

```sql
SELECT
    4 | 1 & 2 AS left_to_right,
    4 | (1 & 2) AS grouped
```

The query returns the following result.


| left\_to\_right | grouped | 
| --- | --- | 
| `0` | `4` | 

### Considerations
<a name="athena-duckdb-functions-numeric-bitwise-and-operator-considerations"></a>

`&` accepts only integers and bitstrings. A `DECIMAL` or `DOUBLE` operand, as in `5 & 1.5`, fails, so cast it to an integer type first. Two `BIT` values of different lengths also make the query fail.

`&`, `|`, `<<`, and `>>` have the same precedence, are applied from left to right, and are applied after `+` and `-`. For example, `4 | 1 & 2` returns `0`, which is `(4 | 1) & 2`. In many programming languages, the same expression returns `4`. Use parentheses to group bitwise operations.

### Differences from Athena engine version 3
<a name="athena-duckdb-functions-numeric-bitwise-and-operator-differences-from-engine-version-3"></a>

Athena engine version 3 computes a bitwise AND with the function `bitwise_and({{x}}, {{y}})`. DuckDB does not have `bitwise_and`, so write `{{x}} & {{y}}` instead.

## `<<` (left shift) operator
<a name="athena-duckdb-functions-numeric-left-shift-operator"></a>

Returns `x` with its bits moved `n` places to the left, with zeros added on the right. For an integer, this multiplies `x` by 2 to the power `n`, so `1 << 4` returns `16`. If either operand is `NULL`, the result is `NULL`.

For a `BIT` value, the bitstring keeps its length. Bits that move past the left end are dropped, and zeros fill in from the right, so `'1011'::BIT << 1` returns `0110`.

### Syntax
<a name="athena-duckdb-functions-numeric-left-shift-operator-syntax"></a>

```sql
{{x}} << {{n}}
```

### Arguments
<a name="athena-duckdb-functions-numeric-left-shift-operator-arguments"></a>

The `<<` (left shift) operator takes the following arguments:

**{{x}}**  
The value whose bits to shift, as a value of any integer type, such as `INTEGER` or `BIGINT`, or a `BIT` value.

**{{n}}**  
The number of places to shift, as a value of any integer type. When `x` is a `BIT` value, `n` is an `INTEGER`.

### Return type
<a name="athena-duckdb-functions-numeric-left-shift-operator-return-type"></a>

The common integer type of `x` and `n`, for example `INTEGER` or `BIGINT`, or `BIT` for a `BIT` value.

### Examples
<a name="athena-duckdb-functions-numeric-left-shift-operator-examples"></a>

The following SQL query shifts the bits of `1` four places to the left.

```sql
SELECT 1 << 4 AS result
```

The query returns the following result.


| result | 
| --- | 
| `16` | 

The following SQL query shifts the bits of `1` to the left by 40 places. It casts `1` to `BIGINT` first, because the result does not fit in an `INTEGER`.

```sql
SELECT CAST(1 AS BIGINT) << 40 AS result
```

The query returns the following result.


| result | 
| --- | 
| `1099511627776` | 

The following SQL query shifts a bitstring one place to the left. The bitstring keeps its length.

```sql
SELECT '1011'::BIT << 1 AS result
```

The query returns the following result.


| result | 
| --- | 
| `0110` | 

The following SQL query shows that `+` is applied before `<<`.

```sql
SELECT 1 << 2 + 1 AS result
```

The query returns the following result.


| result | 
| --- | 
| `8` | 

### Considerations
<a name="athena-duckdb-functions-numeric-left-shift-operator-considerations"></a>

The query fails if the result does not fit in the result type. `1 << 31` fails, because `1` is an `INTEGER` literal. Cast `x` to a wider type, as in `CAST(1 AS BIGINT) << 31`.

The query also fails if an integer `x` is negative, as in `-1 << 2`, or if `n` is negative.

`+` and `-` are applied before `<<`, so `1 << 2 + 1` returns `8`, which is `1 << 3`.

### Differences from Athena engine version 3
<a name="athena-duckdb-functions-numeric-left-shift-operator-differences-from-engine-version-3"></a>

Athena engine version 3 shifts bits to the left with the function `bitwise_left_shift({{x}}, {{n}})`. DuckDB does not have `bitwise_left_shift`, so write `{{x}} << {{n}}` instead.

In Athena engine version 3, `bitwise_left_shift` drops the bits that move past the left end of the type, so `bitwise_left_shift(1, 31)` returns `-2147483648`. In DuckDB, `1 << 31` fails, because the result does not fit in an `INTEGER`. Cast `x` to `BIGINT` first, as in `CAST(1 AS BIGINT) << 31`, which returns `2147483648`.

## `>>` (right shift) operator
<a name="athena-duckdb-functions-numeric-right-shift-operator"></a>

Returns `x` with its bits moved `n` places to the right. Bits that move past the right end are dropped. For an integer, this divides `x` by 2 to the power `n` and rounds down, so `256 >> 4` returns `16`. A negative integer stays negative, so `-16 >> 2` returns `-4`. If either operand is `NULL`, the result is `NULL`.

For a `BIT` value, the bitstring keeps its length, and zeros fill in from the left, so `'1011'::BIT >> 1` returns `0101`.

### Syntax
<a name="athena-duckdb-functions-numeric-right-shift-operator-syntax"></a>

```sql
{{x}} >> {{n}}
```

### Arguments
<a name="athena-duckdb-functions-numeric-right-shift-operator-arguments"></a>

The `>>` (right shift) operator takes the following arguments:

**{{x}}**  
The value whose bits to shift, as a value of any integer type, such as `INTEGER` or `BIGINT`, or a `BIT` value.

**{{n}}**  
The number of places to shift, as a value of any integer type. When `x` is a `BIT` value, `n` is an `INTEGER`.

### Return type
<a name="athena-duckdb-functions-numeric-right-shift-operator-return-type"></a>

The common integer type of `x` and `n`, for example `INTEGER` or `BIGINT`, or `BIT` for a `BIT` value.

### Examples
<a name="athena-duckdb-functions-numeric-right-shift-operator-examples"></a>

The following SQL query shifts the bits of `8` two places to the right.

```sql
SELECT 8 >> 2 AS result
```

The query returns the following result.


| result | 
| --- | 
| `2` | 

The following SQL query shifts a positive and two negative integers. A negative value stays negative, and the result is rounded down.

```sql
SELECT
    256 >> 4 AS positive,
    -16 >> 2 AS negative,
    -17 >> 2 AS rounded_down
```

The query returns the following result.


| positive | negative | rounded\_down | 
| --- | --- | --- | 
| `16` | `-4` | `-5` | 

The following SQL query shifts a bitstring one place to the right. The bitstring keeps its length.

```sql
SELECT '1011'::BIT >> 1 AS result
```

The query returns the following result.


| result | 
| --- | 
| `0101` | 

### Considerations
<a name="athena-duckdb-functions-numeric-right-shift-operator-considerations"></a>

When `n` is negative, or is at least the number of bits in the type, the result is `0`, as in `1 >> 40`.

`+` and `-` are applied before `>>`, so `64 >> 1 + 1` returns `16`, which is `64 >> 2`.

### Differences from Athena engine version 3
<a name="athena-duckdb-functions-numeric-right-shift-operator-differences-from-engine-version-3"></a>

Athena engine version 3 shifts bits to the right with the functions `bitwise_right_shift` and `bitwise_right_shift_arithmetic`. DuckDB does not have these functions, so write `{{x}} >> {{n}}` instead.

In Athena engine version 3, `bitwise_right_shift` fills the bits on the left with zeros, so it returns a positive number for a negative `x`. In DuckDB, `>>` keeps the sign, as `bitwise_right_shift_arithmetic` does in Athena engine version 3, so `-16 >> 2` returns `-4`.

## `|` (bitwise OR) operator
<a name="athena-duckdb-functions-numeric-bitwise-or-operator"></a>

Compares the bits of `x` and `y`, and returns a value whose bits are 1 where either operand has a 1 bit. For example, `12 | 10` returns `14`: 12 is `1100` in binary, 10 is `1010`, and the result is `1110`. If either operand is `NULL`, the result is `NULL`.

You can also pass two `BIT` values of the same length, and the result is a bitstring of that length. Use `|` to set selected bits, as in `{{flags}} | 4`. To concatenate strings, use `||`.

### Syntax
<a name="athena-duckdb-functions-numeric-bitwise-or-operator-syntax"></a>

```sql
{{x}} | {{y}}
```

### Arguments
<a name="athena-duckdb-functions-numeric-bitwise-or-operator-arguments"></a>

The `|` (bitwise OR) operator takes the following arguments:

**{{x}}**  
The first value whose bits are compared, as a value of any integer type, such as `INTEGER` or `BIGINT`, or a `BIT` value.

**{{y}}**  
The second value whose bits are compared, of the same kind as `x`. Two `BIT` values must have the same length.

### Return type
<a name="athena-duckdb-functions-numeric-bitwise-or-operator-return-type"></a>

The common integer type of the operands, for example `INTEGER`, or `BIT` for two `BIT` values.

### Examples
<a name="athena-duckdb-functions-numeric-bitwise-or-operator-examples"></a>

The following SQL query returns the bitwise OR of two integers.

```sql
SELECT 32 | 3 AS result
```

The query returns the following result.


| result | 
| --- | 
| `35` | 

The following SQL query returns the bitwise OR of two integers and of two bitstrings.

```sql
SELECT
    12 | 10 AS integers,
    '1010'::BIT | '0110'::BIT AS bitstrings
```

The query returns the following result.


| integers | bitstrings | 
| --- | --- | 
| `14` | `1110` | 

The following SQL query shows that `|` and `<<` are applied from left to right, and uses parentheses to shift first.

```sql
SELECT
    1 | 2 << 1 AS left_to_right,
    1 | (2 << 1) AS grouped
```

The query returns the following result.


| left\_to\_right | grouped | 
| --- | --- | 
| `6` | `5` | 

### Considerations
<a name="athena-duckdb-functions-numeric-bitwise-or-operator-considerations"></a>

`|` accepts only integers and bitstrings. A `DECIMAL` or `DOUBLE` operand fails, so cast it to an integer type first. Two `BIT` values of different lengths also make the query fail.

`|`, `&`, `<<`, and `>>` have the same precedence and are applied from left to right. For example, `1 | 2 << 1` returns `6`, which is `(1 | 2) << 1`. Use parentheses to group bitwise operations.

### Differences from Athena engine version 3
<a name="athena-duckdb-functions-numeric-bitwise-or-operator-differences-from-engine-version-3"></a>

Athena engine version 3 computes a bitwise OR with the function `bitwise_or({{x}}, {{y}})`. DuckDB does not have `bitwise_or`, so write `{{x}} | {{y}}` instead.

## `~` (bitwise NOT and regular expression match) operator
<a name="athena-duckdb-functions-numeric-bitwise-not-operator"></a>

Returns `x` with every bit inverted: each 0 bit becomes 1, and each 1 bit becomes 0. For a signed integer, the result is `-{{x}} - 1`, so `~12` returns `-13`. For an unsigned integer, the result depends on the size of the type, so `~CAST(0 AS UTINYINT)` returns `255`. For a `BIT` value, the result is a bitstring of the same length. If `x` is `NULL`, the result is `NULL`.

Between two strings, `~` is a regular expression match instead: `{{string}} ~ {{pattern}}` returns `true` if `pattern` matches any part of `string`, the same as `regexp_matches({{string}}, {{pattern}})`. The `!~` operator returns the opposite result.

### Syntax
<a name="athena-duckdb-functions-numeric-bitwise-not-operator-syntax"></a>

```sql
~ {{x}}
{{string}} ~ {{pattern}}
{{string}} !~ {{pattern}}
```

### Arguments
<a name="athena-duckdb-functions-numeric-bitwise-not-operator-arguments"></a>

The `~` (bitwise NOT and regular expression match) operator takes the following arguments:

**{{x}}**  
The value whose bits to invert, as a value of any integer type, such as `INTEGER`, `BIGINT`, or `UTINYINT`, or a `BIT` value.

**{{string}}**  
The string to search, as a `VARCHAR` value. This argument applies to the regular expression form.

**{{pattern}}**  
The regular expression to look for in `string`, as a `VARCHAR` value. This argument applies to the regular expression form.

### Return type
<a name="athena-duckdb-functions-numeric-bitwise-not-operator-return-type"></a>

The type of `x`, for example `INTEGER`, `UTINYINT`, or `BIT`. The regular expression form returns `BOOLEAN`.

### Examples
<a name="athena-duckdb-functions-numeric-bitwise-not-operator-examples"></a>

The following SQL query inverts the bits of an integer.

```sql
SELECT ~12 AS result
```

The query returns the following result.


| result | 
| --- | 
| `-13` | 

The following SQL query inverts the bits of a signed integer, an unsigned integer, and a bitstring.

```sql
SELECT
    ~15 AS signed_integer,
    ~CAST(0 AS UTINYINT) AS unsigned_integer,
    ~'1010'::BIT AS bitstring
```

The query returns the following result.


| signed\_integer | unsigned\_integer | bitstring | 
| --- | --- | --- | 
| `-16` | `255` | `0101` | 

The following SQL query shows that `~` applies to the whole sum that follows it, and uses parentheses to invert only `12`.

```sql
SELECT
    ~12 + 1 AS without_parentheses,
    (~12) + 1 AS with_parentheses
```

The query returns the following result.


| without\_parentheses | with\_parentheses | 
| --- | --- | 
| `-14` | `-12` | 

The following SQL query uses `~` between two strings as a regular expression match. The pattern matches any part of the string unless you anchor it.

```sql
SELECT
    'abc' ~ 'a.c' AS whole_match,
    'xabcx' ~ 'a.c' AS partial_match,
    'xabcx' ~ '^a.c$' AS anchored
```

The query returns the following result.


| whole\_match | partial\_match | anchored | 
| --- | --- | --- | 
| `true` | `true` | `false` | 

### Considerations
<a name="athena-duckdb-functions-numeric-bitwise-not-operator-considerations"></a>

`~` is applied after `+`, `-`, and `*`, so `~12 + 1` returns `-14`, which is `~(12 + 1)`. Parentheses around the operand alone do not change this. To get `-12`, write `(~12) + 1`.

The regular expression form matches anywhere in the string, so `'xabcx' ~ 'a.c'` returns `true`. To match the whole string, anchor the pattern with `^` and `$`, as in `'xabcx' ~ '^a.c$'`, or use the [`regexp_full_match` function](duckdb-functions-string-regular-expressions.md#athena-duckdb-functions-string-regexp-full-match). The match is case-sensitive.

## `xor` function
<a name="athena-duckdb-functions-numeric-xor"></a>

Returns the bitwise exclusive OR of `left` and `right`. Each bit of the result is `1` when exactly one of the two matching input bits is `1`, and `0` otherwise. The function works on the two's complement form of each integer, so it also combines negative numbers bit by bit. If either argument is `NULL`, the result is `NULL`.

`xor` is a function, not an operator. For bitwise AND and OR, use the `&` and `|` operators. To combine the values of many rows with XOR, use the `bit_xor` aggregate function.

### Syntax
<a name="athena-duckdb-functions-numeric-xor-syntax"></a>

```sql
xor({{left}}, {{right}})
```

### Arguments
<a name="athena-duckdb-functions-numeric-xor-arguments"></a>

The `xor` function takes the following arguments:

**{{left}}**  
The first value whose bits are compared, as a value of any integer type, signed or unsigned, or a `BIT` value.

**{{right}}**  
The second value whose bits are compared, of the same kind as `left`. Two `BIT` values must have the same length.

### Return type
<a name="athena-duckdb-functions-numeric-xor-return-type"></a>

The common type of the two arguments, for example `INTEGER` for two `INTEGER` values, or `BIT` for two `BIT` values.

### Examples
<a name="athena-duckdb-functions-numeric-xor-examples"></a>

The following SQL query returns the bitwise exclusive OR of `17` (binary `10001`) and `5` (binary `00101`), which is `20` (binary `10100`).

```sql
SELECT xor(17, 5) AS result
```

The query returns the following result.


| result | 
| --- | 
| `20` | 

The following SQL query returns the bitwise exclusive OR of two bitstrings of the same length.

```sql
SELECT
    xor(
        CAST('1100' AS BIT), CAST('1010' AS BIT)
    ) AS result
```

The query returns the following result.


| result | 
| --- | 
| `0110` | 

The following SQL query passes a negative number. In two's complement, `-1` has every bit set, so the result is every bit of `5` flipped, which is `-6`.

```sql
SELECT xor(-1, 5) AS result
```

The query returns the following result.


| result | 
| --- | 
| `-6` | 

### Considerations
<a name="athena-duckdb-functions-numeric-xor-considerations"></a>

`xor` does not accept `BOOLEAN` values. For the exclusive OR of two conditions, use `{{condition1}} <> {{condition2}}`.

`xor` does not accept `DECIMAL`, `FLOAT`, or `DOUBLE` values. Cast them to an integer type first.

Two `BIT` values of different lengths make the query fail.

### Differences from Athena engine version 3
<a name="athena-duckdb-functions-numeric-xor-differences-from-engine-version-3"></a>

Athena engine version 3 names this function `bitwise_xor`. DuckDB has no `bitwise_xor` function, so use `xor`.