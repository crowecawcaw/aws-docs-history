

# Adding and removing member clusters

In a database cluster group for Aurora, each add or remove request names one member cluster. A cluster joins as it is: the group copies no data, and the cluster's endpoints don't change. When it leaves, it keeps its data and storage. At preview, a cluster joins and leaves only when it has no DB instances. On Aurora MySQL version 8.4.900, a cluster outside a group can't have DB instances at all. To move data onto or off a member cluster, you move collocations, as described in [Moving data between member clusters](databaseclustergroups-data-movement.md) and [Rebalancing member clusters](databaseclustergroups-rebalancing.md).

## Adding a member cluster
<a name="databaseclustergroups-adding-members"></a>

You add an existing cluster or a new cluster with `AddDBClusterToDBClusterGroup`. At preview, a cluster joins only when it has no DB instances, so the add restarts nothing, replaces nothing, and drops no connections. Delete the cluster's DB instances before you add it, and create them again after it joins. On Aurora MySQL version 8.4.900, a DB cluster outside a group can't have DB instances at all.

**Note**  
Create the writer and readers after the cluster joins.  
**Aurora MySQL:** To bring a cluster that runs an earlier Aurora MySQL 8.4 version into the group, restore a snapshot of it onto version 8.4.900 and add the restored cluster, or create a new cluster on version 8.4.900 and load your data into it. A restore onto 8.4.900 from an earlier major version, such as Aurora MySQL version 3, isn't supported.  
**Aurora PostgreSQL:** Version 19.0 is the first version of major version 19, so no earlier minor version exists to restore a snapshot from. Create a new DB cluster on version 19.0 and load your data into it.

Adding a member cluster is how you add capacity to the group. You size each member cluster with the same Aurora tools as a standalone cluster, and its instance classes, instance count, and readers stay under your control. AWS manages the routing layer and scales it automatically. Routed statements go to the writer instance of each member cluster, so readers that you add serve direct connections. A new member cluster holds no data that the routing layer uses until you map data to it or move data onto it. To spread load across member clusters, see [Rebalancing member clusters](databaseclustergroups-rebalancing.md).

### Before you add a member cluster
<a name="databaseclustergroups-gs-before-you-add-a-member-cluster"></a>

