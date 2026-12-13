

# SAP HANA EBS Storage Reference

**Important**  
These values serve as a starting point. For sizing, volume type selection, and striping guidance, refer to [Calculate Requirements](hana-storage-config-ebs.md).  
Where gp3/gp3a is shown, use gp3a if the volume is larger than 1.5 TiB or will have more than 250 GiB of unused space.
Where io2a is shown, it is an option for higher durability or sub-millisecond latency.
For io2a, throughput is not set separately. It scales with provisioned IOPS, up to 4,000 MiB/s at 16,000 IOPS. At the target IOPS shown, io2a meets or exceeds the target throughput.
With gp3a or io2a, you pay only for consumed storage. Consider provisioning extra capacity, but avoid the maximum size, because the provisioned size counts toward your quota.

**Topics**
+ [Certified Instances - General](#general)
+ [Certified Instances - High Memory](#_certified_instances_high_memory)
+ [Suitable for Non-Production Use](#_suitable_for_non_production_use)

## Certified Instances - General
<a name="general"></a>

For systems with less than 2 TiB of memory, a single Amazon EBS volume for each file system typically meets the requirements. Choose gp3 or gp3a based on volume size. Choose io2a when you need sub-millisecond latency, more consistent performance or higher durability. For guidance on choosing a volume type, see [Calculate Requirements](hana-storage-config-ebs.md).

Sample layouts are provided for the following memory configurations:

Memory sizes: [256 GiB](#mem-256), [384 GiB](#mem-384), [488 GiB](#mem-512), [512 GiB](#mem-512), [768 GiB](#mem-768), [976 GiB](#mem-1024), [1024 GiB](#mem-1024), [1536 GiB](#mem-1536), [2 TiB](#mem-2tb) 

### 256 GiB Memory Systems
<a name="mem-256"></a>

Applicable Instance Types: **r8i.8xlarge**, **r7i.8xlarge**, **r6i.8xlarge**, **r5.8xlarge**, **r5b.8xlarge**, **x2iedn.2xlarge**, **r4.8xlarge**, **r3.8xlarge<sup>1</sup> **, **x1e.2xlarge<sup>1</sup> ** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 300 | 7,300 | 500 | gp3 or io2a | Not Required |  | 
| HANA Log | 100 | 3,000 | 300 | gp3 or io2a | Not Required |  | 
| HANA Shared | 256 | 3,000 | 125 | gp3 or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

 <sup>1</sup> Xen instance types. We suggest migrating to a Nitro instance type.

### 384 GiB Memory Systems
<a name="mem-384"></a>

Applicable Instance Types: **r8i.12xlarge**, **r7i.12xlarge**, **r6i.12xlarge**, **r5.12xlarge**, **r5b.12xlarge** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 500 | 7,400 | 500 | gp3/gp3a or io2a | Not Required |  | 
| HANA Log | 200 | 3,000 | 300 | gp3 or io2a | Not Required |  | 
| HANA Shared | 384 | 3,000 | 125 | gp3 or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

### 488 GiB / 512 GiB Memory Systems
<a name="mem-512"></a>

Applicable Instance Types: **r8i.16xlarge**, **r7i.16xlarge**, **r6i.16xlarge**, **r5.16xlarge**, **r5b.16xlarge**, **x2iedn.4xlarge**, **r4.16xlarge**, **x1e.4xlarge** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 600 | 7,400 | 500 | gp3/gp3a or io2a | Not Required |  | 
| HANA Log | 300 | 3,000 | 300 | gp3 or io2a | Not Required |  | 
| HANA Shared | 512 | 3,000 | 125 | gp3/gp3a or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

### 768 GiB Memory Systems
<a name="mem-768"></a>

Applicable Instance Types: **r8i.24xlarge**, **r7i.24xlarge**, **r6i.24xlarge**, **r5.24xlarge**, **r5.metal**, **r5b.24xlarge**, **r5b.metal**, **x8i.12xlarge** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 900 | 7,500 | 625 | gp3/gp3a or io2a | Not Required |  | 
| HANA Log | 400 | 3,000 | 300 | gp3/gp3a or io2a | Not Required |  | 
| HANA Shared | 768 | 3,000 | 125 | gp3/gp3a or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

### 976 GiB / 1024 GiB Memory Systems
<a name="mem-1024"></a>

Applicable Instance Types: **x2idn.16xlarge**, **r6i.32xlarge**, **x1.16xlarge<sup>1</sup> **, **x8i.16xlarge** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 1,200 | 7,700 | 625 | gp3/gp3a or io2a | Not Required |  | 
| HANA Log | 500 | 3,000 | 300 | gp3a or io2a | Not Required |  | 
| HANA Shared | 1,024 | 3,000 | 125 | gp3/gp3a or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

 <sup>1</sup> Xen instance types. We suggest migrating to a Nitro instance type.

### 1,536 GiB Memory Systems
<a name="mem-1536"></a>

Applicable Instance Types: **r8i.48xlarge**, **x2idn.24xlarge**, **r7i.48xlarge**, **x8i.24xlarge** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 1,800 | 7,900 | 750 | gp3a or io2a | Not Required |  | 
| HANA Log | 500 | 3,000 | 300 | gp3a or io2a | Not Required |  | 
| HANA Shared | 1,024 | 3,000 | 125 | gp3/gp3a or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

### 2 TiB Memory Systems
<a name="mem-2tb"></a>

Applicable Instance Types: **x2idn.32xlarge**, **x1.32xlarge**, **x8i.32xlarge** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 2,500 | 8,100 | 875 | gp3a or io2a | Not Required |  | 
| HANA Log | 500 | 3,000 | 300 | gp3a or io2a | Not Required |  | 
| HANA Shared | 1,024 | 3,000 | 125 | gp3/gp3a or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

## Certified Instances - High Memory
<a name="_certified_instances_high_memory"></a>

Storage configuration for high memory systems requires careful planning to meet increased I/O demands. With current volume limits, most high memory configurations can be served by a single volume. However, for high memory systems consider the operational benefits of striping, such as improved backup and startup parallelism, even where it is not required for performance. As with smaller systems, durability, startup and snapshot restore times should also be considered.

Sample layouts are provided for the following memory configurations:

Memory sizes: [3 TiB](#mem-3tb), [4 TiB](#mem-4tb), [6 TiB](#mem-6tb), [8 TiB](#mem-8tb), [9 TiB](#mem-9tb), [12 TiB](#mem-12tb), [16 TiB](#mem-16tb), [18 TiB](#mem-18tb), [24 TiB](#mem-24tb), [32 TiB](#mem-32tb), [48 TiB](#mem-48tb) 

### 3 TiB Memory Systems
<a name="mem-3tb"></a>

Applicable Instance Types: **r8i.96xlarge**, **x2iedn.24xlarge**, , **x8i.48xlarge**, **u-3tb1.56xlarge** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 3,700 | 8,600 | 1,125 | gp3a or io2a | Not Required |  | 
| HANA Log | 500 | 3,000 | 300 | gp3a or io2a | Not Required |  | 
| HANA Shared | 1,024 | 3,000 | 125 | gp3/gp3a or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

### 4 TiB Memory Systems
<a name="mem-4tb"></a>

Applicable Instance Types: **x2iedn.32xlarge**, **x1e.32xlarge**, **x8i.64xlarge** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 4,900 | 9,000 | 1,250 | gp3a or io2a | Not Required |  | 
| HANA Log | 500 | 3,000 | 300 | gp3a or io2a | Not Required |  | 
| HANA Shared | 1,024 | 3,000 | 125 | gp3/gp3a or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

### 6 TiB Memory Systems
<a name="mem-6tb"></a>

Applicable Instance Types: , **x8i.96xlarge**, **u-6tb1.112xlarge**, **u-6tb1.56xlarge**, **u-6tb1.metal**, **u7i-6tb.112xlarge** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 7,300 | 10,000 | 1,625 | gp3a or io2a | Not Required |  | 
| HANA Log | 500 | 3,000 | 300 | gp3a or io2a | Not Required |  | 
| HANA Shared | 1,024 | 3,000 | 125 | gp3/gp3a or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

### 8 TiB Memory Systems
<a name="mem-8tb"></a>

Applicable Instance Types: **u7i-8tb.112xlarge** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 9,800 | 10,900 | 2,000 | gp3a or io2a | Not Required |  | 
| HANA Log | 500 | 3,000 | 300 | gp3a or io2a | Not Required |  | 
| HANA Shared | 1,024 | 3,000 | 125 | gp3/gp3a or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

### 9 TiB Memory Systems
<a name="mem-9tb"></a>

Applicable Instance Types: **u-9tb1.112xlarge**, **u-9tb1.metal** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 11,100 | 11,300 | 2,000 | gp3a or io2a | Not Required |  | 
| HANA Log | 500 | 3,000 | 300 | gp3a or io2a | Not Required |  | 
| HANA Shared | 1,024 | 3,000 | 125 | gp3/gp3a or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

### 12 TiB Memory Systems
<a name="mem-12tb"></a>

Applicable Instance Types: **u-12tb1.112xlarge**, **u-12tb1.metal**, **u7i-12tb.224xlarge** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 14,700 | 12,700 | 2,000 | gp3a or io2a | Not required to meet targets. Consider striping to shorten data load, EBS snapshot and restore times. |  | 
| HANA Log | 500 | 3,000 | 500 | gp3a or io2a | Not Required |  | 
| HANA Shared | 1,024 | 3,000 | 125 | gp3/gp3a or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

### 16 TiB Memory Systems
<a name="mem-16tb"></a>

Applicable Instance Types: **u7in-16tb.224xlarge** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 19,700 | 14,600 | 2,000 | gp3a or io2a | Not required to meet targets. Consider striping to shorten data load, EBS snapshot and restore times. |  | 
| HANA Log | 500 | 3,000 | 500 | gp3a or io2a | Not Required |  | 
| HANA Shared | 1,024 | 3,000 | 125 | gp3/gp3a or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

### 18 TiB Memory Systems
<a name="mem-18tb"></a>

Applicable Instance Types: **u-18tb1.112xlarge**, **u-18tb1.metal** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 22,100 | 15,500 | 2,000 | gp3a or io2a | Not required to meet targets. Consider striping to shorten data load, EBS snapshot and restore times. |  | 
| HANA Log | 500 | 3,000 | 500 | gp3a or io2a | Not Required |  | 
| HANA Shared | 1,024 | 3,000 | 125 | gp3/gp3a or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

### 24 TiB Memory Systems
<a name="mem-24tb"></a>

Applicable Instance Types: **u7in-24tb.224xlarge**, **u-24tb1.112xlarge**, **u-24tb1.metal** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 29,500 | 18,300 | 2,000 | gp3a or io2a | Not required to meet targets. Consider striping to shorten data load, EBS snapshot and restore times. | io2a is recommended for 99.999% durability. | 
| HANA Log | 500 | 3,000 | 500 | gp3a or io2a | Not Required |  | 
| HANA Shared | 1,024 | 3,000 | 125 | gp3/gp3a or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

### 32 TiB Memory Systems
<a name="mem-32tb"></a>

Applicable Instance Types: **u7inh-32tb.480xlarge**, **u7in-32tb.224xlarge<sup>1</sup> ** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 39,300 | 21,900 | 4,000 | gp3a or io2a |  **gp3a/io2a**: 4 x 9,825 GiB. LVM Stripe Size 256 KB. Per Volume - 5,500 IOPS, 1,000 MB/s Throughput | The 4,000 MB/s throughput target needs at least 2 gp3a volumes, or 1 io2a volume. 4 volumes keep each volume smaller and shorten data load, EBS snapshot and restore times. io2a is recommended for 99.999% durability. | 
| HANA Log | 500 | 3,000 | 500 | gp3a or io2a | Not Required |  | 
| HANA Shared | 1,024 | 3,000 | 125 | gp3/gp3a or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

 <sup>1</sup> Supported only under RISE with SAP.

### 48 TiB Memory Systems
<a name="mem-48tb"></a>

Applicable Instance Types: **u8inh-48tb.516xlarge<sup>1</sup> ** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 or io2a |  |  | 
| HANA Data | 59,000 | 29,300 | 4,000 | gp3a or io2a |  **gp3a/io2a**: 4 x 14,750 GiB. LVM Stripe Size 256 KB. Per Volume - 7,400 IOPS, 1,000 MB/s Throughput | The 4,000 MB/s throughput target needs at least 2 gp3a volumes, or 1 io2a volume. 4 volumes keep each volume smaller and shorten data load, EBS snapshot and restore times. io2a is recommended for 99.999% durability. | 
| HANA Log | 500 | 3,000 | 500 | gp3a or io2a | Not Required |  | 
| HANA Shared | 1,024 | 3,000 | 125 | gp3/gp3a or io2a |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

 <sup>1</sup> Supported only under RISE with SAP.

## Suitable for Non-Production Use
<a name="_suitable_for_non_production_use"></a>

While not SAP-certified, these configurations are suitable for small non-production environments where cost optimization is a priority. Storage targets listed represent minimum requirements and can be increased to improve performance or meet SAP storage KPIs.

Sample layouts are provided for the following memory configurations:

Memory sizes: [64 GiB](#mem-64), [128 GiB](#mem-128) 

### 64 GiB Memory Systems
<a name="mem-64"></a>

Applicable Instance Types: **r8i.2xlarge**, **r7i.2xlarge**, **r6i.2xlarge**, **r5.2xlarge**, **r5b.2xlarge**, **r4.2xlarge<sup>1</sup> **, **r3.2xlarge<sup>1</sup> ** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 |  |  | 
| HANA Data | 100 | 3,000 | 125 | gp3 | Not required |  | 
| HANA Log | 50 | 3,000 | 125 | gp3 | Not required |  | 
| HANA Shared | 64 | 3,000 | 125 | gp3 |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

 <sup>1</sup> Xen instance types. We suggest migrating to a Nitro instance type.

### 128 GiB Memory Systems
<a name="mem-128"></a>

Applicable Instance Types: **r8i.4xlarge**, **x2iedn.xlarge**, **r7i.4xlarge**, **r6i.4xlarge**, **r5.4xlarge**, **r5b.4xlarge**, **x1e.xlarge**, **r4.4xlarge<sup>1</sup> **, **r3.4xlarge<sup>1</sup> ** 

Suggested Storage Configuration:


| System Configuration | Target Size (GiB) | Target IOPS | Target Throughput (MB/s) | Target Volume Type | Stripe Configuration | Comments | 
| --- | --- | --- | --- | --- | --- | --- | 
| Root/OS | 50 | 3,000 | 125 | gp3 |  |  | 
| SAP Binaries | 50 | 3,000 | 125 | gp3 |  |  | 
| HANA Data | 200 | 7,300 | 500 | gp3 | Not Required |  | 
| HANA Log | 100 | 3,000 | 300 | gp3 | Not Required |  | 
| HANA Shared | 128 | 3,000 | 125 | gp3 |  | For scale out, review formula or use EFS | 
| HANA Backup | - | - | - | st1/gp3a/efs |  | Optional and Workload Dependent. Review [HANA Backup](hana-storage-config-ebs.md#hana_backup)  | 

 <sup>1</sup> Xen instance types. We suggest migrating to a Nitro instance type.