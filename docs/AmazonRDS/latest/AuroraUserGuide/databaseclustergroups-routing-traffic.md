

# Sending traffic through the routing layer

You can route an application through the routing endpoint of a database cluster group for Aurora one application at a time, when you choose. Other applications keep connecting directly to their member clusters. Both are supported ways to connect, and every member cluster stays directly reachable through its own endpoints. To go back, you point the application at its member cluster endpoint again. Nothing changes on the member clusters, because the routing layer reaches the same data.

You route an application by changing its connection settings or directory entries. First, check the statements that it sends and the routing and data. Then route retry-safe work, then reads, then writes.

## Testing an existing application before you route it
<a name="databaseclustergroups-routing-traffic-testing-existing"></a>

------
#### [ Aurora MySQL ]

To reach an existing cluster's databases through the routing endpoint, map them where they are. First, run a compatibility pass with the application's own workload on an Aurora clone of the cluster. Run it in a database cluster group for Aurora that you use for testing, never in the production group. For more information about clones, see [Cloning a volume for an Amazon Aurora DB cluster](Aurora.Managing.Clone.md).

------
#### [ Aurora PostgreSQL ]

First, run a compatibility pass with the application's own workload on an Aurora clone of the cluster. Run it in a database cluster group for Aurora that you use for testing, never in the production group. For more information about clones, see [Cloning a volume for an Amazon Aurora DB cluster](Aurora.Managing.Clone.md).

------

In the compatibility pass, check the following through the routing endpoint:
+ 

------
#### [ Aurora MySQL ]

  The statements that the routing layer refuses or answers itself. For more information, see [Statement compatibility](databaseclustergroups-compatibility.md).

------
#### [ Aurora PostgreSQL ]

  The statements that the routing layer refuses or answers itself. For more information, see [Running queries and transactions through the routing layer](databaseclustergroups-queries.md) and [Limitations and considerations for database cluster groups for Aurora](databaseclustergroups-limitations.md).

------
+ 

------
#### [ Aurora MySQL ]

  Where DDL runs: on the member cluster, over a direct connection or a session pinned at the routing endpoint.

------
#### [ Aurora PostgreSQL ]

  Where DDL runs: on the member cluster, over a direct connection or a session pinned at the routing endpoint. On a pinned session, DDL changes only that member cluster.

------
+ 

------
#### [ Aurora MySQL ]

  Whether the driver connects over TLS, and the session variables that it reads at connect time.

------
#### [ Aurora PostgreSQL ]

  Whether the driver connects over TLS and accepts SCRAM-SHA-256 without channel binding. A driver set to `channel_binding=require` can't sign in. The client encoding must be `UTF8`.

------
+ 

------
#### [ Aurora MySQL ]

  Pool lifetimes against the routing layer's idle close, and pool sizes against the member cluster's `max_connections`.

------
#### [ Aurora PostgreSQL ]

  Pool lifetimes against the routing layer's limits. The routing layer closes an idle client connection after 1,800 seconds, and it ends every connection 12 hours after it opened. Also check pool sizes against the member cluster's `max_connections`.

------
+ Reads that use the reader endpoint today. Routed statements run on the writer, so keep replica reads on direct connections to the reader endpoint.

------
#### [ Aurora MySQL ]

Keep an application on its direct connection while the routing layer refuses a critical path or the driver can't connect. When the pass is clean, check each database as described in the "Before you map an existing database" checklist. Then map each database at database level, each in its own collocation, as described in [Mapping a database or a schema](databaseclustergroups-gs-routing.md#databaseclustergroups-getting-started-map), and route one application at a time.

To go back, point the application at the cluster endpoint again. Nothing changes on the cluster, because the routing layer reaches the same data. To decide later whether to place databases on other member clusters, record the size of each database and each table's share of statement time.

------
#### [ Aurora PostgreSQL ]

