

# Linux and Windows server backups

AWS Backup protects Linux and Windows servers that run on X64 platforms, wherever they run. You can protect bare-metal servers and servers that run as virtual machines on any virtualization platform or cloud, including Amazon EC2, Microsoft Azure, Google Cloud, VMware, Hyper-V, and Nutanix. You manage these backups from the same AWS Backup console, AWS CLI, SDKs, and backup plans that you use for native AWS resources.

Server backups are agent-based and file-based. You install a backup agent that AWS provides on each server you want to protect, and the agent backs up the server's file systems to a local vault. You can also copy those backups to AWS Backup vaults, including logically air-gapped vaults. The agent is a file-system agent that works the same way regardless of the infrastructure the server runs on.

## How server backup works
<a name="backup-onprem-servers-how"></a>

The backup agent backs up your server file by file, preserving both the file data and the file metadata, such as timestamps, access control lists (ACLs), and extended attributes where the file system supports them. AWS Backup stores this content as native file objects. It does not use a disk-image or block-based backup format.

Server backups are incremental-forever. Your first backup of a server is a full backup, and every backup after that is incremental. You cannot choose between full and incremental backups.

The appliance deduplicates your backup data, both for local backups and for copies that you send to the cloud. It compresses data in transit to the cloud.

## Supported platforms
<a name="backup-onprem-servers-platforms"></a>

AWS Backup supports Linux and Windows servers that run on **X64 platforms only**. The agent is independent of the underlying infrastructure, so the backup and restore workflow is identical whether the server is bare metal or runs as a virtual machine on another platform or cloud.

Each appliance supports up to 1,000 resource providers across all resource types, including Linux and Windows servers. For other quotas, see [AWS Backup quotas](aws-backup-limits.md).

## Server resource types
<a name="backup-onprem-servers-resourcetypes"></a>

Linux and Windows server protection uses one resource type, Server.
+ **Server.** A full server. The Server resource type has two subtypes, Linux and Windows. When you back up a Server resource, AWS Backup backs up the file systems under all local volumes.

You register a server by its hostname or IP address (IPv4 or IPv6). Registration generates an ARN for the server, and AWS Backup discovers the server's file systems as a resource target that you can assign to a backup plan. You can register only a full server as a resource provider.

When AWS Backup discovers the server, it applies a system tag that identifies its resource provider, which you can use for tag-based backup plan assignment. You can also apply your own tags.

## Backup scope and consistency
<a name="backup-onprem-servers-scope"></a>

A **full-server backup** backs up the file systems under all local volumes of the server. This is a file-system backup, not a server-image or bare-metal backup.

How AWS Backup makes a backup consistent depends on the operating system.
+ **Windows.** AWS Backup can take a crash-consistent backup by using the Volume Shadow Copy Service (VSS), depending on the backup consistency setting. Application-consistent backup is not available for Windows servers. To quiesce applications before a backup, you can add pre-backup and post-backup scripts, the same way as for Linux.
+ **Linux.** AWS Backup does not provide native crash-consistency or application-consistency for Linux servers. To make a Linux backup consistent, you provide pre-backup and post-backup scripts that the agent runs before and after the backup. You place these scripts in the agent's `user_scripts` folder and configure them with the backup's script parameters, including a script timeout (15 minutes by default) and whether to continue the backup if a script fails.

## Default exclusions
<a name="backup-onprem-servers-exclusions"></a>

The backup agent always excludes some paths as a built-in guardrail. These default exclusions protect system locations and skip content that is not suitable for file-based backup.
+ **Windows.** AWS Backup always excludes the recycle bin, the System Volume Information folder, and the agent's own internal files. Non-local mounts, such as SMB shares and mapped network drives, are not included by default.
+ **Linux.** AWS Backup skips non-local mounts by default, including NFS and CIFS mounts. It treats pseudo-file-systems, such as `sysfs`, `udev`, and `tmpfs`, as unsupported for file-based backup.

## Configure antivirus exclusions
<a name="backup-onprem-servers-antivirus"></a>

We recommend that you add the backup agent's files to your antivirus software's exclusion list. This prevents your antivirus software from interfering with backup and recovery operations.

## Supported operating system versions
<a name="backup-onprem-servers-osversions"></a>

The following operating systems are supported. All versions are 64-bit.

**Windows**
+ Windows Server 2016, 2019, 2022, and 2025, including Core editions
+ Windows 11

**Linux**
+ CentOS 7.0 to 7.9, 8.0, 8.3, 9.0
+ Oracle Linux 7.0 to 7.7, 7.9, 8.0 to 8.10, 9.0 to 9.6
+ Red Hat Enterprise Linux (RHEL) 7.0 to 7.9, 8.0 to 8.10, 9.0 to 9.7, 10.0 to 10.1
+ Rocky Linux 8.x to 8.10, 9.0 to 9.7
+ AlmaLinux 8.10, 9.0 to 9.7
+ SUSE Linux Enterprise Server (SLES) 11 SP4, 12 SP3 to SP5, 15 SP3 to SP7
+ Ubuntu 14.04 to 24.04
+ Debian 9.6, 10, 11.2, 12.x
+ Amazon Linux 2023

## Copy backups to AWS
<a name="backup-onprem-servers-copy"></a>

You can copy a server backup from a local vault to a AWS Backup backup vault or logically air-gapped vault in the same account and Region. After the recovery point is in the cloud vault, you can copy it across Regions and across accounts. For details, see [Copy backups from a local vault to the cloud](copy-local-vault-cloud.md). A cross-account copy requires AWS Organizations and the appropriate copy permission.

Appliance-to-appliance copy is not supported.

## Not supported
<a name="backup-onprem-servers-notsupported"></a>

The following capabilities are not supported for Linux and Windows server backup:
+ Backing up a subset of a server by specifying individual files and folders to include or exclude. Only full-server backup is supported.
+ Block-based backup. Server backup is file-based only.
+ Choosing between full and incremental backups. Backups are incremental-forever.
+ Application-consistent backup on Windows servers.
+ Continuous data protection (CDP) and disk include or exclude.