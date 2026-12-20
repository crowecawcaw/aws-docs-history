

# CloudWatch metrics for database cluster groups for Aurora

Read the CloudWatch metrics of a database cluster group for Aurora, its routing layer, and each member cluster. Data movement jobs don't publish CloudWatch metrics; see [Data movement metrics](#databaseclustergroups-metrics-data-movement). For logs and events, see [Logs for database cluster groups for Aurora](databaseclustergroups-logging.md) and [Amazon RDS events for database cluster groups for Aurora](databaseclustergroups-group-events.md).

To view the group's metrics in the Amazon RDS console, choose **Database cluster groups** in the navigation pane, choose the group, and then choose the **Monitoring** tab.

## Dimensions
<a name="databaseclustergroups-metrics-dimensions"></a>

You can filter metrics for database cluster groups for Aurora by using the dimensions in the following table. On Aurora MySQL, the metrics are in the `AWS/RDS` namespace. On Aurora PostgreSQL, the metrics of the group, its routing layer, and its member clusters are in the `AWS/RDS-Preview` namespace, because Aurora PostgreSQL runs in the database preview environment. For the preview environment, see [Working with the database preview environment](working-with-the-apg-database-preview-environment.md).

To list a group's metrics, run `aws cloudwatch list-metrics --namespace AWS/RDS --dimensions Name=DbClusterGroupId,Value={{GROUP_IDENTIFIER}}`. On Aurora PostgreSQL, use `--namespace AWS/RDS-Preview`.


| Dimension | Filters the requested data for . . . | 
| --- | --- | 
| DbClusterGroupId | One database cluster group for Aurora. The value is the group identifier that you chose. The routing layer publishes each of its metrics under DbClusterGroupId alone, and also under DbClusterGroupId with HostType. On Aurora MySQL, the member clusters' metrics are also combined into one group value. | 
| DbClusterGroupId, HostType | The routing layer's metrics for one group only, when HostType is router. It doesn't split the metrics by host: the series holds the same values as the series under DbClusterGroupId alone. | 
| DBClusterIdentifier | One member cluster, as for any Aurora DB cluster. For the other Aurora dimensions, such as Role and DBInstanceIdentifier, see [Amazon CloudWatch dimensions for Aurora](dimensions.md). | 

The routing layer publishes one value for the whole group in each series. No dimension splits its metrics by routing layer host. No dimension combines `DbClusterGroupId` with `DBClusterIdentifier`. On Aurora MySQL, to find the member cluster behind a group value, read the same metric for each member cluster's `DBClusterIdentifier`. The Amazon VPC endpoints that serve the routing endpoint publish their metrics in the `AWS/PrivateLinkEndpoints` namespace, with their own dimensions, as described in [Routing layer metrics and signals](#databaseclustergroups-monitoring-the-router).

## Group metrics
<a name="databaseclustergroups-metrics-group"></a>

**Aurora MySQL:** The group publishes the member clusters' metrics, combined, under the `DbClusterGroupId` dimension, whose value is the group's identifier. Each member cluster also keeps publishing under its own `DBClusterIdentifier`. Use the group value to see whether a metric is high across the group, and then use the `DBClusterIdentifier` values to find the member cluster that drives it. For example, to detect one member cluster with high processor use, create an alarm on the maximum of `CPUUtilization` for the group.

**Aurora MySQL:** A group value combines the member clusters' values by metric family:


| Metric family (Aurora MySQL) | Group value | 
| --- | --- | 
| Throughput, counts, input and output operations, connections, storage, and network (Aurora MySQL) | The sum across member clusters | 
| Processor use, capacity units, latency, memory health, and replica lag (Aurora MySQL) | The maximum, from the member cluster with the highest value | 
| Freeable memory and free local storage (Aurora MySQL) | The minimum, from the member cluster with the lowest value | 
| Latency percentiles (Aurora MySQL) | A merge of the member clusters' histograms, not an average of their percentiles | 

**Aurora MySQL:** A group value covers only the member clusters that published a data point in the period, so it can cover fewer member clusters than the group holds. Group metrics don't state how many member clusters they cover, and no metric reports how many member clusters the routing layer can reach. Before you act on a group value, list the member clusters with `DescribeDBClusterGroups` and check each one's status with `DescribeDBClusters`.

