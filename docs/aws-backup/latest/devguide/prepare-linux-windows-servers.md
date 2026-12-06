

# Prepare Linux and Windows servers

Protect Linux and Windows servers running on x64 platforms, whether bare metal or virtual machines on any platform or cloud. Install the agent that AWS Backup provides on each server and register it by hostname or IP address. Backups are file-based.

## Supported versions
<a name="servers-supported-versions"></a>

All supported servers are 64-bit.
+ **Windows:** Windows Server 2016, 2019, 2022, 2025 (including Core editions); Windows 11.
+ **Linux:** CentOS, Oracle Linux, RHEL, Rocky Linux, AlmaLinux, SLES, Ubuntu, Debian, and Amazon Linux 2023, across the qualified release ranges.

## Install the agent
<a name="servers-install-agent"></a>

Download the agent from the AWS Backup console or with `GetAgentDownload`. See [Install a backup agent](backup-agents-install.md). Installing it requires an administrator account with local system privileges. Install the agent on every source server and on any alternate restore-target server. You upgrade agents on demand or on a daily schedule. See [Upgrade backup agents](backup-agents-upgrade.md).
+ **Windows:** a single agent package.
+ **Linux:** choose the correct installer, RPM (RHEL and derivatives), SUSE RPM (SUSE), Debian (Debian and Ubuntu), or the script installer (all supported Linux).

Each appliance supports up to 1,000 resource providers across all resource types, including Linux and Windows servers. For other quotas, see [AWS Backup quotas](aws-backup-limits.md).

### Linux package dependencies
<a name="servers-linux-dependencies"></a>

Install these packages before the agent: `rsync`, `mount`/`util-linux`, `lvm2`, `sudo`, `coreutils`, an NFS client (`nfs-utils` or `nfs-common`), `lsof`, and `wget`.

## Ports
<a name="servers-ports"></a>

For the ports to open between the appliance, your servers, and AWS, see [Network requirements and ports](appliance-network.md).

You do not need inbound internet connectivity.

## Disk footprint
<a name="servers-disk-footprint"></a>

The agent requires approximately 56 MB on Windows and 360 MB on Linux.

## Antivirus exclusions
<a name="servers-antivirus"></a>

We recommend adding the agent's files to your antivirus exclusions so that antivirus software does not interfere with backup and recovery. Exclude the agent's installation folder and the temporary files that it uses during recovery.

## Default exclusions and consistency
<a name="servers-default-exclusions"></a>

By default, the agent excludes certain system locations and non-local mounts. On Windows, the agent always excludes the recycle bin, System Volume Information, and the agent's own internal files, and does not include mapped network drives. On Linux, the agent skips network mounts (NFS, CIFS) and pseudo-filesystems (such as `proc`, `sysfs`, `tmpfs`).

For backup consistency: on Windows, backups can be crash-consistent through VSS, depending on the backup consistency setting (there is no application-consistent backup on Windows). On Linux and Windows, you can use pre- and post-backup scripts placed in the agent's `user_scripts` folder to quiesce applications.