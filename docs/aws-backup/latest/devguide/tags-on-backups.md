

# Copying tags onto backups

In general, AWS Backup copies tags from the resources it helps protect to your *recovery points*. For more information on how to copy tags during a restore, see [Copying tags during a restore](restoring-a-backup.md#tag-on-restore).

For example, when you back up an Amazon EC2 volume, AWS Backup copies its group and individual resource tags to the resulting snapshot, subject to the following:
+ For a list of resource-specific permissions that are required to save metadata tags on backups, see [Permissions required to assign tags to backups](access-control.md#backup-tags-required-permissions).
+ AWS Backup assigns both the resource's original tags and the tags assigned during backup to the recovery points stored in a backup vault, up to a maximum of 50 (this is an AWS limitation). Tags that are assigned during backup have priority, and both sets of tags are copied in alphabetical order.

  For [continuous backup](point-in-time-recovery.md), tags added to the backups from the primary resource aren't removed if the tags are removed from the primary resource. Remove the tags from backups manually. Make sure that the number of tags on the backup is up to a maximum of 50.
+ DynamoDB does not support assigning tags to backups unless you first enable [Advanced DynamoDB backup](advanced-ddb-backup.md).
+ Amazon EBS volumes that are attached to Amazon EC2 instances are nested resources. Tags on the Amazon EBS volumes that are attached to Amazon EC2 instances are nested tags. If AWS Backup can't copy nested tags, the backup job fails.
+ When an Amazon EC2 backup creates an image recovery point and a set of snapshots, AWS Backup copies tags to the resulting Amazon Machine Image (AMI). If AWS Backup can't copy the tags from the volumes associated with the Amazon EC2 instance to the resulting snapshots, the backup job fails.

If you copy your backup to another AWS Region, AWS Backup copies all tags of the original backup to the destination AWS Region.

**Note**  
Tags that AWS Backup imports from a source hierarchy, such as VMware tags, become AWS tags on the protected resource.