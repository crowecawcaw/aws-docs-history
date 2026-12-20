

# SHOW SCALEOUT TABLES and aurora\_scaleout\_tables

To list the scaleout tables in a database cluster group for Aurora, use `SHOW SCALEOUT TABLES` on Aurora MySQL, or `aurora_scaleout_tables` on Aurora PostgreSQL. `SHOW SCALEOUT TABLES` isn't supported on Aurora PostgreSQL.

## Description and syntax
<a name="databaseclustergroups-sql-show-scaleout-syntax"></a>

Lists the names of the scaleout tables in the whole group. On Aurora MySQL, the result has no database column. The routing layer has no system table that lists scaleout tables, so on Aurora MySQL this statement and [SHOW CREATE SCALEOUT TABLE](databaseclustergroups-sql-show-create-scaleout-table.md) are how you read them. On Aurora PostgreSQL, the result has one text column, named `aurora_scaleout_tables`, with one row for each name, whatever database the session is on. The routing layer answers the call from its own metadata and sends nothing to a member cluster. With `aurora_get_scaleout_tabledef`, this function is how you read the scaleout tables back.

------
#### [ Aurora MySQL ]

```sql
SHOW SCALEOUT TABLES;
```

------
#### [ Aurora PostgreSQL ]

```sql
SELECT aurora_scaleout_tables() [AS {{column_alias}}];

SELECT * FROM aurora_scaleout_tables() [AS {{alias}}];
```

------

## Parameters and options
<a name="databaseclustergroups-sql-show-scaleout-parameters"></a>

None. On Aurora MySQL, the statement takes no `LIKE`, `WHERE`, or `FROM` clause. On Aurora PostgreSQL, the function takes no argument. Both return every name in the group, sorted by the byte order of the name, not by collation.

**Note**  
**Aurora MySQL:** The statement takes no filter clause. A `LIKE` or `WHERE` clause after `SHOW SCALEOUT TABLES` is a syntax error, error 1064. To check one scaleout table, run [SHOW CREATE SCALEOUT TABLE](databaseclustergroups-sql-show-create-scaleout-table.md) with its name.  
**Aurora PostgreSQL:** The routing layer answers only the two forms in the syntax. It refuses a `WHERE` clause, a join, a subquery, `EXPLAIN`, or a `PREPARE` of the `SELECT * FROM` form with SQLSTATE `0A000`. Filter the names in your client. To check one scaleout table, call [aurora\_get\_scaleout\_tabledef](databaseclustergroups-sql-show-create-scaleout-table.md) with its name.  
**Aurora MySQL:** `SHOW TABLES` and `SHOW DATABASES` at the routing endpoint don't list scaleout tables. `SHOW TABLES` lists the router table names of the table-level data mappings in the database. Its list includes the member tables of a scaleout table, by their router table names, and the other router tables in that database. The routing layer builds the list from its data mappings, without contacting a member cluster. `SHOW DATABASES` lists the router database names of all data mappings, and `dbclustergroup_sys` and `dbclustergroup_data_movement`. Both statements accept `LIKE` and `WHERE`. To list scaleout tables, use `SHOW SCALEOUT TABLES`.

## Where it runs and required privileges
<a name="databaseclustergroups-sql-show-scaleout-privileges"></a>

Run the statement on Aurora MySQL, or call the function on Aurora PostgreSQL, at the routing endpoint, in a session that isn't pinned. On Aurora MySQL, a pinned session passes the statement through to the member cluster unchanged. On Aurora PostgreSQL, call it in a query routing session, because the member clusters don't have the function. For the details, see [Where these statements run](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-where-statements-run).

For the privilege that the statement or the function call needs, see [Privileges](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-privileges).

## Usage notes
<a name="databaseclustergroups-sql-show-scaleout-usage"></a>

The statement and the function return names only. Read each definition with [SHOW CREATE SCALEOUT TABLE](databaseclustergroups-sql-show-create-scaleout-table.md) on Aurora MySQL, or with `aurora_get_scaleout_tabledef` on Aurora PostgreSQL.

## Examples
<a name="databaseclustergroups-sql-show-scaleout-examples"></a>

The following example lists the scaleout tables in the group.

------
#### [ Aurora MySQL ]

```sql
SHOW SCALEOUT TABLES;
```

------
#### [ Aurora PostgreSQL ]

```sql
SELECT aurora_scaleout_tables();
```

------

## Errors
<a name="databaseclustergroups-sql-show-scaleout-errors"></a>

The statement on Aurora MySQL and the function on Aurora PostgreSQL can return the following errors. For all errors from the routing layer, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

------
#### [ Aurora MySQL ]


| Aurora MySQL | Meaning | 
| --- | --- | 
| [1064](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Syntax error: a form outside the grammar. | 

------
#### [ Aurora PostgreSQL ]


| SQLSTATE | Meaning | 
| --- | --- | 
| [0A000](databaseclustergroups-errors-routing.md) this form of aurora\_scaleout\_tables() is not supported in query routing mode; the router answers SELECT aurora\_scaleout\_tables() [AS x] and SELECT \* FROM aurora\_scaleout\_tables() [AS t] | The statement wraps the call in a form outside the syntax. | 
| [0A000](databaseclustergroups-errors-routing.md) SHOW can only be used after a member cluster is bound for this transaction | The statement SHOW SCALEOUT TABLES, which Aurora PostgreSQL doesn't support. | 
| [42883](databaseclustergroups-errors-routing.md) function aurora\_scaleout\_tables called with <n> argument(s); expected 0 | The call has an argument. | 

------

## Related statements
<a name="databaseclustergroups-sql-show-scaleout-related"></a>

For more information, see the following:
+ [SHOW CREATE SCALEOUT TABLE](databaseclustergroups-sql-show-create-scaleout-table.md) (Aurora MySQL) and `aurora_get_scaleout_tabledef` (Aurora PostgreSQL)
+ [CREATE SCALEOUT TABLE](databaseclustergroups-sql-create-scaleout-table.md)
+ [SHOW SCALEOUT ROUTING FUNCTIONS](databaseclustergroups-sql-show-scaleout-routing-functions.md) (Aurora MySQL) and `aurora_scaleout_routing_functions` (Aurora PostgreSQL)