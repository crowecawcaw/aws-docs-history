

# Creating a blue/green deployment in Amazon Aurora

RDS copies the blue environment's topology and features to a staging area. If the blue DB instance has read replicas, they are copied as replicas of the green instance. The allocated storage of all green replicas matches the green primary instance, while other storage parameters are inherited from the blue replicas.

When you create a blue/green deployment, you specify the DB cluster to copy in the deployment. The DB cluster you choose is the production DB cluster, and it becomes the DB cluster in the blue environment. RDS copies the blue environment's topology to a staging area, along with its configured features. The DB cluster is copied to the green environment, and RDS configures replication from the DB cluster in the blue environment to the DB cluster in the green environment. RDS also copies all of the DB instances in the DB cluster.

**Topics**
+ [Preparing for a blue/green deployment](#blue-green-deployments-creating-preparing)
+ [Specifying changes when creating a blue/green deployment](#blue-green-deployments-creating-changes)
+ [Creating a blue/green deployment](#blue-green-deployments-creating-create)
+ [Settings for creating blue/green deployments](#create-blue-green-settings)

## Preparing for a blue/green deployment
<a name="blue-green-deployments-creating-preparing"></a>

There are certain steps you must take before you create a blue/green deployment, depending on the engine that your Aurora DB cluster is running.

**Topics**
+ [Preparing an Aurora MySQL DB cluster for a blue/green deployment](#blue-green-deployments-creating-preparing-mysql)
+ [Preparing an Aurora PostgreSQL DB cluster for a blue/green deployment](#blue-green-deployments-creating-preparing-postgres)
+ [Preparing an Aurora Global Database DB cluster for a blue/green deployment](#blue-green-deployments-creating-preparing-agd)

### Preparing an Aurora MySQL DB cluster for a blue/green deployment
<a name="blue-green-deployments-creating-preparing-mysql"></a>

Before you create a blue/green deployment for an Aurora MySQL DB cluster, the cluster must be associated with a custom DB cluster parameter group with [binary logging](USER_LogAccess.MySQL.BinaryFormat.md) (`binlog_format`) turned on. Binary logging is required for replication from the blue environment to the green environment. While any binlog format works, we recommend `ROW` to reduce the risk of replication inconsistencies. For information about creating a custom DB cluster parameter group and setting parameters, see [DB cluster parameter groups for Amazon Aurora DB clusters](USER_WorkingWithDBClusterParamGroups.md).

**Note**  
Enabling binary logging increases the number of write disk I/O operations to the DB cluster. You can monitor IOPS usage with the `VolumeWriteIOPs` CloudWatch metric.

After you enable binary logging, make sure to reboot the DB cluster so that your changes take effect. Blue/green deployments *require* that the writer instance be in sync with the DB cluster parameter group, otherwise creation fails. For more information, see [Rebooting a DB instance within an Aurora cluster](aurora-reboot-db-instance.md).

In addition, we recommend changing the binary log retention period to a value other than `NULL` to prevent binary log files from being purged. For more information, see [Setting and showing binary log configuration](mysql-stored-proc-configuring.md).

If you use Amazon RDS Proxy, your blue cluster must already be a target of the proxy before you create the blue/green deployment. You cannot register a blue cluster as a target to an Amazon RDS Proxy after a blue/green deployment has been created for that cluster.

### Preparing an Aurora PostgreSQL DB cluster for a blue/green deployment
<a name="blue-green-deployments-creating-preparing-postgres"></a>

Before you create a blue/green deployment for an Aurora PostgreSQL DB cluster, make sure to do the following. 
+ Associate the cluster with a custom DB cluster parameter group that has logical replication (`rds.logical_replication`) enabled. Logical replication is required for replication from the blue environment to the green environment. 

  A blue/green deployment replicates each database in the DB cluster through its own logical replication slot, subscription, and apply worker. This includes the `postgres` database and the `rdsadmin` database. Set the following parameters according to the number of databases in the DB cluster. When you create the blue/green deployment, Aurora checks these values and fails the creation if they're too low. For instructions on enabling logical replication and tuning these parameters, see [Setting up logical replication for your Aurora PostgreSQL DB cluster](AuroraPostgreSQL.Replication.Logical.Configure.md).
  + `max_replication_slots` (DB cluster parameter group) – At least the number of databases in the DB cluster plus one. The default value is 20.
  + `max_wal_senders` (DB cluster parameter group) – At least the number of databases in the DB cluster plus one. The default value is 10.
  + `max_logical_replication_workers` (DB cluster parameter group) – At least the number of databases in the DB cluster plus one. The default value is 4, so you must raise this parameter if the DB cluster has more than three user databases.
  + `max_worker_processes` (DB parameter group of the writer instance) – At least `max_logical_replication_workers` plus one. The default value is the greater of 8 and twice the number of vCPUs.
  + `max_active_replication_origins` (DB cluster parameter group, Aurora PostgreSQL version 18 and higher only) – At least the number of databases in the DB cluster plus one. The default value is 20. Each subscription in the green environment uses one replication origin.

  To count the databases in the DB cluster, including the `rdsadmin` database, run the following query:

  ```sql
  SELECT count(*) FROM pg_database WHERE datistemplate = false;
  ```

  For example, if the query returns 7 (five user databases, `postgres`, and `rdsadmin`), set `max_replication_slots`, `max_wal_senders`, and `max_logical_replication_workers` to 8 or higher, and `max_worker_processes` to 9 or higher. For Aurora PostgreSQL version 18 and higher, also set `max_active_replication_origins` to 8 or higher.

  In addition, make sure that the `synchronous_commit` parameter is set to `on`.

  After you configure the required parameters, reboot the DB cluster so that your changes take effect. Blue/green deployments *require* that the writer instance be in sync with the DB cluster parameter group, otherwise creation fails. For more information, see [Rebooting a DB instance within an Aurora cluster](aurora-reboot-db-instance.md).
+ If a database contains a large number of tables, you might need to increase `max_locks_per_transaction` in the DB parameter group for the green environment. If the value is too low, creation of the blue/green deployment can fail because of insufficient shared memory. As a starting point, set it to at least (number of tables in the largest database) / (`max_connections` \+ `max_prepared_transactions`), rounded up. Increasing this parameter also increases shared memory usage, so avoid setting it higher than necessary.
+ Confirm that your DB cluster is running a version of Aurora PostgreSQL that's compatible with Blue/Green Deployments. For a list of compatible versions, see [Blue/Green Deployments with Aurora PostgreSQL](Concepts.Aurora_Fea_Regions_DB-eng.Feature.BlueGreenDeployments.md#Concepts.Aurora_Fea_Regions_DB-eng.Feature.BlueGreenDeployments.apg).
+ Make sure that all tables in the DB cluster have a replica identity that supports `UPDATE` and `DELETE` operations. PostgreSQL logical replication requires a replica identity to perform `UPDATE` or `DELETE` operations on a table. By default, the replica identity is the table's primary key. If a table doesn't have a primary key, you can set its replica identity to a unique index on columns that are `NOT NULL` (using `REPLICA IDENTITY USING INDEX`). You can also set it to the full row (using `REPLICA IDENTITY FULL`). For more information, see `REPLICA IDENTITY` in the PostgreSQL ALTER TABLE documentation.
+ If you use Amazon RDS Proxy, your blue cluster must already be a target of the proxy before you create the blue/green deployment. You cannot add a blue cluster to an Amazon RDS Proxy after a blue/green deployment has been created for that cluster.

### Preparing an Aurora Global Database DB cluster for a blue/green deployment
<a name="blue-green-deployments-creating-preparing-agd"></a>

Before creating a blue/green deployment for your Aurora Global Database DB cluster, note the following points:
+ All operations must be initiated from the same Region as the writer cluster of the Global Database.
+ Parameter group configuration:
  + The Green environment uses either a new parameter group you specify or the same parameter group as the blue cluster (default).
  + Custom parameter groups are copied to the green environment.
  + If a specified parameter group doesn't exist in the secondary region, the default parameter group in the secondary region is used for the green environment.

## Specifying changes when creating a blue/green deployment
<a name="blue-green-deployments-creating-changes"></a>

You can make the following changes to the DB cluster in the green environment when you create the blue/green deployment.

You can make other modifications to the DB cluster and its DB instances in the green environment after it is deployed. For example, you might specify a higher engine version or a different parameter group.

For information about modifying a DB cluster, see [Modifying an Amazon Aurora DB cluster](Aurora.Modifying.md).

**Topics**
+ [Specify a higher engine version](#blue-green-deployments-engine-version)
+ [Specify a different DB parameter group](#blue-green-deployments-parameters)

### Specify a higher engine version
<a name="blue-green-deployments-engine-version"></a>

You can specify a higher engine version if you want to test a DB engine upgrade. Upon switchover, the database is upgraded to the major or minor DB engine version that you specify.

### Specify a different DB parameter group
<a name="blue-green-deployments-parameters"></a>

Specify a DB cluster parameter group that is different from the one used by the DB cluster. You can test how parameter changes affect the DB cluster in the green environment or specify a parameter group for a new major DB engine version in the case of an upgrade.

If you specify a different DB cluster parameter group, the specified parameter group is associated with the DB cluster in the green environment. If you don't specify a different DB cluster parameter group, the DB cluster in the green environment is associated with the same parameter group as the blue DB cluster.

## Creating a blue/green deployment
<a name="blue-green-deployments-creating-create"></a>

You can create a blue/green deployment using the AWS Management Console, the AWS CLI, or the RDS API.

### Console
<a name="blue-green-deployments-creating-console"></a>

**To create a blue/green deployment**

1. Sign in to the AWS Management Console and open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/).

1. In the navigation pane, choose **Databases**, and then choose the DB cluster that you want to copy to a green environment.

1. Choose **Actions**, **Create blue/green deployment**.

   The **Create blue/green deployment** page appears.   
![Create blue-green deployment.](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/images/blue-green-deployment-create-aurora.png)

1. Review the blue database identifiers. Make sure that they match the DB instances that you expect in the blue environment. If they don't, choose **Cancel**.

1. For **Blue/green deployment name**, enter a name for your blue/green deployment.

1. In the remaining sections, specify the settings for the green environment. For information about each setting, see [Settings for creating blue/green deployments](#create-blue-green-settings).

   You can make other modifications to the databases in the green environment after it is deployed.

1. Choose **Create**.

### AWS CLI
<a name="blue-green-deployments-creating-cli"></a>

To create a blue/green deployment using the AWS CLI, use the [create-blue-green-deployment](https://docs.aws.amazon.com/cli/latest/reference/rds/create-blue-green-deployment.html) command. For information about all available options, see [Settings for creating blue/green deployments](#create-blue-green-settings).

**Example**  
For Linux, macOS, or Unix:  

```
aws rds create-blue-green-deployment \
    --blue-green-deployment-name {{aurora-blue-green-deployment}} \
    --source arn:aws:rds:{{us-east-2}}:{{123456789012}}:cluster:{{auroradb}} \
    --target-engine-version {{8.0}} \
    --target-db-cluster-parameter-group-name {{mydbclusterparametergroup}}
```
For Windows:  

```
aws rds create-blue-green-deployment ^
    --blue-green-deployment-name {{aurora-blue-green-deployment}} ^
    --source arn:aws:rds:{{us-east-2}}:{{123456789012}}:cluster:{{auroradb}} ^
    --target-engine-version {{8.0}} ^
    --target-db-cluster-parameter-group-name {{mydbclusterparametergroup}}
```

To create a blue/green deployment for an Aurora Global Database, specify the global cluster ARN for `--source`. The global cluster ARN doesn't include an AWS Region. Run the command in the same AWS Region as the writer cluster of the Global Database.

**Example**  
For Linux, macOS, or Unix:  

```
aws rds create-blue-green-deployment \
    --region {{us-east-2}} \
    --blue-green-deployment-name {{aurora-global-blue-green-deployment}} \
    --source arn:aws:rds::{{123456789012}}:global-cluster:{{my-aurora-global-cluster-1}} \
    --target-engine-version {{8.0}} \
    --target-db-cluster-parameter-group-name {{mydbclusterparametergroup}}
```
For Windows:  

```
aws rds create-blue-green-deployment ^
    --region {{us-east-2}} ^
    --blue-green-deployment-name {{aurora-global-blue-green-deployment}} ^
    --source arn:aws:rds::{{123456789012}}:global-cluster:{{my-aurora-global-cluster-1}} ^
    --target-engine-version {{8.0}} ^
    --target-db-cluster-parameter-group-name {{mydbclusterparametergroup}}
```

### RDS API
<a name="blue-green-deployments-creating-api"></a>

To create a blue/green deployment by using the Amazon RDS API, use the [`CreateBlueGreenDeployment`](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_CreateBlueGreenDeployment.html) operation. For information about each option, see [Settings for creating blue/green deployments](#create-blue-green-settings).

## Settings for creating blue/green deployments
<a name="create-blue-green-settings"></a>

The following table explains the settings that you can choose when you create a blue/green deployment. For more information about the AWS CLI options, see [create-blue-green-deployment](https://docs.aws.amazon.com/cli/latest/reference/rds/create-blue-green-deployment.html). For more information about the RDS API parameters, see [CreateBlueGreenDeployment](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_CreateBlueGreenDeployment.html).


| Console setting | Setting description | CLI option and RDS API parameter | 
| --- | --- | --- | 
| **Blue/Green Deployment identifier** | A name for the blue/green deployment. | **CLI option:**<br />`--blue-green-deployment-name`<br />**API parameter:**<br /> `BlueGreenDeploymentName` | 
| Blue database identifier | The identifier of the cluster that you want to copy to the green environment. When using the CLI or API, specify the cluster Amazon Resource Name (ARN). For an Aurora Global Database, specify the global cluster ARN instead of the ARN of the primary DB cluster. For the global cluster ARN format, see [Constructing an ARN for Amazon RDS](USER_Tagging.ARN.Constructing.md). | **CLI option:**<br />`--source`<br />**API parameter:**<br />`Source` | 
|  DB cluster parameter group for green databases  | A parameter group to associate with the databases in the green environment. | **CLI option:**<br /><br />`--target-db-cluster-parameter-group-name`<br />**API parameter:**<br /><br />`TargetDBClusterParameterGroupName` | 
| **Engine version for green databases** | Upgrade the cluster in the green environment to the specified DB engine version.<br />If you choose an Aurora PostgreSQL DB cluster, review and acknowledge the logical replication limitations. For more information, see [Logical replication-specific limitations for blue/green deployments](blue-green-deployments-considerations.md#blue-green-deployments-limitations-postgres). | **CLI option:**<br />`--target-engine-version`<br />**RDS API parameter:**<br />`TargetEngineVersion` | 