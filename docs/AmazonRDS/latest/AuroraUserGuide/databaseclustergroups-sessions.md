

# Sessions, transactions, and session pinning

In a database cluster group for Aurora with routing enabled, your client holds a session on the routing endpoint. The routing layer opens a member cluster session on each member cluster that your session reaches, as your member cluster user. Each statement and each transaction runs on one member cluster, and the way that your session reaches it decides which SQL you can run and how you name your data.

## Connection options
<a name="databaseclustergroups-connection-modes"></a>

**Aurora MySQL:** The following table compares the ways to reach a member cluster. A session on the routing endpoint moves between query routing mode and a pinned session without reconnecting.

**Aurora PostgreSQL:** The following table compares the ways to reach a member cluster. A session moves between query routing mode and a pinned session without reconnecting. Passthrough mode is set when the session connects, and it can't change.


| Connection modes | How to use it | Behavior | 
| --- | --- | --- | 
| Query routing mode (Aurora MySQL) | The default for a connection to the routing endpoint | Each statement goes to the member cluster that holds the objects that it names, by router name. This way supports the narrowest set of SQL. | 
| Query routing mode (Aurora PostgreSQL) | The default for a sign-in to postgres\_dbclustergroup or to a database that has schema-level or table-level mappings | Each statement goes to the member cluster that holds the objects that it names, by router name. This mode supports the narrowest set of SQL. | 
| Passthrough mode (Aurora PostgreSQL) | A sign-in to a database that a database-level data mapping places on one member cluster | The routing layer forwards every statement of the session to that member cluster without parsing it. The member cluster checks the statements, with the privileges of the member cluster user. | 
| Pinned session | SET SESSION router\_cluster\_pin on a connection to the routing endpoint | Every statement passes through to one member cluster, by cluster name. Anything that the member cluster accepts runs there. | 
| Direct connection | A connection to the endpoint of a member cluster | The full SQL of that member cluster, without the routing layer. | 

**Aurora MySQL:** For when to use each way, see [Connecting to the routing endpoint](databaseclustergroups-connecting.md).

**Aurora PostgreSQL:** Run data mapping statements in query routing mode. Create the first mapping of a database, or a mapping for another database, from a session on `postgres_dbclustergroup`. For when to use each way, see [Connecting to the routing endpoint](databaseclustergroups-connecting.md).

## Query routing mode
<a name="databaseclustergroups-query-routing-mode"></a>

**Aurora MySQL:** In query routing mode, your application reaches every member cluster through one endpoint, by router name. Every object that one statement names must resolve to the same member cluster. Qualify each table name with its database.

**Aurora PostgreSQL:** In query routing mode, your application reaches every member cluster through one endpoint, by router name. You choose the database when you connect, and the routing layer routes each statement by schema and table. Every object that one statement names must resolve to the same member cluster and the same database.

**Aurora MySQL:** Router names are the only names that query routing mode accepts. A cluster name that no data mapping registers as a router name isn't found, and the statement fails before it reaches a member cluster. A statement that the routing layer answers itself, such as `SELECT 1`, and a read of `dbclustergroup_sys.data_mappings` reach no member cluster, so they don't test routing. To test routing, or the grants of a new user, query a mapped table by its router name. A permission error or a read-only error arrives when the statement runs on the member cluster, not when you connect.

**Aurora PostgreSQL:** Router names are the only names that query routing mode accepts. A data statement on a schema or table with no data mapping fails with SQLSTATE `42P01`, `relation "<schema>.<table>" does not exist`. The `search_path` setting decides how an unqualified name routes. Set it to the router schema, or qualify each name with its schema.

The routing layer refuses some statements in query routing mode instead of routing them:
+ **Aurora MySQL:** Data definition statements, except the `SCALEOUT` statements and the account management statements, which you run through the routing endpoint.

  **Aurora PostgreSQL:** Data definition statements, except the `SCALEOUT` statements and the role statements, which the routing layer runs itself.
+ A write or a read that names objects on more than one member cluster.
+ **Aurora PostgreSQL:** `CALL`, `DO`, `LISTEN`, `NOTIFY`, `DECLARE ... WITH HOLD`, and two-phase commit.

