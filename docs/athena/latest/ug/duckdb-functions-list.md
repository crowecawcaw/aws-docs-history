

# List and array functions and operators in DuckDB

Use list and array functions and operators to build, change, search, and measure lists and fixed-size arrays, and to compute the distance or the similarity between two vectors of numbers.

DuckDB has two types for an ordered sequence of values that all have the same type. A `LIST` can hold any number of elements, so two values of the same list type can have different lengths. You write a list as a literal in square brackets, such as `[1, 2, 3]`. You write its type as the element type followed by empty brackets, such as `INTEGER[]`.

An `ARRAY` holds a fixed number of elements. That number is part of its type, such as `INTEGER[2]` for exactly two `INTEGER` elements. To create an `ARRAY`, cast a list to an array type, as in `[1, 2]::INTEGER[2]` or `CAST([1, 2] AS INTEGER[2])`. The cast fails if the list does not have exactly that number of elements. You can also use the [`array_value` function](duckdb-functions-list-creating-and-combining.md#athena-duckdb-functions-list-array-value).

Query results show a `LIST` and an `ARRAY` the same way, for example `[1, 2]`, and they show string elements without quotation marks. To see which type a value has, use the [`typeof` function](duckdb-functions-utility-types-and-expressions.md#athena-duckdb-functions-utility-typeof).

Most functions in this category take lists, including many functions whose names start with `array_`, such as `array_append` and `array_reverse`. When you pass an `ARRAY` to one of these functions, the result is a `LIST`.

The vector functions `array_cosine_similarity`, `array_cosine_distance`, `array_distance`, `array_inner_product`, and `array_negative_inner_product` work the other way. They need `ARRAY` arguments with `FLOAT` or `DOUBLE` elements. To compute the same values for lists, use `list_cosine_similarity`, `list_cosine_distance`, `list_distance`, `list_inner_product`, and `list_negative_inner_product`. The exception is `array_cross_product`, which takes `ARRAY` values of size 3 but also accepts a list of exactly three numbers and converts it for you.

Positions in a list start at `1`, so `[10, 20, 30][1]` returns `10`.

Several functions in this category, such as `list_transform`, `list_filter`, `list_reduce`, and `invoke`, take a lambda function as an argument. A lambda function is an expression with named parameters. Each of these functions calls its lambda function, for example once for each element of a list. Write it with the `lambda` keyword, the parameter names separated by commas, a colon, and the expression, as in `lambda x: x + 1`. For two parameters, write `lambda x, y: x + y`. DuckDB does not accept the arrow form, such as `x -> x + 1`, and the query fails. The page for each of these functions says what the parameters of its lambda function hold. For more information about lambda functions, see [Lambda functions](duckdb-expressions.md#athena-duckdb-expressions-lambdas).

Apache Iceberg tables cannot store `ARRAY` values. To store one, cast it to a list first, as in `CAST({{vector}} AS DOUBLE[])`.

**Topics**
+ [Create and join](duckdb-functions-list-creating-and-combining.md)
+ [Elements](duckdb-functions-list-length-and-elements.md)
+ [Add and remove](duckdb-functions-list-adding-and-removing.md)
+ [Search and sets](duckdb-functions-list-search-and-sets.md)
+ [Sort and reverse](duckdb-functions-list-sorting-and-reversing.md)
+ [Range and unnest](duckdb-functions-list-ranges-and-unnesting.md)
+ [Lambda functions](duckdb-functions-list-lambda-functions.md)
+ [List aggregates](duckdb-functions-list-general-aggregates.md)
+ [List statistics](duckdb-functions-list-statistical-aggregates.md)
+ [Vector math](duckdb-functions-list-vector-math.md)

The following table lists the list and array functions and operators, with a link to the description of each one.


| Function or operator | Description | 
| --- | --- | 
| [&&](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-overlap-operator) | Tests whether two lists have at least one element in common. | 
| <-> | Alias of [list\_distance](duckdb-functions-list-vector-math.md#athena-duckdb-functions-list-list-distance). | 
| <=> | Alias of [list\_cosine\_distance](duckdb-functions-list-vector-math.md#athena-duckdb-functions-list-list-cosine-distance). | 
| <@ | Alias of [list\_has\_all](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-has-all). | 
| @> | Alias of [list\_has\_all](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-has-all). | 
| aggregate | Alias of [list\_aggregate](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-aggregate). | 
| apply | Alias of [list\_transform](duckdb-functions-list-lambda-functions.md#athena-duckdb-functions-list-list-transform). | 
| array\_aggr | Alias of [list\_aggregate](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-aggregate). | 
| array\_aggregate | Alias of [list\_aggregate](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-aggregate). | 
| [array\_append](duckdb-functions-list-adding-and-removing.md#athena-duckdb-functions-list-array-append) | Adds an element to the end of a list. | 
| array\_apply | Alias of [list\_transform](duckdb-functions-list-lambda-functions.md#athena-duckdb-functions-list-list-transform). | 
| array\_cat | Alias of [list\_concat](duckdb-functions-list-creating-and-combining.md#athena-duckdb-functions-list-list-concat). | 
| array\_concat | Alias of [list\_concat](duckdb-functions-list-creating-and-combining.md#athena-duckdb-functions-list-list-concat). | 
| array\_contains | Alias of [list\_contains](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-contains). | 
| [array\_cosine\_distance](duckdb-functions-list-vector-math.md#athena-duckdb-functions-list-array-cosine-distance) | Returns the cosine distance between two fixed-size arrays of numbers, which is 1 minus their cosine similarity. | 
| [array\_cosine\_similarity](duckdb-functions-list-vector-math.md#athena-duckdb-functions-list-array-cosine-similarity) | Returns the cosine similarity of two fixed-size arrays of numbers. | 
| [array\_cross\_product](duckdb-functions-list-vector-math.md#athena-duckdb-functions-list-array-cross-product) | Returns the cross product of two arrays of three numbers. | 
| [array\_distance](duckdb-functions-list-vector-math.md#athena-duckdb-functions-list-array-distance) | Returns the Euclidean distance between two fixed-size arrays of numbers. | 
| array\_distinct | Alias of [list\_distinct](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-distinct). | 
| array\_dot\_product | Alias of [array\_inner\_product](duckdb-functions-list-vector-math.md#athena-duckdb-functions-list-array-inner-product). | 
| [array\_extract](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-array-extract) | Returns one element of a list, one field of a struct, or one character of a string. | 
| array\_filter | Alias of [list\_filter](duckdb-functions-list-lambda-functions.md#athena-duckdb-functions-list-list-filter). | 
| array\_grade\_up | Alias of [list\_grade\_up](duckdb-functions-list-sorting-and-reversing.md#athena-duckdb-functions-list-list-grade-up). | 
| array\_has | Alias of [list\_contains](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-contains). | 
| array\_has\_all | Alias of [list\_has\_all](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-has-all). | 
| array\_has\_any | Alias of [list\_has\_any](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-has-any). | 
| array\_indexof | Alias of [list\_position](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-position). | 
| [array\_inner\_product](duckdb-functions-list-vector-math.md#athena-duckdb-functions-list-array-inner-product) | Returns the inner product, also called the dot product, of two fixed-size arrays of numbers. | 
| array\_intersect | Alias of [list\_intersect](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-intersect). | 
| [array\_length](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-array-length) | Returns the number of elements in a list or an array. | 
| array\_negative\_dot\_product | Alias of [array\_negative\_inner\_product](duckdb-functions-list-vector-math.md#athena-duckdb-functions-list-array-negative-inner-product). | 
| [array\_negative\_inner\_product](duckdb-functions-list-vector-math.md#athena-duckdb-functions-list-array-negative-inner-product) | Returns the negative of the inner product of two fixed-size arrays of numbers. | 
| [array\_pop\_back](duckdb-functions-list-adding-and-removing.md#athena-duckdb-functions-list-array-pop-back) | Returns a list without its last element. | 
| [array\_pop\_front](duckdb-functions-list-adding-and-removing.md#athena-duckdb-functions-list-array-pop-front) | Returns a list without its first element. | 
| array\_position | Alias of [list\_position](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-position). | 
| [array\_prepend](duckdb-functions-list-adding-and-removing.md#athena-duckdb-functions-list-array-prepend) | Adds an element to the start of a list, with the element as the first argument. | 
| [array\_push\_back](duckdb-functions-list-adding-and-removing.md#athena-duckdb-functions-list-array-push-back) | Adds an element to the end of a list, like `array_append`. | 
| [array\_push\_front](duckdb-functions-list-adding-and-removing.md#athena-duckdb-functions-list-array-push-front) | Adds an element to the start of a list, with the list as the first argument. | 
| array\_reduce | Alias of [list\_reduce](duckdb-functions-list-lambda-functions.md#athena-duckdb-functions-list-list-reduce). | 
| array\_resize | Alias of [list\_resize](duckdb-functions-list-adding-and-removing.md#athena-duckdb-functions-list-list-resize). | 
| [array\_reverse](duckdb-functions-list-sorting-and-reversing.md#athena-duckdb-functions-list-array-reverse) | Reverses the order of the elements in a list. | 
| array\_reverse\_sort | Alias of [list\_reverse\_sort](duckdb-functions-list-sorting-and-reversing.md#athena-duckdb-functions-list-list-reverse-sort). | 
| array\_select | Alias of [list\_select](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-list-select). | 
| array\_slice | Alias of [list\_slice](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-list-slice). | 
| array\_sort | Alias of [list\_sort](duckdb-functions-list-sorting-and-reversing.md#athena-duckdb-functions-list-list-sort). | 
| [array\_to\_json](duckdb-functions-list-creating-and-combining.md#athena-duckdb-functions-list-array-to-json) | Converts a list or array to a JSON array. | 
| [array\_to\_string](duckdb-functions-list-creating-and-combining.md#athena-duckdb-functions-list-array-to-string) | Joins the elements of a list into one string, with a separator between them. | 
| array\_transform | Alias of [list\_transform](duckdb-functions-list-lambda-functions.md#athena-duckdb-functions-list-list-transform). | 
| array\_unique | Alias of [list\_unique](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-unique). | 
| [array\_value](duckdb-functions-list-creating-and-combining.md#athena-duckdb-functions-list-array-value) | Creates a fixed-size `ARRAY` from its arguments. | 
| array\_where | Alias of [list\_where](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-list-where). | 
| array\_zip | Alias of [list\_zip](duckdb-functions-list-creating-and-combining.md#athena-duckdb-functions-list-list-zip). | 
| [cardinality](duckdb-functions-struct-map-maps.md#athena-duckdb-functions-struct-map-cardinality) | Returns the number of elements in a list. It also counts the entries of a map. The struct, map, and union functions topic describes it. | 
| char\_length | Alias of [length](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-length). | 
| character\_length | Alias of [length](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-length). | 
| filter | Alias of [list\_filter](duckdb-functions-list-lambda-functions.md#athena-duckdb-functions-list-list-filter). | 
| [flatten](duckdb-functions-list-creating-and-combining.md#athena-duckdb-functions-list-flatten) | Combines the inner lists of a list of lists into one list. | 
| [generate\_series](duckdb-functions-list-ranges-and-unnesting.md#athena-duckdb-functions-list-generate-series) | Returns a list, or a set of rows, of the values from a start value through a stop value. | 
| [generate\_subscripts](duckdb-functions-list-ranges-and-unnesting.md#athena-duckdb-functions-list-generate-subscripts) | Returns the positions of the elements of a list, one row for each position. | 
| grade\_up | Alias of [list\_grade\_up](duckdb-functions-list-sorting-and-reversing.md#athena-duckdb-functions-list-list-grade-up). | 
| [invoke](duckdb-functions-list-lambda-functions.md#athena-duckdb-functions-list-invoke) | Calls a lambda function with the arguments that you pass. | 
| len | Alias of [length](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-length). | 
| [length](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-length) | Returns the number of characters in a string, elements in a list, or bits in a bitstring. | 
| list\_aggr | Alias of [list\_aggregate](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-aggregate). | 
| [list\_aggregate](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-aggregate) | Runs an aggregate function, chosen by name, over the elements of a list. | 
| [list\_any\_value](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-list-any-value) | Returns the first element of a list that is not `NULL`. | 
| [list\_append](duckdb-functions-list-adding-and-removing.md#athena-duckdb-functions-list-list-append) | Adds an element to the end of a list. | 
| list\_apply | Alias of [list\_transform](duckdb-functions-list-lambda-functions.md#athena-duckdb-functions-list-list-transform). | 
| [list\_approx\_count\_distinct](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-approx-count-distinct) | Returns an approximate count of the distinct elements of a list that are not `NULL`. | 
| [list\_avg](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-avg) | Returns the average of the elements of a list. | 
| [list\_bit\_and](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-bit-and) | Returns the bitwise AND of the non-NULL elements of a list of integers. | 
| [list\_bit\_or](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-bit-or) | Returns the bitwise OR of the non-NULL elements of a list of integers. | 
| [list\_bit\_xor](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-bit-xor) | Returns the bitwise exclusive OR (XOR) of the non-NULL elements of a list of integers. | 
| [list\_bool\_and](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-bool-and) | Tests whether every non-NULL element of a list of Boolean values is `true`. | 
| [list\_bool\_or](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-bool-or) | Tests whether at least one non-NULL element of a list of Boolean values is `true`. | 
| list\_cat | Alias of [list\_concat](duckdb-functions-list-creating-and-combining.md#athena-duckdb-functions-list-list-concat). | 
| [list\_concat](duckdb-functions-list-creating-and-combining.md#athena-duckdb-functions-list-list-concat) | Concatenates two or more lists into one list. | 
| [list\_contains](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-contains) | Tests whether a list contains a given value. | 
| [list\_cosine\_distance](duckdb-functions-list-vector-math.md#athena-duckdb-functions-list-list-cosine-distance) | Returns 1 minus the cosine similarity of two equal-length lists of numbers, which measures how different their directions are. | 
| [list\_cosine\_similarity](duckdb-functions-list-vector-math.md#athena-duckdb-functions-list-list-cosine-similarity) | Returns the cosine of the angle between two equal-length lists of numbers, treated as vectors. | 
| [list\_count](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-list-count) | Returns the number of non-NULL elements in a list. | 
| [list\_distance](duckdb-functions-list-vector-math.md#athena-duckdb-functions-list-list-distance) | Returns the straight-line (Euclidean) distance between two equal-length lists of numbers that represent points. | 
| [list\_distinct](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-distinct) | Returns the distinct non-`NULL` values of a list, in no defined order. | 
| list\_dot\_product | Alias of [list\_inner\_product](duckdb-functions-list-vector-math.md#athena-duckdb-functions-list-list-inner-product). | 
| list\_element | Alias of [list\_extract](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-list-extract). | 
| [list\_entropy](duckdb-functions-list-statistical-aggregates.md#athena-duckdb-functions-list-list-entropy) | Returns the Shannon entropy, in bits, of the values in a list. | 
| [list\_extract](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-list-extract) | Returns the element at a given position in a list, or the character at a given position in a string. | 
| [list\_filter](duckdb-functions-list-lambda-functions.md#athena-duckdb-functions-list-list-filter) | Keeps the list elements that meet a condition written as a lambda function. | 
| [list\_first](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-list-first) | Returns the first element of a list, even when that element is `NULL`. | 
| [list\_grade\_up](duckdb-functions-list-sorting-and-reversing.md#athena-duckdb-functions-list-list-grade-up) | Returns the positions of the elements of a list, in the order that sorts the elements. | 
| list\_has | Alias of [list\_contains](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-contains). | 
| [list\_has\_all](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-has-all) | Tests whether a list contains every element of a second list. | 
| [list\_has\_any](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-has-any) | Tests whether two lists have at least one element in common. | 
| [list\_histogram](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-histogram) | Counts how often each element occurs in a list and returns the counts as a map. | 
| list\_indexof | Alias of [list\_position](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-position). | 
| [list\_inner\_product](duckdb-functions-list-vector-math.md#athena-duckdb-functions-list-list-inner-product) | Returns the inner product (dot product) of two lists of numbers that have the same length. | 
| [list\_intersect](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-intersect) | Returns the distinct elements that two lists have in common. | 
| [list\_kurtosis](duckdb-functions-list-statistical-aggregates.md#athena-duckdb-functions-list-list-kurtosis) | Returns the sample excess kurtosis of the numbers in a list. | 
| [list\_kurtosis\_pop](duckdb-functions-list-statistical-aggregates.md#athena-duckdb-functions-list-list-kurtosis-pop) | Returns the population excess kurtosis of the numbers in a list. | 
| [list\_last](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-list-last) | Returns the last element of a list, even when that element is `NULL`. | 
| [list\_mad](duckdb-functions-list-statistical-aggregates.md#athena-duckdb-functions-list-list-mad) | Returns the median absolute deviation of the elements of a list. | 
| [list\_max](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-max) | Returns the largest element of a list. | 
| [list\_median](duckdb-functions-list-statistical-aggregates.md#athena-duckdb-functions-list-list-median) | Returns the middle value of the elements of a list. | 
| [list\_min](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-min) | Returns the smallest element of a list. | 
| [list\_mode](duckdb-functions-list-statistical-aggregates.md#athena-duckdb-functions-list-list-mode) | Returns the most frequent element of a list. | 
| list\_negative\_dot\_product | Alias of [list\_negative\_inner\_product](duckdb-functions-list-vector-math.md#athena-duckdb-functions-list-list-negative-inner-product). | 
| [list\_negative\_inner\_product](duckdb-functions-list-vector-math.md#athena-duckdb-functions-list-list-negative-inner-product) | Returns the negative of the inner product (dot product) of two lists of numbers that have the same length. | 
| list\_pack | Alias of [list\_value](duckdb-functions-list-creating-and-combining.md#athena-duckdb-functions-list-list-value). | 
| [list\_position](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-position) | Returns the position of the first occurrence of an element in a list. | 
| [list\_prepend](duckdb-functions-list-adding-and-removing.md#athena-duckdb-functions-list-list-prepend) | Adds an element to the start of a list. | 
| [list\_product](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-product) | Multiplies the elements of a list and returns the product. | 
| [list\_reduce](duckdb-functions-list-lambda-functions.md#athena-duckdb-functions-list-list-reduce) | Combines the elements of a list into one value by applying a lambda function to each element in turn. | 
| [list\_resize](duckdb-functions-list-adding-and-removing.md#athena-duckdb-functions-list-list-resize) | Changes the number of elements in a list by removing elements from the end or by adding elements to the end. | 
| [list\_reverse](duckdb-functions-list-sorting-and-reversing.md#athena-duckdb-functions-list-list-reverse) | Reverses the order of the elements in a list. | 
| [list\_reverse\_sort](duckdb-functions-list-sorting-and-reversing.md#athena-duckdb-functions-list-list-reverse-sort) | Returns a list with its elements in descending order, from largest to smallest. | 
| [list\_select](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-list-select) | Returns the elements of a list at the positions that you specify. | 
| [list\_sem](duckdb-functions-list-statistical-aggregates.md#athena-duckdb-functions-list-list-sem) | Returns the standard error of the mean of the elements of a list. | 
| [list\_skewness](duckdb-functions-list-statistical-aggregates.md#athena-duckdb-functions-list-list-skewness) | Returns the skewness of the elements of a list. | 
| [list\_slice](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-list-slice) | Returns the part of a list or string between a start position and an end position. | 
| [list\_sort](duckdb-functions-list-sorting-and-reversing.md#athena-duckdb-functions-list-list-sort) | Returns a list with its elements in ascending or descending order. | 
| [list\_stddev\_pop](duckdb-functions-list-statistical-aggregates.md#athena-duckdb-functions-list-list-stddev-pop) | Returns the population standard deviation of the elements of a list. | 
| [list\_stddev\_samp](duckdb-functions-list-statistical-aggregates.md#athena-duckdb-functions-list-list-stddev-samp) | Returns the sample standard deviation of the elements of a list. | 
| [list\_string\_agg](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-string-agg) | Joins the elements of a list into one string, separated by commas. | 
| [list\_sum](duckdb-functions-list-general-aggregates.md#athena-duckdb-functions-list-list-sum) | Returns the sum of the elements of a list. | 
| [list\_transform](duckdb-functions-list-lambda-functions.md#athena-duckdb-functions-list-list-transform) | Applies a lambda function to each element of a list, and returns the list of results. | 
| [list\_unique](duckdb-functions-list-search-and-sets.md#athena-duckdb-functions-list-list-unique) | Returns the number of distinct values in a list, not counting `NULL`. | 
| [list\_value](duckdb-functions-list-creating-and-combining.md#athena-duckdb-functions-list-list-value) | Returns a list that holds the values that you pass as arguments. | 
| [list\_var\_pop](duckdb-functions-list-statistical-aggregates.md#athena-duckdb-functions-list-list-var-pop) | Returns the population variance of the elements of a list. | 
| [list\_var\_samp](duckdb-functions-list-statistical-aggregates.md#athena-duckdb-functions-list-list-var-samp) | Returns the sample variance of the elements of a list. | 
| [list\_where](duckdb-functions-list-length-and-elements.md#athena-duckdb-functions-list-list-where) | Returns the elements of a list at the positions where a mask list of `BOOLEAN` values is `true`. | 
| [list\_zip](duckdb-functions-list-creating-and-combining.md#athena-duckdb-functions-list-list-zip) | Combines several lists, position by position, into one list of unnamed structs. | 
| [range](duckdb-functions-list-ranges-and-unnesting.md#athena-duckdb-functions-list-range) | Returns a list, or a table, of evenly spaced numbers or timestamps from a start value up to, but not including, a stop value. | 
| reduce | Alias of [list\_reduce](duckdb-functions-list-lambda-functions.md#athena-duckdb-functions-list-list-reduce). | 
| [unnest](duckdb-functions-list-ranges-and-unnesting.md#athena-duckdb-functions-list-unnest) | Expands a list into rows, one row for each element. | 