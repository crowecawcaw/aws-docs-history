

# SELECT FROM dbclustergroup\_sys.data\_mappings

Use `SELECT ... FROM dbclustergroup_sys.data_mappings` to read the data mappings of a database cluster group for Aurora: which member cluster holds each database or table, under which router name, and in which collocation. On Aurora PostgreSQL, a data mapping can also hold a schema.

## Description
<a name="databaseclustergroups-sql-select-data-mappings-description"></a>

Reads data mappings. The routing layer answers the read from its own state, so the read reaches no member cluster and doesn't test routing. To test routing, query a mapped table by its router name.

For the columns of the table, see [data\_mappings](databaseclustergroups-sysviews-data-mappings.md). For the concepts, see [Data mappings and collocations](databaseclustergroups-data-mappings.md). To change the mappings, see [Changing data mappings](databaseclustergroups-changing-mappings.md).

## Syntax
<a name="databaseclustergroups-sql-select-data-mappings-syntax"></a>

The select list, the optional `WHERE` clause, and the optional `LIMIT` clause take the forms that the parameters describe.

------
#### [ Aurora MySQL ]

```sql
SELECT { * | {{column}} [AS {{alias}}] [, {{column}} [AS {{alias}}] ...] | COUNT(*) [AS {{alias}}] }
  FROM dbclustergroup_sys.data_mappings [[AS] {{table_alias}}]
 [WHERE { {{column}} = '{{value}}' | ({{column}}, {{column}} [, ...]) = ('{{value}}', '{{value}}' [, ...]) }]
 [LIMIT {{row_count}} [OFFSET {{offset}}] | LIMIT {{offset}}, {{row_count}}];
```

------
#### [ Aurora PostgreSQL ]

```sql
SELECT { * | {{column}} [AS {{alias}}] [, {{column}} [AS {{alias}}] ...] | COUNT(*) [AS {{alias}}] }
  FROM dbclustergroup_sys.data_mappings [[AS] {{table_alias}}]
 [WHERE { {{column}} = '{{value}}' | ({{column}}, {{column}} [, ...]) = ('{{value}}', '{{value}}' [, ...]) }]
 [LIMIT {{row_count}} [OFFSET {{offset}}]];
```

------

## Parameters and options
<a name="databaseclustergroups-sql-select-data-mappings-parameters"></a>

The select list names what to return. The `WHERE` and `LIMIT` clauses are optional.

\*  
Every column of `data_mappings`. You can't combine `*` with another select item.

column  
A column of `data_mappings`, such as `router_db_name` or `member_cluster_alias`. You can give it an alias with `AS`, and you can qualify it with the table alias, such as `m.router_db_name`. A qualifier must name this table or its alias.

COUNT(\*)  
The number of matching rows. It must be the only select item. You can give it an alias with `AS`.

WHERE  
Optional. One equality, or one tuple equality, on any column except `db_cluster_identifier`. Every value is a single-quoted string. Without `WHERE`, the statement returns every mapping. On Aurora PostgreSQL, it returns every mapping that the session can list. To match the database-level row of a database, use `(router_db_name, router_table_name) = ('app', '')` on Aurora MySQL, or `(router_db_name, router_schema_name) = ('db', '')` on Aurora PostgreSQL.

**Aurora MySQL:** LIMIT row\_count [OFFSET offset], or LIMIT offset, row\_count**Aurora PostgreSQL:** LIMIT row\_count [OFFSET offset]  
Optional. Returns at most `row_count` rows after skipping `offset` rows. Each value is a non-negative integer literal. On Aurora PostgreSQL, `OFFSET` without `LIMIT`, `FETCH FIRST`, and parameter values as bounds aren't supported.

## Where it runs and required privileges
<a name="databaseclustergroups-sql-select-data-mappings-privileges"></a>

Run the statement at the routing endpoint, in a session in query routing mode that isn't pinned. A pinned session passes the statement through to its member cluster, where it fails. You can run it inside a transaction. On Aurora MySQL, you can run it with `autocommit=0`.

**Aurora PostgreSQL:** The rows that you see depend on the database of the session. A session on the reserved login database `postgres_dbclustergroup` sees every mapping of the group. A session on one of your databases sees only the mappings whose `router_db_name` is that database. The other rows are absent from the result, and the read returns no error for them.

The router user needs `dbclustergroup_metadata_read_only`, `dbclustergroup_metadata_admin`, or `dbclustergroup_super_admin`. Without one, the read fails with error 1227 on Aurora MySQL or SQLSTATE `42501` on Aurora PostgreSQL. `dbclustergroup_move_admin` alone doesn't allow reading `data_mappings`. For all privileges for database cluster groups for Aurora, see [Routing layer privileges](databaseclustergroups-router-users.md#databaseclustergroups-router-users-privileges).

