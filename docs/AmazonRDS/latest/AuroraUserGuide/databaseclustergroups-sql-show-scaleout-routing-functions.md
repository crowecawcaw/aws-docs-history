

# SHOW SCALEOUT ROUTING FUNCTIONS and aurora\_scaleout\_routing\_functions

To list the routing functions in a database cluster group for Aurora, use `SHOW SCALEOUT ROUTING FUNCTIONS` on Aurora MySQL, or `aurora_scaleout_routing_functions` on Aurora PostgreSQL. `SHOW SCALEOUT ROUTING FUNCTIONS` isn't supported with Aurora PostgreSQL.

## Description and syntax
<a name="databaseclustergroups-sql-show-scaleout-routing-functions-syntax"></a>

Lists the names of the routing functions in the group. On Aurora MySQL, the result has the column `Scaleout_routing_functions`. On Aurora PostgreSQL, the result has one text column, named `aurora_scaleout_routing_functions` unless you give an alias, with one name in each row. No system table lists routing functions. On Aurora MySQL, this statement and [SHOW CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-show-create-scaleout-routing-function.md) are how you read them; on Aurora PostgreSQL, this function and `aurora_get_scaleout_routing_functiondef` are how you read them.

------
#### [ Aurora MySQL ]

```sql
SHOW SCALEOUT ROUTING FUNCTIONS;
```

------
#### [ Aurora PostgreSQL ]

```sql
SELECT aurora_scaleout_routing_functions() [AS {{column_alias}}];

SELECT * FROM aurora_scaleout_routing_functions() [AS {{alias}}];
```

------

## Parameters and options
<a name="databaseclustergroups-sql-show-scaleout-routing-functions-parameters"></a>

None. On Aurora MySQL, the statement takes no `LIKE`, `WHERE`, or `FROM` clause. On Aurora PostgreSQL, the function takes no arguments, and a call with an argument fails with SQLSTATE `42883`; it takes no `WHERE` or `LIMIT` clause. Both return every name in the group, whatever database the session is connected to, sorted by the byte order of the name.

## Where it runs and required privileges
<a name="databaseclustergroups-sql-show-scaleout-routing-functions-privileges"></a>

Run the statement on Aurora MySQL, or call the function on Aurora PostgreSQL, at the routing endpoint, in a session that isn't pinned. On Aurora MySQL, a pinned session passes the statement through to the member cluster unchanged. On Aurora PostgreSQL, call it in a query routing session, because the member clusters don't have the function. For the details, see [Where these statements run](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-where-statements-run).

The statement on Aurora MySQL and the function on Aurora PostgreSQL need no privilege for database cluster groups for Aurora. For the full list of these privileges, see [Privileges](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-privileges).

## Usage notes
<a name="databaseclustergroups-sql-show-scaleout-routing-functions-usage"></a>

The statement and the function return names only. Read each definition with [SHOW CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-show-create-scaleout-routing-function.md) on Aurora MySQL, or with `aurora_get_scaleout_routing_functiondef` on Aurora PostgreSQL.

**Aurora PostgreSQL:** The routing layer answers only the two forms in the syntax. `SELECT aurora_scaleout_routing_functions()` works with the simple and extended query protocols and with `PREPARE`. `SELECT * FROM aurora_scaleout_routing_functions()` works only as a simple-query statement. Any other statement that names the function fails with SQLSTATE `0A000`.

## Examples
<a name="databaseclustergroups-sql-show-scaleout-routing-functions-examples"></a>

The following example lists the routing functions in the group.

------
#### [ Aurora MySQL ]

```sql
SHOW SCALEOUT ROUTING FUNCTIONS;
```

------
#### [ Aurora PostgreSQL ]

```sql
SELECT aurora_scaleout_routing_functions();
```

------

## Errors
<a name="databaseclustergroups-sql-show-scaleout-routing-functions-errors"></a>

The statement on Aurora MySQL and the function on Aurora PostgreSQL can return the following errors. For all errors from the routing layer, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

------
#### [ Aurora MySQL ]


| Aurora MySQL | Meaning | 
| --- | --- | 
| [1064](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Syntax error: a form outside the grammar. | 

------
#### [ Aurora PostgreSQL ]


| SQLSTATE | Message | Meaning | 
| --- | --- | --- | 
| [0A000](databaseclustergroups-errors-routing.md) | SHOW can only be used after a member cluster is bound for this transaction | The statement SHOW SCALEOUT ROUTING FUNCTIONS, which Aurora PostgreSQL doesn't support. | 
| [0A000](databaseclustergroups-errors-routing.md) | this form of aurora\_scaleout\_routing\_functions() is not supported in query routing mode; the router answers SELECT aurora\_scaleout\_routing\_functions() [AS x] and SELECT \* FROM aurora\_scaleout\_routing\_functions() [AS t] | The statement names the function in another form, for example with WHERE, LIMIT, a join, a CTE, a subquery, UNION, or EXPLAIN. | 
| [42883](databaseclustergroups-errors-routing.md) | – | The call has an argument, or it ran in a pinned session or a relayed session. | 

------

## Related statements
<a name="databaseclustergroups-sql-show-scaleout-routing-functions-related"></a>

For more information, see the following:
+ [SHOW CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-show-create-scaleout-routing-function.md) (Aurora MySQL) and `aurora_get_scaleout_routing_functiondef` (Aurora PostgreSQL)
+ [CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-create-scaleout-routing-function.md)
+ [SHOW SCALEOUT TABLES](databaseclustergroups-sql-show-scaleout.md) (Aurora MySQL) and `aurora_scaleout_tables` (Aurora PostgreSQL)