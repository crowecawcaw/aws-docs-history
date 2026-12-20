

# Cleaning up resources

To avoid charges, remove the test resources that you created in this tutorial. Remove the routing data first, then the member clusters, and then the database cluster group for Aurora.

If you added clusters that you already run, remove them from the tutorial group, but don't delete the clusters. Delete a member cluster's DB instances before you remove it. If the member cluster has DB instances, the removal fails with an `InvalidDBClusterStateFault` error. A removed cluster keeps its storage and backups, but it can't serve connections until it has a DB instance again. On Aurora MySQL version 8.4.900, you can create DB instances only in a cluster that belongs to a group, so a removed cluster stays without DB instances until you add it to a group again. To take an existing cluster out of a group that you keep using, see [Removing a member cluster](databaseclustergroups-member-clusters.md#databaseclustergroups-removing-members).

## Removing the tutorial resources
<a name="databaseclustergroups-getting-started-clean-up"></a>

If you enabled routing, first remove the routing data. Delete the tutorial row by name, because a `DELETE` on `data_mappings` with no `WHERE` clause removes data mappings from across the group.

**To remove the routing data**

1. 

------
#### [ Aurora MySQL ]

   At the routing endpoint, as the administrative router user, delete the database-level mapping row. An empty `router_table_name` selects only the database-level row.

   ```sql
   DELETE FROM dbclustergroup_sys.data_mappings WHERE (router_db_name, router_table_name) = ('tenant_0001', '');
   ```

------
#### [ Aurora PostgreSQL ]

   At the routing endpoint, as the administrative router user, delete the schema-level mapping row.

   ```sql
   DELETE FROM dbclustergroup_sys.data_mappings
   WHERE (router_db_name, router_schema_name) = ('app_db', 'tenant_0001');
   ```

------

1. 

------
#### [ Aurora MySQL ]

   At the routing endpoint, drop the router user.

   ```sql
   DROP USER 'app_user'@'%';
   ```

------
#### [ Aurora PostgreSQL ]

   At the routing endpoint, outside a transaction block, drop the router user.

   ```sql
   DROP ROLE app_user;
   ```

------

1. 

------
#### [ Aurora MySQL ]

   On each member cluster, through its own cluster endpoint, drop `app_user`.

   ```sql
   DROP USER 'app_user'@'%';
   ```

------
#### [ Aurora PostgreSQL ]

   On the first member cluster, through its own cluster endpoint, connect to `app_db` as the primary user. Drop the schema, remove the grant, and drop the role.

   ```sql
   DROP SCHEMA tenant_0001 CASCADE;
   REVOKE CONNECT ON DATABASE app_db FROM app_user;
   DROP ROLE app_user;
   ```

   On each other member cluster where you created `app_user`, drop it in the same way.

------

1. 

------
#### [ Aurora MySQL ]

   On the first member cluster, through its own cluster endpoint, drop the tutorial database.

   ```sql
   DROP DATABASE tenant_0001;
   ```

------
#### [ Aurora PostgreSQL ]

   (Optional) If you created `app_db` for the tutorial, connect to the `postgres` database on the first member cluster and drop it.

   ```sql
   DROP DATABASE app_db;
   ```

------

Then remove the member clusters and delete the group. You can't delete a cluster while it's a member of a group, so remove it from the group first.

------
#### [ Console ]

**To remove the member clusters (console)**

1. Sign in to the AWS Management Console and open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/).

1. Delete every DB instance of each member cluster. On the **Databases** page, select each instance, choose **Actions**, and then choose **Delete**. Wait until the cluster shows no DB instances before you continue.

1. In the navigation pane, choose **Database cluster groups**, and then choose the group.

1. On the **Member clusters** tab, select a member cluster.

1. Choose **Actions**, and then choose **Remove from group**.

1. Confirm that you want to remove the cluster.

1. Repeat steps 4 through 6 for each remaining member cluster, one at a time.

