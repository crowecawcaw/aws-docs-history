

# Required permissions for the discovery tool

The discovery tool connects to your infrastructure using several protocols. Each protocol and collection module requires specific account permissions. This section describes the minimum permissions needed for complete data collection, and what data you lose if certain permissions are unavailable.

## VMware vCenter
<a name="discovery-tool-permissions-vmware"></a>

The discovery tool connects to VMware vCenter Server on port 443 (HTTPS) and performs read-only operations. No changes are made to your vCenter environment.

**Minimum required role:** Read-Only, assigned at the vCenter root level with **Propagate to children** selected.

The role must also apply to the ESXi hosts that run your VMs. If the account can see VMs but not their hosts, for example because the role is assigned only on VM folders or resource pools, the discovery tool collects no VMs from that vCenter server. The source connects, but **Discovered VMs** stays at 0. For more information, see [vCenter source connects but discovers no VMs](discovery-tool-troubleshooting.md#discovery-tool-vcenter-no-vms).

The Read-Only role provides all the access the discovery tool needs to collect VM inventory (name, UUID, CPU, memory, disk, network, power state, guest OS) and performance metrics (CPU utilization, memory utilization, disk IOPS and throughput).

**Recommendation:** Create a dedicated vCenter user with the built-in Read-Only role at the vCenter root level, propagated to child objects.

## Hyper-V hosts (Windows)
<a name="discovery-tool-permissions-hyperv"></a>

The discovery tool connects to Hyper-V hosts over WinRM (port 5985 for HTTP, port 5986 for HTTPS) and runs PowerShell commands to collect VM inventory, host metadata, and storage performance.

**Minimum required group memberships** on each Hyper-V host:


| Windows group | Why it's needed | 
| --- | --- | 
| Remote Management Users | Baseline WinRM remote access | 
| Hyper-V Administrators | VM inventory collection (VM list, disk, network, memory, guest OS) | 
| Performance Monitor Users | Storage I/O performance counters (read/write IOPS and throughput per VM) | 

The account also needs WMI read access to the `root\cimv2` namespace for host OS version and hardware UUID. This access is granted by default for local administrators but must be configured explicitly for non-administrator accounts.

**Recommendation:** Create a dedicated domain service account and add it to the Remote Management Users, Hyper-V Administrators, and Performance Monitor Users groups on each Hyper-V host. Avoid using domain administrator accounts.

## Linux servers (SSH)
<a name="discovery-tool-permissions-linux"></a>

The discovery tool connects to Linux servers over SSH (port 22) to collect OS metrics, network connections, and server inventory. Most data collection runs as a regular user. A small number of commands attempt `sudo` and automatically fall back if sudo is unavailable.

**Minimum required access:** An SSH user account that can log in to the target server.

**Recommended access:** The same SSH user configured with passwordless sudo for complete data collection.

**What requires sudo and what happens without it:**


| Data collected | Sudo needed? | What you lose without sudo | 
| --- | --- | --- | 
| Server name, OS, CPU, memory, IP, disk count | No | Nothing — collected as regular user | 
| CPU, memory, and network utilization | No | Nothing — collected as regular user | 
| Disk IOPS, throughput, and space | No | Nothing — collected as regular user | 
| Network interface configuration | No | Nothing — collected as regular user | 
| Running processes (name, PID, command) | No | Nothing — collected as regular user | 
| Server UUID and SMBIOS UUID | Yes | UUID fields are empty in the export, except on hosts without a DMI table, such as Xen paravirtual guests | 
| Hardware manufacturer (physical vs. virtual detection) | Yes | Resource type detection is less accurate on older distributions | 
| LVM logical volume detection | Only for disks that the device tree can't classify | The discovery tool first reads the lsblk device tree, which doesn't need sudo. It also runs sudo -n lvdisplay -am on each host, and uses the result only for disks that the tree can't classify. Without sudo, those disks are reported as Physical. | 
| Disk interface type (sudo -n smartctl -i /dev/{{device}}, only for disks that lsblk doesn't report a transport for) | Yes | The disk interface type can be Unknown or empty | 
| Capacity split for an LVM logical volume that spans disks (sudo -n pvs --readonly --segments --noheadings --separator '\|' -o pv\_name,vg\_name,lv\_name,pvseg\_size,pv\_major,pv\_minor) | Yes | Each disk's share of the logical volume is estimated from disk sizes (disk\_capacity\_split is pv\_size) | 
| Network connections with process name and PID | Yes | Connections are still collected, but without process attribution (PID and process name columns are empty) | 
| Oracle Database OS-level detection (fallback when Oracle credentials are not configured) | Yes | Presence detection (oratab, process monitor, and the Oracle inventory) works without sudo. Patch, listener, version, ASM, and cluster data need passwordless sudo to oracle and to each Oracle home's owner, unless the SSH user is root. For details, see [Oracle Database OS-level detection (Linux)](#discovery-tool-permissions-oracle-linux). | 

**Note**  
The discovery tool never fails entirely due to lack of sudo. It collects what it can and reports partial results. However, for the most complete data — especially network dependency mapping with process names — we recommend passwordless sudo.

For OS metrics and network collection, the discovery tool runs each command that needs sudo as its own sudo call, so you can limit the SSH user's sudoers rules to these commands:
+ `dmidecode -s system-uuid` and `dmidecode -s system-manufacturer`
+ `cat /sys/class/dmi/id/product_uuid`
+ `lvdisplay -am`
+ `smartctl -i /dev/{{device}}`
+ `pvs --readonly --segments --noheadings --separator '|' -o pv_name,vg_name,lv_name,pvseg_size,pv_major,pv_minor`
+ `ss -tnap` or `netstat -tnap`

Each sudoers rule must use the full path of the program and allow it without a password (`NOPASSWD`). The path differs by distribution, for example `/usr/sbin/dmidecode` or `/sbin/dmidecode`. In a sudoers rule, escape each comma in the `pvs` arguments with a backslash, and write the separator without quotes, for example `/usr/sbin/pvs --readonly --segments --noheadings --separator | -o pv_name\,vg_name\,lv_name\,pvseg_size\,pv_major\,pv_minor`. For `smartctl`, list the device names, such as `/dev/sd?` or `/dev/nvme?n?`. Don't use `/dev/*`, because in a sudoers rule `*` also matches extra `smartctl` options. Oracle Database OS-level detection has different requirements. For more information, see [Oracle Database OS-level detection (Linux)](#discovery-tool-permissions-oracle-linux).

**Required utilities on target servers:** The following commands should be available (installed by default on most Linux distributions): `ss` or `netstat`, `lsblk`, `top`, `ps`, `free`, `ip`, `df`, `hostname`, `cat`, `nproc`, and `grep`. Optional for additional data: `iostat` (disk I/O detail), `dmidecode` (hardware UUID), `smartctl` (disk interface type), `lvdisplay` (LVM detection), `pvs` (capacity split for logical volumes that span disks).

## Windows servers (WinRM) — OS metrics
<a name="discovery-tool-permissions-windows-os"></a>

The discovery tool connects to Windows servers over WinRM to collect OS metrics (server inventory, performance, storage, network interfaces, and running processes).

**Minimum required access:** A user account in the Remote Management Users group, with WMI read access to the `root\cimv2` and `root\StandardCIMV2` namespaces. A non-administrator account has no WMI access until you grant it. For performance metrics, also add the account to the Performance Monitor Users group.

**Recommended access:** A user in the local Administrators group. Use a local administrator account for complete data.


| Permission level | What it enables | What you lose without it | 
| --- | --- | --- | 
| Remote Management Users (WinRM access) | Connecting to the server over WinRM | No data collected from the server | 
| WMI read access to root\\cimv2 | Server name, OS version, memory, UUID, BIOS serial, disk space | Server inventory fields are empty | 
| WMI read access to root\\StandardCIMV2 | Network connections | Network connections not collected | 
| Performance Monitor Users | CPU utilization, network throughput, disk IOPS and throughput | Performance metrics not collected | 
| Local Administrator | Running process owner names.<br />Disk media type (SSD, HDD, or NVMe SSD).<br />Mapping disks to volumes that are mounted on a folder or have no drive letter. | The process list is collected, but process owner names are empty.<br />Every disk is reported as HDD.<br />A disk whose volumes are all folder-mounted or have no drive letter is listed in `unmapped_storage_devices.csv`, with no mount point or capacity. | 

**Note**  
Local Administrator membership implicitly grants Performance Monitor Users access and WMI read access, so it satisfies all requirements above.

**Note**  
Windows Server 2008 R2 doesn't support mapping disks to folder-mounted volumes or volumes without a drive letter, with any account.

**Note**  
Oracle Database OS-level fallback detection on Windows uses registry queries and `Get-Service` and `Get-Process` commands when Oracle credentials are not configured. For patch, listener, and version data, it also runs each Oracle home's `opatch.bat`, `lsnrctl.exe`, `sqlplus.exe`, and `orabasehome.exe`. These commands require only standard Remote Management Users access. No additional permissions beyond OS metrics requirements are needed.  
Before it runs `opatch.bat`, `lsnrctl.exe`, or `sqlplus.exe`, the discovery tool checks the home's permissions. It doesn't run the program if the home, the program's directory, or the program itself is a reparse point, such as a junction or symbolic link. It also doesn't run it if an account outside the following list has write, delete, change permissions, or take ownership rights on any of them: SYSTEM, TrustedInstaller, members of the local Administrators group, the account that the discovery tool connects with, the home's Oracle Home User, and the groups that the Oracle installer creates, such as `ORA_*_SVCACCTS` and `ORA_GRID_LISTENERS`. The discovery tool still detects that home, but its patch, listener, or version data is missing.

## Windows servers (WinRM) — SQL Server collection
<a name="discovery-tool-permissions-windows-db"></a>

SQL Server collection discovers SQL Server instances, Reporting Services (SSRS), and Integration Services (SSIS) on Windows servers.

**Recommended access:** A user in the local Administrators group on each target Windows server.

Local Administrator is recommended because SQL Server discovery queries multiple WMI namespaces and requires elevated access for some operations:


| What is discovered | Permission needed | What you lose without it | 
| --- | --- | --- | 
| SQL Server Database Engine instances (version, edition, status) | WMI read access to root\\Microsoft\\SqlServer\\ComputerManagement\* namespaces | SQL Server instances not discovered | 
| SQL Server Reporting Services (SSRS) | WMI read access to root\\Microsoft\\SqlServer\\ReportServer namespaces | SSRS components not discovered | 
| SSRS URL and port configuration | Elevated privileges (Local Admin) | SSRS URL reservation details missing | 
| SQL Server Integration Services (SSIS) | Registry read access (HKLM) | SSIS version and edition missing | 
| Port-to-service association | Access to TCP listener enumeration | Cannot associate listening ports with SQL Server services | 

**Note**  
SQL Server collection is Windows-only. The discovery tool skips Linux servers for SQL Server discovery.

### SQL Server direct database collection (optional)
<a name="discovery-tool-permissions-windows-db-direct"></a>

SQL Server direct database collection requires a dedicated login with specific server-scoped grants. For setup instructions and the required grants, see [Configure SQL Server database access](discovery-tool-configure.md#discovery-tool-sql-server-access).

## Oracle Database (SQL)
<a name="discovery-tool-permissions-oracle"></a>

Oracle Database collection connects directly to Oracle instances on port 1521 (or a custom port) to collect database metadata. The discovery tool does not require DBA or SYSDBA privileges.

**Minimum required access:** A read-only Oracle service account with the SELECT\_CATALOG\_ROLE grant.

The discovery tool does not access Diagnostics Pack or Tuning Pack views, so no additional Oracle license is required for data collection.

**SQL to create the account:**

```
CREATE USER discovery_user IDENTIFIED BY <password>;
GRANT CREATE SESSION TO discovery_user;
GRANT SELECT_CATALOG_ROLE TO discovery_user;
```

For a multitenant container database (CDB), create a common user in `CDB$ROOT` instead, with the grants applied to all containers. Without `CONTAINER_DATA=ALL`, the discovery tool finds no pluggable databases (PDBs).

```
CREATE USER C##discovery_user IDENTIFIED BY <password> CONTAINER=ALL;
GRANT CREATE SESSION TO C##discovery_user CONTAINER=ALL;
GRANT SELECT_CATALOG_ROLE TO C##discovery_user CONTAINER=ALL;
GRANT SET CONTAINER TO C##discovery_user CONTAINER=ALL;
ALTER USER C##discovery_user SET CONTAINER_DATA=ALL CONTAINER=CURRENT;
```

**OS-level fallback:** If database credentials are not configured or the connection fails, the discovery tool uses existing SSH or WinRM OS credentials to detect Oracle installations. On Linux, the SSH user also needs read access to the Oracle inventory and, unless it is `root`, passwordless sudo to `oracle` and to each Oracle home's owner. For more information, see [Oracle Database OS-level detection (Linux)](#discovery-tool-permissions-oracle-linux).

## Oracle Database OS-level detection (Linux)
<a name="discovery-tool-permissions-oracle-linux"></a>

When the discovery tool detects Oracle over SSH, the SSH user needs the following access on each Oracle host.

**Read access to the Oracle inventory:** The SSH user must be able to read `/etc/oraInst.loc` and `{{inventory_loc}}/ContentsXML/inventory.xml`, where {{inventory\_loc}} is the `inventory_loc` value in `/etc/oraInst.loc`. The discovery tool reads these files as the SSH user, without sudo. This access usually comes from membership in the Oracle inventory group (normally `oinstall`), which is the `inst_group` value in `/etc/oraInst.loc`.

**Passwordless sudo to `oracle` and to each Oracle home's owner:** The discovery tool runs each Oracle home's programs, such as `opatch`, `lsnrctl`, `sqlplus`, `asmcmd`, and `olsnodes`, as the user who owns that home. It reads the network configuration files and alert logs as `oracle`. On role-separated installations, such as Oracle RAC, ASM, or Oracle Restart, the Grid Infrastructure home is usually owned by another user, such as `grid`. To find a home's owner, run `ls -ld {{ORACLE_HOME}}/bin` on the host. Use the `bin` directory, because the installer makes a Grid Infrastructure home directory itself owned by `root`.

Sudo to `oracle` is required even when every home is owned by another user. The discovery tool first checks that the SSH user can run commands as `oracle`. If that check fails, it doesn't use sudo to any user on that host.

If the SSH user owns an Oracle home, the discovery tool runs that home's programs directly, without sudo. Sudo to `oracle` is still required. If you connect as `root`, you don't need these sudo rules: the discovery tool switches to each home's owner itself.

**Note**  
In this release, sudoers rules limited to specific commands aren't supported. The discovery tool runs each command through `sh -c` as the target user, so a rule that lists only Oracle programs matches none of them.

**What you see when access is missing:** On the **Discovered inventory** page, the server's Oracle status is **Warning**, and its message starts with `Oracle inventory incomplete:`, followed by what wasn't collected and why:
+ `sudo to oracle failed` – the SSH user can't run commands as `oracle`. Every Oracle home and the Grid Infrastructure data on the host report it.
+ `{{program}} refused: {{path}}` – the program wasn't run. Either the discovery tool couldn't switch to the home's owner, or the home's files failed an ownership or permission check, for example because a directory or the program is a symbolic link or world-writable, or the home's `lib` and program directories have different owners. A sample message is `home /u01/app/19.0.0/grid: opatch refused: /u01/app/19.0.0/grid/OPatch/opatch`. That home's patch, listener, and version data are missing. If the Grid Infrastructure home is refused, ASM disk groups and cluster nodes are missing, and every database instance on the host is reported as incomplete.
+ `presence probe inventory_xml: {{path}} unreadable` – the SSH user can't read the Oracle inventory, or `/etc/oraInst.loc`. Every database instance on the host is reported as incomplete. If the discovery tool also finds no Oracle instance in `/etc/oratab` or in running processes, the status is **Error** and the message starts with `Oracle detection failed:`.

## Network collection
<a name="discovery-tool-permissions-network"></a>

Network collection uses different protocols depending on the server's operating system:


| Server OS | Protocol | Permissions needed | 
| --- | --- | --- | 
| Linux | SSH | Regular user for connection data. Passwordless sudo recommended for process-level details (PID and process name). | 
| Linux | SNMPv2 | A read-only community string with access to the TCP MIB (tcpConnState, tcpConnectionProcess) and Host Resources MIB (hrSWRunName). | 
| Linux | SNMPv3 | A USM user with read access to the same MIBs as SNMPv2. Supports noAuthNoPriv, authNoPriv, and authPriv security levels. | 
| Windows | WinRM | WMI read access to the root\\StandardCIMV2 namespace (MSFT\_NetTCPConnection class). | 

## Quick reference: Minimum permissions by use case
<a name="discovery-tool-permissions-quick-ref"></a>


| Use case | Account type | Minimum permissions | 
| --- | --- | --- | 
| VMware VM discovery | vCenter user | Read-Only role at the vCenter root level, propagated to child objects | 
| Hyper-V VM discovery | Windows domain or local account | Remote Management Users, Hyper-V Administrators, and Performance Monitor Users on each host | 
| Linux OS metrics — full data | SSH user | Passwordless sudo | 
| Linux OS metrics — partial data | SSH user | Regular user (no sudo). UUID, manufacturer, disk interface type, some LVM details, and network process info can be missing. | 
| Windows OS metrics — full data | WinRM user | Local Administrator | 
| Windows OS metrics — basic data | WinRM user | Remote Management Users and WMI read access to root\\cimv2 and root\\StandardCIMV2. For performance metrics, also Performance Monitor Users. Process owner names are missing, every disk is reported as HDD, and disks are mapped only to volumes with a drive letter. | 
| SQL Server database discovery | WinRM user | Local Administrator | 
| SQL Server direct database collection (optional) | SQL Server login | VIEW SERVER STATE, VIEW ANY DEFINITION, VIEW ANY DATABASE | 
| Oracle database discovery (SQL) | Oracle service account | SELECT\_CATALOG\_ROLE (read-only, no DBA or SYSDBA) | 
| Network collection — Linux (SSH) | SSH user | Passwordless sudo for process-level data; regular user for connection data only | 
| Network collection — Linux (SNMP) | SNMP community string or USM user | Read access to TCP and Host Resources MIBs | 
| Network collection — Windows | WinRM user | WMI read access to root\\StandardCIMV2 | 