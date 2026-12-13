

# Restoring on-premises NAS file shares

You restore NAS file shares from recovery points that AWS Backup created with the backup appliance. You can restore a full share, or individual files and folders, and you can restore to the original file share or to another registered NAS file share.

## Restore paths
<a name="restore-onprem-nas-paths"></a>

AWS Backup supports two restore paths for NAS file shares:
+ **Full volume or share restore** – The appliance streams the share from the local vault over NFS or SMB to the original location or to a different registered NAS file share.
+ **File and folder restore** – You restore specific files or folders to the original location, to an alternate path on the same file share, or to a different registered file share. You provide exact paths for up to five items. There is no browse or search.

## Restore behavior
<a name="restore-onprem-nas-behavior"></a>

The following behaviors apply to every NAS file share restore.

### Restores are non-destructive
<a name="restore-onprem-nas-nondestructive"></a>

All NAS restores are non-destructive. AWS Backup never overwrites a file that already exists at the target. If a file with the same name already exists, AWS Backup skips it and leaves your current data intact.

As with backups, AWS Backup always skips files it cannot restore because of an error, such as a permission or space issue, and this behavior is not configurable. Affected files are skipped, and the job completes with issues. To get a list of the files that couldn't be restored and their errors, configure file-level error reports. See [File-level error reports in Amazon S3](backup-notifications.md#backup-notifications-reports-s3).

### File and folder attributes are preserved
<a name="restore-onprem-nas-attributes"></a>

AWS Backup preserves file and folder attributes on every restore, and this behavior is not configurable. For NFS, AWS Backup restores POSIX attributes (user ID, group ID, mode, and modification time). For SMB, AWS Backup restores NTFS access control lists (ACLs). Permissions, hard-link siblings, and the original last-modified timestamp are restored.

Hard links and symbolic links are preserved on a full volume or share restore. They are not preserved on a file and folder restore. In that case, each hard-linked file is restored as an independent copy.

## Restoring to an alternate NAS file share
<a name="restore-onprem-nas-alternate"></a>

An alternate target must be a registered, reachable NAS file share. The restore writes to the target using that target's registered protocol and credentials, and the target does not need to match the source vendor or model. For each restore, you also specify whether unencrypted in-flight data transfer is allowed. If you don't allow it and the transfer can't be encrypted (NFS or SMB 2), the restore fails.

When you restore files and folders, the default alternate path is `/tmp/recover-files-{{timestamp}}/`, and AWS Backup creates missing folders automatically.

To restore a cloud-stored recovery point to an on-premises NAS target, first copy the recovery point to a registered appliance's local vault, and then restore from the local vault. A restore directly to a NAS device without the appliance is not supported.

To restore NAS data to Amazon EFS or Amazon FSx, restore to an alternate registered NAS file share and then copy the data.