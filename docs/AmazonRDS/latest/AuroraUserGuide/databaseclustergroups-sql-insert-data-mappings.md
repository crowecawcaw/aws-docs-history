

# INSERT INTO dbclustergroup\_sys.data\_mappings

Use `INSERT INTO dbclustergroup_sys.data_mappings` to place a database or a table on a member cluster of a database cluster group for Aurora. On Aurora PostgreSQL, a data mapping can also place a schema.

## Description
<a name="databaseclustergroups-sql-insert-data-mappings-description"></a>

Adds data mappings: rows that place a database or a table on a member cluster, under a router name, in a collocation. On Aurora PostgreSQL, a mapping can also place a schema. A mapping write moves no data. It changes only where the routing layer sends statements for that object.

For the columns of the table, see [data\_mappings](databaseclustergroups-sysviews-data-mappings.md). For the concepts, see [Data mappings and collocations](databaseclustergroups-data-mappings.md). For the task, see [Changing data mappings](databaseclustergroups-changing-mappings.md).

## Syntax
<a name="databaseclustergroups-sql-insert-data-mappings-syntax"></a>

The columns that you name differ, as the parameters describe.

```sql
INSERT INTO dbclustergroup_sys.data_mappings
  ({{column}} [, {{column}} ...])
VALUES ('{{value}}' [, '{{value}}' ...]) [, ('{{value}}' [, ...]) ...];
```

## Parameters and options
<a name="databaseclustergroups-sql-insert-data-mappings-parameters"></a>

Each parameter is a column of `data_mappings`. The column list is required, and every value is a single-quoted string. On Aurora PostgreSQL, the columns that you name set the level of the mapping: a database, a schema, or a table. An empty string (`''`) in a schema or table column means that the column isn't set.

cluster\_db\_name  
Required. The database name on the member cluster (the cluster database name).

**Aurora PostgreSQL:** cluster\_schema\_name  
The schema name on the member cluster. Name it for a schema-level or a table-level mapping. Omit it for a database-level mapping.

cluster\_table\_name  
The table name on the member cluster. On Aurora MySQL, omit it for a database-level mapping. On Aurora PostgreSQL, name it for a table-level mapping only.

router\_db\_name  
The database name that applications use through the routing endpoint. Defaults to `cluster_db_name`.

**Aurora PostgreSQL:** router\_schema\_name  
The schema name that applications use through the routing endpoint. Defaults to `cluster_schema_name`.

router\_table\_name  
The table name that applications use through the routing endpoint (the router table name). Defaults to `cluster_table_name`. For a member table of a scaleout table, it's the name that the `MEMBERS` clause of `CREATE SCALEOUT TABLE` names.

member\_cluster\_alias  
Required. A `member_cluster_alias` value that `dbclustergroup_sys.member_cluster_mappings` lists. Copy it from the listing, and don't derive it from a DB cluster identifier. The routing layer refuses a member cluster alias that the listing doesn't show and writes no row. On Aurora MySQL, the listing shows a member cluster that is still joining only after it can route.

router\_collocation\_group  
The collocation of the object. Name a new collocation, or a collocation that is already on the same member cluster. If you omit it, the mapping takes the `member_cluster_alias` value as its collocation, so every object mapped that way on one member cluster moves together. Name a collocation where you want finer control.

db\_cluster\_identifier  
Read-only. Leave it out.

## Where it runs and required privileges
<a name="databaseclustergroups-sql-insert-data-mappings-privileges"></a>

Run the statement at the routing endpoint, in a session in query routing mode that isn't pinned, and outside a transaction. A pinned session passes the statement through to its member cluster, where it fails. On Aurora MySQL, the routing layer refuses a mapping write inside a transaction, and a session with `autocommit=0` counts as an open transaction. Run `SET autocommit = 1`, or commit, before the write. On Aurora PostgreSQL, for the details, see [Where these statements run](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-where-statements-run).

**Aurora MySQL:** The routing layer accepts a read of `data_mappings` inside a transaction.

**Aurora PostgreSQL:** The database of the session limits the rows that you can write. A session on the reserved login database `postgres_dbclustergroup` can write any row. A session on one of your databases can write only rows whose `router_db_name` is that database. To create the first mapping of a database, connect to `postgres_dbclustergroup`.

The router user needs `dbclustergroup_metadata_admin` or `dbclustergroup_super_admin`. Reading `data_mappings` with `SELECT` needs `dbclustergroup_metadata_read_only`, `dbclustergroup_metadata_admin`, or `dbclustergroup_super_admin`. Without one, the read fails with Aurora MySQL error 1227 or Aurora PostgreSQL SQLSTATE `42501`. For all privileges for database cluster groups for Aurora, see [Privileges](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-privileges).

