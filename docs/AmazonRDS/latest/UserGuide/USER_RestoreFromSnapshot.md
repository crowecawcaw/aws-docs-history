

# Restoring to a DB instance

<a name="restore_snapshot"></a>

This section shows how to restore to a DB instance. This page shows how to restore to an Amazon RDS DB instance from a DB snapshot.

Amazon RDS creates a storage volume snapshot of your DB instance, backing up the entire DB instance and not just individual databases. You can create a new DB instance by restoring from a DB snapshot. You provide the name of the DB snapshot to restore from, and then provide a name for the new DB instance that is created from the restore. You can't restore from a DB snapshot to an existing DB instance; you create a new DB instance when you restore the snapshot.

You can use the restored DB instance as soon as its status is `available`. The DB instance continues to load data in the background. This is known as *lazy loading*. If you access data that hasn't been loaded yet, the DB instance immediately downloads the requested data from Amazon S3, and then continues loading the rest of the data in the background. For more information, see [Amazon EBS snapshots](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSSnapshots.html).

To help mitigate the effects of lazy loading on tables to which you require quick access, you can perform operations that involve full-table scans, such as `SELECT *`. This allows Amazon RDS to download all of the backed-up table data from S3.

When you restore a DB instance from a DB snapshot, the volumes use lazy loading. When you restore a DB instance to a point in time, create a read replica, or convert a Single-AZ deployment to a Multi-AZ DB instance deployment, Amazon RDS instead initializes the new volumes at a rate of up to 4 TiB per hour for volumes that use gp3 or io2 Block Express storage. For more information, see [Storage volume initialization](CHAP_Storage.md#CHAP_Storage.initialization).

To monitor initialization progress on the restored DB instance, use the `StorageOperationStatus` and `StorageOperationPercentProgress` fields in the [DescribeDBInstances](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_DescribeDBInstances.html) response. During initialization, `StorageOperationStatus` is set to `Initializing`, and both fields are absent when initialization is complete. For more information, see [Viewing Amazon RDSDB instance status ](accessing-monitoring.md#Overview.DBInstance.Status).

**Important**  
Starting July 1, 2026, you can no longer restore a snapshot to magnetic storage. When you restore a snapshot of a magnetic volume, you must choose a different storage type, such as General Purpose SSD (gp3) or Provisioned IOPS SSD (io2 Block Express). For more information about Amazon RDS storage types, see [Amazon RDS DB instance storage](CHAP_Storage.md).

You can restore a DB instance and use a different storage type than the source DB snapshot. In some cases, the restore process can be slower because of the additional work required to migrate the data to the new storage type.

You can use CloudFormation to restore a DB instance from a DB instance snapshot. For more information, see [AWS::RDS::DBInstance](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-rds-dbinstance.html) in the *AWS CloudFormation User Guide*.

When you restore a DB instance, you can encrypt it or change its KMS key. For more information, see [Encryption considerations](#USER_RestoreFromSnapshot.Encryption).

You can restore a DB instance directly from an encrypted DB snapshot that another AWS account shared with you. You don't need to copy the DB snapshot first. For more information, see [Restoring from an encrypted DB snapshot shared from another AWS account](#USER_RestoreFromSnapshot.SharedEncrypted).

For information about restoring a DB instance with an RDS Extended Support version, see [Restoring a DB instance or a Multi-AZ DB cluster with Amazon RDS Extended Support](extended-support-restoring-db-instance.md).

## Restoring from a snapshot
<a name="USER_RestoreFromSnapshot.Restoring"></a>

You can restore a DB instance from a DB snapshot using the AWS Management Console, the AWS CLI, or the RDS API.

**Note**  
You can't reduce the amount of storage when you restore a DB instance. When you increase the allocated storage, it must be by at least 10 percent. If you try to increase the value by less than 10 percent, you get an error. You can't increase the allocated storage when restoring RDS for SQL Server DB instances.

### Console
<a name="USER_RestoreFromSnapshot.CON"></a>

**To restore a DB instance from a DB snapshot**

1. Sign in to the AWS Management Console and open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/).

1. In the navigation pane, choose **Snapshots**.

1. Choose the DB snapshot that you want to restore from.

1. For **Actions**, choose **Restore snapshot**.

1. On the **Restore snapshot** page, for **DB instance identifier**, enter the name for your restored DB instance.

1. Specify other settings, such as allocated storage size.

   For information about each setting, see [Settings for DB instances](USER_CreateDBInstance.Settings.md).

1. (Optional) To encrypt the restored DB instance or to use a different KMS key, choose **Enable encryption**. Then, for **AWS KMS key**, choose the KMS key.

   If you're restoring an encrypted DB snapshot that another AWS account shared with you, you must choose a KMS key. For more information, see [Restoring from an encrypted DB snapshot shared from another AWS account](#USER_RestoreFromSnapshot.SharedEncrypted).

1. Choose **Restore DB instance**. 

### AWS CLI
<a name="USER_RestoreFromSnapshot.CLI"></a>

To restore a DB instance from a DB snapshot, use the AWS CLI command [restore-db-instance-from-db-snapshot](https://docs.aws.amazon.com/cli/latest/reference/rds/restore-db-instance-from-db-snapshot.html). 

In this example, you restore from a previously created DB snapshot named `mydbsnapshot`. You restore to a new DB instance named `mynewdbinstance`. This example also sets the allocated storage size.

You can specify other settings. For information about each setting, see [Settings for DB instances](USER_CreateDBInstance.Settings.md).

**Example**  
For Linux, macOS, or Unix:  
   

```
1. aws rds restore-db-instance-from-db-snapshot \
2.     --db-instance-identifier {{mynewdbinstance}} \
3.     --db-snapshot-identifier {{mydbsnapshot}} \
4.     --allocated-storage {{100}}
```
For Windows:  
   

```
1. aws rds restore-db-instance-from-db-snapshot ^
2.     --db-instance-identifier {{mynewdbinstance}} ^
3.     --db-snapshot-identifier {{mydbsnapshot}} ^
4.     --allocated-storage {{100}}
```
This command returns output similar to the following:  

```
1. DBINSTANCE  mynewdbinstance  db.t3.small  MySQL     50       sa              creating  3  n  8.0.28  general-public-license
```

**Example**  
The following example shows restoring a snapshot while adding an additional storage volume to the newly created instance. The snapshot included additional volume `rdsdbdata2`. The restore operation adds `rdsdbdata3`, making a total of three volumes in the newly created instance. You can't delete a volume when you restore the snapshot.  

```
1. aws rds restore-db-instance-from-db-snapshot \
2.      --db-instance-identifier my-restored-instance \
3.      --db-snapshot-identifier my-asv-snapshot \
4.      --additional-storage-volumes '[{ \
5.              "VolumeName": "rdsdbdata3", \
6.              "StorageType":"gp3", \
7.              "AllocatedStorage": 5000, \
8.              "IOPS": 12000 \
9.          }]'
```

**Example**  
The following example restores a DB instance and encrypts it with the specified KMS key. If the DB snapshot is unencrypted, the restored DB instance is encrypted. If the DB snapshot is encrypted with a different KMS key, the restored DB instance uses the KMS key that you specify.  
For Linux, macOS, or Unix:  

```
1. aws rds restore-db-instance-from-db-snapshot \
2.     --db-instance-identifier {{mynewdbinstance}} \
3.     --db-snapshot-identifier {{mydbsnapshot}} \
4.     --kms-key-id {{arn:aws:kms:us-east-1:123456789012:key/1234abcd-12ab-34cd-56ef-1234567890ab}}
```
For Windows:  

```
1. aws rds restore-db-instance-from-db-snapshot ^
2.     --db-instance-identifier {{mynewdbinstance}} ^
3.     --db-snapshot-identifier {{mydbsnapshot}} ^
4.     --kms-key-id {{arn:aws:kms:us-east-1:123456789012:key/1234abcd-12ab-34cd-56ef-1234567890ab}}
```

### RDS API
<a name="USER_RestoreFromSnapshot.API"></a>

To restore a DB instance from a DB snapshot, call the Amazon RDS API function [RestoreDBInstanceFromDBSnapshot](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_RestoreDBInstanceFromDBSnapshot.html) with the following parameters: 
+ `DBInstanceIdentifier` 
+ `DBSnapshotIdentifier` 

To encrypt the restored DB instance or to use a different KMS key, also specify the `KmsKeyId` parameter.

## Considerations
<a name="USER_RestoreFromSnapshot.Considerations"></a>

For considerations when restoring to a DB instance from a DB snapshot, see the following topics.

**Topics**
+ [Encryption considerations](#USER_RestoreFromSnapshot.Encryption)
+ [Restoring from an encrypted DB snapshot shared from another AWS account](#USER_RestoreFromSnapshot.SharedEncrypted)
+ [Parameter group considerations](#USER_RestoreFromSnapshot.Parameters)
+ [Security group considerations](#USER_RestoreFromSnapshot.Security)
+ [Option group considerations](#USER_RestoreFromSnapshot.Options)
+ [Resource tagging considerations](#restore-from-snapshot.tagging)
+ [Db2 considerations](#USER_RestoreFromSnapshot.Db2)
+ [Microsoft SQL Server considerations](#USER_RestoreFromSnapshot.MSSQL)
+ [MySQL considerations](#USER_RestoreFromSnapshot.MySQL)
+ [Oracle Database considerations](#USER_RestoreFromSnapshot.Oracle)

### Encryption considerations
<a name="USER_RestoreFromSnapshot.Encryption"></a>

When you restore a DB instance from a DB snapshot, you can specify a KMS key to change the encryption of the restored DB instance. You can do the following:
+ Restore an unencrypted DB snapshot to an encrypted DB instance.
+ Restore an encrypted DB snapshot to a DB instance that's encrypted with a different KMS key.

The new KMS key can be the AWS managed key (`aws/rds`) or a customer managed key.

To do so, specify the KMS key with the `--kms-key-id` option of the [restore-db-instance-from-db-snapshot](https://docs.aws.amazon.com/cli/latest/reference/rds/restore-db-instance-from-db-snapshot.html) AWS CLI command, or the `KmsKeyId` parameter of the [RestoreDBInstanceFromDBSnapshot](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_RestoreDBInstanceFromDBSnapshot.html) API operation. You can also choose the KMS key on the Amazon RDS console. If you don't specify a KMS key, the restored DB instance uses the same encryption settings as the DB snapshot.

You can use this approach to encrypt an existing unencrypted DB instance or to change its KMS key. Take a snapshot of the DB instance, and then restore the snapshot and specify the KMS key. For other ways to change the encryption of a DB instance, see [Encrypting an unencrypted DB instance or changing its KMS key](Overview.Encryption.md#Overview.Encryption.Changing).

The following considerations apply:
+ You can change encryption when you restore to a Single-AZ or Multi-AZ DB instance deployment. You can't change encryption when you restore to a Multi-AZ DB cluster.
+ The KMS key must be in the same AWS Region as the DB snapshot. The key must be enabled, and you must have permission to use it.
+ You can't restore an encrypted DB snapshot to an unencrypted DB instance.
+ You can change encryption for MariaDB, MySQL, PostgreSQL, Oracle Database, Microsoft SQL Server, and Db2 DB instances.
+ You can also encrypt a DB instance that you restore from an unencrypted DB snapshot that another AWS account shared with you. Specify a KMS key in your AWS account when you restore. Tags from the source DB instance aren't copied to the restored DB instance.

### Restoring from an encrypted DB snapshot shared from another AWS account
<a name="USER_RestoreFromSnapshot.SharedEncrypted"></a>

You can restore a DB instance directly from an encrypted manual DB snapshot that another AWS account shared with you. You don't need to copy the DB snapshot to your account first, so the restore is faster and you have fewer snapshots to manage.

Before you begin, make sure that the following requirements are met:
+ The owner of the DB snapshot has shared it with your AWS account. For more information, see [Sharing encrypted snapshots for Amazon RDS](share-encrypted-snapshot.md).
+ The DB snapshot is encrypted with a customer managed key, and the owner of the key has given your AWS account access to it. You can't share a DB snapshot that's encrypted with the AWS managed key.
+ The key policy of the KMS key that encrypts the DB snapshot allows your AWS account to perform the following actions. The owner of the DB snapshot sets up this key policy. Your AWS account also needs the same permissions on the KMS key that you choose for the restored DB instance. If your IAM policies already allow these AWS KMS actions on your own keys, no additional setup is needed.
  + `kms:CreateGrant`
  + `kms:Decrypt`
  + `kms:DescribeKey`
  + `kms:GenerateDataKey`
  + `kms:GenerateDataKeyWithoutPlaintext`
  + `kms:ReEncryptFrom`
  + `kms:ReEncryptTo`

  For an example key policy, see [Create a customer managed key and give access to it](share-encrypted-snapshot.md#share-encrypted-snapshot.cmk).

When you restore the DB snapshot, you must specify a KMS key to encrypt the restored DB instance. You can specify one of the following:
+ A customer managed key in your AWS account.
+ The AWS managed key (`aws/rds`) in your AWS account.
+ The KMS key that encrypts the shared DB snapshot. Specify the key ARN.

On the Amazon RDS console, choose the DB snapshot from the **Shared with me** tab on the **Snapshots** page, and then follow the procedure in [Console](#USER_RestoreFromSnapshot.CON). With the AWS CLI or Amazon RDS API, specify the ARN of the shared DB snapshot and a KMS key. If you don't specify a KMS key, the request fails with an `InvalidParameterCombination` error.

We recommend that you use a KMS key in your own AWS account. If you use the KMS key that encrypts the shared DB snapshot, the restored DB instance depends on a key that another AWS account controls. If that AWS account disables or deletes the key, or removes your access to it, the restored DB instance moves to the `inaccessible-encryption-credentials` state. For more information, see [Overview of encrypting Amazon RDS resources](Overview.Encryption.md#Overview.Encryption.Overview).

**Example**  
The following example restores a DB instance from an encrypted DB snapshot that's shared from AWS account `111122223333`. The restored DB instance is encrypted with a customer managed key in your AWS account.  
For Linux, macOS, or Unix:  

```
1. aws rds restore-db-instance-from-db-snapshot \
2.     --db-instance-identifier {{mynewdbinstance}} \
3.     --db-snapshot-identifier {{arn:aws:rds:us-east-1:111122223333:snapshot:mysharedsnapshot}} \
4.     --kms-key-id {{arn:aws:kms:us-east-1:444455556666:key/1234abcd-12ab-34cd-56ef-1234567890ab}}
```
For Windows:  

```
1. aws rds restore-db-instance-from-db-snapshot ^
2.     --db-instance-identifier {{mynewdbinstance}} ^
3.     --db-snapshot-identifier {{arn:aws:rds:us-east-1:111122223333:snapshot:mysharedsnapshot}} ^
4.     --kms-key-id {{arn:aws:kms:us-east-1:444455556666:key/1234abcd-12ab-34cd-56ef-1234567890ab}}
```

The following considerations apply:
+ You can restore from a shared encrypted DB snapshot only in the same AWS Region as the DB snapshot. To restore in a different AWS Region, first copy the DB snapshot to that AWS Region. For more information, see [Copying a DB snapshot for Amazon RDS](USER_CopySnapshot.md).
+ You can restore only to a DB instance. You can't restore a Multi-AZ DB cluster from a shared encrypted snapshot, and you can't restore a DB instance from a shared encrypted Multi-AZ DB cluster snapshot.
+ If your AWS account can't access the KMS key that encrypts the DB snapshot, or the KMS key that you specify, the request fails with a `KMSKeyNotAccessibleFault` error. This error also occurs if either key is missing any of the required permissions.
+ If the DB snapshot isn't shared with your AWS account, the request fails with a `DBSnapshotNotFound` error.
+ If either KMS key is disabled or deleted, or its required permissions are removed, while the restore is in progress, the restore doesn't complete.
+ Tags from the source DB instance aren't copied to the restored DB instance.
+ If the owner deletes the shared DB snapshot while your restore is in progress, the restore still completes.

### Parameter group considerations
<a name="USER_RestoreFromSnapshot.Parameters"></a>

We recommend that you retain the DB parameter group for any DB snapshots you create, so that you can associate your restored DB instance with the correct parameter group.

The default DB parameter group is associated with the restored instance, unless you choose a different one. No custom parameter settings are available in the default parameter group.

You can specify the parameter group when you restore the DB instance.

For more information about DB parameter groups, see [Parameter groups for Amazon RDS](USER_WorkingWithParamGroups.md).

### Security group considerations
<a name="USER_RestoreFromSnapshot.Security"></a>

When you restore a DB instance, the default virtual private cloud (VPC), DB subnet group, and VPC security group are associated with the restored instance, unless you choose different ones.
+ If you're using the Amazon RDS console, you can specify a custom VPC security group to associate with the instance or create a new VPC security group.
+ If you're using the AWS CLI, you can specify a custom VPC security group to associate with the instance by including the `--vpc-security-group-ids` option in the `restore-db-instance-from-db-snapshot` command.
+ If you're using the Amazon RDS API, you can include the `VpcSecurityGroupIds.VpcSecurityGroupId.N` parameter in the `RestoreDBInstanceFromDBSnapshot` action.

As soon as the restore is complete and your new DB instance is available, you can also change the VPC settings by modifying the DB instance. For more information, see [Modifying an Amazon RDS DB instance](Overview.DBInstance.Modifying.md).

### Option group considerations
<a name="USER_RestoreFromSnapshot.Options"></a>

When you restore a DB instance, the default DB option group is associated with the restored DB instance in most cases.

The exception is when the source DB instance is associated with an option group that contains a persistent or permanent option. For example, if the source DB instance uses Oracle Transparent Data Encryption (TDE), the restored DB instance must use an option group that has the TDE option.

If you restore a DB instance into a different VPC, you must do one of the following to assign a DB option group:
+ Assign the default option group for that VPC group to the instance.
+ Assign another option group that is linked to that VPC.
+ Create a new option group and assign it to the DB instance. With persistent or permanent options, such as Oracle TDE, you must create a new option group that includes the persistent or permanent option.

For more information about DB option groups, see [Working with option groups](USER_WorkingWithOptionGroups.md).

### Resource tagging considerations
<a name="restore-from-snapshot.tagging"></a>

When you restore a DB instance from a DB snapshot, RDS checks whether you specify new tags. If yes, the new tags are added to the restored DB instance. If there are no new tags, RDS adds the tags from the source DB instance at the time of snapshot creation to the restored DB instance.

For more information, see [Copying tags to DB snapshots](USER_Tagging.md#USER_Tagging.CopyTags).

### Db2 considerations
<a name="USER_RestoreFromSnapshot.Db2"></a>



With the BYOL model, your Amazon RDS for Db2 DB instances must be associated with a custom parameter group that contains your IBM Site ID and your IBM Customer ID. Otherwise, attempts to restore a DB instance from a snapshot will fail. Your Amazon RDS for Db2 DB instances must also be associated with an AWS License Manager self-managed license. For more information, see [Bring your own license (BYOL) for Db2](db2-licensing.md#db2-licensing-options-byol).

With the Db2 license through AWS Marketplace model, you need an active AWS Marketplace subscription for the particular IBM Db2 edition that you want to use. If you don't already have one, [subscribe to Db2 in AWS Marketplace](db2-licensing.md#db2-marketplace-subscribing-registering) for that IBM Db2 edition. For more information, see [Db2 license through AWS Marketplace](db2-licensing.md#db2-licensing-options-marketplace). 

### Microsoft SQL Server considerations
<a name="USER_RestoreFromSnapshot.MSSQL"></a>

When you restore an RDS for Microsoft SQL Server DB snapshot to a new instance, you can always restore to the same edition as your snapshot. In some cases, you can also change the edition of the DB instance. The following limitations apply when you change editions:
+ The DB snapshot must have enough storage allocated for the new edition.
+ Only the following edition changes are supported:
  + From Standard Edition to Enterprise Edition
  + From Web Edition to Standard Edition or Enterprise Edition
  + From Express Edition to Web Edition, Standard Edition, or Enterprise Edition

**Note**  
When you restore a snapshot, you can change the license model while keeping the same edition, between License Included or BYOM and Developer Edition (either direction). To restore to Developer Edition, you must have an active Developer Edition CEV for the snapshot's engine version in the same Region. To restore to BYOM, you must have a matching BYOM engine version (CEV) for the snapshot's engine version in the same Region.

If you want to change from one edition to a new edition that isn't supported by restoring a snapshot, you can try using the native backup and restore feature. SQL Server verifies whether your database is compatible with the new edition based on what SQL Server features you have enabled on the database. For more information, see [Importing and exporting SQL Server databases using native backup and restore](SQLServer.Procedural.Importing.md).

### MySQL considerations
<a name="USER_RestoreFromSnapshot.MySQL"></a>

To restore from a RDS for MySQL DB snapshot with an unsupported engine version, you might have to upgrade your DB snapshot more than once. For more information about upgrade options, see [Upgrade options for DB snapshots with unsupported engine versions for RDS for MySQL](mysql-upgrade-snapshot.upgrade-options.md).

For more information about upgrading the engine version of a RDS for MySQL DB snapshot, [Upgrading a MySQL DB snapshot engine version](mysql-upgrade-snapshot.md).

### Oracle Database considerations
<a name="USER_RestoreFromSnapshot.Oracle"></a>

When you restore an Oracle database from a DB snapshot, consider the following:
+ Before you restore a DB snapshot, you can upgrade it to a later Oracle database release. For more information, see [Upgrading an Oracle DB snapshot](USER_UpgradeDBSnapshot.Oracle.md).
+ If you restore a snapshot of a CDB instance that uses the single-tenant configuration, you can change the PDB name. You can't change the PDB names when your CDB instance uses the multi-tenant configuration. For more information, see [Backing up and restoring a CDB](Oracle.Concepts.single-tenant.snapshots.md).
+ You can't change the CDB name, which is always `RDSCDB`. This CDB name is the same for all CDB instances. 
+ You can't directly interact with the tenant databases in a DB snapshot. If you restore a snapshot of a CDB instance that uses the multi-tenant configuration, you restore all its tenant databases. You can use [describe-db-snapshot-tenant-databases](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-snapshot-tenant-databases.html) to inspect the tenant databases within a DB snapshot before restoring it.
+ If you use Oracle GoldenGate, always retain the parameter group with the `compatible` parameter. When you restore a DB instance from a DB snapshot, specify a parameter group that has a matching or greater `compatible` value.
+ You might choose to rename your database when you restore a DB snapshot. If the total size of online redo log is greater than 20GB, RDS might reset your online redo log size to its default settings of 512MB (4 x 128MB). The smaller size allows the restore operation to complete in a reasonable time. You can re-create the online redo logs later and change the size.
+ You can manage your master user password in AWS Secrets Manager. For more information, see [Overview of managing master user passwords with AWS Secrets Manager](rds-secrets-manager.md#rds-secrets-manager-overview).