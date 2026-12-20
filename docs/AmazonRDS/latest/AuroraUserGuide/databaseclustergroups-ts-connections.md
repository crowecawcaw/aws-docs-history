

# Troubleshooting connection and sign-in problems

A connection to the routing endpoint of a database cluster group for Aurora runs through the following layers: the client to the routing endpoint (DNS, the VPC endpoint, TLS), the routing layer, the routing layer to the member cluster, and the member cluster itself. The error code (Aurora MySQL) or the SQLSTATE (Aurora PostgreSQL) tells you which layer to check first. A direct connection to a member cluster uses only the last layer. For the full text of each error, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

## Connecting fails, is slow, or drops
<a name="databaseclustergroups-connecting-fails-or-is-slow"></a>

**Symptom.** A client can't connect to the routing endpoint, connecting is slow, a connection drops, or a query stops responding and times out. For a connection or a sign-in without TLS, see [A sign-in without TLS fails](#databaseclustergroups-ts-connections-tls). For a refused sign-in, see [Sign-in is refused](#databaseclustergroups-authentication-errors-in-detail).

**Check, cause, and fix.** Find what the client reports in the following table.


| The client reports | Check (where it runs) | Cause | Fix | 
| --- | --- | --- | --- | 
| Aurora MySQL: 2003 or 2002, ECONNREFUSED or ETIMEDOUT on connect | Client host: the host, port, and DNS resolution | The network path: DNS from the client's VPC, the endpoint's security group, or a tunnel | Correct the network path. For more information, see [Network access](databaseclustergroups-network.md) | 
| A connection timeout or Connection refused on connect, for example when psql connects (Aurora PostgreSQL) | Client host: the host, port 5432, and DNS resolution | The network path: DNS from the client's VPC, the endpoint's security group, or a tunnel | Correct the network path, and allow inbound TCP traffic on port 5432 from your application hosts. For more information, see [Network access](databaseclustergroups-network.md) | 
| A connection closes after it was idle or open for a long time. Aurora MySQL: 2013 Lost connection or 4031 on the next statement (Aurora MySQL) | Client: how long ago the connection opened, and when it last ran a statement | At its idle close after 30 minutes, the routing layer sends no error, and the next statement gets 2013. At the 12-hour maximum lifetime, a connection that is idle between statements first gets error 4031 (HY000), Connection closed: maximum connection lifetime reached. Older clients report 2013 instead ([Idle close and connection lifetime](databaseclustergroups-connection-management.md#databaseclustergroups-connection-management-idle-close)) | Reconnect. A write that was in progress might already be committed, so retry it only if it's safe to apply twice, or first check whether it was committed. For more information, see [Retrying after an error](databaseclustergroups-queries.md#databaseclustergroups-queries-retries). Set the pool's idle timeout and maximum connection lifetime below the routing layer's limits. Don't make your retry logic depend on an error cause | 
| A connection closes after it was idle or open for a long time (Aurora PostgreSQL) | Client: how long ago the connection opened, and when it last ran a statement | The routing layer closed the connection at its idle timeout or at its maximum connection lifetime. For an idle close, the routing layer's PostgreSQL log shows terminating connection due to idle-session timeout. For a session that was idle in an open transaction, it shows terminating connection due to idle-in-transaction timeout. As a result, work in that transaction fails. At the 12-hour maximum lifetime, the routing layer's PostgreSQL log shows terminating connection due to maximum connection lifetime | Reconnect. A write that was in progress might already be committed, so retry it only if it's safe to apply twice, or first check whether it was committed. For more information, see [Retrying after an error](databaseclustergroups-queries.md#databaseclustergroups-queries-retries). Set the pool's idle timeout and maximum connection lifetime below the routing layer's limits. For more information, see [Managing connections](databaseclustergroups-connection-management.md). Don't make your retry logic depend on an error cause | 
| Aurora MySQL: every client gets 2013 or 4031 at the same moment | Each member cluster (direct): its recent error log entries on each instance endpoint (queries after this table) | When the Aborted connection entries of the burst start in the same millisecond on every member cluster, the routing layer closed idle connections together. No single member cluster is the cause | Add jitter to the pool's idle timeout and maximum connection lifetime | 
| Every client loses its connection at the same moment (Aurora PostgreSQL) | Each member cluster (direct): its recent PostgreSQL log on each instance (command after this table) | When the disconnections of the burst start at the same time on every member cluster, no single member cluster is the cause | Add jitter to the pool's idle timeout and maximum connection lifetime | 
| Aurora MySQL: 2013 in the middle of a workload | AWS CLI: the member cluster's events. For more information, see [Working with Amazon RDS event notification](USER_Events.md). Each member cluster (direct): its recent error log entries (queries after this table) | A failover on the member cluster ended the connection. Work in an open transaction wasn't committed. A restart of the member cluster's writer, such as a reboot or a crash, has the same effect on every routed session that has a member cluster session there. So does a KILL of that member cluster session, or the member cluster's wait\_timeout or aurora\_transaction\_timeout. The connection ends when that member cluster session had an open transaction, a statement running, or prepared statements on it, or when the routing layer can't confirm that it had none. The client then gets error 1927 (70100), Connection was killed, or a lost connection, and the connection closes. Otherwise, the routing layer opens a new member cluster session without an error, and table locks are lost. If the new session can't open, the statement fails with 1105 or 1053, and the connection closes. On a pinned session, the client gets 1053 (08S01), The pinned target is unreachable; reconnect and pin again, and the connection closes | Reconnect, and run the whole transaction again. If routed statements then fail, see [A member cluster is unreachable through the routing endpoint](databaseclustergroups-ts-stalls.md#databaseclustergroups-a-member-cluster-is-unreachable-through-the-router). For a session timeout, bound the time that each transaction stays open in the application | 
| 57P01, terminating connection due to administrator command, in the middle of a workload (Aurora PostgreSQL) | AWS CLI: the member cluster's events. For more information, see [Working with Amazon RDS event notification](USER_Events.md). Each member cluster (direct): its recent PostgreSQL log (command after this table) | The routed session lost its member cluster session inside a transaction, and the routing layer ended the connection. Work in the open transaction wasn't committed. A failover, a restart of the member cluster's writer, or a pg\_terminate\_backend on the member cluster session has this effect. So does the member cluster's idle\_in\_transaction\_session\_timeout. Outside a transaction, the routing layer replaces a lost member cluster session without an error, unless a statement was in progress on it or it held prepared statements. In those cases the client gets FATAL 57P01 and the connection ends | Reconnect, and run the whole transaction again. If routed statements then fail, see [A member cluster is unreachable through the routing endpoint](databaseclustergroups-ts-stalls.md#databaseclustergroups-a-member-cluster-is-unreachable-through-the-router). For a session timeout, bound the time that each transaction stays open in the application | 
| Aurora MySQL: 1193 Unknown system variable on routed statements after the session sets a variable | Client: the SET statements that the application or the driver sends, for example at connect | The session set a variable that the member cluster doesn't know. The routing layer replays the session's settings on each member cluster that the session reaches | Correct or remove the variable, and then open a new connection | 
| 42704, unrecognized configuration parameter, or an invalid-value error, on a routed statement after the session sets a parameter (Aurora PostgreSQL) | Client: the SET statements that the application or the driver sends, for example at connect | The session set a parameter that the member cluster doesn't know, or gave it a value that the member cluster refuses. The routing layer stores the SET as written and replays it on the member cluster before the next routed statement, so that statement and every later routed statement fail until the session runs DISCARD ALL or reconnects. A parameter that the routing layer checks itself, such as TimeZone, fails at the SET | Correct or remove the parameter, and then open a new connection | 
| 22023, a message that starts with invalid value for parameter "client\_encoding": "<value>", at connect or on SET (Aurora PostgreSQL) | Client: the driver's encoding setting | A session in query routing mode accepts only UTF8, also spelled UTF-8 or UNICODE | Set client\_encoding to UTF8 in the client or the driver. See [Connecting with a client](databaseclustergroups-connecting.md#databaseclustergroups-connecting-to-the-routing-endpoint) | 
| Getting a connection from the pool times out (Aurora MySQL) | Client: the pool's acquisition timeout | The routing layer doesn't queue clients, so the pool acquisition timeout comes from the application's own pool. When a member cluster can't open a session, the statement fails with error 1053 (08S01), and the connection closes. When the routing layer's wait for a member cluster connection runs out, the statement fails with error 9501 (HY000), and the connection stays open. Over the routing layer's connection limits, a new connection gets error 1040 | Set the acquisition timeout to the wait that your application accepts. After 1053 or 1040, reconnect and retry with backoff. After 9501, retry the statement. Check each member cluster's load and connection limit (next row) | 
| Getting a connection from the pool times out, or the connection fails with 53300 or 08006 (Aurora PostgreSQL) | Client: the pool's acquisition timeout | The pool acquisition timeout comes from the application's own pool. When a member cluster doesn't accept a new session, a client that is signing in gets FATAL 53300. A signed-in client whose statement needs a new member cluster session gets FATAL 08006, and the connection closes. When the member cluster is at its max\_connections, or the member cluster user is at its CONNECTION LIMIT, the client gets the member cluster's 53300 error, not 08006. In passthrough mode, the sign-in fails with 53300 at severity ERROR. In query routing mode, the sign-in succeeds, the first statement that needs a new member cluster session gets FATAL 53300, and the connection closes. A signed-in client whose statement waits on a member cluster for a free backend process for more than 30 seconds by default gets 53300, timed out waiting for an available connection after <n> ms, and the connection closes. Over the routing endpoint's limits, a new connection gets FATAL 53300, sorry, too many clients already on this router (the limit is <n> connections), or connection rate limit exceeded: more than <n> new connections per second | Set the acquisition timeout to the wait that your application accepts. After 53300 or 08006, reconnect and retry with backoff. Check each member cluster's load and connection limit (next row) | 
| A query stops responding, then times out | Each member cluster (direct): connection counters and max\_connections (queries after this table) | The member cluster is slow, locked, or at its connection limit | Size and cap each pool against the max\_connections of every member cluster that it reaches. For more information, see [Managing connections](databaseclustergroups-connection-management.md) | 
| Aurora MySQL: connecting is slow rather than the statement | AWS CLI: AuroraSlowHandshakeCount and AuroraSlowConnectionHandleCount in CloudWatch for each member cluster's DBClusterIdentifier (command after this table) | These metrics are cumulative, so compare the change from one minute to the next. A rise on one member cluster only points at that member cluster | Investigate the member cluster whose counts rise. For a member cluster that stalls, see [Every client stalls or slows down](databaseclustergroups-ts-stalls.md#databaseclustergroups-every-client-stalls-or-slows-down) | 

------
#### [ Aurora MySQL ]

```sql
-- Runs at: member cluster endpoint (direct).
SELECT @@max_connections AS max_connections,
       (SELECT COUNT(*) FROM performance_schema.threads WHERE TYPE = 'FOREGROUND') AS foreground_threads;
```

------
#### [ Aurora PostgreSQL ]

```sql
-- Runs at: member cluster endpoint (direct).
SELECT current_setting('max_connections')::int AS max_connections,
       (SELECT count(*) FROM pg_stat_activity WHERE backend_type = 'client backend') AS client_backends;
```

------

**Aurora MySQL:** On each member cluster (direct), read the connection error counters. Rising `Aborted_connects` or `Connection_errors_%` values point at failed sign-ins on the member cluster. Rising `Aborted_clients` values point at clients that dropped their connections.

**Aurora PostgreSQL:** On each member cluster (direct), read the connection counts by database and by state. A count near `max_connections` points at a member cluster at its limit.

------
#### [ Aurora MySQL ]

```sql
-- Runs at: member cluster endpoint (direct).
SHOW GLOBAL STATUS LIKE 'Aborted_%';
SHOW GLOBAL STATUS LIKE 'Connection_errors%';
```

------
#### [ Aurora PostgreSQL ]

```sql
-- Runs at: member cluster endpoint (direct).
SELECT datname, numbackends FROM pg_stat_database WHERE datname IS NOT NULL;
SELECT state, count(*) FROM pg_stat_activity WHERE backend_type = 'client backend' GROUP BY state;
```

------

**Aurora PostgreSQL:** `pg_stat_activity` and `pg_stat_database` show only the sessions that are using a backend process. A routed session that holds no session state doesn't use one between transactions, so these views can show fewer sessions than the member cluster holds. To count every routed session on a member cluster, call `aurora_dbclustergroup_connections()` (direct). A row with a NULL `pid` is a session that isn't using a backend process now. The following query counts the routed sessions on a member cluster by connection source:

```sql
-- Runs at: member cluster endpoint (direct).
SELECT connection_source,
       count(*)   AS sessions,
       count(pid) AS sessions_using_a_backend
FROM aurora_dbclustergroup_connections()
GROUP BY connection_source;
```

**Aurora MySQL:** To find a restart or a failure around the time of a `2013`, read the recent warnings and errors in the member cluster's error log on each instance (direct). The table holds recent entries since the last restart.

**Aurora PostgreSQL:** To find a restart or a failure around the time of a dropped connection, read the member cluster's PostgreSQL log on each instance. To see disconnections in the log, turn on `log_disconnections` in the DB cluster parameter group. For more information, see [Aurora PostgreSQL database log files](USER_LogAccess.Concepts.PostgreSQL.md).

------
#### [ Aurora MySQL ]

```sql
-- Runs at: instance endpoint of each member cluster instance (direct).
SELECT LOGGED, PRIO, ERROR_CODE, LEFT(DATA, 200) AS message
FROM performance_schema.error_log
WHERE PRIO IN ('Warning', 'Error')
ORDER BY LOGGED DESC LIMIT 50;
```

------
#### [ Aurora PostgreSQL ]

```bash
# Runs at: AWS CLI, once for each instance of each member cluster.
aws rds describe-db-log-files --region {{REGION}} \
    --db-instance-identifier {{INSTANCE_ID}}
aws rds download-db-log-file-portion --region {{REGION}} \
    --db-instance-identifier {{INSTANCE_ID}} \
    --log-file-name {{LOG_FILE_NAME}} --output text
```

------

**Aurora MySQL:** If every client gets `2013` at the same moment, run the preceding error log query with `WHERE PRIO IN ('Warning', 'Error') OR ERROR_CODE = 'MY-010914'` on each instance endpoint of every member cluster. Compare the times of the `Aborted connection` entries of the burst.

**Aurora PostgreSQL:** If every client loses its connection at the same moment, read the preceding log on each instance of every member cluster. Compare the times of the disconnections of the burst.

**Aurora MySQL:** If connecting is slow rather than the statement, read `AuroraSlowHandshakeCount` and `AuroraSlowConnectionHandleCount` in CloudWatch for each member cluster's `DBClusterIdentifier`. Run the following AWS CLI command once for each member cluster. These metrics are cumulative, so compare the change from one minute to the next. A rise on one member cluster only points at that member cluster.

------
#### [ Aurora MySQL ]

```bash
aws cloudwatch get-metric-data --region {{REGION}} \
    --start-time {{START_TIME}} --end-time {{END_TIME}} \
    --metric-data-queries '[
      {"Id":"handshake","MetricStat":{"Metric":{"Namespace":"AWS/RDS","MetricName":"AuroraSlowHandshakeCount",
        "Dimensions":[{"Name":"DBClusterIdentifier","Value":"{{MEMBER_CLUSTER_ID}}"}]},"Period":60,"Stat":"Maximum"}},
      {"Id":"handle","MetricStat":{"Metric":{"Namespace":"AWS/RDS","MetricName":"AuroraSlowConnectionHandleCount",
        "Dimensions":[{"Name":"DBClusterIdentifier","Value":"{{MEMBER_CLUSTER_ID}}"}]},"Period":60,"Stat":"Maximum"}}
    ]'
```

------

On Aurora MySQL, the CloudWatch `DatabaseConnections` metric of a member cluster includes the sessions that the routing layer and data movement jobs open on it. For other connection errors that a member cluster also returns, see [Troubleshooting for Amazon Aurora](CHAP_Troubleshooting.md).

**Aurora PostgreSQL:** For other connection errors that a member cluster also returns, see [Troubleshooting for Amazon Aurora](CHAP_Troubleshooting.md).

To connect a member cluster session that dropped or stopped responding back to its session at the routing endpoint, see [Tracing a session or statement across the group](databaseclustergroups-trace-session.md). For a connection that waits on a lock, or for every client at once, see [Troubleshooting an unreachable member cluster or a stall](databaseclustergroups-ts-stalls.md).

**Aurora MySQL:** Sign-in doesn't open member cluster sessions. On Aurora MySQL, if the routing layer can't read the group's metadata for the router user during sign-in, the sign-in fails in one of two ways. The routing layer closes the connection with no error, which the client reports as `2013 Lost connection to MySQL server at 'reading authorization packet', system error: {{N}}`, or it sends error `1105` (HY000) `The router could not open a session for this connection` in place of the sign-in's OK and then closes the connection. Retry the connection with backoff. A member cluster session opens at the first statement that reaches that member cluster. If it doesn't open in time, that statement gets error `1053` (SQLSTATE `08S01`) `Member cluster session did not open in time; reconnect and retry the statement`, and the routing layer closes the connection. For the other errors at that point, see [Routing and data mapping errors](databaseclustergroups-errors-routing.md).

**Aurora PostgreSQL:** If the routing layer can't read the group's metadata during sign-in, the sign-in fails with FATAL `57P03` and a message that the routing layer metadata is unavailable and that you should retry the connection. Retry the connection with backoff. When the database name has a database-level data mapping, sign-in opens a session on that member cluster, and the member cluster applies the startup parameters at sign-in. Otherwise, sign-in doesn't open member cluster sessions. A member cluster session opens at the first statement that reaches that member cluster. A startup parameter that the member cluster refuses therefore fails that first statement, not the sign-in. For the other errors at that point, see [Routing and data mapping errors](databaseclustergroups-errors-routing.md).

**Aurora PostgreSQL:** If you re-create a database's database-level data mapping, by deleting it and inserting it again, new connections to that database can fail with that FATAL `57P03` for a moment. This lasts until the routing layer has the new mapping. To avoid it, change the mapping with an `UPDATE` that keeps its collocation group.

## A sign-in without TLS fails
<a name="databaseclustergroups-ts-connections-tls"></a>

**Aurora MySQL:** **Symptom.** A connection or a sign-in that doesn't use TLS fails. **Check.** In the client, check the driver's TLS setting and the TLS versions that it offers. On Aurora MySQL, also read the router user's `require_ssl` and `authentication_method` in `router_user_definition` ([Sign-in is refused](#databaseclustergroups-authentication-errors-in-detail)).

**Aurora PostgreSQL:** **Symptom.** A connection that doesn't use TLS fails, or a client that requires channel binding can't sign in. **Check.** In the client, check the `sslmode` and `channel_binding` settings and the TLS versions that the driver offers.

**Aurora MySQL:** **Cause.** Clients connect to the routing layer with TLS, and the routing layer connects to the member clusters with mutual TLS. The routing endpoint accepts only TLS 1.2 and TLS 1.3 and refuses a connection without TLS. On Aurora MySQL, the refused connection gets error `3159` after the credential and account-lock checks. A direct connection to a member cluster follows that member cluster's own TLS settings. For the settings and certificates, see [Encryption in transit (TLS) and at rest](databaseclustergroups-tls.md).

**Aurora PostgreSQL:** **Cause.** The routing endpoint accepts only TLS 1.2 and TLS 1.3 and refuses a connection without TLS. The refused connection gets FATAL `28000` before authentication. A direct connection to a member cluster follows that member cluster's own TLS settings. For the settings and certificates, see [Encryption in transit (TLS) and at rest](databaseclustergroups-tls.md).

**Fix.** Connect with TLS, and don't retry without it.
+ **Aurora MySQL:** A connection without TLS gets error `3159`.

  **Aurora PostgreSQL:** A connection without TLS gets `28000`, with a message that the group requires TLS connections.
+ **Aurora PostgreSQL:** A client that sets `channel_binding=require` fails, because the routing endpoint offers SCRAM-SHA-256 only, never SCRAM-SHA-256-PLUS. Set `channel_binding` to `prefer` or `disable`.
+ **Aurora MySQL:** A router user set to `REQUIRE SSL` gets error `1045` without TLS.
+ **Aurora MySQL:** A `caching_sha2_password` router user gets client error `2061` when the sign-in needs a full authentication, for example the first sign-in after a password change or after the routing layer restarts.

------
#### [ Aurora MySQL ]

Connect with TLS, for example with the `--ssl-mode=REQUIRED` option of the `mysql` client. For client TLS settings, see [TLS connections to Aurora MySQL DB clusters](AuroraMySQL.Security.md#AuroraMySQL.Security.SSL).

------
#### [ Aurora PostgreSQL ]

Connect with TLS, for example with `sslmode=require` in the `psql` connection string. For client TLS settings, see [Securing Aurora PostgreSQL data with SSL/TLS](AuroraPostgreSQL.Security.md#AuroraPostgreSQL.Security.SSL).

------

## Sign-in is refused
<a name="databaseclustergroups-authentication-errors-in-detail"></a>

**Symptom.** A sign-in at the routing endpoint is refused, the connection closes during sign-in, or the connection opens and its first statement is refused.

**Check.** At the routing endpoint, as a router user with `dbclustergroup_user_admin`, read the router user's definition ([router\_user\_definition](databaseclustergroups-sysviews-router-user-definition.md)). On Aurora MySQL, the definition gives the user name's host parts, authentication method, and lock state. Then find the message in the following table.

------
#### [ Aurora MySQL ]

```sql
-- Runs at: routing endpoint.
SELECT username, host, authentication_method, require_ssl, account_locked
FROM dbclustergroup_sys.router_user_definition
WHERE username = '{{USER_NAME}}';
```

------
#### [ Aurora PostgreSQL ]

```sql
-- Runs at: routing endpoint.
SELECT * FROM dbclustergroup_sys.router_user_definition
WHERE username = '{{USER_NAME}}';
```

------

**Cause.** The routing layer checks authentication against the group's router users at connection time, before it opens any member cluster session. A failed sign-in never reaches a member cluster, and a member cluster user can't sign in at the routing endpoint. On Aurora PostgreSQL, the exception is passthrough: when the routing endpoint parameter `enable_direct_passthrough` is `1`, you can sign in as a member cluster user without a router user, for a database that has a database-level mapping only. For more information, see [Passthrough authentication for Aurora PostgreSQL](databaseclustergroups-passthrough-authentication.md). The member cluster that owns the data checks authorization at statement time, so a credential that connects can still be refused on its first statement. For more information, see [Router users and routing layer privileges](databaseclustergroups-router-users.md).

**Fix.** Find the case in the following table, or in the details that follow.


| You see | Cause | Fix | 
| --- | --- | --- | 
| The connection opens, and the first statement fails with a permission error (Aurora MySQL) | The member cluster that owns the data checks authorization. The member cluster user of the same name might not exist there, or might lack a grant | Create the member cluster user on that member cluster, and grant it the privileges it needs. Handle a permission failure where you handle statement errors | 
| The connection opens, and the first statement fails with a permission error (Aurora PostgreSQL) | The member cluster that owns the data checks authorization. The member cluster user of the same name might not exist there (SQLSTATE 28000, a message that starts with connection is not allowed, with the detail role "<name>" does not exist), or might lack a grant (SQLSTATE 42501) | Create the member cluster user on that member cluster, and grant it the privileges it needs. Handle a permission failure where you handle statement errors | 
| The same credential succeeds on one member cluster and fails on another (Aurora MySQL) | Each member cluster answers for its own accounts and grants, and the group doesn't make a user name unique across member clusters | Read the account and its grants on the member cluster that refused the statement. Keep your naming scheme unique across member clusters | 
| The same credential succeeds on one member cluster and fails on another (Aurora PostgreSQL) | Each member cluster answers for its own roles and grants | Read the role and its grants on the member cluster that refused the statement, over a direct connection. Keep the same role name and grants on every member cluster | 
| A password change, a grant, or a revocation has no effect on a new connection (Aurora MySQL) | Authentication and authorization data is eventually consistent across the routing layer | Retry the step that depends on the change. There is no FLUSH PRIVILEGES statement that forces it | 
| A password change, a grant, or a revocation has no effect on a new connection (Aurora PostgreSQL) | Authentication and authorization data is eventually consistent across the routing layer. After a password change, the old password can keep working for a short time | Retry the step that depends on the change | 
| The routing endpoint refuses new connections, and open sessions keep working (Aurora MySQL) | Part of the routing layer can't refresh its authentication data | Take no action. AWS manages the recovery, and open sessions aren't affected | 
| The affected part of the routing layer stops taking new connections, which go to the rest of the routing layer, and open sessions keep working (Aurora PostgreSQL) | Part of the routing layer can't refresh its authentication data | Take no action. AWS manages the recovery, and open sessions aren't affected | 
| A member cluster user's credentials are refused at the routing endpoint (Aurora MySQL) | The routing endpoint signs in router users only. On Aurora MySQL, the routing endpoint refuses a user name with no matching router user, and doesn't fall back to the member cluster's own accounts | Create a router user with that name at the routing endpoint, or connect to the member cluster endpoint directly | 
| A member cluster user's credentials are refused at the routing endpoint (Aurora PostgreSQL) | By default, only router users can log in at the routing endpoint. With passthrough authentication on, you can also log in as a member cluster user, but only to a database that has a database-level mapping | Create a router user with that name at the routing endpoint, or connect to the member cluster endpoint directly | 

**Aurora MySQL:** Router users take `caching_sha2_password` (the default) or `mysql_native_password`. IAM database authentication for router users isn't available at preview (see [IAM database authentication](databaseclustergroups-iam.md#databaseclustergroups-iam-db-auth)). Most failed sign-ins return `1045`. The routing layer matches a host part against the client IP address and doesn't resolve host names. The routing layer applies `PASSWORD EXPIRE` at sign-in. A client that supports expired passwords signs in and must reset the password before it runs other statements; other clients get error `1862`. `REQUIRE` accepts only `NONE` and `SSL`. `FLUSH PRIVILEGES` isn't supported or needed.

**Aurora PostgreSQL:** Router users sign in with SCRAM-SHA-256 only. IAM database authentication isn't available for router users. An IAM token sent as the password fails with `28P01`, and `GRANT rds_iam` at the routing endpoint fails with `42704`, `role "rds_iam" does not exist`. A `CREATE ROLE` or `ALTER ROLE` with an MD5 password hash fails with `0A000`, `an MD5 password hash is not supported; give the password in plain text or as a SCRAM-SHA-256 verifier`. A router user has one password. To rotate a password without downtime, create a second router user, move your clients, and then drop the old one. A password past its `VALID UNTIL` time fails as a wrong password does. The routing layer truncates a user name longer than 63 bytes, as Aurora PostgreSQL does.

**Aurora MySQL:** In the following table, `<USER_NAME>` is the router user name and `<HOST>` is its host part. Run each fix at the routing endpoint.

**Aurora PostgreSQL:** In the following table, `<name>` is the router user name. Run each fix at the routing endpoint, unless the fix names a member cluster.

**Aurora MySQL:** The host in a `1045` message from the routing endpoint is your client's IP address. A client that sends no password can also get client error `2027` (Malformed packet). Configure it to send the router user's password.


| Message (code) (Aurora MySQL) | Cause | Fix | Message (SQLSTATE) (Aurora PostgreSQL) | Cause | Fix | 
| --- | --- | --- | --- | --- | --- | 
| <a name="databaseclustergroups-access-denied-for-user-user-name-host-using-password-yes"></a>Access denied for user '<USER\_NAME>'@'<HOST>' (using password: YES) (1045, SQLSTATE 28000) (Aurora MySQL) | No router user has this name, no host part matches the client IP address, the password is wrong, or the router user is set to REQUIRE SSL and the connection doesn't use TLS. An unsupported plugin returns Plugin '<PLUGIN\_NAME>' is not loaded (1524, SQLSTATE HY000) | First read the routing layer's error log entries for the sign-in ([Error log entries for failed sign-ins](#databaseclustergroups-router-error-log-entries)). Then create the router user, or add a host part that matches: an IP address, a CIDR range such as 10.24.34.0/23, an address and netmask, or a pattern such as 10.24.34.%. Reset the password or plugin with ALTER USER, as a router user with dbclustergroup\_user\_admin who also holds each router privilege of that user with the grant option. Connect with TLS | 
| <a name="databaseclustergroups-password-authentication-failed"></a>password authentication failed for user "<name>" (28P01) (Aurora PostgreSQL) | The password is wrong, no router user has this name, the password expired, or the client sent an IAM token as the password. For a member cluster user without a router user, passthrough authentication is off, the database has no database-level mapping, or the member cluster stores the password as an MD5 hash | First read the routing layer's log entries for the sign-in ([Error log entries for failed sign-ins](#databaseclustergroups-router-error-log-entries)). Don't retry the same credentials. Create the router user, or reset the password with ALTER ROLE ... PASSWORD as a router user with dbclustergroup\_user\_admin who also holds each router privilege of that user with the admin option. For a member cluster user, see [Sign-in and session behavior](databaseclustergroups-passthrough-authentication.md#databaseclustergroups-passthrough-authentication-behavior) | 
| <a name="databaseclustergroups-role-not-permitted-to-log-in"></a>role "<name>" is not permitted to log in (28000), at sign-in (Aurora PostgreSQL) | The router user has NOLOGIN. Or the name starts with pg\_ or rds\_, in any letter case, or is the name of an internal Aurora role, such as rdsadmin | Confirm that nobody set NOLOGIN on purpose, for example to remove access. Then set the router user back to LOGIN. Otherwise, sign in as a router user with another name. See [Creating a router user](databaseclustergroups-router-users.md#databaseclustergroups-router-users-create) | 
| A message that starts with connection is not allowed (28000), with the detail role "<name>" is not permitted to log in, on the first routed statement (Aurora PostgreSQL). The message names an internal number in place of the member cluster, and the role | The member cluster user with the same name has NOLOGIN on that member cluster | On each member cluster, over a direct connection, give the member cluster user LOGIN. See [Router users and member cluster users](databaseclustergroups-router-users.md#databaseclustergroups-managing-router-users-and-member-cluster-users) | 
| database "<name>" does not exist (3D000), with the hint Connect to database "postgres\_dbclustergroup", or to a database that has a data mapping. (Aurora PostgreSQL) | The database name isn't postgres\_dbclustergroup, and no data mapping names it. When you omit dbname, psql uses your user name as the database | Set dbname to postgres\_dbclustergroup or to a database that a data mapping names. See [Connecting with a client](databaseclustergroups-connecting.md#databaseclustergroups-connecting-to-the-routing-endpoint) | 
| <a name="databaseclustergroups-access-denied-for-user-user-name-host-using-password-no"></a>Access denied for user '<USER\_NAME>'@'<HOST>' (using password: NO) (1045, SQLSTATE 28000) (Aurora MySQL) | The client sent no password | Configure the client to send the router user's password | 
| fe\_sendauth: no password supplied (client) (Aurora PostgreSQL) | The client sent no password. The routing layer always asks a router user for a password | Configure the client to send the router user's password | 
| <a name="databaseclustergroups-access-denied-for-user-user-name-host-account-is-locked"></a>Access denied for user '<USER\_NAME>'@'<HOST>'. Account is locked. (3118, SQLSTATE HY000) (Aurora MySQL) | The credentials are correct, and the router user is locked. A wrong password for a locked router user returns 1045 | Confirm that nobody locked it on purpose, for example to remove access. Then run ALTER USER '<USER\_NAME>'@'<HOST>' ACCOUNT UNLOCK; as a router user with dbclustergroup\_user\_admin. New sign-ins read the lock state | 
| Your password has expired. To log in you must change it using a client that supports expired passwords. (1862) (Aurora MySQL) | The router user's password expired | From another session, as a router user with dbclustergroup\_user\_admin who also holds each router privilege of that user with the grant option, reset the password with ALTER USER '<USER\_NAME>'@'<HOST>' IDENTIFIED BY '<NEW\_PASSWORD>'; | 
| Authentication plugin 'caching\_sha2\_password' cannot be loaded (2059, client) (Aurora MySQL) | The client is too old to support caching\_sha2\_password, the router user's plugin | Use a newer client. For a client that can't support caching\_sha2\_password, create the router user with mysql\_native\_password | 
| <a name="databaseclustergroups-lost-connection-to-mysql-server-at-reading-authorization-pac"></a>Lost connection to MySQL server at 'reading authorization packet', system error: {{N}} (2013, client) (Aurora MySQL) | The routing layer closed the sign-in with no error, because it couldn't read the router user, or because the client didn't finish the sign-in before a timeout. The routing layer writes no error log entry for these cases | Try again. If the error continues, contact AWS Support | 

The routing layer doesn't lock a router user after failed sign-ins.

**Aurora MySQL:** The routing layer accepts `COM_CHANGE_USER`, for example the `mysql` client `\u` command or a driver's change-user call. It resets the session, as Aurora MySQL does, signs in the requested router user, and opens a new session with the database that the request names. If the routing layer can't reset the session or open the new one, the client gets error `1105` (SQLSTATE `HY000`), and the routing layer closes the connection. If the sign-in of the requested user fails, the client gets the sign-in errors in the preceding table.

### Error log entries for failed sign-ins
<a name="databaseclustergroups-router-error-log-entries"></a>

**Aurora MySQL:** For most failed sign-ins, the routing layer writes an error log entry with more detail than the client's error. It writes none when it closes a sign-in without an error. On Aurora MySQL, the entries use the MySQL 8.0 error log format. Each part of the routing layer writes its own log stream, so search every log stream in the log group.

**Aurora PostgreSQL:** For a failed sign-in, the routing layer writes a `FATAL` line to its PostgreSQL log. A failed password sign-in writes only the message line, with no detail or hint. It writes these lines even when `enable_cloudwatch_logs_exports` is empty. Each line starts with the prefix `%t:%r:%u@%d:[%p]:`, where `%r` is the client IP address and port, and `[%p]` is the routing layer's connection ID, not a member cluster process ID. Before the client sends its startup message, the user and the database show as `[unknown]`. For the log group, see [Logs for database cluster groups for Aurora](databaseclustergroups-logging.md).


| Error log entry | Meaning | 
| --- | --- | 
| [MY-010926] [Router] Access denied for user '<USER\_NAME>'@'<CLIENT\_IP>' (using password: NO) (Aurora MySQL) | The client sent no password. | 
| [MY-010926] [Router] Access denied for user '<USER\_NAME>'@'<CLIENT\_IP>' (using password: YES) (Aurora MySQL) | The client sent a password, and the sign-in wasn't accepted. | 
| FATAL: password authentication failed for user "<name>" (Aurora PostgreSQL) | The client sent a password, and the sign-in wasn't accepted. | 
| FATAL: role "<name>" is not permitted to log in (Aurora PostgreSQL) | The router user has NOLOGIN, or the name is reserved. | 
| LOG: connection received: host=<client\_ip> port=<port> (Aurora PostgreSQL) | The client reached the routing layer. Look for the next line with the same connection ID. This line is written only when postgresql is in enable\_cloudwatch\_logs\_exports and log\_connections includes receipt. | 
| [MY-010914] [Router] Plugin '<PLUGIN\_NAME>' is not loaded (Aurora MySQL) | The router user uses an authentication plugin that the routing layer doesn't support. | 
| [MY-010927] [Router] Access denied for user '<USER\_NAME>'@'<CLIENT\_IP>'. Account is locked. (Aurora MySQL) | The credentials are correct, and the router user is locked. | 

## Fixing connection and sign-in errors by code
<a name="databaseclustergroups-ts-connections-error-fixes"></a>

The following table gives what to do for each connection and sign-in error, by its error code (Aurora MySQL) or SQLSTATE (Aurora PostgreSQL) and a short form of its message. For the message text and cause of each error, see [Connection and sign-in errors](databaseclustergroups-errors-connection.md).


| Aurora MySQL code (SQLSTATE) (Aurora MySQL) | Error | What to do | SQLSTATE (Aurora PostgreSQL) | Error | What to do | 
| --- | --- | --- | --- | --- | --- | 
| 1045 (28000) (Aurora MySQL) | Aurora MySQL: Access denied for user '<USER\_NAME>'@'<HOST>' (using password: YES) | Do the step for the cause: create the router user at the routing endpoint, add a host part that matches the client IP address, reset the password, change the plugin to caching\_sha2\_password, or connect with TLS. See [Sign-in is refused](#databaseclustergroups-authentication-errors-in-detail). | 
| 28P01 (Aurora PostgreSQL) | password authentication failed for user "<name>" | Do the step for the cause: create the router user at the routing endpoint, or reset the password. Don't send an IAM token. See [Sign-in is refused](#databaseclustergroups-authentication-errors-in-detail). | 
| 1045 (28000) (Aurora MySQL) | Access denied for user '<USER\_NAME>'@'<HOST>' (using password: NO) | Configure the client to send the password of the router user. | 
| 3118 (HY000) (Aurora MySQL) | Access denied for user '<USER\_NAME>'@'<HOST>'. Account is locked. | Confirm that nobody locked the router user on purpose. Then, as a user with the dbclustergroup\_user\_admin privilege, run ALTER USER '<USER\_NAME>'@'<HOST>' ACCOUNT UNLOCK; at the routing endpoint. | 
| 2061 (client) (Aurora MySQL) | Authentication plugin 'caching\_sha2\_password' reported error: Authentication requires secure connection. | Connect with TLS. For client TLS settings, see [TLS connections to Aurora MySQL DB clusters](AuroraMySQL.Security.md#AuroraMySQL.Security.SSL). | 
| 2013 (client) (Aurora MySQL) | Lost connection to MySQL server at 'reading authorization packet', system error: {{N}} | Try again. If the error continues, contact AWS Support. See [Sign-in is refused](#databaseclustergroups-authentication-errors-in-detail). | 
| 3159 (HY000) (Aurora MySQL) | A connection without TLS | Connect with TLS, for example with the --ssl-mode=REQUIRED option of the mysql client. See [A sign-in without TLS fails](#databaseclustergroups-ts-connections-tls). | 
| 28000 (Aurora PostgreSQL) | A message that the group requires TLS connections | Connect with TLS, for example with sslmode=require. See [A sign-in without TLS fails](#databaseclustergroups-ts-connections-tls). | 
| 28000 (Aurora PostgreSQL) | role "<name>" is not permitted to log in | Set the router user to LOGIN, or sign in with a name that isn't reserved. See [Creating a router user](databaseclustergroups-router-users.md#databaseclustergroups-router-users-create). | 
| 28000 (Aurora PostgreSQL) | A message that starts with connection is not allowed and names an internal number in place of the member cluster, and the role, on the first routed statement | Give the member cluster user LOGIN on each member cluster (direct). | 
| 3D000 (Aurora PostgreSQL) | database "<name>" does not exist | Connect to postgres\_dbclustergroup or to a database that a data mapping names. | 
| 22023 (Aurora PostgreSQL) | A message that starts with invalid value for parameter "client\_encoding": "<value>", for a session in query routing mode | Set client\_encoding to UTF8. See [Connecting with a client](databaseclustergroups-connecting.md#databaseclustergroups-connecting-to-the-routing-endpoint). | 
| 53300 (Aurora PostgreSQL) | A member cluster doesn't accept new sessions at sign-in, or, for a signed-in client, the member cluster's own 53300 when the member cluster is at its max\_connections or the member cluster user is at its CONNECTION LIMIT, or timed out waiting for an available connection after <n> ms when no backend process on a member cluster frees up in time, or sorry, too many clients already on this router (the limit is <n> connections), or connection rate limit exceeded: more than <n> new connections per second | Reconnect with backoff. Cap your pools, and spread new connections over time. Check the member cluster's load, its max\_connections, and the member cluster user's CONNECTION LIMIT. See [Connecting fails, is slow, or drops](#databaseclustergroups-connecting-fails-or-is-slow). | 
| 08006 (Aurora PostgreSQL) | A member cluster doesn't accept a new session for a signed-in client, or the routing layer can't open it, and the connection ends. When the member cluster is at its max\_connections, or the member cluster user is at its CONNECTION LIMIT, the client gets 53300 instead | Reconnect and retry with backoff. Check the member cluster's load. | 
| 2013 (client) (Aurora MySQL) | Lost connection to MySQL server during query | Open a new connection, and run the whole transaction again. A write that was in progress might already be committed, so retry it only if it's safe to apply twice. See [Idle close and connection lifetime](databaseclustergroups-connection-management.md#databaseclustergroups-connection-management-idle-close) and [Retrying after an error](databaseclustergroups-queries.md#databaseclustergroups-queries-retries). | 
| 57P01 (Aurora PostgreSQL) | terminating connection due to administrator command | Open a new connection, and run the whole transaction again. A write that was in progress might already be committed, so retry it only if it's safe to apply twice. See [Retrying after an error](databaseclustergroups-queries.md#databaseclustergroups-queries-retries). | 
| 57P03 (Aurora PostgreSQL) | the database cluster group metadata is temporarily unavailable, on a statement or a mapping change. At sign-in, a FATAL message that the routing layer metadata is unavailable and that you should retry the connection | Retry the connection with backoff. | 
| 42939 (Aurora PostgreSQL) | role name "<name>" is reserved, when you create or rename a router user | Choose a name that doesn't start with pg\_, rds, or dbclustergroup\_. See [Creating a router user](databaseclustergroups-router-users.md#databaseclustergroups-router-users-create). | 
| 0A000 (Aurora PostgreSQL) | an MD5 password hash is not supported; give the password in plain text or as a SCRAM-SHA-256 verifier | Give the password in plain text or as a SCRAM-SHA-256 verifier. | 
| 0A000 (Aurora PostgreSQL) | ALTER ROLE ... SET is refused at the routing endpoint | Set the parameter in the session or in the client's connection settings. | 
| 1227 (42000) (Aurora MySQL) | Access denied; you need the '<DBCLUSTERGROUP\_PRIVILEGE>' privilege for this operation | Grant the privilege for database cluster groups for Aurora to the router user. Grant data privileges, such as SELECT, to the member cluster user on each member cluster. See [Router users and routing layer privileges](databaseclustergroups-router-users.md). | 
| 42501 (Aurora PostgreSQL) | permission denied: must have role "<DBCLUSTERGROUP\_PRIVILEGE>" | Grant the privilege for database cluster groups for Aurora to the router user. Grant data privileges, such as SELECT, to the member cluster user on each member cluster. See [Router users and routing layer privileges](databaseclustergroups-router-users.md). | 
| 1396 (HY000) (Aurora MySQL) | String '<value>' is too long for user name (should be no longer than 32), or String '<value>' is too long for host name (should be no longer than 255) | Use a shorter name. For the limits, see [Limitations and considerations for database cluster groups for Aurora](databaseclustergroups-limitations.md). | 