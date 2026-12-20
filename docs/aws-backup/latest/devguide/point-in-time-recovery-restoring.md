

# Restoring a continuous backup

You can restore a continuous backup to a specific point in time using the AWS Backup console or the AWS Backup API.

**To restore a continuous backup (console)**
+ Choose a restore time. During the point-in-time recovery (PITR) restore process, the AWS Backup console displays a **Restore time** section. In this section, do one of the following:
  + Choose to restore to the **Latest restorable time**.
  + Choose **Specify date and time** to enter your own date and time within your retention period.

**To restore a continuous backup (API)**
+ See the instructions for your resource type:
  + For Amazon S3, see [Use the AWS Backup API, CLI, or SDK to restore Amazon S3 recovery points](restoring-s3.md).
  + For Amazon RDS, see [Use the AWS Backup API, CLI, or SDK to restore Amazon RDS recovery points](restoring-rds.md).
  + For SQL Server database resources, see [Restoring on-premises SQL Server databases](restore-onprem-sqlserver.md).
  + For Oracle database resources, see [Restoring on-premises Oracle databases](restore-onprem-oracle.md).