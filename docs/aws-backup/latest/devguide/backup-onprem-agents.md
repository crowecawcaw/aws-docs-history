

# Backup agents for on-premises and self-managed resources

Some on-premises and self-managed resource types require a lightweight, AWS-provided *backup agent* that you install on the host you want to protect. The agent lets AWS Backup discover the resource and take application-consistent backups of it. Other resource types are *agentless* and need no software on the protected host.

An agent always communicates only with your backup appliance. It never connects directly to AWS Backup. The appliance relays agent health and status to AWS Backup, so you monitor and manage your agents from the standard AWS Backup console, AWS CLI, and SDKs alongside the rest of your backup resources.

## Which resources need an agent
<a name="backup-agents-which-resources"></a>

The following list shows whether each resource type requires an agent:
+ **SQL Server databases** – Yes.
+ **Oracle databases** – Yes.
+ **Linux and Windows servers** – Yes.
+ **VMware virtual machines** – No (agentless), except that a file-level restore from a VMware backup requires an agent on the target host.
+ **Network-attached storage (NAS) file shares** – No (agentless).

## How agents fit into the backup flow
<a name="backup-agents-flow"></a>

You register your resources with the backup appliance, and AWS Backup helps protect them through that appliance. For agent-based resource types, the agent is what enables the appliance to discover the resource and back it up.

For SQL Server database and Oracle database resources, the agent also coordinates an application-consistent backup. Backups of Windows servers can be crash-consistent. Backups of Linux servers aren't crash-consistent unless you add pre-backup and post-backup scripts. For details, see [How server backup works](backup-onprem-servers.md#backup-onprem-servers-how).

Because the agent talks only to the appliance, your protected hosts don't need network access to AWS.

Keep your agents up to date. AWS Backup guarantees compatibility only for agents up to two versions behind the appliance. For more information, see [Upgrading backup agents](backup-agents-upgrade.md).

## Supported operating systems and versions
<a name="backup-agents-os-support"></a>

For the operating systems and versions that each agent supports, see [Preparing SQL Server databases](prepare-resources.md#prepare-sql-server), [Preparing Oracle databases](prepare-resources.md#prepare-oracle), and [Preparing Linux and Windows servers](prepare-resources.md#prepare-linux-windows-servers).

**Topics**
+ [Which resources need an agent](#backup-agents-which-resources)
+ [How agents fit into the backup flow](#backup-agents-flow)
+ [Supported operating systems and versions](#backup-agents-os-support)
+ [Installing backup agents](backup-agents-install.md)
+ [Upgrading backup agents](backup-agents-upgrade.md)
+ [Troubleshooting agents](backup-agents-troubleshoot.md)