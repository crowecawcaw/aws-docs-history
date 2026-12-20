

# Restoring on-premises and self-managed resources

AWS Backup restores on-premises and self-managed resources from recovery points created through a backup appliance. The restore paths available to you depend on the resource type, as described in the following topics.

When you restore from a local vault to an alternate location, the destination must be registered with the appliance that holds the recovery point. To restore through a different appliance, first copy the recovery point from a cloud vault to that appliance's local vault.

You start every restore with the standard AWS Backup `StartRestoreJob` operation, from the AWS Backup console, the AWS CLI, or an SDK, and you track it with `DescribeRestoreJob`. There is no separate restore API or console for appliance-based backups. A restore job moves through `PENDING` and `RUNNING` to `COMPLETED` or `FAILED`. If a job fails, AWS Backup returns an error code and message.

Restores are non-destructive by default. AWS Backup doesn't overwrite existing data at the destination. How a conflict is handled depends on the resource type, as described in the following topics. You can stop a restore job before it completes, but the stop is best-effort.

**Topics**
+ [Restoring on-premises VMware virtual machines](restore-onprem-vmware.md)
+ [Restoring on-premises NAS file shares](restore-onprem-nas.md)
+ [Restoring on-premises SQL Server databases](restore-onprem-sqlserver.md)
+ [Restoring on-premises Oracle databases](restore-onprem-oracle.md)
+ [Restoring on-premises Linux and Windows servers](restore-onprem-servers.md)