## Usage notes
<a name="databaseclustergroups-sql-insert-data-mappings-usage"></a>

Keep the following in mind when you use the statement.
+ **Aurora MySQL:** A mapping change reaches the routing layer within a short time. A statement that the routing layer routed on an older mapping returns a retryable error, and a retry routes on the new mapping. For what an open session and an open transaction see, see [Applying data mapping changes](databaseclustergroups-data-mappings.md#databaseclustergroups-when-a-data-mapping-change-takes-effect).

  **Aurora PostgreSQL:** A statement that the routing layer routed on an older mapping fails on the member cluster. Outside a transaction block, the routing layer sends a simple-query request of at most 1 MiB again, up to 3 times. Inside a transaction block, roll back and retry the transaction. The routing layer doesn't send an extended query protocol request again. The client error is SQLSTATE `40001`. For what an open session and an open transaction see, see [Applying data mapping changes](databaseclustergroups-data-mappings.md#databaseclustergroups-when-a-data-mapping-change-takes-effect).
+ Mapping writes aren't transactional. A multi-row `INSERT` applies all its rows or none, but `BEGIN` and `COMMIT` don't group separate statements, and a failed statement doesn't undo the statements before it. Put each set of mappings that must appear together in one multi-row `INSERT`, so that each intermediate state still routes. On Aurora PostgreSQL, a driver batch, such as pgJDBC `executeBatch()` or psycopg `executemany()`, sends separate statements, so it isn't one unit either. If the batch fails, its first rows can stay. Use one multi-row `INSERT` instead.
+ One `INSERT` can add at most 1,000 mappings. A larger statement adds nothing, and fails with Aurora MySQL error 1235, for example `put of 1500 entries exceeds the per-request limit of 1000; split the write into smaller requests`, or Aurora PostgreSQL SQLSTATE `0A000`. On Aurora PostgreSQL, a group holds at most 1,000,000 mappings. For more information about the limits, see [Routing metadata and naming limits](databaseclustergroups-limitations.md#databaseclustergroups-limitations-routing-metadata-limits).
+ Create the object on the member cluster first. The routing layer doesn't create it, and a mapping with a wrong cluster name registers without an error. Check the cluster names against the member cluster that the member cluster alias points at.
+ On Aurora MySQL, a database has one mapping level. While a database has a database-level mapping, the routing layer refuses a table-level mapping in it, and on Aurora PostgreSQL also a schema-level mapping. On Aurora PostgreSQL, a schema holds a schema-level mapping or table-level mappings, not both, and different schemas of one database can use different levels. See [Using database-level and table-level mappings](databaseclustergroups-mapping-levels.md).
+ Every fully qualified router name is unique across the group. An object on a member cluster has one mapping. To change its router name, update the row. See [UPDATE dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-update-data-mappings.md).
+ A mapping names explicit values, and the routing layer reads `%` and `*` as ordinary characters, not as patterns. On Aurora MySQL, to place every table of a database, map the database. On Aurora PostgreSQL, to place every table of a schema, map the schema.
+ Database and table names, and on Aurora PostgreSQL schema names, can't be empty and can't contain a period, white space, a control character, a character above U\+FFFF, or any of ```, `"`, `'`, `\`, `,`, `(`, `/*`, and `*/`. A collocation name accepts letters, digits, `_`, `$`, and `-`. The routing layer reserves the names of its system tables, in any letter case and in any name column: `dbclustergroup_sys`, `data_mappings`, `member_cluster_mappings`, `router_user_definition`, `dbclustergroup_data_movement`, `move_info`, and `router_processlist`. A `router_collocation_group` value can use them. On Aurora PostgreSQL, a name can be at most 63 bytes long. The routing layer also reserves `pg_catalog` and `router_stat_activity`. It refuses `postgres_dbclustergroup` and `rdsadmin` as a `router_db_name`, and `information_schema` and names that start with `pg_` as a `router_schema_name`.
+ Export the mappings before and after every change. See [Exporting the mappings before and after a change](databaseclustergroups-changing-mappings.md#databaseclustergroups-export-mappings).

A `router_collocation_group` value is stored as you write it and compared case-sensitively, so `C1` and `c1` are two collocations. It can contain letters, digits, `_`, `$`, and `-`.

While a data movement job moves a collocation, the routing layer refuses a mapping write that touches the collocation or any object in it. The write fails with Aurora MySQL error 1205 (`Metadata for ... is being changed by another operation`) or Aurora PostgreSQL SQLSTATE `55P03`.

A mapping change needs an available writer instance on every member cluster that it affects. On Aurora MySQL, this includes both the old and the new member cluster when you repoint a mapping. If one has no available writer, the change fails and nothing changes. On Aurora PostgreSQL, the whole statement fails with SQLSTATE `57P03`, and a member cluster that has already left the group isn't checked. The member clusters don't need to be reachable through the routing endpoint, because the routing layer reaches them directly.

## Examples
<a name="databaseclustergroups-sql-insert-data-mappings-examples"></a>

------
#### [ Aurora MySQL ]

The following examples map two tables of the database `app_db` on one member cluster, each in its own collocation, in one multi-row `INSERT`, and read the rows back. Filter a read with one equality or one tuple equality, and sort in your client. For the read, see [SELECT FROM dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-select-data-mappings.md).

```sql
INSERT INTO dbclustergroup_sys.data_mappings
  (cluster_db_name, cluster_table_name, router_db_name, router_table_name,
   member_cluster_alias, router_collocation_group)
VALUES ('app_db', 'orders', 'app_db', 'orders', 'member-a', 'cg_orders'),
       ('app_db', 'customers', 'app_db', 'customers', 'member-a', 'cg_customers');

SELECT * FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_table_name) = ('app_db', 'orders');
```

------
#### [ Aurora PostgreSQL ]

The following examples map two tables of the schema `app` in the database `db` on one member cluster. One multi-row `INSERT` maps both tables, each in its own collocation. The examples then read one row back. For the read, see [SELECT FROM dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-select-data-mappings.md).

```sql
INSERT INTO dbclustergroup_sys.data_mappings
  (cluster_db_name, cluster_schema_name, cluster_table_name,
   router_db_name, router_schema_name, router_table_name,
   member_cluster_alias, router_collocation_group)
VALUES ('db', 'app', 'orders', 'db', 'app', 'orders', 'member-a', 'cg_orders'),
       ('db', 'app', 'customers', 'db', 'app', 'customers', 'member-a', 'cg_customers');

SELECT * FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_schema_name, router_table_name) = ('db', 'app', 'orders');
```

------

The following example maps the whole database `global` on `member-a`.

```sql
INSERT INTO dbclustergroup_sys.data_mappings
  (cluster_db_name, router_db_name, member_cluster_alias, router_collocation_group)
VALUES ('global', 'global', 'member-a', 'cg_global');
```

## Errors
<a name="databaseclustergroups-sql-insert-data-mappings-errors"></a>

The statement can return the following errors. A refused statement writes no row. For the error texts and all errors from the routing layer, see [Routing and data mapping errors](databaseclustergroups-errors-routing.md).

------
#### [ Aurora MySQL ]


| Aurora MySQL | Meaning | 
| --- | --- | 
| [1227](databaseclustergroups-errors-routing.md) (42000) | The router user lacks dbclustergroup\_metadata\_admin. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | The write is inside a transaction. Commit or roll back, and send it again outside a transaction. | 
| [64004](databaseclustergroups-errors-routing.md) (42000) | Member cluster '<alias>' doesn't exist: the member\_cluster\_alias value isn't in member\_cluster\_mappings. | 
| [64060](databaseclustergroups-errors-routing.md) (42000) | The database already has a mapping of the other level. One database holds database-level or table-level mappings, not both. | 
| [64062](databaseclustergroups-errors-routing.md) (42000) | The collocation is on another member cluster. | 
| [64021](databaseclustergroups-errors-routing.md) (42000) | Table '<db>.<table>' already has a data mapping (Database '<db>' ... for a database-level mapping): the router name is already mapped. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | physical table '<db>.<table>' is already mapped on member cluster '<alias>' as '<router name>' (physical database '<db>' ... for a database-level mapping), or physical table '<db>.<table>' on member cluster '<alias>' overlaps the database mapping '<router name>' -> '<db>': the object on that member cluster already has a mapping, under the router name in the message. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | Column 'cluster\_db\_name' cannot be empty, or Column 'member\_cluster\_alias' cannot be NULL: a required column is missing. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | Column list is required for INSERT, or Only simple INSERT INTO ... VALUES (...) is supported: the statement has no column list, or uses REPLACE, INSERT IGNORE, ON DUPLICATE KEY UPDATE, or INSERT ... SET. To change a mapping, use UPDATE. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | Reserved identifier: '<name>' cannot be used as a name: a name is reserved. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | put of <n> entries exceeds the per-request limit of 1000; split the write into smaller requests: your statement adds more than 1,000 mappings, so it adds nothing. Split the rows across several statements. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | db\_cluster\_identifier is read-only: the statement sets db\_cluster\_identifier. | 
| [1059](databaseclustergroups-errors-routing.md) (42000) | A name is longer than 64 characters. | 
| [1412](databaseclustergroups-errors-routing.md) (HY000) | After a mapping change, a statement that the routing layer routed on the older mapping returns this error. On Aurora MySQL, the statement ends and an open transaction stays open, so retry the statement or the transaction. | 

------
#### [ Aurora PostgreSQL ]


| SQLSTATE | Meaning | 
| --- | --- | 
| [42501](databaseclustergroups-errors-routing.md) | The router user lacks dbclustergroup\_metadata\_admin. | 
| [0A000](databaseclustergroups-errors-routing.md) | The write is inside a transaction block. Commit or roll back, and send it again outside a transaction block. | 
| [0A000](databaseclustergroups-errors-routing.md) | Cannot insert a row for router\_db\_name '<db>' from database '<database>': a row must belong to the connection database. Connect to '<db>', or to the reserved database, to create it. | 
| [42704](databaseclustergroups-errors-routing.md) | member cluster "<alias>" doesn't exist: the member\_cluster\_alias value isn't in member\_cluster\_mappings. | 
| [42P17](databaseclustergroups-errors-routing.md) | <level> "<name>" is already mapped at a different level, for example database "db" is already mapped at a different level: the database or schema already has a mapping of another level. | 
| [42P17](databaseclustergroups-errors-routing.md) | The collocation is on another member cluster. | 
| [42710](databaseclustergroups-errors-routing.md) | The router name is already mapped. | 
| [0A000](databaseclustergroups-errors-routing.md) | physical <level> '<name>' is already mapped on member cluster '<alias>' as '<router name>': the object on that member cluster already has a mapping, under the router name in the message. physical <level> '<name>' on member cluster '<alias>' overlaps the <level> mapping '<router name>' -> '<cluster name>': the object falls under a mapping of another level. The level is database, schema, or table. | 
| [0A000](databaseclustergroups-errors-routing.md) | Column '<column>' cannot be empty, or Column '<column>' is required: a required column is missing or empty. | 
| [0A000](databaseclustergroups-errors-routing.md) | cluster\_table\_name requires cluster\_schema\_name on PostgreSQL, router\_schema\_name requires cluster\_schema\_name, or router\_table\_name requires cluster\_table\_name: a table-level mapping needs its cluster schema name, and a router schema or table name needs its cluster name. | 
| [0A000](databaseclustergroups-errors-routing.md) | Column list is required for INSERT, Only VALUES clause is supported for INSERT, or Only simple INSERT INTO ... VALUES (...) is supported: the statement has no column list, uses INSERT ... SELECT, or uses another form. To change a mapping, use UPDATE. | 
| [0A000](databaseclustergroups-errors-routing.md) | Reserved identifier: '<name>' cannot be used as a router database name, or Reserved identifier: '<name>' cannot be used as a name: a name is reserved. | 
| [0A000](databaseclustergroups-errors-routing.md) | The message contains exceeds the per-request limit of 1000: your statement adds more than 1,000 mappings, so it adds nothing. Split the rows across several statements. | 
| [0A000](databaseclustergroups-errors-routing.md) | The message starts with data mapping limit exceeded: the group would hold more than 1,000,000 mappings. | 
| [0A000](databaseclustergroups-errors-routing.md) | db\_cluster\_identifier is read-only: the statement sets db\_cluster\_identifier. | 
| [0A000](databaseclustergroups-errors-routing.md) | Identifier name '<name>' is too long: a name is longer than 63 bytes. A message that starts with Identifier name '<name>' is invalid: means that a name breaks a naming rule. | 
| [0A000](databaseclustergroups-errors-routing.md) | The message starts with Invalid db\_cluster\_alias '<alias>': the alias is malformed. | 
| [55P03](databaseclustergroups-errors-routing.md) | metadata for <object> "<name>" is being changed by another operation: a data movement job or another operation holds a lock on the collocation or the object. | 
| [57P03](databaseclustergroups-errors-routing.md) | the database cluster group metadata is temporarily unavailable: the metadata is unavailable, or a member cluster that the change affects has no available writer instance. Retry when the member cluster is available. | 
| [40001](databaseclustergroups-errors-routing.md) | A message that the routing mappings of the transaction changed and that you must retry the transaction: a statement was routed on an older mapping. For the retry rule, see [Transaction errors and retries](databaseclustergroups-sessions.md#databaseclustergroups-when-a-mapping-change-reaches-an-open-transaction). | 

------

## Related statements
<a name="databaseclustergroups-sql-insert-data-mappings-related"></a>

For more information, see the following:
+ [SELECT FROM dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-select-data-mappings.md)
+ [UPDATE dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-update-data-mappings.md)
+ [DELETE FROM dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-delete-data-mappings.md)
+ [CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-create-scaleout-routing-function.md)
+ [CREATE SCALEOUT TABLE](databaseclustergroups-sql-create-scaleout-table.md)
+ [ALTER DBCLUSTERGROUP MOVE COLLOCATION](databaseclustergroups-sql-move-collocation.md)