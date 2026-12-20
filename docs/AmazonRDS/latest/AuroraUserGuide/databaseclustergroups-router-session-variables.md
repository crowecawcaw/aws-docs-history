

# Routing layer session variables

**Aurora MySQL:** The routing layer of a database cluster group for Aurora reads the following session variables itself. They aren't member cluster parameters. You set `router_cluster_pin` and `scaleout_tables_preferred_member` in a session at the routing endpoint, with `SET SESSION` or a bare `SET`. To read the session's global connection ID, run `SELECT CONNECTION_ID()` at the routing endpoint. It's the `id` column of [router\_processlist](databaseclustergroups-sysviews-router-processlist.md) and the ID that `KILL` takes. On a member cluster, the connection attribute `_rds_router_connection_id` carries it. To follow a session to its member cluster with this ID, see [Tracing a session or statement across the group](databaseclustergroups-trace-session.md). For how the routing layer handles your other settings, see [Supported system variables and session parameters](databaseclustergroups-system-variables.md).


| Variable | What it does | Default | Privilege | 
| --- | --- | --- | --- | 
| [`router_cluster_pin`](#databaseclustergroups-sysviews-router-cluster-pin) | Pins the session to one member cluster, or returns it to query routing. | Not pinned | None. Any router user can pin. | 
| [`dbclustergroup_explain_routing_details`](#databaseclustergroups-sysviews-explain-routing-details) | Controls the routing layer information in EXPLAIN output. | On | None. Any router user can set it. | 
| [`scaleout_tables_preferred_member`](#databaseclustergroups-sysviews-preferred-member) (Aurora MySQL) | Names the member table that answers catalog reads of a scaleout table. | Not set | None. Any router user can set it. | 

**Aurora PostgreSQL:** The routing layer of a database cluster group for Aurora reads the following session variables itself. They aren't member cluster parameters. You set them in a session at the routing endpoint, with `SET SESSION` or a bare `SET`. To read the session's global connection ID, run `SELECT pg_backend_pid()` at the routing endpoint. It's the ID that `pg_cancel_backend` and `pg_terminate_backend` take. To follow a session to its member cluster with this ID, see [Tracing a session or statement across the group](databaseclustergroups-trace-session.md). For how the routing layer handles your other settings, see [Supported system variables and session parameters](databaseclustergroups-system-variables.md).

**Aurora PostgreSQL:** The variable `scaleout_tables_preferred_member` isn't available on Aurora PostgreSQL. A `SET` or `RESET` of it fails with SQLSTATE `42704`, `unrecognized configuration parameter`. To read the definition of a scaleout table, see [SHOW CREATE SCALEOUT TABLE and aurora\_get\_scaleout\_tabledef](databaseclustergroups-sql-show-create-scaleout-table.md).

These variables aren't part of the group's routing endpoint parameters, which set one value for the whole group. For those parameters, see [Configuring the routing endpoint](databaseclustergroups-group-lifecycle.md#databaseclustergroups-router-endpoint-config). No privilege for database cluster groups for Aurora governs these variables. For the full list of these privileges, see [Routing layer privileges](databaseclustergroups-router-users.md#databaseclustergroups-router-users-privileges).

## router\_cluster\_pin
<a name="databaseclustergroups-sysviews-router-cluster-pin"></a>

**Aurora MySQL:** Use `router_cluster_pin` to pin one session to one member cluster. The routing layer then forwards every statement of the session to that member cluster unchanged, and intercepts only `SET SESSION router_cluster_pin`. For the concept and for when to pin, see [Session pinning](databaseclustergroups-sessions.md#databaseclustergroups-session-pinning). For the statement and its errors, see [SET router\_cluster\_pin](databaseclustergroups-sql-set-router-cluster-pin.md).

**Aurora PostgreSQL:** Use `router_cluster_pin` to pin one session to one member cluster. The routing layer then sends every statement of the session to that member cluster unchanged, except a `router_cluster_pin` command. For the concept and for when to pin, see [Session pinning](databaseclustergroups-sessions.md#databaseclustergroups-session-pinning). For the statement and its errors, see [SET router\_cluster\_pin](databaseclustergroups-sql-set-router-cluster-pin.md).

**Aurora MySQL:** The value names a member cluster by its alias from [member\_cluster\_mappings](databaseclustergroups-sysviews-member-cluster-mappings.md), not by its DB cluster identifier. The database part, where you give one, is the cluster name that you use on a direct connection, not a router name. A pin behaves as follows:

**Aurora PostgreSQL:** The value names a member cluster by its alias from [member\_cluster\_mappings](databaseclustergroups-sysviews-member-cluster-mappings.md), not by its DB cluster identifier. The database part is the cluster name that you use on a direct connection, not a router name. A pin behaves as follows:
+ **Aurora MySQL:** **Privileges.** Any router user can pin, and a pin needs no privilege for database cluster groups for Aurora. A router user that has no user of the same name on a member cluster can't pin to it. The grants of that member cluster user limit what the session can reach.

  **Aurora PostgreSQL:** **Privileges.** Any router user can pin, and a pin needs no privilege for database cluster groups for Aurora. On the member cluster, the pinned session runs as the role with the same name as the router user. That role must exist there, and its privileges limit what the session can reach.
+ **Aurora MySQL:** **Full SQL surface.** A pinned session uses cluster names, and any statement that the member cluster accepts runs there. This includes DDL, access control statements, administrative statements, and catalog reads. To roll out a schema change this way, see [Running DDL through a session pin](databaseclustergroups-schema-changes.md#databaseclustergroups-pin-ddl).

  **Aurora PostgreSQL:** **Full SQL surface.** A pinned session uses cluster names, and any statement that the member cluster accepts runs there. This includes DDL, access control statements, and catalog reads. To roll out a schema change this way, see [Running DDL through a session pin](databaseclustergroups-schema-changes.md#databaseclustergroups-pin-ddl).
+ **Aurora MySQL:** **Transactions.** You can't pin inside an open transaction. Setting the variable to a different target moves the session to another member cluster in one statement, with no reconnection.

  **Aurora PostgreSQL:** **Transactions.** You can't pin inside a transaction block. The statement fails with SQLSTATE `25001`, `not allowed to pin in a transaction block`, with the hint `Commit or roll back the transaction first.` The error aborts the transaction, so run `ROLLBACK`, and then repeat the command. Setting the variable to a different target moves the session to another member cluster in one statement, with no reconnection.
+ **Aurora MySQL:** **Returning to query routing.** Set the variable to `DEFAULT` or to an empty string. The routing layer refuses the return inside an open transaction, while a change of pin target is in progress, and for `SET GLOBAL` or `SET LOCAL` instead of `SET SESSION`. Temporary objects on the member cluster don't block the return.

  **Aurora PostgreSQL:** **Returning to query routing.** Set the variable to `DEFAULT` or to an empty string. The routing layer refuses the return inside a transaction block (`25001`), while another pin is in progress (`55P03`), and for `SET LOCAL` (`22023`, `"router_cluster_pin" may only be set at session scope`). An unpin of a session that isn't pinned fails with SQLSTATE `22023`, `the session is not pinned`. If you set a `client_encoding` other than UTF8 while pinned, set it back to UTF8 before you unpin.
+ **Aurora MySQL:** **Names aren't converted.** `USE` keeps its value when a session pins or unpins, so a name that resolved through the routing layer doesn't resolve on the member cluster. A prepared statement on a table that the routing layer reached by router name returns an error when you run it in the pinned session.

  **Aurora PostgreSQL:** **Names aren't converted.** The routing layer doesn't rewrite the statements of a pinned session, so write cluster names. When the session pins, the routing layer translates `search_path` to the schema names on the member cluster. A prepared statement that targets another member cluster fails when you run it in the pinned session. For the details, see [Usage notes](databaseclustergroups-sql-set-router-cluster-pin.md#databaseclustergroups-sql-set-router-cluster-pin-usage).
+ **Aurora MySQL:** **Scaleout tables and group statements.** A pinned session can't name a scaleout table, and reaches its rows only through the member tables. The session forwards statements on `dbclustergroup_sys` and the `SCALEOUT` statements to the member cluster, where they fail. Make mapping and scaleout changes in an unpinned session.

  **Aurora PostgreSQL:** **Scaleout tables and group statements.** A pinned session sends statements on `dbclustergroup_sys` and the scaleout table statements to the member cluster, so the routing layer doesn't run them. Make mapping and scaleout changes in an unpinned session.
+ **Aurora MySQL:** **Doesn't follow your data.** A data mapping change doesn't move or end a pinned session. The new mapping takes effect the next time the session pins.

  **Aurora PostgreSQL:** **Doesn't follow your data.** A pinned session doesn't resolve table names through the data mappings. A data mapping change doesn't move it, and it stays on the pinned member cluster.
+ **Aurora MySQL:** **Lost member connection.** If the member cluster connection fails, the routing layer doesn't reconnect or restore session state. Reconnect, then pin again.

  **Aurora PostgreSQL:** **Lost member connection.** If the pinned member cluster connection is lost, the routing layer ends the session with SQLSTATE `57P01`, `The pinned target is unreachable; reconnect and pin again`, and closes the connection. Reconnect, then pin again.
+ **Aurora MySQL:** **Connection pools.** Because the pin is a standard `SET` statement, drivers and connection pools send it unchanged, including in a post-connect hook. `RESET` doesn't release a pin, so clear the pin before you return a connection to a pool. For more information, see [Connection pools and session pins](databaseclustergroups-connection-management.md#databaseclustergroups-bp-pools-and-session-pins).

  **Aurora PostgreSQL:** **Connection pools.** Because the pin is a standard `SET` statement, drivers and connection pools send it unchanged. `RESET ALL` doesn't release a pin. In a pinned session, it runs on the member cluster. `DISCARD ALL` runs on the member cluster and then ends the pin. It ends the pin only when you send it alone, through the simple query protocol, outside a transaction block. Clear the pin before you return a connection to a pool. For more information, see [Connection pools and session pins](databaseclustergroups-connection-management.md#databaseclustergroups-bp-pools-and-session-pins).

**Syntax**

------
#### [ Aurora MySQL ]

```sql
SET SESSION router_cluster_pin = { '{{alias}}' | '{{alias}}@{{database}}' | DEFAULT | '' };
```

------
#### [ Aurora PostgreSQL ]

```sql
SET SESSION router_cluster_pin = { '{{alias}}/{{database}}' | DEFAULT | '' };
```

------

**Aurora MySQL:** The value is a single-quoted string, and the `SET` must be the only statement in the query.

**Aurora PostgreSQL:** The value is a single-quoted string. The `SET` must be the only statement in the query, or it fails with SQLSTATE `42601`. Send it with the simple query protocol. Through the extended query protocol, it fails with SQLSTATE `0A000`, `pinning a session is not supported through the extended query protocol`.

**Aurora MySQL:** The target is `'{{alias}}'` or `'{{alias}}@{{database}}'`. The database part is optional, and it runs as a `USE` of that database on the member cluster right after the session pins.

**Aurora PostgreSQL:** The target is `'{{alias}}/{{database}}'`. The separator is `/`, and the database part is required. Without it, the statement fails with SQLSTATE `22023`.
+ **Aurora MySQL:** With `autocommit = 0`, the first statement opens a transaction, so commit or roll back before you pin or unpin.

  **Aurora PostgreSQL:** A driver that opens a transaction before each statement, such as psycopg 3 with autocommit off, must use autocommit to pin or unpin.
+ **Aurora MySQL:** A pinned session keeps one member cluster connection, so temporary tables and session variables persist between statements. Unpinning returns the session to query routing in the state that it held before the pin. In query routing mode, you can't pin while the session holds locks from `LOCK TABLES`; run `UNLOCK TABLES` first. In a pinned session, unpinning closes the member cluster session and releases its table locks.

  **Aurora PostgreSQL:** A pinned session keeps one member cluster connection, so temporary tables and session settings persist between statements. Unpinning ends the member cluster session that the pin used. Temporary tables and other session objects that you made while pinned are dropped when you unpin. Parameter values set in the pinned session persist.
+ **Aurora PostgreSQL:** An unknown alias fails with SQLSTATE `42704`, `member cluster "<alias>" doesn't exist`. If the member cluster has no healthy endpoint, the pin fails with SQLSTATE `HV00N`, `the member cluster is unreachable`. If the member cluster is at its session limit, the pin fails with SQLSTATE `HV014`, `the member cluster is not accepting new sessions`. In each case, the session stays as it was.
+ **Aurora MySQL:** A pin replays the session's state on the target member cluster, including its current database. If that database doesn't exist there, the routing layer refuses the pin and the session stays as it was. Pin with `'{{alias}}@{{database}}'`, or pin with no database selected.
+ **Aurora MySQL:** A pinned session runs `SHOW PROCESSLIST`, XA transactions, temporary tables, and `KILL` of that member cluster's sessions.

  **Aurora PostgreSQL:** A pinned session runs that member cluster's `pg_stat_activity`, its catalog, temporary tables, and `pg_cancel_backend` of that member cluster's sessions.
+ **Aurora MySQL:** XA statements run only in a pinned session. While an XA transaction is active, after `XA START`, or idle, after `XA END`, the session can't unpin and gets error 1179. After `XA PREPARE` or `XA COMMIT ... ONE PHASE`, it can. A prepared XA transaction stays on the member cluster after the unpin, and `XA RECOVER` there lists it. To end it, pin to that member cluster again or connect to it directly, and run `XA COMMIT` or `XA ROLLBACK`.

  **Aurora PostgreSQL:** At the routing endpoint, two-phase commit statements run only in a pinned session. In query routing mode, `PREPARE TRANSACTION`, `COMMIT PREPARED`, and `ROLLBACK PREPARED` fail with SQLSTATE `0A000`, for example `PREPARE TRANSACTION is not supported in routing mode`. After `PREPARE TRANSACTION`, the session can unpin. The prepared transaction stays on the member cluster. To end it, pin to that member cluster again or connect to it directly, and run `COMMIT PREPARED` or `ROLLBACK PREPARED`.
+ **Aurora MySQL:** To check whether a session is pinned, read `pin_status` in [router\_processlist](databaseclustergroups-sysviews-router-processlist.md).

  **Aurora PostgreSQL:** To check which member cluster a pinned session reaches, run a member cluster function in the session, such as `SELECT aurora_db_instance_identifier()`.

------
#### [ Aurora MySQL ]

The following statement pins the session to member cluster `member-b` and selects the database `app` there, by its cluster name.

```sql
SET SESSION router_cluster_pin = 'member-b@app';
```

------
#### [ Aurora PostgreSQL ]

The following statement pins the session to member cluster `member-b` and its database `app_db`, by its cluster name.

```sql
SET SESSION router_cluster_pin = 'member-b/app_db';
```

------

Either of the following statements returns the session to query routing.

```sql
SET SESSION router_cluster_pin = DEFAULT;
SET SESSION router_cluster_pin = '';
```

**Aurora MySQL:** A session can't read its own pin. On Aurora MySQL, `SELECT @@router_cluster_pin` returns `NULL` in query routing mode. A pinned session sends the statement to its member cluster, which returns error `1193`, and a read of `router_processlist` in a pinned session also goes to the member cluster. To see whether a session is pinned, read `pin_status` in [router\_processlist](databaseclustergroups-sysviews-router-processlist.md) from another session.

**Aurora PostgreSQL:** A session can't read its own pin. The routing layer doesn't store the pin as a setting, so `SHOW router_cluster_pin` doesn't confirm it. In a pinned session, the statement goes to the member cluster, which doesn't know the variable. To confirm the member cluster, use `SELECT aurora_db_instance_identifier()` in the pinned session.

## dbclustergroup\_explain\_routing\_details
<a name="databaseclustergroups-sysviews-explain-routing-details"></a>

**Aurora MySQL:** `dbclustergroup_explain_routing_details` is a Boolean that controls the routing layer information in `EXPLAIN` output. When it's on, which is the default, `EXPLAIN` at the routing endpoint adds the routing layer's details. On Aurora MySQL, a `TRADITIONAL` plan (the default format) starts with one routing row, with `id` 0, `select_type` `ROUTER`, `table` `router`, and the details in `Extra`; `FORMAT=JSON`, `FORMAT=TREE`, and `EXPLAIN ANALYZE` carry no routing details. When it's off, `EXPLAIN` returns only the member cluster's plan. For `EXPLAIN` at the routing endpoint, see [EXPLAIN](databaseclustergroups-sql-explain.md).

**Aurora PostgreSQL:** `dbclustergroup_explain_routing_details` is a Boolean that controls the routing layer information in `EXPLAIN` output. When it's on, which is the default, `EXPLAIN` in the `TEXT` format adds a block after the member cluster's plan. The block starts after a blank line with the header `-- Router Details --`. Its fields, such as `Routing Classification:` and `Target Member Clusters:`, appear only when they apply. `EXPLAIN` with `FORMAT JSON`, `FORMAT XML`, or `FORMAT YAML` carries no routing details. When the variable is off, the routing layer leaves out the block. For `EXPLAIN` at the routing endpoint, see [EXPLAIN](databaseclustergroups-sql-explain.md). Read the value with `SHOW dbclustergroup_explain_routing_details`.

On Aurora MySQL, a plan in the `TRADITIONAL` format also carries a routing row, so a tool that reads the plan by row position reads that row too. Turn the details off for such a tool. The following statement turns the details off for the session.

**Aurora PostgreSQL:** A tool that parses `TEXT` plans also reads the routing block. Turn the details off for such a tool. The following statement turns the details off for the session.

------
#### [ Aurora MySQL ]

```sql
SET SESSION dbclustergroup_explain_routing_details = OFF;
```

------
#### [ Aurora PostgreSQL ]

```sql
SET SESSION dbclustergroup_explain_routing_details = off;
```

------

**Aurora MySQL:** The default is `ON`. On Aurora MySQL, change it with `SET [SESSION] dbclustergroup_explain_routing_details = { ON | OFF | 1 | 0 | DEFAULT }` as the only assignment in the statement, outside a transaction. `DEFAULT` turns the details back on. `SET GLOBAL` is refused, and a `SET` inside a transaction or with `autocommit = 0` returns error 1766. Read the value with `SELECT @@dbclustergroup_explain_routing_details`.

**Aurora PostgreSQL:** The default is `on`. The variable takes a Boolean value or `DEFAULT`, and `DEFAULT` or `RESET` turns the details back on. Another value fails with SQLSTATE `22023`, `parameter "dbclustergroup_explain_routing_details" requires a Boolean value`. A change inside a transaction block fails with SQLSTATE `25001`, `this parameter can only be set at session level`. In a pinned session, the `SET` goes to the member cluster, which rejects the unknown name.

## scaleout\_tables\_preferred\_member
<a name="databaseclustergroups-sysviews-preferred-member"></a>

**Aurora MySQL only.** Use `scaleout_tables_preferred_member` to describe a scaleout table at the routing endpoint. A scaleout table has no table of its own on a member cluster, so its rows live in several member tables. The variable names the member table that answers `SHOW CREATE TABLE`, `SHOW COLUMNS`, `SHOW INDEX`, and `DESCRIBE` of the scaleout table. If it isn't set, or names a table that isn't a member of the scaleout table, these statements return error 1146. For the concept, see [Scaleout tables and routing functions](databaseclustergroups-scaleout-tables.md). For the accepted values and errors, see [SET scaleout\_tables\_preferred\_member](databaseclustergroups-sql-set-scaleout-tables-preferred-member.md).

**Aurora PostgreSQL:** The `scaleout_tables_preferred_member` variable isn't available on Aurora PostgreSQL, and setting it fails with SQLSTATE `42704`.

**Aurora MySQL:** Name the scaleout table alone, with no database. Name the member table by the router table name that its data mapping gives it, with its router database name, not by its cluster name. Separate entries for several scaleout tables with commas. The catalog reads answer from one member table at a time, so they can't show differences between member tables. Compare member tables on the member clusters directly.

```sql
SET SESSION scaleout_tables_preferred_member = '{{scaleout_table}}:{{router_db}}.{{router_table}}[,...]';
```

**Aurora MySQL:** The following statements answer catalog reads of `app.orders` from member table `app.orders_m3`.

```sql
SET SESSION scaleout_tables_preferred_member = 'orders:app.orders_m3';
SHOW CREATE TABLE app.orders;
```

**Aurora MySQL:** The following statement sets member tables for two scaleout tables.

```sql
SET SESSION scaleout_tables_preferred_member = 'orders:app.orders_m3,items:app.items_m3';
```