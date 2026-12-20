

# Troubleshooting slow queries, long-running statements, and lock waits

Find a slow or long-running routed statement in a database cluster group for Aurora and the member cluster session behind it. Then find the lock or transaction that blocks it, and end a statement or a session when you must. Use this page when one routed statement is slow, waits on a lock, or fails with a lock wait timeout (Aurora MySQL) or a lock timeout (Aurora PostgreSQL). If every routed session is stuck, see [Every client stalls or slows down](databaseclustergroups-ts-stalls.md#databaseclustergroups-every-client-stalls-or-slows-down) first.

The routing layer forwards a routed statement and doesn't run it. The statement runs on one instance of one member cluster, so you find that instance and debug the statement there. After you find the right member cluster, you tune a statement as on any Aurora DB cluster. The checks on this page are read-only. On Aurora MySQL, they use Aurora MySQL views and statements. On Aurora PostgreSQL, they use `pg_stat_activity`, `pg_locks`, and `pg_stat_statements`. Ending a statement or a session is a separate step that you choose to run.

## Before you begin
<a name="databaseclustergroups-ts-slow-queries-before"></a>

Prepare the following before you run the checks on this page.
+ Collect the time window, the statement, and the global connection ID (Aurora MySQL) or the router session ID (Aurora PostgreSQL) of an affected session, as described in [Before you start: what to collect](databaseclustergroups-troubleshooting.md#databaseclustergroups-before-you-start-troubleshooting). Open each direct session on a member cluster as read-only, with statement and lock time limits, as that section shows.
+ Make sure that you can reach every instance endpoint of the member cluster. For the member cluster user that the checks need, see [The global connection ID and the router session ID](databaseclustergroups-trace-session.md#databaseclustergroups-trace-session-global-id).

  **Aurora MySQL:** Check that `performance_schema` is turned on for each instance.

  **Aurora PostgreSQL:** For statement statistics, check that `pg_stat_statements` is in `shared_preload_libraries` and that the extension exists in the database, with `SELECT * FROM pg_extension WHERE extname = 'pg_stat_statements';`.
+ The checks at the routing endpoint need router privileges. To read `dbclustergroup_sys.data_mappings` and `member_cluster_mappings`, you need `dbclustergroup_metadata_read_only` or `dbclustergroup_metadata_admin`. To see the sessions of other router users in the process list, you need `dbclustergroup_process_admin`. Without it, `router_processlist` shows only your own sessions on Aurora MySQL, and `router_stat_activity` hides the `state` and `query` of other users' sessions on Aurora PostgreSQL. For more information, see [Visibility and privileges](databaseclustergroups-system-views.md#databaseclustergroups-sysviews-visibility).

## A query is slow
<a name="databaseclustergroups-ts-slow-queries-slow"></a>

**Symptom.** A routed statement takes a long time, or the latency of the application rises for one table or one routing key value. Or you find a slow statement on a member cluster under a cluster name that your application didn't write: in its statement digests, its slow query log, or Performance Insights (Aurora MySQL), or in `pg_stat_statements` or the PostgreSQL log (Aurora PostgreSQL).

**Check.** Find the statement at the routing endpoint, and then on the member cluster and the instance that runs it.

**Aurora MySQL:** The process list names the member cluster of a statement, not the instance. Each instance has its own `performance_schema`, so read the writer or the reader that ran the statement.

**Aurora PostgreSQL:** `router_stat_activity` lists the member clusters that the session has reached since it connected, not the instance. Each instance has its own `pg_stat_activity` and `pg_stat_statements`. A routed statement runs on the writer of its member cluster, so read the writer (direct).

**To find a slow statement and the instance that runs it**

1. **Aurora MySQL:** At the routing endpoint, while the statement runs, read its row in the routing layer's process list (`router_processlist`). The member cluster alias column names the member cluster of the connection.

   **Aurora PostgreSQL:** At the routing endpoint, while the statement runs, read the session's rows in `pg_catalog.router_stat_activity`. Its member cluster rows list, in `member_cluster_alias`, every member cluster that the session has reached since it connected. They name the statement's member cluster only when the session has reached one member cluster.

1. If the statement has finished, find its member cluster from the mapping rows of the router name that it named. At the routing endpoint, read `dbclustergroup_sys.data_mappings`. On Aurora PostgreSQL, read it from a session on `postgres_dbclustergroup`: a session on another database sees only that database's mappings, and a session on a database with a database-level mapping can't read the system tables. Then, on that member cluster (direct), read its statement digests (Aurora MySQL) or `pg_stat_statements` (Aurora PostgreSQL).

1. **Aurora MySQL:** On each instance endpoint of that member cluster (direct), find the member cluster session that carries the global connection ID, as shown in [Tracing a session](databaseclustergroups-trace-session.md#databaseclustergroups-trace-session-procedure). The cluster endpoint reaches only the writer. Don't pin a session to find an instance, because a pin binds a session to a member cluster, not to an instance.

   **Aurora PostgreSQL:** On the writer of that member cluster (direct), find the member cluster session by its `dbclustergroup_connection_id`, as shown in [Tracing a session](databaseclustergroups-trace-session.md#databaseclustergroups-trace-session-procedure). The cluster endpoint reaches only the writer. Don't pin a session to find an instance, because a pin binds a session to a member cluster, not to an instance.

1. **Aurora MySQL:** If the member cluster session shows the command `Sleep`, it's idle and runs no statement, so it doesn't wait on a lock. If it's inside an open transaction, it can hold a lock that other statements wait on. For more information, see [Lock waits and long transactions on a member cluster](#databaseclustergroups-ts-slow-queries-locks).

   **Aurora PostgreSQL:** Between transactions, a routed session usually holds no member cluster session. It keeps one while it's pinned or on a database with a database-level mapping. It also keeps one once it has session state on the member cluster: a prepared statement, or a sequence value, for example from an insert that fills a `serial` or identity column. Otherwise, its row in `aurora_dbclustergroup_connections()` on the member cluster has no `pid` between transactions. If the member cluster session shows the state `idle` or `idle in transaction`, it runs no statement, so it doesn't wait on a lock. In the state `idle in transaction`, it can hold a lock that other statements wait on. For more information, see [Lock waits and long transactions on a member cluster](#databaseclustergroups-ts-slow-queries-locks).

1. **Aurora MySQL:** If you started from a statement on a member cluster (direct), read the connection attributes of its session. If `_rds_connection_source` doesn't name the routing layer, a direct connection runs the statement. Tune or stop it as on any Aurora MySQL DB cluster. Otherwise, find its session at the routing endpoint from `_rds_router_connection_id`, or from the statement's trace comment, as shown in [Tracing a session or statement across the group](databaseclustergroups-trace-session.md).

   **Aurora PostgreSQL:** If you started from a statement on a member cluster (direct), read its session's connection source. If the source isn't `ROUTER`, the statement didn't come through the routing endpoint. Tune or stop it as on any Aurora PostgreSQL DB cluster. Otherwise, find its session at the routing endpoint from its `dbclustergroup_connection_id`, which is the router session ID, as shown in [Tracing a session or statement across the group](databaseclustergroups-trace-session.md).

On Aurora MySQL, the checks are the following statements. Get your own session's global connection ID with `SELECT CONNECTION_ID()`, or another session's from the `ID` column of `router_processlist`. Then filter the process list with the number as a literal. An expression in a filter on the system tables, such as `WHERE id = CONNECTION_ID()`, is refused with `ERROR 1235: Only literal values are allowed. No expressions, subqueries, or variables.`

**Aurora PostgreSQL:** The checks are the following statements. Filter `router_stat_activity` with the router session ID as a literal.

------
#### [ Aurora MySQL ]

```sql
-- Step 1. Runs at: routing endpoint. Your own session's global connection ID.
SELECT CONNECTION_ID();
-- Step 1. Runs at: routing endpoint. One session, with the ID as a literal.
SELECT * FROM dbclustergroup_sys.router_processlist WHERE id = {{ROUTER_CONNECTION_ID}};

-- Step 2. Runs at: routing endpoint. The mapping rows of a router table name.
SELECT * FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_table_name) = ('{{ROUTER_DB}}', '{{ROUTER_TABLE}}');
-- Step 2. Runs at: member cluster endpoint (direct). The statements that took the most time.
SELECT SCHEMA_NAME, COUNT_STAR AS execs, SUM_TIMER_WAIT DIV 1000000000 AS total_ms,
       AVG_TIMER_WAIT DIV 1000000 AS avg_us, SUM_ROWS_EXAMINED, LEFT(DIGEST_TEXT, 120) AS digest_text
FROM performance_schema.events_statements_summary_by_digest
WHERE SCHEMA_NAME IS NOT NULL
ORDER BY SUM_TIMER_WAIT DESC LIMIT 25;

-- Step 5. Runs at: the instance endpoint where you found the statement (direct).
-- The connection source and the global connection ID of one member cluster session.
SELECT t.PROCESSLIST_ID AS pid, src.ATTR_VALUE AS connection_source, rid.ATTR_VALUE AS router_connection_id,
       LEFT(t.PROCESSLIST_INFO, 150) AS current_sql
FROM performance_schema.threads t
LEFT JOIN performance_schema.session_connect_attrs src
       ON src.PROCESSLIST_ID = t.PROCESSLIST_ID AND src.ATTR_NAME = '_rds_connection_source'
LEFT JOIN performance_schema.session_connect_attrs rid
       ON rid.PROCESSLIST_ID = t.PROCESSLIST_ID AND rid.ATTR_NAME = '_rds_router_connection_id'
WHERE t.PROCESSLIST_ID = {{MEMBER_PROCESS_ID}};
```

------
#### [ Aurora PostgreSQL ]

```sql
-- Step 1. Runs at: routing endpoint. One routed session, with the ID as a literal.
SELECT * FROM pg_catalog.router_stat_activity WHERE pid = {{ROUTER_SESSION_ID}};
SELECT * FROM pg_catalog.router_stat_activity WHERE router_session_id = {{ROUTER_SESSION_ID}};

-- Step 2. Runs at: routing endpoint, in a session on postgres_dbclustergroup. The mapping rows of a router table name.
SELECT * FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_schema_name, router_table_name) = ('{{ROUTER_DB}}', '{{ROUTER_SCHEMA}}', '{{ROUTER_TABLE}}');
-- Step 2. Runs at: member cluster endpoint (direct). The statements that took the most time.
SELECT queryid, calls, round(total_exec_time) AS total_ms, round(mean_exec_time::numeric, 2) AS mean_ms,
       rows, left(query, 120) AS query
FROM pg_stat_statements
ORDER BY total_exec_time DESC LIMIT 25;

-- Step 5. Runs at: the instance endpoint where you found the statement (direct).
-- The connection source of one member cluster session.
SELECT a.pid, c.connection_source, c.dbclustergroup_connection_id, a.state, left(a.query, 150) AS current_sql
FROM pg_stat_activity a
LEFT JOIN pg_catalog.aurora_dbclustergroup_connections() c ON c.pid = a.pid
WHERE a.pid = {{MEMBER_PID}};
```

------

The statement digests (Aurora MySQL) and `pg_stat_statements` (Aurora PostgreSQL) show cluster names. Map them back to router names with `data_mappings` before you compare member clusters, because the same table can have a different cluster name on each member cluster.

**Cause.** A long transaction holds the lock, or the plan or the member cluster's load is slow. If the statement is slow on one member cluster only, with the same plan elsewhere, the cause is that member cluster's load.

**Fix.** On that instance (direct), tune the statement as on any Aurora DB cluster. On Aurora MySQL, for more information, see [Monitoring DB load with Amazon CloudWatch Database Insights on Amazon Aurora](USER_PerfInsights.md). `EXPLAIN` at the routing endpoint returns the member cluster's plan. On Aurora PostgreSQL, in TEXT format it adds a `-- Router Details --` block that names the member cluster, and `EXPLAIN ANALYZE` runs the statement on the member cluster. For more information, see [Checking which member cluster a statement reaches](databaseclustergroups-queries.md#databaseclustergroups-queries-explain). To compare the instances of one member cluster, run `EXPLAIN` with the cluster names on each instance endpoint (direct). If the statement has finished, debug it on the member cluster endpoint (direct). If one member cluster is busier than the others, see [Troubleshooting uneven load across member clusters](databaseclustergroups-ts-uneven-load.md). If connecting is slow rather than the statement, see [Connecting fails, is slow, or drops](databaseclustergroups-ts-connections.md#databaseclustergroups-connecting-fails-or-is-slow).

## A long-running statement or an idle session holds locks
<a name="databaseclustergroups-ts-slow-queries-long-running"></a>

**Symptom.** A routed statement runs much longer than you expect, or a session runs past its timeout. Or a session sits idle in `router_processlist` (Aurora MySQL) or shows as `idle` in `router_stat_activity` (Aurora PostgreSQL) while other statements wait on it.

**Aurora MySQL:** **Check.** Match the session at the routing endpoint with its member cluster session by the `_rds_router_connection_id` connection attribute. Find the instance and the member cluster session, follow a lock wait to its blocker, and measure transaction age, as shown in [Tracing a session or statement across the group](databaseclustergroups-trace-session.md). For a session that is idle inside an open transaction, find the member cluster that holds the transaction on the member cluster side.

**Aurora PostgreSQL:** **Check.** `router_stat_activity` shows no `idle in transaction` state and no lock waits, so read transaction state on the member cluster. Match the routed session with its member cluster session, follow a lock wait to its blocker, and measure transaction age, as shown in [Tracing a session or statement across the group](databaseclustergroups-trace-session.md).

**To match a routed session with the member cluster that holds its transaction**

1. **Aurora MySQL:** At the routing endpoint, get the session's global connection ID, and read its row in `router_processlist` with the ID as a literal.

   **Aurora PostgreSQL:** At the routing endpoint, read the session's rows in `router_stat_activity` with the router session ID as a literal. Note the `member_cluster_alias` of each member cluster row and the `usename`.

1. **Aurora MySQL:** On the writer of each member cluster (direct), list the open transactions, oldest first, with the global connection ID of each. The member cluster whose list has the session's ID holds its open transaction.

   **Aurora PostgreSQL:** On the writer of each member cluster that the session reached (direct), list the open transactions, oldest first, with the connection source of each. Find the session whose `dbclustergroup_connection_id` is the router session ID.

1. **Aurora MySQL:** To go the other way, on the member cluster (direct), read the session's `_rds_router_connection_id`. Then, at the routing endpoint, read that ID in `router_processlist`, one literal ID for each statement.

   **Aurora PostgreSQL:** To go the other way, on the member cluster (direct), read the session's `dbclustergroup_connection_id`. Then, at the routing endpoint, read the routed session whose `pid` has that value.

The checks are the following statements.

------
#### [ Aurora MySQL ]

```sql
-- Step 1. Runs at: routing endpoint. Your own ID, or take another session's from the ID column.
SELECT CONNECTION_ID();
SELECT * FROM dbclustergroup_sys.router_processlist WHERE id = {{ROUTER_CONNECTION_ID}};

-- Step 2. Runs at: member cluster endpoint (direct), on each member cluster's writer.
-- Open transactions, oldest first, with the global connection ID of each.
SELECT x.trx_mysql_thread_id AS pid, x.trx_started, TIMESTAMPDIFF(SECOND, x.trx_started, NOW()) AS trx_age_s,
       rid.ATTR_VALUE AS router_connection_id, LEFT(x.trx_query, 120) AS current_sql
FROM information_schema.innodb_trx x
LEFT JOIN performance_schema.session_connect_attrs rid
       ON rid.PROCESSLIST_ID = x.trx_mysql_thread_id AND rid.ATTR_NAME = '_rds_router_connection_id'
ORDER BY x.trx_started LIMIT 50;

-- Step 3. Runs at: the instance endpoint that holds the session (direct).
SELECT ATTR_VALUE AS router_connection_id
FROM performance_schema.session_connect_attrs
WHERE PROCESSLIST_ID = {{MEMBER_PROCESS_ID}} AND ATTR_NAME = '_rds_router_connection_id';
```

------
#### [ Aurora PostgreSQL ]

```sql
-- Step 1. Runs at: routing endpoint.
SELECT * FROM pg_catalog.router_stat_activity WHERE router_session_id = {{ROUTER_SESSION_ID}};

-- Step 2. Runs at: member cluster endpoint (direct), on each member cluster's writer.
-- Open transactions, oldest first, with the connection source of each.
SELECT a.pid, a.usename, c.connection_source, c.dbclustergroup_connection_id, a.xact_start, now() - a.xact_start AS xact_age,
       a.state, left(a.query, 120) AS current_or_last_sql
FROM pg_stat_activity a
LEFT JOIN pg_catalog.aurora_dbclustergroup_connections() c ON c.pid = a.pid
WHERE a.xact_start IS NOT NULL
ORDER BY a.xact_start LIMIT 50;
```

------

**Aurora MySQL:** An idle session's `trx_query` is `NULL`. To read what it ran, see [Lock waits and long transactions on a member cluster](#databaseclustergroups-ts-slow-queries-locks).

**Aurora PostgreSQL:** For an `idle in transaction` session, `query` shows the last statement that it ran, not a running one.

**Cause.** The application keeps a transaction open between statements, or a statement runs longer than its timeout allows.

**Fix.** Instead of ending a session, fix the application so that it commits or rolls back. To stop a statement or end a session, use the following statements. Don't end the service's own sessions: on Aurora MySQL, those of the `rdsadmin`, `event_scheduler`, and `rds_aurora_*` users; on Aurora PostgreSQL, those that run as `rdsadmin`, `pg_rds_aurora_auth_admin`, `pg_rds_aurora_sd_guard_admin`, and `pg_rds_aurora_data_movement_admin`. After you end a session, confirm that the session and its locks are gone on every member cluster that it reached.

**Aurora MySQL:** At the routing endpoint, `KILL QUERY` cancels the running statement and keeps the session, and `KILL CONNECTION` ends the session and its member cluster connections. Use the session's global connection ID from `router_processlist`, or from `SELECT CONNECTION_ID()` in that session. To end another router user's connection, you need `dbclustergroup_connection_admin`. If that connection is running a statement, your member cluster user also needs `CONNECTION_ADMIN` on its member cluster, or `KILL` fails with error `1095`. While your session holds `LOCK TABLES`, `KILL` of a session that runs a statement on another member cluster fails with error `1235`.

**Aurora PostgreSQL:** At the routing endpoint, `pg_cancel_backend` cancels the statement that the session runs on its current member cluster, and stops the rest of that request. `pg_terminate_backend` ends the session, and its client gets FATAL `57P01`, `terminating connection due to administrator command`. Give the process ID as a literal, as the session's `pg_backend_pid()` or the key data that its driver received at connect reports it. For a session on a database with a database-level mapping, `pg_backend_pid()` reports the process ID of its member cluster session. Take the process ID from its `pid` in `router_stat_activity`, or from the key data that its driver received at connect, which holds the same value.

**Aurora PostgreSQL:** You can end your own sessions. To end another router user's session, you need `dbclustergroup_connection_admin`, which doesn't cover sessions of `dbclustergroup_super_admin` holders. A holder of `dbclustergroup_super_admin` can end any session. Otherwise, the call fails with `42501`.

------
#### [ Aurora MySQL ]

```sql
-- Runs at: routing endpoint.
KILL QUERY {{ROUTER_CONNECTION_ID}};
KILL CONNECTION {{ROUTER_CONNECTION_ID}};
```

------
#### [ Aurora PostgreSQL ]

```sql
-- Runs at: routing endpoint, as a simple query.
SELECT pg_cancel_backend({{PID}});
SELECT pg_terminate_backend({{PID}});
```

------

**Aurora MySQL:** After `KILL QUERY`, the statement fails with error `1317 Query execution was interrupted`, and the session and its open transaction stay open. If the client paused in the middle of reading a result, it gets `1317` when it reads again. To end such a read at once, end the session. After `KILL CONNECTION`, the session's open transaction rolls back, and the client's next statement gets error `2013`.

**Aurora PostgreSQL:** Send these calls with the simple query protocol, for example from `psql`. Sent with the extended query protocol, the default in many drivers, they fail with `0A000`, `pg_cancel_backend and pg_terminate_backend are not supported through the extended query protocol`. A driver's own cancel request works. After a cancel, the statement fails with `57014`, `canceling statement due to user request`, and the session stays open. Inside a transaction block, the transaction is aborted, so run `ROLLBACK`.

**Aurora MySQL:** At the routing endpoint, `KILL` takes the global connection ID from `router_processlist`, and it reaches the session whichever part of the routing layer holds it. Error `1094 Unknown thread id` means that no part of the routing layer holds the session, so it has already ended. If its locks remain on a member cluster, find the member cluster session by `_rds_router_connection_id` and run `KILL` on it (direct).

**Aurora PostgreSQL:** The routing endpoint forwards the call to the part of the routing layer that holds the session. If no session has the process ID, the call returns `f` with the warning `PID <pid> is not a PostgreSQL backend process`, so the session has already ended. If its locks remain on a member cluster, find the member cluster session by its `dbclustergroup_connection_id`, and end it there (direct).

To stop only the running statement from the member cluster side, run `KILL QUERY` (Aurora MySQL) or `pg_cancel_backend` (Aurora PostgreSQL) with the member cluster session's process ID on the instance that holds it (direct). On Aurora PostgreSQL, the client gets `57014` from the member cluster, and the routed session continues.

**Aurora MySQL:** On a member cluster (direct), `KILL {{MEMBER_PROCESS_ID}}` or `CALL mysql.rds_kill({{MEMBER_PROCESS_ID}})` can affect the whole routed session, not only its work on that member cluster. While that session has an open transaction, a running statement, or prepared statements on it, the routing layer doesn't open a replacement member cluster session and ends the whole session. An open transaction rolls back, the session's member cluster sessions close on every member cluster, and the client's next statement gets error `1927` or `2013`. For a pinned session, the client gets error `1053` when no statement was running, or a lost connection (`2013`) if a statement was running. A member cluster session that was idle, with none of those, can be replaced at the session's next statement on that member cluster. To stop only the running statement, use `KILL QUERY {{MEMBER_PROCESS_ID}}`. The statement then fails with error `1317`, and the session and its open transaction stay open.

**Aurora PostgreSQL:** On a member cluster (direct), `pg_terminate_backend({{MEMBER_PID}})` can affect the whole routed session. For a pinned session, or a session on a database with a database-level mapping, it ends the client connection. For other sessions, outside a transaction, the routing layer opens a replacement member cluster session at the next statement, without an error. If a statement was in progress on the lost session, or the session was inside a transaction, the client gets FATAL `57P01`, and the connection ends. The client is also disconnected with `57P01` when the lost session held prepared statements.

------
#### [ Aurora MySQL ]

```sql
-- Runs at: the instance endpoint that holds the session (direct).
KILL QUERY {{MEMBER_PROCESS_ID}};
```

------
#### [ Aurora PostgreSQL ]

```sql
-- Runs at: the instance endpoint that holds the session (direct).
SELECT pg_cancel_backend({{MEMBER_PID}});
```

------

For the error codes (Aurora MySQL) and SQLSTATEs (Aurora PostgreSQL), see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

## Lock waits and long transactions on a member cluster
<a name="databaseclustergroups-ts-slow-queries-locks"></a>

**Symptom.** Routed statements on some keys hang. On Aurora MySQL, they then fail with `1205 Lock wait timeout exceeded`. On Aurora PostgreSQL, with `lock_timeout` set, they fail with `55P03`, `canceling statement due to lock timeout`, and a deadlock fails one statement with `40P01`. Or a schema change on a member cluster waits on a metadata lock (Aurora MySQL) or a table lock (Aurora PostgreSQL).

**Check.** A routed statement runs on one instance of one member cluster, and its lock and transaction state is on that member cluster's writer, not in the routing layer. Writes and locking reads run on the writer, so connect to the member cluster endpoint (direct). Build the blocking chain there, and then map each end back to its session at the routing endpoint.

**To find the blocker of a lock wait**

1. At the routing endpoint, find the member cluster that holds the contended rows from the mapping rows in `dbclustergroup_sys.data_mappings`. On Aurora PostgreSQL, read it from a session on `postgres_dbclustergroup`, because a session on another database sees only that database's mappings, and a session on a database with a database-level mapping can't read the system tables. For a scaleout table, run `EXPLAIN` in TEXT format on a statement that pins the key value to one member cluster. Its `-- Router Details --` block, after the plan, names that member cluster in `Target Member Clusters`.

1. On that member cluster's writer (direct), open a read-only session, and count the lock waits. If they number in the thousands, skip the next step and read only the oldest transactions, because the blockers are among them.

1. **Aurora MySQL:** On the writer (direct), build the blocking chain, longest waits first, with both ends joined to `_rds_router_connection_id`. Follow each waiter to its blocker until you reach a session that doesn't wait. A loop is a deadlock.

   **Aurora PostgreSQL:** On the writer (direct), build the blocking chain, oldest waiting statements first, with the connection source of each waiter. The `wait` column is how long the waiting statement has run, not how long it has waited on the lock. `blocked_by` lists the process IDs of the blockers. Read the connection source of a blocker as in step 5. Follow each waiter to its blocker until you reach a session that doesn't wait. Aurora PostgreSQL detects a deadlock and cancels one of its statements.

1. On the writer (direct), read the oldest open transactions. Measure transaction age from `trx_started` (Aurora MySQL) or `xact_start` (Aurora PostgreSQL).

   **Aurora PostgreSQL:** A long transaction holds back vacuum only on its own member cluster. To watch for long transactions, read the oldest open transactions on each member cluster's writer (direct). Also watch the `MaximumUsedTransactionIDs` metric of each member cluster in CloudWatch. For more information, see [Dimensions](databaseclustergroups-metrics.md#databaseclustergroups-metrics-dimensions).

1. **Aurora MySQL:** For a blocker that shows no current statement, read its recent statements on the writer (direct). It's idle inside an open transaction, between statements.

   **Aurora PostgreSQL:** For a blocker in the state `idle in transaction`, read its `query` on the writer (direct). It shows the last statement that the session ran.

1. For a metadata lock (Aurora MySQL) or a table lock (Aurora PostgreSQL), read who holds it and who waits on the member cluster (direct). On Aurora PostgreSQL, read them in `pg_locks`.

1. **Aurora MySQL:** At the routing endpoint, read each global connection ID from the chain in `router_processlist`, one literal ID for each statement.

   **Aurora PostgreSQL:** At the routing endpoint, find each routed session of the chain in `router_stat_activity`. Its `pid` is the `dbclustergroup_connection_id` of the member cluster session.

The checks are the following statements.

------
#### [ Aurora MySQL ]

```sql
-- Step 1. Runs at: routing endpoint. The member cluster of a router table name.
SELECT * FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_table_name) = ('{{ROUTER_DB}}', '{{ROUTER_TABLE}}');

-- Step 2. Runs at: member cluster endpoint (direct), writer. Read-only, with time limits.
SET SESSION transaction_read_only = ON, max_execution_time = 60000,
            lock_wait_timeout = 5, innodb_lock_wait_timeout = 5;
SELECT COUNT(*) AS lock_waits FROM performance_schema.data_lock_waits;

-- Step 3. Runs at: member cluster endpoint (direct), writer. The blocking chain, longest waits first.
SELECT rt.PROCESSLIST_ID AS req_pid, ra.ATTR_VALUE AS req_router_id,
       bt.PROCESSLIST_ID AS blk_pid, ba.ATTR_VALUE AS blk_router_id,
       rl.OBJECT_SCHEMA, rl.OBJECT_NAME, rl.INDEX_NAME, bl.LOCK_MODE AS blk_mode, bl.LOCK_DATA,
       TIMESTAMPDIFF(SECOND, rx.trx_wait_started, NOW()) AS wait_s, LEFT(rx.trx_query, 120) AS waiting_sql
FROM performance_schema.data_lock_waits w
JOIN performance_schema.threads rt ON rt.THREAD_ID = w.REQUESTING_THREAD_ID
JOIN performance_schema.threads bt ON bt.THREAD_ID = w.BLOCKING_THREAD_ID
LEFT JOIN performance_schema.session_connect_attrs ra
       ON ra.PROCESSLIST_ID = rt.PROCESSLIST_ID AND ra.ATTR_NAME = '_rds_router_connection_id'
LEFT JOIN performance_schema.session_connect_attrs ba
       ON ba.PROCESSLIST_ID = bt.PROCESSLIST_ID AND ba.ATTR_NAME = '_rds_router_connection_id'
JOIN performance_schema.data_locks rl ON rl.ENGINE_LOCK_ID = w.REQUESTING_ENGINE_LOCK_ID
JOIN performance_schema.data_locks bl ON bl.ENGINE_LOCK_ID = w.BLOCKING_ENGINE_LOCK_ID
LEFT JOIN information_schema.innodb_trx rx ON rx.trx_id = w.REQUESTING_ENGINE_TRANSACTION_ID
ORDER BY wait_s DESC LIMIT 100;

-- Step 4. Runs at: member cluster endpoint (direct), writer. The 20 oldest transactions, no joins.
SELECT trx_mysql_thread_id AS pid, trx_started, trx_state, LEFT(trx_query, 120) AS current_sql
FROM information_schema.innodb_trx ORDER BY trx_started LIMIT 20;

-- Step 5. Runs at: member cluster endpoint (direct), writer. Current and recent statements of one session.
SELECT 'current' AS src, c.EVENT_ID, LEFT(c.SQL_TEXT, 150) AS sql_text, c.TIMER_WAIT DIV 1000000 AS latency_us
FROM performance_schema.events_statements_current c JOIN performance_schema.threads t ON t.THREAD_ID = c.THREAD_ID
WHERE t.PROCESSLIST_ID = {{MEMBER_PROCESS_ID}}
UNION ALL
SELECT 'history', h.EVENT_ID, LEFT(h.SQL_TEXT, 150), h.TIMER_WAIT DIV 1000000
FROM performance_schema.events_statements_history h JOIN performance_schema.threads t ON t.THREAD_ID = h.THREAD_ID
WHERE t.PROCESSLIST_ID = {{MEMBER_PROCESS_ID}}
ORDER BY EVENT_ID DESC LIMIT 50;

-- Step 6. Runs at: member cluster endpoint (direct). PENDING rows wait; GRANTED rows on the same object hold.
SELECT t.PROCESSLIST_ID AS pid, t.PROCESSLIST_USER AS user, m.OBJECT_SCHEMA, m.OBJECT_NAME,
       m.LOCK_TYPE, m.LOCK_DURATION, m.LOCK_STATUS, LEFT(t.PROCESSLIST_INFO, 120) AS current_sql
FROM performance_schema.metadata_locks m
JOIN performance_schema.threads t ON t.THREAD_ID = m.OWNER_THREAD_ID
WHERE m.OBJECT_TYPE = 'TABLE'
ORDER BY m.OBJECT_SCHEMA, m.OBJECT_NAME, m.LOCK_STATUS
LIMIT 200;

-- Step 7. Runs at: routing endpoint. One literal ID for each statement.
SELECT * FROM dbclustergroup_sys.router_processlist WHERE id = {{ROUTER_CONNECTION_ID}};
```

------
#### [ Aurora PostgreSQL ]

```sql
-- Step 1. Runs at: routing endpoint, in a session on postgres_dbclustergroup. The member cluster of a router table name.
SELECT * FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_schema_name, router_table_name) = ('{{ROUTER_DB}}', '{{ROUTER_SCHEMA}}', '{{ROUTER_TABLE}}');

-- Step 2. Runs at: member cluster endpoint (direct), writer. Read-only, with time limits.
SET SESSION CHARACTERISTICS AS TRANSACTION READ ONLY;
SET statement_timeout = '60s';
SET lock_timeout = '5s';
SELECT count(*) AS lock_waits FROM pg_stat_activity WHERE wait_event_type = 'Lock';

-- Step 3. Runs at: member cluster endpoint (direct), writer. The blocking chain, oldest waiting statements first.
SELECT a.pid AS req_pid, c.connection_source AS req_source, c.dbclustergroup_connection_id AS req_router_session,
       pg_blocking_pids(a.pid) AS blocked_by,
       a.usename, now() - a.query_start AS wait, left(a.query, 120) AS waiting_sql
FROM pg_stat_activity a
LEFT JOIN pg_catalog.aurora_dbclustergroup_connections() c ON c.pid = a.pid
WHERE cardinality(pg_blocking_pids(a.pid)) > 0
ORDER BY wait DESC LIMIT 100;

-- Step 4. Runs at: member cluster endpoint (direct), writer. The 20 oldest transactions, no joins.
SELECT pid, usename, xact_start, state, left(query, 120) AS current_or_last_sql
FROM pg_stat_activity WHERE xact_start IS NOT NULL ORDER BY xact_start LIMIT 20;

-- Step 5. Runs at: member cluster endpoint (direct), writer. One blocker, with its connection source.
SELECT a.pid, a.usename, c.connection_source, c.dbclustergroup_connection_id, a.state, a.state_change,
       left(a.query, 150) AS last_sql
FROM pg_stat_activity a
LEFT JOIN pg_catalog.aurora_dbclustergroup_connections() c ON c.pid = a.pid
WHERE a.pid = {{MEMBER_PID}};

-- Step 6. Runs at: member cluster endpoint (direct). Rows with granted = false wait; granted rows on the same table hold.
SELECT l.pid, a.usename, l.relation::regclass AS table_name, l.mode, l.granted, left(a.query, 120) AS current_sql
FROM pg_locks l JOIN pg_stat_activity a ON a.pid = l.pid
WHERE l.locktype = 'relation'
ORDER BY l.relation, l.granted
LIMIT 200;
```

------

**Aurora MySQL:** The statement history holds only the last `performance_schema_events_statements_history_size` statements of each session, so it can miss the start of a long transaction. Statement text in the history is cut at `performance_schema_max_sql_text_length` characters.

**Aurora PostgreSQL:** `pg_stat_activity` keeps no statement history, so it can miss the start of a long transaction. Its `query` text is cut at `track_activity_query_size` bytes.

**Aurora MySQL:** **Cause.** A long transaction holds the lock. A blocker whose `blk_router_id` is `NULL` isn't a routed session. It's a direct connection, such as a schema tool, or one of the service's own sessions. A direct connection that holds a lock is a common cause of waits. A waiter that reaches the member cluster's `innodb_lock_wait_timeout` fails on its own with error `1205`, and the blocking transaction keeps its locks until it ends.

**Aurora PostgreSQL:** **Cause.** A long transaction holds the lock. A blocker whose connection source isn't `ROUTER` isn't a routed session. It's a direct connection, such as a schema tool, a data movement job, or one of the service's own sessions. A direct connection that holds a lock is a common cause of waits. A waiter that reaches its `lock_timeout` fails on its own with `55P03`, and the blocking transaction keeps its locks until it ends.

**Fix.** Fix the application so that it ends the long transaction. On Aurora PostgreSQL, to end idle transactions automatically, set `idle_in_transaction_session_timeout` in each member cluster's DB parameter group. To decide whether to wait, fix the application, or end a session, compare each waiter's `wait_s` with `innodb_lock_wait_timeout` (Aurora MySQL), or its `wait` with `lock_timeout` and `deadlock_timeout` (Aurora PostgreSQL) on the member cluster (direct). To end a routed session, see [A long-running statement or an idle session holds locks](#databaseclustergroups-ts-slow-queries-long-running). Handle a direct connection that blocks on the member cluster. For schema tools, see [Rolling out schema changes](databaseclustergroups-schema-changes.md).

------
#### [ Aurora MySQL ]

```sql
-- Runs at: member cluster endpoint (direct), writer.
SELECT @@innodb_lock_wait_timeout;
```

------
#### [ Aurora PostgreSQL ]

```sql
-- Runs at: member cluster endpoint (direct), writer.
SHOW lock_timeout;
SHOW deadlock_timeout;
```

------

## Related pages
<a name="databaseclustergroups-ts-slow-queries-related"></a>

The following pages cover related tasks and reference.
+ [Tracing a session or statement across the group](databaseclustergroups-trace-session.md)
+ [Process list: router\_processlist and router\_stat\_activity](databaseclustergroups-sysviews-router-processlist.md)
+ [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md)
+ [Troubleshooting an unreachable member cluster or a stall](databaseclustergroups-ts-stalls.md)
+ [Troubleshooting uneven load across member clusters](databaseclustergroups-ts-uneven-load.md)
+ **Aurora MySQL:** [Setting timeouts](databaseclustergroups-connection-management.md#databaseclustergroups-connection-management-timeouts)

  **Aurora PostgreSQL:** [Managing connections](databaseclustergroups-connection-management.md)