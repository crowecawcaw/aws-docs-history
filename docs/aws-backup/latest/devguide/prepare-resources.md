

# Preparing resources for backup

Before you register a resource, prepare its workload so that AWS Backup can protect it. The following sections describe how to prepare each supported workload.

## Preparing VMware VMs
<a name="prepare-vmware"></a>

Help protect on-premises VMware virtual machines (VMs) by registering a vCenter Server or a standalone ESXi host. AWS Backup uses agentless, VM-level snapshots, so you do not install an agent on each VM for backup.

### Supported versions
<a name="vmware-supported-versions"></a>

The following components and versions are supported:
+ **vCenter Server** – 7.0, 8.0, 9.0, 9.1
+ **ESXi host** – 7.0, 8.0, 9.0, 9.1

VMware Cloud Foundation is supported at the vSphere layer only (vCenter and ESXi, same version range). vSAN storage policies, NSX, and SDDC Manager are not in scope.

### Credentials
<a name="vmware-credentials"></a>

Provide the hostname or IP address (IPv4 or IPv6) of the vCenter Server or ESXi host. Also provide an AWS Secrets Manager secret that contains username and password keys for that host. You select the secret when you register the resource. Tag the secret with the key `aws-backup-external-appliance` and the value `true`, or the appliance can't read it. If the secret is in another account, its resource policy and the policy of the AWS KMS key that encrypts it must also allow the appliance IAM role. For details, see [Creating the appliance IAM role](appliance-deploy.md#appliance-deploy-iam-role).

### Network and ports
<a name="vmware-network-ports"></a>

Your appliance initiates all connections, so you don't need inbound firewall rules. For the ports to open between the appliance, your vCenter Server and ESXi hosts, VMs you restore files to, and AWS, see [Network requirements and ports for a backup appliance](appliance-network.md).

### Agentless backup
<a name="vmware-agentless"></a>

VMware backups are agentless and use VMware vSphere APIs with Changed Block Tracking (CBT) for efficient incremental backups. If you don't set `BackupConsistency` in the `VmwareVm` target configuration, AWS Backup uses `APP_CONSISTENT_FALLBACK_TO_CRASH_CONSISTENT`. Application-consistent backups need VMware Tools installed and running on the guest, because quiescing uses VMware Tools. Quiescing uses the Volume Shadow Copy Service (VSS) on Windows, and pre- and post-freeze scripts on Linux. File-level restore is the one VMware operation that requires a pre-installed agent on the target VM. The target VM must also have VMware Tools installed and running, because AWS Backup finds the VM's IP address through VMware Tools.

### Updating the host address
<a name="vmware-update-host"></a>

You can update the vCenter or ESXi hostname or IP address, for example, from an IP address to a fully qualified domain name (FQDN). You can do this only if the address still resolves to the same vCenter or ESXi instance.

## Preparing NAS file shares
<a name="prepare-nas"></a>

Help protect on-premises file shares by registering a network-attached storage (NAS) file share. AWS Backup supports any generic NAS share that uses the Network File System (NFS) or Server Message Block (SMB) protocol, and backups are agentless.

### Supported protocols
<a name="nas-supported-protocols"></a>

AWS Backup supports NFS v3, NFS v4.1, SMB 2, and SMB 3. Register a share separately for each protocol you want to protect. You choose the NFS version at registration. The appliance negotiates the SMB dialect for each session.

If you use SMB Distributed File System (DFS) namespaces, register the namespace root and let the appliance follow referrals. Do not register individual shares separately, which causes duplicate backups.

### Registration inputs and authentication
<a name="nas-registration-auth"></a>

Provide the mount path for the share:
+ **NFS** – `{{Hostname_or_IP}}:/{{Volume}}`, and select NFS v3 or NFS v4.1.
+ **SMB** – `\\{{Hostname_or_IP}}\{{SharePath}}`, and the ARN of an AWS Secrets Manager secret that holds the username and password. For domain accounts, use the form `{{fully_qualified_domain_name}}\{{username}}`.

