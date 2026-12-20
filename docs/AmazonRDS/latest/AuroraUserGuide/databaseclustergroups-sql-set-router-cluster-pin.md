

# SET router\_cluster\_pin

**Aurora MySQL:** Pins a session at the routing endpoint of a database cluster group for Aurora to one member cluster, or clears the pin. Session pinning is a standard way to work with one member cluster through the routing endpoint, alongside routing: a pinned session passes its statements through, including DDL, administrative statements, and catalog reads.

**Aurora PostgreSQL:** Pins a session at the routing endpoint of a database cluster group for Aurora to one member cluster and one of its databases, or clears the pin. A pinned session passes its statements through to that member cluster, including DDL, administrative statements, and catalog reads.

## Description
<a name="databaseclustergroups-sql-set-router-cluster-pin-description"></a>

**Aurora MySQL:** The routing layer passes the statements of a pinned session through to the pinned member cluster unchanged, and intercepts only `SET SESSION router_cluster_pin`. Any statement that the member cluster accepts runs there, including DDL, access control statements, administrative statements, catalog reads, and temporary tables. On Aurora MySQL, this includes XA transactions. Setting the variable to a different target moves the session to another member cluster in one statement, with no reconnection. Clearing the pin returns the session to query routing mode.

**Aurora PostgreSQL:** The routing layer sends the statements of a pinned session to the pinned member cluster without parsing them. It intercepts only `SET` and `SET SESSION` of `router_cluster_pin`, and a standalone `DISCARD ALL`, which also ends the pin. A statement runs there the same way as on a standalone Aurora DB cluster, including `CALL` and `PREPARE TRANSACTION`. Data mappings don't restrict access. The member cluster privileges of the session's role decide what the session can reach.

**Aurora PostgreSQL:** Setting the pin to a different target moves the session to another member cluster in one statement, with no reconnection. Clearing the pin returns the session to query routing mode.

Use a pin when a task needs one member cluster, such as the following tasks:
+ Roll out DDL on each member cluster in turn.
+ Run administrative statements.
+ Read a member cluster's catalog.
+ Reach a member table by its cluster name.

