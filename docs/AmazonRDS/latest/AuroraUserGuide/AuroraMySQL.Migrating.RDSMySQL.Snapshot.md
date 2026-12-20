

# Migrating an RDS for MySQL snapshot to Aurora

You can migrate a manual or automated DB snapshot of an RDS for MySQL DB instance to create an Aurora MySQL DB cluster with the same data. The snapshot must come from a DB instance that runs a MySQL version that's compatible with Aurora MySQL. The Aurora MySQL version that you migrate to must be compatible with the same or a higher MySQL version than your RDS for MySQL DB instance. To see the MySQL version that each Aurora MySQL version is compatible with, run the following command:

```
aws rds describe-db-engine-versions --engine aurora-mysql \
    --query "DBEngineVersions[].[EngineVersion,DBEngineVersionDescription]" --output text
```

If no Aurora MySQL version supports the MySQL version of your DB instance yet, use a logical migration (see [Logical migration to Aurora MySQL by using MySQL Shell](AuroraMySQL.Migrating.Logical.md)). Stop writes on the source before you take the snapshot. To keep the source open for writes until you cut over, create an Aurora read replica instead. For more information, see [Migrating data from an RDS for MySQL DB instance to an Amazon Aurora MySQL DB cluster by using an Aurora read replica](AuroraMySQL.Migrating.RDSMySQL.Replica.md).

**Note**  
You can't migrate to Aurora MySQL version 3.05 and higher from some older MySQL 8.0 versions, including 8.0.11, 8.0.13, and 8.0.15. We recommend that you upgrade to RDS for MySQL version 8.0.28 before you migrate.

To migrate a DB snapshot, do the following:

