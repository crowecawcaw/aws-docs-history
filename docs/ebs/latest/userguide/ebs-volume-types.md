

# Amazon EBS volume types

Amazon EBS provides the following volume types, which differ in performance characteristics and price, so that you can tailor your storage performance and cost to the needs of your applications. 

**Important**  
There are several factors that can affect the performance of EBS volumes, such as instance configuration, I/O characteristics, and workload demand. To fully use the IOPS provisioned on an EBS volume, use [EBS–optimized instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-optimized.html). For more information about getting the most out of your EBS volumes, see [Amazon EBS volume performance](ebs-performance.md).

For more information about pricing, see [Amazon EBS Pricing](https://aws.amazon.com/ebs/pricing/).

**Volume types**
+ [Solid state drive (SSD) volumes](#vol-type-ssd)
+ [Hard disk drive (HDD) volumes](#vol-type-hdd)
+ [Previous generation volumes](#vol-type-prev)

## Solid state drive (SSD) volumes
<a name="vol-type-ssd"></a>

SSD-backed volumes are optimized for transactional workloads involving frequent read/write operations with small I/O size, where the dominant performance attribute is IOPS. SSD-backed volume types include **General Purpose SSD** (`gp3`, `gp3a`, and `gp2`) and **Provisioned IOPS SSD** (`io2a`, `io2`, and `io1`). Both volume type categories offer **Amazon EBS Adaptive Volumes** (`gp3a` and `io2a`), which charge only for the storage you use. You can provision volume sizes for future storage growth while paying only for the storage you actually use. For more information, see [Amazon EBS Adaptive Volumes](#ebs-adaptive-volumes).

### Amazon EBS Adaptive Volumes
<a name="ebs-adaptive-volumes"></a>

Amazon EBS Adaptive Volumes are SSD-backed volumes that charge only for the data you store, not for the full provisioned volume size. They're available in both the General Purpose SSD and Provisioned IOPS SSD categories, as General Purpose Adaptive SSD (`gp3a`) and Provisioned IOPS Adaptive SSD (`io2a`) volumes. You can set a volume size for the peak storage you need but pay only for the storage you use at any point in time. When you delete data and your operating system issues TRIM, Adaptive Volumes release the unused space and you no longer pay for the deleted data. Thus, your storage bill adjusts automatically as you add or delete data. Adaptive Volumes are a good fit for workloads whose storage needs fluctuate, are hard to predict, or would otherwise need large storage headroom. Examples include growing databases, log and analytics data, and development and test environments. You provision and pay for IOPS and throughput separately from storage, so you can scale performance independently of the volume size.

To monitor used storage, use the `VolumeConsumedBytes` Amazon CloudWatch metric. For more information, see [Amazon CloudWatch metrics for Amazon EBS](using_cloudwatch_ebs.md). TRIM is enabled by default on `gp3a` and `io2a` volumes. For more information, see [Amazon EBS volumes TRIM support](ebs-trim.md).

For more information about Adaptive Volumes, see [General Purpose Adaptive SSD (gp3a) volumes](general-purpose.md#gp3a-ebs-volume-type) and [Provisioned IOPS Adaptive SSD (io2a) volumes](provisioned-iops.md#io2a-ebs-volume-type).

**Considerations**  
Amazon EBS Adaptive Volumes have the following considerations:
+ With Adaptive Volumes, you will now see improved predictability across the following three data services: volume initialization, Elastic Volume modification, and snapshot creation. The time to complete each operation scales with how much data the operation moves, so identical data service operations are designed to complete in about the same time. This allows you to predict how long an operation takes and plan around it. While system load still influences timing, it is no longer the main variable. `io2a` delivers faster data services operations than `gp3a`. If you're migrating from `gp3` or `io2`, test against your workloads first to confirm it fits your data services needs.
+ Adaptive Volumes are available in all commercial AWS Regions and the AWS GovCloud (US) Regions.
+ Adaptive Volumes are not available in the Middle East (UAE) and Middle East (Bahrain) Regions. Adaptive Volumes are also not available in the AWS European Sovereign Cloud (Germany) Region, the Amazon Web Services China (Beijing) Region, operated by Sinnet, and the Amazon Web Services China (Ningxia) Region, operated by NWCD.
+ Adaptive Volumes are not supported on Outposts, Local Zones, or Wavelength.
+ You cannot configure Adaptive Volumes (`gp3a` and `io2a`) as Multi-AZ volumes.
+ You must still choose a provisioned size when you create an Adaptive Volume. The size sets the volume's maximum storage capacity, and it's the size that your operating system, file system, and applications see. You pay only for the storage that you use. Choose a size that covers your expected peak usage and your desired headroom. It is not recommended to always choose the maximum size allowed for the volume type. The size you choose also counts toward your Adaptive Volumes storage quota, so oversized volumes can use up your quota. If you need to increase your provisioned size in the future, you can do so by using Elastic Volumes. For more information, see [Quotas for Amazon EBS](ebs-resource-quotas.md).

The following is a summary of the use cases and characteristics of SSD-backed volumes.


<table>
<thead>
  <tr><th></th><th colspan="3"><a href="general-purpose.md">Amazon EBS General Purpose SSD volumes</a></th><th colspan="3"><a href="provisioned-iops.md">Amazon EBS Provisioned IOPS SSD volumes</a></th></tr>
</thead>
<tbody>
  <tr><td><b>Volume type</b></td><td><code>gp3a</code></td><td><code>gp3</code> <sup>6</sup></td><td><code>gp2</code></td><td><code>io2a</code></td><td><code>io2</code></td><td><code>io1</code></td></tr>
  <tr><td><b>Durability</b></td><td colspan="3">99.8% - 99.9% durability (0.1% - 0.2% annual failure rate)</td><td colspan="2">99.999% durability (0.001% annual failure rate)</td><td>99.8% - 99.9% durability (0.1% - 0.2% annual failure rate)</td></tr>
  <tr><td><b>Use cases</b></td><td> <ul><li>Medium-sized, single-instance databases</li><li>Low-latency interactive applications</li><li>Development and test environments</li></ul> </td><td colspan="2"> <ul><li>Virtual desktops</li><li>Boot volumes</li></ul> </td><td colspan="2">Workloads that require:<ul><li> Consistent sub-millisecond latency with average latency under 500 microseconds <sup>5</sup> </li><li> Sustained IOPS performance </li><li> More than 80,000 IOPS or 2,000 MiB/s of throughput </li></ul></td><td> <ul><li> Workloads that require sustained IOPS performance or more than 16,000 IOPS </li><li> I/O-intensive database workloads </li></ul> </td></tr>
  <tr><td><b>Volume size</b></td><td colspan="2">1 GiB - 64 TiB </td><td>1 GiB - 16 TiB </td><td colspan="2">4 GiB - 64 TiB </td><td>4 GiB - 16 TiB </td></tr>
  <tr><td><b>Max IOPS</b></td><td colspan="2">80,000 <sup>3</sup> (25.6 KiB I/O <sup>4</sup>)</td><td>16,000 (16 KiB I/O <sup>4</sup>)</td><td colspan="2">256,000 <sup>3</sup> (16 KiB I/O <sup>4</sup>) </td><td>64,000 (16 KiB I/O <sup>4</sup>)</td></tr>
  <tr><td><b>Max throughput</b></td><td colspan="2">2,000 MiB/s</td><td>250 MiB/s <sup>1</sup></td><td colspan="2">4,000 MiB/s</td><td>1,000 MiB/s <sup>2</sup></td></tr>
  <tr><td><b>Amazon EBS Multi-attach</b></td><td colspan="3">Not supported</td><td colspan="3">Supported</td></tr>
  <tr><td><b>TRIM</b></td><td colspan="6">Supported</td></tr>
  <tr><td><b>NVMe reservations</b></td><td colspan="3">Not supported</td><td colspan="3">Supported</td></tr>
  <tr><td><b>Boot volume</b></td><td colspan="6">Supported</td></tr>
</tbody>
</table>


<sup>1</sup> The throughput limit is between 128 MiB/s and 250 MiB/s, depending on the volume size. For more information, see [`gp2` volume performance](general-purpose.md#gp2-performance). Volumes created before **December 3, 2018** that have not been modified since creation might not reach full performance unless you [modify the volume](ebs-modify-volume.md).

<sup>2</sup> To achieve maximum throughput of 1,000 MiB/s, the volume must be provisioned with 64,000 IOPS and it must be attached to a [ Nitro-based instance](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-nitro-instances.html). Volumes created before **December 6, 2017** that have not been modified since creation might not reach full performance unless you [modify the volume](ebs-modify-volume.md).

<sup>3</sup> [ Nitro-based instances](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-nitro-instances.html) support volumes provisioned with up to 256,000 IOPS. Other instance types can be attached to volumes provisioned with up to 64,000 IOPS, but can achieve up to 32,000 IOPS.

<sup>4</sup> Represents the required I/O size to reach maximum IOPS within the volume's throughput limit.

<sup>5</sup> `io2` and `io2a` volumes are designed to deliver an average latency of under 500 microseconds for 16KiB I/O operations.

<sup>6</sup> On Outposts, gp3 volumes support sizes up to 16 TiB, IOPS up to 16,000, and throughput up to 1,000 MiB/s.

For more information about the SSD-backed volume types, see the following:
+ [Amazon EBS General Purpose SSD volumes](general-purpose.md)
+ [Amazon EBS Provisioned IOPS SSD volumes](provisioned-iops.md)

### Multi-AZ volumes
<a name="vol-type-maz"></a>

You can configure General Purpose SSD (gp3) and Provisioned IOPS SSD (io2) volumes as multi-AZ volumes for high availability and durability across two Availability Zones. The following table summarizes the characteristics of multi-AZ volumes.


<table>
<thead>
  <tr><th></th><th>gp3 Multi-AZ</th><th>io2 Multi-AZ</th></tr>
</thead>
<tbody>
  <tr><td><b>Durability</b></td><td>99.9999% (6 nines)</td><td>99.99999999% (10 nines)</td></tr>
  <tr><td><b>Latency</b></td><td>Single-digit millisecond <sup>1</sup></td><td>Sub-millisecond reads; writes add inter-AZ round trip <sup>1</sup></td></tr>
  <tr><td><b>Max IOPS</b></td><td>80,000 <sup>2</sup></td><td>256,000 <sup>2</sup></td></tr>
  <tr><td><b>Max throughput</b></td><td>2,000 MiB/s</td><td>4,000 MiB/s</td></tr>
  <tr><td><b>Volume size</b></td><td>1 GiB - 64 TiB</td><td>4 GiB - 64 TiB</td></tr>
  <tr><td><b>Use case</b></td><td colspan="2">Workloads that need high availability and durability across Availability Zones</td></tr>
  <tr><td><b>Multi-Attach</b></td><td colspan="2">Not supported</td></tr>
  <tr><td><b>NVMe reservations</b></td><td colspan="2">Not supported</td></tr>
  <tr><td><b>Boot volume</b></td><td colspan="2">Supported</td></tr>
</tbody>
</table>


<sup>1</sup> Read latency is comparable to the single-AZ equivalent. Because each write is synchronously replicated to the standby Availability Zone, the write latency of a multi-AZ volume is approximately the write latency of an equivalent single-AZ volume plus the network round trip between the active and standby Availability Zones and a small amount of replication overhead. To estimate the network round trip, use the inter-Availability Zone latency metric in [Infrastructure performance](https://docs.aws.amazon.com/network-manager/latest/infrastructure-performance/how-nmip-works.html) in the AWS Network Manager User Guide, which provides the P50 (median) round trip. Because this is a median, actual write latency can be higher. Before you use multi-AZ in production, benchmark it with a representative workload, and design your application to tolerate write latency above your benchmark results.

<sup>2</sup> A multi-AZ volume has a single provisioned IOPS value that applies to both reads and writes. Reads can reach the provisioned IOPS shown in the table. Because of the higher write latency, the maximum achievable write IOPS is approximately your application's queue depth divided by the multi-AZ write latency, and can't exceed the provisioned IOPS. We recommend that you benchmark with a representative workload to determine the achievable write IOPS for your configuration.

For more information, see [Amazon EBS Multi-AZ volumes](ebs-multi-az-volumes.md).

## Hard disk drive (HDD) volumes
<a name="vol-type-hdd"></a>

HDD-backed volumes are optimized for large streaming workloads where the dominant performance attribute is throughput. HDD volume types include ** Throughput Optimized HDD** and **Cold HDD**. The following is a summary of the use cases and characteristics of HDD-backed volumes.


<table>
<thead>
  <tr><th></th><th><a href="hdd-vols.md#EBSVolumeTypes_st1">Throughput Optimized HDD volumes</a></th><th><a href="hdd-vols.md#EBSVolumeTypes_sc1">Cold HDD volumes</a></th></tr>
</thead>
<tbody>
  <tr><td><b>Volume type</b></td><td><code>st1</code></td><td><code>sc1</code></td></tr>
  <tr><td><b>Durability</b></td><td colspan="2">99.8% - 99.9% durability (0.1% - 0.2% annual failure rate)</td></tr>
  <tr><td><b>Use cases</b></td><td> <ul><li> Big data </li><li> Data warehouses </li><li> Log processing </li></ul> </td><td> <ul><li> Throughput-oriented storage for data that is infrequently accessed </li><li> Scenarios where the lowest storage cost is important </li></ul> </td></tr>
  <tr><td><b>Volume size</b></td><td colspan="2">125 GiB - 16 TiB</td></tr>
  <tr><td><b>Max IOPS per volume</b> (1 MiB I/O)</td><td>500</td><td>250</td></tr>
  <tr><td><b>Max throughput per volume</b></td><td>500 MiB/s</td><td>250 MiB/s</td></tr>
  <tr><td><b>TRIM</b></td><td colspan="2">Supported</td></tr>
  <tr><td><b>Amazon EBS Multi-attach</b></td><td colspan="2">Not supported</td></tr>
  <tr><td><b>Boot volume</b></td><td colspan="2">Not supported</td></tr>
</tbody>
</table>


For more information about the Hard disk drives (HDD) volumes, see [Amazon EBS Throughput Optimized HDD and Cold HDD volumes](hdd-vols.md).

## Previous generation volumes
<a name="vol-type-prev"></a>

Magnetic (`standard`) volumes are previous generation volumes that are backed by magnetic drives. They are suited for workloads with small datasets where data is accessed infrequently and performance is not of primary importance. These volumes deliver approximately 100 IOPS on average, with burst capability of up to hundreds of IOPS, and they can range in size from 1 GiB to 1 TiB.

**Tip**  
Magnetic is a previous generation volume type. If you need higher performance or performance consistency than previous-generation volumes can provide, we recommend using one of the current generation volume types.

The following table describes previous-generation EBS volume types.


|  | Magnetic | 
| --- | --- | 
| Volume type | standard | 
| Use cases | Workloads where data is infrequently accessed | 
| Volume size | 1 GiB-1 TiB | 
| Max IOPS per volume | 40–200 | 
| Max throughput per volume | 40–90 MiB/s | 
| TRIM | Supported | 
| Boot volume | Supported | 