Run a refused statement in a pinned session or on a direct connection. On Aurora PostgreSQL, each refusal returns SQLSTATE `0A000`. For the statements that each way supports, see [Statement compatibility](databaseclustergroups-compatibility.md).

**Aurora MySQL:** The routing layer applies your session settings on each member cluster that the session reaches. On Aurora MySQL, a session that doesn't set `sql_mode`, `time_zone`, `autocommit`, or `transaction_isolation` uses the routing endpoint parameter value, or the routing layer's default when the parameter isn't set. For example, routed statements use the time zone `+00:00` when neither the session nor the routing endpoint parameter sets one. The routing layer also sets the other variables in the starting-value table in [Session variables and parameters the routing layer holds and forwards](databaseclustergroups-system-variables.md#databaseclustergroups-sysviews-held-forwarded), and sets the connection character set variables from the collation that the client sends. Any other variable that the session doesn't set takes each member cluster's own value. Keep the parameters that the routing layer doesn't set, for example `innodb_lock_wait_timeout` and `max_execution_time`, the same on every member cluster. Set session parameters and a statement time limit at the start of the session.

**Aurora PostgreSQL:** The routing layer applies your session settings on each member cluster that the session reaches. Unless you set them, every member cluster session gets `DateStyle`, `TimeZone`, and `default_transaction_isolation` from the routing endpoint defaults. The fallback values are `ISO, MDY`, `UTC`, and `read committed`. The client encoding is always `UTF8`.

**Aurora MySQL:** The routing layer refuses a data definition statement, and a read or a write over two member clusters, with error 1235 (SQLSTATE `42000`). It also refuses XA statements, and `START TRANSACTION WITH CONSISTENT SNAPSHOT` before a transaction binds to a member cluster. It refuses `SET ROLE` with error 1235 (SQLSTATE `42000`) and `SET DEFAULT ROLE` with error 1064 (SQLSTATE `42000`). For the error text, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

**Aurora PostgreSQL:** The routing layer refuses the following with SQLSTATE `0A000`: `PREPARE TRANSACTION`, `COMMIT PREPARED`, and `ROLLBACK PREPARED` in a session that isn't pinned. It also refuses `ALTER SYSTEM`, `COMMIT AND CHAIN`, and `ROLLBACK AND CHAIN`. For the error text, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

**Aurora MySQL:** A session can change its database with `USE` at any point, and the routing layer resolves router database names as part of routing. The metadata `SHOW` statements that drivers, object-relational mappers, and schema tools use return the database names that your data mappings define.

**Aurora PostgreSQL:** A session can't change its database. To work in a second database, open a second connection.

**Aurora MySQL:** An invalid value for `time_zone`, and for some other session variables, fails on the `SET` itself.

**Aurora PostgreSQL:** A bad value for a parameter that the routing layer manages, such as `DateStyle`, `TimeZone`, or `client_encoding`, fails on the `SET` itself. The routing layer stores other parameters, such as `statement_timeout` or `work_mem`, as written. A bad value for one of them fails every later statement that reaches a member cluster, with the member cluster's error, until the session runs `DISCARD ALL` or reconnects.

**Aurora MySQL:** To stop a running statement and keep the session, run `KILL QUERY` with the connection ID. To have the member cluster stop long statements, set `max_execution_time` at the start of the session.

**Aurora PostgreSQL:** To stop a running statement and keep the session, send a cancel request from your driver. You can also call `pg_cancel_backend` with the process ID over the simple query protocol. To have the member cluster stop long statements, set `statement_timeout` at the start of the session.

**Aurora MySQL:** A scaleout table has no table of its own on a member cluster. To run `SHOW CREATE TABLE`, `SHOW COLUMNS`, or `SHOW INDEX` on it, name one of its member tables first.

**Aurora PostgreSQL:** A scaleout table has no table of its own on a member cluster. The `scaleout_tables_preferred_member` variable doesn't exist on Aurora PostgreSQL, and a `SET` of it fails with SQLSTATE `42704`. To see the definition of a scaleout table, call `aurora_get_scaleout_tabledef` with its name. To see a member table, read it in a pinned session.

