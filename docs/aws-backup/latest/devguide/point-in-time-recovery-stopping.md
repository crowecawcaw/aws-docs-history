

# Stopping or deleting continuous backups

You can stop the creation of continuous backups or you can delete specific backups (point-in-time-recovery or PITR points).

If you want to stop continuous backups, you must delete the continuous backup rule from your backup plan. If you wish to stop continuous backups for one or more resources but not for all resources, create a new backup plan with the continuous backup rule for those resources you still want to be continuously backed up. For some resource types, the existing continuous recovery point doesn't stop immediately when you remove the resource from a backup plan. For example, an Amazon S3 recovery point keeps capturing changes until its retention period ends. For more information about your resource type, see [Considerations](#considerations-before-deleting). If instead you only delete a continuous backup recovery point from your backup vault, your backup plan still continues to execute the continuous backup rule, creating a new recovery point.

However, even after you delete your continuous backup rule, AWS Backup remembers the retention period from your now-deleted backup rule. It automatically deletes your continuous backup recovery point from your backup vault based on your specified retention period.

## Considerations
<a name="considerations-before-deleting"></a>

When deleting Amazon RDS recovery points, consider:
+ Don't set the backup retention to zero for a database instance deployed across multiple Availability Zones (Multi-AZ) and set to `Always On`. If errors occur, use AWS CLI command `disassociate-recovery-point` instead of `delete-recovery-point`, then change the retention setting to 1 in your Amazon RDS settings.
+ When point-in-time recovery (PITR) is disabled, the change is scheduled for your maintenance window. You might continue to incur backup storage costs until the maintenance window applies the change. This process might take up to 7 days depending on your maintenance window schedule.

When deleting Aurora recovery points, consider:
+ If this is selected for an Amazon Aurora recovery point, AWS Backup sets the retention period to 1 day. Aurora backups cannot be completely deleted until the source cluster has also been deleted.

When stopping or deleting continuous backups of SQL Server database or Oracle database resources, consider:
+ Continuous backups of these resources are stored only in the local vault of the resource's backup appliance.
+ You can keep point-in-time recovery points for up to 35 days.
+ To stop the current log backup job, call `StopBackupJob` on it. If the continuous backup rule and the resource assignment are still in place, the next backup plan run starts a new log backup job.
+ To turn off log backups permanently, remove the continuous backup rule from your backup plan, or remove the database from the plan's resource assignment. The log recovery point stays available, and you can restore to points in time within its captured ranges until it expires.

Consider the following when you stop or delete continuous backups of Amazon S3 buckets:
+ Removing a bucket from the backup plan's resource assignment doesn't stop its continuous backup immediately. The recovery point stays in `AVAILABLE` status and keeps capturing changes until its retention period ends. During that time, you can restore the bucket to any point after you removed it from the plan.
+ You continue to incur backup storage charges until the recovery point expires.
+ To stop the continuous backup immediately, call `DisassociateRecoveryPoint` on the recovery point, or delete the recovery point. A disassociated recovery point moves to the `STOPPED` state and stays in the backup vault.

## Transitioning continuous backups between backup plans
<a name="pitr-transitioning-between-plans"></a>

If you transition a resource's continuous backup protection from one backup plan to another, be aware of the following behavior:
+ **Amazon RDS** – After the existing continuous recovery point's retention period elapses and the recovery point is removed from the vault, the next execution of the new backup plan configures continuous backups. There is no gap in point-in-time restore coverage during this transition. For more information, see [How do I stop continuous backups for Amazon RDS in AWS Backup?](https://repost.aws/knowledge-center/backup-stop-rds-continuous-backup)
+ **Amazon S3** – A disassociated Amazon S3 continuous recovery point transitions to a `STOPPED` state and remains in its backup vault. For more information, see [Backup deletion](deleting-backups.md). Calling `DisassociateRecoveryPoint` on an Amazon S3 continuous recovery point that is already in `EXPIRED` status has no effect. The recovery point state and configuration remain unchanged.

In all cases, when you remove a continuous backup rule from a backup plan, AWS Backup remembers the retention period from the deleted rule and automatically deletes the continuous backup recovery point when the retention period elapses. For more information, see [Removing the only continuous backup rule from a backup plan](point-in-time-recovery-removing_rule.md).