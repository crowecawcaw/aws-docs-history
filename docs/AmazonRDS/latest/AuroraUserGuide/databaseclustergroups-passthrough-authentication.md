

# Passthrough authentication for Aurora PostgreSQL

In a database cluster group for Aurora PostgreSQL with routing enabled, every sign-in at the routing endpoint uses a router user by default. With **passthrough authentication**, a member cluster user can also sign in at the routing endpoint, with no router user. The routing layer forwards the sign-in to the member cluster that holds the database, and that member cluster checks the user's name and password itself. Use passthrough authentication when an application already has its own users on its member cluster, for example a database for each tenant, and you want to keep those users and passwords as they are.

Passthrough authentication is available only for Aurora PostgreSQL. It's off by default. You turn it on with the routing endpoint parameter `enable_direct_passthrough`.

## How the routing layer chooses an authentication method
<a name="databaseclustergroups-passthrough-authentication-how"></a>

When a client connects to the routing endpoint, the routing layer takes the user name and the database name from the connection request. It then checks the following, in order:

1. **Is there a router user with this user name?** If there is, the routing layer checks the password against that router user, and the sign-in doesn't use passthrough authentication. This applies even when passthrough authentication is on and a member cluster user has the same name.

1. **Is passthrough authentication on?** If `enable_direct_passthrough` is `0`, the routing layer refuses the sign-in.

1. **Does the database have a database-level data mapping?** If it doesn't, the routing layer refuses the sign-in. A schema-level mapping, a table-level mapping, or a scaleout table doesn't allow passthrough authentication. For more information about mapping levels, see [Using database-level, schema-level, and table-level mappings](databaseclustergroups-mapping-levels.md).

1. **Does the member cluster accept the user?** The routing layer forwards the sign-in to the member cluster that the database-level data mapping names. The member cluster accepts it only when the database exists on it, and the user exists on it with `LOGIN`, a password stored as a SCRAM-SHA-256 hash, and the `CONNECT` privilege on the database.

The following table compares the two ways to sign in at the routing endpoint.


| Area | Router user sign-in | Passthrough authentication | 
| --- | --- | --- | 
| Account that signs in | A router user, and a member cluster user with the same name on each member cluster that the session reaches | A member cluster user on the member cluster that holds the database. No router user has its name. | 
| Who checks the password | The routing layer, against the router user's password | The member cluster, against the member cluster user's password | 
| Databases that you can sign in to | postgres\_dbclustergroup, and any database that a data mapping names | Only a database that has a database-level data mapping | 
| Connection mode | Query routing mode, a pinned session, or passthrough mode, depending on the database | Always passthrough mode | 
| Routing layer privileges | The router user's, such as dbclustergroup\_metadata\_admin | None. The session can't manage data mappings, router users, or data movement. | 
| Setting needed | None | enable\_direct\_passthrough set to 1 | 

A session that logs in with passthrough authentication runs in passthrough mode, as a router user's session on the same database does. The routing layer forwards every statement to the member cluster without parsing it. The full SQL of that member cluster applies, and the member cluster checks every statement against the member cluster user's privileges. Role statements, such as `ALTER ROLE ... PASSWORD`, manage the member cluster's roles, not router users.

