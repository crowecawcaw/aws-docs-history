

# Physical migration from MySQL by using Percona XtraBackup and Amazon S3

A physical migration restores a copy of the source's data files, instead of loading an export of the data, and keeps the source's major version. Back up the source with Percona XtraBackup, upload the backup to an Amazon S3 bucket, and restore a new DB cluster from it. Before you start, run the checks in [Preparing to migrate to Aurora MySQL](AuroraMySQL.Migrating.Prepare.md).

The following diagram shows the steps. Percona XtraBackup streams the backup in split parts, and you upload all the parts under one Amazon S3 prefix. Aurora reads the parts with an IAM service role and restores a new DB cluster from them. To keep the source open for writes during the migration, replicate from the source's binary logs (binlogs) after the restore. Binlog replication keeps the DB cluster current until you cut over. For more information, see [Replicating and cutting over to Aurora MySQL](AuroraMySQL.Migrating.Replicate.md).

![Back up the source MySQL database, upload to an Amazon S3 bucket, restore an Aurora MySQL DB cluster, optionally replicate.](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/images/aurora-mysql-s3-physical-migration.png)


**Contents**
+ [Considerations for physical migrations](#AuroraMySQL.Migrating.ExtMySQL.S3.Limits)
+ [Before you begin](#AuroraMySQL.Migrating.ExtMySQL.S3.Prereqs)
  + [Installing Percona XtraBackup](#AuroraMySQL.Migrating.ExtMySQL.S3.Prereqs.XtraBackup)
  + [Required permissions](#AuroraMySQL.Migrating.ExtMySQL.S3.Prereqs.Permitting)
  + [Creating the IAM service role](#AuroraMySQL.Migrating.ExtMySQL.S3.Prereqs.CreateRole)
+ [Backing up files to be restored as an Amazon Aurora MySQL DB cluster](#AuroraMySQL.Migrating.ExtMySQL.S3.Backup)
  + [Creating a full backup with Percona XtraBackup](#AuroraMySQL.Migrating.ExtMySQL.S3.Backup.Full)
  + [Using incremental backups with Percona XtraBackup](#AuroraMySQL.Migrating.ExtMySQL.S3.Backup.Incr)
  + [Backup considerations](#AuroraMySQL.Migrating.ExtMySQL.S3.Backup.Considerations)
+ [Restoring an Amazon Aurora MySQL DB cluster from an Amazon S3 bucket](#AuroraMySQL.Migrating.ExtMySQL.S3.Restore)

## Considerations for physical migrations
<a name="AuroraMySQL.Migrating.ExtMySQL.S3.Limits"></a>

A restore from Amazon S3 must meet the requirements in the following table.


| Area | Requirement | 
| --- | --- | 
| Target | A new DB cluster in the same AWS Region as the bucket. You can't restore into an existing DB cluster. The DB cluster can use provisioned or Aurora serverless DB instances. | 
| Source version | MySQL Community Edition 5.7, 8.0, or 8.4, with the same major version as the DB cluster and a minor version no higher than its MySQL-compatible version. MySQL 5.5 and 5.6 aren't supported. For MySQL 5.5 or 5.6, upgrade the source, or a replica of it, to MySQL 5.7 or later, and then back up the upgraded server. Alternatively, migrate with AWS DMS (see [Using a MySQL-compatible database as a source for AWS DMS](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.MySQL.html) in the AWS Database Migration Service User Guide). To replicate from the original source to an upgraded server, see [Replication Compatibility Between MySQL Versions](https://dev.mysql.com/doc/refman/8.4/en/replication-compatibility.html) in the MySQL Reference Manual. Aurora MySQL version 3.05 and higher can't restore a backup of MySQL 8.0.11, 8.0.13, or 8.0.15. If the source runs one of these versions, upgrade it to MySQL 8.0.28, and then take the backup. A MySQL 5.7 backup restores to Aurora MySQL version 2, which reached the end of standard support (see [Preparing for Amazon Aurora MySQL-Compatible Edition version 2 end of standard support](Aurora.MySQL57.EOL.md)). | 
| Finding the MySQL-compatible version | The Aurora MySQL version number isn't the MySQL version that Aurora compares the backup with, even when the two look alike. For example, in the engine version 8.0.mysql\_aurora.3.14.0, 3.14.0 is the Aurora MySQL version. To find the MySQL-compatible version, run SELECT VERSION(); on a DB cluster that runs the version you plan to use, and compare it with SELECT VERSION(); on the source. See [Checking Aurora MySQL version numbers](AuroraMySQL.Updates.Versions.md). | 
| Source layout | The default 16 KiB innodb\_page\_size, a single system tablespace file named with the default innodb\_data\_file\_path=ibdata1:12M:autoextend, the default innodb\_log\_files\_in\_group value of 2, and no tables outside the data directory. To check these settings, run SELECT @@innodb\_page\_size, @@innodb\_data\_file\_path, @@innodb\_log\_files\_in\_group; on the source. To list tablespace files outside the data directory, use the following query. | 
| Backup | Full or incremental Percona XtraBackup backups only, not partial backups (--tables, --databases, and related options), DB cluster snapshot exports, or encrypted backups. You can encrypt the restored DB cluster. | 
| Compression | Uncompressed, or compressed with the XtraBackup --compress=zstd option (recommended) or --compress=lz4. Test-restore a backup made the same way first. XtraBackup 2.4, which MySQL 5.7 needs, doesn't offer these, so back up a MySQL 5.7 source without --compress. | 
| Size | Up to 64 TiB uncompressed. For a compressed backup, up to 64 TiB minus the compressed size. Each Amazon S3 object can be up to 5 TB, so stream a larger backup into split parts (see [Creating a full backup with Percona XtraBackup](#AuroraMySQL.Migrating.ExtMySQL.S3.Backup.Full)). A backup can have at most 1 million objects. | 
| Not migrated | Plugins, components, and tables that you created in the mysql schema. Time zone data comes from the DB cluster (see [Local time zone for Amazon Aurora DB clusters](Concepts.RegionsAndAvailabilityZones.md#Aurora.Overview.LocalTimeZone)). The restore drops unsupported privileges and dynamic privileges. On Aurora MySQL version 2, the restore doesn't migrate stored procedures and functions, so re-create them after the restore. For definers and privileges, run the checks in [Definers and privileges](AuroraMySQL.Migrating.Prepare.md#AuroraMySQL.Migrating.Prepare.Definers) before the backup. | 

To list tablespace files outside the data directory, run the following query on MySQL 8.0 and later. It lists only file-per-table and general tablespaces, so the system tablespace and undo tablespaces don't appear.

```sql
SELECT d.path FROM information_schema.innodb_datafiles d
  JOIN information_schema.innodb_tablespaces s ON s.space = d.space
 WHERE s.space_type IN ('Single','General')
   AND d.path NOT LIKE './%'
   AND d.path LIKE '%/%'
   AND d.path NOT LIKE CONCAT(@@datadir, '%');
```

On MySQL 5.7, run the same query on `information_schema.innodb_sys_datafiles` and `information_schema.innodb_sys_tablespaces`.

If the source can't meet these requirements, for example because it uses a different page size or data file setting, migrate logically instead (see [Logical migration to Aurora MySQL by using MySQL Shell](AuroraMySQL.Migrating.Logical.md)).

## Before you begin
<a name="AuroraMySQL.Migrating.ExtMySQL.S3.Prereqs"></a>

### Installing Percona XtraBackup
<a name="AuroraMySQL.Migrating.ExtMySQL.S3.Prereqs.XtraBackup"></a>

Install the Percona XtraBackup release that matches the source from [Software Downloads](https://www.percona.com/downloads) on the Percona website: 2.4 for MySQL 5.7, 8.0 for MySQL 8.0, and 8.4 for MySQL 8.4. Use the latest release in that series. It must support the source's minor version. Take every backup in an incremental chain with the same release. Percona XtraBackup 2.4 reached end of life on October 1, 2023, so it gets no new builds.

You don't need to prepare the backup (`xtrabackup --prepare`); Aurora prepares it during the restore. Aurora also accepts a full backup that you prepare yourself, but you can't apply incremental backups to it.

### Required permissions
<a name="AuroraMySQL.Migrating.ExtMySQL.S3.Prereqs.Permitting"></a>

The user who runs the restore needs permission to list your Amazon S3 buckets and IAM roles and to pass the service role (`iam:PassRole`). For the console to create the role, the user also needs permission to create IAM roles. If the backup objects use SSE-KMS, the user and the service role also need access to the KMS key. See [Creating an IAM policy to access AWS KMS resources](AuroraMySQL.Integrating.Authorizing.IAM.KMSCreatePolicy.md) and [Managing access using policies](UsingWithRDS.IAM.md#security_iam_access-manage).

### Creating the IAM service role
<a name="AuroraMySQL.Migrating.ExtMySQL.S3.Prereqs.CreateRole"></a>

Aurora reads the backup with an IAM service role. The console can create it for you during the restore (**Create a new role**). To create it yourself, follow [Creating an IAM policy to access Amazon S3 resources](AuroraMySQL.Integrating.Authorizing.IAM.S3CreatePolicy.md) and [Creating an IAM role to allow Amazon Aurora to access AWS services](AuroraMySQL.Integrating.Authorizing.IAM.CreateRole.md).

## Backing up files to be restored as an Amazon Aurora MySQL DB cluster
<a name="AuroraMySQL.Migrating.ExtMySQL.S3.Backup"></a>

You can restore a full backup, or a full backup plus incremental backups. The following sections describe how to create each kind of backup and upload it to Amazon S3.

### Creating a full backup with Percona XtraBackup
<a name="AuroraMySQL.Migrating.ExtMySQL.S3.Backup.Full"></a>

Stream the backup into split parts of similar size, so that Aurora can download the parts in parallel. Choose one of the following ways to upload the parts, depending on how much local space the backup host has. The examples compress the data files with zstd and write the XtraBackup log to `backup.log`, which you check before you restore. They read the user name and password from the `[xtrabackup]` group of an option file (`--defaults-extra-file`, which must be the first option), so that the password stays out of your shell history and the process list. For more information about the option groups that XtraBackup reads, see [Configure xtrabackup](https://docs.percona.com/percona-xtrabackup/8.0/configure-xtrabackup.html) on the Percona website. Before you upload, check the naming and layout rules in [Backup considerations](#AuroraMySQL.Migrating.ExtMySQL.S3.Backup.Considerations).

**Use several threads.** By default, XtraBackup copies and compresses the data files on one thread, so the backup, not the upload, limits how fast the data reaches Amazon S3. `--parallel` sets the number of threads that copy data files, and `--compress-threads` sets the number that compress them. The examples use 16 for each. Copy threads add read I/O on the source, and compression threads use CPU, so choose values that the source's spare vCPUs and storage throughput can support. Watch CPU utilization and disk reads during a test backup, and lower the values if the workload slows down. Each copy thread copies one whole data file at a time, so one thread copies a large table on its own. To keep the backup's load off the primary, take it on a replica of the source. In the examples, replace the paths, bucket, prefix, and thread counts with your own values.

**Space for the whole backup: write the parts locally, and then upload them.** `aws s3 cp --recursive` uploads several parts at once, but the upload starts only after the backup finishes:

```
mkdir -p {{/backup/parts}}
xtrabackup --defaults-extra-file={{/path/to/backup.cnf}} --backup --parallel={{16}} \
   --compress=zstd --compress-threads={{16}} --stream=xbstream --target-dir={{/tmp/xtrabackup}} 2> backup.log \
 | split -d -a 5 --bytes=1G - {{/backup/parts}}/backup.xbstream.
aws s3 cp --recursive {{/backup/parts}}/ s3://{{amzn-s3-demo-bucket}}/{{backup1}}/
```

**Limited local space: upload each part as it's written.** This needs no local space for the backup and uploads while the backup runs, but only one part at a time. To upload several files at once without local space, you can use Mountpoint for Amazon S3, as described under *Mountpoint for Amazon S3* later in this section. Keep the single quotes so that `split`, not your shell, expands `$FILE`:

```
xtrabackup --defaults-extra-file={{/path/to/backup.cnf}} --backup --parallel={{16}} \
   --compress=zstd --compress-threads={{16}} --stream=xbstream --target-dir={{/tmp/xtrabackup}} 2> backup.log \
 | split -d -a 5 --bytes=1G \
   --filter='aws s3 cp - s3://{{amzn-s3-demo-bucket}}/{{backup1}}/$FILE' - backup.xbstream.
```

**Important**  
Set the suffix length with `-a`, as in the examples. With `-a 5`, every part name has the same width, so the parts sort correctly, and `split` can write up to 100,000 parts. If the suffix length is too short, for example `-a 2`, `split` stops after 100 parts with `output file suffixes exhausted`. XtraBackup then fails with `OS errno 32 - Broken pipe`, and the parts already written look complete but hold only the start of the backup.

The following apply to both options:
+ Keep the fixed-width part names, such as `backup.xbstream.00000` and `backup.xbstream.00001`, so that the parts sort in order.
+ Omit `--compress` and `--compress-threads` for an uncompressed backup. Compression reduces upload time and size but uses CPU on the source.
+ If any upload fails, upload that part again under the same name, or take the backup again.

You can also back up to a directory without `--stream` and upload the directory with `aws s3 cp --recursive`. A directory backup uploads one object for each file, and a backup can have at most 1 million objects. For sources with many tables, use split parts instead. For MySQL 5.7 sources, Percona XtraBackup 2.4 can also write tar streams (`--stream=tar`, optionally piped through `gzip`) that you name `.tar` or `.tar.gz`. XtraBackup 8.0 and 8.4 write only xbstream streams. You can also archive a directory backup with `tar` and upload the archive.

**Mountpoint for Amazon S3: write the backup directly to the bucket.** As an option, you can mount the backup prefix with Mountpoint for Amazon S3 (see [Mount an Amazon S3 bucket as a local file system](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mountpoint.html) in the *Amazon Simple Storage Service User Guide*), and then back up to a directory on the mount. This needs no local space for the backup. Mountpoint uploads each file while XtraBackup writes it, so with `--parallel` it uploads several files at once. Mountpoint uploads each file in parts, and an upload can have at most 10,000 parts. So the largest file that Mountpoint can write is its write part size times 10,000. At the default part size of 8 MiB, that's about 78 GiB. Writing a larger tablespace fails. For large files, set `--write-part-size`, in bytes, so that the part size times 10,000 is larger than your largest data file. For example, `67108864` (64 MiB) allows files up to about 625 GiB. For more information, see [Mountpoint configuration](https://github.com/awslabs/mountpoint-s3/blob/main/doc/CONFIGURATION.md) on GitHub. Larger parts use more memory for each file that's open for writing. Unmount when the backup finishes, so that every file completes its upload before you restore:

```
mount-s3 {{amzn-s3-demo-bucket}} {{/mnt/backup}} --prefix {{backup1}}/ \
   --write-part-size {{67108864}}
xtrabackup --defaults-extra-file={{/path/to/backup.cnf}} --backup --parallel={{16}} \
   --compress=zstd --compress-threads={{16}} --target-dir={{/mnt/backup}}/ 2> backup.log
umount {{/mnt/backup}}
```

XtraBackup 8.0 and 8.4 test whether the target directory supports hole punching by creating and deleting an empty `xtrabackup_punch_hole` file. Mountpoint doesn't allow the delete, so XtraBackup logs `Error on delete of '{{/mnt/backup}}/xtrabackup_punch_hole' (OS errno 1 - Operation not permitted)`, leaves the empty object under the prefix, and continues the backup. The restore works with the object in the prefix. To remove it, mount with `--allow-delete` and run `rm {{/mnt/backup}}/xtrabackup_punch_hole` after the backup finishes and before you unmount.

A directory backup stores each data file as one object, and the restore downloads each object on a single connection. So when one table is much larger than the others, a directory backup restores more slowly than split parts of the same data.

Split parts avoid the file size limit, because each part is a separate file of a fixed size. To write split parts instead, pipe the stream to `split` as in the first example, with the mount as the output path (`{{/mnt/backup}}/backup.xbstream.`). Mountpoint supports only sequential writes to new files and can't change a file after it's written, so run only the backup on the mount, not `xtrabackup --prepare`. If `xtrabackup` runs as a different user than `mount-s3`, add `--allow-other` when you mount (or `--allow-root` if `xtrabackup` runs as root). If you don't run `mount-s3` as root, first add the line `user_allow_other` to `/etc/fuse.conf`. Otherwise, the mount fails with `fusermount: option allow_other only allowed if 'user_allow_other' is set in /etc/fuse.conf`. For more information, see [File and directory permissions](https://github.com/awslabs/mountpoint-s3/blob/main/doc/CONFIGURATION.md#file-and-directory-permissions) in the Mountpoint configuration on GitHub. Test-restore a backup made this way first.

**Check the backup before you restore.** Whichever way you upload, the last line of `backup.log` must end with `completed OK!`. This is the check that shows the backup finished. Part sizes and consecutive part numbers don't show it, because a backup that stops early can still leave consecutive parts that are all full size. If the line is missing, take the backup again.

### Using incremental backups with Percona XtraBackup
<a name="AuroraMySQL.Migrating.ExtMySQL.S3.Backup.Incr"></a>

You can restore a full backup plus incremental backups. Upload the directory that contains the full backup and its incremental backups recursively, and keep its structure. Aurora orders the backups by the log sequence number (LSN) range in each `xtrabackup_checkpoints` file. For instructions on creating an incremental backup, see [Create an incremental backup](https://docs.percona.com/percona-xtrabackup/8.0/create-incremental-backup.html) on the Percona website.

### Backup considerations
<a name="AuroraMySQL.Migrating.ExtMySQL.S3.Backup.Considerations"></a>

Name, lay out, and encrypt the backup objects in Amazon S3 as follows:
+ **Names.** Include the extension for the format in each object name, as in `backup.xbstream.00000`: `.xbstream`, `.tar`, or `.gz`/`.tgz`.
+ **Layout.** Put streamed parts directly under the prefix that you restore from, not in subfolders. Aurora doesn't support restoring a backup that was uploaded with `xbcloud`.
+ **Order.** Aurora reads parts in alphabetical and natural number order.
+ **Encryption.** You can upload with SSE-S3 or SSE-KMS. See [Protecting data using server-side encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/serv-side-encryption.html) in the *Amazon Simple Storage Service User Guide*.

## Restoring an Amazon Aurora MySQL DB cluster from an Amazon S3 bucket
<a name="AuroraMySQL.Migrating.ExtMySQL.S3.Restore"></a>

**To restore an Amazon Aurora MySQL DB cluster from files in an Amazon S3 bucket**

1. Sign in to the AWS Management Console and open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/).

1. Choose the AWS Region of the bucket. In the navigation pane, choose **Databases**, and then choose **Restore from S3**.

1. Under **S3 destination**, choose the bucket and enter the **S3 folder path prefix** of the backup, for example `backup1`. Without a prefix, Aurora uses every object in the bucket.

1. Under **Engine options**, choose the Aurora MySQL version.

1. For **IAM role**, choose the service role, or choose **Create a new role**. If the objects use SSE-KMS, choose **Allow access to KMS key** and the key.

1. Choose the remaining settings (see [Settings for Aurora DB clusters](Aurora.CreateInstance.md#Aurora.CreateInstance.Settings)), and then choose **Create database**.

With the AWS CLI, use [restore-db-cluster-from-s3](https://docs.aws.amazon.com/cli/latest/reference/rds/restore-db-cluster-from-s3.html), and then create the writer with `create-db-instance`. Set `--source-engine-version` to the source's MySQL version, which `SELECT VERSION();` returns on the source. For `--engine-version`, use the latest minor version of the Aurora MySQL major version that you're migrating to. For the available versions, see [Release Notes for Aurora MySQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraMySQLReleaseNotes/Welcome.html).

```
aws rds restore-db-cluster-from-s3 --db-cluster-identifier {{mycluster}} \
    --engine aurora-mysql --engine-version {{8.0.mysql_aurora.3.14.0}} \
    --master-username {{admin}} --manage-master-user-password \
    --source-engine mysql --source-engine-version {{8.0.46}} \
    --s3-bucket-name {{amzn-s3-demo-bucket}} --s3-prefix {{backup1}} \
    --s3-ingestion-role-arn {{arn:aws:iam::111122223333:role/aurora-s3-restore}}

aws rds create-db-instance --db-instance-identifier {{mycluster-writer}} \
    --db-cluster-identifier {{mycluster}} --engine aurora-mysql \
    --db-instance-class {{db.r6g.large}}
```

The restore can take hours for a large backup. Its progress appears in the DB cluster's events. Wait until the DB cluster is available. If binary logging is turned on in the source, note the `Recovered from Binary log filename` event. You use this value to start replication. Then replicate and cut over. For more information, see [Replicating and cutting over to Aurora MySQL](AuroraMySQL.Migrating.Replicate.md). If the restore fails, see [Troubleshooting Aurora MySQL migration errors](AuroraMySQL.Migrating.Troubleshooting.md).