1. Check how much space the migration needs, and convert tables that need extra space. See [Estimating how much space you need](#AuroraMySQL.Migrating.RDSMySQL.Space) and [Reducing the amount of space required to migrate data into Amazon Aurora MySQL](#AuroraMySQL.Migrating.RDSMySQL.PreImport).

1. Create a DB snapshot of the DB instance. See [Creating a DB snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CreateSnapshot.html).

1. If the DB snapshot isn't in the AWS Region where you want the DB cluster, copy it to that Region. Amazon RDS limits each AWS account to one snapshot copy into each AWS Region at a time. See [Copying a DB snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CopySnapshot.html).

1. Migrate the DB snapshot to a new DB cluster. See [Migrating an RDS for MySQL DB snapshot to an Aurora MySQL DB cluster](#migrate-snapshot-ams-cluster).

1. After the DB cluster is available, add the reader instances that you need.

## Estimating how much space you need
<a name="AuroraMySQL.Migrating.RDSMySQL.Space"></a>

When you migrate a snapshot of a MySQL DB instance, Aurora formats the data from the snapshot on an Amazon Elastic Block Store (Amazon EBS) volume before it migrates it. An uncompressed InnoDB table file can be up to 16 TiB. MyISAM tables and compressed tables need additional space on that volume, because Aurora converts or expands them before it stores them on the Aurora cluster volume. Make sure that no MyISAM or compressed table that you migrate is larger than 8 TiB, so that Aurora has room to rebuild it. To migrate a larger table, convert it on the DB instance first (see [Reducing the amount of space required to migrate data into Amazon Aurora MySQL](#AuroraMySQL.Migrating.RDSMySQL.PreImport)), or migrate logically (see [Logical migration to Aurora MySQL by using MySQL Shell](AuroraMySQL.Migrating.Logical.md)).

## Reducing the amount of space required to migrate data into Amazon Aurora MySQL
<a name="AuroraMySQL.Migrating.RDSMySQL.PreImport"></a>

MyISAM tables and compressed tables need extra space and time during the migration. The same checks apply to every physical migration. For more information, see [Additional prechecks for physical migration](AuroraMySQL.Migrating.Prepare.md#AuroraMySQL.Migrating.Prepare.Physical). Converting them before you migrate speeds up the migration, helps when you aren't sure how much space you need, and lets a migration that failed for lack of space succeed when you retry it.

**Important**  
An `ALTER TABLE` conversion on the production DB instance can interrupt your production database. To avoid that, do one of the following:  
Convert the tables on a new DB instance restored from a snapshot of your production database. Then migrate a snapshot of the new DB instance to your Aurora DB cluster.
Convert the tables on the production DB instance with an online schema change tool, which keeps them available for reads and writes during the conversion.


**Table types to convert before you migrate**  

| Table type | Guideline | 
| --- | --- | 
| MyISAM tables | Aurora MySQL supports InnoDB tables only, so the migration converts MyISAM tables, which needs additional space. Convert them to InnoDB before you migrate. The resulting InnoDB table is the size that Aurora MySQL needs for that table. To convert a table, run the following command:<br />`ALTER TABLE {{schema}}.{{table_name}} ENGINE=InnoDB, ALGORITHM=COPY;` | 
| Compressed tables | Aurora MySQL doesn't support compressed tables (tables created with `ROW_FORMAT=COMPRESSED`). Expand them by setting `ROW_FORMAT` to `DEFAULT`, `COMPACT`, `DYNAMIC`, or `REDUNDANT`, and set `KEY_BLOCK_SIZE=0` in the same statement, for example `ALTER TABLE {{db_name}}.{{table_name}} ROW_FORMAT=DYNAMIC KEY_BLOCK_SIZE=0`. Without `KEY_BLOCK_SIZE=0`, the statement fails with error 1478 when `innodb_strict_mode` is on (the default). For more information, see [InnoDB row formats](https://dev.mysql.com/doc/refman/8.4/en/innodb-row-format.html) in the MySQL documentation. | 

For the online schema change tools and their requirements, see [Additional prechecks for physical migration](AuroraMySQL.Migrating.Prepare.md#AuroraMySQL.Migrating.Prepare.Physical). For the ways to rebuild a table, see [Rebuilding or Repairing Tables or Indexes](https://dev.mysql.com/doc/refman/8.4/en/rebuilding-tables.html) in the *MySQL Reference Manual*.

To list these tables, run the query in [Additional prechecks for physical migration](AuroraMySQL.Migrating.Prepare.md#AuroraMySQL.Migrating.Prepare.Physical) on the DB instance. For the other checks to run before you migrate, see [Prechecks for all migrations](AuroraMySQL.Migrating.Prepare.md#AuroraMySQL.Migrating.Prepare.Checks).

## Migrating an RDS for MySQL DB snapshot to an Aurora MySQL DB cluster
<a name="migrate-snapshot-ams-cluster"></a>

You can migrate the DB snapshot by using the AWS Management Console or the AWS CLI.

### Console
<a name="AuroraMySQL.Migrating.RDSMySQL.Import.Console"></a>

When you migrate the DB snapshot by using the AWS Management Console, the console creates the DB cluster and its primary (writer) instance.

You can also choose to encrypt your new Aurora MySQL DB cluster at rest with an AWS KMS key.

**To migrate a MySQL DB snapshot by using the AWS Management Console**

1. Sign in to the AWS Management Console and open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/).

1. Start the migration from either the MySQL DB instance or the snapshot:

   To start the migration from the DB instance:

   1. In the navigation pane, choose **Databases**, and then choose the MySQL DB instance.

   1. For **Actions**, choose **Migrate latest snapshot**.

   To start the migration from the snapshot:

   1. Choose **Snapshots**.

   1. On the **Snapshots** page, choose the snapshot that you want to migrate into an Aurora MySQL DB cluster.

   1. Choose **Snapshot Actions**, and then choose **Migrate Snapshot**.

   The **Migrate Database** page appears.

1. Set the following values on the **Migrate Database** page:
   + **Migrate to DB Engine**: Choose `aurora`.
   + **DB Engine Version**: Choose the DB engine version for the Aurora MySQL DB cluster.
   + **DB Instance Class**: Choose a DB instance class that has the required storage and capacity for your database, for example `db.r6g.large`. Aurora cluster volumes automatically grow as the amount of data in your database increases. An Aurora cluster volume can grow to 256 tebibytes (TiB), depending on the engine version. For the maximum size for each engine version, see [Amazon Aurora size limits](CHAP_Limits.md#RDS_Limits.FileSize.Aurora). Because storage grows automatically, choose a DB instance class that meets your current storage requirements. For more information, see [Overview of Amazon Aurora storage](Aurora.Overview.StorageReliability.md#Aurora.Overview.Storage).
   + **DB Instance Identifier**: Enter a name for the DB cluster that is unique for your account in the AWS Region that you chose. Aurora uses this identifier in the endpoint addresses for the instances in your DB cluster. You can include useful information in the name, such as the AWS Region and DB engine that you chose, for example **aurora-cluster1**.

     The DB instance identifier has the following constraints:
     + It must contain from 1 to 63 alphanumeric characters or hyphens.
     + Its first character must be a letter.
     + It can't end with a hyphen or contain two consecutive hyphens.
     + It must be unique for all DB instances for each AWS account, for each AWS Region.
   + **Virtual Private Cloud (VPC)**: To use an existing VPC with your Aurora MySQL DB cluster, choose its VPC identifier, for example `vpc-a464d1c1`. For information about creating a VPC, see [Tutorial: Create a VPC for use with a DB cluster (IPv4 only)](CHAP_Tutorials.WebServerDB.CreateVPC.md).

     Otherwise, to have Aurora create a VPC for you, choose **Create a new VPC**.
   + **DB subnet group**: To use an existing subnet group with your Aurora MySQL DB cluster, choose its subnet group identifier, for example `gs-subnet-group1`.

     Otherwise, to have Aurora create a subnet group for you, choose **Create a new subnet group**.
   + **Public accessibility**: Choose **No** so that only resources inside your VPC can access the instances in your DB cluster. Choose **Yes** so that resources on the public network can access the instances in your DB cluster. The default is **Yes**.
**Note**  
Your production DB cluster might not need to be in a public subnet, because only your application servers require access to your DB cluster. If your DB cluster doesn't need to be in a public subnet, set **Public accessibility** to **No**.
   + **Availability Zone**: Choose the Availability Zone to host the primary instance for your Aurora MySQL DB cluster. To have Aurora choose an Availability Zone for you, choose **No Preference**.
   + **Database Port**: Enter the default port to use for connections to instances in the Aurora MySQL DB cluster. The default is `3306`.
**Note**  
You might be behind a corporate firewall that doesn't allow access to default ports such as the MySQL default port, 3306. In this case, provide a port value that your corporate firewall allows. Remember that port value later when you connect to the Aurora MySQL DB cluster.
   + **Encryption**: To encrypt your new Aurora MySQL DB cluster at rest, choose **Enable Encryption**. If you choose **Enable Encryption**, you must choose a KMS key as the **AWS KMS key** value.

     If your DB snapshot isn't encrypted, specify an encryption key to encrypt your DB cluster at rest.

     If your DB snapshot is encrypted, specify an encryption key to encrypt your DB cluster at rest with that key. You can specify the encryption key that the DB snapshot uses or a different key. You can't create an unencrypted DB cluster from an encrypted DB snapshot.
   + **Auto Minor Version Upgrade**: This setting doesn't apply to Aurora MySQL DB clusters.

     For more information about engine updates for Aurora MySQL, see [Database engine updates for Amazon Aurora MySQL](AuroraMySQL.Updates.md).

1. Choose **Migrate** to migrate your DB snapshot. 

1. In the navigation pane, choose **Databases**, and then choose the new DB cluster to view its details and monitor the progress of the migration. On the details page, you can find the cluster endpoint used to connect to the primary instance of the DB cluster. For more information about connecting to an Aurora MySQL DB cluster, see [Connecting to an Amazon Aurora DB cluster](Aurora.Connecting.md). 

### AWS CLI
<a name="USER_ImportAuroraCluster.CLI"></a>

You can create an Aurora DB cluster from a DB snapshot of an RDS for MySQL DB instance by using the [`restore-db-cluster-from-snapshot`](https://docs.aws.amazon.com/cli/latest/reference/rds/restore-db-cluster-from-snapshot.html) command with the following parameters:
+ `--db-cluster-identifier` – The name of the DB cluster to create.
+ `--engine aurora-mysql` – The engine for an Aurora MySQL DB cluster.
+ `--engine-version` – The Aurora MySQL version. Choose a version that's compatible with the same or a later MySQL version than the source DB instance. If you leave this out, Aurora uses the default version for the AWS Region, which can be older than the source, and the restore fails.
+ `--kms-key-id` – The AWS KMS key to optionally encrypt the DB cluster with, depending on whether your DB snapshot is encrypted.
  + If your DB snapshot isn't encrypted, specify an encryption key to encrypt your DB cluster at rest. Otherwise, your DB cluster isn't encrypted.
  + If your DB snapshot is encrypted, specify an encryption key to encrypt your DB cluster at rest with that key. Otherwise, Aurora encrypts your DB cluster at rest with the encryption key for the DB snapshot.
**Note**  
You can't create an unencrypted DB cluster from an encrypted DB snapshot.
+ `--snapshot-identifier` – The Amazon Resource Name (ARN) of the DB snapshot to migrate. For more information about Amazon RDS ARNs, see [Amazon Relational Database Service (Amazon RDS)](https://docs.aws.amazon.com/general/latest/gr/aws-arns-and-namespaces.html#arn-syntax-rds).

The `restore-db-cluster-from-snapshot` command creates the DB cluster but not its primary (writer) instance. After the DB cluster is available, create the primary instance with the [`create-db-instance`](https://docs.aws.amazon.com/cli/latest/reference/rds/create-db-instance.html) command, and include the DB cluster name as the `--db-cluster-identifier` value. Until the primary instance exists, the DB cluster endpoints stay in the `creating` status.

In this example, you create an Aurora MySQL DB cluster named {{mydbcluster}} from a DB snapshot with an ARN set to {{mydbsnapshotARN}}.

For Linux, macOS, or Unix:

```
aws rds restore-db-cluster-from-snapshot \
--db-cluster-identifier {{mydbcluster}} \
--snapshot-identifier {{mydbsnapshotARN}} \
--engine aurora-mysql --engine-version {{8.0.mysql_aurora.3.14.0}}
```

For Windows:

```
aws rds restore-db-cluster-from-snapshot ^
--db-cluster-identifier {{mydbcluster}} ^
--snapshot-identifier {{mydbsnapshotARN}} ^
--engine aurora-mysql --engine-version {{8.0.mysql_aurora.3.14.0}}
```