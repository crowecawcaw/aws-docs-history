

# SHOW CREATE SCALEOUT ROUTING FUNCTION and aurora\_get\_scaleout\_routing\_functiondef

To read back the definition of a routing function in a database cluster group for Aurora, use `SHOW CREATE SCALEOUT ROUTING FUNCTION` on Aurora MySQL, or `aurora_get_scaleout_routing_functiondef` on Aurora PostgreSQL. `SHOW CREATE SCALEOUT ROUTING FUNCTION` isn't supported with Aurora PostgreSQL.

## Description and syntax
<a name="databaseclustergroups-sql-show-create-scaleout-routing-function-syntax"></a>

Returns the definition of one routing function. On Aurora MySQL, the result has the columns `Scaleout Routing Function` and `Create Scaleout Routing Function`. On Aurora PostgreSQL, the result is one text value in one column, named `aurora_get_scaleout_routing_functiondef` unless you give an alias. The column holds the `CREATE SCALEOUT ROUTING FUNCTION` statement, which the routing layer builds from the stored definition, not from the statement as you typed it. No system table lists routing functions. On Aurora MySQL, this statement is the way to read a definition back. On Aurora PostgreSQL, this function and [aurora\_scaleout\_routing\_functions](databaseclustergroups-sql-show-scaleout-routing-functions.md) are how you read them.

------
#### [ Aurora MySQL ]

```sql
SHOW CREATE SCALEOUT ROUTING FUNCTION {{function_name}};
```

------
#### [ Aurora PostgreSQL ]

```sql
SELECT aurora_get_scaleout_routing_functiondef('{{function_name}}') [AS {{column_alias}}];
```

------

## Parameters and options
<a name="databaseclustergroups-sql-show-create-scaleout-routing-function-parameters"></a>

The statement on Aurora MySQL and the function on Aurora PostgreSQL take the following parameter.

{{function\_name}}  
The routing function to show. On Aurora PostgreSQL, pass it as a text literal. The routing layer reads it like a table name: an unquoted name folds to lower case. For a mixed-case name, write the quotes inside the literal, for example `'"Tenant_RF"'`. Pass the name without a schema. A name with a schema fails with SQLSTATE `XX000`. A `NULL` argument returns `NULL`. The routing layer refuses an argument that isn't a literal, and a call with the wrong number of arguments.

## Where it runs and required privileges
<a name="databaseclustergroups-sql-show-create-scaleout-routing-function-privileges"></a>

Run the statement on Aurora MySQL, or call the function on Aurora PostgreSQL, at the routing endpoint, in a session that isn't pinned. On Aurora MySQL, a pinned session passes the statement through to the member cluster unchanged. On Aurora PostgreSQL, call it in a query routing session, because the member clusters don't have the function. For the details, see [Where these statements run](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-where-statements-run).

The statement on Aurora MySQL and the function on Aurora PostgreSQL need no privilege for database cluster groups for Aurora. For the full list of these privileges, see [Privileges](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-privileges).

## Usage notes
<a name="databaseclustergroups-sql-show-create-scaleout-routing-function-usage"></a>

Read each definition back by name, and keep a copy with your export of the data mappings. To find the names, run [SHOW SCALEOUT ROUTING FUNCTIONS](databaseclustergroups-sql-show-scaleout-routing-functions.md) on Aurora MySQL, or `aurora_scaleout_routing_functions` on Aurora PostgreSQL.

**Aurora PostgreSQL:** The routing layer answers `SELECT aurora_get_scaleout_routing_functiondef(...) [AS {{alias}}]`, with an optional `LIMIT` or `OFFSET`. This form works with the simple and extended query protocols and with `PREPARE`. The routing layer refuses other statements that name the function, such as one with `WHERE` or `ORDER BY`, or an expression over the call. These fail with SQLSTATE `0A000`.

## Examples
<a name="databaseclustergroups-sql-show-create-scaleout-routing-function-examples"></a>

The following example shows the definition of `tenant_rf`.

------
#### [ Aurora MySQL ]

```sql
SHOW CREATE SCALEOUT ROUTING FUNCTION tenant_rf;
```

------
#### [ Aurora PostgreSQL ]

```sql
SELECT aurora_get_scaleout_routing_functiondef('tenant_rf');
```

------

## Errors
<a name="databaseclustergroups-sql-show-create-scaleout-routing-function-errors"></a>

The statement on Aurora MySQL and the function on Aurora PostgreSQL can return the following errors. For all errors from the routing layer, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

------
#### [ Aurora MySQL ]


| Aurora MySQL | Meaning | 
| --- | --- | 
| [1064](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Syntax error: a form outside the grammar. | 
| [1305](databaseclustergroups-errors-scaleout.md#databaseclustergroups-data-mapping-and-scaleout-ddl-errors) FUNCTION <name> does not exist (42000) | No routing function has that name. | 

------
#### [ Aurora PostgreSQL ]


| SQLSTATE | Message | Meaning | 
| --- | --- | --- | 
| [42601](databaseclustergroups-errors-routing.md) | – | Syntax error: the statement SHOW CREATE SCALEOUT ROUTING FUNCTION, which Aurora PostgreSQL doesn't support. | 
| [0A000](databaseclustergroups-errors-routing.md) | – | The statement names the function in a form that the routing layer doesn't answer. | 
| [42883](databaseclustergroups-errors-routing.md) | function "<function\_name>" does not exist | No routing function has this name. Call aurora\_scaleout\_routing\_functions() for the names. | 
| [42883](databaseclustergroups-errors-routing.md) | function aurora\_get\_scaleout\_routing\_functiondef called with <n> argument(s); expected 1 | The call has the wrong number of arguments. | 
| [42883](databaseclustergroups-errors-routing.md) | – | The call ran in a pinned session or a relayed session, and the member cluster has no such function. | 

------

## Related statements
<a name="databaseclustergroups-sql-show-create-scaleout-routing-function-related"></a>

For more information, see the following:
+ [SHOW SCALEOUT ROUTING FUNCTIONS](databaseclustergroups-sql-show-scaleout-routing-functions.md) (Aurora MySQL) and `aurora_scaleout_routing_functions` (Aurora PostgreSQL)
+ [CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-create-scaleout-routing-function.md)
+ [SHOW CREATE SCALEOUT TABLE](databaseclustergroups-sql-show-create-scaleout-table.md) (Aurora MySQL) and `aurora_get_scaleout_tabledef` (Aurora PostgreSQL)