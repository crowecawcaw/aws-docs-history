

AWS Migration Hub is no longer open to new customers as of November 7, 2025. For capabilities similar to AWS Migration Hub, explore [AWS Transform](https://aws.amazon.com/transform).

# Strategy Recommendations application data collector

This section describes how to use the Strategy Recommendations application data collector.

For information about downloading and setting up an application data collector, see [Step 1: Download the Strategy Recommendations collector](getting-started-dowmload-collector.md).

**Topics**
+ [Data collected by the collector](#data-collected-by-collector)
+ [Upgrading the collector](#upgrade-collector)

## Data collected by the Strategy Recommendations collector
<a name="data-collected-by-collector"></a>

This section describes the type of data that the Migration Hub Strategy Recommendations application data collector collects. An application data collector is an agentless data collector that identifies running applications on your servers, performs source code analysis, and analyzes your databases.


<table>
<thead>
  <tr><th>Data field</th><th>Description</th></tr>
</thead>
<tbody>
  <tr><td>OS type</td><td>Windows or Linux</td></tr>
  <tr><td>OS version</td><td>The specific version of the OS. For example, Windows Server 2003, RHEL 5.2.</td></tr>
  <tr><td>OS architecture </td><td>32-bit or 64-bit OS</td></tr>
  <tr><td>Is Server VM</td><td>The server is a VM or a physical machine.</td></tr>
  <tr><td>Virtualization software</td><td>For example, vCenter, Hyper-V.</td></tr>
  <tr><td>Location</td><td>For example, Amazon Elastic Compute Cloud console (Amazon EC2), or on-premises.</td></tr>
  <tr><td>Is dualBoot</td><td>Allows booting into multiple OSs</td></tr>
  <tr><td>Firmware type</td><td>BIOS, UEFI</td></tr>
  <tr><td>Boot loader</td><td>GRUB, GRUB 2</td></tr>
  <tr><td>Partition table type</td><td>MBR, GPT</td></tr>
  <tr><td>CPU speed</td><td>CPU speed in GHz. For example, 2.4 GHz.</td></tr>
  <tr><th colspan="2"><b>Windows OS data</b></th></tr>
  <tr><td>Windows Edition</td><td>Standard, Data Center, Enterprise</td></tr>
  <tr><td>.NET framework version</td><td>The version of the .NET framework installed.</td></tr>
  <tr><td>.NET Core version</td><td>The version of .NET Core installed.</td></tr>
  <tr><th colspan="2"><b>Linux data</b></th></tr>
  <tr><td>Linux OS distribution</td><td>RHEL, CentOS, SUSE, and so on.</td></tr>
  <tr><td>Kernel version</td><td>uname -r output, such as <code>4.9.217-0.1.ac.205.84.332.metal1.x86_64</code></td></tr>
  <tr><th colspan="2"><b>For each disk volume</b> </th></tr>
  <tr><td>File system type</td><td>FAT32, NTFS, ReFS, ext4, jfs, and so on.</td></tr>
  <tr><td>Disk volume size</td><td>Total disk size</td></tr>
  <tr><td>Disk volume free space</td><td>Free disk space</td></tr>
  <tr><td>Virtual disk image format</td><td>vmdk, vhd, vhdx</td></tr>
  <tr><td>Disk type (Windows)</td><td>Basic, Dynamic</td></tr>
  <tr><th colspan="2"><b>Application level data</b></th></tr>
  <tr><td>Application name</td><td>The name of the running process. For example, SQLServr.exe, MSdtsservr.exe, and so on.</td></tr>
  <tr><td>Application type</td><td>IIS, JBoss, Tomcat, and so on.</td></tr>
  <tr><td>Programming language &amp; version</td><td>C#, Java</td></tr>
  <tr><td>JDK version</td><td>The version of the JDK installed.</td></tr>
  <tr><td>Is source code available</td><td>If you provide a source code repository, it indicates that source code is available.</td></tr>
  <tr><td>Application bit size</td><td>16-bit, 32-bit, 64-bit</td></tr>
  <tr><th colspan="2"><b>Windows</b></th></tr>
  <tr><td>.NET framework version used by app</td><td>The version of the .NET framework DLL being loaded at runtime for the application.</td></tr>
  <tr><td>.NET Core version</td><td>The version .NET Core DLL being loaded at runtime for the application.</td></tr>
  <tr><td>Uses WPF framework ?</td><td>Determines if the .NET based application is a type of WPF app or not.</td></tr>
  <tr><td>Uses WCF framework ?</td><td>Determines if the .NET based application is a type of WCF app or not.</td></tr>
  <tr><td>ASP.NET version</td><td>The version of ASP.NET.</td></tr>
  <tr><td>IIS version </td><td>The version of IIS server installed on the Windows machine.</td></tr>
  <tr><td>Application OS drivers bit size</td><td>32-bit, 64-bit</td></tr>
  <tr><td>Windows registry usage</td><td>Queries the registry keys of the machine to find information like database version, Java version, .NET version, and so on.</td></tr>
  <tr><td>All DLLs used by the application</td><td>Fetches the list of all the DLLs loaded at runtime by a Windows process.</td></tr>
  <tr><td>PowerShell version</td><td>Checks the PowerShell version installed on the machine, which should be 5.1 or later.</td></tr>
  <tr><th colspan="2"><b>Linux</b></th></tr>
  <tr><td>Application framework type</td><td>Tomcat, Spring Boot, JBoss, WebLogic, WebSphere</td></tr>
  <tr><td>Application framework version</td><td>The version of the application framework.</td></tr>
  <tr><th colspan="2"><b>Database</b></th></tr>
  <tr><td>Database type</td><td>MS SQL, Oracle, MySQL, and so on.</td></tr>
  <tr><td>Database version</td><td>The version of the database.</td></tr>
</tbody>
</table>


### Remove your data from Strategy Recommendations
<a name="remove-data"></a>

To have all your data removed from Strategy Recommendations, contact [AWS Support](https://aws.amazon.com/contact-us/) and request full data deletion.

## Upgrading the Strategy Recommendations collector
<a name="upgrade-collector"></a>

The Migration Hub Strategy Recommendations application data collector upgrades automatically. You can use the following procedure to manually upgrade the collector, if needed. 

**To upgrade the Strategy Recommendations collector**

1. Use the following command to connect to the collector VM using an SSH client.

   ```bash,sh,zsh
   ssh ec2-user@{{CollectorIPAddress}}
   ```

1. Change to the upgrade directory in the collector VM as shown in the following example.

   ```bash,sh,zsh
   cd  /home/ec2-user/collector/upgrades
   ```

1. Use the following command to run the upgrade script. 

   ```bash,sh,zsh
   sudo bash application-data-collector-upgrade
   ```