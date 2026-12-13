

# SQL capabilities of AWS Clean Rooms Differential Privacy

AWS Clean Rooms Differential Privacy uses a general-purpose query structure to support complex SQL queries. Custom analysis templates are validated against this structure to ensure that they can run on tables protected by differential privacy. The following table indicates which functions are supported. See [Query structure and syntax](custom-diff-privacy.md#dp-query-structure-syntax) for more information.


<table>
<thead>
  <tr><th>Category</th><th>SQL constructs supported in the Spark analytics engine</th><th>Common table expressions (CTEs)</th><th>Final SELECT clause</th></tr>
</thead>
<tbody>
  <tr><td>Aggregate functions</td><td> <ul><li> ANY_VALUE function </li><li> APPROXIMATE PERCENTILE_DISC function </li><li> AVG function </li><li> COUNT and COUNT DISTINCT functions </li><li> MAX function </li><li> MEDIAN function </li><li> MIN function </li><li> PERCENTILE_CONT function </li><li> STDDEV_SAMP and STDDEV_POP functions </li><li> SUM and SUM DISTINCT functions </li><li> VAR_SAMP and VAR_POP functions </li></ul> </td><td>Supported with the condition that CTEs using differential privacy protected tables must result in data with user-level records. You should write the SELECT expression in those CTEs using <code>`SELECT userIdentifierColumn...'</code> format.</td><td>Supported aggregations: AVG, COUNT, COUNT DISTINCT, STDDEV, and SUM.</td></tr>
  <tr><td>CTEs</td><td>WITH clause, WITH clause subquery</td><td>Supported with the condition that CTEs using differential privacy protected tables must result in data with user-level records. You should write the SELECT expression in those CTEs using <code>`SELECT userIdentifierColumn...'</code> format.</td><td>Not applicable</td></tr>
  <tr><td>Subqueries</td><td> <ul><li> SELECT </li><li> HAVING </li><li> JOIN </li><li> JOIN condition </li><li> FROM </li><li> WHERE </li></ul> </td><td colspan="2">You can have any subquery that doesn't reference differential privacy relations in these constructs. You can have any subquery that references differential privacy relations in a FROM and JOIN clause only.</td></tr>
  <tr><td>Join clauses</td><td> <ul><li> INNER JOIN </li><li> LEFT JOIN </li><li> LEFT SEMI JOIN </li><li> LEFT ANTI JOIN </li><li> RIGHT JOIN </li><li> FULL JOIN </li><li> [JOIN] OR operator </li><li> CROSS JOIN </li></ul> </td><td colspan="2">Supported with the condition that only JOIN functions that are equi-joins on user identifier columns are supported and are mandatory when querying two or more tables with differential privacy turned on. Ensure that the mandatory equi-join conditions are correct. Confirm that the table owner has configured the same user identifier column in all tables so that the definition of a user remains consistent across tables.<br />CROSS JOIN functions are not supported when combining two or more relations with differential privacy turned on.</td></tr>
  <tr><td>Set operators</td><td>UNION, UNION ALL, INTERSECT, EXCEPT | MINUS (these are synonyms)</td><td>UNION, UNION ALL, INTERSECT, EXCEPT | MINUS (these are synonyms)</td><td>Not supported</td></tr>
  <tr><td>Window functions</td><td>Aggregate functions<ul><li> AVG window function </li><li> COUNT window function </li><li> CUME_DIST window function </li><li> DENSE_RANK window function </li><li> FIRST_VALUE window function </li><li> LAG window function </li><li> LAST_VALUE window function </li><li> LEAD window function </li><li> MAX window functions </li><li> MEDIAN window functions </li><li> MIN window functions </li><li> NTH_VALUE window function </li><li> STDDEV_SAMP and STDDEV_POP window function (STDDEV_SAMP and STDDEV are synonyms) </li><li> SUM window functions </li><li> VAR_SAMP and VAR_POP window functions (VAR_SAMP and VARIANCE are synonyms) </li></ul><br />Ranking functions<ul><li> DENSE_RANK window function </li><li> NTILE window function </li><li> PERCENT_RANK window function </li><li> RANK window function </li><li> ROW_NUMBER window function </li></ul></td><td>All are supported with the condition that the user identifier column in the window function's partition clause is required when you query a relation with differential privacy turned on.</td><td>Not supported</td></tr>
  <tr><td>Conditional expressions</td><td> <ul><li> CASE condition expression </li><li> COALESCE expression </li><li> GREATEST and LEAST functions </li><li> NVL and COALESCE functions </li><li> NVL2 function </li><li> NULLIF function </li></ul> </td><td>All are supported</td><td>All are supported</td></tr>
  <tr><td>Conditions</td><td> <ul><li> Comparison condition </li><li> Logical conditions </li><li> Pattern-matching conditions </li><li> BETWEEN range conditions </li><li> Null condition </li></ul> </td><td><code>EXISTS</code> and <code>IN</code> can't be used because they require subqueries. All others are supported.</td><td>All are supported</td></tr>
  <tr><td>Date-time functions</td><td> <ul><li> Date and time functions in transactions </li><li> Concatenation operator </li><li> ADD_MONTHS functions </li><li> CONVERT_TIMEZONE function </li><li> CURRENT_DATE function </li><li> DATEADD function </li><li> DATEDIFF function </li><li> DATE_PART functions </li><li> DATE_TRUNC function </li><li> EXTRACT function </li><li> TO_TIMESTAMP function </li><li> TRUNC function </li><li> Date parts for date or timestamp functions </li></ul> </td><td>All are supported</td><td>All are supported</td></tr>
  <tr><td>String functions</td><td> <ul><li> || (concatenation) operator </li><li> BTRIM function </li><li> CHAR_LENGTH function </li><li> CHARACTER_LENGTH function </li><li> CONCAT function </li><li> LEFT and RIGHT functions </li><li> LEN function </li><li> LENGTH function </li><li> LOWER function </li><li> LPAD and RPAD functions </li><li> LTRIM function </li><li> POSITION functions </li><li> REGEXP_COUNT function </li><li> REGEXP_INSTR function </li><li> REGEXP_REPLACE function </li><li> REGEXP_SUBSTR function </li><li> REPEAT function </li><li> REPLACE function </li><li> REVERSE function </li><li> RTRIM function </li><li> SPLIT_PART function </li><li> SUBSTRING function </li><li> TRANSLATE function </li><li> TRIM functions </li><li> UPPER function </li></ul> </td><td>All are supported</td><td>All are supported</td></tr>
  <tr><td>Data type formatting functions</td><td> <ul><li> CAST function </li><li> TO_CHAR </li><li> TO_DATE function </li><li> TO_NUMBER </li><li> Datetime format strings </li><li> Numeric format strings </li></ul> </td><td>All are supported</td><td>All are supported</td></tr>
  <tr><td>Hash functions</td><td> <ul><li> AES_ENCRYPT </li><li> AES_DECRYPT </li><li> ENCODE </li><li> DECODE </li><li> MD5 function </li><li> SHA1 function </li><li> SHA2 function </li><li> XX_HASH64 </li></ul> </td><td>All are supported</td><td>All are supported</td></tr>
  <tr><td>Mathematical operator symbols</td><td>+, -, *, /, %, and @</td><td>All are supported</td><td>All are supported</td></tr>
  <tr><td>Math functions</td><td> <ul><li> ABS function </li><li> ACOS function </li><li> ASIN function </li><li> ATAN function </li><li> ATAN2 function </li><li> CBRT function </li><li> CEILING (or CEIL) function </li><li> COS function </li><li> COT function </li><li> DEGREES function </li><li> LTRIM function </li><li> EXP function </li><li> FLOOR function </li><li> LN function </li><li> LOG function </li><li> MOD function </li><li> PI function </li><li> POWER function </li><li> RADIANS function </li><li> RANDOM function </li><li> ROUND function </li><li> SIGN function </li><li> SIN function </li><li> SQRT functions </li></ul> </td><td>All are supported</td><td>All are supported</td></tr>
  <tr><td>VARBYTE functions</td><td> <ul><li> UNHEX, </li><li> UNBASE64 </li><li> HEX </li><li>  HLL_SKETCH_AGG, </li><li>  HLL_SKETCH_ESTIMATE </li><li> HLL_UNION </li><li> HLL_UNION_AGG </li></ul> </td><td>All are supported</td><td>All are supported</td></tr>
  <tr><td>JSON</td><td> <ul><li> TO_JSON </li><li> GET_JSON_OBJECT </li></ul> </td><td>All are supported</td><td>All are supported</td></tr>
  <tr><td>Array functions</td><td> <ul><li> ARRAY_CONTAINS </li><li> ARRAY_DISTINCT </li><li> ARRAY_EXCEPT </li><li> ARRAY_INTERSECT </li><li> ARRAY_JOIN </li><li> ARRAY_REMOVE </li><li> ARRAY_SORT </li><li> ARRAY_UNION </li></ul> </td><td>Not supported</td><td>Not supported</td></tr>
  <tr><td>Extended GROUP BY</td><td>GROUPING SETS, ROLLUP, CUBE</td><td>Not supported</td><td>Not supported</td></tr>
  <tr><td>Sort operation</td><td>ORDER BY</td><td>Supported with the condition that an ORDER BY clause is only supported in a window function's partition clause when querying tables with differential privacy turned on.</td><td>Supported</td></tr>
  <tr><td>Row limits</td><td>LIMIT, OFFSET</td><td>Not supported in CTEs using differential privacy protected tables</td><td>All are supported</td></tr>
  <tr><td>Table and column aliasing</td><td>Not applicable</td><td>Supported</td><td>Supported</td></tr>
  <tr><td>Math functions on aggregate functions</td><td>Not applicable</td><td>Supported</td><td>Supported</td></tr>
  <tr><td>Scalar functions within aggregate functions</td><td>Not applicable</td><td>Supported</td><td>Supported</td></tr>
</tbody>
</table>


## Common alternatives for unsupported SQL constructs
<a name="common-alternatives"></a>

The following table lists common alternatives for unsupported SQL constructs.


| Category | SQL construct | Alternative | 
| --- |--- |--- |
| Window functions |  +  LISTAGG <br />+  PERCENTILE\_CONT <br />+  PERCENTILE\_DISC   | You can use the equivalent aggregate function with GROUP BY. | 
| Mathematical operator symbols |  +  $column \|\|/ 2 <br />+  $column \|/ 2 <br />+  $column ^ 2   |  +  CBRT <br />+  SQRT <br />+  POWER($column, 2)   | 
| Scalar functions |  +  SYSDATE <br />+  $column::integer <br />+  convert(type, $column)   |  +  CURRENT\_DATE <br />+  CAST $column AS integer <br />+  CAST $column AS type   | 
| Literals | INTERVAL '1 SECOND' | INTERVAL '1' SECOND | 
| Row limiting | TOP n | LIMIT n | 
| Join |  +  USING <br />+  NATURAL   | ON clause should explicitly contain a join criterion. | 