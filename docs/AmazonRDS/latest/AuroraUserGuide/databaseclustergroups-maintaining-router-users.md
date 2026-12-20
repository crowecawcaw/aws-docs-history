

# Maintaining router users

After you create router users and understand routing layer privileges, use the following procedures to change and remove router users, rotate their passwords, and keep them consistent across the member clusters of a database cluster group for Aurora.

## Changing, renaming, and removing users
<a name="databaseclustergroups-router-users-change"></a>

You change, rename, lock, and drop router users at the routing endpoint with the engine's own user statements. These changes don't change the member cluster users, and they don't end open sessions. Change both accounts yourself, with the same name on every member cluster:
+ Renaming a router user doesn't rename the member cluster users. The renamed router user gets the data privileges of the member cluster users with the new name. Rename them on every member cluster before you route traffic under the new name.
+ To remove a user, drop it at the routing endpoint and on every member cluster. Dropping only the router user leaves a direct login to the member clusters. Dropping only the member cluster users leaves a login at the routing endpoint whose statements fail.

A router user change applies to new connections on every routing layer node within a few seconds. Existing sessions keep their sign-in. To end them, see the procedure that follows.

------
#### [ Aurora MySQL ]

`ALTER USER`, `DROP USER`, `RENAME USER`, `SET PASSWORD`, `ACCOUNT LOCK`, `ACCOUNT UNLOCK`, and `REQUIRE SSL` work at the routing endpoint as in MySQL. A change applies without `FLUSH PRIVILEGES`, which the routing layer doesn't have.

Each account management statement, including `CREATE USER`, `GRANT`, and `REVOKE`, commits on its own, so a `ROLLBACK` can't undo it. Inside an open transaction, the routing layer refuses the statement with error 1179 and writes nothing. A transaction is open after `BEGIN` or `START TRANSACTION`, and after a statement that runs with `autocommit = 0`. Commit or roll back first, and then run the statement.

------
#### [ Aurora PostgreSQL ]

Use `ALTER ROLE`, `ALTER ROLE ... RENAME TO`, and `DROP ROLE`. To lock a router user, set it to `NOLOGIN`. A change applies without a reload. `ALTER ROLE ... SET` isn't supported at the routing endpoint and fails with SQLSTATE `0A000`.

Run `CREATE ROLE`, `CREATE USER`, `GRANT`, and `REVOKE` outside a transaction block. Commit or roll back first, and then run the statement.

------

To remove access, lock the router user, end its open connections, and then lock or drop its member cluster users. These steps need `dbclustergroup_user_admin` and `dbclustergroup_connection_admin`. To see other router users' connections, you also need `dbclustergroup_process_admin`.

**To remove access for a router user**

1. At the routing endpoint, lock the router user. With Aurora MySQL, list each host part of the user name, and lock each one.

1. At the routing endpoint, list the user's open connections.

1. At the routing endpoint, end each connection from the preceding step.

1. At the routing endpoint, repeat steps 2 and 3 until the list is empty.

1. On every member cluster (direct), lock or drop the member cluster user, because it can still connect to its member cluster's endpoint.

The statements for steps 1 to 3 are as follows.

------
#### [ Aurora MySQL ]

```sql
-- Step 1
SELECT username, host FROM dbclustergroup_sys.router_user_definition WHERE username = '{{USER}}';
ALTER USER '{{USER}}'@'{{HOST}}' ACCOUNT LOCK;
-- Step 2
SELECT id, user, host, db, command, time FROM dbclustergroup_sys.router_processlist WHERE user = '{{USER}}';
-- Step 3
KILL CONNECTION {{ID}};
```

To end another user's connection that is running a statement, your member cluster user also needs `CONNECTION_ADMIN` on that member cluster. Error `1094` means that the connection is already gone, so there's nothing to do. Error `1095` means that you don't own the session and lack `dbclustergroup_connection_admin`, or that your member cluster user lacks `CONNECTION_ADMIN`. Error `1227`, `Access denied: user no longer exists`, means that your own router user was dropped, or dropped and created again, after you signed in. Sign in again as a current router user. Run `KILL` again only after error `1105`. If the list returns a warning that some routing layer nodes didn't respond, list the connections again.

------
#### [ Aurora PostgreSQL ]

Run the statements with the simple query protocol, for example from `psql`.

```sql
-- Step 1
ALTER ROLE {{ROUTER_USER}} NOLOGIN;
-- Step 2
SELECT pid, datname, usename, application_name, state, query FROM pg_catalog.router_stat_activity WHERE usename = '{{ROUTER_USER}}';
-- Step 3
SELECT pg_terminate_backend({{PID}});
```

Your member cluster user needs no extra privilege, because the routing layer ends the session itself. A warning, `PID <pid> is not a PostgreSQL backend process`, and `f`, means that the session is already gone. SQLSTATE `42501` means that you don't own the session and lack `dbclustergroup_connection_admin`. A holder of `dbclustergroup_connection_admin` can't end a session of a `dbclustergroup_super_admin` holder. SQLSTATE `0A000` means that the client sent the call as a prepared or parameterized statement, or passed a timeout. Use the simple query protocol, and call the function with the process ID only. If some routing layer nodes don't answer within 2 seconds, the list returns a warning that some rows are missing. List the sessions again.

------

## Rotating passwords
<a name="databaseclustergroups-router-users-rotate"></a>

------
#### [ Aurora MySQL ]

To rotate an application router user's password without downtime, use a dual password. We recommend that you rotate the administrative router user's password on a fixed schedule.

**To rotate a router user's password**

