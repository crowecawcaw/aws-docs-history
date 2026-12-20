

# Router users and routing layer privileges

In a database cluster group for Aurora with routing enabled, each login at the routing endpoint uses two database accounts with the same name. The routing layer checks the login against the router user, and the member cluster user controls what the login can read and write on each member cluster.

## Router users and member cluster users
<a name="databaseclustergroups-managing-router-users-and-member-cluster-users"></a>

A client that connects through the routing endpoint needs both of the following accounts:
+ A **router user**, at the routing endpoint. The routing layer checks the login and the routing layer privileges against it.
+ A **member cluster user** with the same name, on every member cluster that the client must reach. Each member cluster checks data privileges against this user, for routed and pinned sessions alike. For Aurora MySQL, each member cluster also matches the user's host part against the client's IP address, which the routing layer forwards. A host part of `%` matches every client; a narrower host part matches only clients in its range. Users on Aurora PostgreSQL have no host part.

The routing layer doesn't copy users or roles from the member clusters, and a router user that you create isn't copied to them. Statements reach each member cluster as the client's user, so audit logs show that user. The following table shows the result for each account state.


| Same-named member cluster user | Routed session | 
| --- | --- | 
| Exists, with a grant on the object on the member cluster | Works | 
| Exists, without the grant | The member cluster refuses the statement | 
| Doesn't exist | Statements and pins that reach that member cluster fail | 
| Exists, but there's no router user | The login fails | 

With Aurora MySQL, a login with no router user fails with error `1045`. With Aurora PostgreSQL, it fails with SQLSTATE `28P01`, unless passthrough authentication is on and the database has a database-level mapping. Then the member cluster checks the sign-in. For more information, see [Passthrough authentication for Aurora PostgreSQL](databaseclustergroups-passthrough-authentication.md). A statement without a grant on the object on the member cluster returns the member cluster's own access error.

The group's first administrative router user is created with the group, from `AdminUsername` and `AdminUserPassword`. It holds `dbclustergroup_super_admin` with the grant option (the admin option on Aurora PostgreSQL), so it can grant any routing layer privilege. The administrator username and password of a member cluster don't exist at the routing endpoint, so you can't sign in there with them. On Aurora PostgreSQL, the exception is passthrough authentication, described in [Passthrough authentication for Aurora PostgreSQL](databaseclustergroups-passthrough-authentication.md). With Aurora PostgreSQL, don't rename or drop the administrative router user. To list the router users, read [router\_user\_definition](databaseclustergroups-sysviews-router-user-definition.md) at the routing endpoint.

Amazon RDS calls this user the admin user. A group with routing turned on must have an admin user, which you specify with `AdminUsername` and `AdminUserPassword`. You can change the admin user's password on an existing group, and the password of the inherited admin user when you restore a group. To change only the password, specify `AdminUserPassword` alone. You can't change the admin user's name, even after you turn routing off. A group that never had routing has no admin user, unless you restored it from a group that had one.

The name begins with a letter. With Aurora MySQL, it has 1 to 32 characters. It can't be a reserved name, such as `rdsadmin` or `root`, or a name that begins with `rds_` or `aurora_`. With Aurora PostgreSQL, it has letters, digits, or underscores, up to 63 characters. It can't be a reserved name, such as `rdsadmin` or `rds_superuser`, or a name that begins with `rds`, `pg_`, or `dbclustergroup_`, in any letter case.

The password has printable ASCII characters: 8 to 41 for Aurora MySQL, and 8 to 99 for Aurora PostgreSQL. It can't contain a space, a forward slash (`/`), an at sign (`@`), or a double quotation mark (`"`).

## Routing layer privileges
<a name="databaseclustergroups-router-users-privileges"></a>

Routing layer privileges are database privileges for administering the routing layer, separate from IAM permissions. You grant them to router users at the routing endpoint, never to member cluster users, and you grant data privileges on the member clusters. The routing layer enforces routing layer privileges. Each member cluster enforces data privileges, including table permissions. A new router user holds no routing layer privileges. The following table lists the routing layer privileges.


