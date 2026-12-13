

# Calculate EBS Storage Requirements for SAP HANA

## Overview
<a name="_overview"></a>

This guide provides storage configuration recommendations for SAP HANA workloads running on Amazon EC2. It uses a memory-based formula approach for storage sizing, replacing previous instance-specific recommendations. This enables you to better understand storage configuration logic and maintain greater control over performance optimization decisions. Learn how to configure Amazon EBS volumes to meet SAP storage key performance indicators (KPIs).

SAP HANA stores and processes its data primarily in memory, and provides protection against data loss by saving the data to persistent storage locations. To achieve optimal performance, the storage solution used for SAP HANA data and log volumes should meet SAP storage KPI requirements. AWS has worked with SAP to certify Amazon EBS General Purpose SSD (gp3 and gp2), General Purpose Adaptive SSD (gp3a), Provisioned IOPS SSD (io2 and io1), and Provisioned IOPS Adaptive SSD (io2a) storage solutions for SAP HANA workloads. The [Amazon EBS Adaptive Volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html#ebs-adaptive-volumes) (gp3a and io2a) offer consumption-based storage pricing.

**Note**  
If your SAP HANA system was deployed using previous guidance, including the use of Launch Wizard, it is not necessary to change the configuration. Existing configurations based on previous recommendations continue to meet the necessary requirements.

## Volume Type Guidance
<a name="_volume_type_guidance"></a>

Amazon EBS offers several SSD volume types suitable for SAP HANA. General Purpose SSD (gp3) volumes meet the needs of most SAP HANA workloads, offering a balance of price and performance with up to 80,000 IOPS and 2,000 MB/s throughput per volume. For workloads requiring consistent sub-millisecond latency or 99.999% durability, use Provisioned IOPS SSD (io2 or io2a) volumes, which support up to 256,000 IOPS and 4,000 MB/s throughput. For full specifications, see [Amazon EBS volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html).

In Regions where they are available, the Amazon EBS Adaptive Volumes, gp3a and io2a, can lower your storage costs. They deliver the same performance and durability as gp3 and io2, but you pay for the storage you use rather than the provisioned volume size. TRIM is enabled by default on new adaptive volumes, so your consumed storage goes down when data is deleted. On SLES for SAP and RHEL for SAP, the `fstrim.timer` service is enabled by default and runs TRIM weekly. For details, see [Amazon EBS volumes TRIM support](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-trim.html).

Use [io2a](https://docs.aws.amazon.com/ebs/latest/userguide/provisioned-iops.html#io2a-ebs-volume-type) in place of io2 for all SAP HANA volumes that need Provisioned IOPS. For General Purpose volumes, [gp3a](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html#gp3a-ebs-volume-type) lowers cost when a volume is larger than 1.5 TiB or has more than 250 GiB of unused space. Use gp3 for all other volumes. Unlike gp3, gp3a does not include baseline performance and requires a minimum of 1,000 IOPS and 125 MB/s. For details, see [How to choose between gp3a and gp3 volumes](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html#choose-gp3a-gp3) and [Amazon EBS pricing](https://aws.amazon.com/ebs/pricing/). You can also use [AWS Compute Optimizer](https://docs.aws.amazon.com/compute-optimizer/latest/ug/view-ebs-recommendations.html) to find volumes that would cost less on gp3a.

Some EC2 instance types include [instance storage](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html), which is ephemeral and must not be used for SAP HANA files. Configure Amazon EBS volumes for all SAP HANA storage requirements. [Amazon EBS Multi-AZ volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-multi-az-volumes.html) are not supported for SAP HANA, as they may not meet the SAP HANA storage latency KPI. For resilience across Availability Zones, use SAP HANA System Replication with a Pacemaker cluster, as described in [SAP HANA High Availability Configuration](sap-hana-on-aws-ha-configuration.md).

## SAP HANA Hardware and Cloud Measurement Tools
<a name="_sap_hana_hardware_and_cloud_measurement_tools"></a>

 AWS has ensured that the storage configuration guidelines meet the Key Performance Indicators (KPIs) for running SAP HANA. However, for workloads with high performance requirements or those that deviate from the standard recommendation, we strongly recommended validating the performance of your storage configuration with SAP HANA Hardware and Cloud Measurement Tools.

See:
+ SAP Note: [2493172 - SAP HANA Hardware and Cloud Measurement Tools](https://me.sap.com/notes/2493172) 
+ SAP Documentation: [SAP HANA Hardware and Cloud Measurement Tools](https://help.sap.com/viewer/product/HANA_HW_CLOUD_TOOLS/latest/en-US) 

## Volume Configuration for SAP HANA
<a name="_volume_configuration_for_sap_hana"></a>

This section provides the formulas and methodology for calculating SAP HANA storage requirements. The calculations factor in memory size and workload characteristics to determine appropriate volume sizing and performance configuration. Adjust these baseline recommendations based on your specific workload requirements and growth projections.

Refer to [SAP HANA EBS Storage Reference](hana-storage-config-reference-layout.md) for calculated requirements based on available memory. In the formulas, `memory_size` and volume sizes are in GiB, and throughput is in MB/s.

**Topics**
+ [Root and SAP Binary Volumes](#root_and_sap)
+ [HANA Data Volume](#hana_data)
+ [HANA Log Volume](#hana_log)
+ [HANA Shared Volume](#hana_shared)
+ [HANA Backup Volume (Optional)](#hana_backup)
+ [When to Stripe Volumes](#_when_to_stripe_volumes)

### Root and SAP Binary Volumes
<a name="root_and_sap"></a>

The root volume contains operating system files, configuration, and logs. The sizing recommendation is suitable for most SAP HANA deployments and sizes, but may vary based on your AMI strategy and non-SAP software requirements. Consider using a separate volume for the `/tmp` filesystem in high-usage environments.

The SAP binaries volume (`default /usr/sap/<SID>/`) contains common SAP executables and binaries.

**Storage Type**  
Use gp3 volumes for root and SAP binary storage. For higher durability, use io2a volumes.

 **Size Calculation** 

```
root_and_sap_volume_size = 50 GiB
```

 **IOPS Formula** 

```
root_and_sap_iops_target = 3000 (fixed)
```

 **Throughput Formula** 

```
root_and_sap_throughput_target = 125 MB/s (fixed)
```

**Example**  
 *ANY Memory System Root Volume:* 
+ Size = 50 GiB
+ IOPS = 3000
+ Throughput = 125 MB/s

### HANA Data Volume
<a name="hana_data"></a>

The Storage\\DATA filesystem (default `/hana/data`) stores the persistent copy of the SAP HANA in-memory database. While SAP HANA operates with data in-memory, this volume ensures data durability through regular savepoints. The storage must handle mixed workload patterns including random reads and writes during normal operation, and sequential patterns during savepoints, with consistently low latency to maintain database performance.

**Size Calculation**  
The data volume size requirements are derived from system memory size. While actual storage requirements depend on your specific workload, compression ratios, and growth projections, use the following calculation as a baseline. Consult SAP sizing tools for precise calculations.
+ SAP Documentation: [SAP Benchmark Sizing](https://www.sap.com/about/benchmark/sizing.html) 

```
data_volume_size = MROUND(memory_size * 1.2, 100)

Where:
- Size factor = 1.2
- Rounding factor = 100
```

**Note**  
While SAP has updated their size factor recommendation from 1.2 to 1.5 to accomodate operational requirement, AWS maintains the 1.2 factor as the baseline for initial deployments. This is a cost-effective approach that leverages the dynamic scaling capabilities of EBS volumes, allowing you to expand storage capacity online as your needs grow. You can easily increase volume size without service interruption when additional space is required. When using adaptive volume types (gp3a or io2a), you can provision with a higher size factor without additional cost, as billing is based on consumed storage rather than provisioned size. Size for your expected peak plus headroom rather than the maximum, as the provisioned size counts toward your Adaptive Volumes quota.

**Storage Type Selection**
+ Use gp3 or gp3a. Consider io2a for sub-millisecond latency or higher durability.
+ For Xen based instances, use gp2 (striped) or io2, as gp3 may not meet the SAP HANA storage latency KPI for log writes.

 **IOPS Formula** 

```
data_iops_target = MROUND(7200 + (0.45 * memory_size), 100)

Where:
- Base IOPS = 7200
- IOPS factor = 0.45 per GiB of memory
- Rounding factor = 100
```
+ The minimum IOPS required to meet SAP HANA KPIs for Data is 7000.

 **Throughput Formula** 

```
data_throughput_target = MIN(MROUND(450 + (0.2 * memory_size), 125), 2000)

Where:
- Base throughput = 450 MB/s
- Throughput factor = 0.2 MB/s per GiB of memory
- Maximum throughput = 2000 MB/s (see exception)
- Rounding factor = 125
```
+ The SAP minimum throughput requirement for HANA data volumes is 400 MB/s. The base throughput value of 450 MB/s in our formula ensures this SAP KPI is met with additional headroom for optimal performance.
+ For io2 and io2a, throughput scales with provisioned IOPS and is not set separately.
+ Every instance type has its own Amazon EBS throughput maximum. For details, see [Amazon EBS-Optimized Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-optimized.html) in the AWS documentation.
+ Exception: For instances of 32 TiB and larger, we recommend provisioning 4,000 MB/s of throughput or higher. For all other instance sizes, if you need more than 2,000 MB/s, for example to improve data reload, backup and restore time, you can adjust the maximum throughput value in the formula accordingly.

**Volume Striping**  
With current EBS volume limits (gp3/gp3a: 80,000 IOPS, 2,000 MB/s; io2/io2a: 256,000 IOPS, 4,000 MB/s), a single volume in most cases meets the data IOPS and throughput targets. If you need more throughput than a single gp3/gp3a or io2/io2a volume supports, consider striping. On large systems, consider striping even when a single volume meets the targets. Several volumes working at once can shorten data load, EBS snapshot and restore times. Refer to [When to Stripe Volumes](#_when_to_stripe_volumes) for detailed guidance.

If implementing striping for data volumes, use a 256 KB stripe size to optimize for data operations.

**Examples**  
 *512 GiB Memory System HANA Data Volume:* 
+ Storage Type Selection = gp3 or gp3a
+ Size = MROUND((512 GiB \* 1.2),100) = 600 GiB
+ IOPS = MROUND(7,200 \+ (0.45 \* 512), 100) = 7,460 IOPS
+ Throughput = MIN(MROUND(450 \+ (0.2 \* 512), 125), 2,000) = 500 MB/s
+ Striping = Not required.

 *12 TiB Memory System HANA Data Volume:* 
+ Storage Type Selection = gp3a
+ Size = MROUND((12,288 GiB \* 1.2),100) = 14,700 GiB
+ IOPS = MROUND(7,200 \+ (0.45 \* 12288), 100) = 12,700 IOPS
+ Throughput = MIN(MROUND(450 \+ (0.2 \* 12,288), 125), 2000) = 2000 MB/s
+ Striping = Not required to meet targets. Consider striping to shorten data load, EBS snapshot and restore times.

### HANA Log Volume
<a name="hana_log"></a>

The Storage\\LOG filesystem (default `/hana/log`) stores the redo log files that ensure data durability and consistency. This filesystem handles write-intensive workloads with high-frequency, small, sequential writes. Because log writes directly impact database response time and transaction performance, storage volumes require consistent sub-millisecond latency.

**Size Calculation**  
The log volume size requirements are derived from system memory size. Modifications can be made based on transaction volume and log backup frequency.

```
log_volume_size = MROUND((memory_size * 0.5),100)

Where:
- Minimum Size = 50 GiB
- Maximum Size = 500 GiB
- Rounding factor = 100
```

**Storage Type Selection**
+ Use gp3 or gp3a. Log volumes are often sized for peak activity but not fully utilised, making gp3a a viable option. Consider io2a for sub-millisecond latency or higher durability.
+ For Xen based instances, use gp2 (striped) or io2.

 **IOPS Formula** 

```
log_iops_target = 3000

Where:
- Base IOPS = 3000
```
+ The minimum IOPS required to meet SAP HANA KPIs for Data is 3000.

 **Throughput Formula** 

```
log_throughput_target = MIN(MROUND(300 + (0.015 * memory_size), 300), 500)

Where:
- Base throughput = 300 MB/s
- Throughput factor = 0.015 MB/s per GiB of memory
- Maximum throughput = 500 MB/s
- Rounding factor = 300
```
+ The SAP minimum throughput requirement for HANA log volumes is 250 MB/s. The base throughput value of 300 MB/s and the rounding factor in our formula ensures this value remains static with changing sizes and that the SAP KPI is met with additional headroom for optimal performance.

**Volume Striping**  
For log volumes, striping is generally not required to achieve the `log_throughput_target` when using gp3, gp3a, io2 or io2a volumes.

If implementing striping for log volumes, use a 64 KB stripe size to optimize for sequential write patterns typical of log operations. Refer to the [When to Stripe Volumes](#_when_to_stripe_volumes) section to understand where striping is required in order to achieve the throughput, IOPS or performance targets.

**Examples**  
 *512 GiB Memory System HANA Log Volume:* 
+ Storage Type Selection = gp3
+ Size = MROUND512 GiB \* 0.5),100 = 300 GiB (within 500 GiB maximum)
+ IOPS = 3000
+ Throughput = MIN(MROUND(300 \+ (0.015 \* 512), 300), 500) = 300 MB/s
+ Striping = Not required.

### HANA Shared Volume
<a name="hana_shared"></a>

The HANA Shared filesystem (default `/hana/shared`) contains SAP HANA installation files, trace files, and shared configuration files.

**Note**  
This file system must be accessible to all nodes in scale-out deployments.

**Size Calculation**  
For single-node deployments:

```
shared_volume_size = MIN(memory_size, 1024)

Where:
- memory_size is system memory in GiB
- 1024 represents 1 TiB maximum
```

For scale-out deployments:

For scale-out SAP HANA systems, the /hana/shared filesystem requires disk space equal to one worker node’s memory for every four worker nodes in the deployment.

```
shared_volume_size = worker_node_memory * CEILING(number_of_worker_nodes/4)

Where:
- worker_node_memory is the memory size of a single worker node in GiB
- number_of_worker_nodes is the total number of worker nodes
- CEILING rounds up to the nearest whole number
```

 **Examples for scale-out deployments** 


|  |  |  |  | 
| --- |--- |--- |--- |
| Worker Node Memory | Number of Nodes | Calculation | Required Size | 
| 2 TiB | 1-4 nodes | 2048 \* 1 | 2 TiB | 
| 2 TiB | 5-8 nodes | 2048 \* 2 | 4 TiB | 
| 2 TiB | 9-11 nodes | 2048 \* 3 | 6 TiB | 
| 2 TiB | 12-15 nodes | 2048 \* 4 | 8 TiB | 

**Storage Type Selection**
+ gp3 provides the required performance characteristics for scale-up deployments. Shared volumes are often sized with spare space, so gp3a can lower cost for volumes of 400 GiB and larger. For higher durability, use io2a.
+ Amazon EFS is a viable option for both scale-up and scale-out deployments, providing shared access across all nodes with the required performance characteristics. For scale-out configurations, see [Configure Storage (EFS)](configure-nfs-for-scale-out-workloads.md) 

 **IOPS Formula** 

```
shared_iops_target = 3000

Where:
- Base IOPS = 3000 (fixed)
```

 **Throughput Formula** 

```
shared_throughput_target = 125

Where:
- Base throughput = 125 MB/s (fixed)
```

**Examples**  
 *512 GiB Memory System HANA Shared Volume:* 
+ Size = 512 GiB
+ IOPS = 3000
+ Throughput = 125 MB/s

### HANA Backup Volume (Optional)
<a name="hana_backup"></a>

The `/backup` filesystem provides local storage for SAP HANA file-based backups, including data and log backups. While local filesystem backups can be useful for non-critical systems or as a secondary backup option, they present several challenges in production environments:
+ An additional sync step is required to move backups to durable storage like Amazon S3
+ The recovery point objectives may be impacted if there is a disk or hardware failure
+ Careful management of local storage capacity is required via housekeeping and monitoring
+ In scale-out, volume needs to be accessible across all nodes

**Important**  
 AWS recommends using [AWS Backup for SAP HANA](https://docs.aws.amazon.com/sap/latest/sap-hana/aws-backint-agent-backup.html) or the [AWS Backint Agent](https://docs.aws.amazon.com/sap/latest/sap-hana/aws-backint-agent-backup.html) instead of file-based backups. These solutions provide direct backup to durable storage and simplify backup management.

**Size Calculation**  
The size of the backup volume is very dependent on the usage of the system. The following should be used as an initial baseline, but adapted post deployment depending on backup size, volume of change, retention of local copies and contingency.

```
backup_volume_size = memory_size * 3

Where:
- memory_size is system memory in GiB
```

**Storage Type Selection**
+ For single-node deployment, we recommend using Amazon EBS Throughput Optimized HDD (st1) volumes for SAP HANA to perform file-based backup. This volume type provides low-cost magnetic storage designed for large sequential workloads. SAP HANA uses sequential I/O with large blocks to back up the database, so st1 volumes provide a low-cost, high-performance option for this scenario. To learn more about st1 volumes, see [Amazon EBS Volume Types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html).
+ Alternatively, use gp3a. You pay only for the backups stored on the volume, and gp3a supports higher throughput than st1. gp3a can cost less than st1 when the volume is sized with spare space or old backups are deleted regularly.
+ For multi-node deployment, we recommend using Amazon EFS for SAP HANA to perform file-based backup. It can support performance over 10 GB/sec and over 500,000 IOPS.

 **IOPS Formula** 

```
backup_iops_target = n/a
```

**Note**  
ST1 Baseline is 500 IOPs but this is not configurable. Backup operations typically depend more on throughput than IOPS performance.

**Throughput Formula**  
For ST1 volumes, use this formula as a starting point to determine the number of volumes needed for backup throughput. Adjust the final volume count based on your actual backup window requirements and performance monitoring data.

```
backup_volumes_for_throughput = CEILING(memory_size/6000) * 500

Where:
- memory_size is system memory in GiB
- 6000 represents the GiB threshold for striping
- 500 is maximum throughput MB/s per st1 volume
- Result indicates number of volumes needed for throughput
```

 **Examples for scale-out deployments** 


|  |  |  | 
| --- |--- |--- |
| Worker Node Memory | Volumes | Throughput | 
| 4 TiB | 1 | 500 MB/s | 
| 12 TiB | 2 | 1000 MB/s | 
| 24 TiB | 4 | 2000 MB/s | 

### When to Stripe Volumes
<a name="_when_to_stripe_volumes"></a>

Linux Logical Volume Management (LVM) striping distributes data across multiple EBS volumes to increase I/O performance. The striped volumes act as a single logical volume, with reads and writes distributed across all volumes in the stripe set.

Implement storage volume striping in the following scenarios:

Technical Limits  
A single volume meets the requirements for most systems. Striping is required when your requirements exceed the single volume maximums (80,000 IOPS or 2,000 MB/s for gp3/gp3a, 256,000 IOPS or 4,000 MB/s for io2/io2a, 64 TiB for all SSD types). For example, the 4,000 MB/s target for systems of 32 TiB and larger exceeds a single gp3/gp3a volume.

Operational Requirements  
+ Large data loads or backups that need to complete within specific time windows
+ Systems with memory sizes > 4 TiB where data operations exceed acceptable durations
+ High-throughput analytical workloads requiring sustained parallel I/O
+ Expected growth that will exceed single-volume limits

**Important**  
Before implementing striping, first consider using higher performance EBS volume types or adjusting the IOPS and throughput settings within single-volume limits. Striping requires volumes of the same type and size, and balanced I/O patterns to be effective.

## Modifying EBS Volumes
<a name="adaptive-volumes"></a>

Amazon EBS Elastic Volumes allows you to modify the size, IOPS, throughput, and volume type of your EBS volumes without downtime. Modifications are performed in the background while the volume remains attached and in use. Consider modifying your volumes when AWS releases new volume types, when your workload requirements change, or when you want to optimise storage costs.

### Extending Volume Size
<a name="_extending_volume_size"></a>

You can increase the size of an EBS volume online using Amazon EBS Elastic Volumes. EBS volume size can only be increased, not decreased. After the modification completes, extend the filesystem to use the additional space using `xfs_growfs` for XFS filesystems, or `lvextend` followed by `xfs_growfs` for LVM-managed volumes.

### Changing Volume Type
<a name="_changing_volume_type"></a>

You can convert between volume types using Elastic Volumes. Common conversions for SAP HANA include:
+  **gp3 to gp3a**: benefit from consumption-based storage pricing. Ensure you provision IOPS and throughput that meet your workload requirements, as gp3a does not include the bundled baseline performance of gp3.
+  **io2 to io2a**: benefit from consumption-based storage pricing with the same performance and durability.
+  **gp3 to io2a**: when requiring consistent sub-millisecond latency or 99.999% durability.

When changing volume type, use the opportunity to review your size, IOPS, and throughput requirements based on your current usage. You can modify all of these in a single operation. The following example converts a gp3 data volume to gp3a with an increased provisioned size:

```bash
aws ec2 modify-volume \
    --volume-id vol-1234567890abcdef0 \
    --volume-type gp3a \
    --size 1200 \
    --iops 7500 \
    --throughput 500
```

With adaptive volumes, you only pay for consumed storage, so you can provision with additional capacity headroom without incurring charges on unused space. Size the volume for your expected peak plus headroom. Avoid using the maximum size, because the provisioned size counts toward your Adaptive Volumes quota.

After any volume modification, verify that the volume type, IOPS, and throughput match your expectations using the Amazon EC2 console or the `describe-volumes` AWS CLI command.

**Note**  
When you change a volume to gp3a or io2a, TRIM is enabled, but it takes effect only after a one-time detach and reattach. Plan this for a maintenance window.

On adaptive volumes, how long a modification or snapshot takes depends on how much data is stored. Test with your workload first.

For more information, see [Modify an Amazon EBS volume using Elastic Volumes operations](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-modify-volume.html) in the Amazon EBS documentation.

## Monitoring EBS Storage
<a name="_monitoring_ebs_storage"></a>

Monitor your EBS storage performance and usage using Amazon CloudWatch metrics. Key metrics for SAP HANA storage include volume read and write operations (IOPS), throughput, and latency. For adaptive volumes (gp3a and io2a), the `VolumeConsumedBytes` metric reports the actual storage consumed, which determines your storage bill. Create a CloudWatch alarm on `VolumeConsumedBytes` to warn you before used storage reaches the volume size.

For the full list of available EBS metrics, see [Amazon CloudWatch metrics for Amazon EBS](https://docs.aws.amazon.com/ebs/latest/userguide/using_cloudwatch_ebs.html).