

# Backup and restore for Amazon Aurora DSQL

Amazon Aurora DSQL offers two ways to back up and restore your clusters: point-in-time recovery and full backups with AWS Backup. Each option restores your data to a new cluster and doesn't change the source cluster. You can use one option or both.

Point-in-time recovery  
When you turn on point-in-time recovery, Aurora DSQL continuously backs up every change to your cluster. You can restore the cluster's data as it was at any point in time within the recovery window, which grows to the recovery period that you set, up to 35 days. Use point-in-time recovery to recover from accidental write or delete operations, such as a bad deployment or an accidental cluster deletion. For more information, see [Point-in-time recovery for Amazon Aurora DSQL](point-in-time-recovery.md).

Full backups with AWS Backup  
With AWS Backup, you create full backups of your clusters on demand or on a schedule. You set how long to keep each backup, and you can copy backups to other AWS Regions and accounts. Use AWS Backup for long-term retention and to meet regulatory compliance requirements. For more information, see [Using AWS Backup with Amazon Aurora DSQL](aws-backup.md).

**Topics**
+ [Point-in-time recovery for Amazon Aurora DSQL](point-in-time-recovery.md)
+ [Using AWS Backup with Amazon Aurora DSQL](aws-backup.md)