We recommend that you register shares by FQDN rather than IP address. If the NAS server's IP address changes, update DNS, and the share keeps its ARN and backup chain.

Authentication differs by protocol:
+ **NFS** – Uses IP allowlisting. Allowlist all of the appliance cluster node IP addresses (or the subnet) on the NAS server. No credentials are used.
+ **SMB** – Uses a Secrets Manager secret. The appliance needs read-only access for backup and read and write access for restore. Tag the secret with the key `aws-backup-external-appliance` and the value `true`, or the appliance can't read it. If the secret is in another account, its resource policy must also allow the appliance IAM role. The policy of the AWS KMS key that encrypts the secret must allow that role too. For details, see [Creating the appliance IAM role](appliance-deploy.md#appliance-deploy-iam-role).

For the ports to open between the appliance, your NAS servers, and AWS, see [Network requirements and ports for a backup appliance](appliance-network.md).

### In-flight encryption prerequisites
<a name="nas-encryption"></a>

Require in-flight encryption (`AllowUnencryptedDataTransfer` in the API, where `false` requires encryption) is a resource target setting, set in `TargetConfiguration.NasFilesystem` at registration. When you set `AllowUnencryptedDataTransfer` to `false`, a backup job fails if the appliance-to-NAS transfer cannot be encrypted. The setting enforces encryption. It does not establish it.

Only SMB 3 provides native in-flight encryption (AES) and can satisfy enforcement. SMB 2 cannot. NFS v3 and v4.1 run unencrypted, because encrypted NFS requires Kerberos `krb5p`, which AWS Backup does not currently support. If you set `AllowUnencryptedDataTransfer` to `false` for an NFS or SMB 2 share, the job fails.

If you require encrypted in-flight transfer, use SMB 3. For NFS, set `AllowUnencryptedDataTransfer` to `true` and isolate traffic on a trusted network segment.

### Repointing a share
<a name="nas-repointing"></a>

The mount path and protocol are fixed at registration. To repoint a share, unregister it and register it again, which resets its ARN and baseline.

## Preparing SQL Server databases
<a name="prepare-sql-server"></a>

Help protect standalone SQL Server databases on Windows hosts, whether on-premises or on Amazon EC2. You register the Windows host, and AWS Backup discovers the databases beneath it. System databases are filtered out and are not protectable.

### Supported versions
<a name="sql-supported-versions"></a>

AWS Backup supports the following versions:
+ **SQL Server** – 2017, 2019, 2022, 2025 (under Microsoft Standard or Extended support).
+ **Windows Server** – 2019, 2022, 2025.

AWS Backup does not support SQL on Linux, SQL on bare metal, Failover Cluster Instances (FCI), or Always On availability groups. You can register hosts that participate in an availability group (AG), and AWS Backup helps protect their local (non-AG) databases normally. AWS Backup discovers AG-joined databases but does not return them, so they do not appear as protectable resources and require no action from you.

### Installing the agent
<a name="sql-install-agent"></a>

You must pre-install a backup agent on each SQL Server host. The agent's Windows service must run as a domain account that is a local administrator and holds the sysadmin role in SQL Server. The account also needs the Log on as a service user right on the host.

We recommend a group managed service account (GMSA) so that password rotation is handled for you. If the account loses the sysadmin role, all backup and restore operations for that host fail. To download and install the agent, see [Installing backup agents](backup-agents-install.md).

### Registration and credentials
<a name="sql-registration-credentials"></a>

Register the host by hostname, IP address, or FQDN (we recommend the FQDN). You do not provide or store database credentials. The agent authenticates through its Windows service account.

You can update the host address without re-baselining, as long as it still resolves to the same agent host.

### Ports
<a name="sql-ports"></a>