**Aurora PostgreSQL:** Each member cluster keeps publishing its metrics under its own `DBClusterIdentifier`; see [Member cluster metrics](#databaseclustergroups-metrics-member-clusters).

**Aurora PostgreSQL:** For the group's statement throughput, use the routing layer's `RouterQueryThroughput`, `RouterSelectThroughput`, and `RouterDMLThroughput`. These count only statements that come through the routing endpoint.

## Routing layer metrics and signals
<a name="databaseclustergroups-monitoring-the-router"></a>

The routing layer publishes its metrics under the `DbClusterGroupId` dimension, and again with the `HostType` dimension set to `router`; see [Dimensions](#databaseclustergroups-metrics-dimensions). On Aurora MySQL, routing layer metrics are in the `AWS/RDS` namespace. On Aurora PostgreSQL, routing layer metrics are in the `AWS/RDS-Preview` namespace. Use the following signals to monitor the routing path:
+ **Routing layer metrics.** Throughput, connection counts, errors, and latency. `RouterProcessingLatency`, in microseconds, is the time that the routing layer adds to a request. The statement latency metrics, such as `RouterQueryLatency`, are in milliseconds. A request that the routing layer answers itself counts in throughput and in `RouterQueryLatency`, but adds no sample to the statement-type latency metrics, such as `RouterSelectLatency`. When application latency rises, compare `RouterProcessingLatency` with the member cluster's own latency metrics to see where the time is spent. For the full list of routing layer metrics, with their units and statistics, see [Routing layer metrics reference for database cluster groups for Aurora](databaseclustergroups-metrics-reference.md).
+ **Aurora PostgreSQL:** **Sign-in failures.** `RouterLoginFailures` counts every refused sign-in, whatever the cause: a wrong password or user name, a TLS requirement, a locked account, or a fault on the AWS side. A rise isn't proof of a client fault. Read the routing layer's PostgreSQL log for the cause; see [Log structure](databaseclustergroups-logging.md#databaseclustergroups-logging-structure).
+ **Routed sessions.** The routing layer's session list shows the sessions that came through the routing layer and the member cluster that each one runs on. On Aurora MySQL, it is `dbclustergroup_sys.router_processlist`. On Aurora PostgreSQL, it is `pg_catalog.router_stat_activity`, which shows the member cluster alias. Direct connections appear only on their member cluster. See [Reading the routed session list](#databaseclustergroups-metrics-routed-session-list).
+ **Amazon VPC endpoint metrics.** The interface Amazon VPC endpoints that serve the routing endpoint publish `AWS/PrivateLinkEndpoints` metrics in your account: `ActiveConnections`, `NewConnections`, `BytesProcessed`, `PacketsDropped`, and `RstPacketsReceived`. Query them with all four dimensions, `Endpoint Type`, `Service Name`, `VPC Endpoint Id`, and `VPC Id`; a query that names only `VPC Endpoint Id` returns no data. For new connections per second, divide the per-minute `Sum` of `NewConnections` by 60. For the most connections held in a minute, use the `Maximum` of `ActiveConnections`. To find the endpoints, see [Finding the routing endpoint's Amazon VPC endpoints](databaseclustergroups-network.md#databaseclustergroups-network-vpc-endpoints).
+ **Client-side checks.** Record latency and errors per statement type in the application. Add scheduled checks that separate the routing path from one member cluster: a `SELECT 1` that the routing layer answers itself, a routed read for each member cluster, and a direct read for each member cluster.

### Connections at each point
<a name="databaseclustergroups-metrics-connections"></a>

The routing layer multiplexes connections, so client connections don't map one to one to connections on a member cluster. Connections count at three points:
+ Client connections to the routing endpoint: `RouterClientConnections`, which counts established connections and connections still in setup.
+ The routing layer's connections to the member clusters: `RouterToMemberConnections`. Of these, `ActiveRouterToMemberConnections` wait for a reply from a member cluster, and `RouterPinnedConnections` are pinned to a client session.
+ Connections on a member cluster, routed and direct. For Aurora MySQL, they are limited by the engine's `max_connections` setting, and a member cluster's `DatabaseConnections` includes the sessions that the routing layer and data movement jobs open on it. For Aurora PostgreSQL, direct connections, and the backends that serve routed sessions, are limited by the `max_connections` parameter. Routed connections are limited to `max_connections` by default. To count the connections on a member cluster by source, count the `pg_stat_activity` rows left-joined to `aurora_dbclustergroup_connections()`, by `connection_source`. A direct session has no row in the function; see [Monitoring member clusters side by side](databaseclustergroups-monitoring.md#databaseclustergroups-monitoring-member-clusters-side-by-side).

### Reading the routed session list
<a name="databaseclustergroups-metrics-routed-session-list"></a>

------
#### [ Aurora MySQL ]

At the routing endpoint, list the open connections of one router user. To see other router users' connections, you need the `dbclustergroup_process_admin` privilege.

```sql
SELECT id, user, host, db, command, time
  FROM dbclustergroup_sys.router_processlist
 WHERE user = '{{USER_NAME}}';
```

The `WHERE` clause accepts comparisons of a column with a literal value (equal, not equal, less than, less than or equal, greater than, greater than or equal), joined by `AND`. It refuses `OR`, `NULL` comparisons, `IS NULL`, `LIKE`, and `IN`, and the query refuses `ORDER BY`, `GROUP BY`, `DISTINCT`, and joins. It accepts `LIMIT n`, `LIMIT n OFFSET m`, and `LIMIT m, n` with integer literals. For example, `WHERE command = 'Query' AND time >= 60` finds statements that have run for a minute or more. For other filters, read the whole table and filter in your client. For the columns, see [Process list: router\_processlist and router\_stat\_activity](databaseclustergroups-sysviews-router-processlist.md). To follow one session to its member cluster, see [Tracing a session or statement across the group](databaseclustergroups-trace-session.md).

------
#### [ Aurora PostgreSQL ]

At the routing endpoint, list the sessions of one router user. Every router user can read `router_stat_activity`. To see the details of other router users' sessions, you need the `dbclustergroup_process_admin` privilege. Without it, their rows are redacted and their `query` reads `<insufficient privilege>`. Always qualify the name with `pg_catalog`.

```sql
SELECT router_session_id, member_cluster_alias, usename, datname, state, query
  FROM pg_catalog.router_stat_activity
 WHERE usename = '{{USER_NAME}}';
```

The query refuses `ORDER BY` with SQLSTATE `0A000`, `ORDER BY is not supported on this table`. It also refuses `GROUP BY` (`GROUP BY and HAVING are not supported on this table`) and `DISTINCT` (`DISTINCT is not supported on this table`). It accepts `WHERE`, `LIMIT`, and `OFFSET`. For anything else, read the rows and process them in your client. To follow one session to its member cluster, see [Tracing a session or statement across the group](databaseclustergroups-trace-session.md).

The routing layer fills only some columns. A routing layer row has `pid`, `datname`, `usename`, `application_name`, `state`, and `query`. Each member cluster that the session reached adds a row with `router_session_id`, `member_cluster_alias`, `usename`, and `datname`. The `query_trace_id` and `datid` columns are always `NULL`, so don't use them to match sessions. The `query` column holds the first 1,023 bytes of the statement and keeps the last statement after the session goes idle. The `state` column is `active` or `idle`, so the list doesn't show open transactions or lock waits. Time, wait event, and client address columns are always `NULL`. For the columns, see [Process list: router\_processlist and router\_stat\_activity](databaseclustergroups-sysviews-router-processlist.md).

------

**Aurora MySQL:** Through the routing endpoint, `SHOW PROCESSLIST` and `SHOW FULL PROCESSLIST` return error 1235 unless the session is pinned, so read `router_processlist` instead. In a pinned session, the process list is the member cluster's own. A thread identifier is local to one member cluster, so read the process list again after every change of pin.

**Aurora PostgreSQL:** Through the routing endpoint, `pg_stat_activity`, `pg_locks`, and the other cluster-wide statistics views fail with SQLSTATE `0A000`, `querying "{{relation}}" is not supported`, so read `router_stat_activity` instead. In a pinned session, every statement runs on the pinned member cluster, so `pg_stat_activity` is the member cluster's own. A `pid` there is local to one member cluster, so read the view again after every change of pin. To cancel or end a routed session, see [Sessions, transactions, and session pinning](databaseclustergroups-sessions.md).

## Data movement metrics
<a name="databaseclustergroups-metrics-data-movement"></a>

Data movement jobs report their progress through `dbclustergroup_data_movement.move_info`, the data movement log, and Amazon RDS events, not through CloudWatch metrics. A job can run for hours and uses input and output on its source and target member clusters, so watch their metrics while it runs. For more information, see [Reading move status](databaseclustergroups-running-a-move.md#databaseclustergroups-move-monitoring).

## Member cluster metrics
<a name="databaseclustergroups-metrics-member-clusters"></a>

Each member cluster keeps publishing its Aurora metrics under its own `DBClusterIdentifier` dimension. On Aurora MySQL, joining a group doesn't rename these metrics or change their dimensions, so existing alarms and dashboards keep working. For the metrics, see [Amazon CloudWatch metrics for Amazon Aurora](Aurora.AuroraMonitoring.Metrics.md) and [Monitoring Amazon Aurora metrics with Amazon CloudWatch](monitoring-cloudwatch.md). On Aurora PostgreSQL, for the namespace of each member cluster metric, see [Dimensions](#databaseclustergroups-metrics-dimensions). To compare member clusters, see [Monitoring member clusters side by side](databaseclustergroups-monitoring.md#databaseclustergroups-monitoring-member-clusters-side-by-side).

**Aurora MySQL:** Performance Insights and CloudWatch Database Insights have no group view, so read them per DB instance on each member cluster. The routing layer doesn't report to Performance Insights, so statement load comes from the member clusters only. A cluster keeps its Database Insights mode and retention period when it joins a group, so member clusters can differ. For more information, see [Monitoring DB load with Amazon CloudWatch Database Insights on Amazon Aurora](USER_PerfInsights.md) and [Monitoring Amazon Aurora databases with CloudWatch Database Insights](USER_DatabaseInsights.md). To compare member clusters, see [Monitoring member clusters side by side](databaseclustergroups-monitoring.md#databaseclustergroups-monitoring-member-clusters-side-by-side).