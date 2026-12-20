

# Connect VPC resources to your SMF with VPC resource endpoints

With Amazon VPC resource endpoints for Deadline Cloud service-managed fleets (SMF), you can connect your VPC resources such as network file systems (NFS), license servers, and databases with your Deadline Cloud workers. This feature lets you use the fully managed Deadline Cloud platform while integrating with your existing infrastructure within a VPC.

![A diagram showing how the Deadline Cloud SMF connects with the VPC Lattice.](https://docs.aws.amazon.com/deadline-cloud/latest/developerguide/images/vpc-resource-endpoints.png)


**Tip**  
For a reference CloudFormation template that sets up an Amazon FSx cluster and connects it to a service-managed fleet, see [smf\_vpc\_fsx](https://github.com/aws-deadline/deadline-cloud-samples/tree/mainline/cloudformation/farm_templates/smf_vpc_fsx) in the Deadline Cloud samples repository on the GitHub website.

## How VPC resource endpoints work
<a name="smf-vpc-resources-how-it-works"></a>

VPC resource endpoints use VPC Lattice to create a secure connection between your Deadline Cloud SMF workers and resources in your VPC. The connection is unidirectional, meaning workers can establish a connection to resources in your VPC and transfer data back and forth, but resources in your VPC cannot establish a connection to a worker.

When you connect a VPC resource to a Deadline Cloud service-managed fleet, your workers can access resources in your VPC using a private domain name. Additionally, traffic flows from workers to your VPC resources through VPC Lattice, and resources in your VPC see traffic coming from the VPC Lattice resource gateway.

To learn more, see the [VPC Lattice user guide](https://docs.aws.amazon.com/vpc-lattice/latest/ug/what-is-vpc-lattice.html).

## Prerequisites
<a name="smf-vpc-resources-prerequisites"></a>

Before connecting VPC resources to your Deadline Cloud service-managed fleet, ensure you have the following:
+ An AWS account with a VPC containing resources you want to connect.
+ IAM permissions to create and manage VPC Lattice resources.
+ A Deadline Cloud farm with at least one service-managed fleet.
+ VPC resources you want to make accessible (FSx, NFS, license servers, etc.).

## Set up a VPC resource endpoint
<a name="smf-vpc-resources-setup"></a>

To set up a VPC resource endpoint, you need to create resources in [VPC Lattice](https://console.aws.amazon.com/vpc/) and [AWS RAM](https://console.aws.amazon.com/ram/), and then connect those resources to your fleet in Deadline Cloud. To set up a VPC resource endpoint for your SMF, complete the following steps.

1. To create a resource gateway in VPC Lattice, see [Create a resource gateway](https://docs.aws.amazon.com/vpc-lattice/latest/ug/create-resource-gateway.html) in the VPC Lattice user guide.

1. To create a resource configuration in VPC Lattice, see [Create a resource configuration](https://docs.aws.amazon.com/vpc-lattice/latest/ug/create-resource-configuration.html) in the VPC Lattice user guide.

1. To share the resource with your Deadline Cloud fleet, create a resource share in AWS RAM. See [ Creating a resource share](https://docs.aws.amazon.com/ram/latest/userguide/working-with-sharing-create.html) for instructions.

   While creating a resource share, for **Principals**, select **Service principal** from the dropdown, and then enter **fleets.deadline.amazonaws.com**.

1. To connect the resource configuration with your Deadline Cloud fleet, complete the following steps.

   1. If you haven't already, open the [Deadline Cloud console](https://console.aws.amazon.com/deadlinecloud/).

   1. In the navigation pane, choose **Farms**, and then select your farm.

   1. Choose the **Fleets** tab, and then select your fleet.

   1. Choose the **Configurations** tab.

   1. Under **VPC resource endpoints**, choose **Edit**.

   1. Select the resource configuration you created, and then choose **Save changes**.

## Accessing your VPC resources
<a name="smf-vpc-resources-accessing"></a>

After connecting your VPC resource to your fleet, workers can access it using a private domain name in the following format: `<resource_config_id>.resource-endpoints.deadline.<region>.amazonaws.com`

This domain is private and only accessible by workers (not from the internet or your workstation).

To mount or configure access to the VPC resource on your workers, use a [host configuration script](smf-admin.md). Host configuration scripts run with administrator privileges when workers start, allowing you to mount file systems, configure network settings, or perform other setup tasks.

## Authentication and security
<a name="smf-vpc-resources-security"></a>

For resources requiring authentication, store credentials securely in AWS Secrets Manager, access secrets from your [host configuration scripts](smf-admin.md) or job scripts, and implement appropriate file system permissions to control access. Consider security implications when sharing resources across multiple fleets. For example, if two fleets are connected to the same shared storage, jobs that run on one fleet might be able to access assets created from the other fleet.

## Technical considerations
<a name="smf-vpc-resources-technical-considerations"></a>

When using VPC resource endpoints, consider the following:
+ If you use VPC resource endpoints with a fleet, the fleet can't use additional Regions. For more information, see [Multi-Region fleets](https://docs.aws.amazon.com/deadline-cloud/latest/userguide/smf-multi-region.html) in the *Deadline Cloud User Guide*.
+ Connections can only be initiated from workers to VPC resources, not from VPC resources to workers.
+ Once established, a connection persists until it is reset, even if the resource configuration is disconnected.
+ The VPC Lattice connection handles connections between Availability Zones automatically with no additional charges. Your resource gateway must share an Availability Zone with your VPC resource, so we recommend configuring the resource gateway to span all Availability Zones.
+ Traffic going through the VPC resource endpoint uses Network Address Translation (NAT), which is not compatible with all use cases. For example, Microsoft Active Directory (AD) cannot connect over NAT.

For more information about VPC Lattice quotas, see [ Quotas for VPC Lattice](https://docs.aws.amazon.com/vpc-lattice/latest/ug/quotas.html).

## Troubleshooting
<a name="smf-vpc-resources-troubleshooting"></a>

If you encounter issues with VPC resource endpoints, check the following.
+ If you receive an error message such as "mount.nfs: access denied by server while mounting," you might need to update the client configuration of your NFS volume.
+ Verify your resource configuration setup by testing from an Amazon EC2 instance or AWS CloudShell in your VPC.
+ Test your Deadline Cloud connection with simple CLI jobs. For more information, see [Deadline Cloud samples repository](https://github.com/aws-deadline/deadline-cloud-samples) on the GitHub website.
+ Check the settings on the resource gateway's security group if you experience connection failures.
+ Enable VPC access logs to monitor connections.