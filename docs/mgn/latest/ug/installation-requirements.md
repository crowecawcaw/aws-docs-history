

# Installation requirements

Before installing the AWS Replication Agent on your source servers, ensure that they meet these requirements:

## General requirements
<a name="general-requirements"></a>
+ Ensure that the source server operating system is supported by AWS. 
  + [Supported Windows operating systems.](/mgn/latest/ug/Supported-Operating-Systems.html#Supported-Operating-Systems-Windows)
  + [Supported Linux operating systems.](/mgn/latest/ug/Supported-Operating-Systems.html#Supported-Operating-Systems-Linux)
+ Ensure that your setup meets all networking requirements. [Learn more about network requirements.](preparing-environments.md) 
+ Ensure hardware identifier stability and uniqueness. AWS Transform MGN identifies each source server by using the first available identifier in the following order: AWS instance ID, Google Cloud instance ID, vCenter UUID, or MAC addresses. If the identifier MGN is using for a source server changes, MGN can no longer correctly identify the source server. Consequently, replication stops. If this happens, you need to reinstall the AWS Replication Agent and start replication from the beginning. 

  If a newly installed server has the same identifier as a previously installed server, MGN treats it as the same source server and the second installation updates the first. Before installing the AWS Replication Agent on a cloned VM, ensure it has a unique identifier, so it can be recognized as a separate source server. 
+ AWS Transform MGN does not support fully paravirtualized source servers. Source servers with partial paravirtualization, such as VMWare's paravirtualization of I/O devices, are supported. 
+ The AWS Replication Agent installer supports multipath. 
+ Boot disks that span multiple physical disks are not supported.

### Source server requirements
<a name="general-requirements2"></a>

These are universal requirements for both Linux and Windows source servers: 
+ Root directory – Verify that your source server has at least 2 GB of free disk space on the root directory (/) . 
+ Verify that your source server has at least 300 MB of free RAM to run the AWS Replication Agent. 
+ MGN only supports operating systems built for the x86 system architecture. 
+ MGN supports replication of disks up to 64 TiB each. If the installer detects a disk larger than 64 TiB, the agent installation fails with an error message. To migrate the other disks of such a server, leave the larger disk out with the installer's `--devices` parameter.

  For a disk larger than 16 TiB, you must use a General Purpose SSD (gp3) or Provisioned IOPS SSD (io2) staging disk. Throughput Optimized HDD (st1), the default for large disks, and General Purpose SSD (gp2) support disks up to 16 TiB. For the size that each type supports, see [Disk size by staging disk type](ebs-storage.md#staging-disk-size). For how to speed up the initial sync of a large disk, see [Replicating large disks](ebs-storage.md#large-disks).

  When you launch a test or cutover instance into a subnet in a Local Zone, MGN creates the launched volumes as General Purpose SSD (gp2), which supports disks up to 16 TiB. A server with a disk larger than 16 TiB can't be launched into a Local Zone.

  A disk larger than 16 TiB also can't be staged or launched on an Outpost, because every volume on an Outpost can be at most 16 TiB. For more information, see [Migrating to AWS Outposts](outposts.md).

## Linux installation requirements
<a name="linux-requirements"></a>

Ensure that your Linux source server meets these installation requirements prior to installing the AWS Replication Agent:
+ Python is installed on the server – Python 2 (2.4 or above) or Python 3 (3.0 or above). 
+ These tools are required for agent installation only. The installer attempts to install them if they are not present already: 

  ```
  make gcc perl tar gawk rpm
  ```
+ Verify that you meet these disk space requirements:
  + At least 2 GB of free disk space on the root directory (/) of your source server for the installation. To check the available disk space on the root directory, run the `df -h /` command.
  + At least 1 GB of free disk space on the */tmp* directory for the duration of the installation process. To check the available disk space on the /tmp directory run the `df -h /tmp` command.
  +  If `/boot` is a separate partition, ensure that it has a minimum of 50 MB free space needed for the installation. To check the available disk space on the /boot directory run the `df -h /boot` command.

    After you have entered the commands for checking the available disk space, the results are displayed as:   
![Terminal output showing disk space usage with /dev/xvda1 having 6.0G available space.](https://docs.aws.amazon.com/mgn/latest/ug/images/agent1.png)
+ Ensure that you have Python installed on the source server (version 2.4\+, version 3.0\+) for Agent installation.
+ Only servers using the GRUB bootloader (GRUB 1 or 2) are supported.
+ Machines that boot off a disk configured with GPT partitioning must have the package 'grub2-pc-modules' installed
+ Secure Boot is not supported in Linux.
+ Ensure that */tmp* is mounted as read\+write. 
+ Ensure that */tmp* is mounted with the *exec* option. Verify that the */tmp* directory is mounted in a way that allows you to run scripts and applications from it.

  To verify that the */tmp* directory is mounted without the noexec option, run this command: `sudo mount | grep '/tmp'`

  If the result is similar to this example, it means that the issue exists in your OS: 

  ```
  $ sudo mount | grep '/tmp'
  /dev/xvda1 on /tmp type ext4 (rw,noexec)
  ```

  To fix and remove the *noexec* option from the mounted */tmp* directory, run this command: `sudo mount -o remount,exec /tmp`

  This example illustrates the troubleshooting procedure:  
![Terminal commands showing mount output filtered for tmp, then remounting and verifying.](https://docs.aws.amazon.com/mgn/latest/ug/images/agent66.png)
+ The AWS Transform MGN user needs to be either a root user or a user in the sudoers list. 
+ Ensure that the dhclient package is installed. If not, install the package using:
**Note**  
The `dhclient` requirement does not apply to operating systems where the `dhclient` utility has been removed. Examples include RHEL 10, SLES 16, Oracle Linux 10, and AlmaLinux 10.  
Refer to your operating system's documentation for how to obtain IP addresses, network configuration, and other information from a DHCP server.

   For Redhat/CentOS/Fedora/AmazonLinux: 

  ```
  sudo yum install dhclient
  ```

  OR

  ```
  sudo yum install dhcp-client
  ```

  For Ubuntu/Debian: 

  ```
  sudo apt install isc-dhcp-client
  ```

  For SUSE, check the [link](https://software.opensuse.org/download/package?package=dhcp-client&project=network%3Adhcp) for the instructions to install "`dhcp-client`" package 
+ Verify that you have *kernel-devel/linux-headers* installed that are exactly the same version as the kernel you are running. 

  The version number of the kernel headers should be completely identical to the version number of the kernel. To handle this issue, follow these steps:

  1. Identify the version of your running kernel.

     `uname -r`  
![Terminal output showing kernel version 4.14.177-107.254.amzn1.x86_64 from uname command.](https://docs.aws.amazon.com/mgn/latest/ug/images/agent2.jpg)

     The *uname -r* output version should match the version of one of the installed kernel headers packages (kernel-devel-<version number> / linux-headers-<version number>). 

  1. Identify the version of your *kernel-devel/linux-headers*. 

     To identify the version of your installed kernel-devel/linux-headers packages, run this command:

     On RHEL/CENTOS/Oracle/SUSE:

     `rpm -qa | grep kernel`  
![Terminal output showing four installed kernel packages listed by rpm command.](https://docs.aws.amazon.com/mgn/latest/ug/images/agent3.jpg)
**Note**  
This command looks for kernel related packages. The kernel-devel package is the specific package to look for.

     On Debian/Ubuntu: `apt-cache search linux-headers`  
![Terminal output showing apt-cache search results for linux-headers packages.](https://docs.aws.amazon.com/mgn/latest/ug/images/agent4.png)

  1. Verify that the folder that contains the *kernel-devel/linux-headers* is not a symbolic link. 

     Sometimes, the content of the *kernel-devel/linux-headers*, which match the version of the kernel, is actually a symbolic link. In this case, you need to remove the link before installing the required package. 

     To verify that the folder that contains the *kernel-devel/linux-headers* is not a symbolic link, run this command:

     On RHEL/CENTOS/Oracle:

     ```
     ls -l /usr/src/kernels
     ```

     On Debian/Ubuntu/SUSE:

     ```
     ls -l /usr/src
     ```  
![Terminal output showing directory listing of /usr/src with Linux kernel header files.](https://docs.aws.amazon.com/mgn/latest/ug/images/agent5.png)

     In the above example, the results show that the actual **linux-headers-\*** folders are not symbolic links. 

  1. [If a symbolic link exists] Delete the symbolic link.

     If you found that the content of the *kernel-devel/linux-headers*, which match the version of the kernel, is a symbolic link, you need to delete the link. Run this command: `rm /usr/src/<LINK NAME>`

     For example: `rm /usr/src/linux-headers-4.4.1`

  1. Install the correct *kernel-devel/linux-headers* from the repositories.

     If none of the already installed *kernel-devel/linux-headers* packages match your running kernel version, you need to install the matching package.
**Note**  
You can have several kernel headers versions simultaneously on your OS, and you can therefore safely install new kernel headers packages in addition to your existing ones (without uninstalling the other versions of the package.) A new kernel headers package does not impact the kernel, and does not overwrite older versions of the kernel headers.
**Note**  
For everything to work, you need to install a kernel headers package with the exact same version number of the running kernel.  
To install the correct *kernel-devel/linux-headers*, run this command:  
On RHEL/CENTOS/Oracle:  
`sudo yum install kernel-devel-`uname -r``  
On Oracle with Unbreakable Enterprise Kernel:  
`sudo yum install kernel-uek-devel-`uname -r``  
On Debian/Ubuntu:  
`sudo apt-get install linux-headers-`uname -r``  
On SUSE:  
`sudo zypper install kernel-default-devel-`uname -r``

  1. [If no matching package was found] Download the matching *kernel-devel/linux-headers* package. 

     If no matching package was found on the repositories configured on your server, you can download it manually from the Internet and then install it. 

     To download the matching *kernel-devel/linux-headers* package, navigate to these sites:
     + [RHEL and Centos](https://access.redhat.com/)
     + [Oracle](https://yum.oracle.com/)
     +  [SUSE](https://scc.suse.com/packages?name=SUSE)
     + [Debian](https://www.debian.org/distrib/packages/)
     + [Ubuntu](https://packages.ubuntu.com/)

     If the kernel-devel/linux-headers packages are not available for the current running kernel version, consider upgrading the kernel to a version that has corresponding kernel-devel packages available. System administrators should validate that the appropriate kernel-devel packages are available before upgrading the kernel. 

## Windows installation requirements
<a name="windows-requirements"></a>

Ensure that your source server operating system is supported. See [Supported Windows operating systems.](/mgn/latest/ug/Supported-Operating-Systems.html#Supported-Operating-Systems-Windows).

Ensure that your source server meets the agent installation hardware requirements, including:
+ At least 2 GB of free disk space on the disk containing the "Program Files(x86)" directory
+ Install all available Windows updates on the server.
+ A graceful reboot of a Windows source server, from the OS menu or the Windows CLI, does not trigger a rescan in MGN when Fast Startup is turned off. For more information about no-rescan upon reboot, see [Which Windows and Linux OSs support no-rescan upon reboot?](Replication-Related-FAQ.md#agent-no-rescan). Hard reboots, disk changes, and crashes trigger a rescan.
+  Mount points must be assigned a drive letter to be recognized by AWS Transform MGN. A folder path is not recognized. 