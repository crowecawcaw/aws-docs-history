

# Launch template

The **Launch template** allows you to control the way MGN launches instances in AWS. The default configuration defined in the template is automatically applied to every newly added server. You can modify the template at any time. Template settings are applied to each newly added server, but changes do not affect servers already in the MGN console. You can change the settings for existing and newly added servers individually within the server details view.

To edit the launch template for your entire account, you need to edit your launch template. Choose **Launch template** from the left-hand navigation menu. 

This opens the account template view. Choose **Edit** to update your account-level launch template. 

You can change the settings for specific servers without affecting the launch template as described in [Review launch settings for a source server](launch-settings-source.md). 

**Note**  
Don't delete the default launch template. If it was deleted, open and save the launch template settings page, and MGN creates a new one. Any changes that you made to the previous template, including subnet and security groups, are discarded. You can make the same changes on the new launch template. They apply to servers that you add after you make the changes.

**Topics**
+ [General launch settings reference](#general-launch-settings)
+ [Default EC2 launch template settings](#default-ec2-launch-template)
+ [MAP program tagging setting](#map-program-tagging)

## General launch settings reference
<a name="general-launch-settings"></a>

 In the **General launch settings** section, you can define: 
+  **Instance type right sizing**: If you select this option, MGN launches a test or cutover AWS instance type that best matches the OS, CPU, and RAM of your source server. Note that the AWS instance type selected by MGN when this option is selected overwrites the instance type defined in your EC2 launch template. 
+  **Start instance upon launch**: Choose whether to start your test and cutover instances automatically upon launch or launch them in a stopped state. 
+  **Copy private IP**: Select if you want MGN to ensure that the private IP used by the test or cutover instance matches the private IP used by the source server. If selected, MGN monitors the source server on an hourly basis to identify the Private IP and uses the private IP of the primary network interface. Make sure that the IP range of the subnet you set in the EC2 Launch Template includes the private IP address for this feature to work. Copy private IP is not supported for IPv6. 
+  **Transfer server tags**: Select if you want MGN to transfer user-configured custom tags from your source servers to your test or cutover instance. If selected, server tags are transferred. These tags are attached to all source servers, all launched test and cutover instances, and all of the ephemeral resources that are created on your AWS account during the normal operation of MGN, such as snapshots, storage volumes (Amazon EBS and FSx for ONTAP), replication and conversion servers, and security groups. 
+  **Operating system licensing**: Select if you want to Bring Your Own Licenses (BYOL) from the source server into the test or cutover instance. 

  Select the “Bring your own license (**BYOL**)” option if you are migrating a Linux server. All Linux licenses are BYOL by default. Any RHEL, SUSE or Debian licenses are transferred in their current form to the migrated instance. 

   For Windows servers, choose whether you want to use **BYOL**. This sets up a Dedicated Host. All the licenses from the source Windows server are automatically transferred to the test or cutover instance. Note that if you use BYOL licensing for Windows you have to change the **Placement.tenancy** type in the EC2 launch template to **Host**. Otherwise, instance launch fails. 
+  **Boot mode**: When a computer boots, the first software that it runs is responsible for initializing the platform and providing an interface for the operating system to perform platform-specific operations. In Amazon EC2, two variants of the boot mode software are supported: Unified Extensible Firmware Interface (UEFI) and Legacy BIOS. The boot mode allows MGN to launch a test or cutover instance type that best matches the configuration of the source server. You can select between **Keep the source boot mode** or change it to **BIOS/UEFI modes** . UEFI isn't supported on CentOS 6 and RHEL 6. 

## Default EC2 launch template settings
<a name="default-ec2-launch-template"></a>

 In the **Default EC2 launch template** section, you can define the following options: 
+  **Default target subnet** – Choose the target subnet for the test and cutover machines. All the test and cutover machines are launched in this target subnet. If the subnet is in a Local Zone, the instances are launched in that Local Zone.
+  **Target security groups** – Choose a number of security groups for the test and cutover machines. Upon the target launch, the selected security groups are attached to the Amazon EC2 instances. 
**Note**  
If you selected FSx for ONTAP as the target storage in replication settings, choose a security group that allows your launched instances to connect to the FSx for ONTAP file system over iSCSI (TCP port 3260). For more information, see [Step 1: Configure security groups](fsx-ontap.md#fsx-ontap-step1-security-groups) in the [FSx for ONTAP configuration guide](fsx-ontap.md).
+  **Default instance type** – Choose a default instance type for the test and cutover machines. The instance type chosen in this template is propagated to source server’s launch template and is used to launch the target instance. Some instance types don't support IPv6 addresses. For a list, see [ Assign an IPv6 address to an instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-ipv6-addresses.html#assign-ipv6-address) in the *Amazon EC2 User Guide*. 
+  **AMI ID** – Optionally, enter the AMI to launch test and cutover instances from, as an AMI ID, such as `ami-0abcdef1234567890`, or as an SSM parameter that resolves to an AMI ID, such as `resolve:ssm:/aws/service/ami-windows-latest/Windows_Server-2022-English-Full-Base`. Like the default instance type, the AMI is copied into the EC2 launch template of every source server that you add. Choose an AMI that suits all the servers you add, or set the AMI per server. To remove the AMI, clear the field. For more information, see [Launching from a specific AMI](launch-ami.md).
+  **EBS volume type** – When using Amazon EBS as the target storage type, choose an Amazon EBS volume type for the test and cutover machines. The Amazon EBS volume type options are io1, io2, io2a, gp3, gp3a, st1, and sc1. This setting does not apply when using FSx for ONTAP.

   If this setting is not chosen, the default volume type selected in the launch template is gp3 with 3,000 IOPS and 125 MiB/s throughput. If a volume type is selected in this option, and if the disk size does not match the limits of the volume type, MGN uses gp3 with 3,000 IOPS and 125 MiB/s throughput instead. 
+  **IOPS** – General Purpose SSD (gp3) volumes support a baseline of 3,000 IOPS. Additionally, you can provision up to 500 IOPS per GiB, up to a maximum of 80,000 IOPS. The default value is 3,000 IOPS. General Purpose SSD Adaptive (gp3a) volumes require a minimum of 1,000 IOPS. The maximum for both volume types is 80,000 IOPS. For more information, see [General Purpose SSD volumes](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html) in the *Amazon EBS User Guide*.
+  **Throughput** – General Purpose SSD (gp3) volumes have a baseline performance of 125 MiB/s. You can provision additional throughput of 0.25 MiB/s per provisioned IOPS. The maximum throughput for both gp3 and gp3a volumes is 2,000 MiB/s, reached at 8,000 IOPS or higher.
+  **Volume initialization rate** – Specify the volume initialization rate, in MiB/s, at which the snapshot data is downloaded to the volume. Specifying an initialization rate ensures that volumes are fully initialized in a predictable amount of time. This option is supported only for volumes created from snapshots, and additional costs apply. For more information, see [Amazon EBS volume initialization rate](https://docs.aws.amazon.com/ebs/latest/userguide/initalize-volume.html#volume-initialization-rate) in the *Amazon EBS User Guide*.
+  **Delete on termination** – Indicates whether the volume should be automatically deleted when the instance is terminated. If you disable this feature, the volume persists independently from the running life of an Amazon EC2 instance. When you terminate the instance, the volume remains provisioned in your account. If you no longer need the volume after the instance has been terminated, you must delete it manually. You can also change the delete on termination behavior after the instance has been launched. For more information, see [How instance termination affects root and data volumes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/preserving-volumes-on-termination.html#how-instance-termination-affects-root-and-data-volumes) in the *Amazon EC2 User Guide*.

## MAP program tagging setting
<a name="map-program-tagging"></a>

Use this setting to determine whether to apply Migration Acceleration Program (MAP) tags to your launched instances. Learn more about the [AWS Migration Acceleration Program (MAP)](https://aws.amazon.com/migration-acceleration-program).

Select **Add MAP tag to Launched Instances** option, if you want MGN to automatically tag your launched instances with the tag key and value combination required for MAP program. Once selected you must specify the MAP tag value that is used in your MAP tagging. MGN automatically tags your migrated resources with the key: “map-migrated” and the value of the tag that you provided. For more details about the tag value that should be used here, refer to the MAP tagging guide provided in your MAP term. 