Before you add a cluster, check the following:
+ **Location and engine.** The cluster is in the group's account and AWS Region, on the group's engine, at or above the group's minimum engine version, and not part of an Aurora global database. A cluster belongs to at most one group. The minimum is Aurora MySQL version 8.4.900 or Aurora PostgreSQL version 19.0. If the cluster's engine version is earlier than that minimum, the add request fails with an `InvalidParameterValue` error. At preview, neither engine has an upgrade path to its minimum version, as [Adding clusters that you already run](databaseclustergroups-gs-add-members.md#databaseclustergroups-gs-add-existing) describes. For the number of member clusters that a group can have, see [Quotas for database cluster groups for Aurora](databaseclustergroups-limitations.md#databaseclustergroups-limitations-quotas).
+ **Network and encryption.** Joining doesn't change the cluster's network settings or its KMS key. The group has no KMS key of its own.

  Every member cluster is in one zone group of the AWS Region, and adding a cluster from another zone group fails. A member cluster's Availability Zones also set where the routing layer runs, as described in [Routing layer and routing endpoint](databaseclustergroups-architecture.md#databaseclustergroups-architecture-router). A new member cluster can also change the group's restorable window, as described in [Backing up and restoring a database cluster group for Aurora](databaseclustergroups-backups.md).

  The add doesn't require the cluster to be in a particular Amazon VPC.
+ **Permissions.** Adding a cluster needs permission on both the group and the cluster. For more information, see [IAM and API permissions](databaseclustergroups-iam.md).
+ **Users.** Each router user reaches a member cluster as the member cluster user or role of the same name. Create that user or role, with the grants it needs, on every member cluster that the router user reaches. For more information, see [Router users and routing layer privileges](databaseclustergroups-router-users.md).
+ **Windows.** Its maintenance window doesn't overlap the group's backup window.
+ **Backup retention period and capacity.** The cluster's backup retention period is at least the group's. An Aurora Serverless v2 cluster has a minimum capacity above 0 Aurora capacity units (ACUs). An add of a Serverless v2 cluster with a minimum capacity of 0 ACUs fails with an `InvalidParameterValue` error. The cluster is `available` or `creating`, isn't an Aurora Limitless Database cluster, and has no data groups.
+ **Parameter groups.** The group doesn't check or align parameter groups, encodings, or collations. On every routed member session, the routing layer sets some session parameters itself, and member cluster parameter group values for those settings don't apply to routed sessions. For the parameters that it sets on each engine, and the values it uses, see [Supported system variables and session parameters](databaseclustergroups-system-variables.md). Keep other parameters that affect how a statement is interpreted the same on every member cluster yourself. Use the same encoding and collation for each database on every member cluster. A data movement job into an existing database is blocked when the encoding or locale settings differ from the source.
+ **Aurora PostgreSQL:** **Settings that the join adds.** On join, Aurora adds `apg_connection_pool`, `apg_data_mover`, and `apg_dbclustergroup` to `shared_preload_libraries` of each DB instance, merged with your list. These settings aren't in the DB parameter group. Leaving the group removes them, and the libraries unload at the next restart of each DB instance.

### Adding a cluster in place
<a name="databaseclustergroups-gs-adding-a-cluster-in-place"></a>

Add one cluster at a time, and confirm each join before you map or move data onto it.

**To add a member cluster in place**

1. On the cluster and on each member cluster (direct, through each cluster endpoint), read the settings that must match. For Aurora PostgreSQL, these are the engine version and the encoding and locale of each database. The statements follow this procedure.

------
#### [ Aurora MySQL ]

   ```sql
   SELECT @@aurora_version, @@sql_mode, @@time_zone, @@character_set_server, @@collation_server,
          @@lower_case_table_names, @@log_bin, @@binlog_format, @@binlog_row_image;
   ```

------
#### [ Aurora PostgreSQL ]

   ```sql
   SELECT aurora_version();
   SELECT datname, pg_encoding_to_char(encoding) AS encoding, datlocprovider, datcollate, datctype
   FROM pg_database WHERE datallowconn;
   ```

------

1. With the AWS CLI, if the cluster's maintenance window overlaps the group's `PreferredBackupWindow`, call `ModifyDBCluster` with `--preferred-maintenance-window`.

1. Delete the cluster's DB instances, and wait until `describe-db-clusters` shows no `DBClusterMembers`.

1. With the console, the AWS CLI, or the Amazon RDS API, add the cluster to the group with its upgrade wave, from 1 to 10, as shown in the first set of tabs. A cluster that you don't assign to a wave goes in the first wave.

1. After the cluster joins, create its writer.

1. With routing, at the routing endpoint, read `dbclustergroup_sys.member_cluster_mappings` until the new cluster's row appears. For Aurora PostgreSQL, first connect to `postgres_dbclustergroup`. Use that row's `member_cluster_alias`, never the cluster identifier, in every mapping, pin, and move. Until the row appears, the routing layer refuses a data mapping that names the new member cluster.

   ```sql
   SELECT member_cluster_alias, db_cluster_identifier FROM dbclustergroup_sys.member_cluster_mappings;
   ```

1. With routing, at the routing endpoint and outside a transaction, pin a session to the new alias, run one statement, and clear the pin.

------
#### [ Aurora MySQL ]

   ```sql
   SET SESSION router_cluster_pin = '{{MEMBER_CLUSTER_ALIAS}}';
   SELECT @@hostname;
   SET SESSION router_cluster_pin = DEFAULT;
   ```

------
#### [ Aurora PostgreSQL ]

   ```sql
   SET SESSION router_cluster_pin = '{{MEMBER_CLUSTER_ALIAS}}/{{DATABASE}}';
   SELECT aurora_db_instance_identifier();
   SET SESSION router_cluster_pin = DEFAULT;
   ```

------

1. At the routing endpoint, place data on the new member cluster: write data mappings for the objects that it holds, as described in [Data mappings and collocations](databaseclustergroups-data-mappings.md), or move collocations onto it, as described in [Moving data between member clusters](databaseclustergroups-data-movement.md).

------
#### [ Console ]

**To add an existing cluster to a group (console)**

1. Sign in to the AWS Management Console and open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/).

1. In the navigation pane, choose **Database cluster groups**, and then choose the group.

1. On the **Member clusters** tab, choose **Add cluster**.

