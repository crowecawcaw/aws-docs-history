

# Running queries and transactions through the routing layer

**Aurora MySQL:** Through the routing endpoint of a database cluster group for Aurora, each statement and each transaction runs on one member cluster. A statement that resolves to one member cluster is the normal case and the only path for a write. Writing for a group mostly means giving the routing layer the routing key that it needs, and handling the errors when it can't resolve a statement. Work that must span member clusters runs in your application, one keyed statement at a time. For queries and transactions that span databases, [Aurora DSQL](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/what-is-aurora-dsql.html) is a complementary option. These rules apply to routed sessions. In a pinned session and on a direct connection, a statement runs as on a standalone Aurora DB cluster. For how the routing layer binds a transaction to a member cluster, see [Transactions](databaseclustergroups-sessions.md#databaseclustergroups-transactions). For schema design that places related rows on the same member cluster, see [Designing schemas and queries for one member cluster](databaseclustergroups-schema-design.md).

**Aurora PostgreSQL:** Through the routing endpoint of a database cluster group for Aurora, each statement and each transaction runs on one member cluster. Writing for a group mostly means giving the routing layer the routing key that it needs, and handling the errors when it can't resolve a statement. Work that must span member clusters runs in your application, one keyed statement at a time. These rules apply to routed sessions. A session on a database with a database-level data mapping is relayed to its one member cluster. In a pinned session and on a direct connection, a statement runs as on a standalone Aurora DB cluster. For schema design that places related rows on the same member cluster, see [Designing schemas and queries for one member cluster](databaseclustergroups-schema-design.md).

## Writing keyed statements
<a name="databaseclustergroups-queries-keyed-statements"></a>

**Aurora MySQL:** A statement resolves to one member cluster when every object that it names resolves to the same member cluster. What resolves an object depends on how you placed it, as the following table shows. Name objects by their router names, not by their cluster names.

**Aurora PostgreSQL:** A statement resolves to one member cluster when every object that it names resolves to the same member cluster. What resolves an object depends on how you placed it, as the following table shows. Name objects by their router names, and qualify them with a schema or set `search_path` to the router schema.


| Placement | What resolves the member cluster | 
| --- | --- | 
| A database placed on one member cluster (Aurora MySQL) | The router database name in the data mapping | 
| A database placed on one member cluster (Aurora PostgreSQL) | The router database name that you connect to | 
| A schema placed on one member cluster (Aurora PostgreSQL) | The router schema name in the data mapping | 
| A table placed on one member cluster (Aurora MySQL) | The router table name in the data mapping | 
| A table placed on one member cluster (Aurora PostgreSQL) | The router schema and table names in the data mapping | 
| A scaleout table | The routing key value in the statement | 

**Aurora MySQL:** On a scaleout table, the routing layer reads the routing key value from each statement and refuses a statement with no usable routing key before any member cluster runs it. Only equality and `IN` on literals resolve a key. Under a `COLUMN` routing function, a range or `BETWEEN` also resolves when one `VALUES IN RANGE` collocation holds the whole range. The key must be an integer, `DATE`, `DATETIME`, or `TIMESTAMP` column. Any other range, a pattern match, a null test, an inequality, and a function or arithmetic expression on the key column don't resolve. On a multi-column routing key, every key column must appear. On a table with a database-level or table-level mapping, any predicate routes. For the predicate forms, multi-row writes, and generated IDs, see [Designing statements that route to one member cluster](databaseclustergroups-schema-design.md#databaseclustergroups-bp-designing-for-single-cluster-queries).

**Aurora PostgreSQL:** A data statement on a table in a schema with no data mapping fails with SQLSTATE `42P01`, `relation "<schema>.<table>" does not exist`. In a schema that holds table-level mappings, an unmapped table fails the same way.