**To name the member table for a metadata statement (Aurora MySQL)**

1. **Aurora MySQL:** At the routing endpoint, set `scaleout_tables_preferred_member` to the scaleout table and the router table name of one member table. To name several scaleout tables, separate the pairs with commas.

   ```sql
   SET scaleout_tables_preferred_member = 'orders:db.orders_s2';
   ```

1. **Aurora MySQL:** At the routing endpoint, run `SHOW CREATE TABLE`, `SHOW COLUMNS`, or `SHOW INDEX` on the scaleout table.

**Aurora MySQL:** If the variable isn't set, or names a table that isn't a member of the scaleout table, the statement fails with error 1146.

For the variables (Aurora MySQL) or parameters (Aurora PostgreSQL) that the routing layer holds and the statements that it answers itself, see [Variables, character sets, and statements the routing layer answers](databaseclustergroups-session-variables.md).

## Session pinning
<a name="databaseclustergroups-session-pinning"></a>

Session pinning is how you reach one member cluster through the routing endpoint, without a second connection. A session pin binds one session to one member cluster. The routing layer passes every statement of a pinned session through to that member cluster unchanged, and doesn't route or refuse it.

Any statement that the member cluster accepts runs in a pinned session, including statements that query routing mode refuses:
+ **Aurora MySQL:** DDL, such as `CREATE TABLE` and `ALTER TABLE`. For rolling out DDL this way, see [Running DDL through a session pin](databaseclustergroups-schema-changes.md#databaseclustergroups-pin-ddl).

  **Aurora PostgreSQL:** DDL, such as `CREATE TABLE` and `ALTER TABLE`.
+ **Aurora MySQL:** Administrative statements, such as listing and ending that member cluster's sessions.

  **Aurora PostgreSQL:** Administrative statements, such as reads of `pg_stat_activity` and `pg_cancel_backend` on that member cluster's sessions.
+ Reads of the member cluster's own catalog.
+ **Aurora MySQL:** Temporary tables, locks, and distributed transaction statements.

  **Aurora PostgreSQL:** Temporary tables, locks, `CALL`, and two-phase commit.

  **Aurora PostgreSQL:** In a pinned session, `CREATE ROLE`, `ALTER ROLE`, `DROP ROLE`, `GRANT`, and `REVOKE` manage the member cluster's roles, not router users. For example, `ALTER ROLE ... PASSWORD` changes the member cluster user's password, not the router user's.

  **Aurora PostgreSQL:** A pinned session doesn't run the `SCALEOUT` statements. It isn't a path for schema-change tools on scaleout tables.

**Aurora MySQL:** To pin, you name a member cluster alias from `dbclustergroup_sys.member_cluster_mappings` and a database on that member cluster, by its cluster name. On Aurora MySQL, you can leave out the database part. To unpin, set the pin to `DEFAULT` or to an empty string. Pin and unpin outside a transaction.

**Aurora PostgreSQL:** To pin, you name a member cluster alias from `dbclustergroup_sys.member_cluster_mappings` and a database on that member cluster, by its cluster name. The separator is `/`, and the database part is required. Without it, the statement fails with SQLSTATE `22023`, `the pin must name a database as 'member_cluster/database'`. To unpin, set the pin to `DEFAULT` or to an empty string. Pin and unpin outside a transaction block.

**Aurora MySQL:** Pinning is an ordinary `SET` statement, so drivers and connection pools send it unchanged, including in a post-connect hook that accepts only the form `SET {{name}} = {{value}}`. Name the target directly. The routing layer rejects a pin target that's a predicate or a routing function expression. Setting a different target moves the session to another member cluster in one statement, without reconnecting.

**Aurora PostgreSQL:** Pinning is an ordinary `SET` statement, so drivers and connection pools send it unchanged. A pin in the connection's startup options follows the same rules. Send the pin and the unpin with the simple query protocol. Through the extended query protocol, a pin fails with SQLSTATE `0A000`. In a pinned session, extended query protocol messages go to the pinned member cluster, so an unpin sent that way fails with SQLSTATE `42704` and the session stays pinned.

**Aurora MySQL:** You can leave out the database part. When you add it, the routing layer runs it as a `USE` of that database after the session pins. The following statements pin, pin with a database, and unpin.

**Aurora PostgreSQL:** The following statements pin and unpin.

------
#### [ Aurora MySQL ]

```sql
SET SESSION router_cluster_pin = '{{MEMBER_CLUSTER_ALIAS}}';
SET SESSION router_cluster_pin = '{{MEMBER_CLUSTER_ALIAS}}@{{CLUSTER_DB}}';
SET SESSION router_cluster_pin = DEFAULT;
```

------
#### [ Aurora PostgreSQL ]

```sql
SET SESSION router_cluster_pin = '{{MEMBER_CLUSTER_ALIAS}}/{{CLUSTER_DB}}';
SET SESSION router_cluster_pin = DEFAULT;
```

------

**Aurora MySQL:** In a pinned session, statements such as `SHOW PROCESSLIST`, `KILL` of that member cluster's sessions, reads of `information_schema` and `performance_schema`, XA transactions, `GET_LOCK`, and `LOCK TABLES` run on the member cluster. With autocommit off, the first read or write opens a transaction, so commit or roll back before you pin or unpin.

**Aurora MySQL:** To find pinned sessions, read `dbclustergroup_sys.router_processlist` in query routing mode. The `pin_status` column shows whether a session is pinned, and `member_cluster_alias` names its member cluster. For the syntax and errors, see [SET router\_cluster\_pin](databaseclustergroups-sql-set-router-cluster-pin.md).

**Aurora PostgreSQL:** `SHOW router_cluster_pin` doesn't confirm a pin. To check which member cluster a pinned session reaches, run `SELECT aurora_db_instance_identifier();` in that session. For the syntax and errors, see [SET router\_cluster\_pin](databaseclustergroups-sql-set-router-cluster-pin.md).

**Aurora MySQL:** When the pin has no database part, the pinned session keeps the name of the database that the session has selected, and the routing layer runs `USE` of that name on the member cluster. If no database of that name exists there, the pin fails with error 1049 and the session stays as it was. If the session has no database selected, the pinned session has none until you run `USE`.

**Aurora MySQL:** Any router user can pin. The grants of your member cluster user limit what a pinned session reaches. Plan for the following behavior:

**Aurora PostgreSQL:** Any router user can pin. The member cluster user with the router user's name must exist on the member cluster, and its grants limit what a pinned session reaches. Plan for the following behavior:
+ **Aurora MySQL:** **A pin is per session.** It lasts until you unpin or the session ends. For pools and pins, see [Managing connections](databaseclustergroups-connection-management.md).

  **Aurora PostgreSQL:** **A pin is per session.** It lasts until you unpin, run `DISCARD ALL`, or the session ends. `RESET ALL` runs on the member cluster and keeps the pin. `DISCARD ALL` runs on the member cluster and ends the pin. It ends the pin only when you send it alone, through the simple query protocol, outside a transaction block. Otherwise, the session stays pinned. For pools and pins, see [Managing connections](databaseclustergroups-connection-management.md).
+ **Aurora MySQL:** **A pin can't change inside a transaction.** The routing layer also rejects a return to query routing mode while a change of pin target is in progress, and from `SET GLOBAL` or `SET LOCAL` instead of `SET SESSION`. Temporary objects don't block the return.

  **Aurora PostgreSQL:** **A pin can't change inside a transaction block.** A pin, a new pin target, or an unpin there fails with SQLSTATE `25001`. The message is `not allowed to pin in a transaction block`, or `not allowed to unpin in a transaction block` for an unpin. The error aborts the transaction. Run `ROLLBACK`, and then repeat the command. `SET LOCAL` of the pin fails with SQLSTATE `22023`.
+ **Aurora MySQL:** **A pin keeps one member cluster session.** Temporary tables, session variables, and other session state persist between statements, as they do on a direct connection.

  **Aurora PostgreSQL:** **A pin keeps one member cluster session.** Session state persists between statements, as on a direct connection. Unpinning ends the member cluster session. Temporary tables and other session objects that you made while pinned are gone after you unpin.
+ **Aurora MySQL:** **Names are cluster names.** Router names don't apply, and a scaleout table is reachable only through its member tables. The current database keeps its value when you pin or unpin, so a name that resolved through the routing layer might not resolve on the member cluster. A prepared statement that you made before you pin stays defined. If its tables are on the pinned member cluster, it runs on their physical names. If its tables are on another member cluster, running it fails with the error `Prepared statement cannot run in the current pin state.`

  **Aurora PostgreSQL:** **Names are cluster names.** When you pin, the routing layer translates `search_path` to the schema names on the member cluster. It prepares each SQL-level prepared statement again on the pinned member cluster. A prepared statement that targets another member cluster fails at `EXECUTE` with SQLSTATE `22P02`, and the message ends with `Prepared statement cannot run in the current pin state.`
+ **A write through a pin bypasses routing.** Keep each row of a scaleout table's member table on the member cluster that its routing key maps to. Otherwise, the routing layer can't read the row by its key.
+ **Aurora MySQL:** **A mapping change or a move doesn't move a pinned session.** The session uses a new mapping the next time it pins.

  **Aurora PostgreSQL:** **A mapping change or a move doesn't move a pinned session.** The session stays on the pinned member cluster.
+ **Aurora PostgreSQL:** **The client encoding must be UTF8 to unpin.** If you set another `client_encoding` while pinned, the unpin fails with SQLSTATE `22023`. Set it back to `UTF8` first.
+ **Aurora MySQL:** **The group's system tables aren't reachable.** Unpin to manage data mappings and scaleout tables.
+ **Aurora MySQL:** **The routing layer doesn't recover a lost member cluster connection.** Your client connection fails as a direct connection would. Reconnect, then pin again.

  **Aurora PostgreSQL:** **The routing layer doesn't recover a lost member cluster connection.** The client gets FATAL SQLSTATE `57P01`, `The pinned target is unreachable; reconnect and pin again`, and the connection closes. Reconnect, then pin again.
+ **Aurora PostgreSQL:** **A pin to an unreachable member cluster fails.** If the member cluster has no healthy endpoint, the pin fails with SQLSTATE `HV00N`, `the member cluster is unreachable`. The session stays as it was.

## Direct cluster access
<a name="databaseclustergroups-direct-cluster-access"></a>

**Aurora MySQL:** Each member cluster keeps its own endpoints, with the full SQL of a standalone Aurora DB cluster. A direct connection runs what you send, under cluster names, without the checks of the routing layer. It's also the way to run a statement that query routing mode refuses. To change rows on two member clusters, run one transaction on each. The group doesn't make them atomic together. To read rows on two member clusters, run one query on each and combine the results in your application.

**Aurora MySQL:** An application can write the same row through the routing endpoint and through a member cluster endpoint. Decide which path writes each table, and keep to it.

**Aurora PostgreSQL:** Direct connections work as described in [Direct cluster access](#databaseclustergroups-direct-cluster-access). A direct connection runs the full Aurora PostgreSQL SQL of the member cluster, under cluster names, without the routing layer. Decide which path writes each table, and keep to it.

## Transactions
<a name="databaseclustergroups-transactions"></a>

A transaction through the routing endpoint runs on one member cluster.

### Single-cluster transactions
<a name="databaseclustergroups-single-cluster-transactions"></a>

Every transaction through the routing endpoint binds to exactly one member cluster. The routing layer chooses it from your first routable statement, not from `BEGIN`. The binding isn't a session pin, and you keep naming objects by router name. `COMMIT`, `ROLLBACK`, and the savepoint statements go to the bound member cluster. On Aurora MySQL, a session with `autocommit=0` counts as an open transaction, as `BEGIN` does, so it stays on one member cluster until `COMMIT` or `ROLLBACK`. On Aurora PostgreSQL, a transaction also stays in one database.

After the transaction binds, the routing layer refuses any read or write that needs a different member cluster. Keep every statement of a transaction on one member cluster. Group the statements of each transaction by routing key, or by the database or table that a data mapping places. On Aurora PostgreSQL, the refused statement, like any error in a transaction, puts the transaction in an aborted state. Run `ROLLBACK`, and keep each transaction on one member cluster. Run the statement for the other member cluster in its own transaction.

**Aurora PostgreSQL:** As on a standalone Aurora PostgreSQL DB cluster, the statements of one simple query run in one implicit transaction. One simple query can hold up to 256 statements.

The binding ends at `COMMIT` or `ROLLBACK`, so the next transaction in the session can bind to another member cluster. Within one member cluster, isolation levels and constraints behave as on a standalone cluster. A routed read goes to the writer of the member cluster that holds the rows, so it sees every write committed on that member cluster. A group gives no point-in-time view across member clusters: two reads that reach different member clusters can see a write on one and miss a later write on the other.

For how to keep transactions on one member cluster, how to combine reads from several member clusters, and how to retry, see [Running queries and transactions through the routing layer](databaseclustergroups-queries.md). To read from a reader instance, connect to it through the endpoints of its member cluster, as [Connecting to the routing endpoint](databaseclustergroups-connecting.md) describes.

### Transaction rules
<a name="databaseclustergroups-transaction-rules"></a>

The following table lists the transaction rules for Aurora MySQL and Aurora PostgreSQL. For the error text of each code, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).


| Rule | Aurora MySQL | Aurora PostgreSQL | 
| --- | --- | --- | 
| Transaction characteristics | The routing layer refuses a bare SET TRANSACTION after BEGIN with error 1568 (SQLSTATE 25001). Issue it before BEGIN. SET SESSION TRANSACTION ISOLATION LEVEL and SET SESSION TRANSACTION READ ONLY apply on each member cluster that the session reaches. | Put SET TRANSACTION ISOLATION LEVEL after BEGIN and before the first routable statement. SET SESSION CHARACTERISTICS AS TRANSACTION sets the session default. DEFERRABLE fails with SQLSTATE 0A000. | 
| SAVEPOINT before the transaction binds | The routing layer holds the savepoint and applies it when the transaction binds. | The routing layer holds the savepoint and applies it when the transaction binds. | 
| A statement for another member cluster after the transaction binds | Error 1235 (SQLSTATE 42000). The routing layer refuses only that statement. The transaction stays open, and a COMMIT keeps the statements that ran before it. | SQLSTATE 0A000. The transaction aborts. Run ROLLBACK, and keep each transaction on one member cluster. Run the statement for the other member cluster in its own transaction. | 
| A write to dbclustergroup\_sys.data\_mappings inside a transaction | Error 1235 (SQLSTATE 42000). A session with autocommit=0 counts as an open transaction, and some drivers turn autocommit off by default. Run SET autocommit = 1 first. | SQLSTATE 0A000. Run mapping writes outside a transaction block. A driver with autocommit off opens a transaction block, so turn autocommit on for these writes. | 
| A transaction that runs no routable statement | The routing layer completes it and returns OK. | The routing layer answers COMMIT itself. If the transaction ran a session-level SET or RESET that the routing layer can't check, COMMIT fails with SQLSTATE 0A000 and keeps none of them. | 
| Session-level settings inside a transaction block (Aurora PostgreSQL) | A SET, SET LOCAL, or RESET of client\_encoding, standard\_conforming\_strings, DateStyle, TimeZone, IntervalStyle, or extra\_float\_digits fails with SQLSTATE 25001. So do a SET or RESET of search\_path, RESET ALL, and DISCARD. Use SET LOCAL search\_path, or change the setting outside the transaction block. | 
| A statement routed on an older data mapping | Inside a transaction: error 63928 (SQLSTATE 40001); the transaction is already rolled back, so retry from BEGIN. Otherwise, a statement a member cluster rejects as stale is retried automatically (text protocol only) up to 3 times, then returns 1412 (SQLSTATE HY000) with the session and any open transaction intact. If the routing layer can't confirm the rollback, or the session holds server-side prepared statements, it closes the connection instead. Reconnect and run the whole transaction again. | SQLSTATE 40001. Run ROLLBACK, and retry from BEGIN. If the routing layer can't put the transaction in an aborted state, it closes the connection instead. Reconnect and run the whole transaction again. | 
| Distributed transactions (XA) or two-phase commit on a session that isn't pinned | XA statements aren't supported. Use a pinned session or a direct connection. | SQLSTATE 0A000. Use a pinned session or a direct connection. | 

**Important**  
**Aurora MySQL:** **On Aurora MySQL, a refused statement doesn't end the transaction**  
**Aurora PostgreSQL:** **On Aurora PostgreSQL, a refused statement puts the transaction in an aborted state**  
**Aurora MySQL:** A `COMMIT` after a refused statement keeps the statements that ran before it. If the transaction must apply all of its statements or none, run `ROLLBACK` after the refusal.  
**Aurora PostgreSQL:** After any error in a transaction, later statements fail with SQLSTATE `25P02`, and `COMMIT` rolls back. Run `ROLLBACK`, and retry the whole transaction.

### Transaction errors and retries
<a name="databaseclustergroups-when-a-mapping-change-reaches-an-open-transaction"></a>

**Aurora MySQL:** Inside a transaction, a statement that needs a mapping changed after the transaction's first routed statement fails with error 63928, and the routing layer rolls back the transaction. This is different from a statement that a member cluster rejects as stale outside a transaction, which the routing layer retries for you and which returns error 1412 with the session intact. For when a change reaches the routing layer, see [Applying data mapping changes](databaseclustergroups-data-mappings.md#databaseclustergroups-when-a-data-mapping-change-takes-effect). For the error text, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md). For the other transaction rules, see [Transaction rules](#databaseclustergroups-transaction-rules).

**Aurora PostgreSQL:** Inside a transaction, a statement that needs a mapping changed after the transaction started fails with SQLSTATE `40001`. The message says that the routing mappings of the transaction changed and that you must retry the transaction. Run `ROLLBACK`, and retry from `BEGIN`. If the routing layer can't put the transaction in an aborted state, it closes the connection instead. Reconnect and run the whole transaction again. For more information about when a change reaches the routing layer, see [Applying data mapping changes](databaseclustergroups-data-mappings.md#databaseclustergroups-when-a-data-mapping-change-takes-effect).

**Aurora PostgreSQL:** Outside a transaction, the routing layer resends a simple query of at most 1 MiB up to 3 times on the new mapping. A statement sent with the extended query protocol gets SQLSTATE `40001` at once.

**Aurora MySQL:** Inside a transaction, error 63928 (SQLSTATE `40001`) means the transaction is already rolled back, so retry from `BEGIN`. Otherwise, a statement that a member cluster rejects as stale is retried automatically (text protocol only) up to 3 times, then returns 1412 (SQLSTATE `HY000`) with the session and any open transaction intact. If the routing layer can't confirm the rollback, or the session holds server-side prepared statements, it closes the connection instead. Reconnect and run the whole transaction again.

On Aurora MySQL, if another session deletes the mapping of an object and doesn't create it again, a statement that names the object fails with error 1146, and the transaction stays open. Roll the transaction back instead of committing it.

**Aurora MySQL:** When a data movement job switches routing to its target, writes to the moving objects pause briefly, and a write in that pause gets a retryable error. For the error codes, see [Moving data between member clusters](databaseclustergroups-data-movement.md).

**Aurora PostgreSQL:** When a data movement job switches routing to its target, reads and writes of the moving tables fail for a short time with SQLSTATE `57014`. Inside a transaction, the error puts the transaction in an aborted state. The session stays open. Retry after the move completes. For more information, see [Moving data between member clusters](databaseclustergroups-data-movement.md).

**Aurora MySQL:** After error 2013 (lost connection) on Aurora MySQL, an autocommit write might already be committed. Retry only a write that's safe to apply twice, or check for the row first.

**Aurora PostgreSQL:** If the member cluster session of a transaction is lost, the client gets FATAL SQLSTATE `57P01`, `terminating connection due to administrator command`, and the connection closes. An autocommit write might already be committed. Retry only a write that's safe to apply twice, or check for the row first.