Keep an application on its direct connection while the routing layer refuses a critical path or the driver can't connect. When the pass is clean, check each schema with the "Before you map an existing schema" checklist in [Mapping a database or a schema](databaseclustergroups-gs-routing.md#databaseclustergroups-getting-started-map). Then map it, and route one application at a time.

To decide later whether to place schemas on other member clusters, record the size of each schema and each table's share of statement time.

------

## Checking a captured workload against a group
<a name="databaseclustergroups-gs-checking-a-captured-workload-against-a-group"></a>

------
#### [ Aurora MySQL ]

Before you map a database, run a move, or route an application through the routing layer, capture the statements and transactions that the application sends. Then find the ones that don't route to one member cluster. Each instance keeps its statement statistics in memory, so list every instance, writer and readers, that serves the application's traffic. Before a move, that is every instance of every member cluster.

You can capture from the engine's statement statistics and transaction history, the slow query log, the general log, the audit log, or the application's own SQL. The general log adds overhead, so keep its window short. The capture statements follow the procedure.

------
#### [ Aurora PostgreSQL ]

Before you map a schema, run a move, or route an application through the routing layer, capture the statements and transactions that the application sends. Then find the ones that don't route to one member cluster. Each instance keeps its own statement statistics, so list every instance, writer and readers, that serves the application's traffic. Before a move, that is every instance of every member cluster.

You can capture from `pg_stat_statements`, the PostgreSQL log, the pgAudit log, or the application's own SQL. `pg_stat_statements` groups statements but doesn't show transaction boundaries, so use the log to see which statements run together. Logging every statement adds overhead, so keep its window short. The capture statements follow the procedure.

------

**To check a captured workload against a group**

1. 

------
#### [ Aurora MySQL ]

   On each instance, over a direct connection, record the current capture settings, then turn on statement and transaction history. The capture adds overhead while it's enabled.

------
#### [ Aurora PostgreSQL ]

   On each instance, over a direct connection, record the current capture settings, then turn on statement statistics and statement logging. The capture adds overhead while it's enabled.

------

1. 

------
#### [ Aurora MySQL ]

   On each instance (direct), over a representative window that includes batch jobs and reports, read the statement statistics and history, one instance at a time. Record each instance's capture window and statement count.

------
#### [ Aurora PostgreSQL ]

   On each instance (direct), over a representative window that includes batch jobs and reports, read the statement statistics and the log, one instance at a time. Record each instance's capture window and statement count.

------

1. At the routing endpoint, map each table to its collocation from the current mapping rows and routing functions, or from the mappings that you plan to write. Translate cluster table names to router table names.

1. In your captured data, flag the statements that don't route to one member cluster, as listed after this procedure.

1. On each instance (direct), turn the capture off, and restore the settings that you recorded.

------
#### [ Aurora MySQL ]

The capture uses `performance_schema`. It's a static parameter, so turning it on takes effect only after each instance reboots.

**Step 1.** Record the transaction instrument and history consumers, then turn them on.

```sql
SELECT NAME, ENABLED, TIMED FROM performance_schema.setup_instruments WHERE NAME = 'transaction';
UPDATE performance_schema.setup_instruments SET ENABLED = 'YES', TIMED = 'YES' WHERE NAME = 'transaction';
UPDATE performance_schema.setup_consumers SET ENABLED = 'YES'
 WHERE NAME IN ('events_transactions_history_long', 'events_statements_history_long');
```

**Step 2.** Read `events_statements_summary_by_digest`, `events_transactions_history_long`, and `events_statements_history_long` in `performance_schema`. Record the digest count.

**Step 5.** Turn the history consumers off, and restore the instrument setting that you recorded.

```sql
UPDATE performance_schema.setup_consumers SET ENABLED = 'NO'
 WHERE NAME IN ('events_transactions_history_long', 'events_statements_history_long');
```

------
#### [ Aurora PostgreSQL ]

The capture uses `pg_stat_statements` and the `log_statement` and `log_min_duration_statement` parameters. `pg_stat_statements.track`, `log_statement`, and `log_min_duration_statement` are dynamic, so you can change them in the DB cluster parameter group without a reboot. `pg_stat_statements.max` takes effect only after a reboot. Run `CREATE EXTENSION` in each database, on each member cluster directly.

