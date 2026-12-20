

# Data collection

## Discovery tool collection schedule
<a name="discovery-tool-scheduling"></a>

After your initial discovery collection, the discovery tool continues to run on a staggered schedule to avoid resource contention:
+ VMware discovery – every hour (at :00 UTC)
+ Hyper-V discovery – every hour (at :20 UTC)

The discovery tool also collects OS metrics through the following independent modules, each with its own staggered schedule:
+ Network metrics – every 15 seconds, might be less frequent for large environments
+ Server performance metrics – every 10 minutes (at :03, :13, :23, :33, :43, :53 UTC)
+ Storage performance metrics – every 10 minutes (at :07, :17, :27, :37, :47, :57 UTC)
+ Running processes – hourly (at :40 UTC)
+ Server provisioning data – daily (at 00:05 UTC)
+ Storage provisioning data – daily (at 00:35 UTC)
+ Network interfaces – daily (at 01:05 UTC)
+ SQL Server discovery – daily (at 03:05 UTC)
+ Oracle database discovery – daily (at 05:05 UTC)

You can independently start, stop, or trigger each OS metrics module by using **Collect data now**.

To manually run a collection, from the **Actions** menu choose:
+ **Start** – Enables the discovery module.
+ **Stop** – Disables the discovery module.
+ **Collect data now** – Runs the module right away for all servers, instead of waiting for the next scheduled round. Use this option, for example, after you make a change in your network. To run modules for selected servers only, see [Server collection statuses](#discovery-tool-inventory-statuses).

These actions apply per module. You can control OS metrics modules individually.

A module also runs right away when you start it. For what each module status means, see [Collection module statuses](#discovery-tool-collection-modules).

### OS data collection attempts
<a name="discovery-tool-os-collection-attempts"></a>

When a new server is discovered, the discovery tool tries each configured credential against each of the server's addresses, in this order: its primary IP address, its other IPv4 addresses, and then its DNS name. It skips link-local addresses and other addresses that it can't route to. For Kerberos credentials, it tries the DNS name first. An address that worked before is tried ahead of all the others. After the discovery tool finds a valid credential, it continues to use that credential unless you add a new credential.

If the discovery tool can't connect to a server, it waits before it tries that server again: 3 minutes, then 30 minutes, then 2 hours, and then 6 hours. After four failed attempts, the discovery tool continues to try all configured credentials once every 6 hours. This wait applies to network connections discovery, the OS metrics modules (running processes, server performance, storage performance, server provisioning, storage provisioning, and network interfaces discovery), and the OS-level step of SQL Server and Oracle discovery. For what the server shows in the meantime and what ends the wait, see [Server collection statuses](#discovery-tool-inventory-statuses).

## Collection module statuses
<a name="discovery-tool-collection-modules"></a>

On the dashboard, the **Collection modules** table shows a **Module status** and a **Collection status** for each module. When a module is **Enabled**, its collection status shows what the module is doing now. Otherwise, the collection status repeats the module status.


| Module status | Collection status | Meaning | 
| --- | --- | --- | 
| Disabled | Disabled | The module is stopped. | 
| Pending setup | Pending setup | The module has nothing to run against yet. This status shows whether or not the module is started. VMware discovery needs a vCenter. Hyper-V discovery needs a Hyper-V host. Oracle discovery needs an Oracle database credential or any OS access credential. SQL Server discovery needs a SQL Server credential or any OS access credential. Every other module needs any OS access credential. | 
| Enabled | In progress | A scheduled round or a Collect data now round is running. | 
| Enabled | Scheduled | The module is waiting for its next round. This status doesn't indicate collection results. It also shows after a round in which some servers failed. | 

**Enabled** means that the module is started and has enough setup to run. It doesn't mean that every server can be collected, or that anything was found. To see each server's result, check the module's status column on the **Discovered inventory** page. For what each server status means, see [Server collection statuses](#discovery-tool-inventory-statuses).

When private address collection is started, the network connections module shows **Enabled · Private Address on**. For more information, see [Private address network collection](#discovery-tool-private-address-collection).

Each category row sums up its modules, for example **3 modules (1 needs setup)** and **1 pending, 2 scheduled**. In these summaries, *pending* means **Pending setup**.

For when each module runs, see [Discovery tool collection schedule](#discovery-tool-scheduling).

## How average, p95, and peak statistics are calculated
<a name="discovery-tool-statistics-basis"></a>

This section describes the average (`_avg`), 95th percentile (`_p95`), and peak (`_peak`) statistics in the *OS-collected* performance data: the columns in `server_performance_metrics.csv` and `server_storage_performance.csv`, and the `disk_*` statistic columns in `server_inventory.csv`. The VMware performance values in `vmware_data_full.json` (for example, `avg_cpu_usage_pct_dec` and `avg_ram_usage_pct_dec`) are averaged on a different basis. They have average, minimum, and maximum values, but no 95th percentile value. The Hyper-V performance values in `hyperv_data_full.json` are point-in-time values from the latest collection round.

**Window** – The statistics cover the entire export date range: the range you select at export time, up to the 30-day retention limit, or the tool's uptime if it is shorter.

**Sampling** – The discovery tool records one sample per metric per collection cycle. CPU, memory, and network samples come from the server performance module, and disk IOPS and throughput samples come from the storage performance module. Both modules run every 10 minutes, which is about 144 samples per metric per day, or about 4,320 over 30 days. For the full schedule, see [Discovery tool collection schedule](#discovery-tool-scheduling).

**Computation** – Samples accumulate each day during collection. At export, all samples in the selected window are pooled, and the statistics are computed over that full set:
+ **Average** – the mean of the pooled samples.
+ **p95** – the 95th percentile, computed with the inclusive method (equivalent to the Excel `PERCENTILE.INC` function). It never exceeds the maximum sample observed.
+ **Peak** – for CPU, memory, network, and the per-volume rows in `server_storage_performance.csv`, the peak is the highest single sample observed. For the server-level `disk_*` columns in `server_inventory.csv`, the peak is the sum of each volume's peak.

The discovery tool computes the statistics from all samples in the window. A shorter window contains fewer samples. A 2-day export therefore produces different average and p95 values than a 30-day export.

## Discovered inventory
<a name="discovery-tool-inventory"></a>

After you configure a discovery source, the source's **Discovered VMs** value in the **Discovery source status** table on the dashboard begins to increment. The source's module shows **Enabled** in the **Collection modules** table. For what each module status means, see [Collection module statuses](#discovery-tool-collection-modules). The inventory page shows servers from all configured sources: VMware VMs, Hyper-V VMs, and imported servers. Each server shows its source and collection status for each module. For what each server status means, see [Server collection statuses](#discovery-tool-inventory-statuses).

Go to the **Discovered inventory** page to see the servers that the discovery tool has found. From this page, choose **Download data** to download a ZIP file (`discovery_tool_export.zip`) that contains up to 30 days of collected data, including server inventory, performance utilization data, database information, and server-to-server communication information.

You can download the ZIP file while the discovery tool continues to work, and obtain partial results. Upload this file to [Migration assessment ](https://docs.aws.amazon.com/transform/latest/userguide/transform-app-assessments.html)to obtain a business case for migration.

### Server collection statuses
<a name="discovery-tool-inventory-statuses"></a>

The **Discovered inventory** table has one status column for each module that connects to your servers: **SQL Server collection**, **Oracle collection**, **Network status**, **Server perf status**, **Storage perf status**, **Server prov status**, **Storage prov status**, **Net interfaces status**, and **Running procs status**. All of them are shown by default. To choose columns, open **Preferences** and go to **Columns**. Your browser saves your choices.

Each cell shows one module's result for one server:


| Status | Meaning | 
| --- | --- | 
| Success | The module collected data from the server. | 
| Warning | The module collected data, but with a problem. Choose the cell to see the message. | 
| Error | The module couldn't collect from the server. Choose the cell to see each credential, address, and error message. In the performance, provisioning, network interfaces, and running processes columns, a server where no data was found also shows Error. | 
| Missing credential | The server has no credential that this module can use. For example, SQL Server's OS-level detection needs a WinRM credential, so a Windows server with only SSH or SNMP credentials, and no working SQL Server credential, shows this status. | 
| No database found | SQL Server or Oracle collection checked the server and found no database. | 
| No network data found | Network collection checked the server and found no network data. | 
| OS not supported | The module doesn't apply to the server's operating system, for example SQL Server collection on a Linux server. | 
| Not started | The module hasn't run for this server yet. Statuses also return to Not started when the discovery tool service restarts, for example after an update or a host reboot, until each module runs again. | 
| Skipped (in backoff) | The module skipped this server in this round, usually because of the retry wait (see [When statuses change](#discovery-tool-inventory-when-statuses-change)). | 
| Skipped (PowerShell transcription), Skipped (PowerShell transcription unverified) | The discovery tool skipped this Windows server because of PowerShell transcription. For more information, see [Set up WinRM and WMI](discovery-tool-configure.md#discovery-tool-winrm-setup). | 

The **Servers with discovered databases** count includes each server whose SQL Server or Oracle status is **Success** or **Warning**.

#### Servers with errors
<a name="discovery-tool-inventory-servers-with-errors"></a>

A server is counted under **Servers with errors** when any of its module status columns shows **Error**. The server can still show **Success** in other columns. Choosing the count lists these servers, but doesn't change which columns are shown.

1. Choose the **Servers with errors** count.

1. Open **Preferences**, go to **Columns**, and turn on all status columns.

1. Choose an **Error** cell to see each credential, address, and error message.

The **Skipped servers** count includes each server where any module status column shows **Skipped (in backoff)**, **Skipped (PowerShell transcription)**, or **Skipped (PowerShell transcription unverified)**. Choosing the count lists these servers.

To see every server's errors at once, choose **Download logs** in the **Discovery source status** table on the dashboard. The ZIP file includes `collection_status.json`, which lists every server with its status for each module, and the error message for each credential and address. For problems with an export, see `export_summary.json` in the export ZIP file instead. For more information, see [Understanding the export summary](#discovery-tool-export-summary).

#### When statuses change
<a name="discovery-tool-inventory-when-statuses-change"></a>

A server's status for a module changes only when that module runs again. Some modules run once a day, so a server that you fixed can stay under **Servers with errors** until then. For when each module runs, and how starting a module runs it right away, see [Discovery tool collection schedule](#discovery-tool-scheduling).

If the discovery tool can't connect to a server, it waits before it tries that server again: 3 minutes, then 30 minutes, then 2 hours, and then every 6 hours. In between, the server keeps its last status, usually **Error**, or shows **Skipped (in backoff)**. The wait applies even to modules that run more often. Network connections discovery has its own wait. The OS metrics modules (running processes, server performance, storage performance, server provisioning, storage provisioning, and network interfaces discovery) and the OS-level step of SQL Server and Oracle discovery share one wait for each server, so a connection failure in one of these modules also delays the others for that server. Database credential connections don't wait, so a corrected database credential is used on that module's next run.

The discovery tool tries a server again without waiting when you do any of the following:
+ Select the server and choose **Collect data now**.
+ Add or change an OS access credential. This applies to servers whose operating system matches the credential. Servers whose operating system is still unknown keep waiting.
+ Assign a different credential to the server with **Manage access credential**.

Restarting the discovery tool service also ends every wait.

#### Collect data now
<a name="discovery-tool-inventory-collect-data-now"></a>

To recheck servers after you fix a problem, select them and choose **Collect data now**. This runs SQL Server, Oracle, network connections, and the six OS metrics modules (running processes, server performance, storage performance, server provisioning, storage provisioning, and network interfaces discovery) again right away for the selected servers. VMware and Hyper-V discovery don't run again. A module that's already running isn't started again, and the notification names it.

**Note**  
The **Hostname / IP** column keeps the address that the discovery tool first saw for a VM. That address can be missing or an IPv6 link-local address. Collection and exports use the VM's current address. `collection_status.json` shows the same address as the column.

### Export options
<a name="discovery-tool-export-options"></a>

When exporting data, you can customize the export with the following options:

**Date range**

Select a start date and end date to export only data collected within that time period. Both dates are inclusive. The maximum date range is 30 days.

**Note**  
The discovery tool stores up to 30 days of collected data. If you need data spanning more than 30 days, run incremental exports every 30 days to capture all data.

**Module selection**

Choose which data modules to include in the export. You can export all modules or select specific ones:


| Module | Description | 
| --- | --- | 
| VMware data | Virtual machine inventory from vCenter servers | 
| Hyper-V data | Virtual machine inventory from Hyper-V hosts | 
| Network data | Network connections between servers | 
| Server inventory | Server hardware and OS information | 
| Server performance metrics | CPU, memory, and network utilization | 
| Server storage performance | Disk IOPS and throughput | 
| Storage config | Disk and volume configuration | 
| Network interfaces | Network adapter details | 
| Process metrics | Running processes | 
| SQL Server data | SQL Server database inventory | 
| Oracle Database data | Oracle database inventory – CDBs, PDBs, features, options, and components | 

If you don't select any modules, the discovery tool exports all available data.

#### Understanding the export summary
<a name="discovery-tool-export-summary"></a>

Every export ZIP includes an `export_summary.json` file at its root that records the result of the export. Use it to confirm that an export completed, or to find what went wrong when it didn't. In the rare case that the summary can't be written, the file contains only an `overall_status` of `unknown` and an error, or is missing. Otherwise, the file includes the following:
+ `overall_status` – one of the following:
  + `complete` – no module had errors, and the export had no other errors.
  + `partial` – at least one module had errors or failed, or the export had an error that isn't tied to one module. The export can still contain files. Some of them might have column headers but no rows.
  + `failed` – no data files were written, because of errors.
+ `start_date` and `end_date` – the date range that the export covered.
+ `modules` – one entry for each module that you exported. Each entry has a `status` and an `errors` list. Each error gives a `reason`, and when it applies to one server or day, the `server_id` and `date`. The OS metrics and network modules also include counts of what was exported, such as servers, devices, processes, or connections. A module's `status` is one of the following:
  + `complete` – the module had no errors.
  + `partial` – the module had errors, even if it exported no rows.
  + `failed` – the module's export stopped with an error. The reason is in its `errors` list.
+ `errors` – problems with the export as a whole that aren't tied to one module.

If `overall_status` is `partial` or `failed`, look for the modules whose `status` isn't `complete`, and read their errors to see which servers, dates, or data types were affected and why.

##### Network connection limits
<a name="discovery-tool-export-network-limits"></a>

Network connections have two limits that `export_summary.json` doesn't report. When either limit is reached, the network module and `overall_status` can still be `complete`, even though some connections are missing.
+ **Export limit** – An export includes at most 5,000,000 unique network connections. The discovery tool reads the newest days of the date range first. When the limit is reached, new connections from the older days aren't included.
+ **Collection limit** – Each day, the discovery tool keeps at most 5,000,000 distinct network connections. When private address collection is started, it keeps another 5,000,000 connections with private addresses. A day here is the appliance's local date, not a UTC day of the export date range. Connections past the limit aren't stored, so no export includes them.

To check whether a limit dropped connections, choose **Download logs** in the **Discovery source status** table on the dashboard, and search `app.log` in the ZIP file. The log records connections dropped by the collection limit and by the export limit. To export fewer connections, choose a shorter date range.

### Data points collected
<a name="discovery-tool-data-points"></a>

The discovery tool gathers comprehensive data across VMware, Hyper-V, OS metrics, database, and network components. The following sections detail the specific data points collected for each component.

#### VMware data collection
<a name="discovery-tool-vmware-data"></a>

This table describes the VMware virtual machine information collected by the discovery tool:


| Name | Type | Category | Sample value | 
| --- | --- | --- | --- | 
| vm\_name | String | VM Info | "w2k22-snmpd-v2-en-us-mssql-2022-testcase4-1" | 
| vm\_id | String | VM Info | "vm-30920" | 
| vm\_uuid | String | VM Info | "4201ecf8-cc44-ee7e-01da-34dfb2acf6c0" | 
| powerstate | String | VM Info | "poweredOn" | 
| host | String | VM Info | "esxi-70-node1.testlab.local" | 
| primary\_ip\_address | String | VM Info | "192.168.0.52" | 
| cpus | Integer | VM Info | 2 | 
| memory | Integer | VM Info | 4096 | 
| total\_disk\_capacity\_mib | Integer | VM Info | 32768 | 
| os\_according\_to\_the\_configuration\_file | String | VM Info | "Microsoft Windows Server 2016 or later (64-bit)" | 
| max\_cpu\_usage\_pct\_dec | Float | VM Performance | 79.33 | 
| avg\_cpu\_usage\_pct\_dec | Float | VM Performance | 45.06 | 
| max\_ram\_usage\_pct\_dec | Float | VM Performance | 63.99 | 
| avg\_ram\_usage\_pct\_dec | Float | VM Performance | 29.27 | 

#### Hyper-V data collection
<a name="discovery-tool-hyperv-data"></a>

This table describes the Hyper-V virtual machine information collected by the discovery tool:


| Name | Type | Category | Sample value | 
| --- | --- | --- | --- | 
| vm\_name | String | VM Info | "win2022-hyperv-test-01" | 
| vm\_id | String | VM Info | "a1b2c3d4-e5f6-7890-abcd-ef1234567890" | 
| powerstate | String | VM Info | "Running" | 
| cpus | Integer | VM Info | 4 | 
| memory\_mb | Integer | VM Info | 8192 | 
| disk\_paths | String | Disk | "C:\\\\VMs\\\\disk1.vhdx" | 
| disk\_size\_gb | Float | Disk | 127.0 | 
| network\_adapters | String | Network | "00:15:5D:01:02:03" | 
| ip\_addresses | String | Network | "10.0.1.50" | 
| host\_name | String | Host | "hyperv-host-01.example.com" | 
| host\_os\_version | String | Host | "Windows Server 2022 Datacenter" | 
| cluster\_name | String | Host | "FailoverCluster01" | 
| hypervisor | String | VM Info | "Hyper-V" | 

#### Imported server data
<a name="discovery-tool-bare-metal-data"></a>

Imported servers are not auto-discovered. They are imported through a CSV file. The discovery tool does not collect hypervisor-level data for imported servers. Instead, it collects database, network, and OS metrics data by using the OS credentials associated with each server during import.

## Discovery tool's OS-related data
<a name="discovery-tool-os-data"></a>

The discovery tool collects server inventory, performance, storage, network interface, and process data through SSH (Linux) and WinRM (Windows). The following tables describe the data points collected.

### Server inventory (server\_inventory.csv)
<a name="discovery-tool-os-server-inventory"></a>

Combines server provisioning (hardware and OS configuration) with aggregated storage performance. Collected every 24 hours.

Disk throughput columns end in `_mibps` and are reported in mebibytes per second (MiBps). The `_p95` columns hold the 95th percentile of the samples in the export window.


| Name | Type | Category | Sample value | 
| --- | --- | --- | --- | 
| server\_id | String | Server Info | "vm-web-server-01" | 
| server\_name | String | Server Info | "web-server-01" | 
| resource\_type | String | Server Info | "virtual\_machine" | 
| power\_state | String | Server Info | "Running" | 
| os\_type | String | Server Info | "Linux" | 
| os\_name | String | Server Info | "Amazon Linux" | 
| os\_version | String | Server Info | "2023" | 
| primary\_hostname | String | Server Info | "web-server-01.example.com" | 
| primary\_ip\_address | String | Server Info | "10.0.2.101" | 
| netmask | String | Server Info | "255.255.255.0" | 
| total\_num\_network\_cards | Integer | Server Info | 2 | 
| total\_num\_disks | Integer | Server Info | 1 | 
| cpu\_count | Integer | Server Info | 4 | 
| total\_memory\_gb | Float | Server Info | 15.88 | 
| server\_uuid | String | Server Info | "4201ecf8-cc44-ee7e-01da-34dfb2acf6c0" | 
| smbios\_uuid | String | Server Info | "4201ecf8-cc44-ee7e-01da-34dfb2acf6c0" | 
| cluster\_name | String | Server Info | "production-cluster-01" | 
| hypervisor\_object\_id | String | Server Info | "vm-30920" | 
| hypervisor\_type | String | Server Info | "VMware" | 
| hypervisor\_version | String | Server Info | "8.0.0" | 
| hypervisor\_hostname | String | Server Info | "esxi-node1.example.com" | 
| hypervisor\_host\_id | String | Server Info | "host-1234" | 
| hypervisor\_id | String | Server Info | "4201ecf8-cc44-ee7e-01da-34dfb2acf6c0" | 
| disk\_read\_iops\_avg | Float | Storage Performance | 12.5 | 
| disk\_read\_iops\_p95 | Float | Storage Performance | 198.0 | 
| disk\_read\_iops\_peak | Float | Storage Performance | 245.0 | 
| disk\_write\_iops\_avg | Float | Storage Performance | 8.3 | 
| disk\_write\_iops\_p95 | Float | Storage Performance | 142.0 | 
| disk\_write\_iops\_peak | Float | Storage Performance | 180.0 | 
| disk\_total\_iops\_avg | Float | Storage Performance | 20.8 | 
| disk\_total\_iops\_p95 | Float | Storage Performance | 340.0 | 
| disk\_total\_iops\_peak | Float | Storage Performance | 425.0 | 
| disk\_read\_throughput\_avg\_mibps | Float | Storage Performance | 1.2 | 
| disk\_read\_throughput\_p95\_mibps | Float | Storage Performance | 19.8 | 
| disk\_read\_throughput\_peak\_mibps | Float | Storage Performance | 24.5 | 
| disk\_write\_throughput\_avg\_mibps | Float | Storage Performance | 0.8 | 
| disk\_write\_throughput\_p95\_mibps | Float | Storage Performance | 14.2 | 
| disk\_write\_throughput\_peak\_mibps | Float | Storage Performance | 18.0 | 
| disk\_total\_throughput\_avg\_mibps | Float | Storage Performance | 2.0 | 
| disk\_total\_throughput\_p95\_mibps | Float | Storage Performance | 34.0 | 
| disk\_total\_throughput\_peak\_mibps | Float | Storage Performance | 42.5 | 

### Server performance metrics (server\_performance\_metrics.csv)
<a name="discovery-tool-os-server-performance"></a>

CPU, memory, and network throughput utilization. Sampled every 10 minutes, aggregated over 30 days.

The `_p95` columns hold the 95th percentile of the samples in the export window. Network throughput columns end in `_mbps` and are reported in megabits per second (Mbps).


| Name | Type | Category | Sample value | 
| --- | --- | --- | --- | 
| server\_id | String | Server Info | "vm-web-server-01" | 
| data\_source | String | Server Info | "OS" | 
| cpu\_utilization\_avg\_pct | Float | CPU | 45.06 | 
| cpu\_utilization\_p95\_pct | Float | CPU | 72.14 | 
| cpu\_utilization\_peak\_pct | Float | CPU | 79.33 | 
| cpu\_count | Integer | CPU | 4 | 
| memory\_total\_gb | Float | Memory | 15.88 | 
| memory\_utilization\_avg\_pct | Float | Memory | 29.27 | 
| memory\_utilization\_p95\_pct | Float | Memory | 58.42 | 
| memory\_utilization\_peak\_pct | Float | Memory | 63.99 | 
| network\_in\_avg\_mbps | Float | Network | 0.52 | 
| network\_in\_p95\_mbps | Float | Network | 9.84 | 
| network\_in\_peak\_mbps | Float | Network | 12.3 | 
| network\_out\_avg\_mbps | Float | Network | 0.31 | 
| network\_out\_p95\_mbps | Float | Network | 6.95 | 
| network\_out\_peak\_mbps | Float | Network | 8.7 | 
| network\_total\_avg\_mbps | Float | Network | 0.83 | 
| network\_total\_p95\_mbps | Float | Network | 16.79 | 
| network\_total\_peak\_mbps | Float | Network | 21.0 | 

### Storage performance (server\_storage\_performance.csv)
<a name="discovery-tool-os-storage-performance"></a>

Per-volume disk I/O and space utilization. Sampled every 10 minutes, aggregated over 30 days.

Disk throughput columns end in `_mibps` and are reported in mebibytes per second (MiBps). The `_p95` columns hold the 95th percentile of the samples in the export window.

On Windows, each row is one physical disk. With a local administrator account, a disk with several volumes lists their mount points in `disk_mount_point`, separated by `|`, with lettered volumes first, for example `D:|E:` or `C:|C:\SQLData`. The `file_system` column lists each distinct file system once, separated by `|`, so it doesn't line up with `disk_mount_point`. For example, two NTFS volumes give `D:|E:` and `NTFS`. Don't pair the two columns' values by position. The capacity columns hold the sum of the volumes. A volume without a drive letter or folder mount point appears as its volume GUID path.

For Linux disks under LVM or LUKS, the discovery tool maps each disk through LVM logical volumes and LUKS (dm-crypt) encrypted volumes to the file systems on it.
+ The row reports the mount point of the largest file system on the disk, and the capacity columns hold the sum of every file system on the disk. For example, on a default Red Hat Enterprise Linux layout, `sda` reports `/` instead of `/boot` when `/` is its largest file system.
+ When a logical volume spans several disks, each disk's row holds that disk's share of the file system's capacity. The same mount point can appear on several rows for one server. To get a file system's total, add up its rows. Don't remove rows with duplicate mount points.
+ The `disk_capacity_split` column shows how a shared capacity was split. For an exact split by LVM extents, allow the SSH user to run `pvs` with passwordless sudo (see [Linux servers (SSH)](discovery-tool-permissions.md#discovery-tool-permissions-linux)). Without it, the split is estimated from disk sizes. On hosts with lvm2 earlier than 2.02.148, such as Red Hat Enterprise Linux 6, the split is always estimated, even with sudo. After you allow it, choose **Collect data now** for the server to get the exact split right away. Otherwise, the discovery tool asks the server again within about an hour.
+ Disks under software RAID (md) or multipath aren't mapped through to their file systems. They can appear in `unmapped_storage_devices.csv`.
+ This mapping also works on Red Hat Enterprise Linux 6 and 7. The discovery tool reads the device tree with older `lsblk` options or from `/sys`.
+ After you update the discovery tool, disks that couldn't be matched before, such as a whole disk used as an LVM physical volume or a LUKS volume, move from `unmapped_storage_devices.csv` to this file. Other disks can report a different mount point and capacity. This applies from the first collection after the update, including the rest of that day. Earlier days aren't changed.


| Name | Type | Category | Sample value | 
| --- | --- | --- | --- | 
| server\_id | String | Server Info | "vm-web-server-01" | 
| data\_source | String | Server Info | "OS" | 
| disk\_volume\_id | String | Volume Info | "/dev/nvme0n1p1" | 
| disk\_mount\_point | String | Volume Info | "/" | 
| file\_system | String | Volume Info | "xfs" | 
| disk\_total\_gb | Float | Disk Space | 30.0 | 
| disk\_used\_gb | Float | Disk Space | 12.5 | 
| disk\_free\_gb | Float | Disk Space | 17.5 | 
| disk\_read\_iops\_avg | Float | Disk I/O | 12.5 | 
| disk\_read\_iops\_p95 | Float | Disk I/O | 198.0 | 
| disk\_read\_iops\_peak | Float | Disk I/O | 245.0 | 
| disk\_write\_iops\_avg | Float | Disk I/O | 8.3 | 
| disk\_write\_iops\_p95 | Float | Disk I/O | 142.0 | 
| disk\_write\_iops\_peak | Float | Disk I/O | 180.0 | 
| disk\_total\_iops\_avg | Float | Disk I/O | 20.8 | 
| disk\_total\_iops\_p95 | Float | Disk I/O | 340.0 | 
| disk\_total\_iops\_peak | Float | Disk I/O | 425.0 | 
| disk\_read\_throughput\_avg\_mibps | Float | Disk Throughput | 1.2 | 
| disk\_read\_throughput\_p95\_mibps | Float | Disk Throughput | 19.8 | 
| disk\_read\_throughput\_peak\_mibps | Float | Disk Throughput | 24.5 | 
| disk\_write\_throughput\_avg\_mibps | Float | Disk Throughput | 0.8 | 
| disk\_write\_throughput\_p95\_mibps | Float | Disk Throughput | 14.2 | 
| disk\_write\_throughput\_peak\_mibps | Float | Disk Throughput | 18.0 | 
| disk\_total\_throughput\_avg\_mibps | Float | Disk Throughput | 2.0 | 
| disk\_total\_throughput\_p95\_mibps | Float | Disk Throughput | 34.0 | 
| disk\_total\_throughput\_peak\_mibps | Float | Disk Throughput | 42.5 | 
| disk\_capacity\_split | String | Disk Space | "pv\_size" | 

The `disk_capacity_split` column can hold the following values:
+ Empty – the capacity isn't split. The file system is on this disk only, or the row isn't mapped through LVM or LUKS.
+ `allocation` – the capacity is this disk's share of a file system on several disks, split by the LVM extents on each disk.
+ `pv_size` – the capacity is this disk's share of a file system on several disks, estimated from the disk sizes.

### Unmapped storage devices (unmapped\_storage\_devices.csv)
<a name="discovery-tool-os-unmapped-storage"></a>

The discovery tool cannot always match a storage device to a mounted file system, and some devices report no usable capacity. The discovery tool does not omit these devices or report their capacity as zero. It writes them to `unmapped_storage_devices.csv` instead, and still reports performance data for them. Only the capacity columns are blank.

This file has the same columns as `server_storage_performance.csv`, in the same order, plus a `reason` column. The `reason` column can hold the following values.


| Value | Meaning | 
| --- | --- | 
| no\_mounted\_filesystem\_match | The discovery tool cannot match the device to a mounted file system. | 
| mounted\_but\_capacity\_unavailable | The device is mounted, but it does not report usable capacity. | 

When you export the storage performance module, the export includes both files.

**Note**  
When you upload the export to AWS Transform, the assessments agent ignores unmapped storage devices unless you specifically instruct it to include them.

### Storage configuration (storage\_config.csv)
<a name="discovery-tool-os-storage-config"></a>

Physical disk hardware details. Collected every 24 hours.


| Name | Type | Category | Sample value | 
| --- | --- | --- | --- | 
| server\_id | String | Server Info | "vm-web-server-01" | 
| disk\_controller\_id | String | Disk Info | "/dev/sda" | 
| vmdk\_vhd\_file\_name | String | Disk Info | "web-server-01.vmdk" | 
| disk\_volume\_type | String | Disk Info | "Virtual" | 
| disk\_provisioned\_gb | Float | Disk Info | 30.0 | 
| disk\_device\_type | String | Disk Info | "SCSI HDD" | 
| disk\_interface\_type | String | Disk Info | "SCSI" | 
| disk\_protocol | String | Disk Info | "LSI Logic SAS" | 

### Network interfaces (network\_interfaces.csv)
<a name="discovery-tool-os-network-interfaces"></a>

Network adapter configuration. Collected every 24 hours.


| Name | Type | Category | Sample value | 
| --- | --- | --- | --- | 
| server\_id | String | Server Info | "vm-web-server-01" | 
| interface\_name | String | Interface Info | "eth0" | 
| interface\_index | Integer | Interface Info | 2 | 
| mac\_address | String | Interface Info | "0A:1B:2C:3D:4E:5F" | 
| adapter\_type | String | Interface Info | "vmxnet3" | 
| virtual\_network\_name | String | Interface Info | "VM Network" | 
| virtual\_network\_id | String | Interface Info | "dvportgroup-1234" | 
| virtual\_switch | String | Interface Info | "vSwitch0" | 
| ipv4\_address | String | IP Config | "10.0.2.101" | 
| ipv4\_subnet\_mask | String | IP Config | "255.255.255.0" | 
| ipv4\_gateway | String | IP Config | "10.0.2.1" | 
| ipv6\_address | String | IP Config | "fe80::a1b:2cff:fe3d:4e5f" | 
| ipv6\_prefix\_length | Integer | IP Config | 64 | 
| ipv6\_gateway | String | IP Config | "fe80::1" | 
| dns\_servers | String | IP Config | "10.0.0.2" | 
| dhcp\_enabled | Boolean | IP Config | false | 
| interface\_status | String | Interface Info | "Up" | 
| vlan\_id | Integer | Interface Info | 100 | 
| is\_primary | Boolean | Interface Info | true | 

### Running processes (process\_metrics.csv)
<a name="discovery-tool-os-running-processes"></a>

Snapshot of running processes. Collected every hour, deduplicated over 30 days.


| Name | Type | Category | Sample value | 
| --- | --- | --- | --- | 
| server\_id | String | Server Info | "vm-web-server-01" | 
| process\_name | String | Process Info | "sshd" | 
| process\_id | Integer | Process Info | 1234 | 
| process\_command\_line | String | Process Info | "/usr/sbin/sshd -D" | 
| process\_user | String | Process Info | "root" | 

### Network collection
<a name="discovery-tool-network-collection"></a>

The Network collection module helps you discover dependencies among servers in your on-premises data center. This network data accelerates your migration planning by providing visibility into how applications communicate across servers.

This module collects network data for servers from all configured sources, including VMware, Hyper-V, and imported servers. It uses WinRM to collect data from Windows servers and uses SSH, SNMPv2, and SNMPv3 to collect data from Linux servers.

#### Network data collection
<a name="discovery-tool-network-data"></a>

The Network collection module captures TCP IPv4 connections in ESTABLISHED or TIME\_WAIT state between servers in your discovered inventory. A connection appears in the output only when both the source and target IP addresses belong to servers that the discovery tool has discovered or that you have imported. Connections to or from IP addresses outside your inventory — such as external services, cloud endpoints, or servers not yet added to the discovery tool — are not included.

This design focuses the network data on server-to-server dependencies within your environment, which is the information needed for application dependency mapping and migration wave planning.

These data points are collected for each connection:


| Name | Type | Category | Sample value | 
| --- | --- | --- | --- | 
| Source IP | String | Connection | "192.168.1.10" | 
| Source port | Integer | Connection | 49152 | 
| Source process ID | Integer | Process | 1234 | 
| Source process name | String | Process | "java" | 
| Target IP | String | Connection | "192.168.1.20" | 
| Target port | Integer | Connection | 5432 | 
| Target process ID | Integer | Process | 5678 | 
| Target process name | String | Process | "postgres" | 
| State | String | Connection | "ESTABLISHED" | 
| Transport protocol | String | Connection | "TCP" | 
| IP version | String | Connection | "IPv4" | 
| Count | Integer | Connection | 42 | 

**Tip**  
To maximize the completeness of your network dependency map, configure all discovery sources (VMware, Hyper-V, and server CSV import) and add OS credentials before reviewing network data. The more servers in your inventory, the more connections the network module can capture.

#### Private address network collection
<a name="discovery-tool-private-address-collection"></a>

By default, the Network collection module only captures connections where both endpoints are servers in your discovered inventory. You can enable private address collection to also capture connections to and from RFC 1918 private IP addresses (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) that are not in your inventory.

**To start private address collection**

1. On the **Collector configuration** page, locate the **Collection modules** section.

1. Find **Network connections discovery** under **Application discovery**.

1. Open the **Actions** dropdown.

1. Choose **Start private address collection**.

1. If the module status was **Enabled**, you can see it change to **Enabled · Private Address on**.

To stop private address collection, open the **Actions** dropdown and choose **Stop private address collection**. Previously collected private address data is retained even after stopping.

Private address connections appear in `network_data_full.csv` in the export ZIP file. If an IP address belongs to a server already in your inventory, it's always identified by its discovered server ID regardless of this setting.

This setting persists across restarts. You can start or stop private address collection at any time. Previously collected private address data is exported regardless of the current setting.

### SQL Server collection
<a name="discovery-tool-database-collection"></a>

The SQL Server collection module gathers SQL Server information from Windows servers across all configured sources, including VMware, Hyper-V, and imported servers. The module uses WinRM to remotely connect to each Windows server and run PowerShell queries. It collects information about all installed SQL Server services (components) by using WMI namespaces, registry, and file properties.

A SQL Server component is a specific service or feature instance installed as part of a SQL Server deployment on a Windows server. The discovery tool collects Database Engine, Analysis Services, Reporting Services, and Integration Services.

**SQL Server direct database collection**

When you configure SQL Server database credentials, the discovery tool connects directly to each SQL Server instance and collects additional data that is not available through Windows credentials alone.

This additional data helps you assess your SQL Server instances for migration planning and right-sizing:
+ **Database count** – The number of user databases on the instance.
+ **Always On AG (Y/N)** – Whether the instance participates in an Always On availability group. Requires SQL Server 2012 or later.
+ **Availability group name** – The name of the Always On availability group, if the instance participates in one. Requires SQL Server 2012 or later.
+ **Cluster role** – The instance's role in a high-availability configuration (`PRIMARY`, `SECONDARY`, `RESOLVING`, or `STANDALONE`). Requires SQL Server 2012 or later. Cluster role reflects Always On availability group membership only. A failover cluster instance that isn't in an availability group shows `STANDALONE`. To identify failover cluster instances, check the `Is Clustered` column in `sql_server_data_full.csv`.
+ **Read-only replica** – Whether the instance is a readable secondary replica. Requires SQL Server 2012 or later.

**Note**  
Edition is also collected by the Windows-level path and appears in the `Edition` column of `sql_server_data_full.csv`. The five preceding fields are the database-level additions that require a direct SQL Server connection.

**When database credentials are configured**

When you configure SQL Server credentials and a connection succeeds, the direct database path runs for that round instead of the Windows-level path. The five additional fields are collected alongside the standard Windows-level service inventory from an earlier or later round.

**Windows-level fallback**

If you have not configured SQL Server database credentials, or if an auto-connect credential fails to connect to the instance (for example, wrong password or network error), the discovery tool collects SQL Server information using your Windows credentials. It discovers installed SQL Server services, versions, and configuration without direct database access. For these servers, the five database-level fields are blank in the export.

If you assign a SQL Server credential to a specific server (for example, through CSV import), the discovery tool uses only that credential for that server and does not fall back to Windows-level detection if the connection fails. The server shows an error status on the **Discovered inventory** page.

**Note**  
The five database-level fields (Database Count, Always On AG (Y/N), Availability Group Name, Cluster Role, and Read-Only Replica (Y/N)) appear in `sql_server_data_full.csv` inside the export ZIP file. Servers collected through Windows-level detection have these fields blank.

**Note**  
SQL Server database connections in this release are unencrypted. Ensure that your network environment is appropriately secured when enabling SQL Server database credentials.

For information about required permissions and how to configure SQL Server database credentials, see [Configure SQL Server database access](discovery-tool-configure.md#discovery-tool-sql-server-access).

#### SQL Server data collection
<a name="discovery-tool-database-data"></a>

The SQL Server collection module gathers SQL Server component information. This table describes key data points collected:


| Name | Type | Category | Sample value | Source | 
| --- | --- | --- | --- | --- | 
| Engine Type | String | Component | sql\_server | WinRM | 
| Is Engine Component | Boolean | Component | Y | WinRM | 
| Status | String | Service | Running, Stopped, StartPending | WinRM, SQL | 
| Version | String | Service | 2015.131.5026.0 | WinRM, SQL | 
| Edition | String | Service | Developer Edition (64-bit) | WinRM, SQL | 
| SQL Service Name | String | Service | MsDtsServer130, Mssql | WinRM, SQL | 
| SQL Service Type | String | Service | SQL Server service, Integration Services service | WinRM, SQL | 
| Instance Name | String | Instance | MSSQLSERVER | WinRM, SQL | 
| Display Name | String | Service | SQL Server (MSSQLSERVER2017) | WinRM | 
| Start Mode | String | Service | Automatic, Manual, Disabled | WinRM | 
| Service Account Name | String | Service | NT Service/MsDtsServer130 | WinRM | 
| Is Clustered | Boolean | Configuration | N | WinRM, SQL | 
| Database Count | Integer | Database | 5 | SQL | 
| Always On AG (Y/N) | String | High Availability | Y | SQL (2012\+) | 
| Availability Group Name | String | High Availability | AG-Production | SQL (2012\+) | 
| Cluster Role | String | High Availability | PRIMARY, SECONDARY, RESOLVING, STANDALONE | SQL (2012\+) | 
| Read-Only Replica (Y/N) | String | High Availability | N | SQL (2012\+) | 

**Note**  
WinRM = collected over WinRM without database credentials. SQL = requires SQL Server database credentials. (2012\+) = also requires SQL Server 2012 or later; applies only to the Always On AG (Y/N), Availability Group Name, Cluster Role, and Read-Only Replica fields. `sql_server_data_full.csv` includes all SQL Server service types. The `Is Engine Component` column marks database engine rows.

### Oracle Database collection
<a name="discovery-tool-oracle-collection"></a>

With Oracle Database collection, you can discover Oracle database instances across all configured sources, including VMware, Hyper-V, and imported servers. The module collects the following data:
+ Container database (CDB) and pluggable database (PDB) enumeration
+ Version and edition
+ Installed options
+ Feature usage statistics
+ Component inventory (DBA\_REGISTRY)
+ Datafile sizing
+ Topology flags (RAC, Data Guard, and multitenant architecture)

**Database-connected (SQL)**

When you configure Oracle credentials, the discovery tool connects directly to the Oracle database using the read-only service account. This provides full SQL-level collection including PDB details, feature usage, and installed options. All CSV files contain complete data.

**OS-level fallback**

If you have not configured database credentials, or if the connection fails, the discovery tool uses SSH or WinRM to detect Oracle installations. It discovers Oracle homes, listeners, patches, version, and edition without database access. For OS-detected hosts, the exported CDB CSV contains instance name, host name, version, and edition, plus the OS-level columns described in [OS-level columns](#discovery-tool-oracle-cdb-os-columns). The PDB, features, options, and components CSV files contain no rows.

The Oracle collection produces the following CSV files in the export ZIP. Each table describes the data points collected per file.

#### CDB data (oracle\_data\_cdbs\_full.csv)
<a name="discovery-tool-oracle-cdb-data"></a>

One row per CDB instance. This table describes the CDB data points collected:


| Name | Type | Category | Sample value | Source | 
| --- | --- | --- | --- | --- | 
| Instance Name | String | Identity | "ORCL" | SQL, OS | 
| Host Name | String | Identity | "oracledb01.example.com" | SQL, OS | 
| DB Name | String | Identity | "ORCL" | SQL | 
| DB Unique Name | String | Identity | "ORCL\_PRIMARY" | SQL | 
| DBID | Integer | Identity | 1234567890 | SQL | 
| Version | String | Version | "19.0.0.0" | SQL, OS | 
| Version Full | String | Version | "19.21.0.0.0" | SQL | 
| Edition | String | Version | "Enterprise Edition" | SQL, OS | 
| Database Type | String | Configuration | "SINGLE" | SQL | 
| Database Role | String | Configuration | "PRIMARY" | SQL | 
| Open Mode | String | Configuration | "READ WRITE" | SQL | 
| Log Mode | String | Configuration | "ARCHIVELOG" | SQL | 
| Platform | String | Configuration | "Linux x86 64-bit" | SQL | 
| CDB Flag | String | Configuration | "YES" | SQL | 
| Is RAC | String | Topology | "YES" or "NO" | SQL | 
| Is Data Guard Standby | String | Topology | "YES" or "NO" | SQL | 
| Protection Mode | String | Topology | "MAXIMUM PERFORMANCE" | SQL | 
| Data Guard Broker | String | Topology | "ENABLED" | SQL | 
| NLS Characterset | String | Configuration | "AL32UTF8" | SQL | 
| PDB Count | Integer | Sizing | 3 | SQL | 
| Flashback On | String | Configuration | "YES" | SQL | 
| Detection Path | String | Metadata | "db\_inventory" or "os\_inventory" | SQL, OS | 

##### OS-level columns
<a name="discovery-tool-oracle-cdb-os-columns"></a>

The CDB file also has 31 OS-level columns. The discovery tool fills them for hosts where it detects Oracle at OS level, from the record's first Oracle home. They're empty for rows without an Oracle home, including rows collected only through a database connection. Columns that hold several values separate them with a semicolon (`;`).


| Name | Content | 
| --- | --- | 
| Oracle Home | Path of the Oracle home | 
| Oracle SID (OS) | Instance SID found on the host | 
| Oracle Version (OS) | Version read from the Oracle home | 
| Oracle Instance Status | "running", "stopped", or empty when unknown | 
| Autostart | Whether the instance starts automatically | 
| Service Name, Service Status, Display Name | The instance's Windows service. Empty on Linux. | 
| Patch IDs, Patch Descriptions | Installed patches, in matching order | 
| Listener Name, Listener Status, Listener Port, Listener Host, Listener Services | The first listener found for the home | 
| Listener ORA Entries, Tnsnames Entries | Number of entries in listener.ora and tnsnames.ora | 
| SQLNet Encryption Client, SQLNet Encryption Types Client, SQLNet Checksum Client, SQLNet Wallet Location, SQLNet Encryption Server, SQLNet Encryption Types Server, SQLNet Checksum Server, SQLNet Checksum Types Server | Encryption and checksum settings from sqlnet.ora | 
| ASM Disk Groups, ASM Total MB, ASM Free MB, ASM In Use | ASM disk group names, their total and free space in MB, and whether ASM is in use | 
| Cluster Nodes | Cluster node names | 
| Alert Log ORA Errors | Up to the 50 most recent lines with an ORA- error from the alert log | 

#### PDB data (oracle\_data\_pdbs\_full.csv)
<a name="discovery-tool-oracle-pdb-data"></a>

One row per PDB (pluggable database). This table describes the PDB data points collected:

**Note**  
PDB data requires Oracle database credentials (SQL connection). OS-level fallback does not populate this CSV.


| Name | Type | Category | Sample value | Source | 
| --- | --- | --- | --- | --- | 
| CDB Instance Name | String | Identity | "ORCL" | SQL | 
| PDB Name | String | Identity | "APPPDB1" | SQL | 
| Open Mode | String | Status | "READ WRITE" | SQL | 
| Lifecycle Status | String | Status | "NORMAL" | SQL | 
| Tablespace Count | Integer | Sizing | 5 | SQL | 
| Datafile Count | Integer | Sizing | 12 | SQL | 
| Total Size Bytes | Integer | Sizing | 5368709120 | SQL | 
| User Schema Count | Integer | Sizing | 8 | SQL | 
| DB Link Count | Integer | Connectivity | 2 | SQL | 
| Components Installed | String | Configuration | "APEX;JVM;XML" | SQL | 
| Encrypted Tablespace Count | Integer | Security | 1 | SQL | 

#### Feature usage data (oracle\_data\_features\_full.csv)
<a name="discovery-tool-oracle-features-data"></a>

One row per feature usage entry from DBA\_FEATURE\_USAGE\_STATISTICS. This table describes the feature usage data points collected:

**Note**  
Feature usage data requires Oracle database credentials (SQL connection). OS-level fallback does not populate this CSV.


| Name | Type | Category | Sample value | Source | 
| --- | --- | --- | --- | --- | 
| CDB Instance Name | String | Identity | "ORCL" | SQL | 
| Name | String | Feature | "Partitioning (user)" | SQL | 
| Detected Usages | Integer | Usage | 42 | SQL | 
| Currently Used | String | Usage | "TRUE" | SQL | 
| First Usage Date | DateTime | Usage | "2024-01-15T00:00:00" | SQL | 
| Last Usage Date | DateTime | Usage | "2026-06-01T00:00:00" | SQL | 

#### Options data (oracle\_data\_options\_full.csv)
<a name="discovery-tool-oracle-options-data"></a>

One row per V$OPTION entry per CDB. This table describes the installed options data points collected:

**Note**  
Options data requires Oracle database credentials (SQL connection). OS-level fallback does not populate this CSV.


| Name | Type | Category | Sample value | Source | 
| --- | --- | --- | --- | --- | 
| CDB Instance Name | String | Identity | "ORCL" | SQL | 
| Option Name | String | Option | "Advanced Analytics" | SQL | 
| Is Installed | String | Option | "TRUE" | SQL | 
| Container ID | Integer | Option | 0 | SQL | 

#### Components data (oracle\_data\_components\_full.csv)
<a name="discovery-tool-oracle-components-data"></a>

One row per DBA\_REGISTRY component. This table describes the component data points collected:

**Note**  
Components data requires Oracle database credentials (SQL connection). OS-level fallback does not populate this CSV.


| Name | Type | Category | Sample value | Source | 
| --- | --- | --- | --- | --- | 
| CDB Instance Name | String | Identity | "ORCL" | SQL | 
| PDB Name | String | Identity | "APPPDB1" | SQL | 
| Component ID | String | Component | "APEX" | SQL | 
| Component Name | String | Component | "Oracle Application Express" | SQL | 
| Version | String | Component | "22.1.0.15.0" | SQL | 
| Status | String | Component | "VALID" | SQL | 
| Schema | String | Component | "APEX\_220100" | SQL | 