| Routing layer privilege | What it allows | 
| --- | --- | 
| dbclustergroup\_super\_admin | Full administration of the routing layer. It implies every other routing layer privilege. | 
| dbclustergroup\_user\_admin | Create, alter, rename, and drop router users, change other router users' passwords, and read router\_user\_definition | 
| dbclustergroup\_metadata\_admin | Read and write data mappings, and create, alter, and drop scaleout tables and routing functions | 
| dbclustergroup\_move\_admin | Run the data movement statements (ALTER DBCLUSTERGROUP MOVE, CUTOVER JOB, and CANCEL JOB). Changing data\_mappings directly needs dbclustergroup\_metadata\_admin. Reading data\_mappings needs dbclustergroup\_metadata\_read\_only. | 
| dbclustergroup\_process\_admin | View other router users' connections and queries in router\_processlist | 
| dbclustergroup\_connection\_admin | End other router users' connections or cancel their queries | 
| dbclustergroup\_metadata\_read\_only | Read data\_mappings, member\_cluster\_mappings, and move\_info, without write access. | 

To change another router user's password, you need `dbclustergroup_user_admin` and the grant option on every routing layer privilege that the other user holds. You can always change your own password.

`GRANT ALL` doesn't include `dbclustergroup_super_admin`. Grant `dbclustergroup_super_admin` by name.

To grant or revoke a routing layer privilege, you must hold that privilege with the grant option, or hold `dbclustergroup_super_admin` with the grant option. `dbclustergroup_user_admin` doesn't by itself let you grant or revoke any privilege.

The routing layer refuses a statement from a router user that doesn't hold the statement's routing layer privilege. For the privilege that each statement needs, see [Privileges](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-privileges) in the SQL reference. The following privilege rules apply to common tasks:
+ **DDL on member tables.** DDL runs on each member cluster with the member cluster user's privileges. Use a direct connection or a pinned session. Scaleout table and routing function statements at the routing endpoint need `dbclustergroup_metadata_admin`.
+ **Data mapping writes.** These need `dbclustergroup_metadata_admin`, because a mapping decides where every query goes. Grant `dbclustergroup_metadata_admin` to as few accounts as possible. A user that only moves data needs `dbclustergroup_move_admin` and not `dbclustergroup_metadata_admin`. `dbclustergroup_move_admin` applies to every object in the group.
+ **Creating router users.** A holder of `dbclustergroup_user_admin` can create a router user for any member cluster user name. That router user gets the member cluster user's data privileges. Grant `dbclustergroup_user_admin` to as few accounts as possible.
+ **Operations that need no privilege.** Any router user can pin a session, set a session variable, and read its own connections in `router_processlist`. With Aurora MySQL, a router user can also run `SHOW GRANTS` for itself. `SHOW GRANTS FOR` another router user needs `dbclustergroup_user_admin`. With Aurora PostgreSQL, reading `router_user_definition` needs `dbclustergroup_user_admin`, even for your own privileges. A pinned session runs with the member cluster user's grants on that member cluster. Those grants decide what a pin can do. For when to pin, see [Session pinning](databaseclustergroups-sessions.md#databaseclustergroups-session-pinning).
+ **Statement text.** A holder of `dbclustergroup_process_admin` can read the statement text of other router users' connections, so don't put secrets in SQL statements.

## Creating a router user
<a name="databaseclustergroups-router-users-create"></a>

Create the member cluster users first, so that the router user's traffic never reaches a member cluster without one. Before you create a router user, check which member clusters already have a user with that name, because the new router user gets all of that user's data privileges. We recommend one user name for each person or application, used at the routing endpoint and on every member cluster.

**To create a router user and its member cluster users**

1. On every member cluster (direct), create the member cluster user, and grant it the data privileges that the application needs on the databases on the member cluster.

1. At the routing endpoint, as a router user with `dbclustergroup_user_admin`, create the router user with the same name.

1. At the routing endpoint, sign in as the new user, and read one row from each mapped database. A row from each database means that both accounts work.

You manage router users with SQL at the routing endpoint, one user at a time. The Amazon RDS API creates only the admin user. At preview, you can't create a database cluster group with CloudFormation or Terraform. You can't make a member cluster the sign-in authority for the group. The statements for each step follow.

------
#### [ Aurora MySQL ]

**Step 1.** On each member cluster's cluster endpoint (direct), as a user that can create users, create the member cluster user and grant its data privileges. Routed sessions don't use this password.

```sql
CREATE USER IF NOT EXISTS '{{APP_USER}}'@'%' IDENTIFIED BY RANDOM PASSWORD;
GRANT SELECT, INSERT, UPDATE, DELETE ON {{CLUSTER_DB}}.* TO '{{APP_USER}}'@'%';
```

**Step 2.** At the routing endpoint, create the router user. Give it the narrowest host part that its clients need: the address range of the application's subnet, or the IP address of an administrator's host. Use `%` only for a router user that must connect from any address. The routing layer matches the host part against the client IP address and doesn't resolve host names.