1. At the routing endpoint, add the new password and keep the current one. Both passwords sign in.

1. In each client application or secret store, update the password to the new one.

1. At the routing endpoint, discard the old password. A sign-in with it is then refused.

The statements for steps 1 and 3 are as follows.

```sql
-- Step 1
ALTER USER '{{APP_USER}}'@'{{HOST}}' IDENTIFIED BY '{{NEW_PASSWORD}}' RETAIN CURRENT PASSWORD;
-- Step 3 (a sign-in with the old password then returns ERROR 1045)
ALTER USER '{{APP_USER}}'@'{{HOST}}' DISCARD OLD PASSWORD;
```

------
#### [ Aurora PostgreSQL ]

A router user has one password verifier. `ALTER ROLE ... PASSWORD` replaces it, and there is no option to keep the old password. To rotate an application router user's password without downtime, use a second router user. A router user can change its own password without a routing layer privilege. We recommend that you rotate the administrative router user's password on a fixed schedule.

**To rotate a router user's password**

1. Create a second router user with a new name and password, with its member cluster users and the same routing layer privileges as the current router user.

1. In each client application or secret store, change the user name and password to the second router user.

1. At the routing endpoint, drop the old router user. Then, on each member cluster (direct), drop the old member cluster user.

The statements for steps 1 and 3 are as follows.

```sql
-- Step 1, at the routing endpoint, after you create the member cluster user
CREATE ROLE {{ROUTER_USER_2}} WITH LOGIN PASSWORD '{{NEW_PASSWORD}}';
GRANT {{privilege}} TO {{ROUTER_USER_2}};
-- Step 3 (a sign-in as the old user then fails with SQLSTATE 28P01)
DROP ROLE {{ROUTER_USER}};
```

The routing layer refuses the `quote_ident` function with SQLSTATE `0A000`. Because the AWS Secrets Manager rotation function for PostgreSQL calls `quote_ident`, it can't rotate a router user's password without a change. To rotate the password, run the rotation with autocommit on, and build the quoted user name in the function code.

------

To rotate the administrative router user's password, use the Amazon RDS API.

**To rotate the administrative router user's password**

1. On the host where you run the AWS CLI, put the new password in a JSON file that only you can read: `{"DBClusterGroupIdentifier": "{{GROUP_IDENTIFIER}}", "AdminUserPassword": "{{NEW_PASSWORD}}", "ApplyImmediately": true}`.

1. With the AWS CLI, call `ModifyDBClusterGroup` (`aws rds modify-db-cluster-group`) with the file.

   ```bash
   aws rds modify-db-cluster-group --region {{REGION}} --cli-input-json file://rotate-admin-password.json
   ```

1. On the same host, update the stored secret and delete the file.

1. At the routing endpoint, sign in with the new password to confirm the change.

You can't change the administrator username after Amazon RDS creates it. A `ModifyDBClusterGroup` call with a different `AdminUsername` fails, and the existing administrator user doesn't change. If the group has no administrator user, specify `AdminUsername` and `AdminUserPassword` together to create one. Routing must be on after the call.

## Keeping users consistent across member clusters
<a name="databaseclustergroups-router-users-consistent"></a>

Every router user needs its member cluster user, with the same grants, on every member cluster. Check this after every user change. A data move doesn't create users, so create them on the destination member cluster before the cutover. With Aurora PostgreSQL, to carry a user's grants on the moved objects, name the user in `PRESERVE_GRANTS_FOR`. If the owner of the moved objects or a role in `PRESERVE_GRANTS_FOR` doesn't exist on the destination, the precheck refuses the move.

**To keep users consistent when you add a member cluster**

1. Before you add the cluster, at the routing endpoint, list the router users.

1. On the new cluster and on an existing member cluster (direct), compare the accounts and grants.

1. On the new cluster (direct), create each missing member cluster user, as in step 1 of [Creating a router user](databaseclustergroups-router-users.md#databaseclustergroups-router-users-create).

1. With the AWS CLI, add the cluster, as described in [Adding and removing member clusters](databaseclustergroups-member-clusters.md).

1. At the routing endpoint, after the first data mapping that sends traffic to the new member cluster, run one routed read as each application router user.

The statements for steps 1 and 2 are as follows.

------
#### [ Aurora MySQL ]

```sql
-- Step 1, as a router user with dbclustergroup_user_admin
SELECT username, host FROM dbclustergroup_sys.router_user_definition;
-- Step 2, on each cluster's cluster endpoint (direct). Leave out rdsadmin, mysql.*, and the rds_ roles.
SELECT user, host FROM mysql.user ORDER BY user, host;
SHOW GRANTS FOR '{{APP_USER}}'@'%';
```

------
#### [ Aurora PostgreSQL ]

The table has a `host` column, which doesn't apply to Aurora PostgreSQL. You can't change the table directly. An `INSERT` fails with `INSERT is not supported on router_user_definition; use CREATE USER instead`.

```sql
-- Step 1, as a router user with dbclustergroup_user_admin
SELECT * FROM dbclustergroup_sys.router_user_definition;
-- Step 2, on each cluster's cluster endpoint (direct). Leave out rdsadmin and the rds_ and pg_ roles.
SELECT rolname FROM pg_roles WHERE rolcanlogin ORDER BY rolname;
SELECT grantee, table_schema, table_name, privilege_type FROM information_schema.role_table_grants WHERE grantee = '{{ROUTER_USER}}';
```

------

For a scheduled audit of users and settings across member clusters, see [Auditing access and member cluster configuration](databaseclustergroups-auditing.md).