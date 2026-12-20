

# Monitoring database cluster groups for Aurora

Monitor a database cluster group for Aurora, its [routing layer](databaseclustergroups-architecture.md), and its data movement through their metrics, logs, and events, and compare its [member clusters](databaseclustergroups-member-clusters.md) side by side. Monitoring works with routing enabled or disabled.

## Overview
<a name="databaseclustergroups-monitoring-overview"></a>

At the group level, you monitor three things:
+ **Aurora MySQL:** **The group.** CloudWatch metrics that combine the member clusters' values, the group's audit logs, and the group's Amazon RDS events.

  **Aurora PostgreSQL:** **The group.** The group's CloudWatch metrics, its audit entries, and its Amazon RDS events, as described in [Overview](#databaseclustergroups-monitoring-overview). The group's CloudWatch metrics come from the routing layer and exist only while routing is enabled.
+ **The routing layer.** If you use routing, the routing layer's CloudWatch metrics and logs, its session list, and the metrics of the Amazon VPC endpoints that serve the [routing endpoint](databaseclustergroups-connecting.md). On Aurora PostgreSQL, the routing layer writes one PostgreSQL log, which also holds its audit entries, and its session list is `pg_catalog.router_stat_activity`.
+ **Data movement.** The progress of each [data movement job](databaseclustergroups-data-movement.md), in `dbclustergroup_data_movement.move_info` at the routing endpoint (see [move\_info](databaseclustergroups-sysviews-move-info.md)), in the data movement log, and in the group's Amazon RDS events.

