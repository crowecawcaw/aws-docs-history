

# Using AWS Backup for on-premises and self-managed resources

You can extend AWS Backup to on-premises and self-managed resources by deploying a backup appliance in your own environment. The appliance discovers, backs up, and restores the resources you register with it, and you manage it from the AWS Backup console and APIs.

**Topics**
+ [What is backup for on-premises and self-managed resources?](#backup-onprem-what-is)
+ [Supported on-premises and self-managed resource types](backup-onprem-supported-resources.md)
+ [How on-premises and self-managed resource backup works](backup-onprem-how-it-works.md)
+ [Backup appliance for on-premises and self-managed resources](backup-appliance.md)
+ [Backup agents for on-premises and self-managed resources](backup-onprem-agents.md)
+ [Registering and managing resources for backup](backup-onprem-register.md)

## What is backup for on-premises and self-managed resources?
<a name="backup-onprem-what-is"></a>

AWS Backup can protect resources that run outside of AWS, such as virtual machines, file shares, databases, and servers in your own data center or in other environments that you manage. You bring these resources under AWS Backup management and then protect them with the same console, APIs, and backup plans that you already use for your AWS resources.

This gives you a single place to manage data protection across your AWS resources and your on-premises and self-managed resources, without a separate tool.

### How it works at a glance
<a name="backup-onprem-what-is-glance"></a>

To protect on-premises and self-managed resources, you deploy a *backup appliance* in your environment, register your resources with it, and then back them up through AWS Backup. The overall path is:

1. Deploy and activate a backup appliance in your environment (on-premises or in the AWS Cloud). Then create a local vault for the appliance. See [Local vaults for backup appliances](local-backup-vault.md).

1. Register your resources so that AWS Backup can discover and protect them.

1. Back up each resource through the appliance to a *local vault*.

1. Copy those backups to a cloud vault for longer retention and disaster recovery. A backup plan does this [by default](backup-onprem-how-it-works.md#backup-onprem-local-backup-settings).

1. Restore your resources when you need them.

You initiate, schedule, and monitor all of this from the standard AWS Backup console, CLI, and SDKs.

For more information, see [How on-premises and self-managed resource backup works](backup-onprem-how-it-works.md).

### Key components
<a name="backup-onprem-what-is-components"></a>

Backup for on-premises and self-managed resources has the following key components.
+ **Backup appliance** – The backup appliance is a virtual appliance that you run in your own environment. It is the gateway that lets AWS Backup communicate with, back up, and restore your on-premises and self-managed resources. You deploy it either on-premises on VMware or in the AWS Cloud on Amazon EC2, and it runs as a cluster of nodes for availability and resiliency. AWS Backup manages the appliance software and patching for you.

  The backup appliance is built with Cohesity technology, but you manage and monitor it entirely through AWS Backup and engage only AWS Support. You do not interact with any third-party console.
+ **Agents** – Some resource types require a lightweight AWS-provided *agent* that you install on the host you want to protect. With the agent, you get discovery and application-aware backups for those resources, and the agent communicates only with the backup appliance, never directly with AWS. Other resource types are agentless and need no software on the protected resource.
+ **Local vault** – A local vault is an AWS Backup vault type whose backup data is stored on your backup appliance in your own environment. On-premises and self-managed resources always back up to a local vault first. They cannot back up directly to a cloud vault. You create and manage local vaults through AWS Backup, like other vaults.
+ **Copy to the cloud** – To store backups in AWS for longer retention or for disaster recovery, you copy recovery points from the local vault to a backup vault in AWS (a *cloud vault*). The cloud path is always a copy from the local vault, never a direct backup. After a backup is in a cloud vault, it behaves like any other AWS Backup recovery point, except that to restore it, you first copy it back to the appliance's local vault.

### Managing and monitoring all resources in one place
<a name="backup-onprem-what-is-single-pane"></a>

Registered on-premises and self-managed resources appear in AWS Backup as standard, taggable resources with their own Amazon Resource Names (ARNs). You can include them in backup plans, select them by tag, apply IAM permissions, and track them in cost allocation, exactly as you do for AWS resources.

Because you manage everything through AWS Backup, you get one consistent experience across all of your protected resources. You also use one set of monitoring and auditing tools (such as Amazon CloudWatch, Amazon EventBridge, Amazon SNS, and AWS CloudTrail), and you receive one AWS bill.

For the current list of supported Regions and resource types, see [AWS Backup feature availability](backup-feature-availability.md).