**Step 1.** Record the settings, then create the extension and turn on statement logging. In the DB cluster parameter group, set `log_statement` to `all`.

```sql
SHOW pg_stat_statements.track;
SHOW log_statement;
SHOW log_min_duration_statement;
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

```bash
aws rds modify-db-cluster-parameter-group --region {{REGION}} \
    --db-cluster-parameter-group-name {{PARAMETER_GROUP}} \
    --parameters "ParameterName=log_statement,ParameterValue=all,ApplyMethod=immediate"
```

**Step 2.** Read `pg_stat_statements`, and read the log for the capture window. Record the statement count. For how to read the log, see [Aurora PostgreSQL database log files](USER_LogAccess.Concepts.PostgreSQL.md).

```sql
SELECT queryid, calls, query FROM pg_stat_statements ORDER BY calls DESC;
```

**Step 5.** Set `log_statement` back to the value that you recorded.

```bash
aws rds modify-db-cluster-parameter-group --region {{REGION}} \
    --db-cluster-parameter-group-name {{PARAMETER_GROUP}} \
    --parameters "ParameterName=log_statement,ParameterValue={{RECORDED_VALUE}},ApplyMethod=immediate"
```

------

In step 4, flag the following:
+ 

------
#### [ Aurora MySQL ]

  Statements on scaleout tables that omit the routing key, or don't constrain it with `=` or `IN`.

------
#### [ Aurora PostgreSQL ]

  Statements on scaleout tables that omit the routing key, or don't constrain it with `=`, `IN`, or `= ANY (ARRAY[...])`. A bind parameter on the key routes like the same value written inline. A key filter with `= ANY` and a cast array string or an array bound as one parameter fails with SQLSTATE `0A000`, `Cannot resolve routing target: insufficient routing information` on some key types. For the rule by key type, see [Statements that resolve to one member cluster](databaseclustergroups-scaleout-tables.md#databaseclustergroups-how-data-distribution-works). A range predicate on the key routes only with the `COLUMN` routing function, and only when one collocation's range contains it.

------
+ Multi-row writes whose keys can spread across collocations.
+ 

------
#### [ Aurora MySQL ]

  Every statement, join, and transaction that reaches two collocations. A transaction runs on the member cluster of its first routable statement, and the routing layer refuses a later statement for another member cluster.

------
#### [ Aurora PostgreSQL ]

  Every statement, join, and transaction that reaches two collocations. A transaction runs on the member cluster of its first routable statement. The routing layer refuses a later statement for another member cluster with SQLSTATE `0A000`, `transactions across member clusters are not supported`.

------
+ 

------
#### [ Aurora MySQL ]

  Before a move, anything that reaches the moving collocation and another collocation, and, on Aurora MySQL, a source member cluster that runs with a `binlog_format` of `STATEMENT` or `MIXED`.

------
#### [ Aurora PostgreSQL ]

  Before a move, anything that reaches the moving collocation and another collocation.

------
+ Statement shapes that the routing layer refuses or answers itself. For Aurora MySQL, see [Statement compatibility](databaseclustergroups-compatibility.md). For Aurora PostgreSQL, see [Running queries and transactions through the routing layer](databaseclustergroups-queries.md).

------
#### [ Aurora MySQL ]

The result is a report with each finding traced to an instance, a source, and the window. Before a move, give one verdict for each collocation: no statement reaches another collocation, or a list of statements to change first. The verdict covers only the sources, instances, and window that you captured.

To confirm the result, replay the workload on a database cluster group for Aurora that you use for testing, with each collocation on its own member cluster. The routing layer refuses each statement that crosses collocations, as it does after a move. For the error code, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md). Then put a check in the application or your CI pipeline. Run it log-only in production first, with a known-violations list and an owner for each statement shape. Enforce it only when nothing remains outside the list.

------
#### [ Aurora PostgreSQL ]

The result is a report with each finding traced to an instance, a source, and the window. Before a move, give one verdict for each collocation. The verdict covers only the sources, instances, and window that you captured. To confirm the result, replay the workload on a test database cluster group for Aurora. Put each collocation on its own member cluster. The routing layer refuses each statement that crosses collocations, as it does after a move. Then add a check to the application or your CI pipeline. Run it log-only in production first, and enforce it only when no known violation remains. For the error codes, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

------

## Checking routing and data
<a name="databaseclustergroups-routing-traffic-validate"></a>

Run these read-only checks after you map a database (Aurora MySQL) or a schema (Aurora PostgreSQL), before you route an application, after a move, and after a conversion. Export the mappings before and after each step, as described in [Exporting the mappings before and after a change](databaseclustergroups-changing-mappings.md#databaseclustergroups-export-mappings).
+ **One routed read for each mapping.** At the routing endpoint, read each router name. For a scaleout table, read one known key in each collocation. Compare the rows with the same read on the member cluster's own endpoint.
+ 

------
#### [ Aurora MySQL ]

  **Routing with `EXPLAIN`.** On Aurora MySQL, run plain `EXPLAIN` at the routing endpoint on the busiest statements. The first row comes from the routing layer and names the target member cluster, and the member cluster's plan follows. Use plain `EXPLAIN`, because `EXPLAIN ANALYZE` runs a `SELECT` in full on the member cluster. For a data change statement, `EXPLAIN ANALYZE` doesn't change any rows. On Aurora MySQL, for a multi-table `UPDATE` or `DELETE`, it runs the plan and shows timing. For a single-table `UPDATE` or `DELETE`, it returns `<not executable by iterator executor>`, with no plan and no timing. For an `INSERT` with `VALUES` or a `REPLACE`, it shows the plan with no timing, and for an `INSERT ... SELECT` it times the `SELECT`. For more information, see [EXPLAIN](databaseclustergroups-sql-explain.md).

------
#### [ Aurora PostgreSQL ]

  **Routing with EXPLAIN.** Run `EXPLAIN` at the routing endpoint on the busiest statements. In `TEXT` format, a `-- Router Details --` block follows the plan and names the target member cluster. `FORMAT JSON`, `FORMAT XML`, and `FORMAT YAML` add no block. `EXPLAIN ANALYZE` runs the statement, so run a write between `BEGIN` and `ROLLBACK`. For more information, see [EXPLAIN](databaseclustergroups-sql-explain.md).

------
+ **Counts and checksums.** On each member cluster directly, compare row counts and checksums for each table between the source and the target of the step. Compare in bounded primary-key ranges on large tables. A move drops its source copy when it completes, so take the comparison values from the source before the move.
+ 

------
#### [ Aurora MySQL ]

  **Collation and character set.** Compare them for each table and column across every member cluster that holds a copy or a member table. A difference changes sort order.

------
#### [ Aurora PostgreSQL ]

  **Encoding and collation.** Compare the database encoding and the column collations across every member cluster that holds a copy or a member table. Aurora doesn't check them when a cluster joins. A difference changes sort order.

------

## Routing one application at a time
<a name="databaseclustergroups-routing-traffic-procedure"></a>

------
#### [ Aurora MySQL ]

Before you begin, size the application's pools for each member cluster, and set them to retire connections before the routing layer's idle close. The routing endpoint requires TLS 1.2 or TLS 1.3 and refuses a connection without TLS, so configure the application's driver for TLS. For more information, see [Connecting to the routing endpoint](databaseclustergroups-connecting.md), [Managing connections](databaseclustergroups-connection-management.md), and [Encryption in transit (TLS) and at rest](databaseclustergroups-tls.md).

In query routing mode, the application names databases and tables by their router names, and each statement reaches the one member cluster that holds its data. On Aurora MySQL, a connection to the routing endpoint uses query routing mode by default. For the modes, see [Sessions, transactions, and session pinning](databaseclustergroups-sessions.md). In query routing mode, check that the application works with the following behaviors before you route it:
+ **DDL runs on the member clusters.** Query routing mode refuses `CREATE TABLE`, `ALTER TABLE`, and other data definition statements. Run them on each member cluster through its own endpoint, or through a session pinned to it. The `SCALEOUT` statements, statements on `dbclustergroup_sys` tables, and router user management run through the routing endpoint.
+ **The member cluster checks privileges.** A permission error arrives with the first statement that reaches a member cluster, not when the application signs in.
+ **The member cluster checks session settings.** The member cluster checks a `SET` for a parameter that it owns when the next statement reaches it. A bad value fails then, not at the `SET`. Set session parameters when the connection opens.

For the statements that route, see [Statement compatibility](databaseclustergroups-compatibility.md).

------
#### [ Aurora PostgreSQL ]

Before you begin, size the application's pools for each member cluster, and set them to retire connections before the routing layer's idle close at 1,800 seconds. The routing endpoint requires TLS, so configure the application's driver for TLS. For more information, see [Connecting to the routing endpoint](databaseclustergroups-connecting.md) and [Managing connections](databaseclustergroups-connection-management.md).

You choose the database when the connection opens. In query routing mode, the routing layer routes each statement by schema and table under their router names. A session on a database with a database-level mapping runs in passthrough mode instead. For the modes, see [Sessions, transactions, and session pinning](databaseclustergroups-sessions.md). In query routing mode, check that the application works with the following behaviors before you route it:
+ **DDL runs on the member clusters.** Query routing mode refuses `CREATE TABLE`, `ALTER TABLE`, and other data definition statements with SQLSTATE `0A000`, `This operation is not supported in query routing mode. Use the cluster endpoint directly or pin the session to a member cluster.` Run them on each member cluster through its own endpoint, or through a session pinned to it.
+ **The member cluster checks privileges.** A routed statement runs on the member cluster as the member cluster user of the same name, and that member cluster checks the data privileges.
+ **Session settings are checked in two places.** The routing layer checks a `SET` of the parameters that it manages, such as `DateStyle`, `TimeZone`, `client_encoding`, and `search_path`. A bad value of one of these parameters fails at the `SET`. It stores a `SET` of any other parameter, such as `statement_timeout`, and the member cluster checks it before the next routed statement. A bad value then fails that statement, not the `SET`, and every later routed statement until the session runs `DISCARD ALL` or reconnects. Inside a transaction block, a `SET`, `SET LOCAL`, or `RESET` of `client_encoding`, `standard_conforming_strings`, `DateStyle`, `TimeZone`, `IntervalStyle`, or `extra_float_digits` fails with SQLSTATE `25001`. So does a `SET` or `RESET` of `search_path`. `SET LOCAL search_path` works. Set session parameters when the connection opens.

For the statements that route, see [Running queries and transactions through the routing layer](databaseclustergroups-queries.md).

------

**To route an application through the routing endpoint**

1. Rehearse routing the application, and pointing it back, on a group that you use for testing, with realistic data volume and load. Time each step.

1. Write a checklist from the rehearsal. For each step, name the application or lane that it routes, the check that confirms it, the go or no-go condition, and the exact setting to change back.

1. In the connection settings, route work that is safe to retry first, such as reports, read-only jobs, and idempotent queue consumers.

1. 

------
#### [ Aurora MySQL ]

   In the connection settings, route the application's reads, one application instance at a time. Routed reads run on each member cluster's writer, so reads that used Aurora Replicas now load the writer. Check the writer's headroom, or keep replica reads on direct connections to the member cluster's reader endpoint or instance endpoints.

------
#### [ Aurora PostgreSQL ]

   In the connection settings, route the application's reads, one application instance at a time. Routed reads run on each member cluster's writer, so reads that used Aurora Replicas now load the writer. Check the writer's headroom, or keep replica reads on direct connections.

------

1. Verify the reads, then route the application's writes, for each application or directory entry, never for each statement. Each workload then writes through one path at a time.

1. Hold each step for its observation window, then continue with the next application or stop. Keep the direct connection settings so that you can point the application back.

Before you continue from each step, confirm that one routed read for each member cluster returns the expected rows, the application's error rate is at its baseline, and its logs show no refused statement. Compare the member clusters' load side by side as each one takes routed traffic. For more information, see [Monitoring database cluster groups for Aurora](databaseclustergroups-monitoring.md).

------
#### [ Aurora MySQL ]

A data mapping change reaches the routing layer within a short time. A statement routed on the older mapping gets an error that the application retries, and the session stays open. Inside a transaction, a statement that needs a mapping changed after the transaction's first routed statement fails with error 63928, and the routing layer rolls back the transaction. Make the application retry on that error before you route it. For the error codes and the retry rule, see [Applying data mapping changes](databaseclustergroups-data-mappings.md#databaseclustergroups-when-a-data-mapping-change-takes-effect).

------
#### [ Aurora PostgreSQL ]

When a data mapping changes, a statement routed on the older mapping is refused by the member cluster. Outside a transaction block, the routing layer re-sends a simple-query request up to 3 times. After that, the client gets SQLSTATE `40001`, with a message that the routing mappings of the transaction changed and that you must retry the transaction. It doesn't re-send an extended-protocol request, such as a prepared statement from a driver. Inside a transaction block, the application must roll back and retry the whole transaction. The session stays open. Make the application retry on `40001` before you route it. For more information, see [Applying data mapping changes](databaseclustergroups-data-mappings.md#databaseclustergroups-when-a-data-mapping-change-takes-effect).

------

## Pointing an application back at its member cluster
<a name="databaseclustergroups-routing-traffic-rollback"></a>

------
#### [ Aurora MySQL ]

To go back at any step, change the application's connection setting or directory entry back to its member cluster endpoint. No data needs to be copied, and nothing changes on the member clusters. The routing layer reaches the same data as direct connections, so writes made through it are already there. If a data movement job moved a collocation since you routed the application, read the mapping rows and connect directly to the member cluster that holds it now. Applications that use a scaleout table stay on the routing endpoint, because its rows are spread over several member clusters.

------
#### [ Aurora PostgreSQL ]

To go back at any step, change the application's connection setting or directory entry back to its member cluster endpoint. No data needs to be copied. For what to check after a data move, and why scaleout tables stay on the routing endpoint, see [Pointing an application back at its member cluster](#databaseclustergroups-routing-traffic-rollback).

------

To stop routing a workload completely, do the following in order:

1. Point the application at its member cluster endpoints, with the cluster database names.

1. Export the mappings, then delete the data mappings that you stop routing, outside a transaction. The delete removes the routing entry, not the data.

1. When no application uses the routing endpoint, you can disable routing. With the AWS CLI, call `ModifyDBClusterGroup` (`aws rds modify-db-cluster-group`) with `EnableRouting` set to false (`--no-enable-routing`). Wait until the group reads `available` before the next group change. For more information, see [Creating, modifying, and deleting a database cluster group for Aurora](databaseclustergroups-group-lifecycle.md).

The member clusters stay in the group, and the group's coordinated operations, backup and restore, and monitoring keep covering them. To take a cluster out of the group as well, see [Removing a member cluster](databaseclustergroups-member-clusters.md#databaseclustergroups-removing-members).

------
#### [ Aurora MySQL ]

For the parameters, see the [Amazon RDS API Reference](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/Welcome.html).

------

## Related pages
<a name="databaseclustergroups-routing-traffic-related"></a>

The following pages cover related tasks and concepts.
+ [Add member clusters](databaseclustergroups-gs-add-members.md)
+ [Describing existing data partitions with data mappings](databaseclustergroups-existing-split.md)
+ [Managing connections](databaseclustergroups-connection-management.md)
+ [Adding and removing member clusters](databaseclustergroups-member-clusters.md)