Each member cluster stays a standard Aurora DB cluster, with its own metrics, logs, and events. On Aurora MySQL, it also has its own Performance Insights data. Monitor it as you would any Aurora DB cluster; see [Monitoring metrics in an Amazon Aurora cluster](MonitoringAurora.md). On Aurora PostgreSQL, for the namespace of each member cluster metric, see [Dimensions](databaseclustergroups-metrics.md#databaseclustergroups-metrics-dimensions).

To tell whether added latency or an error comes from the routing layer or from one member cluster, use the following table to choose where to look first.


| Question | Tool | Where to read it | 
| --- | --- | --- | 
| Is a group metric high, and which member cluster drives it? | CloudWatch metrics | The group metrics, the routing layer metrics, and each member cluster's metrics. See [CloudWatch metrics for database cluster groups for Aurora](databaseclustergroups-metrics.md). | 
| What happened to a statement or a connection? | Amazon CloudWatch Logs | The routing layer's logs and the log groups of each member cluster. On Aurora PostgreSQL, the routing layer has one PostgreSQL log group. See [Logs for database cluster groups for Aurora](databaseclustergroups-logging.md). | 
| Which statements carry the load? | Performance Insights and Database Insights (Aurora MySQL), SQL statistics (Aurora PostgreSQL) | For Aurora MySQL, each DB instance of each member cluster. For Aurora PostgreSQL, pg\_stat\_statements on each member cluster, connected directly. See [Monitoring member clusters side by side](#databaseclustergroups-monitoring-member-clusters-side-by-side). | 
| What is a session doing now? | SQL diagnostics | The routing layer's session list and each member cluster's own views. On Aurora PostgreSQL, read pg\_catalog.router\_stat\_activity at the routing endpoint, and pg\_stat\_activity on each member cluster, connected directly. See [Routing layer metrics and signals](databaseclustergroups-metrics.md#databaseclustergroups-monitoring-the-router). | 
| What changed, and who changed it? | Amazon RDS events and audit entries | See [Amazon RDS events for database cluster groups for Aurora](databaseclustergroups-group-events.md) and [Auditing access and member cluster configuration](databaseclustergroups-auditing.md). | 

## Monitoring member clusters side by side
<a name="databaseclustergroups-monitoring-member-clusters-side-by-side"></a>

To compare member clusters, take the same reading on each one and put each member cluster in its own column.

**To monitor member clusters side by side**

1. List the member clusters with `describe-db-cluster-groups`. With routing enabled, you can also query `dbclustergroup_sys.member_cluster_mappings` at the routing endpoint (see [member\_cluster\_mappings](databaseclustergroups-sysviews-member-cluster-mappings.md)). Use each member cluster's alias in SQL at the routing endpoint, and its DB cluster identifier with the AWS CLI, CloudWatch, and Amazon CloudWatch Logs. For the parameters, see `DescribeDBClusterGroups` in the *Amazon RDS API Reference*.

   ```bash
   aws rds describe-db-cluster-groups --region {{REGION}} --db-cluster-group-identifier {{GROUP_IDENTIFIER}} \
     --query 'DBClusterGroups[0].DBClusterGroupMembers'
   ```

1. In CloudWatch, read the same metric, period, and statistic for each member cluster's `DBClusterIdentifier`, one column per member cluster.

1. In Amazon CloudWatch Logs, query each member cluster's log groups over the same time window. For example, read the error log or slow query log on Aurora MySQL, or the PostgreSQL log on Aurora PostgreSQL.

1. 

------
#### [ Aurora MySQL ]

   Open Performance Insights, or the Database Insights per-instance dashboard, on each member cluster's writer, and on its readers when they serve reads. Use the same time window on each.

------
#### [ Aurora PostgreSQL ]

   On each member cluster, connected directly, read `pg_stat_statements` at the start and at the end of the same time window, and compare the differences. The view holds totals since its statistics were last reset. Create the extension in each database on each member cluster.

------

1. On each member cluster, connect directly and run SQL diagnostics in a read-only session with a statement time limit.

------
#### [ Aurora MySQL ]

   ```sql
   SET SESSION transaction_read_only = ON, max_execution_time = 60000,
               lock_wait_timeout = 5, innodb_lock_wait_timeout = 5;
   ```

   To count sessions, use `Threads_connected`, or count by connection source: a session that the routing layer opened carries the `_rds_connection_source` connect attribute in `performance_schema.session_connect_attrs`. For more information, see [Tracing a session or statement across the group](databaseclustergroups-trace-session.md).

------
#### [ Aurora PostgreSQL ]

   ```sql
   SET default_transaction_read_only = on;
   SET statement_timeout = '60s';
   SET lock_timeout = '5s';
   ```

   To split sessions by connection source, join `pg_stat_activity` to `pg_catalog.aurora_dbclustergroup_connections()` on `pid` with a left join. The function returns a `connection_source` of `ROUTER`, `DATA_MOVER`, or `UNKNOWN`. A session with no row in the function is a direct session, or a pooled backend that no routed session holds at that moment. In the following query, `(none)` counts the sessions with no row. The connecting client declares the source, so don't use it for security decisions. For more information, see [Tracing a session or statement across the group](databaseclustergroups-trace-session.md).

   ```sql
   SELECT coalesce(c.connection_source, '(none)') AS connection_source, count(*) AS sessions
     FROM pg_stat_activity a
     LEFT JOIN pg_catalog.aurora_dbclustergroup_connections() c ON c.pid = a.pid
    WHERE a.backend_type = 'client backend'
    GROUP BY 1;
   ```

------

When you compare the results:
+ **Don't average percentiles across member clusters.** The average or the maximum of the member clusters' p99 values isn't the group's p99, and a group average can hide one member cluster with high load.
+ **Split load by origin.** Separate routed sessions from direct ones. A batch job connected directly to one member cluster raises that member cluster's load without any routed traffic.
+ **Compare capacity settings, not current capacity.** For Aurora Serverless v2 member clusters, a difference in minimum or maximum capacity is a finding.

To find the cause of uneven load, including lock waits and long transactions on one member cluster, see [Troubleshooting uneven load across member clusters](databaseclustergroups-ts-uneven-load.md).

## Monitoring data movement
<a name="databaseclustergroups-monitoring-data-movement"></a>

Data movement jobs report their progress through `dbclustergroup_data_movement.move_info` at the routing endpoint, the data movement logs, and the group's Amazon RDS events, not through CloudWatch metrics. Because a job uses input and output on its source and target member clusters, watch their metrics while it runs. To read a job's progress, cut over, and cancel a job, see [Moving a collocation](databaseclustergroups-running-a-move.md).