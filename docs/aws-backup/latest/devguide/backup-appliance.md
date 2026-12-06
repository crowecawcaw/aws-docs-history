

# Backup appliance

A backup appliance is a virtual cluster that you run in your own environment to let AWS Backup discover, back up, and restore your on-premises and self-managed resources. The appliance is the gateway between AWS Backup and the resources you register with it, such as VMware virtual machines, NAS, SQL Server, Oracle, and Linux and Windows servers.

## What a backup appliance is
<a name="appliance-what-is"></a>

You create, activate, and manage the appliance directly from the AWS Backup console and APIs. For pricing, see [Pricing](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html#pricing). For current rates, see [AWS Backup pricing](https://aws.amazon.com/backup/pricing/). AWS manages the appliance software, including patching. You engage AWS Support for all appliance issues.

The appliance software is built with Cohesity technology. You do not interact with Cohesity directly, install Cohesity software yourself, or manage a separate Cohesity console to form the cluster. AWS Backup orchestrates cluster formation from the inputs you provide as nodes come online.

## Cluster shape
<a name="appliance-cluster-shape"></a>

An appliance runs as a cluster of nodes for availability and resiliency. Each appliance has a maximum of 24 nodes. The minimum depends on the node fault tolerance: 3 nodes for a fault tolerance of 1, and 6 nodes for a fault tolerance of 2. For high availability, we recommend at least 4 nodes for a fault tolerance of 1, and at least 8 nodes for a fault tolerance of 2. The appliance becomes AVAILABLE only after the minimum number of nodes register and are verified.

## Deployment targets
<a name="appliance-deployment-targets"></a>

You choose one of two deployment targets when you create the appliance:
+ **On-premises (VMware).** You deploy an OVA/OVF template on your VMware vCenter.
+ **In-cloud (Amazon EC2).** You launch the appliance from an AMI on Amazon EC2.

Both paths use nearly the same workflow. They differ in the appliance artifact (OVA/OVF or AMI) and the storage target.

## AWS managed software
<a name="appliance-managed-software"></a>

AWS Backup automatically delivers appliance software updates and patches. Updates roll out one node at a time so that the appliance stays available during the update. You manage agent updates separately. For more information, see [Appliance software updates and patching](appliance-updates.md).

**Topics**
+ [What a backup appliance is](#appliance-what-is)
+ [Cluster shape](#appliance-cluster-shape)
+ [Deployment targets](#appliance-deployment-targets)
+ [AWS managed software](#appliance-managed-software)
+ [Network requirements and ports](appliance-network.md)
+ [Size your backup appliance](appliance-sizing.md)
+ [Deploy a backup appliance](appliance-deploy.md)
+ [Add or remove appliance nodes](appliance-nodes.md)
+ [Add storage capacity](appliance-storage.md)
+ [Appliance software updates and patching](appliance-updates.md)
+ [Monitor appliance health](appliance-monitor.md)
+ [Troubleshoot and get support for an appliance](appliance-troubleshoot.md)
+ [Local console and offline troubleshooting](appliance-local-console.md)
+ [Delete an appliance](appliance-delete.md)
+ [Replace or recover an appliance](appliance-replace.md)