**Aurora PostgreSQL:** On a scaleout table, the routing layer reads the routing key value from each statement. It refuses a statement with no usable routing key before any member cluster runs it. The following predicates on the routing key resolve a member cluster:
+ An equality, such as `tenant_id = 42`.
+ An `IN` list, such as `tenant_id IN (42, 43)`, when every value maps to one member cluster.
+ An `= ANY` with an array constructor, such as `tenant_id = ANY(ARRAY[42, 43])`. An `= ANY` with an array string with no cast, such as `'{42,43}'`, also routes. A cast array string or an array bound as one parameter routes on some key types and fails with SQLSTATE `0A000`, `Cannot resolve routing target: insufficient routing information` on others. For the rule by key type, see [Statements that resolve to one member cluster](databaseclustergroups-scaleout-tables.md#databaseclustergroups-how-data-distribution-works).
+ Under a `COLUMN` routing function, a range or `BETWEEN` on an integer key, when one collocation's `VALUES IN RANGE` holds the whole range. A range that isn't inside one collocation fails with SQLSTATE `0A000`. The key must be a `smallint`, `integer`, or `bigint` column. For more information, see [COLUMN](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-functions-column).

**Aurora PostgreSQL:** A range predicate on a key under a `MOD` or `HASH` routing function, and an unsupported operator on a key column, fail with SQLSTATE `0A000`. On a table that a data mapping places, any predicate routes. For the predicate forms, see [Designing statements that route to one member cluster](databaseclustergroups-schema-design.md#databaseclustergroups-bp-designing-for-single-cluster-queries).

In application code, also do the following:
+ **Aurora MySQL:** **Carry the key in lookups, updates, deletes, and locking reads.** Write `WHERE tenant_id = ? AND order_id = ?`, never `WHERE order_id = ?` alone.

  **Aurora PostgreSQL:** **Carry the key in lookups, updates, deletes, and locking reads.** Write `WHERE tenant_id = $1 AND order_id = $2`, never `WHERE order_id = $2` alone.
+ **Aurora MySQL:** **Send key values as plain literals.** The routing layer doesn't evaluate arithmetic or most functions on a key value. Compute values in your application, not in the predicate.

  **Aurora PostgreSQL:** **Send key values as plain literals or bind parameters.** With the extended query protocol, a bound key value routes the same as a literal. The routing layer doesn't compute a key from arithmetic, a function call, or `CASE`, such as `tenant_id = $1 + 1`. It reads a key value under a cast of a literal, such as `'42'::int`. Compute values in your application.
+ **Aurora MySQL:** **Write every insert with a column list.** For an `INSERT ... VALUES` with no column list, the routing layer takes the key from the column position that `ROUTE BY KEY` declares.

  **Aurora PostgreSQL:** **Write every insert with a column list that includes the routing key.** The routing layer refuses an `INSERT` into a scaleout table that gives no routing key value, and the `INSERT` writes nothing. This refusal covers a column list without the key, `DEFAULT VALUES`, and `DEFAULT` as the key value.
+ **Aurora MySQL:** **Group the rows of a multi-row insert by member cluster.** The routing layer rejects a multi-row `INSERT` whose rows resolve to more than one member cluster.
+ **Aurora MySQL:** **Change a row's routing key with a delete and an insert.** The routing layer refuses an `UPDATE` of a routing key value, even when the new value maps to the same member cluster. Delete the row, and then insert it under the new key. Put both in one transaction only when both keys route to the same member cluster.
+ **Aurora MySQL:** **Run statements that name no table in a pinned session or on a member cluster endpoint.** In query routing mode, the routing layer rejects a bare expression such as `SELECT 1+1`, and a stored procedure call under table-level placement, because neither names a table that resolves.
+ **Aurora MySQL:** **Configure ORMs for routing.** Use an identifier that your application generates as the primary key, not a sequence-backed or `AUTO_INCREMENT` column. Check the statements that the ORM sends. For the connection to use for each ORM task, see [Driver and ORM settings](databaseclustergroups-connection-management.md#databaseclustergroups-bp-configuring-drivers).

  **Aurora PostgreSQL:** **Configure ORMs for routing.** Use an identifier that your application generates as the primary key, not an identity or serial column. Each member cluster has its own sequences, so their values repeat across member clusters. For the connection to use for each ORM task, see [Driver and ORM settings](databaseclustergroups-connection-management.md#databaseclustergroups-bp-configuring-drivers).

The following example shows a keyed read and write on the scaleout table `app.orders`, routed by `tenant_id`, and a read that the routing layer refuses.

------
#### [ Aurora MySQL ]

```sql
-- Routes to the member cluster that holds tenant 42
SELECT * FROM app.orders WHERE tenant_id = 42 AND order_id = 7;
INSERT INTO app.orders (tenant_id, order_id, status) VALUES (42, 8, 'new');

-- Refused: no routing key
SELECT * FROM app.orders WHERE order_id = 7;
```

------
#### [ Aurora PostgreSQL ]

```sql
-- Routes to the member cluster that holds tenant 42
SELECT * FROM app.orders WHERE tenant_id = 42 AND order_id = 7;
INSERT INTO app.orders (tenant_id, order_id, status) VALUES (42, 8, 'new');

-- Refused with SQLSTATE 0A000: no routing key
SELECT * FROM app.orders WHERE order_id = 7;
```

------

**Aurora MySQL:** The routing layer refuses a statement that it can't resolve to one member cluster, whether the statement reads or writes. It returns error `1235` (SQLSTATE `42000`) on Aurora MySQL. A refused DDL statement returns a different message, so you can tell whether to change the statement or the connection. For the message of each error, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

**Aurora PostgreSQL:** The routing layer refuses a statement that it can't resolve to one member cluster, whether the statement reads or writes. It returns SQLSTATE `0A000`. The message is similar to one of the following:
+ `no member cluster could be resolved for this query`
+ `Cannot resolve routing target: insufficient routing information`
+ `Queries referencing both Scaleout Tables and Router Tables in the same statement are not supported.`
+ `Statements across member clusters are not supported. Ensure the statement targets a single member cluster.`
+ `transactions across member clusters are not supported`
+ `Queries across member clusters are not supported`

**Aurora PostgreSQL:** Ordinary DDL fails with SQLSTATE `0A000` and a different message, `This operation is not supported in query routing mode. Use the cluster endpoint directly or pin the session to a member cluster.` The different message tells you whether to change the statement or the connection. For all messages, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

**Combining rows from several member clusters**

The routing layer doesn't gather rows from more than one member cluster. To get a result that spans member clusters, do the following.

**To combine rows from several member clusters**

1. In your application, write one query for each member cluster that holds rows that you need.

1. Run each query at the routing endpoint with its routing key, or on that member cluster's own endpoint.

1. In your application, combine the results.

**Joins**

**Aurora MySQL:** A join resolves when every table that it names resolves to the same member cluster. A statement that names a scaleout table and a table with its own data mapping is refused, even when both are on the same member cluster. You meet this rule with placement, not with a rewrite of the query. Place the tables that you join on the same member cluster, or keep them in one collocation group. A collocation group stays together when a data movement job moves it. A join between two scaleout tables routes when the keys of both tables resolve to one member cluster, inside or outside a transaction. A literal routing key predicate on one of the tables is enough. When the keys are on different member clusters, the routing layer refuses the join. Each member cluster enforces foreign keys only between its own tables. For join designs, see [Join patterns](databaseclustergroups-schema-design.md#databaseclustergroups-schema-design-join-patterns).

**Aurora PostgreSQL:** A join resolves when every table that it names resolves to the same member cluster. Place the tables that you join on the same member cluster, or keep them in one collocation group, which stays together when a data movement job moves it. A statement that names a scaleout table and a table with its own data mapping fails with SQLSTATE `0A000`, even when both are on one member cluster. The message says that a statement can't reference both scaleout tables and tables placed by data mappings. Each member cluster enforces foreign keys only between its own tables. For join designs, see [Join patterns](databaseclustergroups-schema-design.md#databaseclustergroups-schema-design-join-patterns).

**Statements to run on one member cluster**

**Aurora MySQL:** The routing layer refuses the following statements in a routed session. Run them in a pinned session or on a member cluster's own endpoint, with the cluster names on that member cluster. There they run as on a standalone Aurora DB cluster.

**Aurora PostgreSQL:** The routing layer refuses the following statements in query routing mode, with SQLSTATE `0A000`. Run them in a pinned session or on a member cluster's own endpoint, with the cluster names on that member cluster.
+ **Aurora MySQL:** A view over a scaleout table

  **Aurora PostgreSQL:** `CREATE VIEW` and other ordinary DDL, including `CREATE EXTENSION`
+ **Aurora PostgreSQL:** `INSERT ... SELECT` into a scaleout table, with the message `INSERT with a non-VALUES source is not supported for scaleout routing`
+ **Aurora MySQL:** `LOCK TABLES` on a scaleout table

  **Aurora PostgreSQL:** `LOCK TABLE`, `MERGE`, and `ANALYZE` on a scaleout table
+ **Aurora PostgreSQL:** `COPY` into or out of a whole scaleout table, with the message `This statement type cannot be routed`
+ **Aurora PostgreSQL:** `CALL`, `DO`, `LISTEN`, and `NOTIFY`

On Aurora MySQL, the advisory lock functions `GET_LOCK`, `RELEASE_LOCK`, and `IS_FREE_LOCK` in a statement that names a mapped table run on that table's member cluster, and the lock lives on that member cluster only. A lock taken through one member cluster doesn't block a session whose statement routes to another member cluster.

On Aurora PostgreSQL, a `SELECT` of an advisory lock function with no table, such as `SELECT pg_advisory_lock(1)`, fails with SQLSTATE `0A000`. Advisory locks don't span member clusters.

**Aurora MySQL:** A subquery or a common table expression over a scaleout table routes when its routing key resolves the statement to one member cluster. You can't create a view on a scaleout table.

**Aurora PostgreSQL:** Sent with the simple query protocol, a subquery in `FROM` or a common table expression over a scaleout table routes when its own `WHERE` clause gives the routing key.

**Aurora PostgreSQL:** A statement that gives the routing key only outside the subquery or common table expression fails with SQLSTATE `0A000`, `Cannot resolve routing target: insufficient routing information`. Put the key inside the subquery or common table expression.

**Aurora MySQL:** For the statements that each connection mode supports, see [Statement compatibility](databaseclustergroups-compatibility.md).

**Aurora PostgreSQL:** `LOCK TABLE`, `MERGE`, `COPY ... FROM STDIN`, and `COPY ... TO STDOUT` on tables that a data mapping places route to the member cluster that holds them. Server-side file and `PROGRAM` forms of `COPY` are refused. A `WITH` query that modifies data on a scaleout table routes when its routing key resolves it to one member cluster. A `WITH` query that feeds `INSERT ... SELECT` is refused. For the statements that each connection mode supports, see [Statement compatibility](databaseclustergroups-compatibility.md).

## Keeping transactions on one member cluster
<a name="databaseclustergroups-bp-keeping-transactions-on-one-member-cluster"></a>

A transaction runs on the member cluster of its first routable statement, and the routing layer refuses a later statement that needs another member cluster. For the order of session settings, transaction characteristics, and savepoints, and the state of a transaction after a refused statement, see [Single-cluster transactions](databaseclustergroups-sessions.md#databaseclustergroups-single-cluster-transactions) and [Transaction rules](databaseclustergroups-sessions.md#databaseclustergroups-transaction-rules).

**To keep a transaction on one member cluster**

1. **Aurora MySQL:** At the routing endpoint, before `BEGIN`, set the session settings and transaction characteristics that the transaction needs, in the order that [Transaction rules](databaseclustergroups-sessions.md#databaseclustergroups-transaction-rules) requires.

   **Aurora PostgreSQL:** At the routing endpoint, outside the transaction, set the session settings that the transaction needs. After `BEGIN`, and before the first routable statement, run `SET TRANSACTION ISOLATION LEVEL` if you need it.

1. At the routing endpoint, start the transaction, and make its first routable statement carry the routing key. The transaction binds to that member cluster.

1. At the routing endpoint, carry the same routing key, or name objects on the same member cluster, in every later statement of the transaction.

1. At the routing endpoint, commit the transaction.

1. If the routing layer refuses a statement in the transaction, send `ROLLBACK`, not `COMMIT`. On Aurora MySQL, the refusal doesn't end the transaction, so a `COMMIT` commits the statements that ran before it. On Aurora PostgreSQL, the refusal puts the transaction in an aborted state, and `ROLLBACK` and `COMMIT` both roll it back. Then fix the statement or split the transaction, and run it again from its first statement.

**Aurora MySQL:** The following example keeps a transaction on the member cluster that holds tenant 42.

**Aurora PostgreSQL:** The following example binds a transaction to the member cluster of tenant 42. In this example, tenant 77 is on another member cluster.

------
#### [ Aurora MySQL ]

```sql
BEGIN;
INSERT INTO app.orders (tenant_id, order_id, status) VALUES (42, 2, 'new');
INSERT INTO app.orders (tenant_id, order_id, status) VALUES (42, 7, 'new');
COMMIT;
```

------
#### [ Aurora PostgreSQL ]

```sql
BEGIN;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
UPDATE app.orders SET status = 'paid' WHERE tenant_id = 42 AND order_id = 7;
-- Fails with SQLSTATE 0A000 and aborts the transaction
UPDATE app.orders SET status = 'paid' WHERE tenant_id = 77 AND order_id = 3;
-- Rolls back and returns the command tag ROLLBACK
COMMIT;
```

------

**Aurora MySQL:** Every isolation level of Aurora MySQL is available on every kind of connection, and the level applies on the member cluster that the transaction binds to. Set it before `BEGIN`.

**Aurora PostgreSQL:** The isolation level applies on the member cluster that the transaction binds to. `BEGIN ... DEFERRABLE` is refused with SQLSTATE `0A000`.

Keep the following statements out of a routed transaction:
+ **Data mapping changes.** Data mapping changes aren't transactional, and the routing layer refuses one inside a transaction. Run each change on its own, outside a transaction.
+ **DDL.** In a routed session, the routing layer refuses DDL other than the scaleout statements and the statements that manage router users. Run other DDL in a pinned session or on a member cluster's own endpoint. For the rollout, see [Rolling out schema changes](databaseclustergroups-schema-changes.md).
+ **Aurora MySQL:** **Table locks across member clusters.** The routing layer routes `LOCK TABLES` when every named table resolves to one member cluster. It refuses a lock on a scaleout table, or on tables on more than one member cluster.
+ **Aurora PostgreSQL:** **Session settings.** Inside a transaction block, a `SET`, `SET LOCAL`, or `RESET` of `client_encoding`, `standard_conforming_strings`, `DateStyle`, `TimeZone`, `IntervalStyle`, or `extra_float_digits` fails with SQLSTATE `25001`. So does a `SET` or `RESET` of `search_path`. `SET LOCAL search_path` works.

**Replacing a transaction that spans member clusters**

To replace a transaction that would span member clusters, choose one of the following designs:
+ **Keep the write on one member cluster.** Choose a routing key and collocation groups so that rows that change together are on the same member cluster. Choose them before you load data. For more information, see [Properties of a good routing key](databaseclustergroups-routing-key.md#databaseclustergroups-cr-choosing-a-routing-key) and [Planning collocations and headroom](databaseclustergroups-collocation-planning.md).
+ **Accept an outcome on each member cluster.** Write to each member cluster in its own transaction, one after the other in the same session. A failure on one member cluster, such as a duplicate key, then leaves the member clusters in different states, so make your application detect and reconcile them.
+ **Aurora MySQL:** A session with `autocommit=0` counts as an open transaction, and some drivers, such as PyMySQL, turn autocommit off by default. Send `SET autocommit = 1` or `SET autocommit = 0` as a statement when the application needs a mode.

  **Aurora PostgreSQL:** psycopg 3 with autocommit off opens a transaction before each statement. Use autocommit for `SET` commands and data mapping changes.
+ **Aurora MySQL:** Run `SET TRANSACTION ISOLATION LEVEL` before `BEGIN`. After `BEGIN`, the routing layer refuses it with error `1568`.
+ **Aurora MySQL:** A statement that ends one transaction and starts the next keeps the next transaction on the same member cluster. These are `COMMIT AND CHAIN`, `ROLLBACK AND CHAIN`, and `BEGIN` or `START TRANSACTION` while a transaction is open. So is a plain `COMMIT` or `ROLLBACK` while `completion_type` is `CHAIN`. To let the next transaction bind to another member cluster, set `completion_type` to `NO_CHAIN`. Then end each transaction with a plain `COMMIT` or `ROLLBACK`, and run `BEGIN`.

  **Aurora PostgreSQL:** `COMMIT AND CHAIN` and `ROLLBACK AND CHAIN` fail with SQLSTATE `0A000`, `AND CHAIN is not supported`. End each transaction with a plain `COMMIT` or `ROLLBACK`.
+ **Aurora MySQL:** The routing endpoint doesn't run XA transactions in a routed session. It rejects `START TRANSACTION WITH CONSISTENT SNAPSHOT` before the transaction binds to a member cluster. Run these forms on one member cluster, through a session pin or a direct connection, or run `START TRANSACTION` without `WITH CONSISTENT SNAPSHOT`.

  **Aurora PostgreSQL:** Two-phase commit and `DECLARE ... WITH HOLD` aren't supported in query routing mode. `PREPARE TRANSACTION` fails with SQLSTATE `0A000`, `PREPARE TRANSACTION is not supported in routing mode`. Run these forms in a pinned session or on a direct connection.
+ **Aurora PostgreSQL:** If a transaction runs a session-level `SET` or `RESET` and no routable statement, its `COMMIT` can fail with SQLSTATE `0A000`, `SET and RESET are not supported in a transaction without a prior statement executed against a cluster; run them outside an explicit transaction`.
+ **Aurora PostgreSQL:** A simple query that holds several statements runs as one transaction, as described in [Driver and ORM settings](databaseclustergroups-connection-management.md#databaseclustergroups-bp-configuring-drivers).

## Retrying after an error
<a name="databaseclustergroups-queries-retries"></a>

**Aurora MySQL:** When you change a data mapping or a routing function, or a data movement job cuts over, the routing layer routes on the change within a short time. A statement that the routing layer routed on an older mapping gets a retry error: error `1412` on Aurora MySQL. On Aurora MySQL, the routing layer resends a text-protocol statement up to 3 times first, and the error reaches you only when those resends are used up. The session stays open, and a retry routes on the new mapping. Inside a transaction, a statement that needs a mapping changed after the transaction's first routed statement fails with error 63928 (Aurora MySQL), and the routing layer has already rolled the whole transaction back. For how a change reaches each kind of session, see [Applying data mapping changes](databaseclustergroups-data-mappings.md#databaseclustergroups-when-a-data-mapping-change-takes-effect). For the retry rule, see [Transaction errors and retries](databaseclustergroups-sessions.md#databaseclustergroups-when-a-mapping-change-reaches-an-open-transaction).

**Aurora PostgreSQL:** When a data mapping or a routing function changes, or a data movement job cuts over, a member cluster rejects a statement routed on the older mapping. Outside a transaction block, the routing layer resends a simple-query request of up to 1 MiB. It resends the request up to 3 times before the client sees an error. It doesn't resend extended-protocol requests. Inside a transaction block, the statement fails, and you roll back and retry the whole transaction. In both cases, the error is SQLSTATE `40001`, with a message that the routing mappings of the transaction changed and that you must retry the transaction. For how a change reaches each kind of session, see [Applying data mapping changes](databaseclustergroups-data-mappings.md#databaseclustergroups-when-a-data-mapping-change-takes-effect).

Match errors by error code on Aurora MySQL or by SQLSTATE on Aurora PostgreSQL, not by message text. The following table lists what the application does for each error.

------
#### [ Aurora MySQL ]


| Situation | Aurora MySQL | What the application does | 
| --- | --- | --- | 
| The statement was routed on an older mapping (Aurora MySQL) | 1412 | Retry the statement. On Aurora MySQL, the routing layer first resends a text-protocol statement up to 3 times. After error 1412, the session and any open transaction stay open. | 
| A statement in a transaction needed a mapping that changed after the transaction's first routed statement (Aurora MySQL) | 63928 | The routing layer has already rolled back the whole transaction. Start it again from the beginning; don't retry the single statement and don't send COMMIT. | 
| A write arrived during a data movement cutover (Aurora MySQL) | See [Moving data between member clusters](databaseclustergroups-data-movement.md) | Retry the write. It reaches the new member cluster. | 
| The routing layer refused the statement (Aurora MySQL) | 1235 | Don't retry, because no member cluster ran it. Inside a transaction, send ROLLBACK, not COMMIT. Then add the routing key, or split the statement or transaction. | 
| A name isn't in the data mappings (Aurora MySQL) | 1146 | Inside a transaction, send ROLLBACK. Then check the name against the data mappings. | 
| A deadlock on the member cluster (Aurora MySQL) | 1213 | Roll back if the transaction is still open, and retry the whole transaction, as on a standalone Aurora DB cluster. | 
| The routing layer can't reach the member cluster (Aurora MySQL) | 1429 (no healthy endpoint), 1105 (delivery failed), or 1053 (member session refused or timed out) | Open a new connection, and retry with backoff. | 
| The routing layer killed the connection (Aurora MySQL) | 1927 | Reconnect, and retry the transaction from its first statement. | 
| The connection was lost (Aurora MySQL) | 2013, 2006, or SQLSTATE 08S01 | Reconnect, then retry the whole transaction, which was rolled back. An autocommit write might already be committed, so retry it only if it's safe to apply twice, or check for the row first. For a pinned session, pin again after you reconnect. | 

------
#### [ Aurora PostgreSQL ]


| Situation | SQLSTATE | What the application does | 
| --- | --- | --- | 
| The statement was routed on an older mapping, or a mapping changed inside the transaction (Aurora PostgreSQL) | 40001 | Outside a transaction, retry the statement. Inside a transaction, the routing layer puts the transaction in an aborted state. Run ROLLBACK, and retry the whole transaction. If the routing layer can't put the transaction in an aborted state, it closes the connection instead. Reconnect and run the whole transaction again. | 
| A read or write arrived during a data movement cutover (Aurora PostgreSQL) | 57014 | Retry after the job finishes. See [Moving data between member clusters](databaseclustergroups-data-movement.md). | 
| The routing layer refused the statement (Aurora PostgreSQL) | 0A000 | Don't retry. Send ROLLBACK if a transaction is open. Then add the routing key, or split the statement or transaction. | 
| A name isn't in the data mappings (Aurora PostgreSQL) | 42P01 | Send ROLLBACK if a transaction is open. Then check the name against the data mappings. | 
| A deadlock on the member cluster (Aurora PostgreSQL) | 40P01 | Roll back and retry the whole transaction, as on a standalone Aurora DB cluster. The routing layer passes the member cluster's error through unchanged. | 
| The member cluster has no healthy endpoint (Aurora PostgreSQL) | HV00N | The session stays open. Retry with backoff. | 
| The routing layer timed out waiting for a member cluster connection (Aurora PostgreSQL) | 08000 | With the simple query protocol, the session stays open. With the extended query protocol, the routing layer ends the connection. Retry with backoff. | 
| The member cluster refused a new session (Aurora PostgreSQL) | 53300 at sign-in. After sign-in, 08006, or the member cluster's own error, such as 53300, when the member cluster refuses the session itself | Open a new connection, and retry with backoff. | 
| A new connection fails while you delete and insert data mapping rows (Aurora PostgreSQL) | 57P03 at sign-in | Retry the connection. | 
| The routing layer ended the connection (Aurora PostgreSQL) | 57P01 | Reconnect, and retry the transaction from its first statement. For a pinned session, pin again. | 
| The connection was lost (Aurora PostgreSQL) | None, or a driver connection error | Reconnect, then retry the whole transaction. An autocommit write might already be committed, so retry it only if it's safe to apply twice. | 

------

When the connection fails during `COMMIT`, the write might already be committed, so check for the transaction's writes before you run it again. Compose a business operation that spans member clusters from separate transactions with idempotency keys, for example with an outbox or saga pattern, so that a retry doesn't apply it twice. For every error code and its message, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

**Aurora MySQL:** A failover or restart of a member cluster's writer, including a restart during an upgrade, closes the routed sessions that use that member cluster and rolls back any open transaction on it. Removing a member cluster from the group also closes the routed sessions whose last routed statement went to it. The routing layer returns error `1927` or `1053` on the next statement and then closes the connection. Write retry logic that reconnects after a connection closes with no error, and then retries the transaction from its first statement. Routed sessions that don't use that member cluster stay open.

**Aurora PostgreSQL:** A failover, restart, or removal of a member cluster affects only the routed sessions that use it. While it has no healthy endpoint, statements to it fail with `HV00N`. A session that loses its member cluster session inside a transaction gets `FATAL` SQLSTATE `57P01`, `terminating connection due to administrator command`. Outside a transaction, the routing layer replaces a lost member cluster session. Write retry logic that reconnects and retries the transaction from its first statement.

## Checking which member cluster a statement reaches
<a name="databaseclustergroups-queries-explain"></a>

**Aurora MySQL:** At the routing endpoint, `EXPLAIN` of a routable statement runs on the target member cluster. The routing layer builds no plan of its own. It returns the member cluster's plan in its native form and adds its routing decision. The routing decision names the member cluster that it chose and the cluster name behind each router name. The member cluster's plan names objects by their cluster names, not by their router names. Use the routing decision to relate a plan node to your query. The routing details are on by default. Where a tool needs only the native plan, turn them off with [`dbclustergroup_explain_routing_details`](databaseclustergroups-router-session-variables.md#databaseclustergroups-sysviews-explain-routing-details). For the grammar, see [EXPLAIN](databaseclustergroups-sql-explain.md).

**Aurora PostgreSQL:** At the routing endpoint, `EXPLAIN` of a statement that resolves to one member cluster runs on that member cluster's writer. The routing layer returns the member cluster's plan and adds its routing decision. The plan names objects by their cluster names. For the grammar, see [EXPLAIN](databaseclustergroups-sql-explain.md).

**To check which member cluster a statement reaches**

1. At the routing endpoint, in a session that isn't pinned, read the data mappings for the database or schema that the statement names. This read changes nothing.

1. **Aurora MySQL:** At the routing endpoint, explain the statement with the routing key that the application uses. The statement doesn't run.

   **Aurora PostgreSQL:** At the routing endpoint, explain the statement with the routing key that the application uses. Without `ANALYZE`, the statement doesn't run.

   ```sql
   EXPLAIN SELECT * FROM app.orders WHERE tenant_id = 42 AND order_id = 7;
   ```

1. **Aurora MySQL:** In the output of step 2, check that the routing layer's target names one member cluster, the one that the mapping or routing function names. In the member cluster's plan, check that the table is the member table, by its cluster name.

   **Aurora PostgreSQL:** In the output of step 2, check that `Target Member Clusters` names the member cluster that the mapping or routing function names. In the plan, check that the table is the member table, by its cluster name.

For step 1, read the mappings of one router database name.

```sql
SELECT * FROM dbclustergroup_sys.data_mappings WHERE router_db_name = '{{ROUTER_DB}}';
```

**Aurora MySQL:** The routing layer's row comes first, and the member cluster's plan follows in its native form. The routing row keeps the native column layout, so a client that reads the output by column position reads well-formed rows. However, a tool that reads a `TRADITIONAL` plan by row position also reads the routing row. In the member cluster's plan, the `table` column names the member table by its cluster name. To turn off the routing details, run `SET SESSION dbclustergroup_explain_routing_details = OFF`.

**Aurora MySQL:** The routing row has `id` 0, `select_type` `ROUTER`, `table` `router`, and NULL in the optimizer columns. Its `Extra` cell holds the routing details as `label value` pairs separated by semicolons. Only the `TRADITIONAL` format carries it.

**Aurora MySQL:** The `Extra` cell holds the following fields, in this order. The routing layer leaves out a field that doesn't apply to the statement.

**Aurora PostgreSQL:** In `TEXT` format, the default, the routing details follow the plan after a blank line, under the heading `-- Router Details --`. `FORMAT JSON`, `FORMAT XML`, and `FORMAT YAML` add no routing details. The routing details hold the following fields, in this order. A field appears only when it applies to the statement.
+ **Aurora MySQL:** `Router Timing:` the time that the routing layer used for the statement, in milliseconds.

  **Aurora PostgreSQL:** `Router Timing:` the time that the routing layer used for the request, in milliseconds.
+ `Routing Classification:` `SINGLE_MEMBER_CLUSTER`.
+ **Aurora MySQL:** `Routing Function:` for a scaleout table, the routing function and its key columns, as `{{function}}({{key_column}}, ...)`.

  **Aurora PostgreSQL:** `Routing Function:` for a scaleout table, the routing function and its key columns.
+ **Aurora MySQL:** `Target Member Clusters:` the alias of the member cluster that the statement reaches.

  **Aurora PostgreSQL:** `Target Member Clusters:` the alias of the member cluster that the statement reaches, with the database when the key names one.
+ **Aurora MySQL:** `Alias Mapping:` for a table with its own data mapping, the router name and the cluster name, as `{{router_name}} -> {{cluster_name}}`.

  **Aurora PostgreSQL:** `Alias Mapping:` for each mapped table, the router name and the cluster name, as `{{router_name}} -> {{cluster_name}}`.
+ `Object Resolution:` `DATA_MAPPING` or `SCALEOUT_TABLE`.
+ `Pushdown Query:` the statement that the routing layer sends to the member cluster, on one line.

**Aurora MySQL:** When a statement names more than one table, `Routing Function` and `Object Resolution` show each table's value as `{{table}}: {{value}}`, separated by commas. Apart from the `Router Timing` value, the cell holds at most 4,096 bytes. Over that size, the routing layer cuts `Pushdown Query` first and then the end of the cell, and the cut text ends in `...`.

**Aurora PostgreSQL:** With several tables, a field shows `{{table}}: {{value}}` for each table, separated by commas. The routing details hold at most 4,096 bytes. Over that size, the routing layer cuts `Pushdown Query` first, and the cut text ends in `...`. To turn off the routing details, run the following statement outside a transaction block.

```sql
SET dbclustergroup_explain_routing_details = off;
```

**Aurora MySQL:** `EXPLAIN ANALYZE` runs the statement on the member cluster. For a data change statement, it doesn't change any rows, and a single-table `UPDATE` or `DELETE` shows no plan. For details, see [EXPLAIN](databaseclustergroups-sql-explain.md). The timing covers the member cluster's execution only. `EXPLAIN ANALYZE` works on a scaleout table when a routing key predicate resolves the statement to one member cluster. A statement that doesn't resolve fails as the statement would without `EXPLAIN`.

**Aurora PostgreSQL:** `EXPLAIN ANALYZE` runs the statement on the member cluster, writes included. To analyze a write without keeping its changes, run it between `BEGIN` and `ROLLBACK`.

```sql
BEGIN;
EXPLAIN ANALYZE UPDATE app.orders SET status = 'shipped' WHERE tenant_id = 42 AND order_id = 7;
ROLLBACK;
```

The following also apply to `EXPLAIN`:
+ **Aurora MySQL:** The plan comes from the member cluster's writer, which runs routed statements. To compare plans across a member cluster's instances, run `EXPLAIN` on each instance endpoint directly.

  **Aurora PostgreSQL:** To compare plans across a member cluster's instances, run `EXPLAIN` on each instance endpoint directly.
+ **Aurora MySQL:** `EXPLAIN` produces no plan for a statement that spans member clusters, which returns an error instead of a partial plan, or for a query on a table in `dbclustergroup_sys`. On a scaleout table, it produces a plan only when a routing key predicate resolves the statement to one member cluster.

  **Aurora PostgreSQL:** `EXPLAIN` of a query on a table in `dbclustergroup_sys` fails with SQLSTATE `0A000`, `statement type is not supported`. `EXPLAIN` of a statement that spans member clusters fails with SQLSTATE `0A000`, with a message that says that statements across member clusters aren't supported. It returns no partial plan.
+ **Aurora MySQL:** In a pinned session or on a member cluster's own endpoint, `EXPLAIN`, `EXPLAIN ANALYZE`, and `ANALYZE` behave as on a standalone Aurora DB cluster and add no routing details.

  **Aurora PostgreSQL:** In a pinned session or on a member cluster's own endpoint, `EXPLAIN` behaves as on a standalone Aurora DB cluster and adds no routing details.
+ To check a data movement job before you start it, use [EXPLAIN ALTER DBCLUSTERGROUP MOVE COLLOCATION](databaseclustergroups-sql-explain-move-collocation.md), which is a different statement.
+ **Aurora MySQL:** To match a client connection with its session on a member cluster, see [Tracing a session or statement across the group](databaseclustergroups-trace-session.md).

  **Aurora PostgreSQL:** To match a request with its statement on a member cluster, call `dbclustergroup_trace_id()` after the request. For more information, see [Tracing a session or statement across the group](databaseclustergroups-trace-session.md).
+ **Aurora PostgreSQL:** If a sign-in or a routed statement fails, see [Troubleshooting database cluster groups for Aurora](databaseclustergroups-troubleshooting.md).