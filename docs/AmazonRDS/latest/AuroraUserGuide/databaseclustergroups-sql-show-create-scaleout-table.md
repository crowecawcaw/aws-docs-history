

# SHOW CREATE SCALEOUT TABLE and aurora\_get\_scaleout\_tabledef

To read back the definition of a scaleout table in a database cluster group for Aurora, use `SHOW CREATE SCALEOUT TABLE` on Aurora MySQL, or `aurora_get_scaleout_tabledef` on Aurora PostgreSQL. `SHOW CREATE SCALEOUT TABLE` isn't supported on Aurora PostgreSQL.

## Description and syntax
<a name="databaseclustergroups-sql-show-create-scaleout-table-syntax"></a>

Returns the full definition of one scaleout table. On Aurora MySQL, the result has the columns `Scaleout Table` and `Create Scaleout Table`. The routing layer has no system table that lists scaleout tables, so on Aurora MySQL this statement is the way to read a definition back. On Aurora PostgreSQL, the result is one row in one text column, named `aurora_get_scaleout_tabledef`. The routing layer answers the call from its own metadata and sends nothing to a member cluster, and a `NULL` argument returns `NULL`.

------
#### [ Aurora MySQL ]

```sql
SHOW CREATE SCALEOUT TABLE {{table_name}};
```

------
#### [ Aurora PostgreSQL ]

```sql
SELECT aurora_get_scaleout_tabledef('{{table_name}}') [AS {{column_alias}}];
```

------

## Parameters and options
<a name="databaseclustergroups-sql-show-create-scaleout-table-parameters"></a>

The statement on Aurora MySQL and the function on Aurora PostgreSQL take the following parameter.

{{table\_name}}  
The scaleout table to show. On Aurora MySQL, you can qualify it with a database, or select the database first with `USE`. On Aurora PostgreSQL, pass it as a string literal. The routing layer reads the name like a `regclass` value. An unquoted name folds to lower case. To keep the case of a mixed-case name, double-quote it inside the literal, for example `'"Orders"'`. Pass the name without a schema. A name with a schema, such as `'public.orders'`, fails with SQLSTATE `XX000`. A non-literal argument or a wrong number of arguments returns an error.

## Where it runs and required privileges
<a name="databaseclustergroups-sql-show-create-scaleout-table-privileges"></a>

Run the statement on Aurora MySQL, or call the function on Aurora PostgreSQL, at the routing endpoint, in a session that isn't pinned. On Aurora MySQL, a pinned session passes the statement through to the member cluster unchanged. On Aurora PostgreSQL, call it in a query routing session, because the member clusters don't have the function. For the details, see [Where these statements run](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-where-statements-run).

For the privilege that the statement or the function call needs, see [Privileges](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-privileges).

## Usage notes
<a name="databaseclustergroups-sql-show-create-scaleout-table-usage"></a>

Keep the following in mind when you use the statement or the function.
+ Read each definition back by name, and keep a copy with your export of the data mappings. To find the names, run [SHOW SCALEOUT TABLES](databaseclustergroups-sql-show-scaleout.md) on Aurora MySQL, or call `aurora_scaleout_tables` on Aurora PostgreSQL. You can also keep your own list.
+ On Aurora MySQL, `DESCRIBE SCALEOUT TABLE` isn't supported; use this statement instead. On Aurora PostgreSQL, use this function to read the definition of a scaleout table.
+ On Aurora MySQL, `DESCRIBE` and `SHOW COLUMNS` of a scaleout table return error 1146 unless you set [scaleout\_tables\_preferred\_member](databaseclustergroups-sql-set-scaleout-tables-preferred-member.md), which names the member table that answers them.
+ **Aurora PostgreSQL:** The routing layer answers `SELECT aurora_get_scaleout_tabledef(...) [AS {{alias}}]`, with an optional `LIMIT` or `OFFSET`. It refuses other statements that name the function with SQLSTATE `0A000`, such as one with a `WHERE` clause or an expression over the call. Other examples are a join, a subquery, and `EXPLAIN`.

## Examples
<a name="databaseclustergroups-sql-show-create-scaleout-table-examples"></a>

------
#### [ Aurora MySQL ]

The following example shows the definition of `orders` on Aurora MySQL, after it selects the database `db`.

```sql
USE db;
SHOW CREATE SCALEOUT TABLE orders;
```

------
#### [ Aurora PostgreSQL ]

The following example shows the definition of the scaleout table `orders`.

```sql
SELECT aurora_get_scaleout_tabledef('orders');
```

------

## Errors
<a name="databaseclustergroups-sql-show-create-scaleout-table-errors"></a>

The statement on Aurora MySQL and the function on Aurora PostgreSQL can return the following errors. For all errors from the routing layer, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

------
#### [ Aurora MySQL ]


| Aurora MySQL | Meaning | 
| --- | --- | 
| [1064](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Syntax error, such as DESCRIBE SCALEOUT TABLE. | 
| [1146](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) Table '<db>.<table>' doesn't exist | DESCRIBE or SHOW COLUMNS of a scaleout table with no preferred member table. Use SHOW CREATE SCALEOUT TABLE, or set a preferred member table. | 

------
#### [ Aurora PostgreSQL ]


| SQLSTATE | Meaning | 
| --- | --- | 
| [42601](databaseclustergroups-errors-routing.md) | Syntax error: the statement SHOW CREATE SCALEOUT TABLE, which Aurora PostgreSQL doesn't support. | 
| [42883](databaseclustergroups-errors-routing.md) function aurora\_get\_scaleout\_tabledef called with <n> argument(s); expected 1 | The call has the wrong number of arguments. | 
| [42P01](databaseclustergroups-errors-routing.md) relation "<table\_name>" does not exist | No scaleout table has this name. Call aurora\_scaleout\_tables() for the names, and pass one name without a schema. | 
| [0A000](databaseclustergroups-errors-routing.md) this expression form using aurora\_get\_scaleout\_tabledef is not supported in query routing mode; ... | The statement wraps the call in a form that the routing layer doesn't answer. Use the bare SELECT form in the syntax. | 
| [0A000](databaseclustergroups-errors-routing.md) this query on ... across member clusters is not supported: the scaleout table <table> has members on more than one of the member clusters | A catalog read targets the member tables of a scaleout table on several member clusters. Use aurora\_get\_scaleout\_tabledef instead. | 

------

## Related statements
<a name="databaseclustergroups-sql-show-create-scaleout-table-related"></a>

For more information, see the following:
+ [SHOW SCALEOUT TABLES](databaseclustergroups-sql-show-scaleout.md) (Aurora MySQL) and `aurora_scaleout_tables` (Aurora PostgreSQL)
+ [CREATE SCALEOUT TABLE](databaseclustergroups-sql-create-scaleout-table.md)
+ **Aurora MySQL:** [SET scaleout\_tables\_preferred\_member](databaseclustergroups-sql-set-scaleout-tables-preferred-member.md)
+ [SHOW CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-show-create-scaleout-routing-function.md) (Aurora MySQL) and `aurora_get_scaleout_routing_functiondef` (Aurora PostgreSQL)