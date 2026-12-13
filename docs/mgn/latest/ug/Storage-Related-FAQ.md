

# Storage questions

This section contains answers to frequently asked questions about storage options in AWS Transform MGN.

## What target storage types does MGN support?
<a name="faq-storage-types"></a>

MGN supports two target storage types:
+ **Amazon EBS** – The default storage type. Source server disks are replicated to Amazon EBS volumes and launched as standard Amazon EC2 instances with Amazon EBS attached storage.
+ **Amazon FSx for NetApp ONTAP** – Data volumes are replicated to an FSx for ONTAP file system and attached to the target instance via iSCSI. The boot volume always remains on Amazon EBS.

You configure the target storage type in the replication template or per-server replication settings.

## How does MGN use TRIM with Amazon EBS Adaptive Volumes?
<a name="ebs-adaptive-trim"></a>

TRIM (also known as DISCARD or UNMAP) is a command that tells the storage system which blocks on a volume are no longer in use by the file system and can be deallocated.

MGN automatically runs TRIM in the background after test or cutover launches on Amazon EBS Adaptive Volumes, which come in two volume types: General Purpose SSD Adaptive (gp3a) and Provisioned IOPS SSD Adaptive (io2a). This helps ensure that you are billed only for the storage you use, not the entire provisioned capacity, which maximizes cost savings. TRIM is a best-effort operation.

**Performance** – TRIM is designed not to affect your workload performance after migration. Each TRIM operation consumes 1 IOPS from the provisioned IOPS of the volume, and Amazon EBS limits execution to 1 TRIM operation at a time per volume, so your regular read and write traffic isn't affected. Depending on the volume size and the amount of free space, TRIM might take some time to complete.

**Validation** – You can validate that TRIM ran successfully in the following ways:
+ **VolumeConsumedBytes metric** – In [CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html), check the `VolumeConsumedBytes` metric for your Amazon EBS Adaptive Volumes. The metric should reflect the used space on the device. TRIM can take a few hours to complete, and the metric updates once per hour, so consumption might not reflect the final trimmed state immediately after migration.
+ **Snapshot size** – Create an Amazon EBS snapshot and compare its size to the provisioned volume size. The snapshot reflects only the actual data stored on the volume.
+ **MGN TRIM post-boot log file** – Check the MGN TRIM post-boot log file:
  + Linux: `/var/log/mgn_trim_postboot.log`
  + Windows: `%SystemRoot%\Temp\mgn_trim_postboot.log`

**Volume types** – MGN issues TRIM by default on gp3a and io2a volumes after migration, and it reduces `VolumeConsumedBytes`, which lowers your costs. On other Amazon EBS volume types (gp3, gp2, io1, io2, st1, sc1, and standard), TRIM doesn't lower your costs, because you pay for the provisioned capacity of these volumes.

**Instance types** – TRIM requires NVMe support and doesn't function on Xen-based instance types, which are older-generation instances such as `m3`, `c3`, and `r3`. MGN attempts to run TRIM on every volume. For each device that doesn't support TRIM, MGN writes a warning to the MGN TRIM post-boot log file.

**Tip**  
To ensure TRIM support and maximize cost savings when you use Amazon EBS Adaptive Volumes, use [Nitro-based instance types](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-nitro-instances.html) such as `m5`, `c5`, `r5`, and newer.

## Can I use FSx for ONTAP for some servers and Amazon EBS for others?
<a name="faq-fsx-ebs-mix"></a>

Yes. The target storage type is configured at the replication template level and can be overridden per source server. You can migrate some servers to FSx for ONTAP and others to Amazon EBS within the same account and region.

## Do I need to pre-install iSCSI packages on my source server?
<a name="faq-fsx-iscsi-packages"></a>

MGN automatically installs iSCSI initiator and multipath packages on the target instance during the post-boot conversion. However, you must pre-install these packages on the source server if:
+ The target instance does not have network access to OS package repositories (air-gapped environments or private subnets without a NAT gateway).
+ The operating system uses subscription-based repositories (SUSE SLES, RHEL, CentOS) where credentials are tied to the source instance.

For the required packages by operating system, see the [Supported Linux operating systems](Supported-Operating-Systems.md#Supported-Operating-Systems-Linux) table and the [FSx ONTAP configuration guide](fsx-ontap.md).

## What happens to FSx replication volumes after finalize cutover?
<a name="faq-fsx-replication-volumes-after-cutover"></a>

After finalize cutover, MGN creates a FlexClone of the replication volume, splits it to make it independent, and then deletes the original replication volume. The target volume (FlexClone) remains attached to your cutover instance. This process is automatic and typically completes within minutes, although it might take longer for large volumes.

## I initialized MGN before FSx for ONTAP support was available. Do I need to do anything?
<a name="faq-fsx-reinitialize"></a>

Yes. You must reinitialize MGN to create the required AWS managed roles (`AWSApplicationMigrationFsxProxyRole` and `AWSApplicationMigrationFsxProxyLinkRole`). In the MGN console, navigate to [Getting started](getting-started.md) and choose **Reinitialize**.