## Usage notes
<a name="databaseclustergroups-sql-select-data-mappings-usage"></a>

Keep the following in mind when you use the statement.
+ The routing layer refuses `ORDER BY`, `GROUP BY`, `HAVING`, `DISTINCT`, joins, subqueries, common table expressions, and locking reads such as `FOR UPDATE`. On Aurora MySQL, in the select list, it refuses every function and expression except a standalone `COUNT(*)`. On Aurora PostgreSQL, in the `WHERE` clause, it refuses `AND`, `OR`, `IN` lists, and operators other than `=`, each with SQLSTATE `0A000`. Sort, group, and combine the rows in your client. For the query shapes that work, see [Filters the system tables accept](databaseclustergroups-system-views.md#databaseclustergroups-sysviews-filters).
+ A `WHERE` on a shared value, such as `router_collocation_group`, `member_cluster_alias`, or `router_db_name`, matches every row with that value. A lookup by cluster name can return several rows, because the same cluster name can exist on several member clusters.
+ A database-level row holds an empty string, not `NULL`, in its table columns, and on Aurora PostgreSQL in its schema columns too. A comparison with `NULL` matches no row.
+ To filter by member cluster, use `member_cluster_alias`. The routing layer refuses `db_cluster_identifier` in a `WHERE` clause.
+ **Aurora MySQL:** `LIMIT` applies to the result after `COUNT(*)`. `SELECT COUNT(*) ... LIMIT 0` returns no row, and `LIMIT 1` returns the count.
+ On Aurora MySQL, while no one changes the mappings, every read returns rows in the same order, so consecutive `LIMIT ... OFFSET` pages cover the table with no gaps and no repeats. A mapping change between pages can shift rows. To export the table, read it with one `SELECT` and no `LIMIT`. On Aurora PostgreSQL, export from a session on `postgres_dbclustergroup`. See [Exporting the mappings before and after a change](databaseclustergroups-changing-mappings.md#databaseclustergroups-export-mappings).
+ **Aurora MySQL:** On Aurora MySQL, the routing layer refuses a text `PREPARE` and a binary-protocol prepare of this statement. Send it as plain text, for example with `useServerPrepStmts=false` in MySQL Connector/J.

  **Aurora PostgreSQL:** The routing layer answers the read through the extended query protocol, and through `PREPARE` and `EXECUTE`, with bound values.
+ The routing layer doesn't support `EXPLAIN` of this statement.

## Examples
<a name="databaseclustergroups-sql-select-data-mappings-examples"></a>

The following examples read the data mappings in several ways. The first reads every mapping, and the others filter with one equality or one tuple equality, count the matching rows, or page through the table.

------
#### [ Aurora MySQL ]

```sql
SELECT * FROM dbclustergroup_sys.data_mappings;

SELECT * FROM dbclustergroup_sys.data_mappings
 WHERE member_cluster_alias = 'member-b';

SELECT * FROM dbclustergroup_sys.data_mappings
 WHERE router_collocation_group = 'cg_orders';

SELECT * FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_table_name) = ('app', '');

SELECT router_db_name, router_table_name, member_cluster_alias
  FROM dbclustergroup_sys.data_mappings
 WHERE (cluster_db_name, cluster_table_name) = ('app', 'orders_m3');

SELECT COUNT(*) AS rows_found
  FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_table_name) = ('app', 'orders');

SELECT * FROM dbclustergroup_sys.data_mappings LIMIT 100;

SELECT * FROM dbclustergroup_sys.data_mappings LIMIT 100 OFFSET 100;
```

------
#### [ Aurora PostgreSQL ]

```sql
SELECT * FROM dbclustergroup_sys.data_mappings;

SELECT * FROM dbclustergroup_sys.data_mappings
 WHERE member_cluster_alias = 'member-b';

SELECT * FROM dbclustergroup_sys.data_mappings
 WHERE router_collocation_group = 'cg_orders';

SELECT * FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_schema_name) = ('db', '');

SELECT router_db_name, router_schema_name, router_table_name, member_cluster_alias
  FROM dbclustergroup_sys.data_mappings
 WHERE (cluster_db_name, cluster_schema_name, cluster_table_name) = ('db', 'app', 'orders_m3');

SELECT COUNT(*)
  FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_schema_name) = ('db', 'app');

SELECT * FROM dbclustergroup_sys.data_mappings LIMIT 100;

SELECT * FROM dbclustergroup_sys.data_mappings LIMIT 100 OFFSET 100;
```

------

## Errors
<a name="databaseclustergroups-sql-select-data-mappings-errors"></a>

The statement can return the following errors. For the error texts and all errors from the routing layer, see [Routing and data mapping errors](databaseclustergroups-errors-routing.md).

------
#### [ Aurora MySQL ]


| Aurora MySQL | Meaning | 
| --- | --- | 
| [1227](databaseclustergroups-errors-routing.md) (42000) | The router user holds none of dbclustergroup\_metadata\_read\_only, dbclustergroup\_metadata\_admin, and dbclustergroup\_super\_admin. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | ORDER BY is not supported on this table: sort in your client. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | GROUP BY and HAVING are not supported on this table, or DISTINCT is not supported on this table. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | JOINs are not supported on this table, or Subqueries in FROM are not supported on this table. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | Locking reads (FOR UPDATE/FOR SHARE/LOCK IN SHARE MODE) are not supported on this table. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | AND/OR are not supported in the WHERE clause on this table: use the tuple form. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | The WHERE clause uses IN, \!=, <, >, LIKE, IS NULL, or a range. The clause supports only column = 'value' or a tuple equality. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | Only literal values are allowed. No expressions, subqueries, or variables. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | db\_cluster\_identifier cannot be used in a WHERE clause on this table: filter by member\_cluster\_alias instead. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | The LIMIT or OFFSET clause uses another form. On this table, use LIMIT n, LIMIT n OFFSET m, or LIMIT m, n, with non-negative integer literals. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | A function or expression is in the select list, or \* is combined with other select items. Only COUNT(\*) as the sole select item is allowed. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | Unknown column '<name>': the name isn't a column of data\_mappings. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | This statement type is not supported: a PREPARE or binary-protocol prepare of the read. Send it as plain text. | 

------
#### [ Aurora PostgreSQL ]


| SQLSTATE | Meaning | 
| --- | --- | 
| [42501](databaseclustergroups-errors-routing.md) | permission denied: must have role "DBCLUSTERGROUP\_METADATA\_READ\_ONLY" or "DBCLUSTERGROUP\_METADATA\_ADMIN": the router user holds none of dbclustergroup\_metadata\_read\_only, dbclustergroup\_metadata\_admin, and dbclustergroup\_super\_admin. | 
| [0A000](databaseclustergroups-errors-routing.md) | ORDER BY is not supported on this table: sort in your client. | 
| [0A000](databaseclustergroups-errors-routing.md) | GROUP BY and HAVING are not supported on this table, or DISTINCT is not supported on this table. | 
| [0A000](databaseclustergroups-errors-routing.md) | Only a single table reference is supported in FROM on this table, JOINs are not supported on this table, or Subqueries in FROM are not supported on this table. | 
| [0A000](databaseclustergroups-errors-routing.md) | The statement has a locking clause, such as FOR UPDATE, or a common table expression. | 
| [0A000](databaseclustergroups-errors-routing.md) | AND/OR are not supported in the WHERE clause on this table: use the tuple form. | 
| [0A000](databaseclustergroups-errors-routing.md) | IN lists are not supported; use tuple equality, or the WHERE clause uses an operator other than =. The clause supports only column = 'value' or a tuple equality. | 
| [0A000](databaseclustergroups-errors-routing.md) | db\_cluster\_identifier cannot be used in a WHERE clause on this table; filter by member\_cluster\_alias instead | 
| [0A000](databaseclustergroups-errors-routing.md) | The LIMIT or OFFSET clause uses another form. On this table, use LIMIT n or LIMIT n OFFSET m, with non-negative integer literals. LIMIT m, n is a syntax error, SQLSTATE 42601. | 
| [0A000](databaseclustergroups-errors-routing.md) | Unknown column '<qualifier>.<column>': the qualifier doesn't name this table. Use the table alias, or data\_mappings if the query has no alias. | 
| [0A000](databaseclustergroups-errors-routing.md) | Unknown column '<name>': the name isn't a column of data\_mappings. | 
| [57P03](databaseclustergroups-errors-routing.md) | the database cluster group metadata is temporarily unavailable: retry the read. | 

------

## Related statements
<a name="databaseclustergroups-sql-select-data-mappings-related"></a>

For more information, see the following:
+ [INSERT INTO dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-insert-data-mappings.md)
+ [UPDATE dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-update-data-mappings.md)
+ [DELETE FROM dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-delete-data-mappings.md)
+ [SELECT FROM dbclustergroup\_data\_movement.move\_info](databaseclustergroups-sql-move-info.md)