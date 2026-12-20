

# Limitations and considerations for Amazon Aurora blue/green deployments

Blue/green deployments in Amazon RDS require careful consideration of factors such as replication slots, resource management, instance sizing, and potential impacts on database performance. The following sections provide guidance to help you optimize your deployment strategy to ensure minimal downtime, seamless transitions, and effective management of your database environment.

**Topics**
+ [Limitations for blue/green deployments](#blue-green-deployments-limitations)
+ [Aurora Global Database limitations for blue/green deployments](#blue-green-deployments-limitations-agd)
+ [Considerations for blue/green deployments](#blue-green-deployments-consider)

## Limitations for blue/green deployments
<a name="blue-green-deployments-limitations"></a>

The following limitations apply to blue/green deployments.

**Topics**
+ [General limitations for blue/green deployments](#blue-green-deployments-limitations-general)
+ [Aurora MySQL limitations for blue/green deployments](#blue-green-deployments-limitations-mysql)
+ [Aurora PostgreSQL limitations for blue/green deployments](#blue-green-deployments-limitations-postgres-logical)

### General limitations for blue/green deployments
<a name="blue-green-deployments-limitations-general"></a>

The following general limitations apply to blue/green deployments:
+ You can't stop and start a cluster that is part of a blue/green deployment.
+ Blue/green deployments don't support managing master user passwords with AWS Secrets Manager.
+ If you attempt to force a backtrack on the blue DB cluster, the blue/green deployment breaks and switchover is blocked. 
+ During switchover, the blue and green environments can't have zero-ETL integrations with Amazon Redshift. You must delete the integration first and switch over, then recreate the integration.
+ The Event Scheduler (`event_scheduler` parameter) must be disabled on the green environment when you create a blue/green deployment. This prevents events from being generated in the green environment and causing inconsistencies.
+ Auto Scaling policies configured on the blue DB cluster are not copied to the green environment. You must reconfigure them after switchover, regardless of whether they were initially set up on the blue or green environment.
+ You can't change an encrypted DB cluster into an unencrypted DB cluster.
+ You can't change a blue DB cluster to a higher engine version than its corresponding green DB cluster.
+ The resources in the blue environment and green environment must be in the same AWS account.
+ If you use Amazon RDS Proxy, you must register your blue cluster with the proxy before creating a blue/green deployment. If a blue/green deployment already exists for a given blue cluster, registering that blue cluster to Amazon RDS Proxy will be blocked.
+ Amazon RDS Proxy with blue/green deployments is not supported for Aurora Global Databases.
+ You can create a blue/green deployment with CloudFormation by using the [AWS::RDS::Deployment](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-rds-deployment.html) resource. You can't switch over a blue/green deployment with CloudFormation. To switch over, use the AWS Management Console, the AWS CLI, or the RDS API. After switchover, the DB cluster that your stack manages has the settings of the green environment, such as a different engine version. CloudFormation reports the stack as drifted until you update the template to match the new production DB cluster.
+ Blue/green deployments aren't supported for the following features:
  + Cross-Region read replicas
  + Aurora Serverless v1 DB clusters
  + Capacity Reservations

    You can't specify a Capacity Reservation when you create a blue/green deployment, and the DB instances in the green environment don't draw from a reservation. For more information about Capacity Reservations, see [Amazon Aurora On-Demand Capacity Reservations](capacity-reservations.md).
+ After you switch over a blue/green deployment, point-in-time recovery (PITR) history doesn't carry over to the new production DB cluster. The green DB cluster keeps its own resource ID. Its earliest restorable time starts when you created the green environment. You can't restore the new production DB cluster to any point in time before that, including any time before switchover. The blue DB cluster keeps its own PITR history and automated backups until you delete it. To restore the blue DB cluster after switchover, use its resource ID (`SourceDbClusterResourceId`), not its name. The name changes during switchover. For more information, see [Restoring a DB cluster to a specified time](aurora-pitr.md).

**Important**  
Plan for this PITR reset if you have backup retention or recovery point objective (RPO) requirements. The new production DB cluster can't reach a recovery point from before you created the green environment, and its PITR window reaches your full backup retention period only after enough time passes.  
To keep the ability to recover to a time before switchover, don't delete the blue DB cluster immediately. Keep the blue DB cluster running for at least the length of your required recovery window. A retained blue DB cluster still incurs charges for its DB instances and storage until you delete it.

### Aurora MySQL limitations for blue/green deployments
<a name="blue-green-deployments-limitations-mysql"></a>

The following limitations apply to Aurora MySQL blue/green deployments:
+ The source DB cluster can't contain any databases named `tmp`. Databases with this name will not be copied to the green environment.
+ If the blue DB cluster is an external binlog replica at the time of switchover, the switchover guardrails block the operation. You must stop external binlog replication on the blue DB cluster before you start a switchover.

  You can create a blue/green deployment even if the blue DB cluster is currently an active external binlog replica.
+ If the source DB cluster that has backtrack enabled, the green DB cluster is created without backtracking support. This is because backtracking doesn't work with binary log (binlog) replication, which is required for blue/green deployments. For more information, see [Backtracking an Aurora DB cluster](AuroraMySQL.Managing.Backtrack.md).
+ Blue/green deployments don't support the AWS JDBC Driver for MySQL. For more information, see [Known Limitations](https://github.com/awslabs/aws-mysql-jdbc?tab=readme-ov-file#known-limitations) on GitHub.

### Aurora PostgreSQL limitations for blue/green deployments
<a name="blue-green-deployments-limitations-postgres-logical"></a>

The following limitations apply to Aurora PostgreSQL blue/green deployments. 
+ [Unlogged](https://www.postgresql.org/docs/16/sql-createtable.html#SQL-CREATETABLE-UNLOGGED) tables aren't replicated to the green environment unless the `rds.logically_replicate_unlogged_tables` parameter is set to `1` on the blue DB cluster. Don't modify this parameter value after you create a blue/green deployment to avoid possible replication errors on unlogged tables.
+ The blue DB cluster can't be a self-managed logical source (publisher) or replica (subscriber).
+ If the blue DB cluster is configured as the foreign server of a foreign data wrapper (FDW) extension, you must use the cluster endpoint name instead of IP addresses. This allows the configuration to remain functional after switchover.
+ In a blue/green deployment, each database requires a logical replication slot. As the number of databases grows, resource overhead increases and can potentially lead to replication lag, especially if the DB cluster isn't sufficiently scaled. The impact depends on factors such as database workload and the number of connections. To mitigate this, consider scaling up your DB instance class or reducing the number of databases on the source cluster.
+ Blue/green deployments are supported for Babelfish for Aurora PostgreSQL only for version 15.7 and higher 15 versions, and 16.3 and higher 16 versions.
+ If you want to capture execution plans in Aurora Replicas, you must provide the blue DB cluster endpoint when calling the `apg_plan_mgmt.create_replica_plan_capture` function. This ensures that plan captures continue to work after switchover. For more information, see [Capturing Aurora PostgreSQL execution plans in Replicas](AuroraPostgreSQL.QPM.Plancapturereplicas.md).
+ The logical replication [apply process](https://www.postgresql.org/docs/current/logical-replication-architecture.html) in the green environment is single-threaded. If the blue environment generates a high volume of write traffic, the green environment might not be able to keep up. This can lead to replication lag or failure, especially for workloads that produce continuous high write throughput. Make sure to test your workloads thoroughly. For scenarios that require major version upgrades and handling high-volume write workloads, consider alternative approaches such as using [AWS Database Migration Service (AWS DMS)](https://docs.aws.amazon.com/dms/latest/userguide/data-migrations.html) or [self-managed logical replication](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.MajorVersionUpgrade.html).
+ Creating new partitions on partitioned tables isn't supported during blue/green deployments for Aurora. Creating new partitions involves data definition language (DDL) operations such as `CREATE TABLE`, which aren't replicated from the blue environment to the green environment. However, existing partitioned tables and their data will be replicated to the green environment.
+ The following limitations apply to PostgreSQL extensions:
  + The `pg_partman` extension must be disabled in the blue environment when you create a blue/green deployment. The extension performs DDL operations such as `CREATE TABLE`, which break logical replication from the blue environment to the green environment.
  + The `pg_cron` extension must remain disabled on all green databases after the blue/green deployment is created. The extension has background workers that run as superuser and bypass the read-only setting of the green environment, which might cause replication conflicts.
  + The `apg_plan_mgmt` extension must have the `apg_plan_mgmt.capture_plan_baselines` parameter set to `off` on all green databases to avoid primary key conflicts if an identical plan is captured in the blue environment. For more information, see [Overview of Aurora PostgreSQL query plan management](AuroraPostgreSQL.Optimize.overview.md).
  + The `pglogical` and `pgactive` extensions must be disabled on the blue environment when you create a blue/green deployment. After you switch over the green environment to be the new production environment, you can enable the extensions again. In addition, the blue database can’t be a logical subscriber of an external instance.
  + If you're using the `pgAudit` extension, it must remain in the shared libraries (`shared_preload_libraries`) on the custom DB parameter groups for both the blue and the green DB instances. For more information, see [Setting up the pgAudit extension](Appendix.PostgreSQL.CommonDBATasks.pgaudit.basic-setup.md).

#### Logical replication-specific limitations for blue/green deployments
<a name="blue-green-deployments-limitations-postgres"></a>

PostgreSQL has certain restrictions related to logical replication, which translate to limitations when creating blue/green deployments for Aurora PostgreSQL DB clusters.

The following table describes logical replication limitations that apply to blue/green deployments for Aurora PostgreSQL. For more information, see [Restrictions](https://www.postgresql.org/docs/current/logical-replication-restrictions.html) in the PostgreSQL logical replication documentation.


| Limitation | Explanation | 
| --- | --- | 
| Data definition language (DDL) statements, such as CREATE TABLE and CREATE SCHEMA, aren't replicated from the blue environment to the green environment. | If Aurora detects a DDL change in the blue environment, your green databases enter a state of **Replication degraded**. You must delete the blue/green deployment and all green databases, then recreate it. | 
| Data control language (DCL) statements, such as GRANT, REVOKE, and ALTER DEFAULT PRIVILEGES, aren't replicated from the blue environment to the green environment. | If Aurora detects a DCL statement in the blue environment, your green databases enter a state of **Replication degraded** and switchover is blocked, the same as for a DDL change. You must delete the blue/green deployment and all green databases, then recreate it. A warning also appears in the PostgreSQL log. No configuration or API is available to change this behavior, because it is a limitation of the blue/green deployment process. | 
| NEXTVAL operations on sequence objects aren't synchronized between the blue environment and the green environment. | During switchover, Aurora increments sequence values in the green environment to match those in the blue environment. While a high volume of sequences generally allows the switchover to proceed, an exceptionally large number—such as several hundred thousand—might cause the process to time out before completion. You can increase the switchover timeout to allow more time for synchronization. For more information, see [Switchover timeout](blue-green-deployments-switching.md#blue-green-deployments-switching-timeout). | 
| Large objects have the following behavior during blue/green deployments:<br />+  Existing large objects from the blue environment are copied to the green environment. <br />+  Large objects that are created or modified after the blue/green deployment begins aren't replicated to the green environment. <br />+  To ensure data consistency, don't create or modify large objects during the blue/green deployment process.  | If Aurora detects the creation or modification of large objects in the blue environment that are stored in the `pg_largeobject` system table, your green databases enter a state of **Replication degraded**. You must delete the blue/green deployment and all green databases, then recreate it. | 
| Materialized views aren't automatically refreshed in the green environment. | Refreshing materialized views in the blue environment doesn't refresh them in the green environment. After switchover, you can manually refresh them using the [REFRESH MATERIALIZED VIEW](https://www.postgresql.org/docs/current/sql-refreshmaterializedview.html) command, or schedule a refresh.<br />On Aurora PostgreSQL versions earlier than 13.20, 14.17, 15.12, 16.8, and 17.4, Aurora treats a materialized view refresh in the blue environment as a data definition language (DDL) change. Your green databases enter a state of **Replication degraded**, and Aurora blocks the switchover. On these versions, don't refresh materialized views in the blue environment while the blue/green deployment exists. If replication is already degraded, you must delete the blue/green deployment and all green databases, then recreate it. | 
| UPDATE and DELETE operations aren't permitted on tables that don't have a primary key. | Before you create a blue/green deployment, make sure that all tables have a primary key or use `REPLICA IDENTITY FULL`. However, only use `REPLICA IDENTITY FULL` if no primary or unique key exists, as it affects replication performance. Without a unique key, the entire row becomes the identity. As a result, replicas must scan and compare all columns to find target rows instead of using an efficient key-based lookup. `REPLICA IDENTITY FULL` also generates larger write-ahead log (WAL) records because it logs the old values of all columns in the row. For more information, see the [PostgreSQL documentation](https://www.postgresql.org/docs/current/logical-replication-restrictions.html). | 

## Aurora Global Database limitations for blue/green deployments
<a name="blue-green-deployments-limitations-agd"></a>

In addition to the above stated general and engine specific limitations, the following limitations apply for blue/green deployments for Aurora Global Database:
+ All operations must be initiated from the same Region as the writer cluster of the Global Database.
+ Performing a global switchover or a global failover will cause active blue/green deployment to become invalid. The blue-green deployment need to be deleted and recreated from the new primary region.
+ For Aurora PostgreSQL, if you have global write forwarding enabled in your production environment and create a blue/green deployment, write forwarding is disabled on the green cluster. It is enabled in the green environment only after the blue/green switchover when the green environment becomes the new production environment. After switchover, write forwarding is disabled on the `-old1` cluster. 
+ Modifying to the topology of the global database after the creation of the blue/green deployment will cause the active blue/green deployment to become invalid. The blue-green deployment would have to be deleted and recreated from the new primary region.
+ Automated snapshots are retained per the backup retention days that was originally configured in old blue environment. Automated snapshots from old blue cluster are not copied to green.
+ Global failover is supported during a blue/green switchover but a global switchover is not supported during a blue/green switchover.
+ Ensure DB cluster and DB parameter groups for the green environment exist in all secondary regions with identical names. If the parameter group in any region is unavailable, the default parameter group in the regions is used.
+ Avoid using RDS Proxy on any global database members during blue/green deployment switchover.

## Considerations for blue/green deployments
<a name="blue-green-deployments-consider"></a>

Amazon RDS tracks resources in blue/green deployments with the `DbiResourceId` and `DbClusterResourceId` of each resource. This resource ID is an AWS Region-unique, immutable identifier for the resource.

The *resource* ID is separate from the DB *cluster*** ID. Each one is listed in the database configuration in the RDS console.

The name (cluster ID) of a resource changes when you switch over a blue/green deployment, but each resource keeps the same resource ID. For example, a DB cluster identifier might have been `mycluster` in the blue environment. After switchover, the same DB cluster might be renamed to `mycluster-old1`. However, the resource ID of the DB cluster doesn't change during switchover. So, when you switch over the green resources to be the new production resources, their resource IDs don't match the blue resource IDs that were previously in production.

After you switch over a blue/green deployment, consider updating the resource IDs to those of the newly transitioned production resources for integrated features and services that you used with the production resources. Specifically, consider the following updates:
+ If you perform filtering using the RDS API and resource IDs, adjust the resource IDs used in filtering after switchover.
+ If you use CloudTrail for auditing resources, adjust the consumers of the CloudTrail to track the new resource IDs after switchover. For more information, see [Monitoring Amazon Aurora API calls in AWS CloudTrail](logging-using-cloudtrail.md).
+ If you use Database Activity Streams for resources in the blue environment, adjust your application to monitor database events for the new stream after switchover. For more information, see [Supported Regions and Aurora DB engines for database activity streams](Concepts.Aurora_Fea_Regions_DB-eng.Feature.DBActivityStreams.md).
+ If you use the Performance Insights API, adjust the resource IDs in calls to the API after switchover. For more information, see [Monitoring DB load with Amazon CloudWatch Database Insights on Amazon Aurora](USER_PerfInsights.md).

  You can monitor a database with the same name after switchover, but it doesn't contain the data from before the switchover.
+ If you use resource IDs in IAM policies, make sure you add the resource IDs of the newly transitioned resources when necessary. For more information, see [Identity and access management for Amazon Aurora](UsingWithRDS.IAM.md).
+ If you have IAM roles associated with your DB cluster, make sure to reassociate them after switchover. Attached roles aren't automatically copied to the green environment.
+ If you authenticate to your DB cluster using [IAM database authentication](UsingWithRDS.IAMDBAuth.md), make sure that the IAM policy used for database access has both the blue and the green databases listed under the `Resource` element of the policy. This is required in order to connect to the green database after switchover. For more information, see [Creating and using an IAM policy for IAM database access](UsingWithRDS.IAMDBAuth.IAMPolicy.md).
+ If you use Kerberos authentication, Amazon RDS joins the DB cluster in the green environment to the same Active Directory domain as the blue DB cluster, using the same IAM role. The DB instances in the green DB cluster join the domain through the DB cluster. For an Aurora global database, each green DB cluster joins the domain of the blue DB cluster in the same AWS Region. The directory and the IAM role must still be valid when you create the blue/green deployment. If the directory no longer exists, or the engine version that you specify for the green environment doesn't support Kerberos authentication, creation of the blue/green deployment fails.

  If you change the domain of a blue or green DB cluster after you create the blue/green deployment, Amazon RDS doesn't apply the change to the other environment. When you switch over, Amazon RDS checks that the green environment accepts the Kerberos logins that the blue environment accepts. For more information, see [Switchover guardrails](blue-green-deployments-switching.md#blue-green-deployments-switching-guardrails). For Aurora MySQL, if you turn on Kerberos authentication for the green DB cluster after you create the blue/green deployment, reboot each green reader DB instance so that it loads the `authentication_kerberos` plugin.
+ If you want to restore a manual DB cluster snapshot for a DB cluster that was part of a blue/green deployment, make sure you restore the correct DB cluster snapshot by examining the time when the snapshot was taken. For more information, see [Restoring from a DB cluster snapshot](aurora-restore-snapshot.md).
+ After you switch over, AWS Database Migration Service (AWS DMS) replication tasks can't resume because the checkpoint from the blue environment is invalid in the green environment. You must recreate the DMS task with a new checkpoint to continue replication.
+ Amazon Aurora creates the green environment by *cloning* the underlying Aurora storage volume in the blue environment. The green cluster volume only stores incremental changes made to the green environment. If you delete the DB cluster in the blue environment, the size of the underlying Aurora storage volume in the green environment grows to the full size. For more information, see [Cloning a volume for an Amazon Aurora DB cluster](Aurora.Managing.Clone.md).
+ When you add a DB instance to the DB cluster in the green environment of a blue/green deployment, the new DB instance won't replace a DB instance in the blue environment when you switch over. However, the new DB instance is retained in the DB cluster and becomes a DB instance in the new production environment.
+ When you delete a DB instance in the DB cluster in the green environment of a blue/green deployment, you can't create a new DB instance to replace it in the blue/green deployment.

  If you create a new DB instance with the same name and ARN as the deleted DB instance, it has a different `DbiResourceId`, so it isn't part of the green environment.

  The following behavior results if you delete a DB instance in the DB cluster in the green environment:
  + If the DB instance in the blue environment with the same name exists, it won't be switched over to the DB instance in the green environment. This DB instance won't be renamed by appending `-old{{n}}` to the DB instance name.
  + Any application that points to the DB instance in the blue environment continues to use the same DB instance after switchover.
+ If you use resource tags for access control or operational management, you need to understand that tag changes aren't synchronized between blue and green environments until switchover. When you create a blue/green deployment, tags from the blue environment are copied to the green environment. After creation, any tag modifications that you make to either environment aren't automatically synchronized. During switchover, blue environment tags replace all tags in the green environment. Apply all necessary tags to the blue environment before you create the blue/green deployment, or reapply required tags to the new production environment after switchover. For more information about tags, see [Tagging Amazon Aurora andAmazon RDS resources](USER_Tagging.md).
+ **Encrypting the green environment**

  You can create a green environment whose storage is encrypted with a different AWS KMS key than the blue environment. Use this to encrypt an unencrypted DB cluster or one that uses an AWS owned key, or to change the KMS key of an encrypted DB cluster. To do so, specify `TargetKmsKeyId` in [TargetResourceConfigurations](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_CreateBlueGreenDeployment.html) when you create the blue/green deployment. Set the `SourceArn` to the ARN of the source DB cluster. Aurora applies the key at the DB cluster level, so you don't specify it for individual DB instances.
  + The KMS key must exist and be enabled, and you must have permission to use it.
  + `TargetResourceConfigurations` isn't supported for Aurora Global Databases, so you can't change the encryption of the green environment for a Global Database.