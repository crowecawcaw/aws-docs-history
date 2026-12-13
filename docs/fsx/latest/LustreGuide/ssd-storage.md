

# Performance characteristics of SSD and HDD storage classes

The throughput that an FSx for Lustre file system provisioned with SSD or HDD storage class supports is proportional to its storage capacity. Amazon FSx for Lustre file systems scale to multiple TBps of throughput and millions of IOPS. Amazon FSx for Lustre also supports concurrent access to the same file or directory from thousands of compute instances. This access enables rapid data checkpointing from application memory to storage, which is a common technique in high performance computing (HPC). You can increase the amount of storage and throughput capacity as needed at any time after you create the file system. For more information, see [Managing storage capacity](managing-storage-capacity.md).

FSx for Lustre file systems provide burst read throughput using a network I/O credit mechanism to allocate network bandwidth based on average bandwidth utilization. The file systems accrue credits when their network bandwidth usage is below their baseline limits, and can use these credits when they perform network data transfers.

The following tables show performance that the FSx for Lustre deployment options using SSD and HDD storage classes are designed for.


**File system performance for SSD storage options**  

<table>
<thead>
  <tr><th>Deployment Type</th><th colspan="2"><b>Network throughput (MBps/TiB of storage provisioned)</b></th><th> <b>Network IOPS (IOPS/TiB of storage provisioned)</b></th><th> <b>Cache storage (GiB of RAM/TiB of storage provisioned)</b></th><th> <b>Disk latencies per file operation (milliseconds, P50)</b></th><th colspan="2"><b>Disk throughput (MBps/TiB of storage or SSD cache provisioned)</b></th></tr>
</thead>
<tbody>
  <tr><th><b></b></th><th><b>Baseline</b></th><th><b>Burst</b></th><th><b></b></th><th><b></b></th><th><b></b></th><th><b>Baseline</b></th><th><b>Burst</b></th></tr>
  <tr><th>SCRATCH_2</th><td>200</td><td>1300</td><td rowspan="5">Tens of thousands baseline<br />Hundreds of thousands burst</td><td>6.7</td><td rowspan="5">Metadata: sub-ms<br />Data: sub-ms</td><td>200 (read)<br />100 (write)</td><td>‐</td></tr>
  <tr><th>PERSISTENT-125</th><td>320</td><td>1300</td><td>3.4</td><td>125</td><td>500</td></tr>
  <tr><th>PERSISTENT-250</th><td>640</td><td>1300</td><td>6.8</td><td>250</td><td>500</td></tr>
  <tr><th>PERSISTENT-500</th><td>1300</td><td>‐</td><td>13.7</td><td>500</td><td>‐</td></tr>
  <tr><th>PERSISTENT-1000</th><td>2600</td><td>‐</td><td>27.3</td><td>1000</td><td>‐</td></tr>
</tbody>
</table>



**File system performance for HDD storage options**  

<table>
<thead>
  <tr><th>Deployment Type</th><th colspan="2"><b>Network throughput (MBps/TiB of storage or SSD cache provisioned)</b></th><th> <b>Network IOPS (IOPS/TiB of storage provisioned)</b></th><th><b>Cache storage (GiB of RAM/TiB of storage provisioned)</b></th><th><b>Disk latencies per file operation (milliseconds, P50) </b></th><th colspan="2"><b>Disk throughput (MBps/TiB of storage or SSD cache provisioned)</b></th></tr>
</thead>
<tbody>
  <tr><th><b></b></th><th><b>Baseline</b></th><th><b>Burst</b></th><th colspan="3"></th><th><b>Baseline</b></th><th><b>Burst</b></th></tr>
  <tr><th colspan="8">PERSISTENT-12</th></tr>
  <tr><th>HDD storage</th><td>40</td><td>375* </td><td rowspan="2">Tens of thousands baseline<br />Hundreds of thousands burst</td><td>0.4 memory</td><td>Metadata: sub-ms<br />Data: single-digit ms</td><td>12</td><td>80 (read)<br />50 (write)</td></tr>
  <tr><th>SSD read cache</th><td>200</td><td>1,900</td><td>200 SSD cache</td><td>Data: sub-ms</td><td>200</td><td>-</td></tr>
  <tr><th colspan="8"> PERSISTENT-40</th></tr>
  <tr><th>HDD storage</th><td>150</td><td>1,300* </td><td rowspan="2">Tens of thousands baseline<br />Hundreds of thousands burst</td><td>1.5</td><td>Metadata: sub-ms<br />Data: single-digit ms</td><td>40</td><td>250 (read)<br />150 (write)</td></tr>
  <tr><th>SSD read cache</th><td>750</td><td>6500</td><td>200 SSD cache</td><td>Data: sub-ms</td><td>200</td><td>-</td></tr>
</tbody>
</table>



**File system performance for previous generation SSD storage options**  

<table>
<thead>
  <tr><th>Deployment Type</th><th colspan="2"><b>Network throughput (MBps per TiB of storage provisioned)</b></th><th> <b>Network IOPS (IOPS per TiB of storage provisioned)</b></th><th> <b>Cache storage (GiB per TiB of storage provisioned)</b></th><th> <b>Disk latencies per file operation (milliseconds, P50)</b></th><th colspan="2"><b>Disk throughput (MBps per TiB of storage or SSD cache provisioned)</b></th></tr>
</thead>
<tbody>
  <tr><th><b></b></th><th><b>Baseline</b></th><th><b>Burst</b></th><th><b></b></th><th><b></b></th><th><b></b></th><th><b>Baseline</b></th><th><b>Burst</b></th></tr>
  <tr><th>PERSISTENT-50</th><td>250</td><td>1,300*</td><td rowspan="3">Tens of thousands baseline<br />Hundreds of thousands burst</td><td>2.2 RAM</td><td rowspan="3">Metadata: sub-ms<br />Data: sub-ms</td><td>50</td><td>240</td></tr>
  <tr><th>PERSISTENT-100</th><td>500</td><td>1,300*</td><td>4.4 RAM</td><td>100</td><td>240</td></tr>
  <tr><th>PERSISTENT-200</th><td>750</td><td>1,300*</td><td>8.8 RAM</td><td>200</td><td>240</td></tr>
</tbody>
</table>


**Note**  
\* Persistent file systems in the following AWS Regions provide network burst up to 530 MBps per TiB of storage: Africa (Cape Town), Asia Pacific (Hong Kong), Asia Pacific (Osaka), Asia Pacific (Singapore), Canada (Central), Europe (Frankfurt), Europe (London), Europe (Milan), Europe (Stockholm), Middle East (Bahrain), South America (São Paulo), China, and US West (Los Angeles).

## Example: Aggregate baseline and burst throughput
<a name="example-persistant-throughput"></a>

The following example illustrates how storage capacity and disk throughput impact file system performance.

A persistent file system with a storage capacity of 4.8 TiB and 50 MBps per TiB of throughput per unit of storage provides an aggregate baseline disk throughput of 240 MBps and a burst disk throughput of 1.152 GBps.

Regardless of file system size, Amazon FSx for Lustre provides consistent, sub-millisecond latencies for file operations.