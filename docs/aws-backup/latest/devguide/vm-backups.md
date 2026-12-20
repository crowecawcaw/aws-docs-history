

# Virtual machine backups

AWS Backup supports centralized and automated data protection for on-premises VMware virtual machines (VMs) along with VMs in the VMware Cloud™ (VMC) on AWS and VMware Cloud™ (VMC) on AWS Outposts. You can back up from your on-premises and VMC virtual machines to AWS Backup. Then, you can restore from AWS Backup to on-premises VMs, VMs in the VMC, or the VMC on AWS Outposts.

**Note**  
This section covers virtual machine backups through Backup gateway. To help protect VMware virtual machines through a backup appliance instead, see [VMware virtual machine backups](backup-onprem-vmware.md).

AWS Backup also provides you with fully managed, AWS-native VM backup management capabilities, such as VM discovery, backup scheduling, retention management, a low-cost storage tier, cross-Region and cross-account copy, support for AWS Backup Vault Lock and AWS Backup Audit Manager, encryption that is independent from source data, and backup access policies. For a full list of capabilities and details, see the [Feature availability by resource](backup-feature-availability.md#features-by-resource) table.

You can use AWS Backup to help protect your virtual machines on [VMware Cloud™ on AWS Outposts](https://aws.amazon.com/vmware/aws-services/). AWS Backup stores your VM backups in the AWS Region to which your VMware Cloud™ on AWS Outposts is connected. You can use AWS Backup to help protect your VMware Cloud™ on AWS Backup VMs when you're using VMware Cloud™ on AWS Outposts to meet your low-latency and local data-processing needs for your application data. Based on your data residency requirements, you can choose AWS Backup to store backups of your application data in the parent AWS Region to which your AWS Outposts is connected.

## Supported VMs
<a name="supported-vms"></a>

AWS Backup can back up and restore virtual machines managed by a VMware vCenter.

The following VMs and configurations are currently supported:
+ vSphere 8, 7.0, and 6.7
+ Virtual disk sizes that are multiples of 1 KiB
+ Network File System (NFS), Virtual Machine File System (VMFS), and Virtual SAN (vSAN) datastores on premises and in VMC on AWS
+ Small Computer System Interface (SCSI) Hot-Add and Network Block Device Secure Sockets Layer (NBDSSL) transport modes for copying data from source VMs to AWS for on-premises VMware
+ Hot-Add mode to help protect VMs on VMware Cloud on AWS

The following are not currently supported:
+ RDM (raw disk mapping) disks or NVMe controllers and their disks
+ Independent-persistent and independent-non persistent disk modes

## VM discovery requirements
<a name="vm-discovery-requirements"></a>

Backup gateway persists each virtual machine's vCenter folder path as an AWS tag on the discovered VM record. For a VM to be included in the hypervisor's VM list, every segment of its vCenter folder path must contain only characters valid in AWS tag values: letters, digits, spaces, and the following special characters: `_ . : / = + - @`.

VMs in folders with other characters (such as parentheses `( )`, commas, or question marks) are excluded from discovery. The exclusion does not appear in the metadata-sync status or in error metrics. To include these VMs, rename the folder in vCenter to remove the unsupported characters, then wait for the next metadata sync.

## Backup consistency
<a name="backup-consistency"></a>

AWS Backup, by default, captures application-consistent backups of VMs using the VMware Tools quiescence setting on the VM. Your backups are application consistent if your applications are compatible with VMware Tools. If the quiescence capability is not available, AWS Backup captures crash-consistent backups. Validate that your backups meet your organization's needs by testing your restores.

## Backup gateway
<a name="backup-gateway"></a>

Backup gateway is downloadable AWS Backup software that you deploy to your VMware infrastructure to connect your VMware VMs to AWS Backup. The gateway connects to your VM management server to discover VMs, discovers your VMs, encrypts data, and efficiently transfers data to AWS Backup. The following diagram illustrates how Backup gateway connects to your VMs:

![A backup gateway is an OVF template that connects your VMware environment to AWS Backup.](https://docs.aws.amazon.com/aws-backup/latest/devguide/images/Horizon.png)


To download the Backup gateway software, follow the procedure for [Working with gateways](working-with-gateways.md).

### Downloading VM software
<a name="download-vm-software"></a>

Backup gateway is distributed as an OVF (Open Virtualization Format) template that you deploy to your VMware infrastructure. The gateway software connects your VMware VMs to AWS Backup by discovering VMs, encrypting data, and efficiently transferring data to AWS Backup.

**To obtain the OVF template**

1. Sign in to the AWS Management Console and open the AWS Backup console at [https://console.aws.amazon.com/backup](https://console.aws.amazon.com/backup).

1. In the left navigation pane, under **External resources**, choose **Gateways**.

1. Choose **Create gateway**.

1. In the **Set up gateway** section, download the OVF template and deploy it to your VMware environment.

For information on VPC (Virtual Private Cloud) endpoints, see [AWS Backup and AWS PrivateLink connectivity](backup-network.md#backup-privatelink).

Backup gateway comes with its own API which is separately maintained from the AWS Backup API. To view a list of Backup gateway API operations, see [Backup gateway actions](https://docs.aws.amazon.com/aws-backup/latest/devguide/API_Operations_AWS_Backup_Gateway.html). To view a list of Backup gateway API data types, see [Backup gateway data types](https://docs.aws.amazon.com/aws-backup/latest/devguide/API_Types_AWS_Backup_Gateway.html).

## Switching to a VPC endpoint
<a name="backup-gateway-endpoints"></a>

If you currently use a public endpoint and want to switch to a VPC endpoint, you can switch by completing the following steps:

**To switch to a VPC endpoint**

1. [Create a new gateway with a VPC endpoint](working-with-gateways.md#create-gateway) using [AWS PrivateLink](backup-network.md#backup-privatelink).

1. Associate the existing hypervisor to the gateway.

1. [Delete the gateway](working-with-gateways.md#edit-gateway) containing the public endpoint.