

# Scaleout SQL reference

A database cluster group for Aurora adds SQL statements that belong to the group rather than to the database engine itself. You run them at the routing endpoint to manage routing functions, scaleout tables, data mappings, data movement, and sessions. Member tables and the other objects on member clusters are standard objects of the engine that you create on each member cluster. For the engine statements that work through the routing endpoint, see [Statement compatibility, drivers, ORMs, and tools](databaseclustergroups-compatibility.md).

The errors table of each statement lists the Aurora MySQL error number and the Aurora PostgreSQL SQLSTATE.

**Topics**
+ [SQL commands](#databaseclustergroups-sql-commands)
+ [Where these statements run](#databaseclustergroups-sql-where-statements-run)
+ [Privileges](#databaseclustergroups-sql-privileges)
+ [Order of creation](#databaseclustergroups-sql-order-of-creation)
+ [SQL reference conventions](#databaseclustergroups-sql-conventions)
+ [Statements that database cluster groups for Aurora don't support](#databaseclustergroups-sql-unsupported)
+ [Routing function statements](databaseclustergroups-sql-routing-functions.md)
+ [Scaleout table statements](databaseclustergroups-sql-scaleout.md)
+ [Data mapping statements](databaseclustergroups-sql-mappings.md)
+ [Data movement statements](databaseclustergroups-sql-data-movement.md)
+ [Session and EXPLAIN statements](databaseclustergroups-sql-session-move.md)

## SQL commands
<a name="databaseclustergroups-sql-commands"></a>

The following table lists every statement in this reference, and for Aurora PostgreSQL every function. The following pages group the statements: [Routing function statements](databaseclustergroups-sql-routing-functions.md), [Scaleout table statements](databaseclustergroups-sql-scaleout.md), [Data mapping statements](databaseclustergroups-sql-mappings.md), [Data movement statements](databaseclustergroups-sql-data-movement.md), and [Session and EXPLAIN statements](databaseclustergroups-sql-session-move.md). No statement in this reference runs on a member cluster directly.


| Statement | What it does | Runs on | 
| --- | --- | --- | 
| [CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-create-scaleout-routing-function.md) (Aurora MySQL) | Creates a routing function that maps a routing key to collocations. | Routing endpoint, unpinned session | 
| [CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-create-scaleout-routing-function.md) (Aurora PostgreSQL) | Creates a routing function that maps a routing key to collocations. | Routing endpoint, unpinned session, outside a transaction block | 
| [DROP SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-drop-scaleout-routing-function.md) (Aurora MySQL) | Removes a routing function that no scaleout table uses. | Routing endpoint, unpinned session | 
| [DROP SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-drop-scaleout-routing-function.md) (Aurora PostgreSQL) | Removes a routing function that no scaleout table uses. | Routing endpoint, unpinned session, outside a transaction block | 
| [SHOW CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-show-create-scaleout-routing-function.md) (Aurora MySQL) | Returns the definition of one routing function. | Routing endpoint, unpinned session | 
| [aurora\_get\_scaleout\_routing\_functiondef('name')](databaseclustergroups-sql-show-create-scaleout-routing-function.md) (Aurora PostgreSQL) | Returns the definition of one routing function. | Routing endpoint, unpinned query routing session | 
| [SHOW SCALEOUT ROUTING FUNCTIONS](databaseclustergroups-sql-show-scaleout-routing-functions.md) (Aurora MySQL) | Lists the routing functions in the group. | Routing endpoint, unpinned session | 
| [aurora\_scaleout\_routing\_functions()](databaseclustergroups-sql-show-scaleout-routing-functions.md) (Aurora PostgreSQL) | Lists the routing functions in the group. | Routing endpoint, unpinned query routing session | 
| [CREATE SCALEOUT TABLE](databaseclustergroups-sql-create-scaleout-table.md) (Aurora MySQL) | Creates one table name at the routing endpoint for rows spread across member tables. | Routing endpoint, unpinned session | 
| [CREATE SCALEOUT TABLE](databaseclustergroups-sql-create-scaleout-table.md) (Aurora PostgreSQL) | Creates one table name at the routing endpoint for rows spread across member tables. | Routing endpoint, unpinned session, outside a transaction block | 
| [ALTER SCALEOUT TABLE](databaseclustergroups-sql-alter-scaleout-table.md) (Aurora MySQL) | Switches the routing function, or adds and removes member tables. | Routing endpoint, unpinned session | 
| [ALTER SCALEOUT TABLE](databaseclustergroups-sql-alter-scaleout-table.md) (Aurora PostgreSQL) | Switches the routing function, adds and removes member tables, or renames scaleout tables. | Routing endpoint, unpinned session, outside a transaction block | 
| [DROP SCALEOUT TABLE](databaseclustergroups-sql-drop-scaleout-table.md) (Aurora MySQL) | Removes a scaleout table. By default, member tables and rows stay. | Routing endpoint, unpinned session | 
| [DROP SCALEOUT TABLE](databaseclustergroups-sql-drop-scaleout-table.md) (Aurora PostgreSQL) | Removes a scaleout table. Member tables and rows stay. | Routing endpoint, unpinned session, outside a transaction block | 
| [SHOW CREATE SCALEOUT TABLE](databaseclustergroups-sql-show-create-scaleout-table.md) (Aurora MySQL) | Returns the definition of one scaleout table. | Routing endpoint, unpinned session | 
| [aurora\_get\_scaleout\_tabledef('name')](databaseclustergroups-sql-show-create-scaleout-table.md) (Aurora PostgreSQL) | Returns the definition of one scaleout table. | Routing endpoint, unpinned query routing session | 
| [SHOW SCALEOUT TABLES](databaseclustergroups-sql-show-scaleout.md) (Aurora MySQL) | Lists the scaleout tables in the group. | Routing endpoint, unpinned session | 
| [aurora\_scaleout\_tables()](databaseclustergroups-sql-show-scaleout.md) (Aurora PostgreSQL) | Lists the scaleout tables in the group. | Routing endpoint, unpinned query routing session | 
| [SELECT … FROM dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-select-data-mappings.md) | Reads the data mappings. | Routing endpoint, unpinned session | 
| [INSERT INTO dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-insert-data-mappings.md) (Aurora MySQL) | Adds a mapping that places a database or a table on a member cluster. | Routing endpoint, unpinned session, autocommit mode | 
| [INSERT INTO dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-insert-data-mappings.md) (Aurora PostgreSQL) | Adds a mapping that places a database, a schema, or a table on a member cluster. | Routing endpoint, unpinned session, outside a transaction block | 
| [UPDATE dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-update-data-mappings.md) (Aurora MySQL) | Changes the cluster name behind a router name, or repoints or renames a collocation. | Routing endpoint, unpinned session, autocommit mode | 
| [UPDATE dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-update-data-mappings.md) (Aurora PostgreSQL) | Changes the cluster name behind a router name, or repoints or renames a collocation. | Routing endpoint, unpinned session, outside a transaction block | 
| [DELETE FROM dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-delete-data-mappings.md) (Aurora MySQL) | Removes a mapping. The object on the member cluster stays. | Routing endpoint, unpinned session, autocommit mode | 
| [DELETE FROM dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-delete-data-mappings.md) (Aurora PostgreSQL) | Removes a mapping. The object on the member cluster stays. | Routing endpoint, unpinned session, outside a transaction block | 
| [EXPLAIN ALTER DBCLUSTERGROUP MOVE COLLOCATION](databaseclustergroups-sql-explain-move-collocation.md) | Checks a move of one collocation without starting it. | Routing endpoint, unpinned session, outside a transaction | 
| [ALTER DBCLUSTERGROUP MOVE COLLOCATION](databaseclustergroups-sql-move-collocation.md) | Starts a data movement job that moves one collocation to another member cluster. | Routing endpoint, unpinned session, outside a transaction | 
| [ALTER DBCLUSTERGROUP CUTOVER JOB](databaseclustergroups-sql-cutover-job.md) | Starts the cutover of a job in the CDC Replication phase. | Routing endpoint, unpinned session, outside a transaction | 
| [ALTER DBCLUSTERGROUP CANCEL JOB](databaseclustergroups-sql-cancel-job.md) | Cancels a data movement job. | Routing endpoint, unpinned session, outside a transaction | 
| [SELECT … FROM dbclustergroup\_data\_movement.move\_info](databaseclustergroups-sql-move-info.md) | Reads the status of data movement jobs. There is no SHOW statement for moves. | Routing endpoint, unpinned session | 
| [SET router\_cluster\_pin](databaseclustergroups-sql-set-router-cluster-pin.md) (Aurora MySQL) | Pins the session to one member cluster, or clears the pin. | Routing endpoint, pinned or unpinned session | 
| [SET router\_cluster\_pin](databaseclustergroups-sql-set-router-cluster-pin.md) (Aurora PostgreSQL) | Pins the session to one member cluster and database, or clears the pin. | Routing endpoint, pinned or unpinned session | 
| [SET scaleout\_tables\_preferred\_member](databaseclustergroups-sql-set-scaleout-tables-preferred-member.md) (Aurora MySQL) | Names the member table that answers SHOW CREATE TABLE and DESCRIBE for a scaleout table. | Routing endpoint, unpinned session | 
| [EXPLAIN](databaseclustergroups-sql-explain.md) (Aurora MySQL) | Shows which member cluster a routed statement reaches, and that member cluster's plan. | Routing endpoint, unpinned session | 
| [EXPLAIN](databaseclustergroups-sql-explain.md) (Aurora PostgreSQL) | Shows the plan of the member cluster that a routed statement reaches, with the routing details. | Routing endpoint, unpinned session | 

**Aurora PostgreSQL:** `SET scaleout_tables_preferred_member` isn't available on Aurora PostgreSQL.

## Where these statements run
<a name="databaseclustergroups-sql-where-statements-run"></a>

Run these statements at the routing endpoint, in a session that isn't pinned to a member cluster. The exception is `SET router_cluster_pin`, which also clears a pin. A pinned session passes its statements through to its member cluster unchanged, and you can't reach a scaleout table through a pinned session.

A pinned session doesn't run a statement on a `dbclustergroup_sys` table or a `SCALEOUT` statement. It forwards the statement to the member cluster, where the statement fails. On Aurora MySQL, the member cluster doesn't recognize these keywords, so it returns a syntax error. There is no separate error code for this case. Clear the pin to run the statement.

**Aurora PostgreSQL:** A session on a database-level data mapping relays its statements to one member cluster. In that session, the listing functions such as `aurora_scaleout_tables()` fail with the engine's error, because they don't exist on the member clusters.

**Aurora MySQL:** Run each statement in autocommit mode, outside an explicit transaction:

**Aurora PostgreSQL:** Run each statement that changes metadata outside a transaction block. A client with autocommit turned off opens a transaction block for you, for example `\set AUTOCOMMIT off` in `psql`.
+ **Aurora MySQL:** Data mapping changes aren't transactional. On Aurora MySQL, the routing layer refuses a data mapping write inside a transaction, the write changes nothing, and the transaction stays open.

  **Aurora PostgreSQL:** Data mapping changes aren't transactional. The routing layer refuses an `INSERT`, `UPDATE`, or `DELETE` on `data_mappings` inside a transaction block with SQLSTATE `0A000`. It accepts a `SELECT` inside a transaction block.
+ **Aurora PostgreSQL:** A session on a user database can add or change only the mappings of its own database. To create a mapping for another database, or to run an `UPDATE` with a `CASE` expression, connect to the `postgres_dbclustergroup` database. Otherwise, the statement fails with SQLSTATE `0A000`.
+ **Aurora MySQL:** A data mapping or routing function change reaches the routing layer within a short time. A statement routed on an earlier mapping returns Aurora MySQL error 1412; the session stays open, and a retry routes on the new mapping. Inside a transaction, a statement that needs a mapping changed after the transaction's first routed statement fails with error 63928, and the routing layer rolls back the transaction. For the retry rule, see [Transaction errors and retries](databaseclustergroups-sessions.md#databaseclustergroups-when-a-mapping-change-reaches-an-open-transaction). For more information, see [Data mappings and collocations](databaseclustergroups-data-mappings.md).

  **Aurora PostgreSQL:** A data mapping change reaches the routing layer within a short time. A statement routed on an earlier mapping fails with SQLSTATE `40001`. The message says that the routing mappings of the transaction changed and that you must retry the transaction. The session stays open.

  **Aurora PostgreSQL:** The routing layer re-sends a simple-query request of up to 1 MiB up to 3 times before you see the error, also inside a transaction block. It doesn't re-send an extended-protocol request. If the retries don't succeed, the routing layer ends any open transaction. Retry the transaction. For the retry rule, see [Transaction errors and retries](databaseclustergroups-sessions.md#databaseclustergroups-when-a-mapping-change-reaches-an-open-transaction). For more information, see [Data mappings and collocations](databaseclustergroups-data-mappings.md).
+ **Aurora MySQL:** On Aurora MySQL, the routing layer refuses a routing function or scaleout table statement inside a transaction, with error 1179, `… is not allowed inside a transaction (opened by BEGIN/START TRANSACTION or SET autocommit=0)`.

  **Aurora PostgreSQL:** The routing layer refuses a routing function or scaleout table statement inside a transaction block with SQLSTATE `25001`, `<STATEMENT> cannot run inside a transaction block`. This includes `BEGIN READ ONLY`. Outside a transaction block, a session with `default_transaction_read_only` turned on gets SQLSTATE `25006`, `cannot execute this statement in a read-only transaction`.
+ One multi-row `INSERT` into `data_mappings` applies all its rows or none.

  One statement can add, change, or remove at most 1,000 data mappings. For more information about what happens when a statement goes past the limit, see [Routing metadata and naming limits](databaseclustergroups-limitations.md#databaseclustergroups-limitations-routing-metadata-limits).
+ A sequence of these statements isn't atomic. If one statement fails, the statements before it stay applied. Check the result of each statement before you send the next.

## Privileges
<a name="databaseclustergroups-sql-privileges"></a>

The routing layer checks its own privileges for database cluster groups for Aurora for these statements. Each member cluster checks the data privileges of the member cluster user when a routed statement runs there. Each command page names the privilege that it needs.


| Privilege for database cluster groups for Aurora | Statements | 
| --- | --- | 
| dbclustergroup\_metadata\_admin | CREATE and DROP SCALEOUT ROUTING FUNCTION; CREATE, ALTER, and DROP SCALEOUT TABLE; SELECT, INSERT, UPDATE, and DELETE on dbclustergroup\_sys.data\_mappings | 
| dbclustergroup\_move\_admin | ALTER DBCLUSTERGROUP MOVE COLLOCATION, EXPLAIN ALTER DBCLUSTERGROUP MOVE COLLOCATION, ALTER DBCLUSTERGROUP CUTOVER JOB, ALTER DBCLUSTERGROUP CANCEL JOB | 
| dbclustergroup\_super\_admin | Every statement in this reference. It implies every other privilege for database cluster groups for Aurora. | 
| dbclustergroup\_metadata\_read\_only | Read data\_mappings, member\_cluster\_mappings, and move\_info, without write access. | 
| None (Aurora MySQL) | SET SESSION router\_cluster\_pin, SET scaleout\_tables\_preferred\_member, EXPLAIN of a routed statement, SHOW SCALEOUT TABLES, SHOW SCALEOUT ROUTING FUNCTIONS, SHOW CREATE SCALEOUT TABLE, and SHOW CREATE SCALEOUT ROUTING FUNCTION | 
| None (Aurora PostgreSQL) | SET SESSION router\_cluster\_pin, EXPLAIN of a routed statement, aurora\_scaleout\_tables(), aurora\_scaleout\_routing\_functions(), aurora\_get\_scaleout\_tabledef(), and aurora\_get\_scaleout\_routing\_functiondef() | 

A statement without its privilege for database cluster groups for Aurora returns an access-denied error that names the missing privilege. On Aurora PostgreSQL, the error has SQLSTATE `42501`, and the message names the missing privilege in uppercase, for example `permission denied: must have role "DBCLUSTERGROUP_METADATA_ADMIN"`. Grant the privilege by its lowercase name. For the privileges that manage router users, sessions, and connections (`dbclustergroup_user_admin`, `dbclustergroup_process_admin`, and `dbclustergroup_connection_admin`), see [Router users](databaseclustergroups-router-users.md).

## Order of creation
<a name="databaseclustergroups-sql-order-of-creation"></a>

Create the objects of a scaleout table in the following order, and drop them in the reverse order. For a worked example with loading, see [Creating and loading a scaleout table](databaseclustergroups-create-scaleout-table.md).

**To create the objects of a scaleout table**

1. On each member cluster, through a direct connection or a session pinned to that member cluster, create its member tables. On Aurora PostgreSQL, the pin also names the database, and you create the schema too. This step is optional if the member table already exists:

------
#### [ Aurora MySQL ]

   ```sql
   SET SESSION router_cluster_pin = '{{member_cluster_alias}}';
   ```

------
#### [ Aurora PostgreSQL ]

   ```sql
   SET SESSION router_cluster_pin = '{{member_cluster_alias}}/{{database}}';
   ```

------

   **Aurora MySQL:** You can also write `'{{member_cluster_alias}}@{{database}}'`, which selects the database as `USE` does.

   **Aurora PostgreSQL:** The database part is required. Send the pin as a simple query, for example from `psql`. The extended query protocol can't set a pin.

1. At the routing endpoint, map each member table with one table-level data mapping. On Aurora PostgreSQL, the mapping names the member table's schema in `router_schema_name` and `cluster_schema_name`. Put each member table of one scaleout table in a different collocation. See [INSERT INTO dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-insert-data-mappings.md).

1. At the routing endpoint, create the routing function, which can name only collocations that a data mapping already created. See [CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-create-scaleout-routing-function.md).

1. At the routing endpoint, create the scaleout table. See [CREATE SCALEOUT TABLE](databaseclustergroups-sql-create-scaleout-table.md).

1. At the routing endpoint, insert and read one key for each collocation, and check each with [EXPLAIN](databaseclustergroups-sql-explain.md). The routing rows of each `EXPLAIN` on Aurora MySQL, or its `-- Router Details --` block on Aurora PostgreSQL, show the member cluster that the key reaches.

To remove a scaleout table, run `DROP SCALEOUT TABLE` and then `DROP SCALEOUT ROUTING FUNCTION`. Then delete the data mappings, and drop the member tables on their member clusters. Note that `DROP SCALEOUT TABLE` doesn't remove the actual table on the member clusters. It only removes the metadata used to route queries through scaleout tables.

Keep your own record of every `CREATE SCALEOUT ROUTING FUNCTION` and `CREATE SCALEOUT TABLE` statement that you run. You read the definitions back only with the `SHOW CREATE` statements on Aurora MySQL, or with `aurora_get_scaleout_routing_functiondef()` and `aurora_get_scaleout_tabledef()` on Aurora PostgreSQL, and you can't restore the routing rules on their own. Keep the record with your export of the data mappings. See [Exporting the mappings before and after a change](databaseclustergroups-changing-mappings.md#databaseclustergroups-export-mappings).

## SQL reference conventions
<a name="databaseclustergroups-sql-conventions"></a>

The SQL reference for database cluster groups for Aurora uses the following conventions.

### Syntax notation
<a name="databaseclustergroups-sql-notation"></a>

The syntax blocks in this reference use the following notation.

`CAPS`  
Words in uppercase are keywords. Enter them as shown.

`{{name}}`  
Words in italics are placeholders. Replace them with your own value. Parameters and error texts write a placeholder as `<name>`.

`[ ]`  
Square brackets enclose an optional part. Don't enter the brackets.

`{ a | b }`  
Braces enclose a choice. Enter one of the values separated by vertical bars, without the braces.

`...`  
An ellipsis means that you can repeat the preceding item.

`…`  
In an error text or a statement in a table, an ellipsis marks text that the reference leaves out.

### Names and quoting
<a name="databaseclustergroups-sql-names"></a>

The following rules apply to names and quoting in these statements.
+ In data mapping writes, every value is a quoted string, `member_cluster_alias` included.
+ In the move statements, the collocation and the member cluster aliases are identifiers. On Aurora MySQL, enclose them in backticks, which an alias that contains a hyphen needs. On Aurora PostgreSQL, enclose an alias that contains a hyphen in double quotes, for example `"member-b"`.
+ A job ID is a string literal in single quotes.
+ Collocation names are case-sensitive. For Aurora PostgreSQL, a collocation name can contain only letters, digits, and the characters `_`, `$`, and `-`.
+ For Aurora PostgreSQL, unquoted table and column names fold to lowercase.

### Examples
<a name="databaseclustergroups-sql-examples"></a>

The examples use the following objects:
+ 

------
#### [ Aurora MySQL ]

  A database `db`.

------
#### [ Aurora PostgreSQL ]

  A database `db` with a schema `app`.

------
+ Member cluster aliases `member-a`, `member-b`, and `member-c`.
+ A routing function `orders_mod_fn` with the collocations `coll_0` and `coll_1`, and a routing function `tenant_rf` with twelve collocations, `cg_00` to `cg_11`.
+ 

------
#### [ Aurora MySQL ]

  A scaleout table `orders`, keyed on `customer_id`, whose member tables have the router table names `orders_s1` and `orders_s2`, and a scaleout table `items` that stays with it.

------
#### [ Aurora PostgreSQL ]

  A scaleout table `app.orders`, keyed on `customer_id`, whose member tables have the router table names `db.app.orders_s1` and `db.app.orders_s2`, and a scaleout table `app.items` that stays with it.

------

Each example is a SQL statement that you run at the routing endpoint, unless the example says otherwise. Sample output follows the statement where it helps.

## Statements that database cluster groups for Aurora don't support
<a name="databaseclustergroups-sql-unsupported"></a>

The routing layer refuses the following statement forms. Use the alternative in the last column.


| Statement (Aurora MySQL) | Aurora MySQL | Instead | Statement | Aurora PostgreSQL | Instead | 
| --- | --- | --- | --- | --- | --- | 
| ALTER SCALEOUT ROUTING FUNCTION … (Aurora MySQL) | [1064](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Create a new routing function and switch the table to it. See [Changing a routing function](databaseclustergroups-changing-routing-function.md). | 
| ALTER SCALEOUT ROUTING FUNCTION … (Aurora PostgreSQL) | [42601](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Create a new routing function and switch the table to it. See [Changing a routing function](databaseclustergroups-changing-routing-function.md). | 
| CREATE OR REPLACE SCALEOUT ROUTING FUNCTION … (Aurora MySQL) | [1235](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Create a new routing function and switch the table to it. | 
| CREATE OR REPLACE SCALEOUT ROUTING FUNCTION … (Aurora PostgreSQL) | [0A000](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Create a new routing function and switch the table to it. | 
| PARTITION BY a function other than MOD, HASH, PREFIX, or COLUMN (Aurora MySQL) | [1305](databaseclustergroups-errors-scaleout.md#databaseclustergroups-data-mapping-and-scaleout-ddl-errors) | A MOD, HASH, PREFIX, or COLUMN function. For a scheme that doesn't map to one of these, connect with session pinning, or map each database with a data mapping. See [Routing functions](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-function-availability). | 
| PARTITION BY a function other than MOD, HASH, PREFIX, or COLUMN (Aurora PostgreSQL) | [42883](databaseclustergroups-errors-scaleout.md#databaseclustergroups-data-mapping-and-scaleout-ddl-errors), or 0A000 for a function with an SQL body | A MOD, HASH, PREFIX, or COLUMN function. For a scheme that doesn't map to one of these, connect with session pinning, or map each database or schema with a data mapping. See [Routing functions](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-function-availability). | 
| Two actions in one ALTER SCALEOUT TABLE statement (Aurora MySQL) | [1064](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | One action for each statement | 
| Two actions in one ALTER SCALEOUT TABLE statement (Aurora PostgreSQL) | [42601](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | One action for each statement. Only RENAME takes a list. | 
| DESCRIBE SCALEOUT TABLE … (Aurora MySQL) | [1064](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | SHOW CREATE SCALEOUT TABLE | 
| MERGE into a scaleout table (Aurora PostgreSQL) | [0A000](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | INSERT … VALUES, UPDATE, or DELETE with the routing key | 
| INSERT … SELECT into a scaleout table (Aurora MySQL) | [1235](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | INSERT … VALUES with the routing key in each row | 
| INSERT … SELECT into a scaleout table (Aurora PostgreSQL) | [0A000](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | INSERT … VALUES with the routing key in each row. Django sends a bulk\_create() of two or more objects as INSERT ... SELECT \* FROM UNNEST(...) on PostgreSQL, so use batch\_size=1 for a scaleout table | 
| An UPDATE that changes a routing key column (Aurora MySQL) | [1235](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Choose a routing key whose value doesn't change. See [Choosing a routing key and routing function](databaseclustergroups-routing-key.md). | 
| An UPDATE that changes a routing key column (Aurora PostgreSQL) | Refused | Choose a routing key whose value doesn't change. See [Choosing a routing key and routing function](databaseclustergroups-routing-key.md). | 
| Data definition on a scaleout table name, such as ALTER TABLE or CREATE INDEX (Aurora MySQL) | [1235](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Run the same statement on each member table, through a pinned session or a direct connection. See [Running DDL through a session pin](databaseclustergroups-schema-changes.md#databaseclustergroups-pin-ddl). | 
| Data definition on a scaleout table name, such as ALTER TABLE or CREATE INDEX (Aurora PostgreSQL) | [0A000](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Run the same statement on each member table, through a pinned session or a direct connection. See [Running DDL through a session pin](databaseclustergroups-schema-changes.md#databaseclustergroups-pin-ddl). | 
| GRANT or REVOKE on a scaleout table (Aurora MySQL) | Refused | Grant the privileges on each member table, on its member cluster. | 
| GRANT on a scaleout table (Aurora PostgreSQL) | [0A000](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Grant the privileges on each member table, on its member cluster. | 
| LOCK TABLES on a scaleout table (Aurora MySQL) | [1235](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Lock the member tables on their member clusters, through a pinned session or a direct connection. | 
| LOCK TABLE on a scaleout table (Aurora PostgreSQL) | [0A000](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Lock the member tables on their member clusters, through a pinned session or a direct connection. | 
| A view over a scaleout table (Aurora MySQL) | [1235](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Query the scaleout table with its routing key. | 
| CREATE VIEW over a scaleout table (Aurora PostgreSQL) | [0A000](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Query the scaleout table with its routing key. | 
| LOAD DATA or another bulk load into a scaleout table at the routing endpoint (Aurora MySQL) | [1235](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Load each member table through a pinned session or a direct connection. See [Loading data into member clusters](databaseclustergroups-loading-data.md). | 
| COPY … FROM STDIN or another bulk load into a scaleout table at the routing endpoint (Aurora PostgreSQL) | [0A000](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Load each member table through a pinned session or a direct connection. See [Loading data into member clusters](databaseclustergroups-loading-data.md). | 
| SHOW SCALEOUT TABLES or SHOW SCALEOUT ROUTING FUNCTIONS with a LIKE or WHERE clause (Aurora MySQL) | Refused | Omit the LIKE or WHERE clause. | 
| SHOW SCALEOUT TABLES or SHOW SCALEOUT ROUTING FUNCTIONS (Aurora PostgreSQL) | [0A000](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | SELECT aurora\_scaleout\_tables(); or SELECT aurora\_scaleout\_routing\_functions(); | 
| SHOW CREATE SCALEOUT TABLE or SHOW CREATE SCALEOUT ROUTING FUNCTION (Aurora PostgreSQL) | [42601](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | SELECT aurora\_get\_scaleout\_tabledef('{{name}}'); or SELECT aurora\_get\_scaleout\_routing\_functiondef('{{name}}'); | 
| A listing function with WHERE, LIMIT, JOIN, a CTE, a subquery, UNION, or EXPLAIN (Aurora PostgreSQL) | [0A000](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | The bare form, SELECT {{function}}() or SELECT \* FROM {{function}}() | 