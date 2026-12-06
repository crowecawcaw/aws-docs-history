

# Backup agents

Some on-premises and self-managed resource types require a lightweight, AWS provided backup agent that you install on the host you want to protect. The agent lets AWS Backup discover the resource and take application-consistent backups of it. Other resource types are agentless and need no software on the protected host.

An agent always communicates only with your backup appliance. It never connects directly to AWS Backup. The appliance relays agent health and status to AWS Backup, so you monitor and manage your agents from the standard AWS Backup console, AWS CLI, and SDKs alongside the rest of your backup resources.

## Which resources need an agent
<a name="backup-agents-which-resources"></a>

The following table shows which resource types require an agent and which are protected agentlessly.


| Resource type | Agent required? | 
| --- | --- | 
| SQL Server databases | Yes | 
| Oracle databases | Yes | 
| Linux and Windows servers | Yes | 
| VMware virtual machines | No (agentless), except file-level restore (see the following note) | 
| NAS file shares | No (agentless) | 

VMware virtual machines are backed up and restored agentlessly through the appliance. However, performing a *file-level restore* from a VMware backup requires an agent on the target host.

## How agents fit into the backup flow
<a name="backup-agents-flow"></a>

You register your resources with the backup appliance, and AWS Backup protects them through that appliance. For agent-based resource types, the agent is what enables the appliance to discover the resource and back it up. For SQL Server database and Oracle database resources, the agent also coordinates an application-consistent backup. Backups of Windows servers can be crash-consistent. Backups of Linux servers aren't crash-consistent unless you add pre-backup and post-backup scripts. For details, see [How server backup works](backup-onprem-servers.md#backup-onprem-servers-how). Because the agent talks only to the appliance, your protected hosts don't need network access to AWS.

Keep your agents up to date. AWS Backup guarantees compatibility only for agents up to two versions behind the appliance. For more information, see [Upgrade backup agents](backup-agents-upgrade.md).

## Supported operating systems and versions
<a name="backup-agents-os-support"></a>

For the operating systems and versions that each agent supports, see [Prepare SQL Server](prepare-sql-server.md), [Prepare Oracle](prepare-oracle.md), and [Prepare Linux and Windows servers](prepare-linux-windows-servers.md).

**Topics**
+ [Which resources need an agent](#backup-agents-which-resources)
+ [How agents fit into the backup flow](#backup-agents-flow)
+ [Supported operating systems and versions](#backup-agents-os-support)
+ [Install a backup agent](backup-agents-install.md)
+ [Upgrade backup agents](backup-agents-upgrade.md)
+ [Troubleshoot agents](backup-agents-troubleshoot.md)