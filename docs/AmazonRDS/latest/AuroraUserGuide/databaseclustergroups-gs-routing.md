

# Enable routing and add data mappings

In this step, you enable routing on your database cluster group for Aurora, create a data mapping, and read your data through the routing endpoint. Routing adds a path to your data, and direct access to each member cluster stays available.

Your applications keep their direct connections to member clusters until you point them at the routing endpoint, and you choose for each application. If you don't use routing, you can continue at [Managing a database cluster group for Aurora](databaseclustergroups-managing.md).

**Topics**
+ [Choosing where to start with routing](#databaseclustergroups-adopting-starting-point)
+ [Enabling routing](#databaseclustergroups-gs-enable-routing)
+ [Finding the member cluster aliases](#databaseclustergroups-gs-member-aliases)
+ [Creating a router user](#databaseclustergroups-gs-create-users)
+ [Mapping a database or a schema](#databaseclustergroups-getting-started-map)
+ [Making a first routed read](#databaseclustergroups-getting-started-read)
+ [Describing existing data partitions with data mappings](databaseclustergroups-existing-split.md)
+ [Sending traffic through the routing layer](databaseclustergroups-routing-traffic.md)

## Choosing where to start with routing
<a name="databaseclustergroups-adopting-starting-point"></a>

Use the following table to find the page for your situation.


| You want to | Start with | 
| --- | --- | 
| Create a data mapping, and make a first routed read | [Enabling routing](#databaseclustergroups-gs-enable-routing), on this page | 
| Manage several clusters with data split across them by your application or by a proxy | [Describing existing data partitions with data mappings](databaseclustergroups-existing-split.md) | 
| Send some or all of an application's traffic through the routing endpoint | [Sending traffic through the routing layer](databaseclustergroups-routing-traffic.md) | 

Router users sign in with a password. The client, the port, and the session that you manage data mappings from depend on the engine. IAM database authentication for router users isn't available at preview, as described in [IAM database authentication](databaseclustergroups-iam.md#databaseclustergroups-iam-db-auth).

------
#### [ Aurora MySQL ]

You connect with the `mysql` client on port 3306. You manage data mappings from a session on any database, and a routed read runs in query routing mode.

------
#### [ Aurora PostgreSQL ]

You connect with `psql` on port 5432. The routing endpoint offers SCRAM-SHA-256 only. You manage data mappings from a session on the `postgres_dbclustergroup` database. A session on a mapped database routes each statement by schema and table, in query routing mode. A session on a database with a database-level mapping runs in passthrough mode.

------

## Enabling routing
<a name="databaseclustergroups-gs-enable-routing"></a>

You can enable routing when you create the group, or later with `ModifyDBClusterGroup` (`aws rds modify-db-cluster-group`). If you enabled routing in [Create a database cluster group for Aurora](databaseclustergroups-gs-create-group.md), skip to the next section. For how to turn routing on or off later, see [Enabling or disabling routing](databaseclustergroups-group-lifecycle.md#databaseclustergroups-turning-routing-on-or-off). The routing endpoint listens on port 3306 for Aurora MySQL and on port 5432 for Aurora PostgreSQL. You can't change the port. `describe-db-cluster-groups` returns it in `RoutingEndpointConfigurationInfo.Port`.

------
#### [ Console ]

**To enable routing (console)**

1. Sign in to the AWS Management Console and open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/).

1. In the navigation pane, choose **Database cluster groups**, and then choose the group.

1. Choose **Modify**.

1. Under **Routing**, select **Enable routing**.

1. Under **Network configuration**, choose the Amazon VPC, and then the subnets and security groups of the routing endpoint. Choose subnets in at least two Availability Zones, one subnet for each Availability Zone. You can't change these settings while routing is enabled.

1. Under **Routing admin credentials**, enter the admin username and password. You enter these only the first time that you enable routing. You can't change the username later, but you can change the password.

1. Choose **Save changes**. Routing changes apply immediately.  
![Router details section with the Writer endpoint, the Reader endpoint, and the Router admin username of a group. (Aurora MySQL)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/images/dbcg-console-routing-endpoint.png)  
   Aurora MySQL: After you enable routing, the Router details section of the Connectivity tab shows the routing endpoint as the Writer endpoint.

After the change, the **Connectivity** tab of the group shows the routing endpoint, as described in [Finding the routing endpoint name](databaseclustergroups-connecting.md#databaseclustergroups-routing-endpoint-names). Then note the member cluster aliases, as described in [Finding the member cluster aliases](#databaseclustergroups-gs-member-aliases).

------
#### [ AWS CLI ]

**To enable routing (AWS CLI)**

1. Put the administrator password in a JSON file that only you can read (mode 600), such as `group-admin-password.json` with the content `{"AdminUserPassword": "{{PASSWORD}}"}`.

1. With the AWS CLI, run the following command.

   ```bash
   aws rds modify-db-cluster-group --region {{REGION}} \
     --db-cluster-group-identifier {{GROUP_IDENTIFIER}} \
     --enable-routing \
     --admin-username {{ADMIN_USER}} \
     --routing-endpoint-configuration '{"VpcSubnetIds":["{{SUBNET_1}}","{{SUBNET_2}}"],"VpcSecurityGroupIds":["{{SECURITY_GROUP}}"]}' \
     --cli-input-json file://group-admin-password.json
   ```

   Specify `VpcSubnetIds` when you enable routing. Without it, the call fails with an `InvalidParameterCombination` error. Give subnets in at least two Availability Zones of one VPC, at most one subnet for each Availability Zone, each with at least two free IP addresses. While routing is on, you can't change the subnets, the security groups, or the network type, so choose them before you run the command. For the other settings, see [Network access](databaseclustergroups-network.md).

1. Delete the password file.

1. With the AWS CLI, run `describe-db-cluster-groups` until the group's status is `available`, `RoutingEnabled` is `true`, and `RoutingEndpointConfigurationInfo.Status` is `available`. Record the routing endpoint from `RoutingEndpointConfigurationInfo.Endpoint`. Use the name that the description returns, and don't compose it yourself.

------
#### [ Amazon RDS API ]

Call `ModifyDBClusterGroup` with `DBClusterGroupIdentifier`, `EnableRouting` set to `true`, `RoutingEndpointConfiguration` with at least `VpcSubnetIds`, `AdminUsername`, `AdminUserPassword`, and `ApplyImmediately`. Then call `DescribeDBClusterGroups` until `Status` is `available` and `RoutingEnabled` is `true`, and read the routing endpoint from `RoutingEndpointConfigurationInfo`.

------

If the group has no administrative router user, pass `--admin-username` and the password with `--enable-routing`. You pass them only the first time that you enable routing. You can't change the username later, but you can change the password. On Aurora PostgreSQL, the admin user holds the `dbclustergroup_super_admin` privilege `WITH ADMIN OPTION`, so it can grant every privilege for database cluster groups to other router users. For more information about the network parameters for routing, see [Routing endpoint networking](databaseclustergroups-network.md#databaseclustergroups-network-routing-endpoint).

## Finding the member cluster aliases
<a name="databaseclustergroups-gs-member-aliases"></a>

A *member cluster alias* is the name that data mappings, session pins, and data moves use for a member cluster. You don't choose it: the group assigns it, and the routing layer lists the aliases in `dbclustergroup_sys.member_cluster_mappings`. At the routing endpoint, sign in as the administrative router user and list the member clusters.

The routing endpoint requires Transport Layer Security (TLS) 1.2 or TLS 1.3, and refuses a connection without TLS. For client TLS settings, see [Encryption in transit (TLS) and at rest](databaseclustergroups-tls.md).

------
#### [ Aurora MySQL ]

Sign in with the MySQL client on port 3306, with TLS required. Without TLS, the connection gets error `3159`.

```bash
mysql -h {{ROUTING_ENDPOINT}} -P 3306 -u {{ADMIN_USER}} -p --ssl-mode=REQUIRED
```

------
#### [ Aurora PostgreSQL ]

Sign in with `psql` on port 5432, with TLS required and the UTF8 client encoding. Without TLS, the client gets a `FATAL` error with SQLSTATE `28000`, and a message that the group requires TLS connections. The routing endpoint doesn't offer channel binding, so set `channel_binding` to `prefer` or `disable`.

```bash
psql "host={{ROUTING_ENDPOINT}} port=5432 user={{ADMIN_USER}} dbname=postgres_dbclustergroup sslmode=require client_encoding=UTF8"
```

------

At the routing endpoint, list the member clusters, and record the `member_cluster_alias` of each row. The `db_cluster_identifier` column names the Aurora DB cluster that each alias stands for.

```sql
SELECT member_cluster_alias, db_cluster_identifier FROM dbclustergroup_sys.member_cluster_mappings;
```

Copy each alias from this list, and don't derive it from a cluster identifier. An alias can differ from the cluster identifier, for example after a rename. The list shows a member cluster after the group finishes adding it. If a member cluster that you added isn't in the list, repeat the listing, and write no data mapping for it until it appears. The routing layer refuses a data mapping that names an alias that isn't in this list, and writes no row.

## Creating a router user
<a name="databaseclustergroups-gs-create-users"></a>

The routing layer authenticates each client that logs in as a **router user**, which you create at the routing endpoint. When a routed statement reaches a member cluster, it runs there as the **member cluster user** of the same name, and that member cluster checks the data privileges. On Aurora MySQL, a **router user** that has no **member cluster user** of the same name on a member cluster can't reach that member cluster. The group doesn't copy database users or roles from the member clusters, so you create both accounts. The administrative router user manages data mappings at the routing endpoint. To pin a session to a member cluster as that user, also create a member cluster user of the same name there. On Aurora PostgreSQL, by default, only router users log in at the routing endpoint, the router user password and the member cluster user password are independent, and the routing layer doesn't use the member cluster user's password. When the routing endpoint parameter `enable_direct_passthrough` is `1`, you can log in as a member cluster user without a router user. This applies only to a database that has a database-level mapping. For more information, see [Passthrough authentication for Aurora PostgreSQL](databaseclustergroups-passthrough-authentication.md).

**To create a router user and its member cluster users**

1. 

------
#### [ Aurora MySQL ]

   At the routing endpoint, as the administrative router user, create the router user.

   ```sql
   CREATE USER 'app_user'@'%' IDENTIFIED BY '{{PASSWORD}}';
   ```

------
#### [ Aurora PostgreSQL ]

   At the routing endpoint, as the administrative router user on the `postgres_dbclustergroup` database, create the router user outside a transaction block. Without `LOGIN`, the role can't sign in.

   ```sql
   CREATE ROLE app_user LOGIN PASSWORD '{{PASSWORD}}';
   ```

------

1. 

------
#### [ Aurora MySQL ]

   On each member cluster, through its own cluster endpoint, create the member cluster user of the same name with read access to the database that you map next.

   ```sql
   CREATE USER IF NOT EXISTS 'app_user'@'%' IDENTIFIED BY RANDOM PASSWORD;
   GRANT SELECT ON tenant_0001.* TO 'app_user'@'%';
   ```

------
#### [ Aurora PostgreSQL ]

   On each member cluster that holds data for `app_user`, through its own cluster endpoint, create the member cluster user of the same name. You grant it access to the schema in the next section.

   ```sql
   CREATE ROLE app_user LOGIN PASSWORD '{{MEMBER_PASSWORD}}';
   ```

------

Grant data privileges on the member clusters, not at the routing endpoint. Each member cluster checks them when a statement reaches it. On Aurora MySQL, a missing member cluster user or grant shows up as an error on the first statement routed there, not at login. On Aurora PostgreSQL, `GRANT` and `REVOKE` on database objects at the routing endpoint fail with SQLSTATE `0A000`. You give the router user password in plain text or as a SCRAM-SHA-256 verifier, not as an md5 hash. At the routing endpoint, you can't create a role whose name starts with `pg_`, `rds`, or `dbclustergroup_`. For more information about authentication methods and grants, see [Router users and routing layer privileges](databaseclustergroups-router-users.md).

## Mapping a database or a schema
<a name="databaseclustergroups-getting-started-map"></a>

A *data mapping* tells the routing layer which member cluster holds a database, a schema, or a table. You manage mappings with SQL at the routing endpoint, on `dbclustergroup_sys.data_mappings`. Data mapping changes aren't transactional, so run each mapping change outside a transaction. To change mappings, you need the `dbclustergroup_metadata_admin` privilege. To read them, you need that privilege or `dbclustergroup_metadata_read_only`. The routing layer doesn't create the database or the schema on the member cluster, so you create it there first and keep it there.

A mapping places the whole mapped object on one member cluster. Both engines support database-level and table-level mappings, and Aurora PostgreSQL also supports schema-level mappings. This tutorial maps at the coarsest level: one database on Aurora MySQL, and one schema on Aurora PostgreSQL. For the other levels, and for a scaleout table whose rows span member clusters, see [Using database-level, schema-level, and table-level mappings](databaseclustergroups-mapping-levels.md).

**Before you map an existing database** or schema

Before you map a database or a schema that already holds data, check the following:
+ You plan one collocation for each database or schema that you map. Keep databases or schemas that statements join or write together in one collocation. To find them, see [Checking a captured workload against a group](databaseclustergroups-routing-traffic.md#databaseclustergroups-gs-checking-a-captured-workload-against-a-group).
+ 

------
#### [ Aurora MySQL ]

  On the member cluster that holds the database, over a direct connection, no view, foreign key, trigger, routine, or event uses a database bound for another member cluster. Such an object fails after the databases are on different member clusters. Keep those databases in one collocation, or change the object first. The catalog queries follow this list.

------
#### [ Aurora PostgreSQL ]

  On the member cluster that holds the schema, over a direct connection, no view, foreign key, trigger, or function uses a schema bound for another member cluster. Such an object fails after the schemas are on different member clusters. Keep those schemas in one collocation, or change the object first. A data move refuses a table whose foreign key has one end outside the move. It also refuses a table that has any trigger, whatever the trigger's enable mode.

------
+ Each application router user has its same-named member cluster user on the member cluster that holds the data. That user has grants on the database for Aurora MySQL, or on the schema for Aurora PostgreSQL.
+ 

------
#### [ Aurora MySQL ]

  If you plan to move data later, the member clusters don't run with `binlog_format` set to `STATEMENT` or `MIXED`. If the binary log is off on the source member cluster, a move turns it on with `ROW`.

------
#### [ Aurora PostgreSQL ]

  If you plan to move data later, the source member cluster has a free replication slot and a free WAL sender, and the destination member cluster has a free logical replication worker. A move is refused while `aurora.enhanced_logical_replication` is on. It is also refused unless `idle_replication_slot_timeout` is `0` on the source member cluster.

------

Aurora MySQL: On the member cluster (direct), list the database's triggers, routines, events, and views.

```sql
SELECT TRIGGER_NAME, EVENT_OBJECT_TABLE FROM information_schema.TRIGGERS WHERE TRIGGER_SCHEMA = '{{CLUSTER_DB}}';
SELECT ROUTINE_TYPE, ROUTINE_NAME FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA = '{{CLUSTER_DB}}';
SELECT EVENT_NAME, STATUS FROM information_schema.EVENTS WHERE EVENT_SCHEMA = '{{CLUSTER_DB}}';
SELECT VIEW_NAME, TABLE_SCHEMA, TABLE_NAME
  FROM information_schema.VIEW_TABLE_USAGE WHERE VIEW_SCHEMA = '{{CLUSTER_DB}}';
```

A mapping doesn't create the database on Aurora MySQL or the schema on Aurora PostgreSQL. If it isn't on its member cluster, create it and load it there first, over a direct connection or through a session pinned at the routing endpoint. Before you change mappings, export them, as described in [Exporting the mappings before and after a change](databaseclustergroups-changing-mappings.md#databaseclustergroups-export-mappings).

**To map one database or one schema**

1. Aurora PostgreSQL: On the first member cluster, through its own cluster endpoint, connect to the `postgres` database as the primary user. If the database `app_db` doesn't exist, create it. Then connect to `app_db`, for example with `\c app_db` in `psql`.

   ```sql
   CREATE DATABASE app_db;
   ```

1. 

------
#### [ Aurora MySQL ]

   On the first member cluster, through its own cluster endpoint, create the database with one table and one row.

   ```sql
   CREATE DATABASE tenant_0001;
   CREATE TABLE tenant_0001.customers (id BIGINT PRIMARY KEY, name VARCHAR(100));
   INSERT INTO tenant_0001.customers VALUES (1, 'Example customer');
   ```

------
#### [ Aurora PostgreSQL ]

   In `app_db`, create a schema with one table and one row.

   ```sql
   CREATE SCHEMA tenant_0001;
   CREATE TABLE tenant_0001.customers (id bigint PRIMARY KEY, name varchar(100));
   INSERT INTO tenant_0001.customers VALUES (1, 'Example customer');
   ```

   Grant `app_user` access to the schema and the table. The `GRANT CONNECT` matters only if you revoked `CONNECT` from `PUBLIC`.

   ```sql
   GRANT CONNECT ON DATABASE app_db TO app_user;
   GRANT USAGE ON SCHEMA tenant_0001 TO app_user;
   GRANT SELECT ON tenant_0001.customers TO app_user;
   ```

------

1. 

------
#### [ Aurora MySQL ]

   At the routing endpoint, as the administrative router user with autocommit on, insert one mapping row. Use the first member cluster's alias, and name a collocation for the database.

   ```sql
   INSERT INTO dbclustergroup_sys.data_mappings
     (cluster_db_name, router_db_name, member_cluster_alias, router_collocation_group)
   VALUES ('tenant_0001', 'tenant_0001', '{{MEMBER_CLUSTER_ALIAS_1}}', 'cg_tenant_0001');
   ```

------
#### [ Aurora PostgreSQL ]

   At the routing endpoint, as the administrative router user on the `postgres_dbclustergroup` database, insert one mapping row. Use the first member cluster's alias, and name a collocation for the schema.

   ```sql
   INSERT INTO dbclustergroup_sys.data_mappings
       (cluster_db_name, cluster_schema_name, router_db_name, router_schema_name, member_cluster_alias, router_collocation_group)
   VALUES ('app_db', 'tenant_0001', 'app_db', 'tenant_0001', '{{MEMBER_CLUSTER_ALIAS}}', 'cg_tenant_0001');
   ```

------

1. 

------
#### [ Aurora MySQL ]

   At the routing endpoint, check that the statement affected one row, and read the mapping back. For the read, see [SELECT FROM dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-select-data-mappings.md).

   ```sql
   SELECT * FROM dbclustergroup_sys.data_mappings;
   ```

------
#### [ Aurora PostgreSQL ]

   At the routing endpoint, read the mapping back.

   ```sql
   SELECT * FROM dbclustergroup_sys.data_mappings
   WHERE (router_db_name, router_schema_name) = ('app_db', 'tenant_0001');
   ```

------

A *collocation* is a named group of tables and key values that stay on one member cluster and move together. Name a collocation on every mapping row, so that each database, schema, or table can move on its own and a routing function can name it. If you leave out `router_collocation_group`, the routing layer uses the member cluster alias as the collocation. The database or schema then joins the member cluster's default collocation, and moves with everything else there. For table-level mappings, see [Using database-level, schema-level, and table-level mappings](databaseclustergroups-mapping-levels.md).

------
#### [ Aurora MySQL ]

If the insert names an alias that `dbclustergroup_sys.member_cluster_mappings` doesn't list, the routing layer writes no row. It returns error 64004 (42000), `Member cluster '{{alias}}' doesn't exist`. For the fix, see [Routing and data mapping errors](databaseclustergroups-errors-routing.md).

------
#### [ Aurora PostgreSQL ]

Filter `data_mappings` with a column equality or a tuple equality, as in the previous step. A filter with `AND`, `OR`, or `IN` fails with SQLSTATE `0A000`. If the alias names no member cluster, the insert fails with SQLSTATE `42704`, `member cluster "<alias>" doesn't exist`, and the routing layer writes no row. A malformed alias fails with SQLSTATE `0A000`. For the statements on mappings, see [Data mapping statements](databaseclustergroups-sql-mappings.md).

------

**Tables whose rows span member clusters**

If one table's rows are split across member clusters, map each member cluster's copy of the table at table level, each in its own collocation, and create a scaleout table over those member tables. A routing function, `MOD`, `HASH`, `PREFIX`, or `COLUMN`, maps each routing key value to a collocation, and every statement on the scaleout table carries the routing key. A dependent table, such as an orders table beside a customers table, carries the same key column and routes with its parent through `USING ROUTING FUNCTION OF`, in the same collocations. Choose the key and the function before you load data, because a routing function has no `ALTER` statement. On Aurora PostgreSQL, a table-level mapping names the database, the schema, and the table on both sides, `COLUMN` takes an `integer`, `bigint`, `smallint`, `varchar(n)`, or `char(n)` key, not `text` or a date or time type, and `VALUES IN RANGE` isn't supported on a string key. For the procedure, see [Creating and loading a scaleout table](databaseclustergroups-create-scaleout-table.md). To choose a key, see [Choosing a routing key and routing function](databaseclustergroups-routing-key.md).

A data mapping change reaches the routing layer within a short time. When a data mapping changes, a member cluster refuses a statement routed on the older mapping.

------
#### [ Aurora MySQL ]

A statement that the routing layer routes on the older mapping gets error 1412 on Aurora MySQL. The session stays open, and a retry routes on the new mapping. Inside a transaction, a statement that needs a mapping changed after the transaction's first routed statement fails with error 63928 (Aurora MySQL), and the routing layer has already rolled the whole transaction back, so retry the whole transaction. For the error codes and the retry rule, see [Applying data mapping changes](databaseclustergroups-data-mappings.md#databaseclustergroups-when-a-data-mapping-change-takes-effect).

------
#### [ Aurora PostgreSQL ]

Outside a transaction block, the routing layer re-sends a simple-query request up to 3 times before the client gets SQLSTATE `40001`. It doesn't re-send an extended-protocol request, such as a prepared statement from a driver. Inside a transaction block, roll back and retry the whole transaction. The session stays open. For the retry rule, see [Applying data mapping changes](databaseclustergroups-data-mappings.md#databaseclustergroups-when-a-data-mapping-change-takes-effect).

------

## Making a first routed read
<a name="databaseclustergroups-getting-started-read"></a>

Read the mapped table through the routing endpoint as `app_user`.

**To make a first routed read**

1. 

------
#### [ Aurora MySQL ]

   From your SQL host, sign in to the routing endpoint as `app_user`, with TLS required.

   ```bash
   mysql -h {{ROUTING_ENDPOINT}} -P 3306 -u app_user -p --ssl-mode=REQUIRED
   ```

------
#### [ Aurora PostgreSQL ]

   From your SQL host, sign in to the routing endpoint as `app_user` on the database `app_db`, with TLS required.

   ```bash
   psql "host={{ROUTING_ENDPOINT}} port=5432 user=app_user dbname=app_db sslmode=require client_encoding=UTF8"
   ```

   The routing layer accepts the sign-in because `app_db` has a data mapping. The session runs in query routing mode.

------

1. At the routing endpoint, read the table. The connection runs in query routing mode, and the routing layer sends the statement to the member cluster that the mapping for `tenant_0001` names. That member cluster returns the row that you inserted.

   ```sql
   SELECT * FROM tenant_0001.customers;
   ```

   Aurora PostgreSQL: The output looks like the following.

   ```
    id |       name
   ----+------------------
     1 | Example customer
   (1 row)
   ```

A `SELECT 1` that succeeds proves only the sign-in, because the routing layer answers it itself. To test the path to a member cluster, read a mapped table, as in this procedure. If the read fails with an error from the member cluster, check that `app_user` and its grants exist there. On Aurora MySQL, `USE` with a misspelled or unmapped name doesn't fail when you send it: the error arrives with your first query. For connection modes, see [Sessions, transactions, and session pinning](databaseclustergroups-sessions.md). For client settings, see [Connecting to the routing endpoint](databaseclustergroups-connecting.md).

Aurora PostgreSQL: Give the database name when you sign in. Without it, `psql` uses the user name as the database name. The routing layer then refuses the sign-in with SQLSTATE `3D000`, `database "app_user" does not exist`, and the hint `Connect to database "postgres_dbclustergroup", or to a database that has a data mapping.` A query on a table in a schema that has no mapping fails with SQLSTATE `42P01`, `relation "<schema>.<table>" does not exist`. For connection modes, see [Sessions, transactions, and session pinning](databaseclustergroups-sessions.md). For client settings, see [Connecting to the routing endpoint](databaseclustergroups-connecting.md).

**Result:** You read data through one endpoint, under the database name or, on Aurora PostgreSQL, the schema name that your application already uses. Next, remove the resources that you created for the tutorial, in [Cleaning up resources](databaseclustergroups-gs-clean-up.md).