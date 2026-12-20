

# Troubleshooting routing and data mappings

The routing layer of a database cluster group for Aurora sends each routed statement to one member cluster, as the data mappings and scaleout tables say. Most routing problems come from how a name or a key resolves, so check the name, the key as sent, the session, and the mapping, in that order. On Aurora PostgreSQL, in a pinned session and on a direct connection, a statement runs as on a standalone Aurora PostgreSQL DB cluster. For the error code (Aurora MySQL) or SQLSTATE (Aurora PostgreSQL) and the text of each error, see [Routing and data mapping errors](databaseclustergroups-errors-routing.md).

To see where a statement goes, run `EXPLAIN` at the routing endpoint, and compare its output with the mapping rows.

**Aurora MySQL:** `EXPLAIN` runs on the target member cluster, and in the default `TRADITIONAL` format the routing layer adds its routing decision above the member cluster's plan. `FORMAT=JSON`, `FORMAT=TREE`, and `EXPLAIN ANALYZE` return the plan without it. For more information, see [EXPLAIN](databaseclustergroups-sql-explain.md).

**Aurora PostgreSQL:** `EXPLAIN` returns the member cluster's plan, and in TEXT format the routing layer adds a block with the header `-- Router Details --` after the plan. The block names the routing classification, the routing function, and the target member clusters. For more information, see [Checking which member cluster a statement reaches](databaseclustergroups-queries.md#databaseclustergroups-queries-explain).

## A statement is refused
<a name="databaseclustergroups-a-statement-is-refused"></a>

**Aurora MySQL:** **Symptom.** The routing layer returns Aurora MySQL error `1235` and runs the statement on no member cluster. Retrying it unchanged returns the same error.

**Aurora PostgreSQL:** **Symptom.** The routing layer returns SQLSTATE `0A000`, `42P01`, or `3F000`, and runs the statement on no member cluster. A `42P01` can also come from a member cluster, when a schema with its own data mapping doesn't hold the table. Retrying it unchanged returns the same error. Inside a transaction block, the error aborts the transaction.

**Check.** Find the error in [Routing and data mapping errors](databaseclustergroups-errors-routing.md), and then find the statement in the following table. For which statements the routing layer runs, see [Statement compatibility](databaseclustergroups-compatibility.md). On Aurora PostgreSQL, `0A000` covers many causes, so read the message.

**Aurora MySQL:** **Cause.** Through the routing layer, each statement and transaction runs on one member cluster. The routing layer refuses a statement that needs more than one, that has no usable routing key, or that it doesn't run in query routing mode. Every refused statement runs unchanged on a pinned session or a direct connection to the member cluster. For distributed queries and transactions, Aurora DSQL is a complementary option.

**Aurora PostgreSQL:** **Cause.** Through the routing layer, each statement on your data, and each transaction, runs on one member cluster. Outside a transaction, the routing layer combines the rows of some catalog reads across member clusters, and refuses others with SQLSTATE `0A000`. The routing layer refuses a statement that needs more than one, that has no usable routing key, or that it doesn't run in query routing mode. You can run a refused statement on a pinned session or a direct connection to the member cluster, with cluster names, one member cluster at a time.

**Fix.** Find the refused statement in the following table.

------
#### [ Aurora MySQL ]


