

# Supported on-premises and self-managed resource types

AWS Backup protects five types of on-premises and self-managed resources. Each type is protected through the backup appliance and managed through standard AWS Backup.

## The resource provider and resource target model
<a name="backup-onprem-supported-provider-target"></a>

When you register an on-premises or self-managed resource, you register a *resource provider*, the top-level entry point into your environment, such as a vCenter Server, a NAS file share, or a database host. The resource provider is not itself backed up. Instead, AWS Backup uses it to automatically discover the *resource targets* beneath it, the individual virtual machines, file shares, databases, or servers that you actually protect.

Each discovered resource target becomes a standard AWS Backup resource with its own ARN, so you can assign it to backup plans and select it by tag.

The following table shows what you register (the resource provider) and what gets backed up (the resource target) for each supported type.


| Resource type | Resource provider (what you register) | Resource target (what gets backed up) | Agent required | 
| --- | --- | --- | --- | 
| VMware virtual machines | vCenter Server or standalone ESXi host | Virtual machines | No (agentless) | 
| NAS file shares | File share (mount path and protocol) | The same file share | No (agentless) | 
| SQL Server databases | Windows host running SQL Server | Databases | Yes | 
| Oracle databases | Oracle server or cluster | Databases | Yes | 
| Linux and Windows servers | Linux or Windows server | The server (its file systems) | Yes | 

## VMware virtual machines
<a name="backup-onprem-supported-vmware"></a>

AWS Backup protects VMware virtual machines managed by a vCenter Server or running on a standalone ESXi host. You register the vCenter Server or ESXi host as the resource provider, and AWS Backup discovers the virtual machines beneath it. Backups are agentless and use VMware snapshots with changed block tracking for efficient incremental backups.

## NAS file shares
<a name="backup-onprem-supported-nas"></a>

AWS Backup protects generic network-attached storage (NAS) file shares that use NFS (v3 or v4.1) or SMB (2 or 3). You register each file share by its mount path and protocol. The share you register is the resource that AWS Backup protects. AWS Backup doesn't discover other shares on the same server. Backups are agentless.

## SQL Server databases
<a name="backup-onprem-supported-sqlserver"></a>

AWS Backup protects self-managed Microsoft SQL Server databases running on Windows hosts, whether on-premises or on Amazon EC2. You register the Windows host as the resource provider, and AWS Backup discovers the databases beneath it. This resource type requires an agent on each SQL Server host, and backups use the SQL Server native backup interface.

## Oracle databases
<a name="backup-onprem-supported-oracle"></a>

AWS Backup protects self-managed Oracle databases running on Linux. You register the Oracle server or cluster as the resource provider, and AWS Backup discovers the databases beneath it. This resource type requires an agent, and backups use Oracle RMAN.

For Oracle multitenant deployments, AWS Backup protects a container database and its pluggable databases together as a single database. Container databases are protected at the container level on every supported Oracle version, including 19c. Restoring an individual pluggable database is not currently supported.

## Linux and Windows servers
<a name="backup-onprem-supported-servers"></a>

AWS Backup protects Linux and Windows servers running on 64-bit platforms, wherever they run, whether on bare metal, on a virtualization platform, or in another cloud. You register each server as the resource provider, and AWS Backup protects the server's file systems. This resource type requires an agent on each server, and backups are file-based.