For what a pin is and when to use one, see [Session pinning](databaseclustergroups-sessions.md#databaseclustergroups-session-pinning). For the variable itself, see [router\_cluster\_pin](databaseclustergroups-router-session-variables.md#databaseclustergroups-sysviews-router-cluster-pin).

## Syntax
<a name="databaseclustergroups-sql-set-router-cluster-pin-syntax"></a>

The database part of the target is optional on Aurora MySQL and required on Aurora PostgreSQL, as the parameters describe.

------
#### [ Aurora MySQL ]

```sql
SET SESSION router_cluster_pin = '{{member_cluster_alias}}[@{{cluster_db}}]';

SET SESSION router_cluster_pin = { DEFAULT | '' };
```

------
#### [ Aurora PostgreSQL ]

```sql
SET SESSION router_cluster_pin = '{{member_cluster_alias}}/{{cluster_db}}';

SET SESSION router_cluster_pin = { DEFAULT | '' };
```

------

## Parameters and options
<a name="databaseclustergroups-sql-set-router-cluster-pin-parameters"></a>

The statement takes the following parameters.

{{member\_cluster\_alias}}  
A `member_cluster_alias` value from `dbclustergroup_sys.member_cluster_mappings`. It isn't the DB cluster identifier. Name the target directly. The routing layer refuses a routing function expression as a target. On Aurora MySQL, it also refuses a predicate.

@{{cluster\_db}} (Aurora MySQL) or /{{cluster\_db}} (Aurora PostgreSQL)  
**Aurora MySQL:** A database on that member cluster, by its cluster name, not its router name. On Aurora MySQL, it's optional, and it runs as a `USE` of that database right after the pin.  
**Aurora PostgreSQL:** A database on that member cluster, by its cluster name, not its router name. The separator is `/`, and the database part is required. The pinned session works in this database.

{ DEFAULT \| '' }  
Clears the pin and returns the session to query routing mode.

## Where it runs and required privileges
<a name="databaseclustergroups-sql-set-router-cluster-pin-privileges"></a>

**Aurora MySQL:** Run the statement at the routing endpoint, in a pinned or an unpinned session, outside a transaction. No parameter controls pinning, and the statement needs no privilege for database cluster groups for Aurora: any router user can pin a session. The router user must have a user of the same name on the member cluster, and that member cluster user's grants limit what the session can reach.

**Aurora PostgreSQL:** Run the statement at the routing endpoint, in a pinned or an unpinned session, outside a transaction block. The statement needs no privilege for database cluster groups for Aurora: any router user can pin a session. On the member cluster, the pinned session runs as the role with the router user's name. That role must exist there, and its privileges limit what the session can reach.

## Usage notes
<a name="databaseclustergroups-sql-set-router-cluster-pin-usage"></a>

Keep the following in mind when you use the statement.
+ **Aurora MySQL:** Set and clear a pin with `SET SESSION` or a bare `SET`, as the only statement in the request, with a single-quoted value. Drivers and connection pools can send it in a post-connect hook. The routing layer refuses `SET GLOBAL` and `SET LOCAL` forms.

  **Aurora PostgreSQL:** Set and clear a pin with `SET SESSION` or a bare `SET`, as the only statement in the query, with a single-quoted value. Send it with the simple query protocol. In a session that isn't pinned, a pin sent through the extended query protocol fails with SQLSTATE `0A000`. In a pinned session, the routing layer sends extended query protocol messages to the member cluster without reading them. An unpin or a pin to another member cluster sent through the extended query protocol doesn't change the pin. The pinned member cluster returns SQLSTATE `42704`, `unrecognized configuration parameter "router_cluster_pin"`. The routing layer refuses the `SET LOCAL` form. A pin in the connection's startup options follows the same rules. `RESET router_cluster_pin` doesn't clear a pin and fails with SQLSTATE `42704`. `RESET ALL` doesn't clear it either. To unpin, run `SET SESSION router_cluster_pin = DEFAULT`.
+ **Aurora MySQL:** The routing layer refuses a pin inside an open transaction, while `LOCK TABLES` holds a member cluster, and for an alias that names no member cluster. It refuses the return to query routing mode inside an open transaction and while a change of pin target is in progress. On Aurora MySQL with `autocommit = 0`, the first read or write opens a transaction, so commit or roll back before you pin or unpin.

  **Aurora PostgreSQL:** The routing layer refuses a pin, a change of pin, and an unpin inside a transaction block, and the refusal aborts the transaction. Run `ROLLBACK`, and then repeat the command.
+ **Aurora MySQL:** When you pin, the routing layer replays the session state on the member cluster. The replay starts with a `USE` of the database that the pin names, or of the session's current database when the pin names none. If that database doesn't exist on the member cluster, or your member cluster user can't use it, the routing layer refuses the pin. The session stays as it was. The rest of the replay, such as session variables and prepared statements, doesn't decide whether the pin succeeds. If the member cluster rejects one of those statements, the pin still takes effect and returns OK. A `SHOW WARNINGS` right after the pin shows the member cluster's error. The member cluster doesn't run the statements after the rejected one in the replay, including your prepared statements, and including starting values such as `SET NAMES` and `autocommit` when they come after it. After you pin, set the session variables that your application depends on and prepare your statements again.

  **Aurora PostgreSQL:** When you pin, the routing layer translates the session's `search_path` to the schema names on the member cluster. It prepares each SQL-level prepared statement again on the member cluster. A prepared statement that targets another member cluster fails at `EXECUTE` with SQLSTATE `22P02`.
+ **Aurora MySQL:** A pinned session uses cluster names. Name the cluster database in the pin, as in `'{{alias}}@{{cluster_db}}'`, because the pin runs `USE` of that name on the member cluster. Router names and scaleout table names don't resolve on the member cluster. A text prepared statement (`PREPARE`) from before the pin works in the pinned session when the tables it uses are on the pinned member cluster, because the routing layer prepares it again there with the cluster names. If any table it uses is on another member cluster, running it in the pinned session returns an error. Server-side prepared statements, which most drivers use, aren't prepared again. Running one that you prepared before the pin, or before a later pin change, returns error 1235. Prepare it again in the new pin state.

  **Aurora PostgreSQL:** A pinned session uses cluster names, because the routing layer doesn't resolve names in it. Router names and scaleout table names don't resolve on the member cluster.
+ Writes to a scaleout table's member table through a pin bypass routing. Keep each row on the member cluster that its key maps to.
+ **Aurora MySQL:** A pinned session forwards a statement on a `dbclustergroup_sys` table, and every `SCALEOUT` statement, to the member cluster, where the statement fails. Clear the pin to change data mappings, routing functions, or scaleout tables.

  **Aurora PostgreSQL:** A pinned session sends a statement on a `dbclustergroup_sys` table, and every scaleout table or routing function statement, to the member cluster. Clear the pin to change data mappings, routing functions, or scaleout tables.
+ **Aurora PostgreSQL:** A pinned session sends `PREPARE TRANSACTION` to the member cluster. After it, the session can unpin. The prepared transaction stays on that member cluster. To end it, pin to that member cluster again or connect to its endpoint, and run `COMMIT PREPARED` or `ROLLBACK PREPARED`. Query routing mode refuses these statements with SQLSTATE `0A000`.
+ On Aurora MySQL, the state of an open XA transaction decides whether the session can unpin. After `XA START` or `XA END`, the routing layer refuses the unpin with error 1179. After `XA PREPARE` or `XA COMMIT ... ONE PHASE`, it allows the unpin. A prepared XA transaction stays prepared on the member cluster after the unpin, and `XA RECOVER` there lists it. Query routing mode refuses XA statements with error 1235. To end the prepared transaction, pin to that member cluster again or connect to its endpoint, and run `XA COMMIT` or `XA ROLLBACK`.
+ **Aurora MySQL:** Temporary tables, session variables, and other session state persist while the session is pinned, and temporary objects don't block the return to query routing mode.

  **Aurora PostgreSQL:** Unpinning ends the member cluster session that the pin used. Temporary tables and other session objects that you made while pinned are dropped when you unpin. Session settings that you change while pinned, including a role that you set with `SET ROLE`, stay in effect after the unpin. To clear that role change, run `RESET ROLE` before you unpin.
+ **Aurora PostgreSQL:** If you set a `client_encoding` other than UTF8 while pinned, you can't unpin or pin to another member cluster. Set it back to UTF8 first.
+ **Aurora PostgreSQL:** `RESET ALL` runs on the member cluster and doesn't clear the pin. `DISCARD ALL` runs on the member cluster and then clears the pin when you send it alone, with the simple query protocol, outside a transaction block. In other cases, the routing layer sends `DISCARD ALL` to the pinned member cluster and the session stays pinned. Only an unpin, a new pin, or `DISCARD ALL` changes the pin.
+ A data mapping change doesn't move or end a pinned session. The new mapping applies the next time the session pins.
+ **Aurora MySQL:** If the member cluster connection fails, the routing layer doesn't reconnect or restore the session state. Reconnect, and then pin again.

  **Aurora PostgreSQL:** If the member cluster connection fails, the routing layer ends the client connection with SQLSTATE `57P01`. Reconnect, and then pin again.

**Aurora MySQL:** A pinned session can't read its own pin target, because it forwards every statement to the member cluster, including a read of `@@router_cluster_pin`. On Aurora MySQL, read the pin from another session at the routing endpoint that isn't pinned. In `dbclustergroup_sys.router_processlist`, the `pin_status` column shows whether each session is pinned, and `member_cluster_alias` shows the member cluster. Note the session's `CONNECTION_ID()` before it pins, because in a pinned session the member cluster answers `CONNECTION_ID()` with its own ID. See [Process list: router\_processlist and router\_stat\_activity](databaseclustergroups-sysviews-router-processlist.md).

**Aurora PostgreSQL:** `SHOW router_cluster_pin` doesn't confirm a pin. In a pinned session, it goes to the member cluster, which doesn't know the parameter. To confirm the member cluster, run a function of the member cluster in the pinned session, for example `SELECT aurora_db_instance_identifier();`.

## Examples
<a name="databaseclustergroups-sql-set-router-cluster-pin-examples"></a>

------
#### [ Aurora MySQL ]

The following example pins the session to `cluster_b` with a database named by its cluster name, reads a member table and the member cluster's catalog, and clears the pin.

```sql
SET SESSION router_cluster_pin = 'cluster_b@app';
SHOW CREATE TABLE app.orders_m5;
SELECT table_name FROM information_schema.tables WHERE table_schema = 'app';
SET SESSION router_cluster_pin = DEFAULT;
```

------
#### [ Aurora PostgreSQL ]

The following example pins the session to `member-b` with a database named by its cluster name. It then reads a member table and the member cluster's catalog, and clears the pin. Run it from `psql` or another client that sends simple queries.

```sql
SET SESSION router_cluster_pin = 'member-b/db';
SELECT * FROM app.orders_s2 WHERE order_id = 7;
SELECT table_name FROM information_schema.tables WHERE table_schema = 'app';
SET SESSION router_cluster_pin = DEFAULT;
```

------

To roll out DDL on each member cluster through a pin, see [Running DDL through a session pin](databaseclustergroups-schema-changes.md#databaseclustergroups-pin-ddl).

## Errors
<a name="databaseclustergroups-sql-set-router-cluster-pin-errors"></a>

The statement can return the following errors. For all session errors, see [Session and transaction errors](databaseclustergroups-errors-sessions.md).

------
#### [ Aurora MySQL ]


| Aurora MySQL | Meaning | 
| --- | --- | 
| [64004](databaseclustergroups-errors-sessions.md) (42000) | Member cluster '<alias>' doesn't exist: the value isn't a known member cluster alias. | 
| [1231](databaseclustergroups-errors-sessions.md) (42000) | The router\_cluster\_pin value must be a quoted string, The router\_cluster\_pin variable takes a single value, or Member cluster and database name must both be non-empty: the value isn't a single-quoted string, assigns more than one value, has an empty alias or database part. A pinned session that unpins or pins to another member cluster while a character set or collation variable holds a value that the routing layer doesn't support also gets 1231, with The <variable> variable is '<value>', which ... SET it to '<supported value>' on the pinned session and retry the unpin (or re-pin). | 
| [1192](databaseclustergroups-errors-sessions.md) (HY000) | The session is not pinned, A pin is already in progress, or The session holds table locks. UNLOCK TABLES first. | 
| [1235](databaseclustergroups-errors-sessions.md) (42000) | You sent the pin together with another statement or assignment, or named a routing function expression. Send the pin or unpin as the only statement in the request. On Aurora MySQL, a pin to the member cluster that the session is already pinned to also returns this error, with Changing the database without a pinning destination is not allowed, when it names a different database part, or adds or drops the database part. Repeating the same pin succeeds and changes nothing. To change the database on the pinned member cluster, run USE, or unpin and pin again. | 
| [1228](databaseclustergroups-errors-sessions.md) (HY000) | A SET GLOBAL or SET LOCAL form of the pin. A SET @@GLOBAL.router\_cluster\_pin assignment returns 1235 instead. Use SET SESSION or a bare SET. | 
| [1179](databaseclustergroups-errors-sessions.md) (25000) | You are not allowed to pin in a transaction. COMMIT or ROLLBACK first. An unpin returns the same message with unpin in place of pin. The open transaction stays as it was. Run COMMIT or ROLLBACK first. | 
| [1429](databaseclustergroups-errors-sessions.md) (HY000) | The member cluster is unreachable, or Internal routing error when the pin couldn't be committed. The routing layer refuses the pin, and the previous pin stays in effect. | 
| [3170](databaseclustergroups-errors-sessions.md) (HY000) | The member cluster is not accepting new sessions. Retry later. The routing layer refuses the pin, and the previous pin stays in effect. | 
| [1049](databaseclustergroups-errors-sessions.md) (42000) | Unknown database '<db>', or The member cluster rejected the pin: the named database doesn't exist on the target member cluster, or the member cluster refused the pin. When the member cluster user has no access to the database, the member cluster's own error, such as 1044, is returned instead. The routing layer refuses the pin, and the previous pin stays in effect. | 
| [1045](databaseclustergroups-errors-sessions.md) (28000) | The member cluster has no user with the router user's name. The routing layer refuses the pin, and the previous pin stays in effect. | 
| [1162](databaseclustergroups-errors-sessions.md) (42000) | The session state is too large to replay on the target. | 

------
#### [ Aurora PostgreSQL ]


| SQLSTATE | Meaning | 
| --- | --- | 
| 42704 | member cluster "<alias>" doesn't exist: the value isn't a known member cluster alias. | 
| 22023 | the pin must name a database as 'member\_cluster/database': the value has no / and database part. The routing layer checks this before it looks up the alias. | 
| 22023 | routing-function member cluster "<expr>" is not supported: the value is a routing function expression. Name the member cluster alias. | 
| 22023 | the session is not pinned: you cleared the pin of a session that isn't pinned. | 
| 55P03 | a pin is already in progress: another pin of the session is still in progress. | 
| 42601 | a pinning command must be the only statement in the query: you sent the pin together with another statement. Send the pin or unpin as the only statement in the query. | 
| 0A000 | pinning a session is not supported through the extended query protocol: send the pin or unpin with the simple query protocol. | 
| 42704 | unrecognized configuration parameter "router\_cluster\_pin": you tried to unpin the session, or pin it to another member cluster, through the extended query protocol. The session stays pinned to the same member cluster. Use the simple query protocol instead. | 
| 22023 | "router\_cluster\_pin" may only be set at session scope: a SET LOCAL form of the pin. Use SET SESSION or a bare SET. | 
| 25001 | not allowed to pin in a transaction block, with the hint Commit or roll back the transaction first. An unpin returns the same message with unpin in place of pin. The error aborts the transaction. Run ROLLBACK, and then repeat the command. | 
| HV00N | the member cluster is unreachable: the member cluster has no healthy endpoint. The routing layer refuses the pin, and the session stays as it was. | 
| HV014 | the member cluster is not accepting new sessions: the member cluster is at its session limit. The routing layer refuses the pin. Retry later. | 
| 3D000 | database "<cluster\_db>" does not exist: the database part names no database on that member cluster. The routing layer refuses the pin. Use the cluster name of the database. | 
| 22023 | <variable> is "<value>", which this version of Aurora database cluster group doesn't support, with the hint Set it to <value> on the pinned session and retry the unpin., or Set it to <value> on the pinned session and retry the re-pin. for a pin to another member cluster: the session unpins or pins to another member cluster while client\_encoding isn't UTF8. | 
| 22P02 | invalid input syntax for type integer: "Prepared statement cannot run in the current pin state." at EXECUTE: the prepared statement targets another member cluster. Prepare it again in the new pin state. | 
| 57P01 | The pinned target is unreachable; reconnect and pin again, at severity FATAL: the pinned member cluster connection failed, and the routing layer closed the connection. Reconnect, and then pin again. | 

------

## Related statements
<a name="databaseclustergroups-sql-set-router-cluster-pin-related"></a>

For more information, see the following:
+ **Aurora MySQL:** [SET scaleout\_tables\_preferred\_member](databaseclustergroups-sql-set-scaleout-tables-preferred-member.md)
+ [EXPLAIN](databaseclustergroups-sql-explain.md)