

# How FSx for OpenZFS file systems work with SSD storage

FSx for OpenZFS file systems that use the SSD (provisioned) storage class consist of a file server that clients communicate with and a set of disks attached to that file server. Each file server employs a fast, in-memory cache to enhance performance for the most frequently accessed data. In addition to the in-memory cache, Single-AZ 2 file systems also provide an additional Non-volatile Memory Express (NVMe) cache for storing up to terrabytes of frequently accessed data. FSx for OpenZFS utilizes the Adaptive Replacement Cache (ARC) and L2ARC that are built into the OpenZFS file system, which improves the portion of data access driven from the in-memory and NVMe caches.

When a client accesses data that's stored in either the in-memory or NVMe caches, the data is served directly to the requesting client as *network I/O*, without the file server needing to read it from disk. When a client accesses data that is not in either of these caches, it is read from disk as *disk I/O* and then served to the client as network I/O; data read from disk is also subject to the IOPS and bandwidth limits of the underlying disks.

FSx for OpenZFS file systems can serve network I/O about three times faster than disk I/O, which means that clients can drive greater throughput and IOPS with lower latencies for frequently accessed data in cache. The following diagram illustrates how data is accessed from an FSx for OpenZFS file system, with the NVMe cache applying to all Single-AZ 2 file systems.