1. Choose **Add clusters**. The console lists every cluster that runs the group's engine, including clusters that have DB instances. Select only clusters that have no DB instances, because a cluster that has them fails to join.

   **Aurora PostgreSQL:** The console creates a cluster with a DB instance. Delete the cluster's DB instances before you add it, and create them again after it joins.

1. Select the clusters to add, and then choose **Add selected clusters**.

1. Choose **Next**, and then review the clusters.

1. Choose **Add cluster**.

To set the upgrade wave of the new member cluster in the console, see [Assigning upgrade waves](databaseclustergroups-upgrades.md#databaseclustergroups-upgrades-waves).

------
#### [ AWS CLI ]

```bash
aws rds add-db-cluster-to-db-cluster-group --region {{REGION}} \
  --db-cluster-group-identifier {{GROUP_IDENTIFIER}} --db-cluster-identifier {{CLUSTER_IDENTIFIER}} \
  --db-cluster-group-upgrade-wave {{WAVE}}
```

------
#### [ Amazon RDS API ]

Call `AddDBClusterToDBClusterGroup` with `DBClusterGroupIdentifier`, `DBClusterIdentifier`, and `DBClusterGroupUpgradeWave`.

------

The add is complete when the group reads `available` and, with routing, the cluster's alias appears in `dbclustergroup_sys.member_cluster_mappings` and a pin to the alias answers.

## Removing a member cluster
<a name="databaseclustergroups-removing-members"></a>

A member cluster can leave the group. The cluster keeps its storage, its data, and its own automated backups. Because the cluster has no DB instances when it leaves, the removal restarts nothing and drops no connections. On Aurora PostgreSQL version 19.0, you can create the cluster's DB instances again after it leaves. Group snapshots taken before the removal keep the cluster's data. The cluster's own automated backups expire according to the cluster's retention period, and deleting the group's automated backups later doesn't delete them.

**Aurora MySQL:** A removal closes each open routed session whose last routed statement went to the removed member cluster, without an error. The client sees a closed connection on its next statement, for example error 2013 on Aurora MySQL. Routed sessions whose last statement went to another member cluster stay open. Reconnect the closed sessions.

**Aurora PostgreSQL:** A removal affects open routed sessions as follows:
+ **Aurora PostgreSQL:** Outside a transaction, the routing layer retries a statement that the member cluster rejects as stale.
+ **Aurora PostgreSQL:** Inside a transaction, or when it can't retry, the statement fails with SQLSTATE `40001`, with a message that the routing mappings of the transaction changed and that you must retry the transaction. The session stays open.
+ **Aurora PostgreSQL:** A routed session that loses its member session inside a transaction gets `FATAL` SQLSTATE `57P01`, `terminating connection due to administrator command`, and closes.
+ **Aurora PostgreSQL:** A session pinned to the removed member cluster gets `FATAL` SQLSTATE `57P01`, `The pinned target is unreachable; reconnect and pin again`, and closes.

A removal makes no check on data mappings, routing rules, or data movement, and it always acts as a forced removal. It interrupts a data movement job that is running on the cluster, so confirm that no job is running before you remove it, as step 1 of the following procedure describes. The data mappings that name the cluster stay in the group, and a statement that reaches one of them fails, because no member cluster resolves for it. Prepare the cluster's data before you remove it, as the following section describes.

**Note**  
At preview, a cluster leaves only when it has no DB instances. Until you delete them, the removal fails with an `InvalidDBClusterStateFault` error. The cluster then leaves the group with its storage and backups but no DB instances. On Aurora PostgreSQL version 19.0, you can create them again after it leaves.

### Removing a cluster from a group
<a name="databaseclustergroups-leaving-group"></a>

If the cluster holds data that applications reach through the routing endpoint, handle that data first in one of the following ways:
+ **Keep the data on the cluster.** Point those applications at the cluster's own endpoints, then delete the data mappings that name its member cluster alias. The delete removes the routing entry, not the data. For more information, see [Sending traffic through the routing layer](databaseclustergroups-routing-traffic.md).
+ **Keep the data in the group.** Move the cluster's collocations to other member clusters with data movement. The move drops the source copy when it completes. For more information, see [Moving data between member clusters](databaseclustergroups-data-movement.md).

You can't delete a scaleout table's mapping rows while the scaleout table exists. If the cluster holds member tables of a scaleout table, move those collocations to other member clusters. Before you begin, take a backup, and export the data mappings, member cluster list, and scaleout definitions, as described in [Exporting the mappings before and after a change](databaseclustergroups-changing-mappings.md#databaseclustergroups-export-mappings). Without routing, go straight to step 5 and finish the procedure. If no data mapping names the cluster, complete step 1, then go to step 5 and finish the procedure.

<a name="databaseclustergroups-gs-removing-a-member-cluster"></a>

**To remove a member cluster**

1. With routing, at the routing endpoint, check that no job in `dbclustergroup_data_movement.move_info` reads `Running`. For Aurora PostgreSQL, also check that every data movement job that names the cluster's alias in `source_member_cluster_alias` or `target_member_cluster_alias` has `cleanup_status` `Complete`.

1. At the routing endpoint, list the rows that name the cluster's alias, by `router_collocation_group`. For Aurora PostgreSQL, first connect to `postgres_dbclustergroup`.

   ```sql
   SELECT * FROM dbclustergroup_sys.data_mappings WHERE member_cluster_alias = '{{MEMBER_CLUSTER_ALIAS}}';
   ```

1. At the routing endpoint, move each collocation that stays in the group to a remaining member cluster with capacity for it, one job at a time, scaleout collocations included. A statement that reaches two collocations stops working when they're on different member clusters.

------
#### [ Aurora MySQL ]

   ```sql
   ALTER DBCLUSTERGROUP MOVE COLLOCATION `{{COLLOCATION_GROUP}}` FROM `{{MEMBER_CLUSTER_ALIAS}}` TO `{{TARGET_ALIAS}}`;
   ```

------
#### [ Aurora PostgreSQL ]

   ```sql
   ALTER DBCLUSTERGROUP MOVE COLLOCATION {{COLLOCATION_GROUP}} FROM "{{MEMBER_CLUSTER_ALIAS}}" TO "{{TARGET_ALIAS}}";
   ```

------

1. At the routing endpoint, read the data mappings again, and delete each remaining row that names the alias, one at a time, with an exact single-row `WHERE`. The statements follow this procedure.

------
#### [ Aurora MySQL ]

   ```sql
   DELETE FROM dbclustergroup_sys.data_mappings WHERE router_db_name = '{{ROUTER_DB}}';
   ```

------
#### [ Aurora PostgreSQL ]

   ```sql
   -- A database-level row
   DELETE FROM dbclustergroup_sys.data_mappings WHERE (router_db_name, router_schema_name) = ('{{ROUTER_DB}}', '');
   -- A schema-level row
   DELETE FROM dbclustergroup_sys.data_mappings WHERE (router_db_name, router_schema_name) = ('{{ROUTER_DB}}', '{{ROUTER_SCHEMA}}');
   -- A table-level row
   DELETE FROM dbclustergroup_sys.data_mappings WHERE (router_db_name, router_schema_name, router_table_name) = ('{{ROUTER_DB}}', '{{ROUTER_SCHEMA}}', '{{ROUTER_TABLE}}');
   ```

------

1. Delete every DB instance of the cluster (`aws rds delete-db-instance`), and wait until `describe-db-clusters` shows no `DBClusterMembers`. A cluster leaves the group only when it has no DB instances.

1. With the console, the AWS CLI, or the Amazon RDS API, remove the cluster from the group, as shown in the first set of tabs after this procedure.

1. **Aurora PostgreSQL:** As needed, after the cluster leaves the group, create its DB instances again, and then point the applications that use its data at the cluster's own endpoints.

------
#### [ Console ]

**To remove a member cluster (console)**

1. With routing, at the routing endpoint, complete steps 1 through 4 of the preceding procedure: check that no data movement is in progress, move the collocations that stay in the group, and delete the data mappings that name the cluster's alias.

1. Sign in to the AWS Management Console and open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/).

1. Delete every DB instance of the cluster. On the **Databases** page, select each instance, choose **Actions**, and then choose **Delete**. Wait until the cluster shows no DB instances before you continue.

1. In the navigation pane, choose **Database cluster groups**, and then choose the group.

1. On the **Member clusters** tab, select the cluster.

1. Choose **Actions**, and then choose **Remove from group**.

1. Confirm the removal.

------
#### [ AWS CLI ]

```bash
aws rds remove-db-cluster-from-db-cluster-group --region {{REGION}} \
  --db-cluster-group-identifier {{GROUP_IDENTIFIER}} --db-cluster-identifier {{CLUSTER_IDENTIFIER}}
```

------
#### [ Amazon RDS API ]

Call `RemoveDBClusterFromDBClusterGroup` with `DBClusterGroupIdentifier` and `DBClusterIdentifier`. The call can return `DBClusterGroupNotFoundFault`, `DBClusterNotFoundFault`, `InvalidDBClusterGroupStateFault`, or `InvalidDBClusterStateFault`.

------

A mapping change must reach the writer of each member cluster that it affects, and a cluster has no DB instances by the time it can be removed. Delete the cluster's data mapping rows while its writer still runs, then delete its DB instances, then remove the cluster. A `DELETE` that runs after the writer is gone fails and changes nothing. On Aurora PostgreSQL, it fails with SQLSTATE `57P03`.

After the removal, keep the cluster, delete it as described in [Deleting Aurora DB clusters and DB instances](USER_DeleteCluster.md), or add it to a group again. You can't delete a cluster while it's a member of a group. At the routing endpoint, check that a routed read for each moved collocation returns the expected data. If a move is refused, see [Troubleshooting data moves and schema changes](databaseclustergroups-ts-operations.md).

## Tearing down a database cluster group for Aurora
<a name="databaseclustergroups-gs-deleting-a-db-cluster-group"></a>

Before you begin, export the data mappings and definitions, as described in [Exporting the mappings before and after a change](databaseclustergroups-changing-mappings.md#databaseclustergroups-export-mappings). Take a snapshot of each member cluster that you might need, and stop application traffic to the routing endpoint.

**To tear down a database cluster group for Aurora**

1. At the routing endpoint, drop the scaleout tables, and then the routing functions. The member tables and their data stay. For Aurora MySQL, drop the scaleout tables children before parents. For Aurora PostgreSQL, run the statements outside a transaction block, and drop a table whose routing function other tables use through `OF` after those tables.

------
#### [ Aurora MySQL ]

   ```sql
   DROP SCALEOUT TABLE {{ROUTER_DB}}.{{TABLE}};
   DROP SCALEOUT ROUTING FUNCTION {{ROUTING_FUNCTION}};
   ```

------
#### [ Aurora PostgreSQL ]

   ```sql
   DROP SCALEOUT TABLE {{TABLE}};
   DROP SCALEOUT ROUTING FUNCTION {{ROUTING_FUNCTION}};
   ```

------

   **Aurora PostgreSQL:** These statements need `dbclustergroup_metadata_admin`.

1. At the routing endpoint, delete the remaining data mapping rows with an exact match, until `dbclustergroup_sys.data_mappings` returns no rows. Always give a `DELETE` a `WHERE` clause. For Aurora MySQL, delete the rows one at a time. For Aurora PostgreSQL, connect to `postgres_dbclustergroup` first. For more information about what a `DELETE` without a `WHERE` clause removes, see [DELETE FROM dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-delete-data-mappings.md).

1. On each member cluster (direct), drop any databases that you created only for the group. Do this while the member clusters still have DB instances.

1. With the AWS CLI, delete every DB instance of each member cluster (`aws rds delete-db-instance`), and wait until `describe-db-clusters` shows no `DBClusterMembers` for each one.

1. With the AWS CLI, remove each member cluster, as described in [Removing a cluster from a group](#databaseclustergroups-leaving-group). A delete of the group is refused while the group still has a member cluster.

1. With the AWS CLI, delete the group, as described in [Deleting a database cluster group for Aurora](databaseclustergroups-group-lifecycle.md#databaseclustergroups-group-lifecycle-delete).

1. Delete the clusters that you don't need, as described in [Deleting Aurora DB clusters and DB instances](USER_DeleteCluster.md).

You can't delete a mapping row that a scaleout table uses until you drop that scaleout table. For Aurora PostgreSQL, such a `DELETE` fails with SQLSTATE `0A000` and a message that a scaleout table references the mapping.

## API reference
<a name="databaseclustergroups-member-clusters-api"></a>

For the parameters, see the [Amazon RDS API Reference](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/Welcome.html).