For the ports to open between the appliance, your SQL Server hosts, and AWS, see [Network requirements and ports for a backup appliance](appliance-network.md).

You do not need inbound internet connectivity.

### Recovery models
<a name="sql-recovery-models"></a>

The SQL Server recovery model determines which backup types are available:
+ *Full* and *Bulk Logged* support full, differential, and transaction-log backups, which enables point-in-time recovery (PITR). To enable log backups, set `LogBackupFrequencyInMinutes` in the `MssqlDatabase` target configuration and assign the database to a backup rule with continuous backups turned on.
+ *Simple* supports only full and differential backups (SQL Server truncates the log automatically), so it does not support log backups or PITR.

AWS Backup detects the recovery model at discovery and picks up changes at the next sync. After a change from Full to Simple, the log backup job's status code changes to `LOG_BACKUP_NOT_CAPTURING`. After a change from Simple to Full, log capture starts after the next scheduled or on-demand full backup. For details, see [Recovery models](backup-onprem-sqlserver.md#backup-onprem-sqlserver-recoverymodels).

## Preparing Oracle databases
<a name="prepare-oracle"></a>

Help protect Oracle databases on standalone servers or Real Application Clusters (RAC), whether on-premises or on Amazon EC2. You register the server or cluster, and AWS Backup discovers the databases beneath it.

### Supported versions and platforms
<a name="oracle-supported-versions"></a>

AWS Backup supports the following versions and platforms:
+ **Oracle** – 19c, 21c, 23c.
+ **Operating system** – Linux only: Oracle Linux 8.x and RHEL 8.x.

AWS Backup does not support Windows, AIX, or Solaris.

### Installing the agent
<a name="oracle-install-agent"></a>

Install the backup agent on the standalone server, or on all RAC nodes, before you register. On Linux, use the installer for your distribution, or the script installer. See [Installing backup agents](backup-agents-install.md). For RAC, you must install Grid Infrastructure, and you must install the agent on every node. The SCAN address rotates across nodes, so a node without the agent causes registration or synchronization to fail.

Before you install the agent, make sure that:
+ Each database on the host has a unique DBID.
+ Each standalone database is listed in `/etc/oratab` with the correct `ORACLE_HOME`. AWS Backup doesn't discover databases that aren't listed.
+ For Oracle RAC, `GRID_HOME` is listed in `/etc/oratab` or `/etc/oraInst.loc`.

### Authentication
<a name="oracle-authentication"></a>

Oracle uses OS authentication only. The agent runs as root or as a dedicated service account with `SYSDBA` or `SYSBACKUP` privileges. A service account other than root must belong to the OS group that grants `SYSDBA` or `SYSBACKUP`, such as `dba` or `backupdba`. If the database uses ASM, the account must also belong to the ASM OSDBA group. You do not provide database credentials.

### Registration inputs
<a name="oracle-registration-inputs"></a>

Provide the following registration inputs:
+ **Standalone** – the host address (hostname, IP address, or FQDN).
+ **RAC** – the SCAN address (`Endpoint`), with an optional alternative endpoint (`AlternativeEndpoint`) if the SCAN address is not directly reachable.

You can update the host or SCAN address without re-baselining, as long as it still resolves to the same host or cluster running the agent.

### Ports
<a name="oracle-ports"></a>

For the ports to open between the appliance, your Oracle servers, and AWS, see [Network requirements and ports for a backup appliance](appliance-network.md).

You do not need inbound internet connectivity.

### Archive log mode and TDE
<a name="oracle-archivelog-tde"></a>

