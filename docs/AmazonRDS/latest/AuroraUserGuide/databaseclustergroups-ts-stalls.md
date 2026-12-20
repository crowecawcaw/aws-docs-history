

# Troubleshooting an unreachable member cluster or a stall

When routed work in a database cluster group for Aurora fails or stalls, first find out whether one member cluster or the routing layer is the cause. Check each member cluster directly and through the routing endpoint. Choose a fix only after a cause matches, because a restart can end routed sessions without fixing the cause. For how the routing layer runs across Availability Zones and what happens when part of it fails, see [Routing layer and routing endpoint](databaseclustergroups-architecture.md#databaseclustergroups-architecture-router).

The checks are read-only. Each member cluster still serves your application, so open each direct session on it as read-only, with statement and lock time limits. For the settings, see [Before you start: what to collect](databaseclustergroups-troubleshooting.md#databaseclustergroups-before-you-start-troubleshooting).

## A member cluster is unreachable through the routing endpoint
<a name="databaseclustergroups-a-member-cluster-is-unreachable-through-the-router"></a>

**Aurora MySQL:** **Symptom.** Routed statements to one member cluster fail, but direct connections to it work and the other member clusters route normally. On Aurora MySQL, routed statements return error `1429` (`Member cluster is currently unavailable: no healthy endpoint`) when the routing layer has no available instance of the member cluster to send them to, or error `1105` (`Member cluster unavailable; reconnect and retry the statement`) when it chose an instance and couldn't open a session on it, or error `1053` (SQLSTATE 08S01) when the member cluster doesn't accept the session or doesn't open it in time. For the codes, see [Routing and data mapping errors](databaseclustergroups-errors-routing.md). If routed statements fail for one user only, see [A statement is refused](databaseclustergroups-ts-routing.md#databaseclustergroups-a-statement-is-refused) instead.

**Aurora PostgreSQL:** **Symptom.** Routed statements to one member cluster fail, but direct connections to it work and the other member clusters route normally. While the member cluster has no healthy endpoint, routed statements to it fail with `HV00N`, `member cluster is currently unavailable: no healthy endpoint`, and the session stays open. A session that loses its member cluster session inside a transaction gets FATAL `57P01`, `terminating connection due to administrator command`. A statement that needs a new member cluster session that the member cluster doesn't accept gets FATAL `08006`. When the member cluster is at its `max_connections`, or the member cluster user is at its `CONNECTION LIMIT`, that statement gets the member cluster's own FATAL `53300` instead. A sign-in that the member cluster doesn't accept gets FATAL `53300`. In passthrough mode, that sign-in fails with `53300` at severity `ERROR`. A sign-in to a database with a database-level mapping, or a passthrough sign-in, gets FATAL `08006`, `shard unavailable`, when the member cluster can't be reached. For the codes, see [Routing and data mapping errors](databaseclustergroups-errors-routing.md). If routed statements fail for one user only, see [A statement is refused](databaseclustergroups-ts-routing.md#databaseclustergroups-a-statement-is-refused).

**Check.** Run the following checks in order. The statements for each step follow, except the step for the AWS CLI.

**To find why a member cluster is unreachable**

1. At the routing endpoint, run one routed read for each data mapping on several new connections. On each member cluster (direct), run a trivial read. A `SELECT 1` on Aurora MySQL, or a `SELECT version()` on Aurora PostgreSQL, at the routing endpoint proves only the sign-in, because the routing layer answers it itself. Read a mapped table instead.

1. At the routing endpoint, check that `member_cluster_mappings` lists the member cluster, as shown in [Before you start: what to collect](databaseclustergroups-troubleshooting.md#databaseclustergroups-before-you-start-troubleshooting). Then pin a session to it. A listed member cluster that doesn't answer a pin isn't routable. On Aurora MySQL, a pin to a member cluster that the routing layer can't reach returns error `1429` (HY000) with `The member cluster is unreachable`, and the pin doesn't take effect. On Aurora PostgreSQL, a pin to a member cluster at its session limit fails with `HV014`, `the member cluster is not accepting new sessions`, with the hint `Retry later.` Fix the cause in the following table before you pin again.

1. On the member cluster (direct), count its sessions by connection source. If it has no sessions that the routing layer opened while routed statements to it fail, the failure is on the path from the routing layer to that member cluster.

1. At the routing endpoint, read `dbclustergroup_sys.data_mappings`. Compare each mapping's collocation with the collocations that the routing function names. Compare each row's `cluster_db_name`, `cluster_schema_name` (Aurora PostgreSQL), and `cluster_table_name` with the objects on that member cluster (direct).

1. With the AWS CLI or the console, read the member cluster's status, and the events of the member cluster and of the group from when the failures started. For more information, see [Working with Amazon RDS event notification](USER_Events.md) and [Amazon RDS events for database cluster groups for Aurora](databaseclustergroups-group-events.md).

   ```bash
   # Runs at: AWS CLI. The member cluster's status and engine version.
   aws rds describe-db-clusters --region {{REGION}} --db-cluster-identifier {{MEMBER_CLUSTER_ID}} \
       --query 'DBClusters[0].[Status,EngineVersion]' --output text
   # Runs at: AWS CLI. The group's events for the last 60 minutes.
   aws rds describe-events --region {{REGION}} --source-type db-cluster-group \
       --source-identifier {{GROUP_ID}} --duration 60 --query 'Events[].[Date,Message]' --output text
   ```

1. On each instance of the member cluster, read the recent warnings and errors in its logs, as described in [Monitoring Amazon Aurora log files](USER_LogAccess.md).

------
#### [ Aurora MySQL ]

```sql
-- Step 1. Runs at: routing endpoint, once per mapped database or table.
SELECT 1 FROM {{ROUTER_DB}}.{{ROUTER_TABLE}} LIMIT 1;
-- For a scaleout table, read one key from each collocation. Send the key bare.
SELECT 1 FROM {{ROUTER_DB}}.{{ROUTER_TABLE}} WHERE {{ROUTING_KEY}} = {{KEY_VALUE}} LIMIT 1;
-- Step 1. Runs at: member cluster endpoint (direct).
SELECT 1 AS reachable;

-- Step 2. Runs at: routing endpoint, outside a transaction.
SET SESSION router_cluster_pin = '{{MEMBER_CLUSTER_ALIAS}}';
SELECT @@server_id;
SET SESSION router_cluster_pin = DEFAULT;

-- Step 3. Runs at: member cluster endpoint (direct). Sessions by connection source.
SELECT IFNULL(src.ATTR_VALUE, '(none)') AS connection_source, COUNT(*) AS sessions
FROM performance_schema.threads t
LEFT JOIN performance_schema.session_connect_attrs src
       ON src.PROCESSLIST_ID = t.PROCESSLIST_ID AND src.ATTR_NAME = '_rds_connection_source'
WHERE t.TYPE = 'FOREGROUND' AND t.PROCESSLIST_ID IS NOT NULL
GROUP BY connection_source;

-- Step 6. Runs at: each instance endpoint of the member cluster (direct).
-- Recent warnings and errors since the last restart.
SELECT LOGGED, PRIO, ERROR_CODE, LEFT(DATA, 200) AS message
FROM performance_schema.error_log
WHERE PRIO IN ('Warning', 'Error')
ORDER BY LOGGED DESC LIMIT 50;
```

------
#### [ Aurora PostgreSQL ]

```sql
-- Step 1. Runs at: routing endpoint, once per mapped schema or table.
SELECT 1 FROM {{ROUTER_SCHEMA}}.{{ROUTER_TABLE}} LIMIT 1;
-- For a scaleout table, read one key from each collocation. Send the key as a literal.
SELECT 1 FROM {{ROUTER_SCHEMA}}.{{ROUTER_TABLE}} WHERE {{ROUTING_KEY}} = {{KEY_VALUE}} LIMIT 1;
-- Step 1. Runs at: member cluster endpoint (direct).
SELECT 1 AS reachable;

-- Step 2. Runs at: routing endpoint, outside a transaction, as simple queries.
SET SESSION router_cluster_pin = '{{MEMBER_CLUSTER_ALIAS}}/{{CLUSTER_DB}}';
SELECT aurora_db_instance_identifier();
SET SESSION router_cluster_pin = DEFAULT;

-- Step 3. Runs at: member cluster endpoint (direct). Backends by connection source.
-- (none) counts direct sessions and pooled backends that no routed session holds.
SELECT coalesce(c.connection_source, '(none)') AS connection_source, count(*) AS sessions
FROM pg_stat_activity a
LEFT JOIN pg_catalog.aurora_dbclustergroup_connections() c ON c.pid = a.pid
WHERE a.backend_type = 'client backend'
GROUP BY 1;
```

------

**Aurora MySQL:** The Step 3 read needs `performance_schema` turned on for the instance. For the connection attributes, see [The global connection ID and the router session ID](databaseclustergroups-trace-session.md#databaseclustergroups-trace-session-global-id).

**Aurora PostgreSQL:** For the connection sources, see [The global connection ID and the router session ID](databaseclustergroups-trace-session.md#databaseclustergroups-trace-session-global-id).

**Cause and fix.** Match what the checks found to a row in the following table.

------
#### [ Aurora MySQL ]


| Cause | Fix | 
| --- | --- | 
| It recently joined the group | member\_cluster\_mappings doesn't list a member cluster that is still joining until it can route. Wait until the table lists its alias and a pin to it answers, then retry. If the table lists it and its writer is available, but a pin still doesn't answer after several minutes, contact AWS Support. Include the DB cluster identifier and the group identifier | 
| The member cluster user doesn't exist on it | Each routed statement runs on the member cluster as the member cluster user of the same name. If that user doesn't exist there, routed statements for that user fail. On Aurora MySQL they return error 1045 with (no matching account on cluster) at the end of the message. Create the user and its grants on the member cluster (direct). For more information, see [Router users and routing layer privileges](databaseclustergroups-router-users.md) | 
| It's failing over or restarting, including a restart after a parameter group change | Queries routed to it return errors until Aurora completes the failover, while queries to other member clusters continue. Reconnect and retry the transaction. Sessions that were open at the restart ended. After the restart, run one routed read for each mapping on it before you rely on it | 
| It has no replica, and its writer failed | A member cluster with no replica stays unavailable until Aurora replaces its writer. Queries for its data fail until then, and queries for data on other member clusters keep running. To shorten this, add a replica to each member cluster. For more information, see [Adding Aurora Replicas to a DB cluster](aurora-replicas-adding.md) | 
| Its only writer instance was deleted | Routed statements for its data fail, and mapping changes that name it are refused, until it has a writer again. Create a DB instance in the same DB cluster. The member cluster routes again with no other change after the new writer is available. Then check a pin and the routed reads | 
| It was stopped | Routed statements to it fail until it's started and available again. Start the DB cluster, and then check a pin and one routed read for each mapping on it. Write mapping changes that name it only after that. Don't remove it from the group to fix this | 
| It was upgraded or patched | After it's available on the new version, check a pin and one routed read for each mapping on it before you rely on it. For more information, see [Upgrading a group](databaseclustergroups-upgrades.md#databaseclustergroups-upgrading-a-group-in-waves) | 
| The group was restored | Check each restored member cluster's settings and its writer, as described in [Restoring a group](databaseclustergroups-backups.md#databaseclustergroups-restoring-a-group). Then, after the group is available, check a pin and the routed reads | 
| You turned routing off and on again | Disabling routing ends every routed session. With the AWS CLI, run aws rds describe-db-cluster-groups to check that the group is available again. Then, at the routing endpoint, check a pin and one routed read for each mapping on each member cluster. If they don't answer, contact AWS Support with the group identifier and the time that you enabled routing. Keep routing enabled for a group that serves traffic. For more information, see [Enabling or disabling routing](databaseclustergroups-group-lifecycle.md#databaseclustergroups-turning-routing-on-or-off) | 
| A data mapping names a collocation that the routing function doesn't cover | Correct the data mapping or the routing function so that the routing function covers every collocation. For more information, see [Changing data mappings](databaseclustergroups-changing-mappings.md) | 
| A mapping row names a table that doesn't exist on that member cluster | The group doesn't check the table on the member cluster when you write a mapping. Create the table on the member cluster, or correct the mapping row | 
| You removed it while mappings still named it | A removal doesn't check data mappings, so routed statements to its objects fail after the removal. Before you remove a member cluster, move every object that a data mapping or a scaleout table places on it to another member cluster. For more information, see [Adding and removing member clusters](databaseclustergroups-member-clusters.md). To recover, add the DB cluster to the group again with the AWS CLI, and confirm that a pin to its alias answers at the routing endpoint. Then, at the routing endpoint, point each affected collocation at it with one UPDATE dbclustergroup\_sys.data\_mappings ... WHERE router\_collocation\_group = '{{COLLOCATION}}' statement | 

------
#### [ Aurora PostgreSQL ]


| Cause | Fix | 
| --- | --- | 
| It recently joined the group | member\_cluster\_mappings might not list a member cluster that is still joining. Wait until the table lists its alias and a pin to it answers, then retry. If the table lists it and its writer is available, but a pin still doesn't answer after several minutes, contact AWS Support. Include the DB cluster identifier and the group identifier | 
| The member cluster user doesn't exist on it | Each routed statement runs on the member cluster as the role with the same name as the router user. If that role doesn't exist there, routed statements for that user fail. Create the role and its grants on the member cluster (direct). For more information, see [Router users and member cluster users](databaseclustergroups-router-users.md#databaseclustergroups-managing-router-users-and-member-cluster-users) | 
| It's failing over or restarting, including a restart after a parameter group change | Routed statements to it fail with 08006 or 08000, or with 57P01 inside a transaction, on a pinned session, or after prepared statements, until the routing layer marks the member cluster unhealthy. Then they fail with HV00N until Aurora completes the failover. Statements to other member clusters continue. Reconnect and retry the transaction. After the restart, run one routed read for each mapping on it before you rely on it | 
| It has no replica, and its writer failed | A member cluster with no replica stays unavailable until Aurora replaces its writer. To shorten this, add a replica to each member cluster. For more information, see [Adding Aurora Replicas to a DB cluster](aurora-replicas-adding.md) | 
| Its only writer instance was deleted | Routed statements for its data fail with SQLSTATE 08006 or 08000, or with 57P01 inside a transaction, on a pinned session, or after prepared statements, until the routing layer marks the member cluster unhealthy. Then they fail with HV00N until the member cluster has a writer again. Create a DB instance in the same DB cluster. Then check a pin and the routed reads | 
| It was stopped | Routed statements to it fail with SQLSTATE 08006 or 08000, or with 57P01 inside a transaction, on a pinned session, or after prepared statements, until the routing layer marks the member cluster unhealthy. Then they fail with HV00N until the member cluster is started and available again. Start the DB cluster. Then check a pin and one routed read for each mapping on it | 
| It was upgraded or patched | After it's available on the new version, check a pin and one routed read for each mapping on it before you rely on it. For more information, see [Upgrading a database cluster group for Aurora in waves](databaseclustergroups-upgrades.md) | 
| The group was restored | Check each restored member cluster's settings and its writer, as described in [Backing up and restoring a database cluster group for Aurora](databaseclustergroups-backups.md). Then, after the group is available, check a pin and the routed reads | 
| You turned routing off and on again | Disabling routing ends every routed session. With the AWS CLI, run aws rds describe-db-cluster-groups to check that the group is available again. Then, at the routing endpoint, check a pin and one routed read for each mapping on each member cluster. If they don't answer, contact AWS Support with the group identifier and the time that you enabled routing. Keep routing enabled for a group that serves traffic. For more information, see [Enabling or disabling routing](databaseclustergroups-group-lifecycle.md#databaseclustergroups-turning-routing-on-or-off) | 
| A data mapping names a collocation that the routing function doesn't cover | Correct the data mapping or the routing function so that the routing function covers every collocation. For more information, see [Managing data mappings](databaseclustergroups-data-mappings.md#databaseclustergroups-data-mappings-managing) | 
| A mapping row names a table that doesn't exist on that member cluster | The group doesn't check the table on the member cluster when you write a mapping, so routed statements fail with the member cluster's 42P01. Create the table on the member cluster, or correct the mapping row | 
| You removed it while mappings still named it | A removal doesn't check data mappings, so routed statements to its objects fail after the removal. To recover, add the DB cluster to the group again, and confirm that a pin to its alias answers. Then, connected to postgres\_dbclustergroup, point each affected collocation at it with one UPDATE dbclustergroup\_sys.data\_mappings ... WHERE router\_collocation\_group = '{{COLLOCATION}}' statement | 

------

**Aurora MySQL:** When a member cluster has no available writer, because it's stopped, failing over or restarting, or its writer instance failed or was deleted, routed statements to it fail with error 1429, 1105, or 1053, and statements to the other member clusters keep running. The routing layer sends routed statements only to a writer instance of the member cluster. When the writer is available again, for example after you start a stopped member cluster, the routing layer routes to it again without a change to the data mappings. Sessions that were routed to it when it stopped have ended, so reconnect them.

**Aurora PostgreSQL:** When a member cluster has no available writer, routed statements to it fail with `HV00N`, `57P01`, `08006`, or `08000`, and statements to the other member clusters keep running. After `08000`, retry the statement. If the connection closed, reconnect first. The routing layer sends routed statements only to a writer instance of the member cluster. When the writer is available again, the routing layer routes to it again without a change to the data mappings.

After every fix, check a pin and one routed read per mapping on new connections. Until both succeed, don't write a mapping that names the member cluster or start a move onto it.

If the error persists after the fix that matches, collect the time and the DB cluster identifier, and contact AWS Support. On Aurora MySQL, first check whether anything else changed on the member cluster, such as its parameter group or a restart, and then reconnect and run the routed read again.

## Every client stalls or slows down
<a name="databaseclustergroups-every-client-stalls-or-slows-down"></a>

**Symptom.** Every client that uses the routing endpoint stalls in the same second, or latency rises everywhere. The errors are the clients' pool timeouts, not routing or connection errors. If only one member cluster's routed statements fail with error `1429`, `1105`, or `1053` (Aurora MySQL) or with `HV00N` (Aurora PostgreSQL), see [A member cluster is unreachable through the routing endpoint](#databaseclustergroups-a-member-cluster-is-unreachable-through-the-router) instead.

**Check.** Before you change anything, find out whether one member cluster stops responding or the routing layer stalls. Check each member cluster directly, and compare it with the routing endpoint. On each member cluster (direct), also check its load and its sessions against `max_connections`, as in [Connecting fails, is slow, or drops](databaseclustergroups-ts-connections.md#databaseclustergroups-connecting-fails-or-is-slow). At the routing endpoint, read the routing layer's process list on Aurora MySQL to see which statements wait and on which member cluster, or `pg_catalog.router_stat_activity` on Aurora PostgreSQL to see which sessions are active and on which member cluster.

**To find whether a member cluster or the routing layer stalls**

1. From the same client hosts, run the following three checks every second or so, for as long as the stall lasts or through its next occurrence. Keep the three series side by side with timestamps, one column for each member cluster.
   + A `SELECT 1` (Aurora MySQL) or a `SELECT version()` (Aurora PostgreSQL) at the routing endpoint, which the routing layer answers itself
   + A routed read of one small table on each member cluster, at the routing endpoint
   + A `SELECT 1` on each member cluster (direct)

1. On each member cluster (direct), record its running threads (Aurora MySQL) or count the `active` rows in `pg_stat_activity` (Aurora PostgreSQL), with the same timestamps. Running threads or active sessions pile up on a member cluster that stops responding.

1. Match the series to a row in the table that follows the statements.

1. On a member cluster that stops responding, check its memory. With Enhanced Monitoring, look for swap activity while its CPU is idle. A member cluster that returns error `1041` (Aurora MySQL) or `53200`, `out of memory` (Aurora PostgreSQL), is short of memory. Read Enhanced Monitoring on every member cluster, not only the suspect one. Turning on Enhanced Monitoring modifies the instance, so turn it on before you need it. For more information, see [Monitoring OS metrics with Enhanced Monitoring](USER_Monitoring.OS.md).

1. With the AWS CLI or the console, read the events of that member cluster for a restart, a failover, or a capacity change, as described in [Working with Amazon RDS event notification](USER_Events.md).

1. On every member cluster (direct), compare the session counts and connection counters (Aurora MySQL), or the session counts and `max_connections` (Aurora PostgreSQL), from immediately before the stall started. On Aurora PostgreSQL, count routed sessions with `aurora_dbclustergroup_connections()`, because `pg_stat_activity` shows only the sessions that are using a backend process. A burst of connections that open or close on every member cluster at the same moment points at connection churn.

The checks are the following statements.

------
#### [ Aurora MySQL ]

```sql
-- Step 1. Runs at: routing endpoint. The routing layer answers this itself.
SELECT 1;
-- Step 1. Runs at: routing endpoint. One small mapped table on each member cluster.
SELECT 1 FROM {{ROUTER_DB}}.{{ROUTER_TABLE}} LIMIT 1;
-- Step 1. Runs at: member cluster endpoint (direct), for each member cluster.
SELECT 1 AS reachable;

-- Step 2. Runs at: member cluster endpoint (direct), for each member cluster.
SHOW GLOBAL STATUS LIKE 'Threads_running';

-- Step 6. Runs at: member cluster endpoint (direct), for each member cluster.
SHOW GLOBAL STATUS LIKE 'Aborted_%';
SHOW GLOBAL STATUS LIKE 'Connection_errors%';
SELECT @@max_connections AS max_connections,
       (SELECT COUNT(*) FROM performance_schema.threads WHERE TYPE = 'FOREGROUND') AS foreground_threads;
```

------
#### [ Aurora PostgreSQL ]

```sql
-- Step 1. Runs at: routing endpoint. The routing layer answers this itself.
SELECT version();
-- Step 1. Runs at: routing endpoint. One small mapped table on each member cluster.
SELECT 1 FROM {{ROUTER_SCHEMA}}.{{ROUTER_TABLE}} LIMIT 1;
-- Step 1. Runs at: member cluster endpoint (direct), for each member cluster.
SELECT 1 AS reachable;

-- Step 2. Runs at: member cluster endpoint (direct), for each member cluster.
SELECT count(*) AS active_sessions FROM pg_stat_activity WHERE state = 'active';

-- Step 6. Runs at: member cluster endpoint (direct), for each member cluster.
SELECT datname, numbackends FROM pg_stat_database WHERE datname IS NOT NULL;
SELECT current_setting('max_connections')::int AS max_connections,
       (SELECT count(*) FROM pg_stat_activity WHERE backend_type = 'client backend') AS client_backends;
SELECT connection_source,
       count(*)   AS sessions,
       count(pid) AS sessions_using_a_backend
FROM aurora_dbclustergroup_connections()
GROUP BY connection_source;
```

------

The following table shows what the three series point at.


| The checks show | Points at | 
| --- | --- | 
| One member cluster's direct check is slow for as long as the stall, and its routed read is too. The other member clusters stay fast | That member cluster stops responding | 
| Every direct check stays fast, but the routed reads and the SELECT 1 (Aurora MySQL) or SELECT version() (Aurora PostgreSQL) at the routing endpoint stall or fail | The routing layer | 
| Every member cluster stays fast, but the application sees latency rise | The routing layer or the client. Read the routing layer's signals in [Routing layer metrics and signals](databaseclustergroups-metrics.md#databaseclustergroups-monitoring-the-router) | 
| One member cluster fails after it restarted | That member cluster. See [A member cluster is unreachable through the routing endpoint](#databaseclustergroups-a-member-cluster-is-unreachable-through-the-router) | 

**Aurora MySQL:** **Cause.** The routing layer opens a member cluster session for each routed session, and it doesn't queue clients without limit. When a member cluster can't take a new session, the client gets an error instead of waiting without end. On Aurora MySQL, if the member cluster isn't accepting new sessions, the client gets error `1053` (SQLSTATE 08S01) `Member cluster is not accepting new sessions; reconnect and retry the statement`, and the routing layer closes the connection. If the member cluster can't be reached, the client gets error `1105` (HY000) `Member cluster unavailable; reconnect and retry the statement`, and the routing layer closes the connection. If the member cluster session doesn't finish opening within its time limit, the client gets error `1053` (SQLSTATE 08S01) `Member cluster session did not open in time; reconnect and retry the statement`, and the routing layer closes the connection. If the routing layer's wait for a member cluster connection runs out first, the statement fails with error `9501` (HY000) `Timed-out waiting to acquire database connection`, and the connection stays open, so retry the statement. Retry with backoff, and reduce the number of client connections that reach that member cluster. A busy or saturated member cluster also shows up as pool acquisition timeouts in every client that reaches it. If part of the routing layer fails, the clients connected to it lose their sessions and reconnect to the routing endpoint, while other clients keep running.

**Aurora PostgreSQL:** **Cause.** The routing layer opens a member cluster session for each routed session. When a member cluster can't take a new session, the client gets an error. A client that is signing in gets FATAL `53300`. A signed-in client whose statement needs a new member cluster session gets FATAL `08006`, and the connection ends. When the member cluster is at its `max_connections`, or the member cluster user is at its `CONNECTION LIMIT`, that statement gets the member cluster's own FATAL `53300` instead. When every backend process on a member cluster is busy, its sessions wait for one, so latency rises on that member cluster before any errors. A statement that waits more than 30 seconds by default fails with `53300`, `timed out waiting for an available connection after <n> ms`, and the connection closes. Retry with backoff, and reduce the number of client connections that reach that member cluster. If part of the routing layer fails, the clients connected to it lose their sessions and reconnect to the routing endpoint, while other clients keep running.

When everything is slow but nothing fails, first check whether one member cluster stops responding. A stall on one member cluster stalls the client pools that it shares with the other member clusters, while the routing layer keeps serving the other member clusters. The following causes can pause a member cluster or stall its clients:
+ **Aurora MySQL:** **Memory pressure.** Swapping can pause a member cluster. Its CPU is idle, its direct checks are as slow as the stall, and its running threads pile up. During the stall, the per-minute change in `AuroraSlowHandshakeCount` rises on the paused member cluster only. While a member cluster is paused, new connections to it still open, but each takes about as long as the stall. Statements already sent finish late, and none fail.

  **Aurora PostgreSQL:** **Memory pressure.** Swapping can pause a member cluster. Its CPU is idle, its direct checks are as slow as the stall, and its active sessions pile up.
+ **A large capacity change.** A large Aurora Serverless v2 scale-up during load can pause a member cluster.
+ **A restart or failover.** The member cluster's events show it.
+ **Connection churn.** A burst of reconnects after many connections close at once can briefly stall routing, because each reconnect needs a new member cluster session. A stall caused by a burst of new connections ends when the burst stops.
+ **A repeating freeze.** A freeze can repeat on a fixed period that equals the pool's idle timeout. The catch-up after a freeze uses every connection, so the connections then reach their idle timeout together.

**Fix.** Relieve the member cluster that the waiting statements reach, for example by ending a long transaction or by adding capacity. Size each pool against the member clusters that it reaches. For more information, see [Managing connections](databaseclustergroups-connection-management.md). After part of the routing layer fails, reconnect and retry. Then match the cause to a row in the following table.


| Cause | Fix | 
| --- | --- | 
| One slow member cluster stalls every request | Bound every pool, set statement timeouts, and give independent workloads separate pools. For more information, see [Configuring connection pools](databaseclustergroups-connection-management.md#databaseclustergroups-bp-configuring-pools) and [Setting timeouts](databaseclustergroups-connection-management.md#databaseclustergroups-connection-management-timeouts) | 
| Connections open or retire together on every member cluster | Add jitter to idle timeouts and maximum lifetimes, and fill pools gradually. For more information, see [Idle close and connection lifetime](databaseclustergroups-connection-management.md#databaseclustergroups-connection-management-idle-close) | 
| A small elastic pool that starts at full rate grows at once | Warm pools to the expected size, or ramp the request rate. For more information, see [Running a test workload](databaseclustergroups-connection-management.md#databaseclustergroups-bp-load-testing) | 
| An application deployment replaces every client at once | Roll deployments one instance at a time, and retire an old instance only after traffic has moved to the new one | 
| Memory pressure on one member cluster | Raise its capacity range ahead of load, one change at a time. For more information, see [Performance and scaling for Aurora serverless](aurora-serverless-v2.setting-capacity.md) | 
| A large capacity change | Change capacity well before the load, not during it. Wait until one capacity change finishes before you start another on the same member cluster.<br />To check whether a capacity change is still applying, read the member cluster's status and pending changes with the AWS CLI. Wait until `Status` reads `available` and `PendingModifiedValues` is empty before you start another change.<pre># Runs at: AWS CLI.<br />aws rds describe-db-clusters --region {{REGION}} --db-cluster-identifier {{MEMBER_CLUSTER_ID}} \<br />    --query 'DBClusters[0].{Status:Status,Pending:PendingModifiedValues,Capacity:ServerlessV2ScalingConfiguration}'</pre> | 
| A freeze repeats at the pool's idle timeout | Add jitter to the pool's idle sweep | 

If the routing layer stalls while every member cluster stays fast, collect the times, the three check series, and the group identifier, and contact AWS Support.

**Aurora MySQL:** If every client gets error `3168` (HY000) `The database cluster group metadata is temporarily unavailable` at the same time, the routing layer can't reach the group's metadata. Routed statements whose routing information the routing layer already holds in its cached metadata usually keep running. Reads of the `dbclustergroup_sys` tables and mapping changes always fail until the metadata is reachable again, whichever member cluster they concern. Retry with backoff. If the error persists, collect the times and the group identifier, and contact AWS Support.

**Aurora PostgreSQL:** If every client gets `57P03`, `the database cluster group metadata is temporarily unavailable`, at the same time, the routing layer can't reach the group's metadata. Mapping changes fail until the metadata is reachable again. Sign-ins and reads of the `dbclustergroup_sys` tables that the routing layer can't answer from its cache also fail. The same message can come with `25006`. Retry with backoff. If the error persists, collect the times and the group identifier, and contact AWS Support.

## A statement is slow or blocked
<a name="databaseclustergroups-a-statement-is-slow-or-blocked"></a>

If one routed statement is slow, waits on a lock, or fails with a lock wait timeout (Aurora MySQL) or a lock timeout (Aurora PostgreSQL), see [Troubleshooting slow queries, long-running statements, and lock waits](databaseclustergroups-ts-slow-queries.md). That page finds the statement at the routing endpoint and on its member cluster, follows a lock wait to its blocker, and shows how to end a statement or a session.