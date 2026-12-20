

# Managing connections

------
#### [ Aurora MySQL ]

In a database cluster group for Aurora with routing enabled, the routing layer sits between the member clusters and the applications that connect through the routing endpoint. AWS manages the routing layer, which is serverless and scales automatically with your workload. You control how your application pools and retires connections, and how much capacity each member cluster has. Applications that connect to a member cluster directly don't use the routing layer.

------
#### [ Aurora PostgreSQL ]

In a database cluster group for Aurora with routing enabled, the routing layer sits between the member clusters and the applications that connect through the routing endpoint. AWS manages the routing layer and scales it with your workload. You control how your application pools and retires connections, and how much capacity each member cluster has. Applications that connect to a member cluster directly don't use the routing layer.

------

## Connection best practices at a glance
<a name="databaseclustergroups-best-practices"></a>

The following practices matter most for applications that use the routing endpoint:
+ [Set the pool acquisition timeout](#databaseclustergroups-bp-configuring-pools) to the wait that your application accepts.
+ [Retire connections before the routing layer closes them](#databaseclustergroups-connection-management-idle-close), with a maximum lifetime that has jitter, an idle timeout, and validation on borrow.
+ [Bound each pool and how fast it grows](#databaseclustergroups-bp-configuring-pools), and drain pools gradually when you restart or deploy.
+ Set session variables (Aurora MySQL) or session parameters (Aurora PostgreSQL) once, when the connection opens, not with each request.
+ 

------
#### [ Aurora MySQL ]

  [Require TLS in the client](databaseclustergroups-tls.md), and read the negotiated TLS version from the client.

------
#### [ Aurora PostgreSQL ]

  [Require TLS in the client](databaseclustergroups-tls.md) with `sslmode=require` or stricter.

------
+ [Pin a session to reach one member cluster](#databaseclustergroups-bp-pools-and-session-pins), on a dedicated connection that isn't part of an application pool.
+ [Use the driver settings for your engine](#databaseclustergroups-bp-configuring-drivers).
+ [Retry after a stale-mapping error or a lost connection](databaseclustergroups-queries.md#databaseclustergroups-queries-retries).

## Using routed connections efficiently
<a name="databaseclustergroups-bp-router"></a>

------
#### [ Aurora MySQL ]

The routing layer opens a session on a member cluster when a client connection sends its first statement to that member cluster, not when the client connects. It keeps that session while the client connection stays open, idle or not, and uses it for every later statement to that member cluster. A client connection that has reached several member clusters holds one session on each of them. You can also pin a session to one member cluster yourself. Use routed connections as follows:
+ **Set a maximum connection lifetime in each pool** so that the pool replaces its connections before the routing layer ends them. Recycled connections pick up changes in the routing layer and in the member clusters. For the limits, see [Idle close and connection lifetime](#databaseclustergroups-connection-management-idle-close).
+ **Set session variables once, when the connection opens**, in the driver's connection options or the pool's initialization statement. The routing layer applies the session settings on each member cluster that the session reaches, so a `SET` before every request adds work to every request.
+ **Check routing with a routed statement.** The routing layer itself answers a table-less `SELECT 1`, version reads, the session `SET` statements that it holds, and the group's system tables. These prove the connection to the routing layer, not routing.

The routing layer doesn't share a member cluster session between client connections. It ends a connection's member cluster sessions when the connection closes, including at the idle close and the maximum lifetime, after `KILL CONNECTION`, and after a connection reset or a user change. If one of those member cluster sessions ends on its own, for example after a failover or a `KILL` on the member cluster, what happens next depends on the session's state. If that member cluster session had an open transaction, a statement running, or prepared statements on it, the routing layer doesn't open a replacement and ends the client connection with error `1927`. A member cluster session that was idle, with none of those, can be replaced at the session's next statement on that member cluster, and the routing layer applies the session's settings again on the new member cluster session. Session state that only the member cluster held, such as temporary tables and locks from `GET_LOCK` and `LOCK TABLES`, is gone. A pinned session runs on its own member cluster session on the pinned member cluster, apart from the sessions that routed statements use, and unpinning ends that session.

------
#### [ Aurora PostgreSQL ]

Signing in to the routing endpoint doesn't open a session on a member cluster. The routing layer opens a member cluster session when the first statement routes there, and keeps it for later statements while the client connection stays open. A client connection that has reached several member clusters holds one session on each of them for each database that it reached there. Use routed connections as follows:
+ **Set a maximum connection lifetime in each pool** so that the pool replaces its connections before the routing layer ends them. For the limits, see [Idle close and connection lifetime](#databaseclustergroups-connection-management-idle-close).
+ **Set session parameters once, when the connection opens**, in the connection's startup parameters or the pool's initialization statement. The routing layer passes the startup parameters that it doesn't manage to each member cluster session that it opens. A bad value of such a parameter fails the first routed statement, not the sign-in.
+ **Check routing with a routed statement.** The routing layer itself answers `SELECT 1`, `SELECT version()`, `SHOW server_version`, most `SHOW` statements outside a transaction, and the group's system tables. These prove the connection to the routing layer, not routing.

The routing layer doesn't share a member cluster session between client connections. It ends a connection's member cluster sessions when the connection closes. If a member cluster session ends on its own, for example after a failover, the result depends on the session's state:
+ Outside a transaction, the routing layer replaces the member cluster session without telling the client.
+ Inside a transaction, or when the lost session held prepared statements that can't be prepared again, the client gets `FATAL` SQLSTATE `57P01`, `terminating connection due to administrator command`, and the connection closes.

Session state that only the member cluster held, such as temporary tables and advisory locks, is gone after a replacement.

------

## Configuring connection pools
<a name="databaseclustergroups-bp-configuring-pools"></a>

A connection pool that works with an Aurora DB cluster works with the routing endpoint. Configure each pool that connects to the routing endpoint as follows:
+ 

------
#### [ Aurora MySQL ]

  **Set the pool acquisition timeout** to the wait that your application accepts. The routing layer has no shared pool of member cluster connections. When a member cluster refuses a new session or doesn't open it in time, the statement fails with error `1053` (08S01), and the connection closes. When the routing layer's wait for a member cluster connection runs out, the statement fails with error `9501`, and the connection stays open. Reconnect or retry with backoff. A pool acquisition timeout comes from the application's own pool.

------
#### [ Aurora PostgreSQL ]

  **Set the pool acquisition timeout** to the wait that your application accepts. The routing layer has no shared pool of member cluster connections. On each member cluster, a routed session uses a backend process during a transaction, and also between transactions while it holds session state (see [Sizing pools and member clusters](#databaseclustergroups-bp-sizing-member-clusters)). Sessions that insert rows into a table with a `serial` or identity column, and sessions from drivers that use the extended query protocol, usually keep their backend process the whole time. When no backend process is free, the member cluster queues the request for up to 30 seconds by default. If no backend process frees up in that time, the statement fails with SQLSTATE `53300`, `timed out waiting for an available connection after <n> ms`, and the connection closes. When the routing layer's own wait for a member cluster connection runs out, the statement fails with SQLSTATE `08000`, `Timed-out waiting to acquire database connection.` With the simple query protocol, the session stays open. With the extended query protocol, the error is FATAL and the connection closes. Retry with backoff.

------
+ 

------
#### [ Aurora MySQL ]

  **Open connections at a steady rate.** The routing layer adds capacity as your workload grows. When it can't accept a new connection, it rejects the connection before it authenticates the client, with error `1040` on Aurora MySQL. Open connections gradually instead of in large bursts, and retry a rejected connection after a short wait. On Aurora MySQL, `@@max_connections` at the routing endpoint returns a fixed value of 35000, which isn't the connection limit of your group or of a member cluster.

------
#### [ Aurora PostgreSQL ]

  **Open connections at a steady rate.** Over its connection limit or its new-connection rate limit, the routing layer rejects a connection before sign-in with `FATAL` SQLSTATE `53300`. The message starts with `sorry, too many clients already` or `connection rate limit exceeded`. Open connections gradually, and retry a rejected connection after a short wait.

------
+ 

------
#### [ Aurora MySQL ]

  **Bound the pool and its growth rate.** Set a maximum pool size, and allow the pool to shrink back to its minimum after a burst. A burst of thousands of new connections, or of disconnects during an application restart or deploy, stalls routed traffic, including queries that are already running. Drain pools gradually, and restart application hosts one at a time.

------
#### [ Aurora PostgreSQL ]

  **Bound the pool and its growth rate.** Set a maximum pool size, and let the pool shrink back after a burst. Drain pools gradually, and restart application hosts one at a time.

------
+ 

------
#### [ Aurora MySQL ]

  **Spread the first statements of new connections.** Because the routing layer opens member cluster sessions at a connection's first statement, many connections that send their first statement together open many sessions on each member cluster at once. This is most likely when every client reconnects at the same time. A pool that is open but idle holds no member cluster sessions, so a large burst arrives when its connections first run statements. A large burst of new sessions can delay the statements on that member cluster, including those on its direct connections, until the burst passes. After a reconnect, start the first statements of new connections over a period of time, not all at once.

------
#### [ Aurora PostgreSQL ]

  **Spread the first statements of new connections.** Many connections that send their first statement together open many member cluster sessions at once. A pool that is open but idle holds no member cluster sessions, so the burst comes when its connections first run statements. A large burst of new sessions can delay the statements on that member cluster, including those on its direct connections. After a reconnect, start the first statements over a period of time, not all at once.

------
+ 

------
#### [ Aurora MySQL ]

  **Validate connections on borrow with a routed statement.** A pool's health check, such as `SELECT 1`, checks only the connection to the routing layer. To check a member cluster too, validate with a statement on a mapped table, such as `SELECT 1 FROM {{a_mapped_table}} LIMIT 1`. On Aurora MySQL, a health check that names no table and isn't one that the routing layer answers, such as `DO 1`, fails with error `1235`.

------
#### [ Aurora PostgreSQL ]

  **Validate connections on borrow with a routed statement.** A health check such as `SELECT 1` checks only the connection to the routing layer. To check a member cluster too, validate with a read of a mapped table, such as `SELECT 1 FROM {{ROUTER_SCHEMA}}.{{ROUTER_TABLE}} LIMIT 1`.

------
+ 

------
#### [ Aurora MySQL ]

  **Connection reset and user switching work through the routing endpoint.** On Aurora MySQL, a connection reset (`COM_RESET_CONNECTION`) returns the session to its defaults and keeps its user, its connection ID, and its current database. It rolls back an open transaction, releases `LOCK TABLES` locks, drops prepared statements and user variables, clears a session pin, and ends the session's member cluster sessions, so the connection's next statement opens new ones. A user change (`COM_CHANGE_USER`) resets the session in the same way, except that the current database becomes the database that the request names, or none if the request names none, and then signs in as the router user that it names. If that sign-in fails, for example with a wrong password (error `1045`), the routing layer closes the connection. You can use one pool for each router user, or switch the router user on a returned connection.

------
#### [ Aurora PostgreSQL ]

  **Reset connections with `DISCARD ALL`.** Send `DISCARD ALL` alone, with the simple query protocol, outside a transaction. The routing layer then runs `DISCARD ALL` on every member cluster session of the connection and resets its own session state. Sent another way in a session that isn't pinned, it fails with SQLSTATE `0A000`. Inside a transaction, it fails with SQLSTATE `25001`. Sent alone this way, `DISCARD ALL` also ends a session pin. In a pinned session, `DISCARD ALL` sent another way goes to the pinned member cluster, and the pin stays. `SET SESSION AUTHORIZATION` works only to your own user, and `SET ROLE` works only for roles granted to the member cluster user on each member cluster. For more information about these statements, see [Statement compatibility](databaseclustergroups-compatibility.md). To use several router users, keep one pool for each router user.

------
+ 

------
#### [ Aurora MySQL ]

  **Don't depend on an error cause to retry.** The routing layer usually ends a connection gracefully and sends no SQL error. For retries, see [Retrying after an error](databaseclustergroups-queries.md#databaseclustergroups-queries-retries).

------
#### [ Aurora PostgreSQL ]

  **Don't depend on an error cause to retry.** A connection can close without an SQL error. For retries, see [Retrying after an error](databaseclustergroups-queries.md#databaseclustergroups-queries-retries).

------

## Idle close and connection lifetime
<a name="databaseclustergroups-connection-management-idle-close"></a>

The routing layer ends client connections as follows:
+ 

------
#### [ Aurora MySQL ]

  **Idle close.** The routing layer closes a client connection 30 minutes (1,800 seconds) after its last traffic, including when the session is idle inside an open transaction. The member cluster session ends with it, and the member cluster rolls back an open transaction. The routing layer sends no SQL error, so the next statement on that connection fails as a lost connection, with error `2013` on Aurora MySQL. Any statement, or a protocol ping such as `COM_PING`, restarts the period. TCP keepalive doesn't. The member cluster's `wait_timeout` doesn't control this close.

------
#### [ Aurora PostgreSQL ]

  **Idle close.** The routing layer closes a client connection 30 minutes (1,800 seconds) after its last traffic, including a session that is idle in a transaction. It writes `terminating connection due to idle-session timeout`, or `idle-in-transaction timeout`, to its error log. The member cluster's `idle_session_timeout` doesn't control this close.

------
+ 

------
#### [ Aurora MySQL ]

  **Maximum lifetime.** The routing layer ends every client connection 12 hours (43,200 seconds) after it opened, even a connection in steady use. On Aurora MySQL, an idle connection that reaches the limit gets error 4031, `Connection closed: maximum connection lifetime reached`, and then closes. A connection that has a statement running closes with no error, and the statement keeps running on the member cluster. Treat an autocommit write that was running then as possibly committed.

------
#### [ Aurora PostgreSQL ]

  **Maximum lifetime.** The routing layer ends every client connection 12 hours (43,200 seconds) after it opened, even a connection in steady use. A connection that is running a statement or a `COPY` at its 12-hour mark gets about 15 more minutes. If the statement or `COPY` is still running at the end of those 15 minutes, the routing layer ends the connection.

------

Neither limit is a setting that you change. To retire connections before the routing layer closes them, configure each pool as follows:
+ 

------
#### [ Aurora MySQL ]

  Set the maximum connection lifetime well below 12 hours, and add jitter to it, so that the pool doesn't reconnect all its connections at the same time. The routing layer adds and removes routers as your workload changes. A client connection stays on the router that it opened on, so only new connections reach a router that the routing layer adds. A shorter lifetime, for example 30 minutes, spreads connections across the routers sooner after the routing layer scales.

------
#### [ Aurora PostgreSQL ]

  Set the maximum connection lifetime well below 12 hours, and add jitter to it, so that the pool doesn't reconnect all its connections at the same time. The routing layer adds and removes routers as your workload changes. A client connection stays on the router that it opened on, so only new connections reach a router that the routing layer adds. A shorter lifetime, for example 30 minutes, spreads connections across the routers sooner after the routing layer scales. A router that the routing layer adds takes new connections about 3–4 minutes after the routing layer decides to scale out. When the routing layer removes a router, that router takes no new connections and keeps serving its open connections until they close.

------
+ Set the idle timeout below 1,800 seconds, so that the pool, not the routing layer, closes idle connections.
+ Turn on validation on borrow, so that the pool replaces a connection that closed while it was idle.

## Connection pools and session pins
<a name="databaseclustergroups-bp-pools-and-session-pins"></a>

------
#### [ Aurora MySQL ]

A session pin is the way to reach one member cluster from the routing endpoint without a new connection. A pinned session passes its statements through, so anything that the member cluster accepts runs there, such as DDL, administrative statements, and catalog reads. For what a pin carries, see [Session pinning](databaseclustergroups-sessions.md#databaseclustergroups-session-pinning).

Pinning needs no privilege. The target member cluster must have a member cluster user with the same name as the router user. A pin stays on its session until you unpin it or the connection closes. A pin left on a pooled connection sends the next borrower's statements to one member cluster without routing. Use pins as follows:
+ For pinned work, open a dedicated connection that isn't part of an application pool. For a pool that does only work on one member cluster, such as the pool of a schema change tool, put the pin statement in the pool's connection initialization statement.
+ After you pin, name objects by their cluster names on that member cluster, and set the database to a cluster name. A pin first runs `USE` of the pin's database part, or of the session's current database, on the member cluster. If that name isn't a database there, the pin is refused and the session stays as it was. Name the cluster database in the pin, as in `'alias@cluster_db'`.
+ If you must pin a pooled connection, unpin it before you return it to the pool. You can't pin or unpin inside a transaction.
+ If the member cluster connection of a pinned session fails, the routing layer doesn't reconnect it or restore the session state. Reconnect, and then pin the session again.

------
#### [ Aurora PostgreSQL ]

A session pin is the way to reach one member cluster from the routing endpoint without a new connection. A pinned session sends every statement except the pin command to the member cluster, so anything that the member cluster accepts runs there. For what a pin carries, see [Session pinning](databaseclustergroups-sessions.md#databaseclustergroups-session-pinning).

Pinning needs no router privilege. The target member cluster must have a role with the same name as the router user. The pinned session runs as that role. A pin stays until you unpin it, `DISCARD ALL` ends it, or the connection closes. `DISCARD ALL` ends a pin only when you send it alone, with the simple query protocol, outside a transaction block. `RESET ALL` doesn't clear it. A pin left on a pooled connection sends the next borrower's statements to one member cluster without routing. Use pins as follows:
+ For pinned work, open a dedicated connection that isn't part of an application pool. For a pool that does only work on one member cluster, such as the pool of a schema change tool, put the pin statement in the pool's connection initialization statement.
+ Name the member cluster alias and a database on that member cluster in the pin, as in `'member-a/app_db'`. After you pin, use the cluster names on that member cluster. The routing layer translates `search_path` to the member cluster's schema names.

  Send the pin and the unpin with the simple query protocol. For the pin rules, see [Usage notes](databaseclustergroups-sql-set-router-cluster-pin.md#databaseclustergroups-sql-set-router-cluster-pin-usage).
+ If you must pin a pooled connection, unpin it before you return it to the pool. You can't pin or unpin inside a transaction.
+ If the member cluster connection of a pinned session is lost, the client gets `FATAL` SQLSTATE `57P01`, `The pinned target is unreachable; reconnect and pin again`. Reconnect, and then pin the session again.

------

At the routing endpoint, pin the session to a member cluster, and unpin it before you return the connection to a pool. For Aurora MySQL, pin the session by the member cluster alias.

------
#### [ Aurora MySQL ]

```sql
SET SESSION router_cluster_pin = '{{MEMBER_CLUSTER_ALIAS}}';
-- Work on that member cluster, under its cluster names.
SET SESSION router_cluster_pin = DEFAULT;
```

A pin, an unpin, or a change of pin target inside an open transaction returns error `1179` (SQLSTATE `25000`), and the open transaction stays as it was. With `autocommit = 0`, commit or roll back after the first statement before you pin or unpin. Use the `SET SESSION router_cluster_pin` or `SET router_cluster_pin` form. Unpinning ends the member cluster session that the pin used, so temporary tables, locks from `GET_LOCK` and `LOCK TABLES` end with it, and session variables carry over. For the statement, see [SET router\_cluster\_pin](databaseclustergroups-sql-set-router-cluster-pin.md).

------
#### [ Aurora PostgreSQL ]

```sql
SET SESSION router_cluster_pin = '{{MEMBER_CLUSTER_ALIAS}}/{{DATABASE}}';
-- Work on that member cluster, under its cluster names.
SET SESSION router_cluster_pin = DEFAULT;
```

A pin, an unpin, or a change of pin target inside a transaction block fails with SQLSTATE `25001`, `not allowed to pin in a transaction block` (or `not allowed to unpin in a transaction block`). The error aborts the transaction. Run `ROLLBACK`, and then repeat the command. A pin to a member cluster that doesn't accept new sessions fails with SQLSTATE `HV014`, `the member cluster is not accepting new sessions`, and the session stays open. For the statement and its errors, see [SET router\_cluster\_pin](databaseclustergroups-sql-set-router-cluster-pin.md).

Unpinning ends the member cluster session that the pin used. Temporary tables and other session objects that you made while pinned are dropped when you unpin. Parameter values set in the pinned session persist.

------

## Setting timeouts
<a name="databaseclustergroups-connection-management-timeouts"></a>

------
#### [ Aurora MySQL ]

Set connect and statement timeouts as you do for any Aurora DB cluster. Also set a statement timeout that the member cluster enforces, at the start of the session, so that the member cluster stops a statement that runs longer. Through the routing endpoint, the routing layer sets the session timeouts `wait_timeout`, `interactive_timeout`, and `net_write_timeout` on every member session. Member cluster parameter group values for these settings don't apply to routed sessions. Keep other timeout parameters, such as `innodb_lock_wait_timeout` and `max_execution_time`, the same on every member cluster. For parameter groups, see [Parameter groups for Amazon Aurora](USER_WorkingWithParamGroups.md).

Set `max_execution_time` at the start of the session. The routing layer applies each member cluster session variable that you set, including timeout settings such as `innodb_lock_wait_timeout` and `lock_wait_timeout`. It applies them on each member cluster that the session reaches, and the member cluster enforces them. The optimizer hints `MAX_EXECUTION_TIME` and `SET_VAR` also reach the member cluster. To stop a running statement and keep the session, run `KILL QUERY` with the connection ID at the routing endpoint. `KILL CONNECTION` ends the session and its member cluster sessions. You can send either statement through any connection to the routing endpoint. For the connection IDs, see [Tracing a session or statement across the group](databaseclustergroups-trace-session.md). For the Aurora MySQL parameters, see [Aurora MySQL configuration parameters](AuroraMySQL.Reference.ParameterGroups.md).

------
#### [ Aurora PostgreSQL ]

Set connect and statement timeouts as you do for any Aurora PostgreSQL DB cluster. The routing layer closes a client connection that doesn't finish signing in within about 10 seconds of its startup message, with no error message. The routing layer sets no timeout on member cluster sessions. Set `statement_timeout`, `lock_timeout`, and `idle_in_transaction_session_timeout` at the start of the session. The routing layer stores each `SET` of these parameters and applies it on each member cluster session before the next routed statement, and the member cluster enforces it. A bad value fails every later routed statement, not the `SET`, until the session runs `DISCARD ALL` or reconnects.

A cancel request from your driver works on a routed session. To cancel or end a session from another session, call `pg_cancel_backend` or `pg_terminate_backend` with the simple query protocol, alone in a `SELECT`, as in `SELECT pg_cancel_backend({{PID}})`. Another form, a timeout argument to `pg_terminate_backend`, or the extended query protocol fails with SQLSTATE `0A000`. In a pinned session or in passthrough mode, the call goes to the member cluster. It takes the member cluster process ID, and the member cluster's rules apply: you can signal your own sessions, or any session with the privileges of `pg_signal_backend`. For more information about the process IDs and the privileges, see [Tracing a session or statement across the group](databaseclustergroups-trace-session.md). For more information about the parameters, see [Parameter groups for Amazon Aurora](USER_WorkingWithParamGroups.md).

------

## Sizing pools and member clusters
<a name="databaseclustergroups-bp-sizing-member-clusters"></a>

------
#### [ Aurora MySQL ]

Each member cluster keeps its own connection limit, as an Aurora DB cluster does. Each routed client connection holds one session on every member cluster that it has reached, for as long as it stays open. Each of those sessions counts toward that member cluster's `max_connections`. Size each pool against the connection limit of every member cluster that the pool reaches, and add the direct connections to that member cluster. Idle connections that a pool keeps after a burst also keep their member cluster sessions. For Aurora Serverless v2, see [Maximum connections for Aurora serverless](aurora-serverless-v2.setting-capacity.md#aurora-serverless-v2.max-connections) and [Performance and scaling for Aurora serverless](aurora-serverless-v2.setting-capacity.md).

------
#### [ Aurora PostgreSQL ]

Each routed client connection holds one session on every member cluster that it has reached. By default, a member cluster accepts up to `max_connections` of these sessions. A routed session uses a backend process, which counts toward `max_connections`, while it runs a transaction and while it is pinned. It also keeps its backend process while it holds session state that can't move to another backend process:
+ A named prepared statement, until the session deallocates it
+ The unnamed statement that the extended query protocol creates, until the session sends a simple-protocol query that reaches that member cluster or runs `DISCARD ALL`
+ A session-level advisory lock, until the session releases it
+ A `LISTEN` registration, until the session runs `UNLISTEN`
+ A cursor declared `WITH HOLD`, until the session closes it
+ A sequence value from `nextval`, until the session runs `DISCARD ALL`, or runs `DISCARD SEQUENCES` on that member cluster
+ A temporary table, for the rest of the session, even after the session drops the table
+ A library loaded with `LOAD`, for the rest of the session
+ A setting that can be set only at connection start, sent by the client, for the rest of the session
+ A library preloaded at connection start that differs from the server's, such as a role's `session_preload_libraries` setting, for the rest of the session

Each member cluster keeps its own connection limit, as an Aurora PostgreSQL DB cluster does. Size each pool against the limit of every member cluster that it reaches, plus the direct connections. Idle connections that a pool keeps after a burst also keep their member cluster sessions. For Aurora Serverless v2, see [Maximum connections for Aurora serverless](aurora-serverless-v2.setting-capacity.md#aurora-serverless-v2.max-connections) and [Performance and scaling for Aurora serverless](aurora-serverless-v2.setting-capacity.md).

------

The sum of the maximum sizes of all your pools, not each pool alone, must fit each member cluster's `max_connections`. Use the maximum sizes, because pools grow when one member cluster stalls.

To keep the number of member cluster sessions down, keep each pool's traffic on the member clusters that its application needs.

------
#### [ Aurora MySQL ]

A member cluster can also refuse a new session from the routing layer. On Aurora MySQL, when the member cluster doesn't accept a new session from the routing layer, the statement that needed it gets error `1053` (SQLSTATE `08S01`) `Member cluster is not accepting new sessions; reconnect and retry the statement`, and the routing layer closes the client connection. A member cluster that refuses at its own connection limit returns its own error instead, for example `1040` (`max_connections`), or `1203` or `1226` for a per-user limit. A pin to that member cluster gets error `3170`, `The member cluster is not accepting new sessions. Retry later.`, and the session stays as it was. Reconnect and retry with backoff. For the messages, see [Routing and data mapping errors](databaseclustergroups-errors-routing.md).

------
#### [ Aurora PostgreSQL ]

When a member cluster doesn't accept a new session from the routing layer, the result depends on the client's state:
+ A client that is signing in gets `FATAL` SQLSTATE `53300`. In passthrough mode, that sign-in fails with `53300` at severity `ERROR`.
+ A signed-in client whose statement needs a new member cluster session gets `FATAL` SQLSTATE `08006`, and the connection closes.
+ If the member cluster engine itself refuses the session, the client gets that error at `FATAL` instead of `08006`, and the connection closes. For example, when the member cluster is at its `max_connections`, or the member cluster user is at its `CONNECTION LIMIT`, the client gets `53300`.

Reconnect and retry with backoff. For the messages, see [Routing and data mapping errors](databaseclustergroups-errors-routing.md).

------

## Running a test workload
<a name="databaseclustergroups-bp-load-testing"></a>

Before your application uses the routing endpoint, run a test workload that sends traffic the way your application does. For load generator settings and examples, see [Running your first workload through the routing endpoint](databaseclustergroups-first-workload.md).

## Driver and ORM settings
<a name="databaseclustergroups-bp-configuring-drivers"></a>

------
#### [ Aurora MySQL ]

Most drivers and ORMs work through the routing layer with a few settings. An ORM's runtime statements route like any other statement, while its schema changes and catalog introspection run on one member cluster. Give each kind of work its own connection, as the following table shows. Most ORMs already run schema changes apart from runtime work.

------
#### [ Aurora PostgreSQL ]

An ORM's runtime statements route like any other statement, while its schema changes and catalog introspection run on one member cluster. Give each kind of work its own connection, as the following table shows. A pinned session or a direct connection reaches one member cluster, so it shows only that member cluster's member tables, not the scaleout table. For information about the limits of each ORM and tool, see [Drivers, ORMs, and tools](databaseclustergroups-drivers-orms.md).

------


| Task | Connection | 
| --- | --- | 
| Runtime reads and writes | The routing endpoint | 
| Schema changes (CREATE, ALTER, DROP) | A pinned session or a direct connection, on each member cluster | 
| Schema introspection and validation | A pinned session or a direct connection | 

------
#### [ Aurora MySQL ]

In the ORM's models, use an identifier that your application generates as the primary key. Don't compute the keys of a bulk insert from the last insert ID plus an offset. Turn off foreign key generation in the ORM's schema changes where it supports that, or keep related tables on one member cluster. For the setting in each driver, pool, and framework, see [Drivers and connection pools](databaseclustergroups-drivers-orms.md#databaseclustergroups-compatibility-drivers) and [ORMs](databaseclustergroups-drivers-orms.md#databaseclustergroups-compatibility-orms). For keyed statements, see [Running queries and transactions through the routing layer](databaseclustergroups-queries.md).
+ **Use text or binary-protocol prepared statements on scaleout tables.** SQL `PREPARE` and `EXECUTE` route like the statement that they prepare. On a scaleout table, a binary-protocol `COM_STMT_EXECUTE` routes by the routing key value bound for that execute. The routing layer prepares the statement on a new member cluster first. You don't need to turn off server-side prepared statements. In a session without a pin, the routing layer refuses server-side cursors, long data, and a reset (`COM_STMT_RESET`) of a statement that it forwarded to a member cluster. For more information, see [Statement compatibility](databaseclustergroups-compatibility.md). A text `PREPARE` from before the pin keeps working when its tables are on the pinned member cluster and none is a scaleout table. Any other text `PREPARE` from before the pin returns error `4163` (`User-level lock name 'Prepared statement cannot run in the current pin state. …' should not exceed 64 characters`) when you run it. A binary-protocol prepared statement from before the pin returns error `1235` (`Prepared statement cannot run in the current pin state.`). Prepare either kind again after the pin.
+ **Send one statement in each request, or turn on multi-statements in the driver.** With the client's multi-statement option on (`CLIENT_MULTI_STATEMENTS`, for example `allowMultiQueries=true` in MySQL Connector/J), the routing layer runs the statements of a request one at a time, and each statement routes on its own. Without that option, a request with more than one statement fails with error `1064`, as on an Aurora DB cluster.
+ **Connect with a utf8mb4 handshake**, for example with `--default-character-set=utf8mb4`. The routing layer refuses `SET NAMES` and driver character set options outside the utf8mb4 family with error `1115`. For collations, see [Character sets and collations](databaseclustergroups-character-sets.md).
+ **Set the transaction isolation level for the session or for one transaction.** A `SET SESSION TRANSACTION ISOLATION LEVEL` applies on every member cluster that the session reaches. A `SET TRANSACTION` before `BEGIN` sets the level for the next transaction only.
+ **Turn off protocol compression in the client.** Depending on the driver, a client that forces compression either loses the connection after it signs in or runs uncompressed.
+ **Set driver-read settings at the routing endpoint.** Some drivers read a value once and reuse it, such as MySQL Connector/J with `@@auto_increment_increment`. On Aurora MySQL, routed sessions start with `auto_increment_increment` set to `1` and with `sql_mode` from the `sql_mode` routing endpoint parameter, regardless of the member clusters' DB cluster parameter groups. A `SET SESSION auto_increment_increment` statement in the session applies on every member cluster that the session uses. To change `sql_mode` for routed sessions, set the `sql_mode` routing endpoint parameter. Also set `sql_mode` to the same value on every member cluster, so that direct connections behave the same on each one.
+ **Read warnings right away.** Send `SHOW WARNINGS` or `SHOW ERRORS` immediately after the statement that it reports on.
+ **Expect member-table values in schema validation.** An ORM that validates the schema at startup, such as Hibernate `validate`, TypeORM `synchronize`, or GORM `AutoMigrate`, can read `information_schema` without a schema or table filter. That read lists each scaleout table under its own name, with the values of one member table. `TABLE_ROWS`, `DATA_LENGTH`, and the other statistics are that member table's values, not sums or averages. If a member cluster doesn't answer, the read fails with an error and returns no rows.

------
#### [ Aurora PostgreSQL ]

In the ORM's models, use a primary key that your application generates, such as a UUID. Identity and serial columns draw from a sequence on each member cluster, so their values repeat across member clusters. For the setting in each driver and framework, see [Drivers, ORMs, and tools](databaseclustergroups-drivers-orms.md). Use the following settings:
+ **Use prepared statements on scaleout tables.** With the extended query protocol, the routing layer routes each `Bind` by its bound routing key value, as it routes the same statement with literal values. SQL `PREPARE` and `EXECUTE` also route like the statement that they prepare. An `EXECUTE` of a name that the session doesn't hold fails with SQLSTATE `26000`.
+ **Know how a multi-statement query runs.** A simple query with several statements runs as one transaction, as on a standalone Aurora PostgreSQL DB cluster. It holds at most 256 statements. A query with more fails with SQLSTATE `54000`, and none of its statements runs. If its statements reach two member clusters, it fails with SQLSTATE `0A000`, `transactions across member clusters are not supported`.
+ **Use `client_encoding` `UTF8`.** Other values fail with SQLSTATE `22023`. For more information, see [Character sets and collations](databaseclustergroups-character-sets.md).
+ **Set the isolation level for the session or for one transaction.** `SET SESSION CHARACTERISTICS AS TRANSACTION ISOLATION LEVEL` sets the session default. For one transaction, run `SET TRANSACTION ISOLATION LEVEL` after `BEGIN` and before the first routed statement. `DEFERRABLE` is refused with SQLSTATE `0A000`.
+ **Use autocommit for session settings.** Inside a transaction block, a `SET`, `SET LOCAL`, or `RESET` of `client_encoding`, `standard_conforming_strings`, `DateStyle`, `TimeZone`, `IntervalStyle`, or `extra_float_digits` fails with SQLSTATE `25001`. So does a `SET` or `RESET` of `search_path`. `SET LOCAL search_path` works. In a transaction block that runs no routed statement, a `SET` or `RESET` that the routing layer can't check, such as `SET work_mem`, makes the `COMMIT` fail with SQLSTATE `0A000`. A driver that opens a transaction before each statement, such as psycopg 3 with autocommit off, must use autocommit for these commands.
+ **Expect many catalog reads across member clusters to fail.** Outside a transaction, the routing layer combines the rows of some catalog reads across member clusters, and refuses others with SQLSTATE `0A000`. Many introspection reads of ORMs and drivers are refused this way. Run them in a pinned session or on a direct connection, as the preceding table shows. A pinned session or a direct connection reads one member cluster's catalog, so run each read on every member cluster that it spans. For how the routing layer answers catalog reads, see [Statement compatibility](databaseclustergroups-compatibility.md). For a scaleout table, a read of one catalog table, such as `information_schema.columns`, is answered from one member table only. So a column that you changed on another member table doesn't show. Inside a transaction, a catalog read across member clusters fails with SQLSTATE `0A000`. For the limitations of drivers, ORMs, and tools at preview, see [Limitations at preview for Aurora PostgreSQL](databaseclustergroups-drivers-orms.md#databaseclustergroups-preview-limitations).

------