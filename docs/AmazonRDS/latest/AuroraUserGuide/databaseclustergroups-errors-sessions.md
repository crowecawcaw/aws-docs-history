

# Session and transaction errors

Use the following tables to find the cause of a session error that the routing endpoint of a database cluster group for Aurora returns. For what to do about each error, see [Fixing session and transaction errors](databaseclustergroups-ts-routing.md#databaseclustergroups-ts-routing-error-fixes-sessions). For Aurora MySQL, the table covers session pins, session settings, ending a session, XA transactions on a pinned session, and writes that the routing layer rejects during the cutover of a data movement job. For Aurora PostgreSQL, the table covers session pins, session settings, ending a session, and transaction statements. Through the routing layer, each transaction runs on one member cluster. For how pins and transactions work, see [Sessions, transactions, and session pinning](databaseclustergroups-sessions.md).

For a retryable error after a mapping change, or a transaction refused across member clusters, see [Routing and data mapping errors](databaseclustergroups-errors-routing.md). On Aurora MySQL, for a connection that closes with no error, see [Connection and sign-in errors](databaseclustergroups-errors-connection.md). On Aurora PostgreSQL, for a read or write refused during the cutover of a move, see [Data movement errors](databaseclustergroups-errors-movement.md). For errors at sign-in, see [Connection and sign-in errors](databaseclustergroups-errors-connection.md).

## Session and transaction error codes
<a name="databaseclustergroups-errors-sessions-codes"></a>

The following table lists one error in each row.

------
#### [ Aurora MySQL ]


| Aurora MySQL code (SQLSTATE) | Message | Cause | 
| --- | --- | --- | 
| 1179 (25000) | You are not allowed to pin in a transaction. COMMIT or ROLLBACK first., or You are not allowed to unpin in a transaction. COMMIT or ROLLBACK first. | The session set or cleared router\_cluster\_pin inside an open transaction. On Aurora MySQL with autocommit = 0, the first read or write opens a transaction. | 
| 64004 (42000) | Member cluster '<alias>' doesn't exist | The pin names an alias that isn't a member cluster alias of the group. | 
| 1231 (42000) | The router\_cluster\_pin value must be a quoted string, The router\_cluster\_pin variable takes a single value, or Member cluster and database name must both be non-empty | The value isn't a single-quoted string, assigns more than one value, has an empty alias or database part, or the session's character set isn't utf8mb4. | 
| 1049 (42000) | Unknown database '<db>', or The member cluster rejected the pin | The database in the pin doesn't exist on the target member cluster, or the member cluster refused the pin. The routing layer refuses the pin, and the previous pin stays in effect. | 
| 1045 (28000) | Access denied for user '<user>'@'<host>' (no matching account on cluster) | A pin couldn't sign in to the target member cluster, because the member cluster has no user with the router user's name. The routing layer refuses the pin, and the previous pin stays in effect. | 
| 3170 (HY000) | The member cluster is not accepting new sessions. Retry later. | The target member cluster isn't accepting new sessions. The routing layer refuses the pin, and the previous pin stays in effect. | 
| 1429 (HY000) | The member cluster is unreachable, or Internal routing error | The target member cluster can't be reached, or the routing layer couldn't commit the pin. The routing layer refuses the pin, and the previous pin stays in effect. | 
| 1192 (HY000) | The session is not pinned, A pin is already in progress, or The session holds table locks. UNLOCK TABLES first. | An unpin ran in a session that isn't pinned, a pin started while another pin was in progress, or the session holds table locks. | 
| 1228 (HY000) | The router\_cluster\_pin variable may only be set at SESSION scope | The statement set router\_cluster\_pin with SET GLOBAL or SET LOCAL. | 
| 1162 (42000) | The session state to replay on the member cluster does not fit in one request. | The session state to replay on the member cluster doesn't fit in one request. | 
| 1049 or 1146 | Unknown database '<name>' or Table '<db>.<table>' doesn't exist in a pinned session | The pinned session used a router name. A pinned session passes statements through to the member cluster unchanged, so it uses the cluster names on that member cluster. | 
| 63927 (HY000) | Cannot read `<db>`.`<table>` while data movement job '<job\_id>' is in progress, Cannot write to `<db>`.`<table>` while data movement job '<job\_id>' is in progress, or Cannot execute DDL on `<db>`.`<table>` while data movement job '<job\_id>' is in progress. When the job moves a database mapping, the message names only the database. | Reads and writes are blocked during the cutover of a data movement job. Schema changes are blocked throughout the job. Retry the statement after the cutover. Retry a schema change after cleanup\_status reads Complete in move\_info. | 
| 1927 (70100) | Connection was killed | A member cluster session was lost while the session had an open transaction, a running statement, or prepared statements on it. The routing layer sends this as a fatal error and closes the connection. Reconnect and run the whole transaction again. During a cutover, error 1180 on COMMIT also means the transaction was rolled back; retry the whole transaction on the same connection. During a cutover, error 1317 stops the statement. If the connection is still open, roll the transaction back and retry it. If the connection closed, reconnect and retry the whole transaction. | 
| 1094 (HY000) | Unknown thread id: <id> | No session at the routing endpoint has this ID. KILL reaches sessions on every part of the routing layer. Error 1095 means that you don't own the session and lack dbclustergroup\_connection\_admin, or that another user's session is running a statement and your member cluster user lacks CONNECTION\_ADMIN on that member cluster. | 
| 1179 (25000) | You are not allowed to unpin in a transaction. COMMIT or ROLLBACK first. | The pinned session has an XA transaction that is active, after XA START, or idle, after XA END. A prepared XA transaction, or one ended with XA COMMIT ... ONE PHASE, doesn't block the unpin. | 
| 1399 | XAER\_RMFAIL: The command cannot be executed when global transaction is in the ACTIVE state | XA COMMIT ran while the XA transaction was still active. The transaction stays active. | 
| 1235 (42000) | This operation is not supported in query routing mode. Use the cluster endpoint directly or pin the session to a member cluster. | The session isn't pinned. Query routing mode rejects every XA statement. | 
| The member cluster's own error, such as 1193 (HY000) or 1231 (42000) | The member cluster's message, such as Unknown system variable '<name>', followed by  - reset the connection (COM\_RESET\_CONNECTION, mysql 'resetconnection', or reconnect) and re-apply your session settings. | The routing layer accepts a SET of a variable that it doesn't hold without checking it, and applies it with the session's next statement on each member cluster. A member cluster rejected the variable or its value, so that statement fails. The routing layer keeps the SET, so every later statement on a member cluster fails the same way. Reset the connection or reconnect, and then set only variables and values that every member cluster accepts. The same applies to other errors for a rejected setting, such as 1232, 1298, or 1273. | 

------
#### [ Aurora PostgreSQL ]


| SQLSTATE | Message | Cause | 
| --- | --- | --- | 
| 25001 | not allowed to pin in a transaction block, or the same message with unpin. The hint is Commit or roll back the transaction first. | The session set or cleared router\_cluster\_pin inside a transaction block. The error aborts the transaction, so a later COMMIT rolls back. Run ROLLBACK, and then repeat the command. | 
| 42704 | member cluster "<alias>" doesn't exist | The pin names an alias that isn't a member cluster alias of the group. | 
| 22023 | the pin must name a database as 'member\_cluster/database' | The pin value doesn't name a database in the form 'alias/database'. See [Running queries](databaseclustergroups-queries.md). | 
| 3D000 | database "<name>" does not exist | The pin names a database that doesn't exist on the member cluster. The routing layer refuses the pin, and the session stays as it was. | 
| 22023 | "router\_cluster\_pin" value must be a quoted string | The pin value isn't a single-quoted string. | 
| 22023 | "router\_cluster\_pin" takes a single value | The pin gives more than one value. | 
| 22023 | routing-function member cluster "<expr>" is not supported | The pin gives a routing function expression instead of a member cluster alias. | 
| 42601 | a pinning command must be the only statement in the query | The pin command shares one query string with other statements. | 
| HV014 | the member cluster is not accepting new sessions. The hint is Retry later. | The target member cluster is at its connection limit. The routing layer refuses the pin, and the session stays as it was. | 
| HV00N | the member cluster is unreachable | The target member cluster has no healthy endpoint. The routing layer refuses the pin, and the session stays as it was. | 
| HV00L | the member cluster rejected the pin | The member cluster returned an error to the pin, or the session holds a SET that the member cluster rejects. The routing layer refuses the pin, and the session stays as it was. For a rejected SET, run DISCARD ALL, and then pin again. | 
| HV000 | internal routing error | The member cluster accepted the pin, but the routing layer couldn't complete it. The routing layer refuses the pin, and the session stays as it was. Retry the pin. | 
| 22023 | the session is not pinned | An unpin ran in a session that isn't pinned. | 
| 55P03 | a pin is already in progress | A pin started while another pin was in progress. | 
| 22023 | "router\_cluster\_pin" may only be set at session scope | The statement set router\_cluster\_pin with SET LOCAL. | 
| 0A000 | pinning a session is not supported through the extended query protocol | A session that isn't pinned sends the pin command with the extended query protocol. Send it with the simple query protocol. | 
| 42704 | unrecognized configuration parameter "router\_cluster\_pin" | A pinned session sends the unpin or a new pin with the extended query protocol. The member cluster runs it, and the session stays pinned. Send it with the simple query protocol. | 
| 22023 | <parameter> is "<value>", which this version of Aurora database cluster group doesn't support. The hint tells you to set the parameter to UTF8 on the pinned session and retry the unpin or the pin. | An unpin or a new pin ran while the pinned session had a client\_encoding other than UTF8. | 
| The member cluster's own error, such as 42P01 | The member cluster's message, such as relation "<schema>.<table>" does not exist | The pinned session used a router name. A pinned session passes statements to the member cluster unchanged. | 
| 57P01 | The pinned target is unreachable; reconnect and pin again | The pinned session lost its member cluster connection between requests. The routing layer closes the connection. Reconnect and pin again. | 
| 57P01 | terminating connection due to administrator command | A call to pg\_terminate\_backend ended the session. Or the session lost its member cluster session while it had an open transaction or prepared statements that can't be prepared again. The connection closes. Reconnect and rerun the transaction. | 
| 01000 (WARNING) | PID <pid> is not a PostgreSQL backend process | No session at the routing endpoint has this process ID. pg\_cancel\_backend or pg\_terminate\_backend returns f. A process ID that another part of the routing layer holds is found when you call the function with the simple query protocol. | 
| 0A000 | pg\_cancel\_backend and pg\_terminate\_backend are not supported through the extended query protocol | The client calls pg\_cancel\_backend or pg\_terminate\_backend with the extended query protocol. | 
| 0A000 | a timeout is not supported; call pg\_terminate\_backend(pid) | The call to pg\_terminate\_backend gives a timeout. | 
| 22003 | "timeout" must not be negative | The call to pg\_terminate\_backend gives a negative timeout. | 
| 42501 | permission denied to cancel query | The router user can't cancel the statement of another session. | 
| 42501 | permission denied to terminate process | The router user can't end another session. | 
| 57014 | canceling statement due to user request | You canceled the statement, or a cancel request reached it. A cancel run on the member cluster session also gets this error, and the session continues. | 
| 0A000 | A message that says that the statement isn't supported. | An unpinned session runs PREPARE TRANSACTION, COMMIT PREPARED, or ROLLBACK PREPARED. In a pinned session, these statements run on the member cluster. | 
| 0A000 | AND CHAIN is not supported | The session runs COMMIT AND CHAIN or ROLLBACK AND CHAIN. | 
| 0A000 | DEFERRABLE is not supported in routing mode | The session turns on DEFERRABLE for its transactions. | 
| 22P02 | invalid input syntax for type integer: "Prepared statement cannot run in the current pin state." | An EXECUTE runs after the session is pinned to another member cluster. | 
| 42704 | unrecognized configuration parameter | A SET or RESET names a parameter that only the routing layer uses, such as router\_cluster\_pin outside the pin command. | 
| 25001 | this parameter can only be set at session level | Inside a transaction block, the session ran a SET, SET LOCAL, or RESET of client\_encoding, standard\_conforming\_strings, DateStyle, TimeZone, IntervalStyle, extra\_float\_digits, or dbclustergroup\_explain\_routing\_details, a SET or RESET of search\_path, or RESET ALL. SET LOCAL search\_path works. | 
| 25001 | DISCARD cannot run inside a transaction block | An unpinned session runs DISCARD ALL inside a transaction block. | 
| 0A000 | SET and RESET are not supported in a transaction without a prior statement executed against a cluster; run them outside an explicit transaction | A transaction runs a session-level SET or RESET of a parameter that the routing layer doesn't check, runs no routable statement, and then commits. | 
| 25P01 | SAVEPOINT can only be used in transaction blocks | A SAVEPOINT runs outside a transaction block. Inside a transaction block, SAVEPOINT works before the first routed statement. | 
| 22023 | A message that says that the parameter value isn't valid. | A SET gives an invalid value for a parameter that the routing layer manages, for example bytea\_output. See [Architecture](databaseclustergroups-architecture.md). | 
| 25P02 | A message that says that the current transaction is aborted. | An earlier statement in the transaction block failed. Later statements fail until ROLLBACK, and COMMIT rolls back. | 
| The member cluster's own error | session context application failed: followed by the member cluster's message for the parameter | The routing layer stores a SET of a parameter that it doesn't check, such as work\_mem or statement\_timeout. It applies the value before the next routed statement. A value that the member cluster rejects fails that statement and every later routed statement until the session runs DISCARD ALL or reconnects. | 

------