```sql
CREATE USER '{{APP_USER}}'@'{{HOST}}' IDENTIFIED BY '{{PASSWORD}}';
```

Router users can use the following authentication plugins:
+ `caching_sha2_password`, the default, for MySQL 8.0 and later clients and current drivers.
+ `mysql_native_password`, only for clients that don't support `caching_sha2_password`.

The routing layer refuses other plugins, such as `sha256_password`, and, at preview, `AWSAuthenticationPlugin` for IAM database authentication. For more information, see [IAM database authentication](databaseclustergroups-iam.md#databaseclustergroups-iam-db-auth).

The following account names are reserved on member clusters. The routing layer matches each name exactly. Before you add a cluster to a group, rename any account of your own that has one of these names.


| Reserved account | Purpose | 
| --- | --- | 
| rds\_aurora\_sd\_guard\_admin | A service account on each member cluster | 
| rds\_aurora\_data\_movement\_admin | The service's data movement account on each member cluster | 

The reserved accounts stay local to their member cluster: `rdsadmin`, `rdsproxyadmin`, `rdsrepladmin`, `rdsrepladmin_priv_checks_user`, `rds_superuser_role`, `rds_aurora_data_movement_admin`, `rds_aurora_sd_guard_admin`, and the `AWS_` service integration accounts. The `AWS_` accounts are `AWS_COMPREHEND_ACCESS`, `AWS_LAMBDA_ACCESS`, `AWS_LOAD_S3_ACCESS`, `AWS_SAGEMAKER_ACCESS`, `AWS_SELECT_S3_ACCESS`, and `AWS_BEDROCK_ACCESS`.

------
#### [ Aurora PostgreSQL ]

**Step 1.** On each member cluster's cluster endpoint (direct), create the member cluster user and grant its data privileges. Routed sessions don't use this password.

```sql
CREATE ROLE {{APP_USER}} WITH LOGIN PASSWORD '{{MEMBER_PASSWORD}}';
GRANT USAGE ON SCHEMA app TO {{APP_USER}};
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA app TO {{APP_USER}};
```

`ON ALL TABLES IN SCHEMA` covers only existing tables. For tables that you create later, use `ALTER DEFAULT PRIVILEGES`.

**Step 2.** At the routing endpoint, create the router user outside a transaction block. Include `LOGIN`, or the router user can't sign in. Router users have no host part. Use the security groups of the routing endpoint to control which hosts can reach it.

```sql
CREATE ROLE {{APP_USER}} WITH LOGIN PASSWORD '{{PASSWORD}}';
```

**Step 3.** Sign in through the routing endpoint as the new user, with TLS required.

```bash
psql "host={{ROUTING_ENDPOINT}} port=5432 user={{APP_USER}} dbname=app_db sslmode=require"
```

Router users log in with SCRAM-SHA-256 only, and the routing endpoint doesn't offer channel binding. You can't set a password as an md5 hash. The attempt fails with SQLSTATE `0A000`. The routing layer also rejects the `SUPERUSER`, `CREATEROLE`, `CREATEDB`, `REPLICATION`, and `BYPASSRLS` attributes and `CONNECTION LIMIT` on a router user. The `NO` forms, such as `NOSUPERUSER`, work. The following also fail with SQLSTATE `0A000`: `ALTER ROLE ... SET` and `ALTER ROLE ... RESET`, `GRANT` and `REVOKE` of membership in any role other than the privileges for database cluster groups, and a statement that names more than one role or grantee. A `CREATE ROLE`, `ALTER ROLE`, `DROP ROLE`, `GRANT`, or `REVOKE` inside a transaction block fails with SQLSTATE `25001`.

At the routing endpoint, `VALID UNTIL` accepts a date, such as `'2030-01-01'`, a date and time, such as `'2030-01-01 00:00:00'`, a date and time with `Z` or a numeric offset, such as `'2030-01-01T00:00:00Z'` or `'2030-01-01 00:00:00+00'`, and `'infinity'`. A time zone name or abbreviation, such as `'2030-01-01 00:00:00 UTC'`, fails with SQLSTATE `42704`, `invalid input syntax for type timestamp`.

The following roles are reserved on member clusters. Each member cluster has them with `NOLOGIN`. When a cluster joins a group, Aurora turns on `LOGIN` for them, and they can sign in only locally. When the cluster leaves the group, Aurora turns `LOGIN` off. Don't alter or drop these roles.


| Reserved role | Purpose | 
| --- | --- | 
| pg\_rds\_aurora\_auth\_admin | Connects routed sessions to the member cluster, where they run as the member cluster user | 
| pg\_rds\_aurora\_sd\_guard\_admin | A service account on each member cluster | 
| pg\_rds\_aurora\_data\_movement\_admin | The data movement account on each member cluster | 

The routing endpoint refuses sign-in for any name that starts with `pg_` or `rds_`, and for `rdsadmin`, `rdsproxyadmin`, `rdsrepladmin`, `rdstopmgr`, `rdswriteforwarduser`, and `rdszeroetladmin`. At the routing endpoint, you can't create or rename a role to a name that starts with `pg_`, `rds`, or `dbclustergroup_`.

------

You can't use a superuser role such as `rdsadmin`, or a service account, as a router user. To run a task that needs one of these accounts, connect to the member cluster endpoint directly.

## Granting and revoking routing layer privileges
<a name="databaseclustergroups-router-users-grant-revoke"></a>

A holder of `dbclustergroup_super_admin` with the grant option, such as the administrative router user, can grant any routing layer privilege. On Aurora PostgreSQL, this is the admin option. To keep access reviews simple, record which router user holds it, and grant from that user. In scripts and access reviews, keep each privilege name in one place that you can change. Don't repeat it as a literal across statements and templates. Grant and revoke routing layer privileges as follows.

------
#### [ Aurora MySQL ]

At the routing endpoint, grant and revoke routing layer privileges with global scope, `ON *.*`. Use `WITH GRANT OPTION` only for router users that must grant the privilege to other router users.

```sql
-- Grant a routing layer privilege
GRANT dbclustergroup_user_admin ON *.* TO '{{USER}}'@'{{HOST}}';
-- Grant a privilege that the user can grant to other router users
GRANT dbclustergroup_user_admin ON *.* TO '{{USER}}'@'{{HOST}}' WITH GRANT OPTION;
-- Revoke a privilege and its grant option
REVOKE dbclustergroup_user_admin ON *.* FROM '{{USER}}'@'{{HOST}}';
-- Revoke only the grant option of each routing layer privilege
REVOKE GRANT OPTION ON *.* FROM '{{USER}}'@'{{HOST}}';
```

Don't use `GRANT ALL ON *.*`, because it grants every routing layer privilege except `dbclustergroup_super_admin`, including `dbclustergroup_user_admin`.

The routing endpoint refuses a data privilege `GRANT` with `ERROR 1227 (42000): Access denied; unknown privilege '{{PRIVILEGE}}'`. It refuses a role grant with error `1227`, `SET ROLE` with error `1235`, and `SET DEFAULT ROLE` with a syntax error, `1064`.

------
#### [ Aurora PostgreSQL ]

At the routing endpoint, grant and revoke routing layer privileges with `GRANT` and `REVOKE`. Run each statement outside a transaction block, and name one router user per statement. Use `WITH ADMIN OPTION` only for router users that must grant the privilege to other router users.

```sql
-- Grant a routing layer privilege
GRANT dbclustergroup_metadata_admin TO {{ROUTER_USER}};
-- Grant a privilege that the holder can grant to other router users
GRANT dbclustergroup_metadata_admin TO {{ROUTER_USER}} WITH ADMIN OPTION;
-- Revoke the privilege
REVOKE dbclustergroup_metadata_admin FROM {{ROUTER_USER}};
-- Revoke only the admin option
REVOKE ADMIN OPTION FOR dbclustergroup_metadata_admin FROM {{ROUTER_USER}};
```

A `GRANT` without `WITH ADMIN OPTION` of a privilege that the router user already holds with the admin option leaves the admin option in place. To remove only the admin option, use `REVOKE ADMIN OPTION FOR`.

A `REVOKE` of a routing layer privilege, or of only its admin option, doesn't remove the privilege from the router users that the revoked router user already granted it to. The routing layer doesn't record who granted a privilege, so it doesn't refuse the statement as PostgreSQL does, and `REVOKE ... CASCADE` fails with SQLSTATE `0A000`. To end a delegation, revoke the privilege from each router user that received it. To find those router users, read `dbclustergroup_sys.router_user_definition`. The `privileges` column lists every router user that holds a privilege, and the `grantable_privileges` column lists the privileges that a router user can grant to others.

The routing endpoint refuses a data privilege `GRANT` with SQLSTATE `0A000`. You can't grant one router user to another router user, for example `GRANT alice TO bob`. That statement also fails with SQLSTATE `0A000`.

------

Grant data privileges to the member cluster user on each member cluster, through a direct connection.