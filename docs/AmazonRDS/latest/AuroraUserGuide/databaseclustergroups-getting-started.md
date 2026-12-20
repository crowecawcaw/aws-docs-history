

# Getting started with database cluster groups for Aurora

In this tutorial, you create a database cluster group for Aurora, add Aurora DB clusters to it as member clusters, and connect to each one. You can then enable routing, map a database or a table to a member cluster, and read it through the routing endpoint. On Aurora PostgreSQL, you can map a schema as well. You can start with Aurora DB clusters that you already run or with new ones.

Each step adds one capability, and you can stop after any step. After Step 2, the group coordinates upgrades in waves, backups, and monitoring across its member clusters, and you can restore them to a consistent point in time. For the terms in this tutorial, see [Architecture of a database cluster group for Aurora](databaseclustergroups-architecture.md). The commands and SQL in this tutorial are for Aurora MySQL and for Aurora PostgreSQL. Where they differ, choose the tab for your engine.

## Prerequisites
<a name="databaseclustergroups-gs-prerequisites"></a>

Before you begin, prepare the following:
+ An AWS account and the AWS CLI, set up as described in [Setting up your environment for Amazon Aurora](CHAP_SettingUp_Aurora.md). To confirm that your AWS CLI has the commands for database cluster groups for Aurora, run `aws rds describe-db-cluster-groups --region {{REGION}}`. The command returns a `DBClusterGroups` list.
+ An IAM identity that can call the operations for the group and for the DB clusters that you add. For the actions, see [IAM and API permissions](databaseclustergroups-iam.md). Adding a cluster to a group authorizes against both the group and the DB cluster, so your policy must allow both resources.
+ One or more Aurora DB clusters on a supported engine version, or permission to create them. Every cluster must be in the same AWS account and AWS Region as the group, and run the group's engine. You choose the engine when you create the group, and it can't change later. A cluster in an Aurora global database can't join a group. For supported versions and the other requirements, see [Limitations and considerations for database cluster groups for Aurora](databaseclustergroups-limitations.md). For what joining a group changes on a cluster, see [Architecture of a database cluster group for Aurora](databaseclustergroups-architecture.md).
+ A backup retention period on every DB cluster that is equal to or longer than the group's retention period. A DB cluster can't join a group if it uses Aurora PostgreSQL Limitless Database or has data groups. For the other requirements, see [Limitations and considerations for database cluster groups for Aurora](databaseclustergroups-limitations.md).
+ A maintenance window on each cluster that doesn't overlap the backup window that you set for the group.
+ A host inside the VPC with a database client for your engine. You run every SQL step from this host.
+ If you use routing, subnets in at least two Availability Zones of one VPC, one subnet for each Availability Zone, each with at least two free IP addresses. Enabling routing creates two interface Amazon VPC endpoints in that Amazon VPC, which count against its Amazon VPC endpoint quota. Also prepare a security group in the same VPC that allows inbound TCP traffic on the routing endpoint port from your clients and your SQL host. The port is 3306 for Aurora MySQL and 5432 for Aurora PostgreSQL. This security group controls traffic to the routing endpoint, not traffic between the routing endpoint and your member clusters. For more information, see [Network access](databaseclustergroups-network.md).
+ If you use routing, a plan for your database users. Each user that connects through the routing endpoint needs a router user there and a member cluster user of the same name on each member cluster that it reaches. You create both users yourself, because the routing layer doesn't copy users or roles from member clusters. For more information, see [Router users and routing layer privileges](databaseclustergroups-router-users.md).
+ If you use routing, the same values for the parameters that affect how a statement is interpreted on every member cluster. Through the routing endpoint, the routing layer sets some of these parameters on each member cluster session. The parameters that it sets depend on the engine.

  Aurora MySQL: The routing layer sets `sql_mode`, `time_zone`, `autocommit`, and `transaction_isolation` on each member cluster session from the routing endpoint parameters, or from its own defaults when a parameter isn't set. It sets other session variables, such as `auto_increment_increment`, from its own defaults.

  Aurora PostgreSQL: The routing layer sets `DateStyle`, `TimeZone`, `default_transaction_isolation`, and `client_encoding` on each member cluster session, unless the client sets them. Member cluster role defaults for these settings don't apply to routed sessions.

  Other parameters take each member cluster's own value unless the client sets them in the session, and the group doesn't align them for you. Align the parameter groups, or set those parameters in the session. Aurora doesn't check DB parameter values, encoding, or collation when you add a DB cluster. For the system variables and session parameters that the routing layer holds, sets, and forwards, and the values it uses, see [Supported system variables and session parameters](databaseclustergroups-system-variables.md).

The following prerequisites apply to the engine of the group.

------
#### [ Aurora MySQL ]
+ A MySQL client on your SQL host.
+ Security group access on port 3306, the routing endpoint port in the examples.
+ Router users that sign in with a password. IAM database authentication for router users isn't available at preview; use it on direct connections to member clusters. A database user that connects through the routing endpoint can use the `mysql_native_password` or `caching_sha2_password` plugin.

------
#### [ Aurora PostgreSQL ]
+ The `psql` client on your SQL host.
+ Security group access on port 5432, the routing endpoint port in the examples.
+ Router users that sign in with a password. The routing endpoint offers SCRAM-SHA-256 authentication only. IAM database authentication isn't available for router users; use it on direct connections to member clusters.
+ For your first sign-in at the routing endpoint, the `postgres_dbclustergroup` database.

------

## Tutorial steps
<a name="databaseclustergroups-gs-steps"></a>

The tutorial has the following steps:

1. [Create a database cluster group for Aurora](databaseclustergroups-gs-create-group.md), with or without routing.

1. [Add member clusters](databaseclustergroups-gs-add-members.md): new clusters, or your existing clusters. An existing cluster joins in place if it runs a supported engine version. On Aurora MySQL, you can restore a snapshot of an earlier 8.4 version onto a supported version first.

1. [Connect and check your member clusters](databaseclustergroups-gs-connect.md), through each member cluster's own endpoint.

1. [Enable routing and add data mappings](databaseclustergroups-gs-routing.md): create a data mapping, and read your data through the routing endpoint.

1. [Cleaning up resources](databaseclustergroups-gs-clean-up.md): remove the resources that you created for the tutorial.

If you don't use routing, you can continue at [Managing a database cluster group for Aurora](databaseclustergroups-managing.md) after Step 3. After Step 5, [Next steps](databaseclustergroups-gs-clean-up.md#databaseclustergroups-getting-started-next-steps) lists the operations that you can add later.

**Topics**
+ [Prerequisites](#databaseclustergroups-gs-prerequisites)
+ [Tutorial steps](#databaseclustergroups-gs-steps)
+ [Create a database cluster group for Aurora](databaseclustergroups-gs-create-group.md)
+ [Add member clusters](databaseclustergroups-gs-add-members.md)
+ [Connect and check your member clusters](databaseclustergroups-gs-connect.md)
+ [Enable routing and add data mappings](databaseclustergroups-gs-routing.md)
+ [Cleaning up resources](databaseclustergroups-gs-clean-up.md)