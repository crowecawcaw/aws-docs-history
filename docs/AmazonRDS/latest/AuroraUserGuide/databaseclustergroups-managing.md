

# Managing a database cluster group for Aurora

A database cluster group for Aurora lets you operate its member clusters together. Upgrades and backups work with or without routing, and when routing is enabled, you also manage the routing endpoint. Each member cluster stays an Aurora DB cluster that you can access, configure, and tune on its own, as described in [Managing an Amazon Aurora DB cluster](CHAP_Aurora.md). You use the capabilities that you need, and each one works whether or not you use the others.

Each member cluster keeps its own high availability and fails over on its own. A failure in one member cluster leaves the others serving their traffic. If applications can't reach the routing endpoint, they can still connect to each member cluster through its own endpoints, as a member cluster user. For how a failover affects routed sessions, see [Routing layer and routing endpoint](databaseclustergroups-architecture.md#databaseclustergroups-architecture-router).

The following topics cover the group and its member clusters:
+ **The group.** Create a group, change its settings, enable or disable routing, and delete it. See [Creating, modifying, and deleting a database cluster group for Aurora](databaseclustergroups-group-lifecycle.md).
+ **Member clusters.** Add clusters to the group, remove them, and take a group apart. See [Adding and removing member clusters](databaseclustergroups-member-clusters.md).
+ **Existing clusters.** An existing DB cluster that runs a supported engine version (Aurora MySQL version 8.4.900 or Aurora PostgreSQL version 19.0) joins the group in place with `AddDBClusterToDBClusterGroup`, and it keeps its endpoints. At preview, it joins only when it has no DB instances, so delete its DB instances before you add it, and create them again after it joins. At preview, neither engine has an upgrade path to a supported version. On Aurora MySQL, bring a cluster that runs an earlier 8.4 version into the group by restoring a snapshot of it onto version 8.4.900 and adding the restored cluster. On Aurora PostgreSQL, create a new cluster on version 19.0 instead. See [Add member clusters](databaseclustergroups-gs-add-members.md). To take a cluster out again, see [Adding and removing member clusters](databaseclustergroups-member-clusters.md).

The following topics cover each capability of the group:
+ **Coordinated operations.** Upgrade every member cluster to a new minor version in waves. See [Upgrading a database cluster group for Aurora in waves](databaseclustergroups-upgrades.md). For the group's maintenance window and other settings, see [Creating, modifying, and deleting a database cluster group for Aurora](databaseclustergroups-group-lifecycle.md).
+ **Backup and point-in-time restore.** Back up the group and restore every member cluster to the same point in time. See [Backing up and restoring a database cluster group for Aurora](databaseclustergroups-backups.md).
+ **Routing.** Design data placement, connect applications to the routing endpoint, change data mappings and routing functions, detect heat, and roll out schema changes. See [Designing data placement](databaseclustergroups-choosing-routing.md), [Connecting to the routing endpoint](databaseclustergroups-connecting.md), and [Managing data placement](databaseclustergroups-placement.md).
+ **Data movement.** Move collocations between member clusters, and rebalance member clusters. A move has minimal downtime. See [Moving data between member clusters](databaseclustergroups-data-movement.md) and [Rebalancing member clusters](databaseclustergroups-rebalancing.md).

For metrics, logs, events, and auditing across the member clusters, see [Monitoring database cluster groups for Aurora](databaseclustergroups-monitoring.md).

For users and grants, encryption, IAM permissions, and network access, see [Security in database cluster groups for Aurora](databaseclustergroups-security.md).

Each procedure step names where it runs:
+ **Routing endpoint:** a database session through the routing layer.
+ **Member cluster (direct):** a database session on a member cluster's own endpoint.
+ **AWS CLI or console:** an Amazon RDS operation. Pass `--region` on each AWS CLI command. For Aurora PostgreSQL, run these operations in the Amazon RDS preview environment, which has its own console and API endpoint. For more information, see [Working with the database preview environment](working-with-the-apg-database-preview-environment.md).

Each API operation has an AWS CLI command with the same name. For example, `ModifyDBClusterGroup` is `aws rds modify-db-cluster-group`. The following table maps each task to its API operation or interface and its topic.


| Task | API operation or interface | Topic | 
| --- | --- | --- | 
| Create, view, change, tag, or delete a group | CreateDBClusterGroup, DescribeDBClusterGroups, ModifyDBClusterGroup, DeleteDBClusterGroup, AddTagsToResource, RemoveTagsFromResource | [Creating, modifying, and deleting a database cluster group for Aurora](databaseclustergroups-group-lifecycle.md) | 
| Enable or disable routing, or change the routing endpoint | CreateDBClusterGroup, ModifyDBClusterGroup | [Enabling or disabling routing and changing the routing endpoint](databaseclustergroups-group-lifecycle.md#databaseclustergroups-router) | 
| Add or remove member clusters | AddDBClusterToDBClusterGroup, RemoveDBClusterFromDBClusterGroup | [Adding and removing member clusters](databaseclustergroups-member-clusters.md) | 
| Bring existing clusters into a group | AddDBClusterToDBClusterGroup | [Add member clusters](databaseclustergroups-gs-add-members.md), [Adding and removing member clusters](databaseclustergroups-member-clusters.md) | 
| Upgrade the group in waves | ModifyDBClusterGroup, ModifyDBCluster | [Upgrading a database cluster group for Aurora in waves](databaseclustergroups-upgrades.md) | 
| Back up and restore | CreateDBClusterGroupSnapshot, DescribeDBClusterGroupAutomatedBackupMembers, RestoreDBClusterGroupFromSnapshot, RestoreDBClusterGroupToPointInTime | [Backing up and restoring a database cluster group for Aurora](databaseclustergroups-backups.md) | 
| Change data mappings or routing functions, roll out schema changes, or detect heat | SQL at the routing endpoint and on member clusters | [Managing data placement](databaseclustergroups-placement.md) | 
| Move collocations or rebalance member clusters | SQL at the routing endpoint | [Moving data between member clusters](databaseclustergroups-data-movement.md), [Rebalancing member clusters](databaseclustergroups-rebalancing.md) | 
| Manage users, encryption, permissions, and network access | SQL at the routing endpoint and on member clusters, IAM, ModifyDBClusterGroup | [Security in database cluster groups for Aurora](databaseclustergroups-security.md) | 

**Topics**
+ [Creating, modifying, and deleting a database cluster group for Aurora](databaseclustergroups-group-lifecycle.md)
+ [Adding and removing member clusters](databaseclustergroups-member-clusters.md)
+ [Upgrading a database cluster group for Aurora in waves](databaseclustergroups-upgrades.md)
+ [Backing up and restoring a database cluster group for Aurora](databaseclustergroups-backups.md)