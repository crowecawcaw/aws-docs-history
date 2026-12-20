

# Process list: router\_processlist and router\_stat\_activity

**Aurora MySQL:** The process list of a database cluster group for Aurora has one row for each session at the routing endpoint. It's the table `dbclustergroup_sys.router_processlist`.

**Aurora PostgreSQL:** The process list of a database cluster group for Aurora is the view `pg_catalog.router_stat_activity`. It has one row for each session at the routing endpoint, and one row for each member cluster session that the session holds. Those member cluster rows stay after a pin or an unpin, so they don't show where the session runs now.

## Purpose
<a name="databaseclustergroups-sysviews-router-processlist-purpose"></a>

Use the process list to see who is connected through the routing endpoint, what each session runs, and which member cluster each session reaches. It shows the sessions of every routing-layer instance in the group that answers within 2 seconds. An instance that doesn't answer adds no rows. The query still succeeds, and it returns a warning that some rows are missing. For Aurora MySQL, run `SHOW WARNINGS` after the query to check. The process list is read-only.

The process list shows routing endpoint sessions only. Direct connections to a member cluster's endpoint, such as maintenance scripts, batch jobs, and schema tools, appear only on that member cluster. To see the member cluster side of a session, read the session list on the member cluster: the process list for Aurora MySQL, or `pg_stat_activity` for Aurora PostgreSQL. To follow one session to its member cluster sessions, see [Tracing a session or statement across the group](databaseclustergroups-trace-session.md).

**Aurora MySQL:** Any router user sees their own sessions, with the user, host, and statement text of each. To see the sessions of other router users, you need `dbclustergroup_process_admin`.

**Aurora PostgreSQL:** Any router user can read the view. Without `dbclustergroup_process_admin`, the routing endpoint session rows of other router users show `usename`, `pid`, `datname`, and `application_name`, but `state` is `NULL` and `query` shows `<insufficient privilege>`. The `query` column of member cluster session rows is `NULL` for every router user.

## Columns and example queries
<a name="databaseclustergroups-sysviews-router-processlist-columns"></a>

**Aurora MySQL:** The table is `dbclustergroup_sys.router_processlist`. At the routing endpoint, `SHOW PROCESSLIST` and `SHOW FULL PROCESSLIST` don't read this table and return error 1235, so query this table instead. In a session pinned with `router_cluster_pin`, `SHOW PROCESSLIST` returns the process list of the pinned member cluster, not the routing layer's sessions.

**Aurora PostgreSQL:** The view is `pg_catalog.router_stat_activity`. Write the name with its schema. At the routing endpoint, `pg_stat_activity` fails with SQLSTATE `0A000`, so query this view instead. In a session pinned with `router_cluster_pin`, a read of `pg_stat_activity` goes to the pinned member cluster and shows its sessions.

**Columns**

**Aurora MySQL:** The table has the following columns.

**Aurora PostgreSQL:** The view has four columns of its own, followed by the standard `pg_stat_activity` columns in Aurora PostgreSQL order. The routing layer fills the following columns.


| Column | Type | Description | `router_session_id` (Aurora PostgreSQL) | `int4` | On a member cluster session row, the global connection ID of the routing endpoint session that holds it. `NULL` on a routing endpoint session row. | 
| --- | --- | --- | --- | --- | --- | 
| id (Aurora MySQL) | BIGINT | The global connection ID of the session: a 32-bit positive integer that is unique across the group. It stays with the session for its whole life, and it's the ID that KILL takes. | 
| pid (Aurora PostgreSQL) | int4 | On a routing endpoint session row, the global connection ID of the session, which is unique across the group. NULL when the ID doesn't fit in 32 bits, and on member cluster session rows. | 
| user (Aurora MySQL) | VARCHAR | The router user. | 
| usename (Aurora PostgreSQL) | text | The router user. Set on both kinds of row. | 
| host (Aurora MySQL) | VARCHAR | The client host, without a port. | 
| db (Aurora MySQL) | VARCHAR | The default database of the session, as in SHOW PROCESSLIST. | 
| datname (Aurora PostgreSQL) | text | The database of the session. | 
| command (Aurora MySQL) | VARCHAR | Query or Sleep. | 
| time (Aurora MySQL) | BIGINT | The time in seconds that the session has been in its current state, as in SHOW PROCESSLIST. The timer restarts when the statement moves from ROUTING to EXECUTING. | 
| state (Aurora MySQL) | VARCHAR | IDLE, ROUTING while the routing layer parses and routes the statement, or EXECUTING after it sends the statement to a member cluster. | 
| state (Aurora PostgreSQL) | text | active or idle. The view doesn't show idle in transaction or lock waits. | 
| info (Aurora MySQL) | VARCHAR | The statement that the session runs, up to 1,024 bytes, with each password replaced by <secret>. Other literal values are shown as sent. NULL when the session is idle, or when the routing layer can't check a pinned session's text for credentials. | 
| query (Aurora PostgreSQL) | text | The session's current or last statement, up to its first 1,023 bytes. The text stays after the session goes idle. | 
| member\_cluster\_alias (Aurora MySQL) | VARCHAR | The member cluster that the session is bound to. | 
| member\_cluster\_alias (Aurora PostgreSQL) | text | The member cluster of a member cluster session row. NULL on a routing endpoint session row. | 
| query\_trace\_id (Aurora PostgreSQL) | text | Always NULL. Don't use it to match sessions. To match routed sessions, use usename and application\_name. To follow a session to its member cluster sessions, see [Tracing a session or statement across the group](databaseclustergroups-trace-session.md). | 
| router\_session\_mode (Aurora PostgreSQL) | text | Always NULL. | 
| pin\_status (Aurora MySQL) | VARCHAR | Pinned or Unpinned. | 
| application\_name (Aurora PostgreSQL) | text | The application name of a routing endpoint session. | 