![Diagram showing how data is accessed in an FSx for OpenZFS file system.](https://docs.aws.amazon.com/fsx/latest/OpenZFSGuide/images/zfs-data-access-nvme.png)


File-based workloads are typically spiky, characterized by short, intense periods of high I/O with plenty of idle time between bursts. To support spiky workloads, in addition to the *baseline* speeds that a file system can sustain 24/7, Amazon FSx provides the capability to *burst* to higher speeds for periods of time for both network I/O and disk I/O operations. Amazon FSx uses a network I/O credit mechanism to allocate throughput and IOPS based on average utilization — file systems accrue credits when their throughput and IOPS usage is below their baseline limits, and can use these credits when they perform I/O operations.

**Topics**
+ [Data access from cache](#data-access-memory-cache)
+ [Data access from disk](#data-access-disk)
+ [SSD IOPS and performance](#ssd-iops-disk-performance)

## Data access from cache
<a name="data-access-memory-cache"></a>

For read access directly from the in-memory ARC or NVMe L2ARC cache, performance is primarily defined by two components: the performance supported by the client-server network I/O connection, and the size of the cache. The following tables show the cached read performance, and amount of memory available for in-memory caching and other activities, for all Single-AZ 1, all Single-AZ 2, and Multi-AZ (HA) file systems, based on provisioned throughput capacity and AWS Region.

**Note**  
Single-AZ 1 (HA) and Single-AZ 2 (HA) file systems are only available in a certain subset of AWS Regions. For more information on which AWS Regions support Single-AZ 1 (HA) and Single-AZ 2 (HA) file systems, see [Availability by AWS Region](available-aws-regions.md).

### Single-AZ 1 (Africa (Cape Town), Middle East (UAE))
<a name="cached-read-table-saz1-1"></a>

<a name="performance-table-1"></a>
<table>
<thead>
  <tr><th>Provisioned throughput capacity (MBps)</th><th>Memory (GB)</th><th colspan="2">Maximum network throughput capacity (MBps)</th><th>Maximum number of client connections</th><th>Maximum network IOPS</th></tr>
</thead>
<tbody>
  <tr><th><b></b></th><th><b></b></th><th><b>Baseline</b></th><th><b>Burst</b></th><th><b></b></th><th><b></b></th></tr>
  <tr><th>64</th><td>8</td><td>97</td><td>1,562</td><td>4,096</td><td rowspan="3">Tens of thousands of IOPS</td></tr>
  <tr><th>128</th><td>16</td><td>195</td><td>1,562</td><td>8,192</td></tr>
  <tr><th>256</th><td>32</td><td>390</td><td>1,562</td><td>16,384</td></tr>
  <tr><th>512</th><td>64</td><td>781</td><td>1,562</td><td>32,768</td><td rowspan="4">Hundreds of thousands of IOPS</td></tr>
  <tr><th>1,024</th><td>128</td><td>1,562</td><td> – </td><td>32,768</td></tr>
  <tr><th>2,048</th><td>256</td><td>3,125</td><td> – </td><td>32,768</td></tr>
  <tr><th>3,072</th><td>384</td><td>4,687</td><td> – </td><td>32,768</td></tr>
  <tr><th>4,096</th><td>512</td><td>6,250</td><td> – </td><td>32,768</td><td>Up to 1 million IOPS</td></tr>
</tbody>
</table>


### Single-AZ 1 (All other AWS Regions)
<a name="cached-read-table-saz1-2"></a>

<a name="performance-table-2"></a>
<table>
<thead>
  <tr><th>Provisioned throughput capacity (MBps)</th><th>Memory (GB)</th><th colspan="2">Maximum network throughput capacity (MBps)</th><th>Maximum number of client connections</th><th>Maximum network IOPS</th></tr>
</thead>
<tbody>
  <tr><th><b></b></th><th><b></b></th><th><b>Baseline</b></th><th><b>Burst</b></th><th><b></b></th><th><b></b></th></tr>
  <tr><th>64</th><td>2</td><td>200</td><td>3,200</td><td>4,096</td><td rowspan="3">Tens of thousands of IOPS</td></tr>
  <tr><th>128</th><td>4</td><td>400</td><td>3,200</td><td>8,192</td></tr>
  <tr><th>256</th><td>8</td><td>800</td><td>3,200</td><td>16,384</td></tr>
  <tr><th>512</th><td>16</td><td>1,600</td><td>3,200</td><td>32,768</td><td rowspan="4">Hundreds of thousands of IOPS</td></tr>
  <tr><th>1,024</th><td>32</td><td>3,200</td><td> – </td><td>32,768</td></tr>
  <tr><th>2,048</th><td>64</td><td>6,400</td><td> – </td><td>32,768</td></tr>
  <tr><th>3,072</th><td>96</td><td>9,600</td><td> – </td><td>32,768</td></tr>
  <tr><th>4,096</th><td>128</td><td>12,800</td><td> – </td><td>32,768</td><td>1 million IOPS</td></tr>
</tbody>
</table>


### Single-AZ 2 (All AWS Regions)
<a name="cached-read-performace-saz2"></a>

<a name="performance-table-3"></a>
<table>
<thead>
  <tr><th>Provisioned throughput capacity (MBps)</th><th>Memory (GB)</th><th>NVMe L2ARC cache (GB)</th><th colspan="2">Network throughput capacity (MBps)</th><th>Maximum number of client connections</th><th>Maximum network IOPS</th></tr>
</thead>
<tbody>
  <tr><th><b></b></th><th><b></b></th><th><b></b></th><th><b>Baseline</b></th><th><b>Burst</b></th><th><b></b></th><th><b></b></th></tr>
  <tr><th>160</th><td>8</td><td>40</td><td>375</td><td>3,125</td><td>8,192</td><td rowspan="2">Tens of thousands of IOPS</td></tr>
  <tr><th>320</th><td>16</td><td>80</td><td>775</td><td>3,750</td><td>16,384</td></tr>
  <tr><th>640</th><td>32</td><td>160</td><td>1,550</td><td>5,000</td><td>32,768</td><td rowspan="4">Hundreds of thousands of IOPS</td></tr>
  <tr><th>1,280</th><td>64</td><td>320</td><td>3,125</td><td>6,250</td><td>32,768</td></tr>
  <tr><th>2,560</th><td>128</td><td>640</td><td>6,250</td><td> – </td><td>32,768</td></tr>
  <tr><th>3,840</th><td>192</td><td>960</td><td>9,375</td><td> – </td><td>32,768</td></tr>
  <tr><th>5,120</th><td>256</td><td>1,280</td><td>12,500</td><td> – </td><td>32,768</td><td rowspan="3">1+ million IOPS</td></tr>
  <tr><th>7,680</th><td>384</td><td>1,920</td><td>18,750</td><td> – </td><td>32,768</td></tr>
  <tr><th>10,240</th><td>512</td><td>2,560</td><td>21,000</td><td> – </td><td>32,768</td></tr>
</tbody>
</table>


### Multi-AZ (Africa (Cape Town), Middle East (UAE))
<a name="cached-read-performace-maz-1"></a>

<a name="performance-table-4"></a>
<table>
<thead>
  <tr><th>Provisioned throughput capacity (MBps)</th><th>Memory (GB)</th><th colspan="2">Network throughput capacity (MBps)</th><th>Maximum number of client connections</th><th>Maximum network IOPS</th></tr>
</thead>
<tbody>
  <tr><th><b></b></th><th><b></b></th><th><b>Baseline</b></th><th><b>Burst</b></th><th><b></b></th><th><b></b></th></tr>
  <tr><th>160</th><td>16</td><td>195</td><td>1,562</td><td>8,192</td><td rowspan="2">Tens of thousands of IOPS</td></tr>
  <tr><th>320</th><td>32</td><td>390</td><td>1,562</td><td>16,384</td></tr>
  <tr><th>640</th><td>64</td><td>781</td><td>1,562</td><td>32,768</td><td rowspan="4">Hundreds of thousands of IOPS</td></tr>
  <tr><th>1,280</th><td>128</td><td>1,562</td><td> – </td><td>32,768</td></tr>
  <tr><th>2,560</th><td>256</td><td>3,125</td><td> – </td><td>32,768</td></tr>
  <tr><th>3,840</th><td>384</td><td>4,687</td><td> – </td><td>32,768</td></tr>
  <tr><th>5,120</th><td>512</td><td>6,250</td><td> – </td><td>32,768</td><td>Up to 1 million IOPS</td></tr>
</tbody>
</table>


### Multi-AZ (US East (N. Virginia), US East (Ohio), US West (N. California), US West (Oregon), Europe (Ireland), Europe (Spain), Europe (Frankfurt), Europe (Stockholm), Europe (Zurich), Canada (Central), Asia Pacific (Mumbai), Asia Pacific (Tokyo), Asia Pacific (Seoul), Asia Pacific (Sydney), Asia Pacific (Singapore), AWS GovCloud (US-West))
<a name="cached-read-performace-maz-2"></a>

<a name="performance-table-5"></a>
<table>
<thead>
  <tr><th>Provisioned throughput capacity (MBps)</th><th>Memory (GB)</th><th colspan="2">Network throughput capacity (MBps)</th><th>Maximum number of client connections</th><th>Maximum network IOPS</th></tr>
</thead>
<tbody>
  <tr><th><b></b></th><th><b></b></th><th><b>Baseline</b></th><th><b>Burst</b></th><th><b></b></th><th><b></b></th></tr>
  <tr><th>160</th><td>8</td><td>375</td><td>3,125</td><td>8,192</td><td rowspan="2">Tens of thousands of IOPS</td></tr>
  <tr><th>320</th><td>16</td><td>775</td><td>3,750</td><td>16,384</td></tr>
  <tr><th>640</th><td>32</td><td>1,550</td><td>5,000</td><td>32,768</td><td rowspan="4">Hundreds of thousands of IOPS</td></tr>
  <tr><th>1,280</th><td>64</td><td>3,125</td><td>6,250</td><td>32,768</td></tr>
  <tr><th>2,560</th><td>128</td><td>6,250</td><td> – </td><td>32,768</td></tr>
  <tr><th>3,840</th><td>192</td><td>9,375</td><td> – </td><td>32,768</td></tr>
  <tr><th>5,120</th><td>256</td><td>12,500</td><td> – </td><td>32,768</td><td rowspan="3">1+ million IOPS</td></tr>
  <tr><th>7,680</th><td>384</td><td>18,750</td><td> – </td><td>32,768</td></tr>
  <tr><th>10,240</th><td>512</td><td>21,000</td><td> – </td><td>32,768</td></tr>
</tbody>
</table>


**Note**  
For Multi-AZ file systems created in Canada (Central) and Asia Pacific (Mumbai) prior to July 9th, 2024, refer to Table 6 for performance details.

### Multi-AZ (All other AWS Regions)
<a name="cached-read-performace-maz-3"></a>

<a name="performance-table-6"></a>
<table>
<thead>
  <tr><th>Provisioned throughput capacity (MBps)</th><th>Memory (GB)</th><th colspan="2">Network throughput capacity (MBps)</th><th>Maximum number of client connections</th><th>Maximum network IOPS</th></tr>
</thead>
<tbody>
  <tr><th><b></b></th><th><b></b></th><th><b>Baseline</b></th><th><b>Burst</b></th><th><b></b></th><th><b></b></th></tr>
  <tr><th>160</th><td>4</td><td>400</td><td>3,200</td><td>8,192</td><td rowspan="2">Tens of thousands of IOPS</td></tr>
  <tr><th>320</th><td>8</td><td>800</td><td>3,200</td><td>16,384</td></tr>
  <tr><th>640</th><td>16</td><td>1,600</td><td>3,400</td><td>32,768</td><td rowspan="4">Hundreds of thousands of IOPS</td></tr>
  <tr><th>1,280</th><td>32</td><td>3,200</td><td> – </td><td>32,768</td></tr>
  <tr><th>2,560</th><td>64</td><td>6,400</td><td> – </td><td>32,768</td></tr>
  <tr><th>3,840</th><td>96</td><td>9,600</td><td> – </td><td>32,768</td></tr>
  <tr><th>5,120</th><td>128</td><td>12,800</td><td> – </td><td>32,768</td><td>1+ million IOPS</td></tr>
</tbody>
</table>


## Data access from disk
<a name="data-access-disk"></a>

For read and write access from the disks attached to the file server, performance depends on the performance supported by the server’s disk I/O connection. Similar to data accessed from cache, the performance of this connection is determined by the provisioned throughput capacity of the file system, which is equivalent to the baseline throughput capacity of your file server.

### Single-AZ 1 (All AWS Regions)
<a name="disk-performance-table-saz1"></a>

<a name="performance-table-7"></a>
<table>
<thead>
  <tr><th>Provisioned throughput capacity (MBps)</th><th colspan="2">Maximum disk throughput capacity (MBps)</th><th colspan="2">Maximum disk IOPS</th></tr>
</thead>
<tbody>
  <tr><th><b></b></th><th><b>Baseline</b></th><th><b>Burst</b></th><th><b>Baseline</b></th><th><b>Burst</b></th></tr>
  <tr><th>64</th><td>64</td><td>1,024</td><td>2,500</td><td>40,000</td></tr>
  <tr><th>128</th><td>128</td><td>1,024</td><td>5,000</td><td>40,000</td></tr>
  <tr><th>256</th><td>256</td><td>1,024</td><td>10,000</td><td>40,000</td></tr>
  <tr><th>512</th><td>512</td><td>1,024</td><td>20,000</td><td>40,000</td></tr>
  <tr><th>1,024</th><td>1,024</td><td> – </td><td>40,000</td><td> – </td></tr>
  <tr><th>2,048</th><td>2,048</td><td> – </td><td>80,000</td><td> – </td></tr>
  <tr><th>3,072</th><td>3,072</td><td> – </td><td>120,000</td><td> – </td></tr>
  <tr><th>4,096</th><td>4,096</td><td> – </td><td>160,000</td><td> – </td></tr>
</tbody>
</table>


### Single-AZ 2 (All AWS Regions)
<a name="disk-performance-table-saz2"></a>

<a name="performance-table-8"></a>
<table>
<thead>
  <tr><th>Provisioned throughput capacity (MBps)</th><th colspan="2">Maximum disk throughput capacity (MBps)</th><th colspan="2">Maximum disk IOPS</th></tr>
</thead>
<tbody>
  <tr><th><b></b></th><th><b>Baseline</b></th><th><b>Burst</b></th><th><b>Baseline</b></th><th><b>Burst</b></th></tr>
  <tr><th>160</th><td>160</td><td>3,125</td><td>6,250</td><td>100,000</td></tr>
  <tr><th>320</th><td>320</td><td>3,125</td><td>12,500</td><td>100,000</td></tr>
  <tr><th>640</th><td>640</td><td>3,125</td><td>25,000</td><td>100,000</td></tr>
  <tr><th>1,280</th><td>1,280</td><td>3,125</td><td>50,000</td><td>100,000</td></tr>
  <tr><th>2,560</th><td>2,560</td><td> – </td><td>100,000</td><td> – </td></tr>
  <tr><th>3,840</th><td>3,840</td><td> – </td><td>150,000</td><td> – </td></tr>
  <tr><th>5,120</th><td>5,120</td><td> – </td><td>200,000</td><td> – </td></tr>
  <tr><th>7,680</th><td>7,680</td><td> – </td><td>300,000</td><td> – </td></tr>
  <tr><th>10,240</th><td>10,240*</td><td> – </td><td>400,000</td><td> – </td></tr>
</tbody>
</table>


### Multi-AZ (Africa (Cape Town), Middle East (UAE))
<a name="disk-performance-table-maz-1"></a>

<a name="performance-table-9"></a>
<table>
<thead>
  <tr><th>Provisioned throughput capacity (MBps)</th><th colspan="2">Maximum disk throughput capacity (MBps)*</th><th colspan="2">Maximum disk IOPS</th></tr>
</thead>
<tbody>
  <tr><th><b></b></th><th><b>Baseline</b></th><th><b>Burst</b></th><th><b>Baseline</b></th><th><b>Burst</b></th></tr>
  <tr><th>160</th><td>160</td><td>1,250</td><td>6,000</td><td>40,000</td></tr>
  <tr><th>320</th><td>320</td><td>1,250</td><td>12,000</td><td>40,000</td></tr>
  <tr><th>640</th><td>640</td><td>1,250</td><td>20,000</td><td>40,000</td></tr>
  <tr><th>1,280</th><td>1,280</td><td> – </td><td>40,000</td><td> – </td></tr>
  <tr><th>2,560</th><td>2,560</td><td> – </td><td>80,000</td><td> – </td></tr>
  <tr><th>3,840</th><td>3,840</td><td> – </td><td>120,000</td><td> – </td></tr>
  <tr><th>5,120</th><td>5,120</td><td> – </td><td>160,000</td><td> – </td></tr>
</tbody>
</table>


**Note**  
\*Deployment hardware differences in these regions may cause disk throughput capacity to vary by up to 5% from the values shown in this table.

### Multi-AZ (US East (N. Virginia), US East (Ohio), US West (N. California), US West (Oregon), Europe (Ireland), Europe (Spain), Europe (Frankfurt), Europe (Stockholm), Europe (Zurich), Canada (Central), Asia Pacific (Mumbai), Asia Pacific (Tokyo), Asia Pacific (Seoul), Asia Pacific (Sydney), Asia Pacific (Singapore), AWS GovCloud (US-West))
<a name="disk-performance-table-maz-2"></a>

<a name="performance-table-10"></a>
<table>
<thead>
  <tr><th>Provisioned throughput capacity (MBps)</th><th colspan="2">Maximum disk throughput capacity (MBps)</th><th colspan="2">Maximum disk IOPS</th></tr>
</thead>
<tbody>
  <tr><th><b></b></th><th><b>Baseline</b></th><th><b>Burst</b></th><th><b>Baseline</b></th><th><b>Burst</b></th></tr>
  <tr><th>160</th><td>160</td><td>3,125</td><td>6,250</td><td>100,000</td></tr>
  <tr><th>320</th><td>320</td><td>3,125</td><td>12,500</td><td>100,000</td></tr>
  <tr><th>640</th><td>640</td><td>3,125</td><td>25,000</td><td>100,000</td></tr>
  <tr><th>1,280</th><td>1,280</td><td>3,125</td><td>50,000</td><td>100,000</td></tr>
  <tr><th>2,560</th><td>2,560</td><td> – </td><td>100,000</td><td> – </td></tr>
  <tr><th>3,840</th><td>3,840</td><td> – </td><td>150,000</td><td> – </td></tr>
  <tr><th>5,120</th><td>5,120</td><td> – </td><td>200,000</td><td> – </td></tr>
  <tr><th>7,680</th><td>7,680</td><td> – </td><td>300,000</td><td> – </td></tr>
  <tr><th>10,240</th><td>10,240*</td><td> – </td><td>400,000</td><td> – </td></tr>
</tbody>
</table>


**Note**  
\*If you have a Multi-AZ (HA) file system with a throughput capacity of 10,240 MBps, performance will be limited to 7,500 MBps for write traffic only. Otherwise, for read traffic on all Multi-AZ (HA) file systems, read and write traffic on all Single-AZ file systems, and all other throughput capacity levels, your file system will support the performance limits shown in the table.

**Note**  
For Multi-AZ file systems created in Canada (Central) and Asia Pacific (Mumbai) prior to July 9th, 2024, refer to Table 11 for performance details.

### Multi-AZ (All other AWS Regions)
<a name="disk-performance-table-maz-3"></a>

<a name="performance-table-11"></a>
<table>
<thead>
  <tr><th>Provisioned throughput capacity (MBps)</th><th colspan="2">Maximum disk throughput capacity (MBps)*</th><th colspan="2">Maximum disk IOPS</th></tr>
</thead>
<tbody>
  <tr><th><b></b></th><th><b>Baseline</b></th><th><b>Burst</b></th><th><b>Baseline</b></th><th><b>Burst</b></th></tr>
  <tr><th>160</th><td>160</td><td>1,187</td><td>5,000</td><td>40,000</td></tr>
  <tr><th>320</th><td>320</td><td>1,187</td><td>10,000</td><td>40,000</td></tr>
  <tr><th>640</th><td>640</td><td>1,187</td><td>20,000</td><td>40,000</td></tr>
  <tr><th>1,280</th><td>1,280</td><td> – </td><td>40,000</td><td> – </td></tr>
  <tr><th>2,560</th><td>2,560</td><td> – </td><td>80,000</td><td> – </td></tr>
  <tr><th>3,840</th><td>3,840</td><td> – </td><td>120,000</td><td> – </td></tr>
  <tr><th>5,120</th><td>5,120</td><td> – </td><td>160,000</td><td> – </td></tr>
</tbody>
</table>


**Note**  
\*Deployment hardware differences in these regions may cause disk throughput capacity to vary by up to 5% from the values shown in this table.

The previous tables show your file system’s throughput capacity for uncompressed data. However, because data compression reduces the amount of data that needs to be transferred as disk I/O, you can often deliver higher levels of throughput for compressed data. For example, if your data is compressed to be 50% smaller (that is, a compression ratio of 2), then you can drive up to 2x the throughput than you could if the data were uncompressed. For more information, see [Data compression](performance.md#perf-data-compression).

## SSD IOPS and performance
<a name="ssd-iops-disk-performance"></a>

Data accessed from disk is also subject to the performance of those underlying disks, which is determined by the number of provisioned SSD IOPS configured on the file system. The maximum IOPS levels you can achieve are defined by the lower of either the maximum IOPS supported by your file server’s disk I/O connection, or the maximum SSD disk IOPS supported by your disks. In order to drive the maximum performance supported by the server-disk connection, you should configure your file system’s provisioned SSD IOPS to match the maximum IOPS in the table above.

If you select `Automatic` provisioned SSD IOPS, Amazon FSx will provision 3 IOPS per GB of storage capacity up to the maximum for your file system, which is the highest IOPS level supported by the disk I/O connection documented above. If you select `User-provisioned`, you can configure any level of SSD IOPS from the minimum of 3 IOPS per GB of storage, up to the maximum for your file system, as long as you don't exceed 1000 IOPS per GiB\*.

**Note**  
\*File systems in the following AWS Regions have a maximum IOPS to storage ratio of 50 IOPS per GiB: Africa (Cape Town), Asia Pacific (Hyderabad), Asia Pacific (Jakarta), Middle East (UAE), Middle East (Bahrain), Asia Pacific (Osaka), Europe (Milan), Europe (Paris), South America (São Paulo) Region, Israel (Tel Aviv), Asia Pacific (Hong Kong), Asia Pacific (Seoul), Asia Pacific (Mumbai), Canada (Central), Europe (Stockholm), and Europe (London).

The following graph illustrates the maximum IOPS for Single-AZ 1 (non-HA and HA), Single-AZ 2 (non-HA and HA), and Multi-AZ (HA) depending on storage capacity.

![Chart showing provisioned IOPS.](https://docs.aws.amazon.com/fsx/latest/OpenZFSGuide/images/updated-ssdiops-performance-graph.png)
