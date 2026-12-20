

# Troubleshooting database cluster groups for Aurora

Each member cluster of a database cluster group for Aurora is an Aurora DB cluster that you troubleshoot with your existing tools, on a direct connection to that member cluster. A group adds one step: link what the application sees at the routing endpoint to the member cluster and instance that ran the work. After that, use standard Aurora troubleshooting. For more information, see [Troubleshooting for Amazon Aurora](CHAP_Troubleshooting.md). For Aurora MySQL, see also [Troubleshooting Amazon Aurora MySQL database performance](aurora-mysql-troubleshooting.md). For Aurora PostgreSQL, see also [Best practices with Amazon Aurora PostgreSQL](AuroraPostgreSQL.BestPractices.md).

Collect the facts in [Before you start: what to collect](#databaseclustergroups-before-you-start-troubleshooting), and then trace an affected session with [Tracing a session or statement across the group](databaseclustergroups-trace-session.md). To go from what you see to the page that fixes it, use [Find the page for your symptom](#databaseclustergroups-troubleshooting-by-symptom). To use an error code (Aurora MySQL) or a SQLSTATE (Aurora PostgreSQL) to find its fix, see [Using error codes to troubleshoot](#databaseclustergroups-ts-using-error-codes). For what each error code or SQLSTATE means, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md) in the reference. On each symptom page, you find the symptom, a read-only check and where it runs, the cause, and the fix.

**Topics**
+ [Before you start: what to collect](#databaseclustergroups-before-you-start-troubleshooting)
+ [Tracing a session or statement across the group](databaseclustergroups-trace-session.md)
+ [Find the page for your symptom](#databaseclustergroups-troubleshooting-by-symptom)
+ [Using error codes to troubleshoot](#databaseclustergroups-ts-using-error-codes)
+ [Troubleshooting connection and sign-in problems](databaseclustergroups-ts-connections.md)
+ [Troubleshooting an unreachable member cluster or a stall](databaseclustergroups-ts-stalls.md)
+ [Troubleshooting slow queries, long-running statements, and lock waits](databaseclustergroups-ts-slow-queries.md)
+ [Troubleshooting uneven load across member clusters](databaseclustergroups-ts-uneven-load.md)
+ [Troubleshooting routing and data mappings](databaseclustergroups-ts-routing.md)
+ [Troubleshooting data moves and schema changes](databaseclustergroups-ts-operations.md)

## Before you start: what to collect
<a name="databaseclustergroups-before-you-start-troubleshooting"></a>

Collect the following information before you change anything. The checks and AWS Support both use it.

The reads at the routing endpoint need router privileges: `dbclustergroup_metadata_read_only` or `dbclustergroup_metadata_admin` for `data_mappings` and `member_cluster_mappings`, and `dbclustergroup_process_admin` to see the sessions of other router users in `router_processlist` (Aurora MySQL) or their details in `router_stat_activity` (Aurora PostgreSQL). For more information, see [Visibility and privileges](databaseclustergroups-system-views.md#databaseclustergroups-sysviews-visibility).
+ The time window, in UTC
+ The error code (Aurora MySQL) or the SQLSTATE (Aurora PostgreSQL), the message, and the exact statement
+ **Aurora MySQL:** The global connection ID of an affected session at the routing endpoint, and the version that the routing layer reports

  **Aurora PostgreSQL:** The router session ID of an affected session at the routing endpoint, and the Aurora PostgreSQL version of each member cluster
+ The group identifier, and the alias and DB cluster identifier of each member cluster

The checks are read-only. A fix might need a change, such as a restart, a mapping write, or ending a session. Each change is a separate step that you choose to run. Because the member cluster still serves your application, open each direct session on it as read-only, with statement and lock time limits. Check one member cluster at a time, and check the busiest one last. Run whole-table reads such as `COUNT(*)` on an Aurora clone, not on a member cluster that serves traffic.

**Aurora MySQL:** The global connection ID is in the `ID` column of `router_processlist`. For how to find the session behind it, see [Tracing a session or statement across the group](databaseclustergroups-trace-session.md).

**Aurora PostgreSQL:** The router session ID is in the `pid` column of the routing layer's rows in `pg_catalog.router_stat_activity`. The routing layer answers `SELECT version()` itself with a fixed value, so read the version on each member cluster instead. For how to find the session behind a router session ID, see [Tracing a session or statement across the group](databaseclustergroups-trace-session.md).

------
#### [ Aurora MySQL ]

```sql
-- Runs at: routing endpoint. The version that the routing layer reports, and the global connection IDs (ID column).
SELECT VERSION();
SELECT * FROM dbclustergroup_sys.router_processlist;

-- Runs at: member cluster endpoint (direct). Read-only, 60-second SELECT limit, 5-second lock waits.
SET SESSION transaction_read_only = ON, max_execution_time = 60000,
            lock_wait_timeout = 5, innodb_lock_wait_timeout = 5;
```

------
#### [ Aurora PostgreSQL ]

```sql
-- Runs at: routing endpoint. Routed sessions; the routing layer's rows carry the router session ID in pid.
SELECT * FROM pg_catalog.router_stat_activity;

-- Runs at: member cluster endpoint (direct). The engine version of the member cluster.
SELECT aurora_version();

-- Runs at: member cluster endpoint (direct). Read-only, 60-second statement limit, 5-second lock waits.
SET SESSION CHARACTERISTICS AS TRANSACTION READ ONLY;
SET statement_timeout = '60s';
SET lock_timeout = '5s';
```

------

To find the member clusters, read the mapping of aliases to DB cluster identifiers at the routing endpoint. Then read each member cluster's endpoint, status, and instances in the AWS CLI or the console. For more information, see [Connecting to an Amazon Aurora DB cluster](Aurora.Connecting.md). The system tables don't accept `ORDER BY`, so read the whole table and sort it in your client.

```sql
-- Runs at: routing endpoint. Read the whole table; sort and filter in your client.
SELECT * FROM dbclustergroup_sys.member_cluster_mappings;
```

Use the alias in SQL at the routing endpoint, and the DB cluster identifier with the AWS CLI and CloudWatch. They can differ.

**Aurora MySQL:** The group publishes CloudWatch metrics for the group, the routing layer, and each member cluster. To watch the path through the routing layer, use these metrics with the routing layer's process list and your application's metrics. For more information, see [Monitoring database cluster groups for Aurora](databaseclustergroups-monitoring.md).

**Aurora PostgreSQL:** The group's routing layer publishes CloudWatch metrics, and each member cluster publishes its own Aurora metrics. For how to use them, see [Monitoring database cluster groups for Aurora](databaseclustergroups-monitoring.md).

**Checking the group's setup**

When routed statements don't behave as you expect, for example right after you set up routing, check the setup in the order of the following table. Each check is read-only. Run the first check in the AWS CLI, and the other checks at the routing endpoint. Read the member cluster aliases first, and then the data mappings that name them. If a later check gives an unexpected result, run the alias check again.


| Check | Read (where it runs) | How to read the result | 
| --- | --- | --- | 
| Member clusters | describe-db-cluster-groups (AWS CLI) | Every cluster that you added appears as a member. | 
| Member cluster aliases | SELECT \* FROM dbclustergroup\_sys.member\_cluster\_mappings; (routing endpoint) | Note each member\_cluster\_alias. A data mapping can name only an alias that this table lists, so an empty result blocks every later check. | 
| Data mappings | SELECT \* FROM dbclustergroup\_sys.data\_mappings; (routing endpoint) | Compare each row's cluster\_db\_name, cluster\_schema\_name (Aurora PostgreSQL), and cluster\_table\_name with the objects on that member cluster. A row whose collocation the routing function doesn't cover reaches no member cluster. | 
| A routed read | A SELECT on a mapped table, or on a scaleout table with a routing key value (routing endpoint) | Rows and an empty result both mean that the statement routed. A SELECT 1 or a SELECT version() proves only the sign-in, because the routing layer answers it itself. On Aurora PostgreSQL, on a database with a database-level data mapping, both reach the member cluster. | 
| Your application (Aurora MySQL) | The application's first statements (routing endpoint) | A permission error on a first statement means that the member cluster user is missing on that member cluster, or lacks a privilege. See [Sign-in is refused](databaseclustergroups-ts-connections.md#databaseclustergroups-authentication-errors-in-detail). | 
| Your application (Aurora PostgreSQL) | The application's first statements (routing endpoint) | If the first statement fails with SQLSTATE 28000 and a message that starts with connection is not allowed, the member cluster user is missing on that member cluster or can't log in. The detail says which. If it fails with SQLSTATE 42501, the member cluster user lacks a privilege, or, with a message that starts with connection is not allowed, the member cluster user is a superuser or lacks CONNECT on the member cluster's database. The detail says which. See [Sign-in is refused](databaseclustergroups-ts-connections.md#databaseclustergroups-authentication-errors-in-detail). | 

If a check fails, find the symptom in [Find the page for your symptom](#databaseclustergroups-troubleshooting-by-symptom).

## Find the page for your symptom
<a name="databaseclustergroups-troubleshooting-by-symptom"></a>

Find your symptom in the following table, and then read its entry. Where an error code (Aurora MySQL) or a SQLSTATE (Aurora PostgreSQL) identifies the symptom, the table gives it.


| What you see | See | 
| --- | --- | 
| A client can't connect, connecting is slow, a connection drops, or a connection waits at a limit (Aurora MySQL) or is refused at a limit (Aurora PostgreSQL): 2003, 2002, or 2013 (Aurora MySQL); a TCP timeout, 53300, 08006, or 57P01 (Aurora PostgreSQL) | [Connecting fails, is slow, or drops](databaseclustergroups-ts-connections.md#databaseclustergroups-connecting-fails-or-is-slow) | 
| A connection or sign-in without TLS fails: 3159, 1045, or 2061 (Aurora MySQL); 28000, with a message that the group requires TLS connections (Aurora PostgreSQL) | [A sign-in without TLS fails](databaseclustergroups-ts-connections.md#databaseclustergroups-ts-connections-tls) | 
| A sign-in is refused, or the first statement after sign-in is refused: 1045, 3118, or 2013 at sign-in (Aurora MySQL); 28P01, 28000, or 3D000 (Aurora PostgreSQL) | [Sign-in is refused](databaseclustergroups-ts-connections.md#databaseclustergroups-authentication-errors-in-detail) | 
| You have an error code (Aurora MySQL) or a SQLSTATE (Aurora PostgreSQL) and want its meaning | [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md) for its meaning, and [Using error codes to troubleshoot](#databaseclustergroups-ts-using-error-codes) for its fix | 
| Routed statements for one member cluster fail, but direct connections to it work, including right after you add a data mapping or a scaleout table: 1429, 1105, or 1053 (Aurora MySQL); HV00N, 57P01, or 08006 (Aurora PostgreSQL) | [A member cluster is unreachable through the routing endpoint](databaseclustergroups-ts-stalls.md#databaseclustergroups-a-member-cluster-is-unreachable-through-the-router) | 
| Every client stalls at once, or latency rises everywhere | [Every client stalls or slows down](databaseclustergroups-ts-stalls.md#databaseclustergroups-every-client-stalls-or-slows-down) | 
| A statement is slow, runs too long, or waits on a lock, or an idle session holds locks: 1205 or 1317 (Aurora MySQL); 57014, 55P03, or 40P01 (Aurora PostgreSQL) | [Troubleshooting slow queries, long-running statements, and lock waits](databaseclustergroups-ts-slow-queries.md) | 
| One member cluster is much busier than the others | [Troubleshooting uneven load across member clusters](databaseclustergroups-ts-uneven-load.md) | 
| A statement is refused and doesn't run, for example because it reaches more than one member cluster: 1235 (Aurora MySQL); 0A000, 42P01, or 3F000 (Aurora PostgreSQL) | [A statement is refused](databaseclustergroups-ts-routing.md#databaseclustergroups-a-statement-is-refused) | 
| No rows, rows from an unexpected member cluster, or a retryable error after a mapping change: 1412 or 63928 (Aurora MySQL); 40001 (Aurora PostgreSQL) | [Wrong rows, or rows from an unexpected member cluster](databaseclustergroups-ts-routing.md#databaseclustergroups-wrong-or-surprising-results) | 
| A session setting, a variable or parameter, or a session pin behaves differently through the routing endpoint: 1179 (Aurora MySQL); 25001 or 22023 (Aurora PostgreSQL) | [A session behaves differently through the routing endpoint](databaseclustergroups-ts-routing.md#databaseclustergroups-a-session-behaves-differently-through-the-router) | 
| A data movement job stays in one phase, ends in Error, or is refused, or a read or write fails during its cutover: 63927 (Aurora MySQL); 57014 (Aurora PostgreSQL) | [A data movement job is stuck or failed](databaseclustergroups-ts-operations.md#databaseclustergroups-a-move-is-stuck-or-failed) | 
| A schema change reached some member clusters and not others: 1146 or 1054 (Aurora MySQL); 42P01 or 42703 (Aurora PostgreSQL) | [A schema change is half done](databaseclustergroups-ts-operations.md#databaseclustergroups-a-schema-change-is-half-done) | 
| An upgrade or a restore is refused, or a restore doesn't return what you expect | [An upgrade or restore problem](databaseclustergroups-ts-operations.md#databaseclustergroups-an-upgrade-or-restore-problem) | 

## Using error codes to troubleshoot
<a name="databaseclustergroups-ts-using-error-codes"></a>

An error from the routing endpoint carries a MySQL error number (Aurora MySQL) or a SQLSTATE (Aurora PostgreSQL). Match an error by its code and by the statement that you sent, not by the text alone, because one code covers several causes. In your application, handle errors by code, not by message text, because message texts can change between versions.

An error reaches your client through the routing endpoint from one of two places:
+ The routing layer. It refused the statement, or couldn't route it or deliver it. The pages in [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md) list these errors with their exact message texts and causes.
+ A member cluster. The routing layer sent the statement to a member cluster, and the member cluster returned the error with its own code and text. On Aurora PostgreSQL, the routing layer passes the SQLSTATE and text on unchanged. To find the member cluster and the statement, trace the session as described in [Tracing a session or statement across the group](databaseclustergroups-trace-session.md). Then troubleshoot the error on that member cluster as you do on any Aurora DB cluster.

No field of an error marks it as coming from the routing layer. On Aurora MySQL, an error packet carries only the error number, the SQLSTATE, and the message. On Aurora PostgreSQL, an error carries only the severity, the SQLSTATE, the message, and an optional detail and hint. Tell a routing-layer error from a member cluster error that has the same code by the code and the message together with the statement that you sent, or by tracing the session ([Tracing a session or statement across the group](databaseclustergroups-trace-session.md)).

Error `1235` (Aurora MySQL) or SQLSTATE `0A000` (Aurora PostgreSQL) from the routing layer means that the routing layer refused the statement and ran it on no member cluster. Don't retry the statement unchanged, because it returns the same error. Change the statement, or run it on a pinned session or a direct connection to the member cluster. For the statements that the routing layer refuses, see [A statement is refused](databaseclustergroups-ts-routing.md#databaseclustergroups-a-statement-is-refused).

On Aurora MySQL, some errors inside a transaction end only the statement, and the transaction stays open. For example, error `1235` for a statement that reaches a second member cluster, and error `1146`, leave the transaction open. Run `ROLLBACK`, not `COMMIT`, because a `COMMIT` commits the statements that ran before the error. Then fix the cause, and retry the whole transaction.

**Aurora PostgreSQL:** Any error inside a transaction block aborts the transaction. Later statements in the block fail with `25P02`, and a `COMMIT` rolls the transaction back and returns the command tag `ROLLBACK`. Run `ROLLBACK`, fix the cause, and then retry the whole transaction.

**Aurora MySQL:** By contrast, error `63928` (SQLSTATE `40001`) means the routing layer has already rolled the whole transaction back, because a mapping changed after the transaction's first routed statement. Don't send `COMMIT`. Retry the whole transaction from its first statement. If the session holds server-side prepared statements, the routing layer closes the connection instead, so reconnect and run the whole transaction again. For the full retry rule, see [Transaction errors and retries](databaseclustergroups-sessions.md#databaseclustergroups-when-a-mapping-change-reaches-an-open-transaction).

**Aurora PostgreSQL:** SQLSTATE `40001`, with a message that the routing mappings of the transaction changed and that you must retry the transaction, means that a data mapping changed under the statement. Outside a transaction block, the routing layer first re-sends a simple-query request up to 3 times. Inside a transaction block, run `ROLLBACK`, and then retry the whole transaction from its first statement. The session stays usable. For the full rule, see [Transaction errors and retries](databaseclustergroups-sessions.md#databaseclustergroups-when-a-mapping-change-reaches-an-open-transaction).

For what to retry after each kind of error, see [Retrying after an error](databaseclustergroups-queries.md#databaseclustergroups-queries-retries).

For an error that you can't explain, give AWS Support the exact statement, the error code or SQLSTATE and the message, and the version. On Aurora MySQL, give the version that the routing layer reports: read it with `SELECT VERSION();` at the routing endpoint. On Aurora PostgreSQL, give the version of each member cluster: read it with `SELECT aurora_version();` on each member cluster (direct).

To find the fix for an error, find its family in the following table. Read the meaning of the error on its error-code page, and then find its fix on the troubleshooting page.


| Error family | Message and cause (reference) | What to do (troubleshooting) | 
| --- | --- | --- | 
| Connection and sign-in | [Connection and sign-in errors](databaseclustergroups-errors-connection.md) | [Fixing connection and sign-in errors by code](databaseclustergroups-ts-connections.md#databaseclustergroups-ts-connections-error-fixes) | 
| Routing and data mappings | [Routing and data mapping errors](databaseclustergroups-errors-routing.md) | [Fixing routing and data mapping errors](databaseclustergroups-ts-routing.md#databaseclustergroups-ts-routing-error-fixes-routing) | 
| Scaleout tables and routing functions | [Scaleout table and routing function errors](databaseclustergroups-errors-scaleout.md) | [Fixing scaleout table and routing function errors](databaseclustergroups-ts-routing.md#databaseclustergroups-ts-routing-error-fixes-scaleout) | 
| Data movement | [Data movement errors](databaseclustergroups-errors-movement.md) | [Data movement error codes](databaseclustergroups-errors-movement.md#databaseclustergroups-data-movement-errors) | 
| Group limits | [Group limit errors](databaseclustergroups-errors-routing.md#databaseclustergroups-capacity-errors) | [Group limit errors](databaseclustergroups-errors-routing.md#databaseclustergroups-capacity-errors) | 
| Sessions, pins, and transactions | [Session and transaction errors](databaseclustergroups-errors-sessions.md) | [Fixing session and transaction errors](databaseclustergroups-ts-routing.md#databaseclustergroups-ts-routing-error-fixes-sessions) | 