Review the following archive log mode and encryption requirements:
+ **Archive log mode** – Must be on for log backups and point-in-time recovery (PITR) (at the container level for a multitenant database). We recommend configuring the native RMAN archive-log deletion policy as a secondary safeguard against the source disk filling up. To enable log backups, set `LogBackupFrequencyInMinutes` and `LogRetentionOnHostInHours` in the `OracledbDatabase` target configuration. Then assign the database to a backup rule with continuous backups turned on.
+ **Transparent Data Encryption (TDE)** – AWS Backup supports TDE-enabled databases. Before you restore, you must configure a copy of the source database's keystore on the target as a software keystore in auto-login mode. You set wallet-related environment variables through the restore's Shell Environment parameter. AWS Backup does not store or manage your TDE keys.

### RAC backups
<a name="oracle-rac"></a>

For a RAC cluster, AWS Backup discovers all databases across nodes and runs backups on a single node (auto-selected, or one you pin for each database). A single node captures the whole database because the cluster shares storage. The limitation is throughput, not coverage. AWS Backup does not currently support multi-node RAC backup.

A RAC database restores as a standalone, single-instance database. You re-add it to Grid Infrastructure after restore.

## Preparing Linux and Windows servers
<a name="prepare-linux-windows-servers"></a>

Help protect Linux and Windows servers running on x64 platforms, whether bare metal or virtual machines on any platform or cloud. Install the agent that AWS Backup provides on each server and register it by hostname or IP address. Backups are file-based.

### Supported versions
<a name="servers-supported-versions"></a>

All supported servers are 64-bit.
+ **Windows** – Windows Server 2016, 2019, 2022, 2025 (including Core editions). Windows 11 (25H2 and later).
+ **Linux** – CentOS, Oracle Linux, RHEL, Rocky Linux, AlmaLinux, SLES, Ubuntu, Debian, and Amazon Linux 2023, across the qualified release ranges.

### Installing the agent
<a name="servers-install-agent"></a>

Download the agent from the AWS Backup console or with `GetAgentDownload`. See [Installing backup agents](backup-agents-install.md). Installing it requires an administrator account with local system privileges.

Install the agent on every source server and on any alternate restore-target server. You upgrade agents on demand or on a daily schedule. See [Upgrading backup agents](backup-agents-upgrade.md).

The agent is packaged for each operating system:
+ **Windows** – a single agent package.
+ **Linux** – choose the correct installer, RPM (RHEL and derivatives), SUSE RPM (SUSE), Debian (Debian and Ubuntu), or the script installer (all supported Linux).

Each appliance supports up to 1,000 resource providers across all resource types, including Linux and Windows servers. For other quotas, see [AWS Backup quotas](aws-backup-limits.md).

#### Linux package dependencies
<a name="servers-linux-dependencies"></a>

Install these packages before the agent: `rsync`, `mount`/`util-linux`, `lvm2`, `sudo`, `coreutils`, an NFS client (`nfs-utils` or `nfs-common`), `lsof`, and `wget`.

### Ports
<a name="servers-ports"></a>

For the ports to open between the appliance, your servers, and AWS, see [Network requirements and ports for a backup appliance](appliance-network.md).

You do not need inbound internet connectivity.

### Disk footprint
<a name="servers-disk-footprint"></a>

The agent requires approximately 56 MB on Windows and 360 MB on Linux.

### Antivirus exclusions
<a name="servers-antivirus"></a>

We recommend adding the agent's files to your antivirus exclusions so that antivirus software does not interfere with backup and recovery. Exclude the agent's installation folder and the temporary files that it uses during recovery.

### Default exclusions and consistency
<a name="servers-default-exclusions"></a>

By default, the agent excludes certain system locations and non-local mounts. On Windows, the agent always excludes the recycle bin, System Volume Information, and the agent's own internal files, and does not include mapped network drives. On Linux, the agent skips network mounts (NFS, CIFS) and pseudo-filesystems (such as `proc`, `sysfs`, `tmpfs`).

For backup consistency: on Windows, backups can be crash-consistent through VSS, depending on the backup consistency setting (there is no application-consistent backup on Windows). On Linux and Windows, you can use pre- and post-backup scripts placed in the agent's `user_scripts` folder to quiesce applications.