**Aurora PostgreSQL:** The columns `datid`, `usesysid`, `client_addr`, `client_hostname`, `client_port`, `backend_start`, `xact_start`, `query_start`, `state_change`, `wait_event_type`, `wait_event`, `backend_xid`, `backend_xmin`, `query_id`, `leader_pid`, and `backend_type` are always `NULL`. To read timing and wait information, read `pg_stat_activity` on the member cluster.

**Aurora PostgreSQL:** A member cluster session row carries only `usename`, `router_session_id`, and `member_cluster_alias`. To list the member cluster sessions of one routing endpoint session, filter on `router_session_id` with the session's `pid`.

**Where to query it**

**Aurora MySQL:** Query the table at the routing endpoint, in an unpinned session. In a pinned session, the member cluster's own process list answers instead. Filter the table with a `WHERE` clause. For the shapes that every system table accepts, see [Filters the system tables accept](databaseclustergroups-system-views.md#databaseclustergroups-sysviews-filters).

**Aurora PostgreSQL:** Query the view at the routing endpoint, in an unpinned session. Filter the view with a `WHERE` clause that compares a column with a literal value. `ORDER BY`, `GROUP BY`, and `DISTINCT` fail with SQLSTATE `0A000` and a message that names the clause, for example `ORDER BY is not supported on this table`. `LIMIT {{n}}` and `LIMIT {{n}} OFFSET {{m}}` work, with integer literals. For the shapes that every system table accepts, see [Filters the system tables accept](databaseclustergroups-system-views.md#databaseclustergroups-sysviews-filters).

**Aurora MySQL:** In addition to `column = 'value'`, `router_processlist` accepts the comparison operators `!=`, `<>`, `<`, `<=`, `>`, and `>=`, and conditions combined with `AND`, for example `WHERE command = 'Query' AND time >= 60` for statements that have run for a minute or more. Each condition must have a column on the left and a literal value on the right. Unlike the other system tables, `router_processlist` doesn't accept a tuple equality such as `(user, command) = ('app', 'Query')`. The routing layer returns error 1235 for `OR`, `IS NULL`, `LIKE`, `IN`, `BETWEEN`, `NOT`, functions such as `CONNECTION_ID()`, and `ORDER BY`. Like the other system tables, `router_processlist` accepts `LIMIT n`, `LIMIT n OFFSET m`, and `LIMIT m, n`. Its rows have no fixed order, so `OFFSET` doesn't page through it reliably.

**Ending a session**

**Aurora MySQL:** To end a session, run `KILL CONNECTION` with its `id` at the routing endpoint. It ends the session and its member cluster connections. To cancel the running statement and keep the session open, run `KILL QUERY`. You can end your own sessions. To end the sessions of other router users, you need `dbclustergroup_connection_admin`.

**Aurora PostgreSQL:** To end a session, run `SELECT pg_terminate_backend({{pid}})` at the routing endpoint, with the `pid` of its routing endpoint session row. To cancel the running statement and keep the session open, run `SELECT pg_cancel_backend({{pid}})`. Send both calls with the simple query protocol. For the process IDs, the privileges, and the errors, see [Tracing a session or statement across the group](databaseclustergroups-trace-session.md).

**Example queries**

The following query lists every session at the routing endpoint that you can see.

------
#### [ Aurora MySQL ]

```sql
SELECT * FROM dbclustergroup_sys.router_processlist;
```

------
#### [ Aurora PostgreSQL ]

```sql
SELECT * FROM pg_catalog.router_stat_activity;
```

------

**Aurora MySQL:** The following query reads one session, by its literal ID.

**Aurora PostgreSQL:** The following query reads one session and its member cluster sessions, by its literal ID.

------
#### [ Aurora MySQL ]

```sql
SELECT * FROM dbclustergroup_sys.router_processlist WHERE id = 4711;
```

------
#### [ Aurora PostgreSQL ]

```sql
SELECT * FROM pg_catalog.router_stat_activity WHERE pid = 4711;
SELECT * FROM pg_catalog.router_stat_activity WHERE router_session_id = 4711;
```

------

**Aurora MySQL:** The following query lists the open sessions of one router user.

**Aurora PostgreSQL:** The following query lists the sessions of one router user.

------
#### [ Aurora MySQL ]

```sql
SELECT id, user, host, db, command, time
  FROM dbclustergroup_sys.router_processlist
 WHERE user = 'app_user';
```

------
#### [ Aurora PostgreSQL ]

```sql
SELECT pid, usename, datname, state, member_cluster_alias, query
  FROM pg_catalog.router_stat_activity
 WHERE usename = 'app_user';
```

------

## Related topics
<a name="databaseclustergroups-sysviews-router-processlist-related"></a>

For more information, see the following topics:
+ [Tracing a session or statement across the group](databaseclustergroups-trace-session.md)
+ [router\_cluster\_pin](databaseclustergroups-router-session-variables.md#databaseclustergroups-sysviews-router-cluster-pin), the session variable that sets a session pin
+ **Aurora MySQL:** [SHOW, KILL, session functions, and catalog reads](databaseclustergroups-router-answers.md#databaseclustergroups-sysviews-catalog), which includes `SHOW` and `KILL` at the routing endpoint

  **Aurora PostgreSQL:** [SHOW, KILL, session functions, and catalog reads](databaseclustergroups-router-answers.md#databaseclustergroups-sysviews-catalog), which includes `SHOW`, `pg_cancel_backend`, and `pg_terminate_backend` at the routing endpoint
+ [Names, IDs, and consistency](databaseclustergroups-system-views.md#databaseclustergroups-sysviews-ids)