| Refused statement | Fix | 
| --- | --- | 
| A join, a write, or a multi-row insert whose rows resolve to more than one member cluster | Add the routing key so that it reaches one member cluster, or send one statement for each member cluster and combine the results. Group a multi-row insert by member cluster. For a HASH routing function, send one row in each INSERT | 
| A statement in a transaction that reaches a second member cluster | Run ROLLBACK, and keep each transaction on one member cluster. For more information, see [Sessions, transactions, and session pinning](databaseclustergroups-sessions.md) and [Running queries and transactions through the routing layer](databaseclustergroups-queries.md). The details after this table show what happens to the transaction | 
| A statement on a scaleout table with no usable routing key | Add the key as = or IN, sent bare as a literal of the column's type. To count all rows, count on each member cluster and add the results | 
| A range that no single collocation contains, a pattern such as LIKE, a null test such as IS NULL, a negation such as <> or NOT IN, or a function on the routing key | Equality and IN always resolve a routing key. A range resolves only under a COLUMN routing function with VALUES IN RANGE collocations, when one collocation's range holds the whole range, so give a range both ends inside one collocation. Otherwise, pass the key with = or IN as a literal, and put other filters on columns outside the routing key. For the range predicates that resolve, see [Statements that resolve to one member cluster](databaseclustergroups-scaleout-tables.md#databaseclustergroups-how-data-distribution-works) | 
| An UPDATE of the routing key, or one that moves a row to another member cluster | You can't update a routing key column. Delete the row, and insert it again with the new key | 
| A statement that names a scaleout table and a table under a table-level mapping | Join in the application, or make both tables scaleout tables that use one routing function | 
| DDL | Run the DDL on each member cluster with cluster names, directly or through a session pin. For more information, see [Running DDL through a session pin](databaseclustergroups-schema-changes.md#databaseclustergroups-pin-ddl) | 
| A statement type that the routing layer doesn't handle | Run it on the member cluster, directly or through a session pin | 
| A filter or ORDER BY on a dbclustergroup\_sys table that it doesn't accept | Read with one equality or one tuple equality, or read the whole table and filter and sort it in your client. For more information, see [System tables for database cluster groups for Aurora](databaseclustergroups-system-views.md) | 

------
#### [ Aurora PostgreSQL ]


| Refused statement | Fix | 
| --- | --- | 
| A join, a write, an IN list, or a UNION whose rows resolve to more than one member cluster: 0A000, Statements across member clusters are not supported. Ensure the statement targets a single member cluster. | Add the routing key so that it reaches one member cluster, or send one statement for each member cluster and combine the results. Group a multi-row insert by member cluster | 
| A statement in a transaction that reaches a second member cluster: 0A000, transactions across member clusters are not supported | Run ROLLBACK, and keep each transaction on one member cluster. For more information, see [Transactions](databaseclustergroups-sessions.md#databaseclustergroups-transactions) | 
| A statement on a scaleout table with no usable routing key: 0A000, Cannot resolve routing target: insufficient routing information | Add the key as =, IN, or = ANY with an array constructor. A bind parameter routes like a literal. A single cast of a literal, such as '2'::int, also routes. The routing layer doesn't compute a key from arithmetic or CASE. To count all rows, count on each member cluster and add the results | 
| A range that no single collocation contains: 0A000, Range predicate on table '<table>' is not fully contained in a single collocation. A pattern such as LIKE, a null test, or a negation such as <> or NOT IN on the routing key: 0A000, Operator '<operator>' is not supported on routing key columns. A key value that the routing layer can't evaluate: 0A000, Unsupported predicate value type for routing key. = ANY routes on the array's elements when the array is an ARRAY[...] constructor, a string literal with no cast, such as '{2,4}', or a bound parameter with no declared type. An array with a declared type, such as '{2,4}'::int[] or a bound integer[] parameter, routes only on a smallint, integer, bigint, or uuid key, and, with psycopg 3, a bound array also routes on a text, varchar, or char(n) key. On a text or varchar key, a text[] or varchar[] array in binary format also routes, as pgJDBC 42.7.14 sends it. On other keys, write the array as ARRAY[...], as a literal with no cast, or as an IN list. An empty or multi-dimensional array, or one of more than 4,096 elements, doesn't constrain the key. If nothing else in the statement does, it returns 0A000, Cannot resolve routing target: insufficient routing information | Equality and IN with literal values or bind parameters resolve a routing key. A range resolves only under a COLUMN routing function with VALUES IN RANGE collocations, when one collocation's range contains the whole predicate, so give a range both ends inside one collocation. Under MOD, HASH, and PREFIX, a range on the routing key is refused. Otherwise, pass the key with = or IN, and put other filters on columns outside the routing key | 
| An UPDATE of the routing key | You can't update a routing key column, whatever the new value. Delete the row, and insert it again with the new key | 
| A statement that names a scaleout table and a table under a data mapping: 0A000, with a message that a statement can't reference both scaleout tables and tables placed by data mappings. | Name the two tables in separate statements and join in the application, or make both tables scaleout tables that use one routing function | 
| DDL, such as CREATE TABLE, ALTER TABLE, CREATE INDEX, or DROP: 0A000, This operation is not supported in query routing mode. Use the cluster endpoint directly or pin the session to a member cluster. | Run the DDL on each member cluster with cluster names, directly or through a session pin. A pinned session changes only that member cluster's objects. For more information, see [Running DDL through a session pin](databaseclustergroups-schema-changes.md#databaseclustergroups-pin-ddl) | 
| A statement type that the routing layer doesn't handle, such as CALL, ALTER SYSTEM, or PREPARE TRANSACTION: 0A000. COPY FROM STDIN into a scaleout table, a whole-table COPY TO STDOUT, or MERGE on a scaleout table: 0A000, This statement type cannot be routed. An INSERT ... SELECT into a scaleout table: 0A000, INSERT with a non-VALUES source is not supported for scaleout routing | Run it on the member cluster, directly or through a session pin. To load a scaleout table, see [Loading data into member clusters](databaseclustergroups-loading-data.md) | 
| A filter or ORDER BY on a dbclustergroup\_sys table that it doesn't accept: 0A000, for example AND/OR are not supported in the WHERE clause on this table | Read with one equality or one tuple equality, or read the whole table and filter and sort it in your client. For more information, see [Parameters and options](databaseclustergroups-sql-select-data-mappings.md#databaseclustergroups-sql-select-data-mappings-parameters) | 
| A table in a schema that has no data mapping: 42P01, relation "<schema>.<table>" does not exist. A catalog read or a regclass cast that names such a schema: 3F000, schema "<schema>" does not exist | Map the schema or the table. Set search\_path to the router schema, or qualify each name. See [Running queries and transactions through the routing layer](databaseclustergroups-queries.md) | 
| A query on a scaleout table from a database or schema that the table doesn't use: 0A000, namespace '<database>.<schema>' does not participate in scaleout table '<name>' | Connect to a database that the table uses, and set search\_path to its schema | 
| A routing key value that maps to no collocation: 23514, no collocation of table "<table>" found for row on INSERT, or 0A000, No collocation matched the evaluated routing function result | List every value in the routing function, for example every negative MOD remainder. See [Routing functions](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-functions) | 
| A catalog read across member clusters: 0A000, this query on <objects> across member clusters is not supported: <reason>, where <objects> lists the catalog tables that the read names. In a transaction block, after a routed statement: 0A000, querying across member clusters inside a transaction is not supported | Run the read outside a transaction block, if the routing layer combines its rows there. Otherwise, run it in a pinned session or on a direct connection, on every member cluster that it spans. For the rule, see [Statement compatibility](databaseclustergroups-compatibility.md) | 

------

**Aurora MySQL:** After the routing layer refuses a statement in a transaction for reaching a second member cluster, the transaction stays open on the first member cluster. Run `ROLLBACK`: a `COMMIT` commits the statements that ran before the refused one. Text and binary-protocol prepared statements work on a scaleout table. The routing layer routes each execute by the routing key value bound for that execute.

**Aurora PostgreSQL:** A refused statement inside a transaction block aborts the transaction. Later statements fail with `25P02`, and `COMMIT` returns `ROLLBACK`. Run `ROLLBACK`, and retry the whole transaction. A refusal outside a transaction block changes no session state.

A data access permission error comes from the member cluster, which enforces data privileges. A missing grant returns `1142` for one user (Aurora MySQL) or `42501`, `permission denied for table <table>` (Aurora PostgreSQL). Read the user's grants on each member cluster (direct), with `SHOW GRANTS` on Aurora MySQL, or for example with `\dp` in `psql` on Aurora PostgreSQL.

If statements fail for one user, or right after a move, create the missing member cluster user or grant on each member cluster that lacks it. This includes a move target. For more information, see [Router users and routing layer privileges](databaseclustergroups-router-users.md).

**Aurora MySQL:** A move doesn't create users. Also check the user name for leading or trailing spaces. If a new scaleout table fails, check for a collocation that the routing function leaves out. The group doesn't check that a mapping row's table exists on its member cluster, so compare `cluster_db_name` and `cluster_table_name` with the member cluster's tables.

**Aurora MySQL:** A statement that the routing layer resolves but can't deliver isn't refused: on Aurora MySQL, it returns error `1429` (no healthy endpoint), `1105`, or `1053` (08S01) when the member cluster doesn't accept or open the session in time. For the ordered checks, see [A member cluster is unreachable through the routing endpoint](databaseclustergroups-ts-stalls.md#databaseclustergroups-a-member-cluster-is-unreachable-through-the-router). To check a new setup step by step, see [Before you start: what to collect](databaseclustergroups-troubleshooting.md#databaseclustergroups-before-you-start-troubleshooting).

**Aurora PostgreSQL:** A statement that the routing layer resolves but can't deliver isn't refused. It returns `HV00N` or `08006`, or the error that the member cluster returned for the new session. A sign-in can also get `53300`. For the ordered checks, see [A member cluster is unreachable through the routing endpoint](databaseclustergroups-ts-stalls.md#databaseclustergroups-a-member-cluster-is-unreachable-through-the-router).

## Wrong rows, or rows from an unexpected member cluster
<a name="databaseclustergroups-wrong-or-surprising-results"></a>

**Symptom.** A statement returns no rows, rows from an unexpected member cluster, a value that differs from a direct connection, or a retryable error right after a mapping change.

**Check.** At the routing endpoint, compare the `EXPLAIN` target with the router name's mapping row or the scaleout table's routing function.

Then check the following, in order. The statements for each check follow the table.

The checks read `dbclustergroup_sys.data_mappings`, so use a router user that has `dbclustergroup_metadata_read_only`, `dbclustergroup_metadata_admin`, or `dbclustergroup_super_admin`. Without one, the read fails with error `1227` on Aurora MySQL, or on Aurora PostgreSQL with SQLSTATE `42501`, `permission denied: must have role "DBCLUSTERGROUP_METADATA_READ_ONLY" or "DBCLUSTERGROUP_METADATA_ADMIN"`.

1. **Is the name mapped?** At the routing endpoint, look up the router name in `data_mappings`. Then, on the member cluster that the row names (direct), confirm that the database, the schema (Aurora PostgreSQL), and the table exist. The group doesn't check that they exist.

1. **Aurora MySQL:** **Is the key sent bare, as its column's type?** In the client, check how the driver binds the key. Send the key bare, as a literal of its column's type.

   **Aurora PostgreSQL:** **Is the key sent as its column's type?** Bind the key as its column's type. The routing layer converts a key value to the key's type, or refuses it with SQLSTATE `0A000`.

1. **Aurora MySQL:** **Does the session carry a pin?** At the routing endpoint, read `pin_status` and `member_cluster_alias` in `router_processlist`. For the columns, see [Process list: router\_processlist and router\_stat\_activity](databaseclustergroups-sysviews-router-processlist.md).

   **Aurora PostgreSQL:** **Does the session carry a pin?** In the session, run `SELECT aurora_db_instance_identifier();`. On a pinned session, it names an instance of the pinned member cluster. `SHOW router_cluster_pin` doesn't confirm a pin.

1. **Did the routing change?** At the routing endpoint, read the scaleout table and routing function definitions back, and compare them with your export. A routing function switch moves no rows, so the routing layer can stop finding existing rows by their key.

1. **Are rows on the wrong member cluster?** On a clone of each member cluster (direct), count the rows of a member table whose key routes to another collocation. A row that a direct connection, a pin, or a routed write that names a member table wrote there can't be read through the routing endpoint.

1. **Aurora MySQL:** **Is a scaleout table name reused?** At the routing endpoint, list the scaleout table names with `SHOW SCALEOUT TABLES`. For more information, see [SHOW SCALEOUT TABLES and aurora\_scaleout\_tables](databaseclustergroups-sql-show-scaleout.md).

   **Aurora PostgreSQL:** **Is a scaleout table name reused?** At the routing endpoint, list the scaleout table names with `SELECT aurora_scaleout_tables();`. Scaleout table names are unique across the whole group, so a schema or database qualifier never selects a different scaleout table. But the database and schema that the statement names, or takes from `search_path`, must hold one of the table's members. Otherwise, the routing layer returns `0A000`, `namespace '<database>.<schema>' does not participate in scaleout table '<table>'`. When that schema has its own data mapping, the routing layer sends the statement to that mapping's member cluster, which returns `42P01`, `relation ... does not exist`.

1. **Do string keys match byte for byte?** On each member cluster (direct), compare the key column's type, character set (Aurora MySQL), and collation on every member table.

1. **Did a mapping change?** At the routing endpoint, compare `data_mappings` with your last export, and check that each object exists, with its rows, on the member cluster that its row names.

**Cause and fix.** Find what you see in the following table or the details that follow.

------
#### [ Aurora MySQL ]


| You see | Cause | Fix | 
| --- | --- | --- | 
| A statement fails with Aurora MySQL 1412 right after a mapping change, or after the cutover of a move | The statement was routed on the older mapping. On Aurora MySQL, the routing layer resends a text-protocol statement up to 3 times first, then returns 1412 with the statement not run and the session intact. An open transaction stays open, so retry the statement. If the transaction already ran a statement on the older mapping, you get error 63928 instead, and the transaction is rolled back. For when a change reaches the routing layer, see [Applying data mapping changes](databaseclustergroups-data-mappings.md#databaseclustergroups-when-a-data-mapping-change-takes-effect) | Retry. A retry routes on the new mapping. On Aurora MySQL, retry the statement | 
| A statement fails with Aurora MySQL 63928 (SQLSTATE 40001) inside a transaction | A mapping or definition changed after the transaction's first routed statement, and the routing layer already rolled the whole transaction back. For the retry rule, see [Transaction errors and retries](databaseclustergroups-sessions.md#databaseclustergroups-when-a-mapping-change-reaches-an-open-transaction) | Retry the whole transaction from its first statement; don't send COMMIT. If the session holds server-side prepared statements, the routing layer closes the connection instead: reconnect and run the whole transaction again | 
| A lookup by key returns nothing, but the row is on a member cluster | The client sent the key quoted or as another type, the routing function changed, or a write put the row on a member cluster that its key doesn't map to | Bind the key as its column's type and send it bare. A routing function switch moves no rows. On a clone, count rows whose key routes elsewhere | 
| Two rows for one key, on two member clusters | A write after a routing function switch. Or a write that skips the routing function: a write to a member table on a direct connection or a session pin, or a routed write that names a member table instead of the scaleout table | Write through the scaleout table's name, not a member table's, and stop writes to member tables over direct connections and pins. Repair the rows so that each is on the member cluster that its key maps to, before you rely on reads of those keys | 
| An empty result in one session only | The session carries a session pin to another member cluster | Clear the pin when the pinned work is done | 
| Reads of a scaleout table return another database's rows | Two databases reuse one scaleout table name. Scaleout table names are group-wide | Give every scaleout table a name that no other database uses | 
| A mapping change pointed reads at the wrong place | A wrong mapping write. No API restores mappings on their own | Restore the rows from the export that you take before and after each change. For more information, see [Exporting the mappings before and after a change](databaseclustergroups-changing-mappings.md#databaseclustergroups-export-mappings) | 
| A unit of work rolled back, but some writes stayed | On Aurora MySQL, the application sent COMMIT after a refused statement in a transaction | After a refused statement in a transaction, run ROLLBACK | 
| A table-less read of the version or a variable doesn't match the member cluster | The routing layer answers some table-less reads itself, with the session's value or its own | Read a member cluster's setting in a routed statement, or on the member cluster directly | 

------
#### [ Aurora PostgreSQL ]


| You see | Cause | Fix | 
| --- | --- | --- | 
| A statement outside a transaction block fails with 40001 right after a mapping change, or after the cutover of a move | The statement was routed on the older mapping. The routing layer re-sends a simple-query request of up to 1 MiB up to 3 times first, and then returns the error. The session stays usable | Retry the statement. A retry routes on the new mapping | 
| A statement fails with 40001, with a message that the routing mappings of the transaction changed and that you must retry the transaction, inside a transaction block | A mapping changed under the transaction. A re-send can't succeed inside a transaction block | Run ROLLBACK, and retry the whole transaction from its first statement. See [Retrying after an error](databaseclustergroups-queries.md#databaseclustergroups-queries-retries) | 
| A lookup by key returns nothing, but the row is on a member cluster | The routing function changed, or a write put the row on a member cluster that its key doesn't map to | Bind the key as its column's type. A routing function switch moves no rows. On a clone, count rows whose key routes elsewhere | 
| Two rows for one key, on two member clusters | A write after a routing function switch. Or a write that skips the routing function: a write to a member table on a direct connection or a session pin, or a routed write that names a member table instead of the scaleout table | Write through the scaleout table's name, not a member table's, and stop writes to member tables over direct connections and pins. Repair the rows so that each is on the member cluster that its key maps to | 
| An empty result in one session only | The session carries a session pin to another member cluster | Clear the pin when the pinned work is done | 
| Reads of a scaleout table return another database's rows | Scaleout table names are unique across the group, so one name can't be reused in another database or schema | Give every scaleout table a name that is unique in the group | 
| A mapping change pointed reads at the wrong place | A wrong mapping write. No API restores mappings on their own | Restore the rows from the export that you take before and after each change. See [Managing data mappings](databaseclustergroups-data-mappings.md#databaseclustergroups-data-mappings-managing) | 
| Rows for existing keys aren't found after ALTER SCALEOUT TABLE ... ADD ROUTING FUNCTION | The statement succeeds on a table that holds rows and moves no rows | Change the routing function only on a scaleout table that holds no rows. See [Errors](databaseclustergroups-sql-alter-scaleout-table.md#databaseclustergroups-sql-alter-scaleout-table-errors) | 
| Rows aren't found after CREATE SCALEOUT TABLE over member tables that held rows | The statement doesn't check that each existing row is in the member table that the routing function selects for it | Insert the row at the routing endpoint, and then delete it from the wrong member table. See [Loading data into member clusters](databaseclustergroups-loading-data.md) | 
| Rows aren't found after an UPDATE of member\_cluster\_alias or router\_collocation\_group in data\_mappings | The UPDATE changes only the mappings and moves no rows | Map each object to the member cluster that holds it. To move rows, run a data movement job. See [Collocations](databaseclustergroups-data-mappings.md#databaseclustergroups-collocation-groups) | 
| Open sessions keep reading the old member cluster after a database-level mapping change | A session on a database-level mapping is relayed to one member cluster at connect, and keeps that member cluster until it reconnects | Close the open sessions of the database before you change its mapping. See [Managing data mappings](databaseclustergroups-data-mappings.md#databaseclustergroups-data-mappings-managing) | 
| A table-less read of the version doesn't match the member cluster | The routing layer answers SELECT version(), SHOW server\_version, and current\_setting('server\_version') itself, with a fixed value | Read the version with SELECT aurora\_version(); on the member cluster (direct) | 

------

------
#### [ Aurora MySQL ]

```sql
-- Runs at: routing endpoint. Read-only for SELECT; EXPLAIN ANALYZE changes no rows.
EXPLAIN SELECT * FROM {{ROUTER_DB}}.{{ROUTER_TABLE}} WHERE {{ROUTING_KEY}} = {{KEY_VALUE}};

-- Runs at: routing endpoint. Read the whole table; filter in your client.
SELECT * FROM dbclustergroup_sys.data_mappings;
```

------
#### [ Aurora PostgreSQL ]

```sql
-- Runs at: routing endpoint. EXPLAIN without ANALYZE doesn't run the statement.
EXPLAIN SELECT * FROM {{ROUTER_SCHEMA}}.{{ROUTER_TABLE}} WHERE {{ROUTING_KEY}} = {{KEY_VALUE}};

-- Runs at: routing endpoint. Read the whole table; filter in your client.
SELECT * FROM dbclustergroup_sys.data_mappings;
```

------

**Aurora MySQL:** To clear a pin, run `SET SESSION router_cluster_pin = DEFAULT;`. A table-less read is, for example, `SELECT VERSION()` or `SELECT @@{{variable}}`.

**Aurora PostgreSQL:** To clear a pin, run `SET SESSION router_cluster_pin = DEFAULT;` as a simple query, outside a transaction.

The following statements run the checks in order. Filters on the `dbclustergroup_sys` tables take literal values only (Aurora MySQL), or one equality or one tuple equality with literal values (Aurora PostgreSQL).

------
#### [ Aurora MySQL ]

```sql
-- 1. Runs at: routing endpoint. Router name to cluster name, for a table-level and a database-level router name.
SELECT * FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_table_name) = ('{{ROUTER_DB}}', '{{ROUTER_TABLE}}');
SELECT * FROM dbclustergroup_sys.data_mappings WHERE router_db_name = '{{ROUTER_DB}}';

-- 1. Runs at: routing endpoint. Cluster name to router name, when you start from a name on a member cluster.
SELECT * FROM dbclustergroup_sys.data_mappings WHERE cluster_db_name = '{{CLUSTER_DB}}';

-- 1. Runs at: member cluster endpoint (direct), on the member cluster that the row names.
SELECT TABLE_SCHEMA, TABLE_NAME FROM information_schema.TABLES
 WHERE TABLE_SCHEMA = '{{CLUSTER_DB}}' AND TABLE_NAME = '{{CLUSTER_TABLE}}';

-- 3. Runs at: routing endpoint. Read the whole table; filter on pin_status in your client.
SELECT * FROM dbclustergroup_sys.router_processlist;

-- 4. and 6. Runs at: routing endpoint, in a session without a pin.
SHOW SCALEOUT TABLES;
SHOW CREATE SCALEOUT TABLE {{ROUTER_DB}}.{{TABLE}};
SHOW CREATE SCALEOUT ROUTING FUNCTION {{ROUTING_FUNCTION}};
```

------
#### [ Aurora PostgreSQL ]

```sql
-- 1. Runs at: routing endpoint. Router name to cluster name, for a table-level and a schema-level router name.
SELECT * FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_schema_name, router_table_name) = ('{{ROUTER_DB}}', '{{ROUTER_SCHEMA}}', '{{ROUTER_TABLE}}');
SELECT * FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_schema_name) = ('{{ROUTER_DB}}', '{{ROUTER_SCHEMA}}');

-- 1. Runs at: routing endpoint. Cluster name to router name, when you start from a name on a member cluster.
SELECT * FROM dbclustergroup_sys.data_mappings WHERE cluster_db_name = '{{CLUSTER_DB}}';

-- 1. Runs at: member cluster endpoint (direct), on the member cluster that the row names.
SELECT table_schema, table_name FROM information_schema.tables
 WHERE table_schema = '{{CLUSTER_SCHEMA}}' AND table_name = '{{CLUSTER_TABLE}}';

-- 4. and 6. Runs at: routing endpoint, in a session without a pin.
SELECT aurora_scaleout_tables();
SELECT aurora_get_scaleout_tabledef('{{TABLE}}');
SELECT aurora_get_scaleout_routing_functiondef('{{ROUTING_FUNCTION}}');
```

------

To count rows on the wrong member cluster (check 5), run the following on a clone of the member cluster, or on a reader of it (direct), one primary key range at a time. Take the buckets of each member table from your routing function definition. The statement is for a `MOD` routing function. On Aurora PostgreSQL, `mod()` keeps the sign of the key, as the routing function does.

------
#### [ Aurora MySQL ]

```sql
-- 5. Runs at: a clone or a reader of the member cluster (direct). MOD: rows outside the member table's buckets.
SELECT /*+ MAX_EXECUTION_TIME(10000) */ COUNT(*) AS rows_on_wrong_member
FROM {{CLUSTER_DB}}.{{MEMBER_TABLE}}
WHERE {{PK}} >= {{LOW}} AND {{PK}} < {{HIGH}}
  AND MOD({{ROUTING_KEY}}, {{N}}) NOT IN ({{BUCKETS}});

-- 7. Runs at: member cluster endpoint (direct), on each member cluster.
SELECT TABLE_NAME, COLUMN_NAME, COLUMN_TYPE, CHARACTER_SET_NAME, COLLATION_NAME
FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = '{{CLUSTER_DB}}' AND COLUMN_NAME = '{{ROUTING_KEY}}';
```

------
#### [ Aurora PostgreSQL ]

```sql
-- 5. Runs at: a clone or a reader of the member cluster (direct). MOD: rows outside the member table's buckets.
SET statement_timeout = '10s';
SELECT count(*) AS rows_on_wrong_member
FROM {{CLUSTER_SCHEMA}}.{{MEMBER_TABLE}}
WHERE {{PK}} >= {{LOW}} AND {{PK}} < {{HIGH}}
  AND mod({{ROUTING_KEY}}, {{N}}) NOT IN ({{BUCKETS}});

-- 7. Runs at: member cluster endpoint (direct), on each member cluster.
SELECT table_name, column_name, data_type, character_maximum_length, collation_name
FROM information_schema.columns
WHERE table_schema = '{{CLUSTER_SCHEMA}}' AND column_name = '{{ROUTING_KEY}}';
```

------

------
#### [ Aurora MySQL ]


| You see | Cause | Fix | 
| --- | --- | --- | 
| 1146 for a name that the application uses | The table isn't in the routing metadata of the group | Look up the router name in data\_mappings, and map the name or fix the mapping | 
| Date and time values differ by member cluster | Direct connections use each member cluster's time zone, and routed sessions on Aurora MySQL use the routing endpoint time\_zone parameter, \+00:00 by default | Set time\_zone in the session or the routing endpoint parameter, and keep the time zone the same on every member cluster for direct connections. A session-level SET applies on each member cluster that the session reaches | 
| String keys that look equal route or read differently | The keys differ in invisible characters, Unicode normalization, or length, or the key column's type, character set, or collation differs between member tables | Clean the keys, use one type and collation for the key column on every member table, and run with a strict sql\_mode, so that a write that would truncate a key fails | 

------
#### [ Aurora PostgreSQL ]


| You see | Cause | Fix | 
| --- | --- | --- | 
| 42P01 for a name that the application uses | The schema or table isn't in the routing metadata of the group | Look up the router name in data\_mappings, and map the name or fix the mapping | 
| Date and time values differ by member cluster | Direct connections use each member cluster's settings. The routing layer sends DateStyle, TimeZone, default\_transaction\_isolation, and client\_encoding to every member cluster session, so per-role defaults for these four on a member cluster don't apply to routed sessions | Set TimeZone and DateStyle in the session, and keep them the same on every member cluster for direct connections | 
| String keys that look equal route or read differently | The keys differ in invisible characters, letter case, Unicode normalization, or length. The plain HASH algorithms hash string keys byte for byte, with no collation. Or the key column's type or collation differs between member tables | Clean the keys, and use one type and collation for the key column on every member table. To fold case, accents, and whitespace before hashing, use a \*\_normalized HASH algorithm. See [HASH](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-functions-hash) | 

------

On Aurora MySQL, every routed session uses `utf8mb4`, so the client character set can't make a string key route differently between clients. The routing endpoint refuses a client that connects with another character set, such as `latin1`, with error `1115`, and refuses `SET NAMES` with another character set with error `1115` (`Unknown character set: 'latin1'`). The session collation doesn't change routing either: the routing layer compares a string key under the routing key's collation, or, under a `*_normalized` `HASH` algorithm, normalizes it whatever the collation. For more information, see [Collations and string routing keys](databaseclustergroups-character-sets.md#databaseclustergroups-character-sets-routing-keys).

**Aurora PostgreSQL:** Every query-routed session uses `UTF8`, so the client encoding can't make a string key route differently between clients. In query routing mode, the routing endpoint refuses another encoding at connect and on `SET` with `22023`, `invalid value for parameter "client_encoding": "<value>"`. A session on a database-level mapping keeps the client encoding that it declares, because the member cluster handles the encoding of a relayed session.

## A session behaves differently through the routing endpoint
<a name="databaseclustergroups-a-session-behaves-differently-through-the-router"></a>

**Symptom.** A session setting, a variable (Aurora MySQL) or parameter (Aurora PostgreSQL), a pooled connection, or a session pin behaves differently than on a direct connection to a member cluster.

**Check.** Read the value in the session at the routing endpoint, in a routed statement, and on the member cluster (direct). For what the routing layer answers itself, see [Variables, character sets, and statements the routing layer answers](databaseclustergroups-session-variables.md). For pins, see [Session pinning](databaseclustergroups-sessions.md#databaseclustergroups-session-pinning).

**Cause.** The routing layer keeps one session for the client and opens member cluster sessions behind it. It replays the session's settings on each member cluster that the session reaches, and answers some statements itself.

**Fix.** Find the behavior in the following table or the details that follow.

------
#### [ Aurora MySQL ]


| Behavior | Fix | 
| --- | --- | 
| A variable that the session and the routing layer don't set runs under each member cluster's own value | Keep member cluster parameters the same, and set the values that you rely on in the session | 
| A pinned session passes statements through to its member cluster. Router names and scaleout tables aren't reachable, and a write to a member table bypasses routing. Temporary objects on the member cluster don't block the return to routing | Use cluster names, keep each row on the member cluster that its key maps to, and clear the pin outside a transaction when the work is done | 
| A prepared statement fails after a pin or unpin with 1235, Prepared statement cannot run in the current pin state., or a SQL PREPARE statement fails on EXECUTE after a pin with 4163, with a message that holds Prepared statement cannot run in the current pin state. or Prepared statement needs to be re-prepared | A pin prepares a SQL PREPARE statement again on the pinned member cluster only when the statement routes to that member cluster and database, and the session's current sql\_mode reads it the same way as at its PREPARE. EXECUTE of any other prepared statement fails. Prepare the statement again after the pin or unpin | 
| A name that resolved before a pin or unpin doesn't resolve after it | A pin first runs USE of the pin's database part, or of the session's current database, on the member cluster. If that name isn't a database there, the pin is refused and the session stays as it was. Name the cluster database in the pin, as in 'alias@cluster\_db'. After an unpin, the current database keeps its value, so run USE with a router name before the next routed statement | 
| A pin or unpin is refused | A pin can't change inside an open transaction. Commit or roll back, and then pin or unpin with SET SESSION, not SET GLOBAL or SET LOCAL | 
| A pooled connection carries another request's session settings | Reset session state when the pool returns a connection, or set the session values on borrow | 

------
#### [ Aurora PostgreSQL ]


| Behavior | Fix | 
| --- | --- | 
| A parameter that the session and the routing layer don't set runs under each member cluster's own value. ALTER ROLE ... SET at the routing endpoint fails with 0A000 | Keep member cluster parameters the same, and set the values that you rely on in the session | 
| A pinned session sends every statement to its member cluster without parsing it. The exceptions are a SET router\_cluster\_pin statement sent with the simple query protocol, which unpins or re-pins the session, and a DISCARD ALL sent alone with the simple query protocol outside a transaction block, which ends the pin. Router names and scaleout tables aren't reachable, a write to a member table bypasses routing, and DDL changes only that member cluster's objects. An unpin closes the pinned member cluster session, so its temporary objects and session settings on that member cluster end with it | Use cluster names, keep each row on the member cluster that its key maps to, and clear the pin outside a transaction when the work is done | 
| A prepared statement fails after a pin or unpin with 22P02, invalid input syntax for type integer: "Prepared statement cannot run in the current pin state.", or with 0A000, Prepared statement cannot run in the current pin state. | A pin prepares each SQL-level prepared statement again on the pinned member cluster. A statement that doesn't route to that member cluster and database can't run. Prepare the statement again after the pin or unpin | 
| A pin is refused with 22023, the pin must name a database as 'member\_cluster/database' | Name the member cluster alias and the cluster database, as in 'member-a/app\_db' | 
| A pin or unpin fails with 25001 inside a transaction. Through the extended query protocol, it fails with 0A000, or with 42704 in a pinned session | Inside a transaction block, the error aborts the transaction, so run ROLLBACK. Then pin or unpin with SET SESSION, sent as a simple query | 
| A pooled connection carries another request's session settings | Reset session state when the pool returns a connection, or set the session values on borrow | 

------

The routing layer holds a session's `SET` statements and applies them on each member cluster that the session reaches.

**Aurora MySQL:** This includes `SET SESSION TRANSACTION ISOLATION LEVEL`. `SET TRANSACTION` before `BEGIN` sets the level for the next transaction only.

**Aurora PostgreSQL:** Inside a transaction block, the routing layer refuses a `SET` (including `SET LOCAL`) or a `RESET` of `search_path`, `client_encoding`, `standard_conforming_strings`, `DateStyle`, `TimeZone`, and `IntervalStyle`, and of `extra_float_digits` when it changes float output. It refuses `RESET ALL` too. These fail with `25001`, `this parameter can only be set at session level`. `SET LOCAL search_path` is allowed.

**Aurora MySQL:** A pin change inside a transaction returns `1179`. With `autocommit = 0`, the first read or write opens a transaction. Clear a pin with `SET SESSION router_cluster_pin = DEFAULT;` outside a transaction. A `USE` of an unmapped router database name doesn't fail when you run it, and the first statement after it fails instead.

**Aurora PostgreSQL:** A driver that opens a transaction before each statement must turn on autocommit for these settings and for pins. On a pinned session, a `SET client_encoding` goes to the member cluster unchecked. However, the session can't unpin or pin again until `client_encoding` is `UTF8` again.

For connection drops after an idle period, see [Connecting fails, is slow, or drops](databaseclustergroups-ts-connections.md#databaseclustergroups-connecting-fails-or-is-slow).

## Fixing errors by code
<a name="databaseclustergroups-ts-routing-error-fixes"></a>

The following sections give what to do for each routing, scaleout table, and session error, by its error code (Aurora MySQL) or SQLSTATE (Aurora PostgreSQL) and a short form of its message. For how to read an error from the routing endpoint, see [Using error codes to troubleshoot](databaseclustergroups-troubleshooting.md#databaseclustergroups-ts-using-error-codes).

### Fixing routing and data mapping errors
<a name="databaseclustergroups-ts-routing-error-fixes-routing"></a>

The following table lists routed statements first, and then writes to the data mappings. For the message text and cause of each error, see [Routing and data mapping errors](databaseclustergroups-errors-routing.md).

------
#### [ Aurora MySQL ]


| Aurora MySQL code (SQLSTATE) | Error | What to do | 
| --- | --- | --- | 
| 1235 (42000) | The statement reaches more than one member cluster | To see the member cluster that each part of the statement reaches, run EXPLAIN on each part at the routing endpoint. Use routing key values that resolve to one member cluster, or send one statement for each member cluster and combine the results in the application. See [Checking which member cluster a statement reaches](databaseclustergroups-queries.md#databaseclustergroups-queries-explain). | 
| 1235 (42000) | The transaction reaches a second member cluster | Run ROLLBACK, and retry the whole transaction. On Aurora MySQL, a COMMIT commits the statements that ran before the rejected one. Run the statement for the other member cluster in its own transaction. See [Sessions, transactions, and session pinning](databaseclustergroups-sessions.md). | 
| 1235 (42000) | Queries referencing both Scaleout Tables and Router Tables in the same statement are not supported. ... | Run two statements and combine the results in the application, or make the second table a scaleout table too. | 
| 1235 (42000) | Cannot resolve routing target: insufficient routing information | Add an equality or IN on the routing key, with literal values. Compute other values in your application. | 
| 1235 (42000) | Unsupported predicate value type for routing key | Pass the routing key as a literal. | 
| 1235 (42000) | Operator '...' is not supported on routing key columns, or Range predicate on table '...' is not supported, or ... is not fully contained in a single collocation | Use = or IN on the routing key. A range resolves only under a COLUMN routing function with VALUES IN RANGE collocations, when one collocation's range holds the whole range. Otherwise, put the filter on columns outside the routing key. For the range predicates that resolve, see [Statements that resolve to one member cluster](databaseclustergroups-scaleout-tables.md#databaseclustergroups-how-data-distribution-works). | 
| 1235 (42000) | UPDATE of routing key column '<column>' is not allowed | Delete the row, and insert it again with the new key. | 
| 1235 (42000) | No collocation matched the evaluated routing function result, or the constant isn't valid for the routing function | Use a key that the routing function covers. To cover more values, create the routing function again with full coverage. | 
| 1526 (HY000) | Table '<table>' has no collocation for the row's routing key, for a row of an INSERT or REPLACE | Use a key that the routing function covers. To cover more values, create the routing function again with full coverage. | 
| 1235 (42000) | Required routing key column '<column>' not found in the column list | Include the routing key in the column list. | 
| 1235 (42000) | Routing key column '<column>' has an invalid position in metadata | List the columns in the INSERT. Or give each key column its position with ALTER SCALEOUT TABLE {{table\_name}} ROUTE BY KEY({{column}} POSITION({{n}})), which keeps the routing function. List every key column, with its COLLATE if it has one, because the statement replaces all of the keys. The routing layer doesn't check the positions against the member tables, so make sure each key column is at that position in every member table. | 
| 1235 (42000) | No member cluster could be resolved for this query | Read dbclustergroup\_sys.data\_mappings for the objects that the statement names. Name a mapped object in the statement, or give the routing key of the scaleout table. To see the member cluster that the routing layer selects, put EXPLAIN in front of the statement at the routing endpoint. | 
| 1235 (42000) | This operation is not supported in query routing mode. Use the cluster endpoint directly or pin the session to a member cluster. | Connect to the endpoint of the member cluster, or pin the session to a member cluster. Then run the statement again with cluster names. See [Running DDL through a session pin](databaseclustergroups-schema-changes.md#databaseclustergroups-pin-ddl). | 
| 1235 (42000) | Aurora MySQL: This statement type is not supported | Run the statement on the member cluster, through its own endpoint or a session pin. | 
| 1235 (42000) | An unsupported query on a dbclustergroup\_sys table. The message names the unsupported part | Rewrite the filter as a single equality, for example WHERE (router\_db\_name, router\_table\_name) = ('<db>', '<table>'), or read the whole table and sort it in your client. | 
| 1235 (42000) | Joining '<catalog object>' with '<db.table>' is not supported | Query the catalog and the table in separate statements. | 
| 1064 (42000) | Aurora MySQL: a request that holds more than one statement returns a syntax error | On Aurora MySQL, send one statement in each request, or turn on the client's multi-statement option (CLIENT\_MULTI\_STATEMENTS). With that option on, the routing layer runs the statements one at a time, and each routes on its own, up to 256 statements in a request. Without it, the request returns error 1064, as on an Aurora DB cluster. The 1235 message, Multiple statements in a single request are not supported, comes only from a single-statement parse, such as the inner text of a SQL PREPARE. | 
| 1243 (HY000) | Unknown prepared statement handler | Prepare the statement again. You don't need to turn off server-side prepared statements. | 
| 1105 (HY000), 1429 (HY000), or 1053 (08S01) | An internal error occurred while processing the statement. or Member cluster unavailable; reconnect and retry the statement (1105), Member cluster is currently unavailable: no healthy endpoint (1429), or Member cluster is not accepting new sessions; reconnect and retry the statement or Member cluster session did not open in time; reconnect and retry the statement (1053) | For An internal error occurred while processing the statement. (1105), retry the statement, and contact AWS Support if the error persists. A mapping or collocation problem returns its own error (1490, 1526, or 1235), not 1105. The other messages mean that the routing layer can't reach the member cluster or open a session on it. For the full check, see [A member cluster is unreachable through the routing endpoint](databaseclustergroups-ts-stalls.md#databaseclustergroups-a-member-cluster-is-unreachable-through-the-router). | 
| 1146 (42S02) | Aurora MySQL: Table '<name>' doesn't exist | Map the table, or use its current router name. On Aurora MySQL, if the error comes inside a transaction, run ROLLBACK first, because the transaction stays open. | 
| 1049 (42000) | Aurora MySQL: Unknown database '<name>' | Map the database. | 
| 1412 (HY000) | Aurora MySQL: Table definition has changed, please retry transaction | On Aurora MySQL, the routing layer resends a text-protocol statement up to three times first, then returns this error with the session intact. Retry the statement. An open transaction stays open, so retry only the statement. A retry routes on the new mapping. See [Applying data mapping changes](databaseclustergroups-data-mappings.md#databaseclustergroups-when-a-data-mapping-change-takes-effect). | 
| 63928 (40001) | Aurora MySQL: Aurora DB Cluster Group routing mappings referenced by this transaction have changed. Transaction rolled back. Please retry | Aurora MySQL, inside a transaction: the routing layer already rolled the transaction back. Retry the whole transaction from its first statement. If the session holds server-side prepared statements, the routing layer closes the connection instead: reconnect and run the whole transaction again. See [Transaction errors and retries](databaseclustergroups-sessions.md#databaseclustergroups-when-a-mapping-change-reaches-an-open-transaction). | 
| 1064 (42000) | Aurora MySQL: You have an error in your SQL syntax | Correct the statement. | 
| 1227 (42000) | Access denied; you need the 'DBCLUSTERGROUP\_METADATA\_ADMIN' privilege for this operation | Run the write as a router user that holds the privilege. | 
| 64004 (42000) | Member cluster '<alias>' doesn't exist (the alias isn't a member cluster alias) | Use an alias from member\_cluster\_mappings. | 
| 64021 (42000) | <Database\|Table> '<alias>' already has a data mapping | Choose another name, or change the existing mapping with UPDATE. | 
| 1235 (42000) | Reserved identifier ..., or Invalid character ... for a data mapping | Choose another name. | 
| 64062 (42000) | The collocation is already on another member cluster | Use the member cluster of that collocation, or a new collocation name for this member cluster. | 
| 64043 (42000) | The member cluster of a single data mapping can't change through its own row: member\_cluster\_alias can't be changed on one data mapping because '<mapping>' belongs to collocation group '<collocation>' | Move the whole collocation in one statement, with WHERE router\_collocation\_group = '<collocation>'. To move one mapping on its own, set member\_cluster\_alias and a new router\_collocation\_group in the same SET list. | 
| 1235 (42000) | db\_cluster\_identifier is read-only | Remove db\_cluster\_identifier from the column list or the SET list. Set member\_cluster\_alias instead. | 
| 1235 (42000) | Writes (INSERT/UPDATE/DELETE) on dbclustergroup\_sys.data\_mappings are not allowed inside a transaction (opened by BEGIN/START TRANSACTION or SET autocommit=0) | Commit or roll back, turn on autocommit (SET autocommit = 1), and then run the write as its own statement. | 
| 1235 (42000) | cannot remove data mapping '<db>.<table>': referenced by a scaleout table | Drop the scaleout table first, and then delete the mapping. | 

------
#### [ Aurora PostgreSQL ]


| SQLSTATE | Error | What to do | 
| --- | --- | --- | 
| 0A000 | Statements across member clusters are not supported. Ensure the statement targets a single member cluster. | To see the member cluster that each part of the statement reaches, run EXPLAIN on each part. Use routing key values that resolve to one member cluster, or send one statement for each member cluster. See [Checking which member cluster a statement reaches](databaseclustergroups-queries.md#databaseclustergroups-queries-explain). | 
| 0A000 | transactions across member clusters are not supported | Run ROLLBACK, and retry the whole transaction. Run the statement for the other member cluster in its own transaction. See [Transactions](databaseclustergroups-sessions.md#databaseclustergroups-transactions). | 
| 0A000 | A message that a statement can't reference both scaleout tables and tables placed by data mappings. | Run two statements and combine the results in the application, or make the second table a scaleout table too. | 
| 0A000 | Cannot resolve routing target: insufficient routing information | Add an equality, an IN list, or = ANY with an array constructor on the routing key. | 
| 0A000 | A message that reads Unsupported predicate value type for routing key (the first letter can be lower case) | Pass the routing key as a literal or a bind parameter, not an expression. A range resolves only under COLUMN with VALUES IN RANGE, inside one collocation's range. | 
| 0A000 | No collocation matched the evaluated routing function result | Use a key that the routing function covers, or create the routing function again with full coverage. | 
| 23514 | no collocation of table "<table>" found for row | List every value of the key in the routing function, for example the negative MOD remainders. | 
| 0A000 | INSERT with a non-VALUES source is not supported for scaleout routing | Insert with VALUES, or load each member table in a pinned session or on a direct connection. | 
| 0A000 | This statement type cannot be routed, or statement type is not supported | Run the statement in a pinned session or on a direct connection. | 
| 0A000 | This operation is not supported in query routing mode. Use the cluster endpoint directly or pin the session to a member cluster. | Run the DDL or the operation in a pinned session or on a direct connection. | 
| 0A000 | A message that reads no member cluster could be resolved for this query (the first letter can be upper case) | Name a mapped table in the statement. Check the routing details with EXPLAIN. | 
| 0A000 | namespace '<database>.<schema>' does not participate in scaleout table '<name>' | Connect to a database that the table uses, and set search\_path to its schema. | 
| 42P01 | relation "<schema>.<table>" does not exist | Map the schema or the table, or qualify the name. On the member cluster (direct), check that the table exists. | 
| 3F000 | schema "<schema>" does not exist | Map the schema, or run the catalog read in a pinned session. | 
| 40001 | A message that the routing mappings of the transaction changed and that you must retry the transaction | Outside a transaction block, retry the statement. Inside one, run ROLLBACK, and retry the whole transaction. See [Retrying after an error](databaseclustergroups-queries.md#databaseclustergroups-queries-retries). | 
| 54000 | a query may hold at most 256 statements | Send fewer statements in one simple-query request. The statements of one request run in one implicit transaction. | 
| 0A000 | AND/OR are not supported in the WHERE clause on this table, IN lists are not supported; use tuple equality, or ORDER BY is not supported on this table | Read with one equality or one tuple equality, or read the whole table and filter and sort it in your client. See [Parameters and options](databaseclustergroups-sql-select-data-mappings.md#databaseclustergroups-sql-select-data-mappings-parameters). | 
| 42P17 | database "<database>" is already mapped at a different level | Map the database, schema, or table at one level only. See [Managing data mappings](databaseclustergroups-data-mappings.md#databaseclustergroups-data-mappings-managing). | 
| 2BP01 | member\_cluster\_alias cannot be changed on one data mapping because "<mapping>" belongs to collocation group "<collocation>" | Connected to postgres\_dbclustergroup, change member\_cluster\_alias for the whole collocation, with WHERE router\_collocation\_group = '{{COLLOCATION}}'. | 
| 42704 | member cluster "<alias>" doesn't exist | Use an alias that member\_cluster\_mappings lists. | 
| 0A000 | A message that starts with Invalid db\_cluster\_alias '<alias>':, or Identifier name '<name>' is invalid: <reason>, or Identifier name '<name>' is too long | Correct the alias or the name. See [Limitations and considerations for database cluster groups for Aurora](databaseclustergroups-limitations.md). | 
| 0A000 | A message that starts with data mapping limit exceeded, or that contains exceeds the per-request limit of 1000 | Write at most 1,000 rows in one statement, and stay within the group's mapping limit. See [Routing metadata and naming limits](databaseclustergroups-limitations.md#databaseclustergroups-limitations-routing-metadata-limits). | 
| 42501 | permission denied: must have role "DBCLUSTERGROUP\_METADATA\_READ\_ONLY" or "DBCLUSTERGROUP\_METADATA\_ADMIN", or permission denied: must have role "DBCLUSTERGROUP\_METADATA\_ADMIN" | Grant dbclustergroup\_metadata\_read\_only to read the mappings, or dbclustergroup\_metadata\_admin to change them. See [Routing layer privileges](databaseclustergroups-router-users.md#databaseclustergroups-router-users-privileges). | 
| 0A000 | Routing key column '<column>' has an invalid position in metadata | An INSERT ... VALUES with no column list, into a scaleout table whose routing key columns have no POSITION. List the columns in the INSERT. Or give each key column its position with ALTER SCALEOUT TABLE {{table\_name}} ROUTE BY KEY({{column}} POSITION({{n}})), which keeps the routing function. List every key column, with its COLLATE if it has one, because the statement replaces all of the keys. The routing layer doesn't check the positions against the member tables, so make sure each key column is at that position in every member table. | 
| 55P03 | The object is locked, for example by a data movement job | Retry after the other change ends. For a data movement job, retry after its cleanup\_status in move\_info reads Complete. If it stays InProgress after the job ends, contact AWS Support. | 
| 57P03 | the database cluster group metadata is temporarily unavailable | Retry with backoff. A mapping write also fails this way when a member cluster that the change affects has no available writer. | 
| XX000 | an internal error occurred while processing database cluster group metadata | Retry. If the error continues, contact AWS Support with the time and the statement. | 

------

### Fixing scaleout table and routing function errors
<a name="databaseclustergroups-ts-routing-error-fixes-scaleout"></a>

The following table covers statements that create, change, or drop routing functions and scaleout tables. For the message text and cause of each error, see [Scaleout table and routing function errors](databaseclustergroups-errors-scaleout.md).

------
#### [ Aurora MySQL ]


| Aurora MySQL code (SQLSTATE) | Error | What to do | 
| --- | --- | --- | 
| For example, 1064, 1305, 1480, 1481, 1488, 1491, 1493, 1495, 1517, or 1582 (42000 or HY000) | The routing layer refuses the routing function definition | Correct the definition. | 
| 1305 (42000) | FUNCTION <name> does not exist. Use <supported functions>. for an unknown routing function type | Use a routing function type that's available. See [routing function availability](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-function-availability). | 
| 1491 | A parameter data type that the routing function can't use, for example MOD over a non-integer parameter, which returns the matching MySQL partitioning error | Use a parameter of a data type that the routing function supports. See [routing function availability](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-function-availability). | 
| 1235 (42000) | Parameter data type is incompatible with the routing function type, for a parameter data type that MySQL accepts but the routing function can't use | Use a parameter of a data type that the routing function supports. See [routing function availability](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-function-availability). | 
| 64005 (42000) | No data mapping declares the target collocation | Create the data mappings with that router\_collocation\_group first. | 
| 64022, 64025 (42000) | Routing function '<function>' already exists, or the scaleout table name equals a table alias | Choose another name. | 
| 64000 (42000) | Member '<member>' has no data mapping. Create a data mapping for it. | Create the table-level mapping first, and then use its router table name in MEMBER. | 
| 64040 (42000) | Member '<member>' already belongs to a scaleout table | Map a separate table for the new scaleout table, or drop the other scaleout table first. | 
| 64066 (42000) | Scaleout table '<table>' has no member in collocation group '<collocation>', which its routing function targets | Keep one member in each target collocation. | 
| 64024 (42000) | Scaleout table '<table>' already has a member in collocation group '<collocation>' | Give each member its own collocation. | 
| 64042 (42000) | Cannot drop routing function '<function>' referenced by scaleout tables | Drop the scaleout tables that use it first. | 

------
#### [ Aurora PostgreSQL ]


| SQLSTATE | Error | What to do | 
| --- | --- | --- | 
| 25001 | <STATEMENT> cannot run inside a transaction block | Run the statement outside a transaction block, with autocommit on. | 
| 42704 | scaleout table "<t>" doesn't exist, routing function "<f>" doesn't exist, or hash algorithm "<name>" does not exist | Check the name with SELECT aurora\_scaleout\_tables(); or SELECT aurora\_scaleout\_routing\_functions();. Use IF EXISTS on DROP. Write a HASH algorithm name in lowercase. | 
| 42704 | member "<db.schema.table>" has no data mapping | Create a table-level data mapping for each member table first. | 
| 42704 | data type <type> has no default operator class for routing function HASH | Use a key column type that HASH accepts. See [HASH](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-functions-hash). | 
| 42710 | scaleout table "<t>" already exists, or data mapping "<t>" already exists | Choose a name that no scaleout table and no data mapping alias in the group uses. | 
| 2BP01 | cannot drop routing function "<f>" referenced by scaleout tables | Drop or change the scaleout tables that use the routing function first. | 
| 0A000 | cannot drop scaleout table '<t>': other scaleout tables inherit its routing function | Drop the tables that route with ROUTING FUNCTION OF this table first. | 
| 0A000 | cannot remove data mapping '<mapping>': referenced by a scaleout table | Drop the scaleout table before you delete its member's data mapping. | 
| 42601 | A syntax error, for example ALTER SCALEOUT ROUTING FUNCTION, two actions in one ALTER SCALEOUT TABLE, or two tables in one DROP SCALEOUT TABLE | A routing function can't be changed: create a new one. Run one action, or drop one table, in each statement. | 
| 0A000 | This operation is not supported in query routing mode. ..., for CREATE OR REPLACE SCALEOUT ... | Drop the object, and create it again. | 
| 0A000 | Scaleout table must have at least one member, scaleout table '<table>' would have <n> members; the limit is <max>, or a message that the routing function targets more collocations than a scaleout table can have members | Give the scaleout table between one member and the member limit. See [Routing metadata and naming limits](databaseclustergroups-limitations.md#databaseclustergroups-limitations-routing-metadata-limits). | 
| 22P02 | invalid input syntax for type <type>: "<value>", for a VALUES IN value | Give values of the routing function's output type. | 
| 22003 | <type> out of range, for a VALUES IN value | Give values in the range of the routing function's output type. | 
| 42804 | specified value <value> cannot be cast to type <type>, for a boolean VALUES IN value when the output type isn't boolean or a string type | Give values of the routing function's output type. | 
| 0A000 | Value <value> does not have the type this routing function returns (<type>) | Give values of the routing function's output type. | 
| 42P16 | The routing function mixes VALUES IN and VALUES IN RANGE | Use one form for every collocation of the routing function. | 
| 42P17 | Values or ranges are equal or overlap | Give each value or range to one collocation only. Range bounds include both ends. | 
| 42P21 | The routing key has a different collation from the table whose routing function it uses | Use the same collation for the key column on every table that shares the routing function. | 
| 42883 | function MOD(<type>) does not exist | Use an integer key column with MOD. | 
| 0A000 | Parameter data type is incompatible with the routing function type | Use a key column whose type matches the routing function. | 
| 0A000 | VALUES IN RANGE on a string key, a COLUMN key of type text or a date and time type, or a routing function that you define yourself | For COLUMN, use an integer, bigint, smallint, varchar(n), or char(n) key, and VALUES IN for string keys. Use MOD, HASH, PREFIX, or COLUMN. See [Routing functions](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-functions). | 
| 0A000 | this form of aurora\_scaleout\_tables() is not supported in query routing mode; ... | Call the listing function as SELECT aurora\_scaleout\_tables(); or SELECT \* FROM aurora\_scaleout\_tables();, with no other clause. | 
| 42P07 | RENAME list must not contain duplicate target names | Give each table in the RENAME list its own new name. | 
| 0A000 | RENAME list must not rename a table to its own name | Remove that table from the RENAME list. | 

------

### Fixing session and transaction errors
<a name="databaseclustergroups-ts-routing-error-fixes-sessions"></a>

------
#### [ Aurora MySQL ]

The following table covers session pins, session settings, ending a session, XA transactions on a pinned session, and writes during the cutover of a data movement job. For the message text and cause of each error, see [Session and transaction errors](databaseclustergroups-errors-sessions.md). For what to retry after each kind of error, see [Retrying after an error](databaseclustergroups-queries.md#databaseclustergroups-queries-retries).

------
#### [ Aurora PostgreSQL ]

The following table covers session pins, session settings, ending a session, two-phase commit, and reads and writes during the cutover of a data movement job. For the message text and cause of each error, see [Session and transaction errors](databaseclustergroups-errors-sessions.md).

------

------
#### [ Aurora MySQL ]


| Aurora MySQL code (SQLSTATE) | Error | What to do | 
| --- | --- | --- | 
| 1179 (25000) | You are not allowed to pin in a transaction. COMMIT or ROLLBACK first. (unpin for an unpin) | Commit or roll back, and then pin or unpin. | 
| 64004 (42000) | Member cluster '<alias>' doesn't exist | Use an alias from member\_cluster\_mappings. | 
| 1231 (42000) | The router\_cluster\_pin value must be a quoted string, The router\_cluster\_pin variable takes a single value, or Member cluster and database name must both be non-empty | Pass a single single-quoted value that names both the member cluster alias and the database. | 
| 1049 (42000) | Unknown database '<db>', or The member cluster rejected the pin | Pin with '<MEMBER\_CLUSTER\_ALIAS>@<CLUSTER\_DB>', where the database is the cluster name on that member cluster. | 
| 3170 (HY000) | The member cluster is not accepting new sessions. Retry later. | Retry the pin later. | 
| 1429 (HY000) | The member cluster is unreachable | Fix the member cluster as described in [A member cluster is unreachable through the routing endpoint](databaseclustergroups-ts-stalls.md#databaseclustergroups-a-member-cluster-is-unreachable-through-the-router), and then pin again. | 
| 1049 or 1146 | Unknown database '<name>' or Table '<db>.<table>' doesn't exist in a pinned session | Use cluster names while the session is pinned. | 
| 63927 (HY000) | Aurora MySQL: Cannot write to <table> while data movement job '<job\_id>' is in progress | Retry the write. See [Moving data between member clusters](databaseclustergroups-data-movement.md). | 
| 1094 | The MySQL unknown thread error, returned for KILL | The session has already ended at the routing layer. If its locks remain, find the member cluster session by \_rds\_router\_connection\_id and run KILL on it (direct). See [A long-running statement or an idle session holds locks](databaseclustergroups-ts-slow-queries.md#databaseclustergroups-ts-slow-queries-long-running). | 
| 1179 | Returned when you clear a pin | End or prepare the XA transaction, and then clear the pin. | 
| 1399 | XAER\_RMFAIL: The command cannot be executed when global transaction is in the ACTIVE state, returned for XA COMMIT | Run XA END first. | 
| 1235 (42000) | Returned for an XA statement | Pin the session to the member cluster, or connect to its endpoint, and run the XA statements there. To end a prepared XA transaction after an unpin, pin to that member cluster again and run XA COMMIT or XA ROLLBACK. | 

------
#### [ Aurora PostgreSQL ]


| SQLSTATE | Error | What to do | 
| --- | --- | --- | 
| 25001 | this parameter can only be set at session level | Change the parameter outside explicit transactions, or use SET LOCAL search\_path. | 
| 25001 | A pin or unpin inside a transaction | The error aborts the transaction. Run ROLLBACK, and then pin or unpin. | 
| 22023 | the pin must name a database as 'member\_cluster/database' | Write the pin as '{{MEMBER\_CLUSTER\_ALIAS}}/{{CLUSTER\_DB}}'. | 
| 42704 | member cluster "<alias>" doesn't exist, on a pin | Use an alias that member\_cluster\_mappings lists. | 
| 42704 | unrecognized configuration parameter, for RESET of router\_cluster\_pin, for SHOW of it on a pinned session, or for a connection option that names it on a database that has a database-level mapping | Pin and unpin only with SET router\_cluster\_pin or SET SESSION router\_cluster\_pin. To confirm a pin, run SELECT aurora\_db\_instance\_identifier(); in the session. | 
| 0A000 | pinning a session is not supported through the extended query protocol | Send the pin or the unpin as a simple query. See [Session pinning](databaseclustergroups-sessions.md#databaseclustergroups-session-pinning). | 
| 22P02 | invalid input syntax for type integer: "Prepared statement cannot run in the current pin state." | Prepare the statement again after the pin or unpin. | 
| 0A000 | Prepared statement cannot run in the current pin state. | Prepare the statement again after the pin or unpin. | 
| HV014 | the member cluster is not accepting new sessions, with the hint Retry later. | Retry the pin later. Check the member cluster's load and max\_connections. | 
| HV00N | member cluster is currently unavailable: no healthy endpoint | The session stays open. Retry after the member cluster is available. See [A member cluster is unreachable through the routing endpoint](databaseclustergroups-ts-stalls.md#databaseclustergroups-a-member-cluster-is-unreachable-through-the-router). | 
| 57014 | Cannot write to '<table>' while data movement job '<job id>' is in progress, or Cannot read '<table>' ..., with the hint Retry once the data movement job has finished. | For what to do, see [A data movement job is stuck or failed](databaseclustergroups-ts-operations.md#databaseclustergroups-a-move-is-stuck-or-failed). | 
| 57014 | canceling statement due to user request | Someone cancelled the statement. Inside a transaction block, run ROLLBACK. | 
| 0A000 | pg\_cancel\_backend and pg\_terminate\_backend are not supported through the extended query protocol, or a timeout is not supported; call pg\_terminate\_backend(pid) | Send the call as a simple query, with the process ID only. See [A long-running statement or an idle session holds locks](databaseclustergroups-ts-slow-queries.md#databaseclustergroups-ts-slow-queries-long-running). | 
| 42501 | permission denied to cancel query, or permission denied to terminate process | Grant dbclustergroup\_connection\_admin to end other router users' sessions. | 
| 57P01 | terminating connection due to administrator command | Reconnect, and run the whole transaction again. | 
| 25P02 | The current transaction is aborted | Run ROLLBACK. Fix the first error, and then retry the whole transaction. | 
| 0A000 | SET and RESET are not supported in a transaction without a prior statement executed against a cluster; run them outside an explicit transaction | Run session settings outside explicit transactions. | 
| 0A000 | SHOW can only be used after a member cluster is bound for this transaction | Run a routed statement in the transaction first, or run SHOW outside the transaction. | 
| 0A000 | PREPARE TRANSACTION, COMMIT PREPARED, or ROLLBACK PREPARED in query routing mode | Run two-phase commit in a pinned session, which passes it to the member cluster. | 

------