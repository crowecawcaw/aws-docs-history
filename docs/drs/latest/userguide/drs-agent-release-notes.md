

# Agent Version History

 The following table describes the released versions of the AWS Elastic Disaster Recovery Agent. See the [agent reinstallation instructions](reinstalling-agent.md) on how to upgrade the Replication Agent to the latest version. 

[What's in a Release?](drs-client-release-notes.md#client-release-notes-definition)


| Agent Version | Details | Release date | 
| --- | --- | --- | 
| 6.47.24 |  +  Ships an Amazon Corretto 25 runtime that includes the fix for security vulnerability CVE-2026-114938, also known as Java4Shell. <br />+  Agent replication performance enhancements. <br />+  Miscellaneous bug fixes and enhancements.   | 25 November 2026 | 
| 6.46.6 |  +  Updates the bundled Jackson libraries to version 2.18.12 to address security vulnerability CVE-2026-110879. <br />+  Updates the bundled Python to version 3.13.16 on Linux x86\_64 to address security vulnerabilities CVE-2026-19445, CVE-2026-19553, CVE-2026-15310, CVE-2026-19672, CVE-2026-15806, CVE-2026-17084, CVE-2026-82049, and CVE-2026-87910. <br />+  Updates the bundled Python to version 3.14.8 on Linux arm64 to address security vulnerabilities CVE-2026-19445, CVE-2026-19553, CVE-2026-15310, CVE-2026-19672, CVE-2026-15806, and CVE-2026-17084. <br />+  Miscellaneous bug fixes and enhancements.   | 15 November 2026 | 
| 6.45.1 |  +  Updates the bundled Amazon Corretto runtime to version 25 on Linux and on Windows Server 2012 and later. This runtime includes the fixes for security vulnerabilities CVE-2026-91403 and CVE-2026-114820. These fixes remove trust in the impacted eMudhra certificate authority certificates. The agent on Windows Server 2008, Windows Server 2008 R2, and Windows 7 keeps its current runtime. <br />+  Updates the bundled Bouncy Castle libraries to version 1.86 to address security vulnerabilities CVE-2026-71885, CVE-2026-71888, CVE-2026-71889, CVE-2026-71890, CVE-2026-85515, CVE-2026-18036, CVE-2026-17507, CVE-2026-71892, CVE-2026-18040, CVE-2026-17508, and CVE-2026-97873. <br />+  Miscellaneous bug fixes and enhancements.   | 13 November 2026 | 
| 6.42.29 |  +  Added support for Linux kernel versions 7.2 and 7.3. See [Supported Linux operating systems](Supported-Operating-Systems-Linux.md). <br />+  The agent installer now shows download and installation progress on Linux terminals and Windows consoles. <br />+  On Linux, the agent installer now tries a precompiled driver before it builds the driver from source, including after a kernel upgrade. <br />+  Updates the bundled Jackson libraries to version 2.18.11 to address security vulnerabilities CVE-2026-91776, CVE-2026-91777, CVE-2026-89425, and CVE-2026-89407. <br />+  Updates the bundled lz4-java library to version 1.12.0 to address security vulnerabilities CVE-2026-59949, CVE-2026-106449, CVE-2026-106450, CVE-2026-106451, CVE-2026-106452, and CVE-2026-106453. <br />+  Updates the bundled AWS SDK for Java 2.x to version 2.55.4. This version updates the Jackson core library that the SDK contains to address security vulnerabilities CVE-2026-89425, CVE-2026-89407, CVE-2026-18401, and CVE-2026-68494. <br />+  Updates the bundled OpenSSL to version 3.5.9 on Linux and on Windows Server 2016 and later to address security vulnerabilities CVE-2026-84782, CVE-2026-75806, CVE-2026-75805, CVE-2026-35189, CVE-2026-54872, and CVE-2026-77696. The agent on Windows Server 2012 and Windows Server 2012 R2 keeps its current OpenSSL version. <br />+  Updates the bundled Python to version 3.14.8 on Windows Server 2016 and later to address security vulnerabilities CVE-2026-19445, CVE-2026-19553, CVE-2026-15310, CVE-2026-19672, CVE-2026-15806, and CVE-2026-17084. <br />+  Updates the bundled Amazon Corretto 8 runtime on Windows Server 2012 and Windows Server 2012 R2 to version 8.504.04.1 to address security vulnerabilities CVE-2026-60589, CVE-2026-61308, and CVE-2026-70907. <br />+  On Windows, the agent now uses a private temporary directory inside the agent installation directory instead of the system temporary directory.   | 9 November 2026 | 
| 6.42.26 |  +  Added support for Ubuntu 26.04. See [Supported Linux operating systems](Supported-Operating-Systems-Linux.md). <br />+  Updates the bundled Jackson libraries to version 2.18.10 to address security vulnerability CVE-2026-68497.   | 26 October 2026 | 
| 6.42.25 |  +  Added support for Oracle Linux 10. See [Supported Linux operating systems](Supported-Operating-Systems-Linux.md). <br />+  The Failback Client no longer prompts for a custom S3 endpoint. It resolves Amazon S3 using the DNS configuration of the server that you are failing back to. <br />+  Updates the bundled OpenSSL version to 3.0.22 to address security vulnerabilities: CVE-2026-63072, CVE-2026-63076, CVE-2026-54874, CVE-2026-63074, and CVE-2026-75803. <br />+  Updates the bundled Bouncy Castle libraries to version 1.85 to address security vulnerabilities, including CVE-2026-8763, CVE-2026-59650, CVE-2026-58062, CVE-2026-59639, CVE-2026-12802, CVE-2026-59642, and CVE-2026-59645.   | 9 October 2026 | 
| 6.42.24 |  +  Updates the bundled OpenSSL version to 3.0.21 to address security vulnerabilities: CVE-2026-45447, CVE-2026-45446, CVE-2026-34180, CVE-2026-7383, and CVE-2026-9076. <br />+  Updates the bundled Jackson libraries to version 2.18.8 to address security vulnerabilities: CVE-2026-54512 and CVE-2026-54513. <br />+  Updates the bundled Apache Log4j libraries to version 2.25.5 to address security vulnerability CVE-2026-49844.   | July 2026 | 
| 6.42.23 |  +  Added support for RHEL 10.1. See [Supported Linux operating systems](Supported-Operating-Systems-Linux.md). <br />+  Fixes a security issue to mitigate CVE-2025-66566. <br />+  Updates the Python for Windows version to 3.14.6 to address security vulnerabilities.   | 25 June 2026 | 
| 6.42.21 |  +  Added support for Microsoft Windows Server 2025 64-bit as a source server operating system. See [Supported Windows operating systems](Supported-Operating-Systems-Windows.md).   | 5 June 2026 | 
| 6.42.20 |  +  Added support for Fast recovery mode. For more information, see [Editing the default AWS DRS launch settings](editing-launch-settings.md).   | 30 April 2026 | 
| 6.42.19 |  +  Security fix to mitigate CVE-2025-15467 for Windows   | 17 April 2026 | 
| 6.42.15 |  +  Security fix to mitigate CVE-2025-15467 for Linux   | 11 February 2026 | 
| 6.42.14 |  +  Security fix to mitigate CVE-2025-9230 for Windows   | 9 February 2026 | 
| 6.42.13 |  +  Added support for Amazon Linux 2023 kernel 6.12 <br />+  Added support for RHEL 9.7 <br />+  Added support for Ubuntu 24.04 LTS <br />+  Added support for Rocky Linux 9.7   | 14 January 2026 | 
| 6.41 |  | 17 February 2025 | 
| 6.40 |  +  Added support for RHEL 9.5   | 25 January 2025 | 
| 6.39.3 |  +  Optimized Failback workflow when performing multi-account recovery between opt-in and default AWS Regions. <br />+  Miscellaneous performance enhancements.   | 17 December 2024 | 
| 6.39.2 |  +  Miscellaneous performance enhancements   | 9 December 2024 | 
| 6.39.1 |  +  Miscellaneous performance enhancements   | 24 November 2024 | 
| 6.39.0 |  +  Added support for Oracle 9.0-9.4.   | 22 October 2024 | 
| 6.37.0 |  +  Automatic disk detection - improved detection for some edge cases. <br />+  Fixed issues preventing AWS Replication Agent installation on CentOS 5.11 with `scl` enabled <br />+  Miscellaneous performance enhancements   | 24 September 2024 | 
| 6.34.0 |  +  Miscellaneous performance enhancements   | 28 August 2024 | 
| 6.32.0 |  +  Miscellaneous bug fixes.   | 21 August 2024 | 
| 6.31.0 |  +  The AWS Replication Agent prevents reinstallation to a different AWS Region if already replicating to an AWS Region.   To change the AWS Region a Source Server is replicating to, first disconnect, then delete the original Source Server.     | 18 August 2024 | 
| 6.29.0 |  +  Fixed issue preventing the AWS Replication Agent from starting after a kernel upgrade was performed.   | 11 August 2024 | 
| 6.28.0 |  +  Fixed issue resulting in incorrect Instance type right sizing recommendations in legacy Windows Source Servers.   | 7 August 2024 | 
| 6.27.0 |  +  Miscellaneous security enhancements.   | 4 August 2024 | 
| 6.26.0 |  +  Miscellaneous security enhancements.   | 29 July 2024 | 
| 6.25.0 |  +  Fixed issue preventing the AWS Replication Agent from identifying the correct primary IP Address of a Source Server when Docker was installed. <br />+  Miscellaneous security enhancements.   | 25 July 2024 | 
| 6.23.0 |   | 18 July 2024 | 
| 6.21.0 |  +  Miscellaneous security enhancements.   | 15 July 2024 | 
| 6.20.0 |  +  Miscellaneous security enhancements.   | 6 July 2024 | 
| 6.19.0 |  +  Miscellaneous performance enhancements.   | 3 July 2024 | 
| 6.18.0 |  +  Miscellaneous security enhancements.   | 30 June 2024 | 
| 6.17.0 |  +  Miscellaneous security enhancements.   | 26 June 2024 | 
| 6.16.0 |  +  Miscellaneous security enhancements.   | 24 June 2024 | 
| 6.16.0 |  +  Miscellaneous security enhancements. <br />+  Miscellaneous performance enhancements.   | 23 June 2024 | 
| 6.14.0 |  +  Miscellaneous security enhancements.   | 19 June 2024 | 
| 6.11.0 |  +  Miscellaneous security enhancements.   | 15 June 2024 | 
| 6.10.0 |  +  Fixed an issue preventing the installation of the AWS Replication Agent on Linux Source Servers when over 100 storage devices were present. <br />+  Miscellaneous security enhancements.   | 8 June 2024 | 
| 6.8.0 |  +  Added support for installing the AWS Replication Agent on Ubuntu 24.04 with kernel 6.8. <br />+  Miscellaneous security enhancements.   | 2 June 2024 | 
| 6.7.0 |  +  Fixed an issue preventing failback to on-premises when the Recovery Instance was using a Linux Operating System. <br />+  Miscellaneous bug fixes.   | 29 May 2024 | 
| 6.6.0 |  +  Added support for protecting up to 63 volumes on a Source Server.   | 18 May 2024 | 
| 6.5.0 |  +   Fixed issue preventing Replication Agent installation on Linux Source Servers when a debug kernel is present.   | 14 May 2024 | 
| 6.3.0 |  +   Miscellaneous security enhancements.   | 8 May 2024 | 
| 6.2.0 |  +   (Re-Release) Fixed issue preventing in-place agent upgrades from installations prior to v5.31.   | 24 April 2024 | 
| 6.1.0 |  +   Miscellaneous bug fixes. <br />+   Miscellaneous security enhancements.   | 18 April 2024 | 
| 6.0.0 |  +   Miscellaneous bug fixes. <br />+   Fixed an issue preventing some services from correctly starting after a drill in CentOS 6.   | 12 April 2024 | 
| 5.37.0 |  +   Fixed issue preventing in-place agent upgrades from installations prior to v5.31.   | 30 March 2024 | 
| 5.32.0 |  +   Miscellaneous bug fixes.   | 11 March 2024 | 
| 5.31.0 |  +   Miscellaneous security enhancements. <br />+   Fixed issue that would lead to a BSOD in Windows Server if the Source Server was migrated to AWS with Application Migration Service. <br />+   Removed support for Windows Server 2008 R2 with the `AwsReplicationWindowsInstaller.exe` installer. <br />  New agent installations and existing agent upgrades for Windows Server 2008 R2 should use `AwsReplicationWindowsLegacyInstaller.exe` going forward.   | 8 March 2024 | 
| 5.28.0 |  +   Fixed an issue preventing the unmounting of LVM devices on source servers after the AWS Replication Agent was installed.   | 27 February 2024 | 
| 5.26.1 |  +  Fixed issue preventing installation when CIFS mounts contained spaces on source servers.   | 21 February 2024 | 
| 5.26.0 |  +  Miscellaneous bug fixes.   | 18 February 2024 | 
| 5.25.0 |  +  Miscellaneous security enhancements.   | 12 February 2024 | 
| 5.24.0 |  +  Miscellaneous bug fixes.   | 7 February 2024 | 
| 5.22.0 |  +  Added support for protecting EC2 Instances with [ Marketplace Licenses](https://docs.aws.amazon.com/drs/latest/userguide/marketplace-license-requirements.html). <br />+  Added support for Linux Kernel 6.6 and 6.7. <br />+  Fixed issue preventing installation on Linux when using UEFI boot with no grub.cfg present.   | 28 January 2024 | 
| 5.20.0 |  +  Miscellaneous bug fixes.   | 8 January 2024 | 
| 5.19.0 |  +  Fixed an issue preventing AWS-to-AWS failback from starting when using both `--devices` and `--force-volumes` flags.   | 27 December 2023 | 
| 5.18.0 |  +  Fixed issue preventing Agent installation when over 50 disks were attached to the Source Server.    Note: DRS can only replicate [ up to 50 disks](https://docs.aws.amazon.com/drs/latest/userguide/How-Many-Disks-Agent-Replicate.html).     | 19 December 2023 | 
| 5.17.0 |  +  Minor bug fixes.   | 18 December 2023 | 
| 5.15.0 |  +  Added support for replicating to GovCloud Regions. <br />+  Fixed issue preventing Copy private IP from functioning in certain Windows Server Portuguese localizations. <br />+  Fixed issue that would result in a timeout starting post-launch services on certain Linux configurations. <br />+  Minor bug fixes.   | 10 December 2023 | 
| 5.14.1 |  +  Fixed issue preventing a Source Server from entering a Healthy data replication status after a reboot.   | 22 November 2023 | 
| 5.14.0 |  +  Fixed issue preventing in-AWS failback from succeeding in multi-account scenarios. <br />+  Fixed issue preventing SuSE 15 SP3 from successfully launching in Xen-based EC2 Instance Types.   | 18 November 2023 | 
| 5.13.0 |  +  Fixed issue preventing no-rescan-on-reboot from functioning in Ubuntu 22.04.   | 18 November 2023 | 
| 5.12.0 |  +  Fixed issue preventing post boot conversion scripts from executing in RHEL 6 installations. <br />+  Fixed issue resulting in multiple initrd files being present on Source Servers.   | 8 November 2023 | 
| 5.11.0 |  +  Miscellaneous bug fixes.   | 2 November 2023 | 
| 5.10.0 |  +  Fixed issue preventing in-place Linux agent upgrades when proxy settings are present.   | 24 October 2023 | 
| 5.9.0 |  +  Replicating EC2 instances that were launched with marketplace product codes is no longer supported. <br />+  Fixed issue impacting initramfs generation in some Linux versions.   | 22 October 2023 | 
| 5.8.0 |  +  Miscellaneous bug fixes.   | 8 October 2023 | 
| 5.7.0 |  +  Miscellaneous bug fixes.   | 27 September 2023 | 
| 5.6.0 |  +  Installation fixes for SLES15 with UEFI. <br />+  Added support for no-rescan-on-reboot on Amazon Linux 2023.   | 14 September 2023 | 
| 5.5.0 |  +  Added support for Amazon Linux 2023 (See [Supported Operating Systems](Supported-Operating-Systems-Linux.md)). <br />+  Miscellaneous bug fixes.   | 7 September 2023 | 
| 5.4.0 |  +  Fixed a rare issue preventing OS boot if a reboot was performed immediately after a kernel update. <br />+  Added support for Oracle Linux 8.7/8.8 (See [Supported Operating Systems](Supported-Operating-Systems-Linux.md)). <br />+  Miscellaneous bug fixes.   | 7 September 2023 | 
| 5.2.0 |  +  Fixed rare issue that could result in a kernel panic in older Linux Kernels.   | 2 August 2023 | 
| 5.1.0 |  +  Fixed issue where multipath devices may not be properly detected. <br />+  Miscellaneous bug fixes.   | 26 July 2023 | 
| 5.0.0 |  +  Fixed issue preventing replication after a kernel upgrade was performed. <br />+  Miscellaneous bug fixes and security enhancements.   | 26 July 2023 | 
| 4.11.0 |  +  Enhancements for operating systems with btrfs. <br />+  Installer Enhancements.   | 22 June 2023 | 
| 4.10.0 |  +  Added support for kernel upgrades. <br />+  Fixed issue preventing replication after reinstallation on certain older operating systems. <br />+  Miscellaneous bug fixes.   | 19 May 2023 | 
| 4.8.0 |  +  Added support for no-rescan-on-reboot for btrfs. <br />+  Miscellaneous bug fixes. <br />+  Installer Enhancements.   | 22 April 2023 | 
| 4.7.0 |  +  Introduced [auto detection of new disks](volumes-drs.md#auto-replicate). <br />+  Miscellaneous bug fixes.   | 22 March 2023 | 
| 4.6.0 |  +  Introduced support for Oracle ASM Filter Driver. <br />+  Miscellaneous bug fixes and security enhancements.   | 22 March 2023 | 
| 4.5.0 |  +  Miscellaneous bug fixes and security enhancements.   | 22 February 2023 | 
| 4.4.0 |  +  Added support for RHEL 8.7 (See [Supported Operating Systems](Supported-Operating-Systems-Linux.md)).   | 16 February 2023 | 
| 4.3.0 |  +  Miscellaneous performance enhancements.   | 12 February 2023 | 
| 4.1.0 |  +  Fixed issue preventing installation on RHEL 6 Operating Systems when using UEFI. <br />+  Fixed issue with replication stalling in Windows Servers with teamed network adapters. <br />+  Fixed issue with multipath drive detection in Ubuntu 20.04 and 22.04.   | 24 January 2023 | 
| 3.7.0 |  +  Miscellaneous bug fixes and performance enhancements.   | 28 December 2022 | 
| 3.6.0 |  +  Miscellaneous bug fixes and security enhancements.   | 13 December 2022 | 
| 3.4.0 |  +  Fixed issue preventing syncing Source Servers in some foreign language Windows Server installation. <br />+  Fixed issue allowing installation without necessary flags present. <br />+  Fixed issue preventing installation via SSM. <br />+  Fixed issue preventing installation on SLES12 SP1. <br />+  Added support for no-rescan-on-reboot for RHEL 9. <br />+  Fixed issue resulting in occasional rescan after agent reinstallation on CentOS 6. <br />+  Fixed issue with no-rescan-on-reboot on CentOS 6.   | 20 October 2022 | 
| 3.3.0 |  +  Miscellaneous performance enhancements.   | 19 September 2022 | 
| 3.2.0 |  +  Added support for RHEL 5 and CentOS 5 (See [Supported Operating Systems](Supported-Operating-Systems-Linux.md)). <br />+  Miscellaneous bug fixes and performance enhancements.   | 6 September 2022 | 
| 3.1.0 |  +  Fixed issue preventing agent startup on CentOS. <br />+  Miscellaneous bug fixes and performance enhancements.   | 6 September 2022 | 
| 3.0.0 |  +  Added support for legacy Windows Server operating systems (See [Supported Operating Systems](Supported-Operating-Systems-Windows.md)). <br />+  Added [proxy support for Linux](Agent-Related-FAQ.md#Can-Proxy-Used). <br />+  Miscellaneous bug fixes and performance enhancements.   | 6 September 2022 | 