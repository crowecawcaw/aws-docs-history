

# Quotas

Following, you can find out about quotas when working with Amazon FSx for NetApp ONTAP.

**Topics**
+ [Quotas that you can increase](#soft-limits)
+ [Resource quotas for each file system](#limits-ontap-resources-file-system)

## Quotas that you can increase
<a name="soft-limits"></a>

Following are the quotas for Amazon FSx for NetApp ONTAP for each AWS account, per AWS Region, that you can increase.



| Resource | Default | Description | 
| --- | --- | --- | 
| ONTAP file systems | 100 | The maximum number of Amazon FSx for NetApp ONTAP file systems that you can create in this account. | 
| ONTAP SSD storage capacity | 524,288 | The maximum amount of SSD storage capacity (in GiB) for all Amazon FSx for NetApp ONTAP file systems that you can have in this account. | 
| ONTAP throughput capacity | 10,240 | The maximum amount of throughput capacity (in MBps) for all Amazon FSx for NetApp ONTAP file systems that you can have in this account. | 
| ONTAP SSD IOPS | 1,000,000 | The maximum amount of SSD IOPS for all Amazon FSx for NetApp ONTAP file systems that you can have in this account. | 
| ONTAP backups | 10,000 | The maximum number of user-initiated volume backups for all Amazon FSx for NetApp ONTAP file systems that you can have in an AWS account. | 
| Amazon S3 access points | 10,000 | The maximum number of Amazon S3 access points for all supported data source types (e.g., FSx for NetApp ONTAP) that you can create per region in an AWS account. This is also maximum number of S3 access points that you can have attached to a single FSx for NetApp ONTAP file system or volume. This quota is an Amazon S3 service quota and adjustable using [Service Quotas](https://console.aws.amazon.com/servicequotas/home/services/s3/quotas/L-FAABEEBA). | 

**To request a quota increase**

1. Open the [AWS Support](https://console.aws.amazon.com/support/home#/) page, sign in if necessary, and then choose **Create case**.

1. For **Create case**, choose **Account and billing support**.

1. In the **Case details** panel make the following entries:
   + For **Type** choose **Account**.
   + For **Category** choose **Other Account Issues**.
   + For **Subject** enter **Amazon FSx for NetApp ONTAP service limit increase request**.
   + Provide a detailed **Description** of your request, including:
     + The FSx quota that you want increased, and the value you want it increased to, if known.
     + The reason why you are seeking the quota increase.
     + The file system ID and region for each file system you are requesting an increase for.

1. Provide your preferred **Contact options** and choose **Submit**.

## Resource quotas for each file system
<a name="limits-ontap-resources-file-system"></a>

The following table lists the quotas on Amazon FSx for NetApp ONTAP resources for each file system in an AWS Region.



| Resource | Limit per file system | 
| --- | --- | 
| Minimum SSD storage capacity | 1,024 GiB per high-availability (HA) pair | 
| Minimum SSD storage capacity for initiating a decrease operation | 1,126 GiB per HA pair | 
| Minimum SSD decrease percentage | 9% smaller than current capacity | 
| Maximum SSD storage capacity |  + Second-generation and third-generation Single-AZ file systems: 512 TiB per HA pair, up to 1 PiB<br />+ Second-generation and third-generation Multi-AZ file systems: 512 TiB<br />+ First-generation file systems: 192 TiB  | 
| Recommended maximum SSD utilization | 80% for optimal performance and tiering functionality | 
| Maximum SSD utilization for decrease operations | 80% before and after the decrease operation | 
| Maximum SSD IOPS | Third-generation file systems: <br />+  720,000 per HA pair (up to 12 pairs) for Single-AZ <br />+  720,000 total for Multi-AZ <br />Second-generation file systems: <br />+  200,000 per HA pair (up to 12 pairs) for Single-AZ <br />+  200,000 total for Multi-AZ <br />First-generation file systems:<br />+ 160,000 in US East (Ohio) Region, US East (N. Virginia) Region, US West (Oregon) Region, and Europe (Ireland)<br />+ 80,000 [ in all other AWS Regions where FSx for ONTAP is available](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/) | 
| Minimum throughput capacity | + Second-generation and third-generation file systems (1 HA pair): 384 MBps<br />+ Second-generation and third-generation file systems (2 or more HA pairs): 1,536 MBps per HA pair<br />+ First-generation file systems: 128 MBps | 
| Maximum throughput capacity | Third-generation file systems: <br />+  221,184 MBps<sup>1</sup> for Single-AZ <br />+  18,432 MBps for Multi-AZ <br />Second-generation file systems: <br />+  73,728 MBps<sup>2</sup> for Single-AZ <br />+  6,144 MBps for Multi-AZ <br />First-generation file systems: <br />+ 4,096 MBps<sup>3</sup> in US East (Ohio) Region, US East (N. Virginia) Region, US West (Oregon) Region, and Europe (Ireland)<br />+ 2,048 MBps [ in all other AWS Regions where FSx for ONTAP is available ](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/) | 
| Maximum number of volumes | + Second-generation and third-generation file systems (1 HA pair): 500<br />+ Second-generation and third-generation file systems (2 or more HA pairs): 1,000<br />+ First-generation file systems: 500<br />When using S3 access points with your file system:<br />+ Second-generation and third-generation file systems (1 HA pair): 491<br />+ Second-generation and third-generation file systems (2 or more HA pairs): 975 for 2 HA pairs (903 for 12 HA pairs)<br />+ First-generation file systems: 491 | 
| Maximum number of snapshots | 1,023 per volume4 | 
| Maximum number of backups | 4,091 per volume5 | 
| Maximum number of SVMs | Third-generation file systems with one HA pair and IPv4-only network type:<br />+  6 (384 MBps of throughput capacity) <br />+  6 (768 MBps of throughput capacity) <br />+  14 (1,536 MBps of throughput capacity) <br />+  14 (3,072 MBps of throughput capacity) <br />+  24 (6,144 MBps of throughput capacity) <br />+  24 (12,288 MBps of throughput capacity) <br />+  24 (18,432 MBps of throughput capacity) <br />Third-generation file systems with one HA pair and dual-stack network type:<br />+  6 (384 MBps of throughput capacity) <br />+  6 (768 MBps of throughput capacity) <br />+  11 (1,536 MBps of throughput capacity) <br />+  11 (3,072 MBps of throughput capacity) <br />+  11 (6,144 MBps of throughput capacity) <br />+  11 (12,288 MBps of throughput capacity) <br />+  11 (18,432 MBps of throughput capacity) <br />Second-generation file systems with one HA pair and IPv4-only network type:<br />+  6 (384 MBps of throughput capacity) <br />+  6 (768 MBps of throughput capacity) <br />+  14 (1,536 MBps of throughput capacity) <br />+  14 (3,072 MBps of throughput capacity) <br />+  24 (6,144 MBps of throughput capacity) <br />Second-generation file systems with one HA pair and dual-stack network type:<br />+  6 (384 MBps of throughput capacity) <br />+  6 (768 MBps of throughput capacity) <br />+  11 (1,536 MBps of throughput capacity) <br />+  11 (3,072 MBps of throughput capacity) <br />+  11 (6,144 MBps of throughput capacity) <br />Second-generation and third-generation file systems with 2–12 HA pairs and either IPv4-only or dual-stack network type:<br />+  11 <br />First-generation file systems with IPv4-only network type:<br />+  6 (128 MBps throughput capacity) <br />+  6 (256 MBps throughput capacity) <br />+  14 (512 MBps throughput capacity) <br />+  14 (1,024 MBps throughput capacity) <br />+  24 (2,048 MBps throughput capacity) <br />+  24 (4,096 MBps throughput capacity) <br />First-generation file systems with dual-stack network type:<br />+  6 (128 MBps throughput capacity) <br />+  6 (256 MBps throughput capacity) <br />+  11 (512 MBps throughput capacity) <br />+  11 (1,024 MBps throughput capacity) <br />+  11 (2,048 MBps throughput capacity) <br />+  11 (4,096 MBps throughput capacity)  | 
| Maximum number of tags | 50 | 
| Maximum retention period for automated backups | 90 days | 
| Maximum retention period for user-initiated backups | No retention limit | 
| Maximum number of routes supported per file system | 506 | 
| Maximum number of client connections per file server7 | 100,000 | 

**Note**  
<sup>1</sup> On a third-generation Single-AZ file system with 12 HA pairs (18,432 MBps per HA pair).  
<sup>2</sup> On a second-generation Single-AZ file system with 12 HA pairs (6,144 MBps per HA pair). For more information, see [Managing high-availability (HA) pairs](HA-pairs.md).   
<sup>3</sup> To provision 4 GBps of throughput capacity, your FSx for ONTAP first-generation file system requires a configuration of the maximum SSD IOPS (160,000) and a minimum of 5,120 GiB of SSD storage capacity in a supported AWS Region. For more information about which AWS Regions support 4,096 MBps of throughput capacity, see [Impact of throughput capacity on performance](performance.md#impact-throughput-cap-performance).  
<sup>4</sup> You can store up to 1,023 snapshots per volume at any point in time. Once you reach this limit, you must delete an existing snapshot before a new snapshot of your volume can be created.  
<sup>5</sup> You can store up to 4,091 backups per volume at any point in time. Once you reach this limit, you must delete an existing backup before a new backup of your volume can be created.  
<sup>6</sup> You can configure up to 50 routes per file system at any point in time. Once you reach this limit, you must delete an existing route before a new route can be configured. The number of routes your file system has is determined by the number of SVMs it has and the number of route tables associated with it. You can determine the existing number of routes to a file system using the following equation: (1 \+ number of SVMs in the file system) \* (route tables associated with the file system).  
<sup>7</sup> A client connection is defined as a single TCP connection to a given file server. There is one active file server per HA pair in a file system. A client can have multiple TCP connections to a file server. For example, if a client is using multipathing.