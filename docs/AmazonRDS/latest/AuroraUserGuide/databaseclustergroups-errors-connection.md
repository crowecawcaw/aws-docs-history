

# Connection and sign-in errors

When you connect to the routing endpoint of a database cluster group for Aurora, the routing layer signs you in as a router user. For Aurora MySQL, you sign in with a password. For Aurora PostgreSQL, you sign in with a SCRAM-SHA-256 password over TLS, to `postgres_dbclustergroup` or to a mapped database. The routing layer opens a session on a member cluster when it routes the first statement there. Each statement then runs on a member cluster as the member cluster user of the same name. Use the following tables to find the cause of an error with the connection, the sign-in, or the privileges of either user. For what to do about each error, see [Fixing connection and sign-in errors by code](databaseclustergroups-ts-connections.md#databaseclustergroups-ts-connections-error-fixes). For causes and fixes by symptom, see [Troubleshooting connection and sign-in problems](databaseclustergroups-ts-connections.md).

## Connection and sign-in error codes
<a name="databaseclustergroups-connection-login-and-session-errors"></a>

------
#### [ Aurora MySQL ]

The following table lists one error in each row. In a message, `<USER_NAME>` is the router user name and `<HOST>` is its host part.

------
#### [ Aurora PostgreSQL ]

The following table lists one error in each row. In a message, `<name>` is the router user name.

------

------
#### [ Aurora MySQL ]


| Aurora MySQL code (SQLSTATE) | Message | Cause | 
| --- | --- | --- | 
| 1045 (28000) | Access denied for user '<USER\_NAME>'@'<HOST>' (using password: YES) | The routing layer didn't accept the sign-in. No router user has this user name, no host part matches the client IP address, the password is wrong, or the router user is set to REQUIRE SSL and the connection doesn't use TLS. | 
| 1045 (28000) | Access denied for user '<USER\_NAME>'@'<HOST>' (using password: NO) | The client sent no password. | 
| 1045 (28000) | Access denied for user '<USER\_NAME>'@'<HOST>' (no matching account on cluster) | The sign-in at the routing endpoint succeeded, and a member cluster refused the impersonated login of the router user, because no member cluster user of the same name exists there. The client stays connected, and statements fail only for the member clusters that the session reaches. Create the member cluster user, with the same name, on that member cluster. | 
| 1040 | Too many connections, or Connection rate limit exceeded: more than <N> new connections per second. Retry with backoff. | A new connection exceeded the routing layer's limit on open client connections, or on new connections per second. The routing layer sends the error in place of the server greeting, before sign-in, and closes the connection. | 
| 3118 (HY000) | Access denied for user '<USER\_NAME>'@'<HOST>'. Account is locked. | The credentials are correct, and the router user is locked. The routing layer checks the lock only after it accepts the credentials, so a wrong password for a locked router user returns error 1045. | 
| 1862 (HY000) | Your password has expired. To log in you must change it using a client that supports expired passwords. | The router user's password has expired, and the client doesn't support expired passwords. The routing layer checks expiry last, after the credentials, the account lock, and TLS. Change the password with ALTER USER from a client that supports expired passwords, such as the mysql client. | 
| 2061 (client) | Authentication plugin 'caching\_sha2\_password' reported error: Authentication requires secure connection. | The router user uses caching\_sha2\_password, the connection doesn't use TLS, and the sign-in needs a full authentication, for example the first sign-in after a password change or after the routing layer restarts. | 
| 2013 (client) | Lost connection to MySQL server at 'reading authorization packet', system error: {{N}} | The routing layer closed the connection during sign-in and sent no error, because it couldn't read the router user, or because the client didn't finish the sign-in before a timeout. | 
| 3159 (HY000) | Connections using insecure transport are prohibited while --require\_secure\_transport=ON. | The connection doesn't use TLS. On Aurora MySQL, the routing layer returns this error after the credential and account-lock checks, so a wrong password reports the sign-in error first. The routing endpoint accepts only TLS 1.2 and TLS 1.3. | 
| 2013 (client) | Lost connection to MySQL server during query | The routing layer closed the connection and sent no error, so the client reports the error on its next statement. The routing layer closes a connection at its idle close, also when the idle session has an open transaction. It also closes the routed sessions that use a member cluster whose writer fails over or restarts, for example during an upgrade. It closes the routed sessions whose last statement went to a member cluster that you remove from the group. The member cluster session ends, and the member cluster rolls back an open transaction. | 
| 1396 (HY000) | Plugin 'AWSAuthenticationPlugin' is not a supported authentication plugin | IAM database authentication for router users isn't available at preview. A CREATE USER or ALTER USER statement at the routing endpoint names AWSAuthenticationPlugin. For more information, see [IAM database authentication](databaseclustergroups-iam.md#databaseclustergroups-iam-db-auth). | 
| 1524 (HY000) | Plugin '<PLUGIN>' is not loaded | The router user is stored with an authentication plugin that the routing layer doesn't support. | 
| 1227 (42000) | Access denied; you need the '<DBCLUSTERGROUP\_PRIVILEGE>' privilege for this operation, or Access denied; unknown privilege '<PRIVILEGE>' | An operation at the routing endpoint ran without the privilege for database cluster groups for Aurora that it needs, or a GRANT at the routing endpoint named a data privilege. A GRANT at the routing endpoint accepts only these privileges. | 
| 1396 (HY000) | String '<value>' is too long for user name (should be no longer than 32), or String '<value>' is too long for host name (should be no longer than 255) | The user part of a router user name is longer than 32 characters, or the host part is longer than 255 characters. Length is counted in characters, not bytes. | 
| 1105 (HY000) | The router could not open a session for this connection | The credentials were accepted, and the routing layer couldn't open the session, for example because it couldn't read the group's metadata for the router user. The routing layer sends the error in place of the sign-in's OK and closes the connection. Retry the connection with backoff. | 
| 4031 (HY000) | Connection closed: maximum connection lifetime reached | An idle connection reached the routing layer's maximum connection lifetime, and the routing layer closed it. A connection that has a statement running closes with no error. For more information, see [Idle close and connection lifetime](databaseclustergroups-connection-management.md#databaseclustergroups-connection-management-idle-close). | 
| 1053 (08S01) | The pinned target is unreachable; reconnect and pin again | The member cluster session of a pinned session ended, for example after a KILL on the member cluster. The routing layer doesn't reconnect a pin, so it closes the connection. | 
| 1927 (70100) | Connection was killed | A member cluster session ended while the session had an open transaction, a running statement, or prepared statements on it. The member cluster rolled back an open transaction, and the routing layer closes the connection. For more information, see [Session and transaction errors](databaseclustergroups-errors-sessions.md). | 
| The member cluster's own error, such as 1142 (42000) or 1044 (42000) | The member cluster's message, such as <COMMAND> command denied to user '<USER\_NAME>'@'<HOST>' for table '<TABLE>' or Access denied for user '<USER\_NAME>'@'<HOST>' to database '<DATABASE>' | The member cluster user exists, and it lacks the privilege that the statement or the pin needs on that member cluster. The routing layer passes the member cluster's error through, and the connection stays open. Grant the privilege to the member cluster user over a direct connection to that member cluster. When no member cluster user of that name exists, the error is 1045 with (no matching account on cluster). | 

------
#### [ Aurora PostgreSQL ]


| SQLSTATE | Message | Cause | 
| --- | --- | --- | 
| 28P01 | password authentication failed for user "<name>" | The password is wrong, the user name is unknown, or the client sent an IAM token as the password. To check the user name, a holder of dbclustergroup\_user\_admin can read dbclustergroup\_sys.router\_user\_definition. An expired router user password, set with VALID UNTIL, gets the same error. So does a router user with no stored password. See [Connecting](databaseclustergroups-connecting.md). | 
| None (client error) | fe\_sendauth: no password supplied | The client has no password to send. The routing layer always asks a router user for a SCRAM-SHA-256 password, so libpq ends the connection. | 
| 28000 | A message that says that the connection to the member cluster is not allowed. | The member cluster user has NOLOGIN, or doesn't exist on that member cluster. The client gets the error on the first routed statement, and the detail says which: role "<name>" is not permitted to log in, or role "<name>" does not exist. See [Router users](databaseclustergroups-router-users.md). | 
| 53300 | sorry, too many clients already on this router (the limit is <n> connections) | The routing endpoint has reached its limit of open connections. By default, each router accepts up to 35,000 client connections. The routing layer sends the error before sign-in and closes the connection. | 
| 53300 | connection rate limit exceeded: more than <n> new connections per second | Clients open new connections faster than the routing endpoint accepts them. By default, each router accepts up to 35,000 new connections per second. The routing layer sends the error before sign-in and closes the connection. | 
| 53300 | A message that says that the member cluster isn't accepting new sessions, and to retry later. | During sign-in, a member cluster refused a new session because it is at its connection limit. The routing layer doesn't queue the sign-in. Retry later. | 
| 28000 | role "<name>" is not permitted to log in | The role name starts with pg\_ or rds\_, or is the name of an internal Aurora role, such as rdsadmin. Or the router user was created without LOGIN. | 
| 28000 | A message that the group requires TLS connections | The client connects without TLS. | 
| 3D000 | database "<name>" does not exist | At sign-in, the database name isn't postgres\_dbclustergroup and no data mapping names it. If you omit the database name, psql uses the user name as the database name, and the sign-in fails with this error. The hint names the databases to connect to. | 
| 42704 | role "rds\_iam" does not exist | A GRANT rds\_iam names a router user. IAM database authentication isn't available for router users. | 
| 0A000 | an MD5 password hash is not supported; give the password in plain text or as a SCRAM-SHA-256 verifier | The statement gives the router user password as an MD5 hash. | 
| 42501 | permission denied: must hold role "<privilege>" to grant it, or permission denied: must have ADMIN OPTION on role "<privilege>" | A router user grants a router privilege that it doesn't hold, or holds without WITH ADMIN OPTION. | 
| 42501 | permission denied: must have role "DBCLUSTERGROUP\_USER\_ADMIN", or permission denied: must have ADMIN OPTION on all roles the target holds | A router user changes another router user without dbclustergroup\_user\_admin, or changes another router user's password without ADMIN OPTION on every privilege that the other user holds. | 
| 0A000 | granting membership in role "<role>" is not supported; execute on a member cluster directly. For REVOKE, the message starts with revoking. | A GRANT or REVOKE at the routing endpoint names a router user as the role. Run it on the member cluster. | 
| 0A000 | GRANT on database objects is not supported; execute on a member cluster directly | A GRANT at the routing endpoint names a table, schema, or other database object. Grant object privileges on each member cluster. | 
| 0A000 | REVOKE ... CASCADE is not supported | A REVOKE at the routing endpoint has CASCADE. Revoke the privilege from each router user that received it. For more information, see [Granting and revoking routing layer privileges](databaseclustergroups-router-users.md#databaseclustergroups-router-users-grant-revoke). | 
| 0A000 | GRANTED BY clause is not supported | A GRANT or REVOKE at the routing endpoint has a GRANTED BY clause. Remove the clause. | 
| 0A000 | <OPTION> is not supported | CREATE ROLE or ALTER ROLE at the routing endpoint gives SUPERUSER, CREATEDB, CREATEROLE, REPLICATION, or BYPASSRLS. The NO forms are accepted. | 
| 42939 | role name "<name>" is reserved | CREATE ROLE or ALTER ROLE ... RENAME TO at the routing endpoint uses a reserved role name: a name that starts with pg\_, rds, or dbclustergroup\_. | 
| 0A000 | parameter "role" cannot be set at connection start. The hint is Run SET ROLE after connecting. | The connection request sets role. The error is FATAL and comes after the password check. | 
| 42501 | permission denied to set session authorization | The connection request sets session\_authorization to a user other than the router user that signs in. The error is FATAL. | 
| 42704 | unrecognized configuration parameter "<name>" | The connection request sets, in the options string, a name that isn't a run-time parameter, such as user or database. Or it sets router\_cluster\_pin on a session on a database with a database-level mapping. The error is FATAL. | 
| 42501 | permission denied to set parameter "<name>" | The connection request sets a parameter that only the routing layer uses. The error is FATAL. | 
| 0A000 | streaming replication connections are not supported | The connection request asks for a replication connection. The error is FATAL. For logical replication, connect to the endpoint of each member cluster. | 
| 22023 | A message that starts with invalid value for parameter "client\_encoding": "<value>" and names the encodings that the routing layer supports. | The client sets an encoding other than UTF8. At sign-in, the error is FATAL. | 
| 08006 | A connection failure. | The sign-in had to reach a member cluster, and the member cluster has no healthy endpoint. Retry the connection when the member cluster is available. | 
| The member cluster's own error, such as 42501 | The member cluster's message, such as permission denied for table <table> | The member cluster user of the same name doesn't have the privilege on the member cluster. The routing layer passes the error to the client unchanged. | 

------

------
#### [ Aurora MySQL ]

The texts of client errors 2061 and 2013 in this table are those of libmysqlclient, which the `mysql` client uses. Other drivers report the same codes with their own text.

------