For the checks to run before you remove a cluster from a group that you keep, see [Removing a cluster from a group](databaseclustergroups-member-clusters.md#databaseclustergroups-leaving-group).

**To delete the group (console)**

1. In the navigation pane, choose **Database cluster groups**, and then choose the group.

1. Choose **Actions**, and then choose **Delete cluster group**.

1. Enter the group identifier to confirm the deletion, and then choose **Confirm**.

1. If you created clusters for the tutorial, delete them, as described in [Deleting Aurora DB clusters and DB instances](USER_DeleteCluster.md).

If deletion protection is on, or if you want to keep the group's automated backups, see [Deleting a database cluster group for Aurora](databaseclustergroups-group-lifecycle.md#databaseclustergroups-group-lifecycle-delete).

------
#### [ AWS CLI ]

**To remove the member clusters and delete the group (AWS CLI)**

1. Delete every DB instance of each member cluster (`aws rds delete-db-instance`), and wait until `describe-db-clusters` shows no `DBClusterMembers`.

1. With the AWS CLI, remove each member cluster, one at a time, with `RemoveDBClusterFromDBClusterGroup` (`aws rds remove-db-cluster-from-db-cluster-group`).

   ```bash
   aws rds remove-db-cluster-from-db-cluster-group --region {{REGION}} \
       --db-cluster-group-identifier {{GROUP_IDENTIFIER}} --db-cluster-identifier {{CLUSTER_IDENTIFIER}}
   ```

1. With the AWS CLI, delete the group with `DeleteDBClusterGroup` (`aws rds delete-db-cluster-group`).

   ```bash
   aws rds delete-db-cluster-group --region {{REGION}} --db-cluster-group-identifier {{GROUP_IDENTIFIER}}
   ```

1. If you created clusters for the tutorial, delete them, as described in [Deleting Aurora DB clusters and DB instances](USER_DeleteCluster.md).

------
#### [ Amazon RDS API ]

Call `DeleteDBInstance` for each DB instance of each member cluster, and wait until `DescribeDBClusters` shows no `DBClusterMembers` for that cluster. Then call `RemoveDBClusterFromDBClusterGroup` with `DBClusterGroupIdentifier` and `DBClusterIdentifier` for each member cluster, one at a time. After every member cluster is removed, call `DeleteDBClusterGroup` with `DBClusterGroupIdentifier`. To delete clusters that you created for the tutorial, call `DeleteDBCluster`.

------

A removal doesn't check or delete the data mappings that name the cluster, so delete them first, as in the routing data procedure. A mapping change must reach the writer of each member cluster that it affects. If a member cluster has no available writer, for example because it's stopped, a `DELETE` of its data mappings fails and changes nothing. In that case, remove the member cluster first, and then delete its mappings.

Aurora MySQL: The `DELETE` fails with error `3168`.

Aurora PostgreSQL: The `DELETE` fails with SQLSTATE `57P03`.

A removed member cluster keeps its storage and backups, but it can't serve connections until it has a DB instance again.

Aurora MySQL: On version 8.4.900, you can create DB instances only in a cluster that belongs to a group, so the removed cluster stays without DB instances until you add it to a group again.

For the full steps and checks, see [Adding and removing member clusters](databaseclustergroups-member-clusters.md) and [Creating, modifying, and deleting a database cluster group for Aurora](databaseclustergroups-group-lifecycle.md).

For the parameters of each call, see the [Amazon RDS API Reference](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/Welcome.html).

## Next steps
<a name="databaseclustergroups-getting-started-next-steps"></a>

Each of the following is a separate choice that you can make later. To run a group day to day, see [Managing a database cluster group for Aurora](databaseclustergroups-managing.md), including the following topics:
+ [Upgrading a database cluster group for Aurora in waves](databaseclustergroups-upgrades.md), to upgrade member clusters in waves.
+ [Backing up and restoring a database cluster group for Aurora](databaseclustergroups-backups.md), to back up the group and restore every member cluster to a consistent point in time.
+ [Monitoring database cluster groups for Aurora](databaseclustergroups-monitoring.md), to read member clusters side by side.

To bring the clusters that you run today into a group, see [Add member clusters](databaseclustergroups-gs-add-members.md). If your application already splits data across them, see [Describing existing data partitions with data mappings](databaseclustergroups-existing-split.md) and [Sending traffic through the routing layer](databaseclustergroups-routing-traffic.md).

### Placing and moving data when you use routing
<a name="databaseclustergroups-adopting-later"></a>

If you use routing, you choose placement and movement for one database, one table, or, on Aurora PostgreSQL, one schema at a time, when you're ready:
+ To decide where data lives and whether you need a routing key, see [Designing data placement](databaseclustergroups-choosing-routing.md).
+ To place databases, single tables, or, on Aurora PostgreSQL, schemas on specific member clusters, see [Using database-level, schema-level, and table-level mappings](databaseclustergroups-mapping-levels.md).
+ To move a collocation, with the databases, tables, or, on Aurora PostgreSQL, schemas that its data mappings name, to another member cluster with minimal downtime, use data movement. On Aurora PostgreSQL, all objects of one move must be in one database. For more information, see [Moving data between member clusters](databaseclustergroups-data-movement.md).
+ To spread one table that outgrows a member cluster across several member clusters, see [Choosing a routing key and routing function](databaseclustergroups-routing-key.md) and [Creating and loading a scaleout table](databaseclustergroups-create-scaleout-table.md).

For Aurora MySQL, before you place two databases on different member clusters, find the statements that join or write both of them. Split those statements, or keep those databases in one collocation. For Aurora PostgreSQL, before you place two schemas on different member clusters, find the statements that join or write both of them. Split those statements, or keep those schemas in one collocation.