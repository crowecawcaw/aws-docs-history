

# Backup appliance for on-premises and self-managed resources

A *backup appliance* is a virtual cluster that you run in your own environment. AWS Backup uses it to discover, back up, and restore your on-premises and self-managed resources. The appliance is the gateway between AWS Backup and the resources you register with it. These resources include VMware virtual machines, network-attached storage (NAS), SQL Server, Oracle, and Linux and Windows servers.

## What a backup appliance is
<a name="appliance-what-is"></a>

You create, activate, and manage the appliance directly from the AWS Backup console and APIs. For more information about AWS Backup pricing, see [Pricing](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html#pricing). For current rates, see [AWS Backup pricing](https://aws.amazon.com/backup/pricing/). AWS manages the appliance software, including patching. You engage AWS Support for all appliance issues.

The appliance software is built with Cohesity technology. You do not interact with Cohesity directly, install Cohesity software yourself, or manage a separate Cohesity console to form the cluster. AWS Backup orchestrates cluster formation from the inputs you provide as nodes come online.

## Cluster shape
<a name="appliance-cluster-shape"></a>

An appliance runs as a cluster of nodes for availability and resiliency. Each appliance has a maximum of 24 nodes. The minimum depends on the node fault tolerance: 3 nodes for a fault tolerance of 1, and 6 nodes for a fault tolerance of 2.

For high availability, we recommend at least 4 nodes for a fault tolerance of 1. For a fault tolerance of 2, we recommend at least 8 nodes. The appliance becomes `AVAILABLE` only after the minimum number of nodes register and are verified.

## Deployment targets
<a name="appliance-deployment-targets"></a>

You choose one of two deployment targets when you create the appliance:
+ **On-premises (VMware)** – You deploy an Open Virtualization Appliance (OVA) or Open Virtualization Format (OVF) template on your VMware vCenter.
+ **In-cloud (Amazon EC2)** – You launch the appliance from an Amazon Machine Image (AMI) on Amazon EC2.

Both paths use nearly the same workflow. They differ in the appliance artifact (OVA, OVF, or AMI) and the storage target.

The deployment target doesn't limit which resources the appliance protects. An appliance on Amazon EC2 can back up and restore on-premises resources when it has network connectivity to them, for example over Direct Connect or a VPN. Backup and restore performance depends on the bandwidth of that connection.

## AWS managed software
<a name="appliance-managed-software"></a>

AWS Backup automatically delivers appliance software updates and patches. Updates roll out one node at a time so that the appliance stays available during the update. You manage agent updates separately. For more information, see [Backup appliance software updates and patching](appliance-updates.md).

**Topics**
+ [What a backup appliance is](#appliance-what-is)
+ [Cluster shape](#appliance-cluster-shape)
+ [Deployment targets](#appliance-deployment-targets)
+ [AWS managed software](#appliance-managed-software)
+ [Network requirements and ports for a backup appliance](appliance-network.md)
+ [Sizing a backup appliance for on-premises and self-managed resources](appliance-sizing.md)
+ [Deploying a backup appliance for on-premises and self-managed resources](appliance-deploy.md)
+ [Adding or removing backup appliance nodes](appliance-nodes.md)
+ [Adding storage capacity to a backup appliance](appliance-storage.md)
+ [Backup appliance software updates and patching](appliance-updates.md)
+ [Monitoring backup appliance status and health](appliance-monitor.md)
+ [Troubleshooting and getting support for a backup appliance](appliance-troubleshoot.md)
+ [Backup appliance local console and offline troubleshooting](appliance-local-console.md)
+ [Deleting a backup appliance](appliance-delete.md)
+ [Replacing or recovering a backup appliance](appliance-replace.md)