In the session, `current_user`, `session_user`, and `current_database()` return the member cluster user and the database on the member cluster. For more information about passthrough mode, see [Connection options](databaseclustergroups-sessions.md#databaseclustergroups-connection-modes).

## Turning on passthrough authentication
<a name="databaseclustergroups-passthrough-authentication-turn-on"></a>

Set the routing endpoint parameter `enable_direct_passthrough` to `1` when you create the group or when you modify it. The parameter applies to the whole routing endpoint, and you can't turn it on for only some databases or users. You control which databases accept passthrough sign-ins with database-level data mappings, and which users sign in with the users that you create on each member cluster.

**Important**  
When passthrough authentication is on, any member cluster user that can connect to a database with a database-level mapping can also sign in at the routing endpoint, including a member cluster's administrator user. Each database-level mapping that you add opens that database to its member cluster users. Before you turn it on, review the users on each member cluster, their passwords, and their `CONNECT` privileges on mapped databases. To keep a user from signing in through the routing endpoint, revoke its `CONNECT` privilege on the mapped databases, or set it to `NOLOGIN` if it doesn't need direct connections either. If you don't need passthrough authentication, leave `enable_direct_passthrough` at `0`, and use router users. For more information, see [Router users and routing layer privileges](databaseclustergroups-router-users.md).

------
#### [ Console ]

**To turn on passthrough authentication (console)**

1. Sign in to the AWS Management Console and open the [Amazon RDS console](https://console.aws.amazon.com/rds/).

1. In the navigation pane, choose **Database cluster groups**, and then choose the group.

1. Choose **Modify**.

1. Under **Routing**, in the **Router parameters** table, change the value of **Enable direct passthrough** to **On**.

1. Choose **Save changes**.

The group must have routing enabled. To enable routing, see [Enabling or disabling routing](databaseclustergroups-group-lifecycle.md#databaseclustergroups-turning-routing-on-or-off). When you create a group with routing enabled, you can set **Enable direct passthrough** under **Router parameters - optional** in the **Routing** section.

------
#### [ AWS CLI ]

Call `modify-db-cluster-group` with `enable_direct_passthrough` in `Parameters`. In the following example, replace {{REGION}} and {{GROUP\_IDENTIFIER}} with your own values.

```bash
aws rds modify-db-cluster-group --region {{REGION}} \
    --db-cluster-group-identifier {{GROUP_IDENTIFIER}} \
    --routing-endpoint-configuration '{"Parameters":{"enable_direct_passthrough":"1"}}'
```

If routing isn't enabled on the group, the call fails with an `InvalidParameterCombination` error. To enable routing and turn on passthrough authentication in one call, add `--enable-routing` and include `enable_direct_passthrough` in the same `--routing-endpoint-configuration`. For more information, see [Enabling or disabling routing](databaseclustergroups-group-lifecycle.md#databaseclustergroups-turning-routing-on-or-off).

To turn it on when you create the group, add `"enable_direct_passthrough":"1"` to `Parameters` in the `--routing-endpoint-configuration` option of `create-db-cluster-group`. For more information about setting routing endpoint parameters, see [Configuring the routing endpoint](databaseclustergroups-group-lifecycle.md#databaseclustergroups-router-endpoint-config).

------
#### [ Amazon RDS API ]

Call `ModifyDBClusterGroup` or `CreateDBClusterGroup`, and set `enable_direct_passthrough` to `1` in `RoutingEndpointConfiguration.Parameters`.

------

To check the value, call `DescribeDBClusterGroups` and read `enable_direct_passthrough` in `RoutingEndpointConfigurationInfo.Parameters`.

The routing layer applies a change asynchronously, and the API doesn't report when it does. The routing layer reads the parameter at each sign-in, so a change applies to the sign-ins that follow it, without a restart.

To turn passthrough authentication off, set `enable_direct_passthrough` to `0`. Sign-ins after the change that would use passthrough authentication fail. Sessions that are already open stay open until they end. To end them sooner, end the member cluster user's sessions on the member cluster, for example with `pg_terminate_backend` over a direct connection. Turning off passthrough authentication doesn't affect router user sign-ins.

## Setting up a database for passthrough authentication
<a name="databaseclustergroups-passthrough-authentication-setup"></a>

The following procedure gives a member cluster user access to one of its databases through the routing endpoint. It assumes that passthrough authentication is on.

Choose a user name that no router user has. If a router user has the name, the routing layer checks the password against the router user instead, and the sign-in doesn't use passthrough authentication.

In the following examples, replace {{TENANT\_DB}}, {{TENANT\_USER}}, {{MEMBER\_PASSWORD}}, {{MEMBER\_CLUSTER\_ALIAS}}, {{COLLOCATION\_GROUP}}, and {{ROUTING\_ENDPOINT}} with your own values.

**To sign in with passthrough authentication**

1. Connect directly to the member cluster's cluster endpoint, for example with `psql`, as a user that can create databases and roles.

1. Create the database, if it doesn't exist.

   ```sql
   CREATE DATABASE {{TENANT_DB}};
   ```

1. Create the member cluster user, if it doesn't exist. Set `password_encryption` to `scram-sha-256` first, so that the member cluster stores the password as a SCRAM-SHA-256 hash.

   ```sql
   SET password_encryption = 'scram-sha-256';
   CREATE ROLE {{TENANT_USER}} WITH LOGIN PASSWORD '{{MEMBER_PASSWORD}}';
   ```

1. To let the user connect to the database, grant it the `CONNECT` privilege.

   ```sql
   GRANT CONNECT ON DATABASE {{TENANT_DB}} TO {{TENANT_USER}};
   ```

1. Connect to {{TENANT\_DB}} on the member cluster, and grant the user its privileges on the schemas and tables in the database.

1. At the routing endpoint, as a router user with `dbclustergroup_metadata_admin`, in a session on `postgres_dbclustergroup`, add a database-level data mapping that places the database on that member cluster. Run the statement outside a transaction block.

   ```sql
   INSERT INTO dbclustergroup_sys.data_mappings
     (cluster_db_name, member_cluster_alias, router_collocation_group)
   VALUES ('{{TENANT_DB}}', '{{MEMBER_CLUSTER_ALIAS}}', '{{COLLOCATION_GROUP}}');
   ```

1. Sign in at the routing endpoint as the member cluster user, with the member cluster user's password. The following command requires TLS.

   ```bash
   psql "host={{ROUTING_ENDPOINT}} port=5432 user={{TENANT_USER}} dbname={{TENANT_DB}} sslmode=require"
   ```

1. To confirm the sign-in, check that the session runs as the member cluster user, on the database on the member cluster.

   ```sql
   SELECT current_user, current_database();
   ```

The query returns {{TENANT\_USER}} and {{TENANT\_DB}}, the member cluster user and the database on the member cluster. That result means the member cluster accepted the sign-in and the session runs there.

To have clients use another database name at the routing endpoint, also set `router_db_name` in the data mapping. The client then connects with the router name, and the session runs on the database that `cluster_db_name` names. For more information about the columns, see [INSERT INTO dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-insert-data-mappings.md).

You manage the member cluster user only on its member cluster. To change its password, its privileges, or its `LOGIN` attribute, connect to the member cluster directly. The routing layer stores nothing about the user, so a change on the member cluster applies to the next sign-in at the routing endpoint.

## Sign-in and session behavior
<a name="databaseclustergroups-passthrough-authentication-behavior"></a>

The member cluster, not the routing layer, decides how the client authenticates and whether the sign-in succeeds. The following behaviors apply to a passthrough sign-in and to the session that it opens:
+ **Password methods** – A passthrough sign-in uses SCRAM-SHA-256. A member cluster user whose password is stored as an MD5 hash can't sign in with passthrough authentication, even if it can sign in to the member cluster directly. To fix this, set the user's password again on the member cluster while `password_encryption` is `scram-sha-256`. For more information, see [Using SCRAM for PostgreSQL password encryption](PostgreSQL_Password_Encryption_configuration.md).
+ **Session** – The session stays on the member cluster that it signed in to, for its whole life. A change to the database-level mapping, or turning off passthrough authentication, applies only to sign-ins after the change, and sessions that are already open stay open. A cancel request from your driver cancels the running statement on the member cluster.
+ **Startup parameters** – The routing layer forwards the startup parameters, such as `application_name`, `client_encoding`, `DateStyle`, and `TimeZone`, and the settings in `options`, such as `-c work_mem=64MB`, to the member cluster, and the member cluster applies them. The routing layer refuses the `role` parameter and a parameter that sets an internal Aurora setting. It sends that refusal only after the member cluster accepts the password.
+ **Routing layer statements** – The routing layer forwards every statement of the session to the member cluster, and answers none of them itself.

To manage data mappings, router users, or data movement, sign in as a router user that holds the routing layer privilege, in a session on `postgres_dbclustergroup`.

**Sign-in errors with passthrough authentication**

To avoid revealing which users, databases, and mappings exist, the routing layer answers several different causes with the same error. It asks for the password first, and then returns `FATAL: password authentication failed for user "{{name}}"` (SQLSTATE `28P01`) when any of the following is true:
+ The password is wrong, the user doesn't exist on the member cluster, or the member cluster stores the user's password as an MD5 hash.
+ No router user has the name, and `enable_direct_passthrough` is `0`.
+ No router user has the name, and the database has no database-level data mapping.

If a member cluster user that has the right password gets this error, check `enable_direct_passthrough` with `DescribeDBClusterGroups`, and check that `dbclustergroup_sys.data_mappings` has a database-level row for the database. Then check that no router user has the same name. Don't retry the same credentials many times in a row.

The routing layer forwards the member cluster's own errors for other causes. The following table lists the common ones.


| Error | Cause | What to do | 
| --- | --- | --- | 
| database "{{name}}" does not exist (3D000) | The mapping exists, but the database that cluster\_db\_name names isn't on the member cluster. | Create the database on the member cluster, or correct the mapping. | 
| permission denied for database "{{name}}" (42501) | The member cluster user doesn't have the CONNECT privilege on the database. | On the member cluster, grant CONNECT on the database to the user. | 
| role "{{name}}" is not permitted to log in (28000) | The member cluster user has NOLOGIN. Or the name is reserved, as described in [Creating a router user](databaseclustergroups-router-users.md#databaseclustergroups-router-users-create). | On the member cluster, set the user to LOGIN, or sign in with another user. | 
| too many connections for role "{{name}}" (53300) | The member cluster user reached its CONNECTION LIMIT. | Close unused sessions, or raise the user's connection limit on the member cluster. | 
| shard unavailable (08006) | The member cluster that the mapping names isn't available, for example while it's stopped or starting. | Make sure that the member cluster is available, and then retry the connection. | 

For other sign-in errors, see [Troubleshooting connection and sign-in problems](databaseclustergroups-ts-connections.md).