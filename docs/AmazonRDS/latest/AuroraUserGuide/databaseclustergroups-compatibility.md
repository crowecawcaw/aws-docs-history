

# Statement compatibility

The SQL that you can run with a database cluster group for Aurora depends on how you connect:
+ **Aurora MySQL:** **A routed session at the routing endpoint.** The routing layer runs a statement when it can resolve the statement to one member cluster. Each statement and transaction runs on the member cluster that holds its data. To work with data on several member clusters, run a statement on each one and combine the results in your application.

  **Aurora PostgreSQL:** **A routed session at the routing endpoint.** The routing layer runs a statement on your tables when it can resolve the statement to one member cluster. Each statement and transaction runs on the member cluster that holds its data. To work with data on several member clusters, run a statement on each one and combine the results in your application.
+ **Aurora MySQL:** **A pinned session at the routing endpoint.** A session pin passes statements through to one member cluster, so anything that the member cluster accepts runs there, including DDL, administrative statements, and catalog reads. For more information, see [Session pinning](databaseclustergroups-sessions.md#databaseclustergroups-session-pinning).

  **Aurora PostgreSQL:** **A pinned session at the routing endpoint.** A session pin sends every statement to one member cluster without parsing it, so anything that the member cluster accepts runs there. Statements of the group, such as `CREATE SCALEOUT TABLE`, don't reach the routing layer in a pinned session. For more information, see [Session pinning](databaseclustergroups-sessions.md#databaseclustergroups-session-pinning).
+ **A direct connection to a member cluster.** A direct connection carries the full SQL surface of a standalone Aurora DB cluster, with cluster names.

**Aurora PostgreSQL:** A session on a database with a database-level mapping is relayed to the member cluster of that database. The routing layer doesn't parse its statements, so the session runs the full SQL surface of that member cluster.

For when to use each connection, see [Connecting to the routing endpoint](databaseclustergroups-connecting.md). For the statements that belong to the group itself, such as data mapping writes and `CREATE SCALEOUT TABLE`, see [Scaleout SQL reference](databaseclustergroups-sql-reference.md).

## Reading the tables
<a name="databaseclustergroups-compatibility-reading"></a>

The tables in this topic use the following grades.

Supported  
Runs in that kind of connection.

Conditional  
Runs with the restrictions in the notes.

Answered by the routing layer  
The routing layer replies from its own state, and no member cluster sees the statement. See [Statements the routing layer answers itself](databaseclustergroups-router-answers.md).

Not supported in query routing  
Runs on a direct connection or in a pinned session. In a routed session, the routing layer refuses it and runs nothing.

Not supported  
Doesn't run in that kind of connection.

Not applicable  
The combination doesn't arise.

Varies by statement  
The grade differs for each statement in the group.

**Aurora MySQL:** When the routing layer can't resolve a statement to exactly one member cluster, it refuses the statement and returns no partial result. Aurora MySQL returns error 1235 (SQLSTATE 42000). One code covers several causes, so handle the code, not the message text. A statement that the routing layer can't parse returns error 1064 instead. To decode an error, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

**Aurora PostgreSQL:** When the routing layer can't resolve a statement on your tables to exactly one member cluster, it refuses the statement and returns no partial result. The refusal is SQLSTATE `0A000`, for example `no member cluster could be resolved for this query`. One code covers several causes, so handle the code, not the message text. A statement that the routing layer can't parse returns `42601`, `syntax error`, and no part of it runs. To decode an error, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

## Statement support matrix
<a name="databaseclustergroups-compatibility-matrix"></a>

**Aurora MySQL:** DDL runs only on a direct connection or in a pinned session.

**Aurora PostgreSQL:** Ordinary DDL runs only on a direct connection or in a pinned session. For the error that query routing returns, see [Writing keyed statements](databaseclustergroups-queries.md#databaseclustergroups-queries-keyed-statements).

**Aurora MySQL:** Aurora MySQL grades each statement by the following access patterns. Direct cluster and cluster pin mean a connection to a member cluster endpoint or a session pinned to one member cluster. Database distribution and table distribution mean query routing, where the routing layer resolves the member cluster from the database name or the table name. Multi cluster means a statement whose objects resolve to more than one member cluster.

**Aurora PostgreSQL:** The following table grades each statement group by access pattern. Direct cluster and cluster pin mean a connection to a member cluster endpoint, a session pinned to one member cluster, or a session on a database with a database-level mapping. Schema distribution and table distribution mean query routing. In query routing, the routing layer resolves the member cluster from the schema name, the table name, or the routing key of a scaleout table. A statement whose objects resolve to more than one member cluster is Not supported in query routing.

**Aurora MySQL:** To reach one member cluster with the full surface, pin the session. Query routing resolves a routing key from equality and `IN` predicates only. In the Multi cluster pattern, every statement is Not supported in query routing. In the following table, the statement groups follow the chapters of the MySQL reference manual.

------
#### [ Aurora MySQL ]


| Statements | Direct cluster and cluster pin | Database distribution | Table distribution | 
| --- | --- | --- | --- | 
| Data types: numeric, date and time, string, spatial, and JSON. Built-in functions and operators. | Supported | Supported | Supported | 
| Queries: SELECT, TABLE, VALUES, subqueries, common table expressions (WITH), parenthesized query expressions, and UNION, INTERSECT, and EXCEPT | Supported | Supported | Supported | 
| Data changes: INSERT, UPDATE, DELETE, and REPLACE | Supported | Supported | Supported | 
| CALL of a stored procedure | Supported | Supported | Not supported in query routing | 
| Loads: LOAD DATA, LOAD XML, and LOAD DATA FROM S3, into a table with a database-level or table-level mapping | Supported | Supported | Supported | 
| Transactions: START TRANSACTION, COMMIT, ROLLBACK, SAVEPOINT, ROLLBACK TO SAVEPOINT, RELEASE SAVEPOINT, SET TRANSACTION, LOCK TABLES, and UNLOCK TABLES | Supported | Supported | Supported | 
| Prepared statements: PREPARE, EXECUTE, and DEALLOCATE PREPARE | Supported | Supported | Supported | 
| Utility and administration: table maintenance statements, SET, DESCRIBE, EXPLAIN, and USE | Supported | Supported | Supported | 
| SHOW | Supported | Varies by statement | Varies by statement | 
| HELP and FLUSH | Supported | Not supported in query routing | Not supported in query routing | 
| information\_schema, AUTO\_INCREMENT, check constraints, generated columns, and foreign keys within one member cluster | Supported | Supported | Supported | 
| performance\_schema, mysql, and sys | Supported | Not routed under their own names. Routable like any other database through a data mapping with a different router database name | Not routed under their own names. Routable like any other database through a data mapping with a different router database name | 
| Data definition: CREATE, ALTER, and DROP of databases, tables, indexes, views, triggers, events, procedures, functions, tablespaces, logfile groups, servers, and spatial reference systems; RENAME TABLE; and TRUNCATE TABLE | Supported | Not supported in query routing | Not supported in query routing | 
| DO, HANDLER, and XA transactions | Supported | Not supported in query routing | Not supported in query routing | 
| Compound statements: BEGIN ... END, statement labels, DECLARE, variables in stored programs, flow control, cursors, and condition handling | Supported | Not supported in query routing | Not supported in query routing | 
| Component, plugin, and loadable function statements. Only the cluster's primary user can run CREATE FUNCTION ... SONAME. | Supported | Not supported in query routing | Not supported in query routing | 
| Account management for member cluster users | Supported | Not applicable | Not applicable | 
| Other administrative statements | Varies by statement | Varies by statement | Varies by statement | 
| IMPORT TABLE, LOCK INSTANCE FOR BACKUP, resource group management, and CLONE | Not applicable | Not applicable | Not applicable | 

------
#### [ Aurora PostgreSQL ]


| Statements | Direct cluster and cluster pin | Schema distribution | Table distribution | 
| --- | --- | --- | --- | 
| Data types, built-in functions, and operators | Supported | Conditional | Conditional | 
| Queries: SELECT, TABLE, VALUES, subqueries, common table expressions (WITH), and UNION, INTERSECT, and EXCEPT | Supported | Supported | Conditional | 
| Data changes: INSERT, UPDATE, and DELETE | Supported | Supported | Conditional | 
| MERGE | Supported | Conditional | Conditional | 
| CALL of a procedure | Supported | Not supported in query routing | Not supported in query routing | 
| COPY ... FROM STDIN and COPY ... TO STDOUT | Supported | Conditional | Conditional | 
| Transactions: BEGIN, START TRANSACTION, COMMIT, ROLLBACK, SAVEPOINT, ROLLBACK TO SAVEPOINT, RELEASE SAVEPOINT, and LOCK | Supported | Supported | Conditional | 
| Two-phase commit: PREPARE TRANSACTION, COMMIT PREPARED, and ROLLBACK PREPARED | Supported | Not supported in query routing | Not supported in query routing | 
| Prepared statements: PREPARE, EXECUTE, DEALLOCATE, and the extended query protocol | Supported | Supported | Conditional | 
| Cursors: DECLARE ... CURSOR without WITH HOLD, FETCH, MOVE, and CLOSE | Supported | Supported | Conditional | 
| Utility: VACUUM and ANALYZE with a table name, SET, RESET, and EXPLAIN | Supported | Supported | Conditional | 
| SHOW | Supported | Varies by statement | Varies by statement | 
| LISTEN, UNLISTEN, and NOTIFY | Supported | Not supported in query routing | Not supported in query routing | 
| pg\_catalog and information\_schema reads | Supported | Conditional | Conditional | 
| Cluster-wide statistics views, such as pg\_stat\_activity and pg\_stat\_user\_tables | Supported | Not supported in query routing | Not supported in query routing | 
| Data definition: CREATE, ALTER, and DROP of schemas, tables, indexes, views, sequences, and functions; COMMENT; and REINDEX | Supported | Not supported in query routing | Not supported in query routing | 
| DO blocks and DECLARE ... WITH HOLD | Supported | Not supported in query routing | Not supported in query routing | 
| CREATE EXTENSION and DROP EXTENSION | Supported | Not supported in query routing | Not supported in query routing | 
| Account management for member cluster users | Supported | Not applicable | Not applicable | 
| Other administrative statements, such as ALTER SYSTEM | Varies by statement | Varies by statement. ALTER SYSTEM isn't supported in query routing. | Varies by statement. ALTER SYSTEM isn't supported in query routing. | 

------

**Aurora MySQL:** Under a database-level mapping, the routing layer sends `CALL` to the member cluster of the procedure's database. `LOCK TABLES` runs when every table that it names is on one member cluster and none is a scaleout table. You can't update a routing key column, and the routing layer refuses a statement that would move a row to another member cluster.

**Aurora PostgreSQL:** On a scaleout table, a query or data change runs when its routing key resolves to one member cluster. An `INSERT` into a scaleout table takes a `VALUES` list that includes the routing key column. `MERGE` runs over tables on one member cluster, and the routing layer refuses it on a scaleout table. `VACUUM` and `ANALYZE` without a table name resolve to no member cluster, and the routing layer refuses them. The routing layer also refuses `VACUUM` and `ANALYZE` of a scaleout table. Run them on each member cluster directly. `LOCK` on a scaleout table is refused. `EXPLAIN` runs for a statement that resolves to one member cluster. For `COPY`, see [Loading data into member clusters](databaseclustergroups-loading-data.md).

**Aurora MySQL:** You manage router users at the routing endpoint with `CREATE USER`, `ALTER USER`, `DROP USER`, `RENAME USER`, `SET PASSWORD`, `GRANT`, and `REVOKE` (see [Router users and routing layer privileges](databaseclustergroups-router-users.md)). Each of these statements commits on its own, so the routing layer refuses it with error 1179 inside an open transaction. Commit or roll back first. A bulk load into a scaleout table doesn't run through the routing layer (see [Loading data into member clusters](databaseclustergroups-loading-data.md)).

**Aurora PostgreSQL:** You manage router users at the routing endpoint with `CREATE ROLE`, `ALTER ROLE`, `DROP ROLE`, `GRANT`, and `REVOKE` of the group's privileges (see [Router users and routing layer privileges](databaseclustergroups-router-users.md)). The routing layer refuses some forms of these statements, for example a password given as a hash other than a SCRAM-SHA-256 verifier, `ALTER ROLE ... SET`, and `GRANT` or `REVOKE` on database objects, each with SQLSTATE `0A000`. For more information about the statements that the routing layer refuses, see [Creating a router user](databaseclustergroups-router-users.md#databaseclustergroups-router-users-create). Run object grants on each member cluster directly.

**Aurora MySQL:** In query routing, the routing layer supports the following `SHOW` statements: `SHOW CHARACTER SET`, `SHOW COLLATION`, `SHOW COLUMNS`, `SHOW CREATE DATABASE`, `SHOW CREATE TABLE`, `SHOW CREATE USER`, `SHOW DATABASES`, `SHOW ERRORS`, `SHOW GRANTS`, `SHOW INDEX`, `SHOW PRIVILEGES`, `SHOW TABLE STATUS`, `SHOW TABLES`, `SHOW VARIABLES`, `SHOW WARNINGS`, `SHOW SCALEOUT TABLES`, and `SHOW SCALEOUT ROUTING FUNCTIONS`. `SHOW STATUS` returns no rows. Other `SHOW` statements return an error; to run them, pin the session to a member cluster.

**Aurora PostgreSQL:** In query routing, the routing layer answers `SHOW` itself outside a transaction, and inside a transaction before the first statement reaches a member cluster. For a parameter that it tracks, it answers from the transaction's change, the session value, or the default. For a parameter that it doesn't track, such as `work_mem`, `SHOW` fails there unless the session set the parameter. The error is `0A000`, `SHOW can only be used after a member cluster is bound for this transaction`. After a member cluster is bound to the transaction, the member cluster answers `SHOW`. The exceptions are `SHOW search_path`, `server_version`, `server_version_num`, and `server_encoding`, which the routing layer answers.

**Aurora MySQL:** Text-protocol and binary-protocol prepared statements are supported on tables with database-level and table-level mappings. In a session that isn't pinned, the routing layer refuses the following binary-protocol commands with error 1235: server-side cursors (`COM_STMT_FETCH`), long data (`COM_STMT_SEND_LONG_DATA`), and a reset (`COM_STMT_RESET`) of a statement that the routing layer forwarded to a member cluster. Some drivers send a reset before every execute, so use a driver setting that doesn't, or pin the session. These commands work in a pinned session.

## Statements by mapping type
<a name="databaseclustergroups-compatibility-mapping-types"></a>

In a routed session, the kind of data mapping decides which statements resolve to one member cluster:
+ **Aurora MySQL:** **Database-level mappings (Aurora MySQL).** Every object in the database is on one member cluster. A statement that stays inside objects on one member cluster runs as it does on that member cluster, including joins, subqueries, common table expressions, data changes, transactions, savepoints, session variables, and `EXPLAIN`.

  **Aurora PostgreSQL:** **Database-level mappings.** The session is relayed to the database's member cluster and runs as it does on that member cluster.
+ **Aurora PostgreSQL:** **Schema-level mappings.** Every object in the schema is on one member cluster. A statement that stays inside objects on one member cluster runs there, including joins, subqueries, common table expressions, data changes, transactions, and savepoints.
+ **Table-level mappings.** The data mappings place each table on its own, and a statement runs when every table that it names is on one member cluster.
+ **Aurora MySQL:** **Scaleout tables.** Every statement on a scaleout table carries its routing key as an equality or `IN` predicate with literal values that resolve to one member cluster. Under a `COLUMN` routing function, a range comparison or `BETWEEN` also resolves when one `VALUES IN RANGE` collocation holds the whole range. The key must be an integer, `DATE`, `DATETIME`, or `TIMESTAMP` column. Any other range, `LIKE`, a null test, or a function or arithmetic on the key column doesn't resolve one. You can't update a routing key column, so insert the row under the new key and delete the old row. For the routing functions, see [Routing functions](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-function-availability). For the data types that a routing key can use, see [Engine settings for the routing key](databaseclustergroups-routing-key.md#databaseclustergroups-routing-key-engines).

  **Aurora PostgreSQL:** **Scaleout tables.** Every statement on a scaleout table carries its routing key as an equality or `IN` predicate with literal values or bind parameters that resolve to one member cluster. Under a `COLUMN` routing function, a range predicate also resolves when one collocation's range holds the whole predicate. The key of a `COLUMN` routing function is an `integer`, `bigint`, `smallint`, `varchar({{n}})`, or `char({{n}})` column, and range collocations take integer keys only. The routing layer evaluates a single cast of a literal key, such as `2::int`, but not arithmetic or a function on the key column.

**Aurora MySQL:** The routing layer refuses an `INSERT ... SELECT` and an `INSERT ... SET` into a scaleout table with error 1235. Insert with `VALUES`, and include the routing key column in every row.

**Aurora PostgreSQL:** The routing layer refuses an `INSERT ... SELECT` and an `INSERT` that leaves out the routing key column of a scaleout table, with SQLSTATE `0A000`. Insert with `VALUES`, and include the routing key column in every row. A data change in a `WITH` query makes the whole statement a write, so it runs on the writer of one member cluster.

**Aurora MySQL:** Each member cluster generates `AUTO_INCREMENT` and sequence values on its own, so a value can repeat between member clusters. Generate keys in your application, for example as UUIDs. The member cluster enforces every data privilege, so the grants of the member cluster user with the same name decide what a routed session can read and write (see [Router users and routing layer privileges](databaseclustergroups-router-users.md)).

**Aurora PostgreSQL:** Each member cluster generates identity and `serial` values from its own sequences, so a value can repeat between member clusters. Generate keys that are unique by construction, for example as UUIDs. In a routed statement that names no table, the routing layer refuses a call of `nextval`, `currval`, or `setval` that names a sequence. For example, `SELECT nextval('orders_id_seq');` fails with SQLSTATE `0A000`, `calling nextval() with the object argument 'orders_id_seq' is not supported`. Call these functions on a direct connection or in a pinned session. A column default that calls `nextval` runs on the member cluster. The member cluster enforces every data privilege, so the grants of the member cluster user with the same name decide what a routed session can read and write.

## Joins and statements across member clusters
<a name="databaseclustergroups-compatibility-joins"></a>

In a routed session, a join, `UNION`, or subquery runs when every object in it resolves to one member cluster. The following combinations resolve.

------
#### [ Aurora MySQL ]


| Combination | Result | 
| --- | --- | 
| Databases with database-level mappings, and tables with table-level mappings, all on the same member cluster | Runs on that member cluster | 
| Scaleout tables whose keys in the statement resolve to one member cluster | Runs on that member cluster | 
| A key in WHERE for one scaleout table, carried to the others by ON equalities on the key column, also through LEFT JOIN on the preserved side and through several joins | Resolves for every table that it reaches | 
| A self-join over one scaleout table on the key, or a WITH RECURSIVE query with the key in the anchor member | Runs on that member cluster | 

------
#### [ Aurora PostgreSQL ]


| Combination | Result | 
| --- | --- | 
| Schemas with schema-level mappings, and tables with table-level mappings, all on the same member cluster | Runs on that member cluster | 
| Scaleout tables whose keys in the statement resolve to one member cluster | Runs on that member cluster | 

------

**Aurora MySQL:** A statement that reads or writes objects on different member clusters returns error 1235 on Aurora MySQL. Combine the results in your application, or keep the rows in one collocation. A join between a scaleout table and a table with a database-level or table-level mapping doesn't route, so split the statement. In a transaction, the routing layer refuses a statement that resolves to a second member cluster, and the transaction stays open. To keep joins inside one collocation, see [Designing schemas and queries for one member cluster](databaseclustergroups-schema-design.md). For transactions and retries, see [Running queries and transactions through the routing layer](databaseclustergroups-queries.md).

**Aurora PostgreSQL:** A statement that reads or writes objects on different member clusters fails with SQLSTATE `0A000`, `Statements across member clusters are not supported. Ensure the statement targets a single member cluster.` Combine the results in your application, or keep the rows in one collocation. A statement that references both a scaleout table and a table placed by a data mapping fails with `0A000`, with a message that a statement can't reference both scaleout tables and tables placed by data mappings. Split the statement. In a transaction, a statement that resolves to a second member cluster fails with `0A000`, `transactions across member clusters are not supported`, and the transaction aborts. To keep joins inside one collocation, see [Designing schemas and queries for one member cluster](databaseclustergroups-schema-design.md). For transactions and retries, see [Running queries and transactions through the routing layer](databaseclustergroups-queries.md).

Where a statement needs data from several member clusters, Aurora DSQL is a complementary option for distributed queries and transactions.

## Catalog reads at the routing endpoint
<a name="databaseclustergroups-compatibility-catalog"></a>

**Aurora MySQL:** A pinned session or a direct connection reads the full catalog of one member cluster, with cluster names. At the routing endpoint, the routing layer answers `information_schema` reads, `SHOW DATABASES`, and `SHOW FULL TABLES` with the router names from the data mappings. A scaleout table appears in `information_schema` with the values of one of its member tables, so its `TABLE_ROWS` and sizes aren't totals. To read its definition, run `SHOW CREATE SCALEOUT TABLE`, or introspect it over a pinned session. For the catalog reads that the routing layer answers, see [SHOW, KILL, session functions, and catalog reads](databaseclustergroups-router-answers.md#databaseclustergroups-sysviews-catalog).

**Aurora PostgreSQL:** A pinned session or a direct connection reads the full catalog of one member cluster, with cluster names. At the routing endpoint, the routing layer answers each catalog relation by its own rule. It reads relations that have the same rows on every member cluster, such as `pg_settings`, from one member cluster. It builds `pg_roles` and `pg_database` itself. It reads schema-scoped and table-scoped relations, such as `pg_class`, `pg_namespace`, and the `information_schema` views, from the member clusters that hold the named objects, with the router names from the data mappings.

**Aurora PostgreSQL:** Outside a transaction block, the routing layer runs a catalog read on each member cluster that holds its rows. Each member cluster runs the whole read, joins included, on its own catalog. So a join or a subquery matches only rows on the same member cluster. The routing layer then combines the rows, and sorts, removes duplicates, or limits them as the read asks. The routing layer can't combine every catalog read. It refuses some with SQLSTATE `0A000`. Examples are the reads behind Prisma `db pull` and TypeORM `getTables`. For the messages, see [Routing and data mapping errors](databaseclustergroups-errors-routing.md).

**Aurora PostgreSQL:** Inside a transaction block, a catalog read across member clusters can fail. The error is SQLSTATE `0A000`, `querying across member clusters inside a transaction is not supported`. Run such reads outside a transaction block, in a pinned session, on a direct connection, or in a database with a database-level mapping. A pinned session or a direct connection reads one member cluster's catalog, so run each read on every member cluster that it spans.

**Aurora PostgreSQL:** For a scaleout table, the routing layer answers catalog reads from one member table. It assumes that every member table has the same definition. A column that you changed only on another member table doesn't show. To read the definition of a scaleout table, call [aurora\_get\_scaleout\_tabledef](databaseclustergroups-sql-show-create-scaleout-table.md). The routing layer reads each collation in `pg_collation` that isn't built in from the member cluster that holds its schema. It lists the built-in collations from one member cluster.

The routing layer answers `SELECT 1` without a member cluster, so it checks only that the routing endpoint answers. To test routing, query a mapped table by its router name.

## Protocol features
<a name="databaseclustergroups-compatibility-protocol"></a>

**Aurora MySQL:** Applications connect to the routing endpoint with standard MySQL drivers, as they connect to an Aurora DB cluster endpoint. The following table describes protocol features.

**Aurora PostgreSQL:** Applications connect to the routing endpoint with the standard drivers for Aurora PostgreSQL, as they connect to an Aurora DB cluster endpoint. The following table describes protocol features.

------
#### [ Aurora MySQL ]


| Feature | Aurora MySQL | 
| --- | --- | 
| Prepared statements on a scaleout table | Server-side prepared statements run on scaleout tables; the routing layer resolves the member cluster at each execute. A text PREPARE from before the pin keeps working when its tables are on the pinned member cluster and none is a scaleout table. Any other text PREPARE from before the pin returns error 4163 when you run it. Its message is User-level lock name 'Prepared statement cannot run in the current pin state. ' should not exceed 64 characters., where the lock name is the message padded with spaces to 65 characters. A binary-protocol prepared statement from before the pin returns error 1235 (Prepared statement cannot run in the current pin state.). Prepare either kind again after the pin. | 
| Prepared statements on a system table | Send each read of a dbclustergroup\_sys table as plain text. The routing layer refuses a text PREPARE and a binary-protocol prepare of the read with error 1235, This statement type is not supported. | 
| Several statements in one request | Run when the client enables CLIENT\_MULTI\_STATEMENTS (for example allowMultiQueries=true), up to 256 statements in one request. A request with more statements returns error 1235. Without the option, a request with several statements returns error 1064. | 
| Character set | Declare utf8mb4 in the connection handshake. | 
| Protocol compression | Turn off compression in the client. | 
| Connection reset (COM\_RESET\_CONNECTION) | Keeps the connection ID and clears user variables, routing layer variables, and the session pin, then ends its member cluster sessions. The connection's next statement opens new member cluster sessions. | 
| Changing the user on an open connection (COM\_CHANGE\_USER) | Signs in again as another router user. | 
| Query attributes | Not supported. The routing endpoint doesn't advertise query attributes, so drivers send queries without them. | 
| Server-side cursors (COM\_STMT\_FETCH) and long data (COM\_STMT\_SEND\_LONG\_DATA) | In a session that isn't pinned, both return error 1235. Both work in a pinned session. | 

------
#### [ Aurora PostgreSQL ]


| Feature | Aurora PostgreSQL | 
| --- | --- | 
| Extended query protocol | Supported. Drivers that use it by default, such as pgJDBC, work through the routing endpoint. The routing layer refuses a write to a dbclustergroup\_sys table that follows another statement in the same extended query protocol cycle | 
| Prepared statements on a system table | Reads and writes of the dbclustergroup\_sys tables work with bound values, through the extended query protocol and with PREPARE and EXECUTE | 
| Several statements in one simple query | Up to 256 statements, which run in one implicit transaction. A simple query with more statements fails with 54000 | 
| Client encoding | UTF8 only. Any other client\_encoding fails with 22023 | 
| Connection reset (DISCARD ALL) | Outside a transaction block, DISCARD ALL sent alone with the simple query protocol runs on every retained member cluster session and resets the routing layer state of the session. Sent another way in a session that isn't pinned, it fails with 0A000. Inside a transaction block, it fails with 25001. In a pinned session, DISCARD ALL sent alone with the simple query protocol outside a transaction block runs on the pinned member cluster and then ends the pin. Sent another way in a pinned session, it goes to the pinned member cluster, and the pin stays | 
| Changing the role (SET ROLE and SET SESSION AUTHORIZATION) | SET ROLE works for a role granted to the member cluster user on each member cluster that the session uses. SET SESSION AUTHORIZATION works only to your own user. For a SET ROLE or SET SESSION AUTHORIZATION to any other role, the routing layer returns SET. Every later routed statement then fails until you run DISCARD ALL or reconnect. For a role that no member cluster has, the error is SQLSTATE 22023, with a message that starts with session context application failed. For a role that isn't granted to the member cluster user, or a user other than your own, the error is SQLSTATE 42501. In a pinned session, either statement fails with 42501. The routing layer refuses role as a startup parameter, and set\_config of role or session\_authorization | 
| Cancel and terminate (pg\_cancel\_backend and pg\_terminate\_backend) | Work only through the simple query protocol, with a literal process ID. Through the extended query protocol, they fail with 0A000 | 
| COPY sub-protocol | COPY FROM STDIN and COPY TO STDOUT work for a table on one member cluster. The routing layer refuses them on a whole scaleout table with 0A000, This statement type cannot be routed | 
| Server-side cursors | DECLARE ... CURSOR routes its query like a SELECT, and FETCH goes to the same member cluster. DECLARE ... WITH HOLD fails with 0A000 | 
| Session pin and unpin | Send SET router\_cluster\_pin with the simple query protocol. Through the extended query protocol, it fails with 0A000 | 

------

**Aurora MySQL:** For character sets and collations, see [Character sets and collations](databaseclustergroups-character-sets.md). For the driver and pool settings that go with these features, see [Driver and ORM settings](databaseclustergroups-connection-management.md#databaseclustergroups-bp-configuring-drivers) and [Managing connections](databaseclustergroups-connection-management.md).

**Aurora PostgreSQL:** For the client encoding, see [Character sets and collations](databaseclustergroups-character-sets.md). For the driver and pool settings that go with these features, see [Drivers, ORMs, and tools](databaseclustergroups-drivers-orms.md) and [Managing connections](databaseclustergroups-connection-management.md).