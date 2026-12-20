

# Connect and check your member clusters

In this step, you connect to each member cluster of your database cluster group for Aurora directly and check it. Each member cluster keeps its own cluster and instance endpoints, and a connection to them carries the full SQL of a standalone Aurora DB cluster, with cluster names.

## Connecting to a member cluster
<a name="databaseclustergroups-gs-connect-direct"></a>

A direct connection to a member cluster follows that cluster's own TLS settings, as for any Aurora DB cluster. For those settings, see [TLS connections to Aurora MySQL DB clusters](AuroraMySQL.Security.md#AuroraMySQL.Security.SSL) and [Securing Aurora PostgreSQL data with SSL/TLS](AuroraPostgreSQL.Security.md#AuroraPostgreSQL.Security.SSL). The examples on this page connect with TLS.

**To connect to a member cluster directly**

1. In the Amazon RDS console or with the AWS CLI, find the member cluster's cluster endpoint, as described in [Amazon Aurora endpoint connections](Aurora.Overview.Endpoints.md).

1. From your SQL host, connect to the member cluster's cluster endpoint. Use a database user that you keep for direct connections. The command follows this procedure.

------
#### [ Aurora MySQL ]

The following command connects with the MySQL client, with TLS required. The setting `--ssl-mode=REQUIRED` encrypts the connection but doesn't verify the server's identity. For {{PORT}}, use the port of the member cluster, 3306 by default.

```bash
mysql -h {{MEMBER_CLUSTER_ENDPOINT}} -P {{PORT}} -u {{USER}} -p --ssl-mode=REQUIRED
```

------
#### [ Aurora PostgreSQL ]

The following command connects with `psql`, with TLS required. The setting `sslmode=require` encrypts the connection but doesn't verify the server's identity. For {{PORT}}, use the port of the member cluster, 5432 by default.

```bash
psql "host={{MEMBER_CLUSTER_ENDPOINT}} port={{PORT}} user={{USER}} dbname={{DATABASE}} sslmode=require"
```

------

For general Aurora connection steps, see [Connecting to an Amazon Aurora DB cluster](Aurora.Connecting.md).

## Checking your member clusters
<a name="databaseclustergroups-gs-connect-checks"></a>

Over a direct connection, check the settings that your application depends on. Through the routing endpoint, the routing layer sets some session parameters itself. For those parameters, member cluster parameter group values don't apply to routed sessions. The session parameters that it sets depend on the engine. For the system variables and session parameters that the routing layer holds, sets, and forwards, and the values it uses, see [Supported system variables and session parameters](databaseclustergroups-system-variables.md).

Keep the other parameters that affect how a statement is interpreted the same on every member cluster. A member cluster returns no error when they differ, and Aurora doesn't check DB parameter values, encoding, or collation when a cluster joins.

------
#### [ Aurora MySQL ]

The routing layer sets `sql_mode`, `time_zone`, `autocommit`, `transaction_isolation`, the character set, and the other variables in the starting values table in [Session variables and parameters the routing layer holds and forwards](databaseclustergroups-system-variables.md#databaseclustergroups-sysviews-held-forwarded).

The default `sql_mode` is empty, so routed writes aren't strict: an out-of-range number is stored as the column's limit, and an over-long string is cut, each with a warning. To get strict mode, set the `sql_mode` routing endpoint parameter, for example to `STRICT_TRANS_TABLES`.

------
#### [ Aurora PostgreSQL ]

The routing layer sets `DateStyle`, `TimeZone`, `default_transaction_isolation`, and `client_encoding` on every member cluster session, unless the client sets them. For their starting values, see the starting values table in [Session variables and parameters the routing layer holds and forwards](databaseclustergroups-system-variables.md#databaseclustergroups-sysviews-held-forwarded).

Member cluster parameter group values and role defaults for these parameters don't apply to routed sessions. A routed session accepts only the `UTF8` client encoding. Other parameters, such as `statement_timeout`, keep each member cluster's value.

------

**To check a member cluster**

1. With the AWS CLI, run `describe-db-cluster-groups` and read `MinEngineVersion` and `MaxEngineVersion`. If the two values differ, the member clusters run different engine versions, which a wave upgrade can leave in place. On each version, check the settings that your application depends on.

1. On each member cluster, through a direct connection, read the settings that must match. The queries for your engine follow this procedure.

1. Compare the results across member clusters. Align any value that differs before you enable routing.

1. On each member cluster, through a direct connection, read the connection limit, and check that it fits your connection pools.

------
#### [ Aurora MySQL ]

The following queries read the engine version, variables that keep each member cluster's value, and the character set and collation of the current database. Run them on each member cluster, in each database that you plan to route.

```sql
SELECT @@aurora_version;
SELECT @@div_precision_increment, @@innodb_lock_wait_timeout, @@max_execution_time;
SELECT SCHEMA_NAME, DEFAULT_CHARACTER_SET_NAME, DEFAULT_COLLATION_NAME
  FROM information_schema.SCHEMATA WHERE SCHEMA_NAME = DATABASE();
```

------
#### [ Aurora PostgreSQL ]

The following queries read the engine version, a parameter that keeps each member cluster's value, and the encoding and collation of the current database. Run them on each member cluster, in each database that you plan to route.

```sql
SELECT aurora_version();
SHOW statement_timeout;
SELECT datname, pg_encoding_to_char(encoding), datcollate, datctype
  FROM pg_database WHERE datname = current_database();
```

------

The following query reads the connection limit.

------
#### [ Aurora MySQL ]

```sql
SELECT @@max_connections;
```

------
#### [ Aurora PostgreSQL ]

```sql
SHOW max_connections;
```

------

For what to align before a cluster joins, see [Adding and removing member clusters](databaseclustergroups-member-clusters.md).

## Direct connections and the routing endpoint
<a name="databaseclustergroups-gs-connect-next"></a>

Direct connections to each member cluster keep working alongside the routing endpoint. Both are supported ways to connect. For endpoint names, client settings, and when to connect directly to a member cluster, see [Connecting to the routing endpoint](databaseclustergroups-connecting.md).

**Result:** You can reach each member cluster through its own endpoint, and the settings match on every member cluster.

If you use routing, continue with [Enable routing and add data mappings](databaseclustergroups-gs-routing.md). If you don't use routing, you can continue at [Managing a database cluster group for Aurora](databaseclustergroups-managing.md). To remove the resources that you created for the tutorial, see [Cleaning up resources](databaseclustergroups-gs-clean-up.md).