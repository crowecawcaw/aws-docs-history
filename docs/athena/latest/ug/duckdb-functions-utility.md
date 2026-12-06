

# Utility functions in DuckDB

**Topics**
+ [Conditionals](duckdb-functions-utility-conditionals-and-errors.md)
+ [Data types](duckdb-functions-utility-types-and-expressions.md)
+ [Current session](duckdb-functions-utility-session-information.md)
+ [UUIDs](duckdb-functions-utility-uuids.md)
+ [File listing](duckdb-functions-utility-file-listing.md)
+ [Hashes and bins](duckdb-functions-utility-sort-keys-bins-hashes.md)
+ [Variants](duckdb-functions-utility-variant-values.md)
+ [Enums](duckdb-functions-utility-enum-types.md)

The following table lists the utility functions, with a link to the description of each one.


| Function | Description | 
| --- | --- | 
| [alias](duckdb-functions-utility-types-and-expressions.md#athena-duckdb-functions-utility-alias) | Returns the name that the engine gives an expression, as a string. | 
| [assert\_true](duckdb-functions-utility-conditionals-and-errors.md#athena-duckdb-functions-utility-assert-true) | Makes the query fail when a condition is not true, and otherwise returns `NULL`. | 
| [can\_cast\_implicitly](duckdb-functions-utility-types-and-expressions.md#athena-duckdb-functions-utility-can-cast-implicitly) | Returns whether the engine can convert a value of one data type to another data type without an explicit cast. | 
| [cast\_to\_type](duckdb-functions-utility-types-and-expressions.md#athena-duckdb-functions-utility-cast-to-type) | Converts a value to the data type of another value. | 
| [constant\_or\_null](duckdb-functions-utility-conditionals-and-errors.md#athena-duckdb-functions-utility-constant-or-null) | Returns `NULL` if any argument after the first is `NULL`, and otherwise returns the first argument. | 
| [create\_sort\_key](duckdb-functions-utility-sort-keys-bins-hashes.md#athena-duckdb-functions-utility-create-sort-key) | Builds a single value that sorts in the same order as one or more values with the sort orders that you choose. | 
| [current\_catalog](duckdb-functions-utility-session-information.md#athena-duckdb-functions-utility-current-catalog) | Returns the name of the engine's own database, which is not the name of the catalog that your query uses. | 
| [current\_database](duckdb-functions-utility-session-information.md#athena-duckdb-functions-utility-current-database) | Returns the name of the engine's own database, which is not the name of an AWS Glue database. | 
| [current\_role](duckdb-functions-utility-session-information.md#athena-duckdb-functions-utility-current-role) | Returns the fixed string `duckdb`, not the IAM identity that runs the query. | 
| [current\_schema](duckdb-functions-utility-session-information.md#athena-duckdb-functions-utility-current-schema) | Returns the name of the engine's own default schema, which is not the database that your query uses. | 
| [current\_schemas](duckdb-functions-utility-session-information.md#athena-duckdb-functions-utility-current-schemas) | Returns the list of schemas on the engine's search path. | 
| [current\_user](duckdb-functions-utility-session-information.md#athena-duckdb-functions-utility-current-user) | Returns the engine's fixed user name, `duckdb`. | 
| [enum\_code](duckdb-functions-utility-enum-types.md#athena-duckdb-functions-utility-enum-code) | Returns the position of an `ENUM` value in its `ENUM` type, starting at `0`. | 
| [enum\_first](duckdb-functions-utility-enum-types.md#athena-duckdb-functions-utility-enum-first) | Returns the value that comes first in the list of values of an `ENUM` type. | 
| [enum\_last](duckdb-functions-utility-enum-types.md#athena-duckdb-functions-utility-enum-last) | Returns the value that comes last in the list of values of an `ENUM` type. | 
| [enum\_range](duckdb-functions-utility-enum-types.md#athena-duckdb-functions-utility-enum-range) | Returns a list of the values that an `ENUM` type defines, in the order of the type. | 
| [enum\_range\_boundary](duckdb-functions-utility-enum-types.md#athena-duckdb-functions-utility-enum-range-boundary) | Returns the values of an `ENUM` type from one value through another, as a list. | 
| [equi\_width\_bins](duckdb-functions-utility-sort-keys-bins-hashes.md#athena-duckdb-functions-utility-equi-width-bins) | Splits a range of values into bins of equal width and returns the list of their upper bounds, which you can pass to `histogram`. | 
| [error](duckdb-functions-utility-conditionals-and-errors.md#athena-duckdb-functions-utility-error) | Fails the query with an error message that you choose. | 
| gen\_random\_uuid | Alias of [uuid](duckdb-functions-utility-uuids.md#athena-duckdb-functions-utility-uuid). | 
| [get\_type](duckdb-functions-utility-types-and-expressions.md#athena-duckdb-functions-utility-get-type) | Returns a `TYPE` value that describes the data type of an expression. | 
| [glob](duckdb-functions-utility-file-listing.md#athena-duckdb-functions-utility-glob) | Lists the files in Amazon S3 whose paths match a glob pattern. | 
| [hash](duckdb-functions-utility-sort-keys-bins-hashes.md#athena-duckdb-functions-utility-hash) | Returns a 64-bit hash of one or more values. | 
| [if](duckdb-functions-utility-conditionals-and-errors.md#athena-duckdb-functions-utility-if) | Returns one of two values, depending on whether a condition is true. | 
| [in\_search\_path](duckdb-functions-utility-session-information.md#athena-duckdb-functions-utility-in-search-path) | Tests whether a schema of a database is in the search path of the current session. | 
| [make\_type](duckdb-functions-utility-types-and-expressions.md#athena-duckdb-functions-utility-make-type) | Builds a data type from a type name and the type's parameters. | 
| [nullif](duckdb-functions-utility-conditionals-and-errors.md#athena-duckdb-functions-utility-nullif) | Returns `NULL` if two values are equal, and otherwise returns the first value. | 
| [replace\_type](duckdb-functions-utility-types-and-expressions.md#athena-duckdb-functions-utility-replace-type) | Casts every part of a value that has one data type to another data type, including parts inside nested values. | 
| session\_user | Alias of [current\_user](duckdb-functions-utility-session-information.md#athena-duckdb-functions-utility-current-user). | 
| [stats](duckdb-functions-utility-types-and-expressions.md#athena-duckdb-functions-utility-stats) | Returns the statistics that the engine has about an expression when it plans the query. | 
| [typeof](duckdb-functions-utility-types-and-expressions.md#athena-duckdb-functions-utility-typeof) | Identifies the data type of an expression and returns its name, such as `INTEGER`. | 
| user | Alias of [current\_user](duckdb-functions-utility-session-information.md#athena-duckdb-functions-utility-current-user). | 
| [uuid](duckdb-functions-utility-uuids.md#athena-duckdb-functions-utility-uuid) | Returns a random version 4 UUID. | 
| [uuid\_extract\_timestamp](duckdb-functions-utility-uuids.md#athena-duckdb-functions-utility-uuid-extract-timestamp) | Returns the creation time that is stored in a version 7 UUID. | 
| [uuid\_extract\_version](duckdb-functions-utility-uuids.md#athena-duckdb-functions-utility-uuid-extract-version) | Returns the version number of a UUID. | 
| uuidv4 | Alias of [uuid](duckdb-functions-utility-uuids.md#athena-duckdb-functions-utility-uuid). | 
| [uuidv7](duckdb-functions-utility-uuids.md#athena-duckdb-functions-utility-uuidv7) | Returns a version 7 UUID, which starts with its creation time. | 
| [variant\_array\_length](duckdb-functions-utility-variant-values.md#athena-duckdb-functions-utility-variant-array-length) | Returns the number of elements in a `VARIANT` array. | 
| [variant\_contains](duckdb-functions-utility-variant-values.md#athena-duckdb-functions-utility-variant-contains) | Tests whether a `VARIANT` value contains another `VARIANT` value at any level. | 
| [variant\_exists](duckdb-functions-utility-variant-values.md#athena-duckdb-functions-utility-variant-exists) | Tests whether a `VARIANT` object has a key. | 
| [variant\_extract](duckdb-functions-utility-variant-values.md#athena-duckdb-functions-utility-variant-extract) | Returns the value of an object key or an array element from a `VARIANT` value. | 
| [variant\_extract\_string](duckdb-functions-utility-variant-values.md#athena-duckdb-functions-utility-variant-extract-string) | Returns the value of an object key in a `VARIANT` value as text. | 
| [variant\_group\_array](duckdb-functions-utility-variant-values.md#athena-duckdb-functions-utility-variant-group-array) | Collects the values of a group into a `VARIANT` array. | 
| [variant\_group\_object](duckdb-functions-utility-variant-values.md#athena-duckdb-functions-utility-variant-group-object) | Collects the key-value pairs of a group into a `VARIANT` object. | 
| [variant\_keys](duckdb-functions-utility-variant-values.md#athena-duckdb-functions-utility-variant-keys) | Returns the keys of a `VARIANT` object. | 
| [variant\_type](duckdb-functions-utility-variant-values.md#athena-duckdb-functions-utility-variant-type) | Returns the type name of a `VARIANT` value or of a value in a `VARIANT` object. | 
| [variant\_typeof](duckdb-functions-utility-variant-values.md#athena-duckdb-functions-utility-variant-typeof) | Returns the detailed type of a `VARIANT` value. | 
| [version](duckdb-functions-utility-session-information.md#athena-duckdb-functions-utility-version) | Returns the release line of open-source DuckDB that the engine is built from. | 