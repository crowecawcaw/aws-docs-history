

# Scaleout table and routing function errors

In a database cluster group for Aurora, a scaleout table spreads its rows over member tables in several collocations, by a routing function. Use the following table to find the cause of an error from a routing function or scaleout table statement. For what to do about each error, see [Fixing scaleout table and routing function errors](databaseclustergroups-ts-routing.md#databaseclustergroups-ts-routing-error-fixes-scaleout). For the syntax of these statements, see [Scaleout table statements](databaseclustergroups-sql-scaleout.md). For errors on routed reads and writes to a scaleout table, see [Routing and data mapping errors](databaseclustergroups-errors-routing.md).

## Scaleout table and routing function error codes
<a name="databaseclustergroups-data-mapping-and-scaleout-ddl-errors"></a>

The following table lists the errors for statements that create, change, or drop routing functions and scaleout tables, one error in each row. For the routing functions, see [Routing functions](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-function-availability).

------
#### [ Aurora MySQL ]


| Aurora MySQL code (SQLSTATE) | Message | Cause | 
| --- | --- | --- | 
| 1235 (42000), or the Aurora MySQL partitioning error for the same mistake, such as 1582 (42000), 1517 (HY000), or 1493 (HY000) | The routing layer refuses the routing function definition, for example HASH algorithm name must be a string literal, found '<value>' (1235), Incorrect parameter count in the call to routing function '<function>' (1582), or Duplicate TARGET COLLOCATION name <collocation> (1517) | A CREATE SCALEOUT ROUTING FUNCTION statement has an invalid definition. For every error and its code, see [CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-create-scaleout-routing-function.md). | 
| 1305 (42000) | FUNCTION <name> does not exist. Use MOD, PREFIX, COLUMN or HASH. | The statement names a routing function other than MOD, PREFIX, COLUMN, or HASH. | 
| 1235 (42000) | Parameter data type is incompatible with the routing function type | The routing layer doesn't accept the data type of the routing key for this routing function. For some data types, the routing layer returns the error that Aurora MySQL returns for that type in a partitioning key instead: 1502 for a BLOB, TEXT, or JSON key, 1178 for a spatial key, 1659 for a COLUMN key of a type that Aurora MySQL doesn't allow, 1491 for a MOD key that isn't an integer, and 1063 for a PREFIX key that isn't a string. | 
| 64005 (42000) | TARGET COLLOCATION '<collocation>' not found: no data mapping declares such a router\_collocation\_group (names are case-sensitive) (the message names every missing collocation, separated by commas), or Collocation group '<collocation>' doesn't exist | The routing function names a target collocation that no data mapping declares. | 
| 64022 (42000) | Routing function '<function>' already exists | A routing function with that name exists. | 
| 64025 (42000) | Data mapping '<name>' already exists | The scaleout table name equals a router table name in data\_mappings. | 
| 64000 (42000) | Member '<member>' has no data mapping. Create a data mapping for it. | A member is a cluster name, an unmapped name, or a database-level mapping. A member must be the router table name of a table-level data mapping. | 
| 64040 (42000) | Member '<member>' already belongs to a scaleout table | A member belongs to one scaleout table only. | 
| 64066 (42000) | Scaleout table '<table>' has no member in collocation group '<collocation>', which its routing function targets | Every collocation that the routing function targets needs exactly one member. A member list that misses a collocation, or a DROP MEMBER of the only member in a collocation, fails. | 
| 64024 (42000) | Scaleout table '<table>' already has a member in collocation group '<collocation>' | A member that the statement adds is in a collocation where the table already has a member. | 
| 64065 (42000) | Members '<member>' and '<member>' are in collocation group '<collocation>'. A scaleout table can have only one member per collocation group. | The statement names two members in the same collocation. A table has exactly one member in each target collocation. | 
| 64042 (42000) | Cannot drop routing function '<function>' referenced by scaleout tables | A scaleout table still uses the routing function. | 
| 1064 (42000) | You have an error in your SQL syntax; hash algorithm '<name>' is not supported, or another You have an error in your SQL syntax; ... message | The hash algorithm is unsupported or empty, or a POSITION is 0, is repeated, or isn't on every key column. | 
| 1495 (HY000) | Multiple definition of same value <N> in TARGET COLLOCATION mappings | The routing function maps the same value to two collocations. | 
| 1480 (HY000) | All TARGET COLLOCATION entries must use the same mapping type | The routing function mixes VALUES IN with VALUES IN RANGE. | 
| 1481 (HY000) | MAXVALUE can only be used in the last TARGET COLLOCATION mapping (found in '<collocation>') | MAXVALUE isn't in the last range. | 
| 1488 (HY000) | Field in list of fields for partition function not found in table; unknown column '<column>' in routing function <TYPE> | The PARTITION BY clause names a column that isn't a parameter of the routing function. For a MOD routing function, the routing layer returns error 1054 instead. | 
| 1493 (HY000) | TARGET COLLOCATION '<collocation>' has an inverted VALUES IN RANGE; a range whose low bound exceeds its high bound matches no value, TARGET COLLOCATION '<a>' and '<b>' have overlapping VALUES IN RANGE bounds, TARGET COLLOCATION '<collocation>' has a VALUES IN RANGE whose low bound sorts above its high bound under the routing key's collation '<collation>', so it matches no value, or Routing function '<function>' cannot route this table: TARGET COLLOCATION '<a>' and '<b>' have VALUES IN RANGE bounds that overlap under the routing key's collation '<collation>' | Two ranges overlap, or a range ends below its start. | 
| 1654 (HY000) | TARGET COLLOCATION '<collocation>' has an invalid VALUES IN RANGE bound; each bound must have the type this routing function returns | A COLUMN or PREFIX routing function has a VALUES IN RANGE bound of the wrong type. | 
| 1697 (HY000) | TARGET COLLOCATION '<collocation>' has an invalid VALUES IN RANGE bound; each bound must have the type this routing function returns | A MOD or HASH routing function has a VALUES IN RANGE bound of the wrong type, or a HASH bound above the interval. | 
| 1491 (HY000) | The routing function <function> returns the wrong type for parameter '<parameter>' | A MOD routing function uses a key that isn't an integer. The routing layer returns the engine's error for this key type instead of 1235. | 
| 1113 (42000) | A scaleout table must have at least 1 member | The scaleout table has no members. | 
| 1066 (42000) | Not unique member: '<member>' | The statement names the same member twice. | 
| 1179 (25000) | <statement> is not allowed inside a transaction (opened by BEGIN/START TRANSACTION or SET autocommit=0) | The statement ran inside a transaction or with autocommit off. | 
| 1235 (42000) | Unsupported routing function type. Only MOD, PREFIX, COLUMN and HASH are supported (user-defined function body), or EXPLAIN for SCALEOUT TABLE DDL is not supported yet (EXPLAIN) | The routing function has a user-defined function body, or the statement is an EXPLAIN of a scaleout table or routing function statement. | 
| 64001 (42000) | Scaleout table '<table>' doesn't exist | The statement names a scaleout table that doesn't exist. | 
| 64003 (42000) | Routing function '<function>' doesn't exist | The statement names a routing function that doesn't exist. | 
| 64020 (42000) | Scaleout table '<table>' already exists | A scaleout table with that name exists. | 
| 3168 (HY000) | The database cluster group metadata is temporarily unavailable | The metadata service is unreachable or failing over. Wait briefly, then retry the statement. | 
| 64061 (42000) | Scaleout table '<table>' can't inherit its routing function from '<parent>'. '<parent>' must define its own routing function. | USING ROUTING FUNCTION OF names a table that itself takes its routing function from another table. | 

------
#### [ Aurora PostgreSQL ]


| SQLSTATE | Message | Cause | 
| --- | --- | --- | 
| 42883 | function <name> does not exist; use MOD, PREFIX, COLUMN or HASH | The routing function definition names a function that isn't a routing function. | 
| 0A000 | Unsupported routing function type. Only MOD, PREFIX, COLUMN and HASH are supported | The routing function definition has its own SQL body. Customer-defined routing functions aren't supported. | 
| 42883 | A message that says that the function has the wrong number of arguments. | The routing function definition calls MOD, HASH, PREFIX, or COLUMN with the wrong number of arguments. | 
| 42703 | A message that names the column. | The PARTITION BY clause names a key that isn't a parameter of the routing function. | 
| 42P13 | A message that names the parameter. | The routing function definition declares the same parameter twice. | 
| 0A000 | Routing function must have at least one parameter, or a message that names the missing part. | The routing function definition has no parameter, no TARGET COLLOCATION clause, or a declared parameter that it doesn't use. | 
| 0A000 | A message that says that the constant must be a literal. | A constant in the routing function definition isn't a literal. A number followed by other characters gets 42601 instead. | 
| 0A000 | Parameter data type is incompatible with the routing function type | The routing function doesn't accept the parameter type. For MOD, this includes the spellings int2, int4, int8, serial, smallserial, bigserial, numeric, decimal, and dec. For HASH, this includes types outside its list, for example boolean or numeric. Arrays, domains, and enums also fail with this error. COLUMN accepts the same integer spellings as MOD, plus varchar(n) and char(n). | 
| 42883 | function MOD(<type>) does not exist | The MOD routing function parameter type has no mod() function, for example text or date. The spellings int2, int4, int8, serial, smallserial, bigserial, numeric, decimal, and dec fail with 0A000 instead. MOD accepts smallint, integer (or int), and bigint. | 
| 42704 | hash algorithm "<name>" does not exist | The routing function names a hash algorithm that doesn't exist. An empty algorithm name gets HASH algorithm name must not be empty. | 
| 42704 | data type <type> has no default operator class for routing function <function> | The HASH or COLUMN routing key has a type that Aurora PostgreSQL can't compare or hash, for example json, xml, or a geometric type. The message names the function. | 
| 42704 | data type <type> has no default operator class for access method "hash" | The HASH routing key has the type bit, varbit, money, tsvector, or tsquery. | 
| 42704 | A message that says that no data mapping declares the target collocation. Collocation names are case-sensitive. | A TARGET COLLOCATION names a collocation that no data mapping declares. | 
| 42710 | A message that says that the object already exists. | The routing function or scaleout table already exists. Names are unique across the group. A scaleout table name that equals the table name of a data mapping also gets this error. | 
| 42710 | scaleout table "<table>" already has a member in collocation group "<collocation>" | The statement adds a member in a collocation that already holds a member of the scaleout table. | 
| 42710 | TARGET COLLOCATION name "<collocation>" used more than once | A routing function lists the same collocation twice. | 
| 42704 | A message that says that the member has no data mapping. | A member of the scaleout table has no table-level data mapping. Add the mapping first. | 
| 42P17 | members "<member>" and "<member>" are in collocation group "<collocation>". The hint is A scaleout table can have only one member per collocation group. | Two members of one scaleout table are in the same collocation. | 
| 42P17 | scaleout table "<table>" has no member in collocation group "<collocation>", which its routing function targets (with several collocations: collocation groups "<c1>", "<c2>") | The routing function targets a collocation in which the scaleout table has no member. | 
| 42P17 | scaleout table "<table>" cannot inherit its routing function from "<table>". The hint says that the parent table must define its own routing function. | USING ROUTING FUNCTION OF names a table that inherits its routing function too. | 
| 2BP01 | A message that says that the object is still in use. | A scaleout table uses the routing function, or the member already belongs to a scaleout table. | 
| 22P02, 22003, 42804, or 0A000 | A message that says that the value doesn't have the type that the routing function returns, such as invalid input syntax for type INT: "<value>" for a MOD function. The message gives the type in uppercase. | A VALUES IN value doesn't match the result type of the routing function. Text that can't be parsed gets 22P02, and a value out of range gets 22003. A boolean for a key that is neither boolean nor a string type gets 42804, and other mismatches get 0A000. | 
| 22023 | A message that says that the VALUES IN value is invalid. | The VALUES IN list of one target collocation is longer than 1,024 characters of stored text. See [Limitations](databaseclustergroups-limitations.md). | 
| 42P17 | A message that names the values or ranges. | A VALUES IN RANGE range has its bounds in the wrong order, two ranges overlap, or one value is in two collocations. | 
| 0A000 | A message that names the value. | One VALUES IN list repeats a value, or holds NULL. | 
| 42P16 | A message that says that the routing function mixes value forms. | One routing function uses VALUES IN for some target collocations and VALUES IN RANGE for others. | 
| 0A000 | A message that says that MAXVALUE must be the last upper bound. | MAXVALUE is the upper bound of a range that isn't the last one, and the range doesn't overlap a later range. A misplaced MAXVALUE range that overlaps a later range gets 42P17. | 
| 42P21 | A message that says that the routing key has a different collation. | The routing key collation differs from the routing key of the parent table. See [Scaleout tables](databaseclustergroups-scaleout-tables.md). | 
| 42704 | collation "<collation>" for encoding "<encoding>" does not exist | CREATE SCALEOUT TABLE or ALTER SCALEOUT TABLE names a routing key collation that the routing layer doesn't know, for example a custom collation. | 
| 0A000 | Scaleout table must have at least one member | A CREATE SCALEOUT TABLE statement has an empty MEMBERS list. | 
| 42602 | "<member>" is not a valid member name | A member name in a scaleout table statement isn't in the form db.schema.table. For example, db.t isn't valid. The hint is Use "db.schema.table". | 
| 25001 | <STATEMENT> cannot run inside a transaction block | A routing function or scaleout table statement runs inside a transaction block, including one that a client with autocommit turned off opens for you. | 
| 42704 | A message that says that the object doesn't exist. | The routing function, scaleout table, or data mapping doesn't exist. With IF EXISTS, DROP SCALEOUT TABLE and DROP SCALEOUT ROUTING FUNCTION skip a name that doesn't exist. | 
| 0A000 | A message that says that other tables inherit the routing function. | A DROP SCALEOUT TABLE names a table whose routing function other tables use through USING ROUTING FUNCTION OF. Drop those tables first. | 
| 42501 | permission denied: must have role "DBCLUSTERGROUP\_METADATA\_ADMIN" | A router user without dbclustergroup\_metadata\_admin or dbclustergroup\_super\_admin ran a scaleout table or routing function statement. | 
| 42601 | A syntax error. | The statement is SHOW CREATE SCALEOUT TABLE, SHOW CREATE SCALEOUT ROUTING FUNCTION, or ALTER SCALEOUT ROUTING FUNCTION. A DROP SCALEOUT TABLE with two or more tables, or an ALTER SCALEOUT TABLE with two actions, also gets this error. | 
| 42601 | For an empty routing function name, the message is zero-length delimited identifier at or near """". For an empty scaleout table name, the message is Table name is required for this action. Other empty names get other messages. | A name in a scaleout table or routing function statement is empty (""). | 
| 0A000 | SHOW can only be used after a member cluster is bound for this transaction | SHOW SCALEOUT TABLES and SHOW SCALEOUT ROUTING FUNCTIONS aren't supported through the routing endpoint. In a transaction, a SHOW of a member cluster parameter before the first routed statement also gets this error. | 
| 0A000 | this form of aurora\_scaleout\_tables() is not supported in query routing mode; the router answers SELECT aurora\_scaleout\_tables() [AS x] and SELECT \* FROM aurora\_scaleout\_tables() [AS t]. Other listing functions get the same message with their own name. | A statement uses a listing function with WHERE, JOIN, a subquery, EXPLAIN, or another form than the two shown. A listing function called with arguments gets 42883. | 
| 42602 | Identifier name '<name>' is invalid: <reason> | A collocation name in CREATE SCALEOUT ROUTING FUNCTION isn't valid. A collocation name accepts only letters, digits, \_, $, and -. | 
| 0A000 | RENAME list must not rename a table to its own name | A RENAME list renames a table to its current name. | 
| 42P07 | RENAME list must not contain duplicate target names | A RENAME list gives the same target name twice. | 
| 0A000 | scaleout table '<table>' would have <n> members; the limit is <max> | A scaleout table statement would give the table more than 10,000 members. | 
| 0A000 | A message that the routing function targets more collocations than a scaleout table can have members | A routing function would target more than 10,000 collocations. This limit applies to each routing function. | 

------

**Note**  
**Aurora MySQL:**  
A `CREATE OR REPLACE SCALEOUT ROUTING FUNCTION` statement returns error 1235 (42000), `This operation is not supported in query routing mode. Use the cluster endpoint directly or pin the session to a member cluster.` The routing layer doesn't recognize `CREATE OR REPLACE` as scaleout DDL.  
**Aurora PostgreSQL:**  
A `CREATE OR REPLACE SCALEOUT ROUTING FUNCTION` statement returns `0A000`. No `CREATE OR REPLACE` or `ALTER` form of the routing function statement exists. To change a routing function, create a new one and point the scaleout table at it.

**Note**  
**Aurora MySQL:**  
A change of routing function on a table that holds rows returns no error. `ALTER ... DROP ROUTING FUNCTION` and `ADD ROUTING FUNCTION` both succeed, and the rows stay where they are. Under the new function, reads of those keys return 0 rows, so the data appears to be missing. With no routing function bound, a query returns error 1235, `Scaleout table '{{table_name}}' has no routing function name`. If another table inherits the function, `DROP ROUTING FUNCTION` returns error 1235, `cannot clear routing on scaleout table '{{table_name}}': other scaleout tables inherit its routing function`.  
**Aurora PostgreSQL:**  
A change of routing function on a table that holds rows returns no error. `ALTER SCALEOUT TABLE ... DROP ROUTING FUNCTION` and `ADD ROUTING FUNCTION` change only the routing metadata, and the rows stay where they are. Rows that the new function places on another member cluster aren't moved. If the table's key collation differs from the key of the table that it routes through, the statement fails with `42P21`. With no routing function bound, a query fails with `0A000`, `Scaleout table '{{table_name}}' has no routing function name`. If another table inherits the function, `DROP ROUTING` or `DROP ROUTING FUNCTION` fails with `0A000`, `cannot clear routing on scaleout table '{{table_name}}': other scaleout tables inherit its routing function`.

**Note**  
**Aurora MySQL:**  
For a member table whose database or routing key column is missing on its member cluster, `CREATE SCALEOUT TABLE` succeeds without validating either. Queries and inserts then return the member cluster's error: 1049 `Unknown database`, 1146 `Table '{{db_name}}.{{table_name}}' doesn't exist`, or 1054 `Unknown column '{{column_name}}' in 'where clause'`.  
**Aurora PostgreSQL:**  
`CREATE SCALEOUT TABLE` doesn't check that the member tables exist on their member clusters, or that they have the routing key columns. It checks only the routing metadata, such as the data mapping of each member, that each member belongs to no other scaleout table, and how the members cover the collocations. Queries and inserts then return the member cluster's error, such as `42P01` or `42703`.