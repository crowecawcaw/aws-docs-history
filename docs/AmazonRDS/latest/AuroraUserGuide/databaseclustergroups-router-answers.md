

# Statements the routing layer answers itself

The routing layer of a database cluster group for Aurora sends each routed statement to the one member cluster that holds its data. The routing layer answers some statements from its own state, and they never reach a member cluster. These include some table-less `SELECT` statements, the session settings that it holds, and reads of the group's system tables. A successful answer to one of these shows that the routing endpoint is reachable, not that a member cluster is.

In a session pinned to a member cluster, and on Aurora PostgreSQL in passthrough mode, these statements go to that member cluster instead. On Aurora PostgreSQL, some of them, such as `SELECT dbclustergroup_trace_id()`, then fail there. For more information, see [Session pinning](databaseclustergroups-sessions.md#databaseclustergroups-session-pinning).

## Summary
<a name="databaseclustergroups-sysviews-router-answers"></a>

The following table summarizes what answers common statements in an unpinned session at the routing endpoint.

------
#### [ Aurora MySQL ]


| Statement | Answered by | Notes | 
| --- | --- | --- | 
| SELECT VERSION() | Routing layer | The MySQL version part of the group's minimum engine version, not each member cluster's | 
| SELECT 1, SELECT DATABASE(), and a fixed set of functions | Routing layer | See [Table-less SELECT statements](#databaseclustergroups-sysviews-fromless-select) | 
| SELECT LAST\_INSERT\_ID(), ROW\_COUNT(), FOUND\_ROWS() | Member cluster | Routed to the member cluster that served the statement they report on | 
| SET of a session variable | Routing layer | Buffered and replayed on each member session. See [Supported system variables and session parameters](databaseclustergroups-system-variables.md) | 
| SHOW VARIABLES, SELECT @@{{variable}} | Routing layer | Answered from the session state that the routing layer tracks | 
| SHOW DATABASES, SHOW FULL TABLES | Routing layer | The router names from the data mappings, plus the system schemas dbclustergroup\_sys and dbclustergroup\_data\_movement | 
| Metadata SHOW statements, such as SHOW COLUMNS and SHOW CREATE TABLE | Routing layer | Only objects that have a data mapping. See [SHOW, KILL, session functions, and catalog reads](#databaseclustergroups-sysviews-catalog) | 
| information\_schema reads | Routing layer | A scaleout table appears under its own name, with the values of one member table. See [SHOW, KILL, session functions, and catalog reads](#databaseclustergroups-sysviews-catalog) | 
| SHOW WARNINGS, SHOW ERRORS | Member cluster | From the member cluster that ran the previous statement. Send each one immediately after the statement that it reports on | 
| SHOW COLLATION, SHOW CHARACTER SET | Routing layer | Not the definitive list of what the routing layer accepts. See [Character sets and collations](databaseclustergroups-character-sets.md) | 
| SHOW GRANTS | Routing layer | Router users and privileges for database cluster groups for Aurora | 
| Reads of dbclustergroup\_sys and dbclustergroup\_data\_movement, SHOW SCALEOUT statements | Routing layer | See [System tables for database cluster groups for Aurora](databaseclustergroups-system-views.md) | 
| SHOW PROCESSLIST, SHOW FULL PROCESSLIST | Refused | Error 1235. Query [router\_processlist](databaseclustergroups-sysviews-router-processlist.md) instead | 
| KILL QUERY, KILL CONNECTION | Routing layer | Sessions at the routing endpoint, from any connection to the routing endpoint | 
| SHOW STATUS, SHOW GLOBAL STATUS | Routing layer | The column names with no rows. See [Status variables and statistics views](databaseclustergroups-status-variables.md) | 
| SHOW ENGINE INNODB STATUS | Not answered | An error in a session that isn't pinned. Pin the session or connect to the member cluster. See [Status variables and statistics views](databaseclustergroups-status-variables.md) | 

------
#### [ Aurora PostgreSQL ]


| Statement | Answered by | Notes | 
| --- | --- | --- | 
| SELECT version() | Routing layer | A fixed version 19.0 string, not each member cluster's version. See [Supported system variables and session parameters](databaseclustergroups-system-variables.md) | 
| SELECT 1, SELECT now(), SELECT dbclustergroup\_trace\_id(), and a fixed set of functions | Routing layer | See [Table-less SELECT statements](#databaseclustergroups-sysviews-fromless-select) | 
| SET of a session parameter | Routing layer | Stored and replayed on each member session. See [Supported system variables and session parameters](databaseclustergroups-system-variables.md) | 
| SHOW | Routing layer, or the bound member cluster | Outside a transaction, answered for the parameters that the routing layer tracks. SHOW of another parameter fails with SQLSTATE 0A000. Inside a transaction, see [SHOW, KILL, session functions, and catalog reads](#databaseclustergroups-sysviews-catalog) | 
| pg\_roles, pg\_user, and pg\_database | Routing layer | See [SHOW, KILL, session functions, and catalog reads](#databaseclustergroups-sysviews-catalog) | 
| pg\_settings, pg\_extension, and other catalogs that the routing layer reads from one member cluster, limited to rows that are the same on every member cluster | One member cluster | See [SHOW, KILL, session functions, and catalog reads](#databaseclustergroups-sysviews-catalog) | 
| pg\_class, pg\_namespace, pg\_tables, and information\_schema reads | The member clusters that hold the named objects | Objects appear by their router names. See [SHOW, KILL, session functions, and catalog reads](#databaseclustergroups-sysviews-catalog) | 
| Reads of dbclustergroup\_sys and dbclustergroup\_data\_movement, and the scaleout listing functions | Routing layer | See [System tables for database cluster groups for Aurora](databaseclustergroups-system-views.md) and [SHOW SCALEOUT TABLES and aurora\_scaleout\_tables](databaseclustergroups-sql-show-scaleout.md) | 
| pg\_stat\_activity and the other cluster-wide statistics views | Refused | SQLSTATE 0A000. Query [router\_stat\_activity](databaseclustergroups-sysviews-router-processlist.md) instead. See [Status variables and statistics views](databaseclustergroups-status-variables.md) | 
| pg\_cancel\_backend, pg\_terminate\_backend | Routing layer | Sessions at the routing endpoint, from any connection to the routing endpoint, with the simple query protocol | 
| LISTEN, UNLISTEN, NOTIFY | Refused | Use a pinned session or a direct connection to the member cluster | 

------

## Table-less SELECT statements
<a name="databaseclustergroups-sysviews-fromless-select"></a>

**Aurora MySQL:** A table-less `SELECT` names no table, such as the health check that a connection pool or driver sends, or a read of a function or a variable. The routing layer answers a fixed set of these statements, such as health checks and the functions that the following table lists. It refuses the others. On Aurora MySQL, the version that the routing layer returns is the MySQL version part of the group's minimum engine version, not each member cluster's. Read each member cluster's `EngineVersion` from `describe-db-clusters`, or run `SELECT VERSION()` in a session pinned to that member cluster, or in a `SELECT` on one of its tables that has rows.

**Aurora PostgreSQL:** A table-less `SELECT` names no table, such as the health check that a connection pool or driver sends, or a read of a function or a setting. The version that it returns is fixed, not each member cluster's. Read each member cluster's `EngineVersion` from `describe-db-clusters`.

The following table shows how the routing layer answers a `SELECT` with no table.

------
#### [ Aurora MySQL ]


| Statement | At the routing endpoint | 
| --- | --- | 
| SELECT 1 | Answered by the routing layer. It reaches no member cluster, so it doesn't test routing | 
| SELECT VERSION() | The MySQL version part of the group's minimum engine version, not each member cluster's | 
| SELECT DATABASE(), SCHEMA() | The router database name that the session named, not the cluster database name | 
| NOW(), CURRENT\_TIMESTAMP(), LOCALTIME(), LOCALTIMESTAMP(), CURDATE(), CURRENT\_DATE(), CURTIME(), CURRENT\_TIME(), UTC\_TIMESTAMP(), UTC\_DATE(), UTC\_TIME(), CONVERT\_TZ(), USER(), SESSION\_USER(), SYSTEM\_USER(), CURRENT\_USER(), CONNECTION\_ID(), DBCLUSTERGROUP\_TRACE\_ID(), UUID(), HEX(), UNHEX(), UUID\_TO\_BIN(), BIN\_TO\_UUID(), MOD(), CONCAT(), CONCAT\_WS(), CAST(), CONVERT() USING | Evaluated by the routing layer. CONNECTION\_ID() returns the session's global connection ID, the ID in router\_processlist. CONVERT() USING takes utf8mb4 only | 
| SELECT LAST\_INSERT\_ID(), ROW\_COUNT(), FOUND\_ROWS() | Routed to the member cluster that served the statement they report on | 
| SELECT @@{{variable}} | The session value that the routing layer tracks. See [Supported system variables and session parameters](databaseclustergroups-system-variables.md) | 
| Literals or arithmetic only, such as SELECT 1\+1 or SELECT 'x', DO, and a function outside the set that the routing layer evaluates, such as SLEEP(), with no table | Refused with error [1235](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) (SQLSTATE 42000), No member cluster could be resolved for this query. Compute the value in your application and pass it as a literal. For a pool health check, use SELECT 1 | 

------
#### [ Aurora PostgreSQL ]


| Statement | At the routing endpoint | 
| --- | --- | 
| SELECT 1 | Answered by the routing layer. It reaches no member cluster, so it doesn't test routing | 
| SELECT version() | PostgreSQL 19.0 on x86\_64-pc-linux-gnu, compiled by x86\_64-pc-linux-gnu-gcc (GCC) 13.4.0, 64-bit, not each member cluster's version | 
| current\_setting('server\_version'), current\_setting('server\_version\_num'), current\_setting('server\_encoding') | Answered by the routing layer with its fixed values. See [Supported system variables and session parameters](databaseclustergroups-system-variables.md) | 
| SELECT dbclustergroup\_trace\_id() | The tracing identifier of the session's previous request, or NULL for the first statement of a session. In a pinned session or in passthrough mode, the member cluster gets the call and fails. See [Tracing a session or statement across the group](databaseclustergroups-trace-session.md) | 
| SELECT aurora\_scaleout\_tables() and the other scaleout listing functions | Answered by the routing layer. See [SHOW SCALEOUT TABLES and aurora\_scaleout\_tables](databaseclustergroups-sql-show-scaleout.md) | 
| An integer literal, or arithmetic on integer literals, such as SELECT 1 or SELECT 1 \+ 1 | Answered by the routing layer, with the result that Aurora PostgreSQL returns. For a pool health check, use SELECT 1 | 
| Time functions: now(), current\_timestamp, transaction\_timestamp(), statement\_timestamp(), clock\_timestamp(), timeofday(), localtimestamp, current\_date, current\_time, localtime | Answered by the routing layer as a bare select item | 
| Session and database functions: current\_database(), current\_catalog, current\_schema(), current\_user, session\_user, user, pg\_backend\_pid(), pg\_is\_in\_recovery() | Answered by the routing layer as a bare select item | 
| Other functions: gen\_random\_uuid(), uuid\_generate\_v4(), concat(), concat\_ws(), and some casts of literals, such as 1.5::numeric. A cast that the routing layer doesn't answer is refused like any other table-less SELECT | Answered by the routing layer as a bare select item | 
| Other table-less function calls, such as set\_config(), current\_schemas(), and quote\_ident(), a current\_setting() call of another parameter, and an untyped string constant, such as SELECT 'connected' | Refused with SQLSTATE [0A000](databaseclustergroups-errors-routing.md), no member cluster could be resolved for this query. To read a setting, use SHOW. To change one, use SET | 
| A bare decimal literal, or arithmetic on one, such as SELECT 1.5 | Refused with SQLSTATE [0A000](databaseclustergroups-errors-routing.md), no member cluster could be resolved for this query. Compute the value in your application. To send it in SQL, put it in a statement that names a mapped table | 

------

**Aurora MySQL:** Inside a statement that names a mapped table, any function works, because the member cluster evaluates it.

**Aurora PostgreSQL:** The routing layer answers these functions and casts only as a bare select item with literal arguments, such as `SELECT now() AS t`. It refuses an expression that uses one, such as `SELECT now() + interval '1 day'`, with SQLSTATE `0A000`.

**Aurora PostgreSQL:** Inside a statement that names a mapped table, the member cluster evaluates most functions. A `current_setting()` call of a parameter other than the three in the table runs on that member cluster.

## SHOW, KILL, session functions, and catalog reads
<a name="databaseclustergroups-sysviews-catalog"></a>

At the routing endpoint, the catalog shows your mapped names, by router name, and the routing layer's own state. For a member cluster's engine state, sessions, or unmapped objects, read the member cluster directly, or use a session pin. On a member cluster, every catalog read shows cluster names. For how tools and ORMs are affected, see [Statement compatibility](databaseclustergroups-compatibility.md).

**Session statements, SHOW, KILL, and session functions**

The following table shows how the routing layer answers session statements, `SHOW`, `KILL` (Aurora MySQL), and the session functions (Aurora PostgreSQL).

------
#### [ Aurora MySQL ]


| Statement | At the routing endpoint | 
| --- | --- | 
| SET of a session variable | Buffered by the routing layer and replayed on each member session. See [Session variables and parameters the routing layer holds and forwards](databaseclustergroups-system-variables.md#databaseclustergroups-sysviews-held-forwarded) | 
| SET SESSION router\_cluster\_pin, SET SESSION scaleout\_tables\_preferred\_member | Handled by the routing layer | 
| Reads of dbclustergroup\_sys and dbclustergroup\_data\_movement | Answered by the routing layer | 
| SHOW DATABASES | The router names from the data mappings, plus the system schemas dbclustergroup\_sys and dbclustergroup\_data\_movement | 
| SHOW VARIABLES, SHOW SESSION VARIABLES | Answered from the session state that the routing layer tracks | 
| SHOW COLLATION, SHOW CHARACTER SET | Answered, but not the definitive list of what the routing layer accepts. See [Character sets and collations](databaseclustergroups-character-sets.md) | 
| SHOW WARNINGS, SHOW ERRORS | The detail rows from the member cluster that ran the previous statement | 
| SHOW GRANTS, SHOW GRANTS FOR | Answered from the router users and privileges for database cluster groups for Aurora. SHOW GRANTS FOR another user needs dbclustergroup\_user\_admin | 
| SHOW PROCESSLIST, SHOW FULL PROCESSLIST | Refused with error 1235. Query [router\_processlist](databaseclustergroups-sysviews-router-processlist.md) instead | 
| KILL CONNECTION {{id}} | Ends the session at the routing endpoint and its member cluster connections. Send it on any connection to the routing endpoint. Ending another router user's session needs dbclustergroup\_connection\_admin | 
| KILL QUERY {{id}} | Cancels the running statement on each member cluster that runs it, and leaves the session open | 

------
#### [ Aurora PostgreSQL ]


| Statement | At the routing endpoint | 
| --- | --- | 
| SET of a session parameter | Stored by the routing layer and replayed on each member session. See [Session variables and parameters the routing layer holds and forwards](databaseclustergroups-system-variables.md#databaseclustergroups-sysviews-held-forwarded) | 
| SET SESSION router\_cluster\_pin, SET SESSION dbclustergroup\_explain\_routing\_details | Handled by the routing layer. See [Routing layer session variables](databaseclustergroups-router-session-variables.md) | 
| Reads of dbclustergroup\_sys and dbclustergroup\_data\_movement | Answered by the routing layer | 
| SHOW {{parameter}} | server\_version, server\_version\_num, and server\_encoding are always answered by the routing layer. Outside a transaction, the routing layer answers the other parameters that it tracks. SHOW of a parameter that it doesn't track fails with SQLSTATE 0A000. Inside a transaction, after its first routed statement, the bound member cluster answers, except for search\_path. Before the first routed statement, a parameter that neither the transaction nor the session set fails with SQLSTATE 0A000, SHOW can only be used after a member cluster is bound for this transaction | 
| SHOW SCALEOUT TABLES, SHOW SCALEOUT ROUTING FUNCTIONS | Not supported. Call aurora\_scaleout\_tables() or aurora\_scaleout\_routing\_functions() instead | 
| pg\_stat\_activity | Refused with SQLSTATE 0A000. Query [router\_stat\_activity](databaseclustergroups-sysviews-router-processlist.md) instead | 
| SELECT pg\_terminate\_backend({{pid}}) | Ends the session at the routing endpoint. The ended session gets SQLSTATE 57P01. Send it with the simple query protocol on any connection to the routing endpoint. For the privileges, see [Tracing a session or statement across the group](databaseclustergroups-trace-session.md) | 
| SELECT pg\_cancel\_backend({{pid}}) | Cancels the statement that the session runs on its current member cluster, stops the rest of that query, and leaves the session open. An unknown process ID returns the warning PID <pid> is not a PostgreSQL backend process and false | 
| LISTEN, UNLISTEN, NOTIFY | Refused | 

------

**Aurora MySQL:** If you end a routed session's member cluster session directly on the member cluster, with `KILL` or `CALL mysql.rds_kill`, what happens depends on the session's state. While that session has an open transaction, a running statement, or prepared statements on it, the routing layer doesn't open a replacement and ends the whole session at the routing endpoint. The member cluster rolls back an open transaction, and the client's next statement gets error `1927` (`Connection was killed`) or a lost connection (`2013`). A member cluster session that was idle, with none of those, can be replaced at the session's next statement on that member cluster. For a pinned session, the client gets error `1053`, `The pinned target is unreachable; reconnect and pin again`, when no statement was running, or a lost connection (`2013`) if a statement was running. If you cancel the running statement directly on the member cluster with `KILL QUERY`, the statement fails with error `1317`, and the session and its open transaction stay open.

**Aurora PostgreSQL:** If you cancel a routed session's statement directly on the member cluster, the client gets SQLSTATE `57014` from the member cluster, and the session continues. If the session's member cluster session ends outside a transaction and holds no prepared statements, the routing layer replaces it without telling the client. If it ends inside a transaction, or holds prepared statements, the client gets SQLSTATE `57P01`, `terminating connection due to administrator command`, and the connection closes.

**Catalog reads that the routing layer answers**

**Aurora MySQL:** The routing layer answers the following catalog reads. A metadata `SHOW` statement returns only objects that have a data mapping: a database-level mapping exposes every object in that database, and a table-level mapping exposes only the tables that it names.

**Aurora PostgreSQL:** The routing layer answers the following catalog reads. It builds `pg_roles`, `pg_user`, and `pg_database` itself. It answers every other relation from the member clusters that hold its rows.

------
#### [ Aurora MySQL ]


| Read | At the routing endpoint | 
| --- | --- | 
| SHOW TABLES, SHOW FULL TABLES, SHOW COLUMNS, SHOW INDEX, and SHOW CREATE TABLE for a mapped object | Answered. SHOW TABLES under a table-level mapping is built from the data mappings, by router name. Under a database-level mapping, and for SHOW CREATE TABLE, SHOW COLUMNS, and SHOW INDEX, the routing layer sends the statement to a member cluster, and the result shows that member cluster's names for databases and tables | 
| information\_schema for mapped objects | Answered from the member clusters that hold mapped objects, with databases and tables named by their router names. Some queries across member clusters, for example with a locking clause, are refused with error 1235 | 
| information\_schema.tables | A scaleout table appears under its own name, with the values of one member table. TABLE\_ROWS, DATA\_LENGTH, and the other statistics are that member table's values, not sums or averages. If a member cluster doesn't answer, the statement fails with an error and returns no rows | 
| SHOW CREATE SCALEOUT TABLE, SHOW CREATE SCALEOUT ROUTING FUNCTION, SHOW SCALEOUT TABLES, SHOW SCALEOUT ROUTING FUNCTIONS | Answered | 
| SHOW TABLE STATUS | For a mapped database on one member cluster, sent to that member cluster. The rows name tables by their cluster names. Under table-level mappings, only the mapped tables are listed. If the database's tables are on more than one member cluster, refused with ERROR 1235 (42000): No member cluster could be resolved for this query. For dbclustergroup\_sys and dbclustergroup\_data\_movement, the routing layer answers one row for each system table, with Rows 0 and no sizes | 
| SHOW CREATE DATABASE, SHOW CREATE SCHEMA | Sent to the member cluster that holds the database. The result shows the database's cluster name, in the Database column and in the CREATE DATABASE text. If the database's tables are on more than one member cluster, refused with ERROR 1235 (42000): No member cluster could be resolved for this query. For dbclustergroup\_sys and dbclustergroup\_data\_movement, refused with ERROR 1235 (42000): Virtual database 'dbclustergroup\_sys' definition is not available | 
| information\_schema.ROUTINES, PARAMETERS, and VIEWS | Answered, with databases named by their router names. ROUTINE\_DEFINITION and VIEW\_DEFINITION are the text stored on the member cluster, so a database name written inside a body is its cluster name | 
| information\_schema.SCHEMATA | Answered, by router name. A database whose tables are on more than one member cluster appears once for each of those member clusters | 
| information\_schema.STATISTICS, KEY\_COLUMN\_USAGE, TABLE\_CONSTRAINTS, REFERENTIAL\_CONSTRAINTS, and CHECK\_CONSTRAINTS | Answered, with databases and tables named by their router names, including the table that a foreign key references | 
| information\_schema.CHARACTER\_SETS, COLLATIONS, and KEYWORDS | Sent unchanged to one member cluster. The rows describe the engine, not what the routing layer accepts | 

------
#### [ Aurora PostgreSQL ]


| Read | At the routing endpoint | 
| --- | --- | 
| pg\_roles, pg\_user, and pg\_database | Built by the routing layer in query routing mode. `pg_roles` and `pg_user` list the router users, `rdsadmin`, the `pg_` roles, and the `dbclustergroup_` roles, not a member cluster's `rds_` roles or `rdswriteforwarduser`. `pg_database` lists the mapped databases and `postgres_dbclustergroup`.<br />In `postgres_dbclustergroup`, a read of any of them fails with SQLSTATE `0A000`, `querying the catalog on database "postgres_dbclustergroup" is not supported`. In passthrough mode, they're the member cluster's own | 
| pg\_settings | Read from one member cluster, and limited to default\_transaction\_isolation, max\_index\_keys, and standard\_conforming\_strings. A read of another setting returns no row. To read another setting, call current\_setting() inside a routed statement | 
| pg\_extension | Read from one member cluster, and limited to the built-in extensions, such as plpgsql. An extension that you create on a member cluster doesn't show. To list it, read pg\_extension on each member cluster's endpoint or in a pinned session | 
| pg\_tables, pg\_class, pg\_namespace, and the information\_schema views | Read from the member clusters that hold the named schemas or tables, with router names. Outside a transaction, the routing layer combines the rows of some catalog reads across member clusters, and refuses others with SQLSTATE `0A000`. For example, it answers a read of `information_schema.tables` for one schema. A refused read gets `this query on {{objects}} across member clusters is not supported: {{reason}}`.<br />For a scaleout table, the routing layer answers a read of one catalog, such as `information_schema.columns`, from one member table. A column that differs on another member table doesn't show. | 
| aurora\_scaleout\_tables(), aurora\_scaleout\_routing\_functions(), aurora\_get\_scaleout\_tabledef('{{name}}'), and aurora\_get\_scaleout\_routing\_functiondef('{{name}}') | Answered by the routing layer from the scaleout definitions. See [SHOW SCALEOUT TABLES and aurora\_scaleout\_tables](databaseclustergroups-sql-show-scaleout.md) | 

With a data mapping that renames a schema or table, functions that return definition text show the cluster names, not the router names. Examples are `pg_get_viewdef()`, `pg_get_indexdef()`, `pg_get_constraintdef()`, `pg_get_expr()`, and `format_type()`. The names of constraints and indexes are the cluster names too.

------

**Catalog reads to run on member clusters**

**Aurora MySQL:** The following catalog reads return no rows, an error, or the values of one member cluster at the routing endpoint. The last column says where to read the information instead.

**Aurora PostgreSQL:** The following catalog reads return an error at the routing endpoint. The last column says where to read the information instead. A pinned session or a direct connection shows the member cluster's own schema and table names. For example, `\d orders` finds no table there when the member cluster holds the table as `orders_phys`.

------
#### [ Aurora MySQL ]


| Read | At the routing endpoint | Read it instead | 
| --- | --- | --- | 
| information\_schema.innodb\_trx, and every other view whose rows differ by member cluster | ERROR 1235 (42000): This catalog query is not supported | A pinned session, or the member cluster endpoint | 
| SHOW STATUS, SHOW SESSION STATUS, SHOW GLOBAL STATUS, and SHOW ENGINE INNODB STATUS | SHOW STATUS in any scope returns its two columns and no rows. The others return an error | Each member cluster | 
| performance\_schema, sys, and mysql queries | Return an error unless accessed through a data mapping with a different router database name | A pinned session, or the member cluster endpoint | 
| information\_schema for a scaleout table | The values of one member table, not of the whole scaleout table | SHOW SCALEOUT TABLES and SHOW CREATE SCALEOUT TABLE, or a pinned session for the member tables | 
| SHOW CREATE TABLE, SHOW COLUMNS, SHOW INDEX, and DESCRIBE of a scaleout table | Error 1146, unless scaleout\_tables\_preferred\_member names a member table | Set scaleout\_tables\_preferred\_member, or describe a member table on its member cluster | 
| information\_schema.TRIGGERS, EVENTS, PARTITIONS, ENGINES, PLUGINS, VIEW\_TABLE\_USAGE, VIEW\_ROUTINE\_USAGE, and the \*\_EXTENSIONS views | ERROR 1235 (42000): Querying 'information\_schema.TRIGGERS' is not supported. The message names the view as you wrote it | A pinned session, or the member cluster endpoint. Filter on the cluster name of the database | 
| information\_schema privilege and role views, such as USER\_PRIVILEGES, SCHEMA\_PRIVILEGES, TABLE\_PRIVILEGES, and APPLICABLE\_ROLES | ERROR 1235 (42000): This catalog query is not supported | SHOW GRANTS at the routing endpoint | 
| SHOW TRIGGERS, SHOW EVENTS, SHOW CREATE VIEW, SHOW CREATE PROCEDURE, SHOW CREATE FUNCTION, SHOW CREATE TRIGGER, and SHOW CREATE EVENT | ERROR 1235 (42000): This statement type is not supported | A pinned session, or the member cluster endpoint | 
| SHOW PROCEDURE STATUS, SHOW FUNCTION STATUS, SHOW PLUGINS, and SHOW OPEN TABLES | ERROR 1235 (42000): This operation is not supported in query routing mode. Use the cluster endpoint directly or pin the session to a member cluster. A WHERE filter with =, such as WHERE Db = 'db', fails first with ERROR 1064 (42000): You have an error in your SQL syntax | A pinned session, or the member cluster endpoint. information\_schema.ROUTINES at the routing endpoint lists routines by router name | 
| SHOW ENGINES, SHOW BINARY LOG STATUS, SHOW BINARY LOGS, SHOW REPLICA STATUS, and SHOW REPLICAS | ERROR 1105 (HY000): An internal error occurred while processing the statement. | Each member cluster | 
| An unmapped database or table | Not found. For a table, ERROR 1146 (42S02): Table '{{db}}.{{tbl}}' doesn't exist | The member cluster that holds it | 

------
#### [ Aurora PostgreSQL ]


| Read | At the routing endpoint | Read it instead | 
| --- | --- | --- | 
| pg\_stat\_activity, pg\_stat\_database, pg\_stat\_user\_tables, and the other cluster-wide statistics views | SQLSTATE 0A000 | A pinned session, or the member cluster endpoint | 
| pg\_authid, pg\_shadow, pg\_locks, and pg\_stats | SQLSTATE 0A000 | A pinned session, or the member cluster endpoint | 
| A catalog read that spans member clusters, inside a transaction block | SQLSTATE 0A000, querying across member clusters inside a transaction is not supported | Run the read outside a transaction block. If it fails there too, run it in a pinned session or on the member cluster endpoint, on every member cluster that the read spans | 
| A catalog listing, such as pg\_class joined with pg\_namespace, that names a scaleout table that no member cluster can answer for, for example because no member has a data mapping | SQLSTATE 0A000, with a message that says that querying the catalog for the scaleout table isn't supported | aurora\_get\_scaleout\_tabledef, or a pinned session for the member tables | 
| SHOW CREATE SCALEOUT TABLE, SHOW CREATE SCALEOUT ROUTING FUNCTION | SQLSTATE 42601, a syntax error | aurora\_get\_scaleout\_tabledef or aurora\_get\_scaleout\_routing\_functiondef | 
| A cast to an object identifier type, such as regclass, that names a schema with no data mapping | SQLSTATE 3F000, schema "<schema>" does not exist, for a cast to regnamespace. A cast to regclass fails with SQLSTATE 42P01, relation "<name>" does not exist | The member cluster that holds the schema | 
| A table in a schema with no data mapping | SQLSTATE 42P01, relation "<schema>.<table>" does not exist | The member cluster that holds the table | 

------

**Aurora MySQL:** At the routing endpoint, a `SHOW` statement that the routing layer sends to a member cluster returns that member cluster's result. Database and table names in it are cluster names, not router names. The system schemas `dbclustergroup_sys` and `dbclustergroup_data_movement` exist only in the routing layer. `SHOW TABLES`, `SHOW TABLE STATUS`, `SHOW COLUMNS`, and `SHOW INDEX` answer for them, but `SHOW CREATE DATABASE` and `SHOW CREATE TABLE` are refused with error 1235.

**Aurora MySQL:** At the routing endpoint, `SHOW ENGINES`, `SHOW BINARY LOGS`, `SHOW BINARY LOG STATUS`, `SHOW REPLICA STATUS`, and `SHOW REPLICAS` return error 1105 (SQLSTATE HY000), `An internal error occurred while processing the statement.`, because the answer belongs to one DB cluster and the routing layer doesn't forward these statements. The session isn't affected. To run these statements, connect to the member cluster's own endpoint, or pin the session to a member cluster.

To inspect a member cluster's engine state, sessions, locks, or full catalog, connect to its cluster endpoint. For per-instance `performance_schema` (Aurora MySQL) or statistics (Aurora PostgreSQL), connect to an instance endpoint. Find the endpoint from the `db_cluster_identifier` in `member_cluster_mappings`. A session pin to the member cluster gives you the same reads through the routing endpoint.

`SELECT 1` checks that the routing endpoint answers, but it reaches no member cluster. To test routing, query a mapped table by its router name.