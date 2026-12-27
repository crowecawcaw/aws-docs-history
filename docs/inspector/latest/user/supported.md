

# Supported operating systems and programming languages for Amazon Inspector

 Amazon Inspector can scan software applications that are installed on the following: 
+  Amazon Elastic Compute Cloud (Amazon EC2) instances 
**Note**  
 For Amazon EC2 instances, Amazon Inspector can scan for package vulnerabilities in operating systems that support agent-based scanning. Amazon Inspector can also scan for package vulnerabilities in operating systems and programming languages that support hybrid scanning. Amazon Inspector does not scan for toolchain vulnerabilities. The version of the programming language compiler used to build the application introduces these vulnerabilities. 
+  Machine images (AMIs) that your account owns 
**Note**  
 For machine images, Amazon Inspector can scan for operating system and programming language package vulnerabilities. For the operating systems that Amazon Inspector supports for machine image scanning, see [Supported operating systems: machine image scanning](#supported-os-ami). Amazon Inspector does not scan for toolchain vulnerabilities. The version of the programming language compiler used to build the application introduces these vulnerabilities. 
+  Container images stored in Amazon Elastic Container Registry (Amazon ECR) repositories 
**Note**  
 For ECR container images, Amazon Inspector can scan for operating system and programming language package vulnerabilities. Amazon Inspector also supports scanning hardened container images. For more information, see [Supported hardened container images](#supported-os-ecr-hardened). Amazon Inspector does not scan for toolchain vulnerabilities in Rust——the version of the programming language compiler used to build the application introduces these vulnerabilities. 
+  AWS Lambda functions 
**Note**  
 For Lambda functions, Amazon Inspector can scan for programming language package vulnerabilities and code vulnerabilities. Amazon Inspector does not scan for toolchain vulnerabilities. The version of the programming language compiler used to build the application introduces these vulnerabilities. 

 When Amazon Inspector scans resources, Amazon Inspector sources more than 50 data feeds to generate findings for common vulnerabilities and exposures (CVEs). Examples of these sources include vendor security advisories, data feeds, and threat intelligence feeds, as well as the National Vulnerability Database (NVD) and MITRE. Amazon Inspector updates vulnerability data from source feeds at least once daily. 

 For Amazon Inspector to scan a resource, the resource must be running a supported operating system or using a supported programming language. The topics in this section list the operating systems, programming languages, and runtimes Amazon Inspector supports for different resources and scan types. They also list discontinued operating systems. 

**Note**  
 Amazon Inspector can provide only limited support for an operating system after a vendor discontinues support for the operating system. 

**Topics**
+ [Supported operating systems](#supported-os)
+ [Discontinued operating systems](#formerly-supported-os)
+ [Supported programming languages](#w2aac68c19)
+ [Supported runtimes](#w2aac68c21)

## Supported operating systems
<a name="supported-os"></a>

 This section lists the operating systems Amazon Inspector supports. Each table specifies the advisory source and advisory status for each operating system. 

 The **Advisory status** column lists the vendor advisory statuses that Amazon Inspector uses to generate findings for an operating system. The column can contain the following values: 

Fixed  
 The vendor has released a fix for the vulnerability. 

Open  
 The vendor has acknowledged the vulnerability but hasn't released a fix. 

Active  
 The vendor is tracking the vulnerability, and a fix isn't available yet. 

Pending  
 The vendor is preparing a fix that hasn't been released yet. 

 For some operating systems, the **Advisory source** includes additional repositories: 

RHEL  
 The advisory source includes the BaseOS repository and the EUS, E2S, and E4S repositories. For more information, see [Red Hat Enterprise Linux Life Cycle](https://access.redhat.com/support/policy/updates/errata) on the Red Hat website. 

Ubuntu  
 The advisory source includes Ubuntu Pro (esm-infra and esm-apps). For more information, see [Ubuntu Security Notices](https://ubuntu.com/security/notices) and [Expanded Security Maintenance](https://ubuntu.com/security/esm) on the Ubuntu website. 

### Supported operating systems: Amazon EC2 scanning
<a name="supported-os-ec2"></a>

 The following table lists the operating systems Amazon Inspector supports for the scanning of Amazon EC2 instances. It specifies the advisory source and advisory status for each operating system and which operating systems support [agent-based scanning](https://docs.aws.amazon.com/inspector/latest/user/scanning-ec2.html#agent-based) and [agentless scanning](https://docs.aws.amazon.com/inspector/latest/user/scanning-ec2.html#agentless). 

 When using the agent-based scanning method, you configure the SSM agent to perform continuous scans on all eligible instances. Amazon Inspector recommends that you configure a version of the SSM agent that's greater than 3.2.2086.0. For more information, see [Working with the SSM Agent](https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-agent.html) in the *Amazon EC2 Systems Manager User Guide*. 

 Linux operating system detections are supported only for the default package manager repository (rpm and dpkg). Detections don't include third-party applications, extended support repositories, or optional repositories (application streams) unless otherwise specified below. Amazon Inspector scans the running kernel for vulnerabilities. For some operating systems, like Ubuntu, a reboot is required for upgrades to show in active findings. 

 For definitions of the advisory status values and details about advisory sources, see [Supported operating systems](#supported-os). 

**Note**  
 Amazon Inspector uses the operating systems in this table to scan Google Cloud Platform (GCP) Compute Engine VM instances. Amazon Inspector doesn't install the VM scanner on VM instances that run Container-Optimized OS. 


| Operating system | Version | Advisory source | Advisory status | Agentless scan support | Agent-based scan support | 
| --- | --- | --- | --- | --- | --- | 
| AlmaLinux | 8 | CVE Errata | Fixed | Yes | Yes | 
| AlmaLinux | 9 | CVE Errata | Fixed | Yes | Yes | 
| AlmaLinux | 10 | CVE Errata | Fixed | Yes | Yes | 
| Amazon Linux 2023 (AL2023) | AL2023 | CVE Errata | Fixed | Yes | Yes | 
| Amazon Linux 2027 (AL2027) | AL2027 | CVE Errata | Fixed | Yes | Yes | 
| Bottlerocket | 1.7.0 and later | CVE Errata | Fixed | Yes | Yes | 
| Debian Server (Bookworm) | 12 | DSA CVE | Fixed, Open | Yes | Yes | 
| Debian Server (Trixie) | 13 | DSA CVE | Fixed, Open | Yes | Yes | 
| Fedora | 43 | CVE Errata | Fixed | Yes | Yes | 
| Fedora | 44 | CVE Errata | Fixed | Yes | Yes | 
| Oracle Linux | 8 | CVE Errata | Fixed | Yes | Yes | 
| Oracle Linux | 9 | CVE Errata | Fixed | Yes | Yes | 
| Oracle Linux | 10 | CVE Errata | Fixed | Yes | Yes | 
| Red Hat Enterprise Linux (RHEL) | 8 | RHEL VEX CVE | Fixed | Yes | Yes | 
| Red Hat Enterprise Linux (RHEL) | 9 | RHEL VEX CVE | Fixed | Yes | Yes | 
| Red Hat Enterprise Linux (RHEL) | 10 | RHEL VEX CVE | Fixed | Yes | Yes | 
| Rocky Linux | 8 | CVE Errata | Fixed | Yes | Yes | 
| Rocky Linux | 9 | CVE Errata | Fixed | Yes | Yes | 
| Rocky Linux | 10 | CVE Errata | Fixed | Yes | Yes | 
| SUSE Linux Enterprise Server (SLES) | 15.7 | CVE Errata | Fixed | Yes | Yes | 
| SUSE Linux Enterprise Server (SLES) | 16.0 | CVE Errata | Fixed | Yes | Yes | 
| Ubuntu (Bionic) | 18.04 | USN | Fixed, Active, Pending | Yes | Yes | 
| Ubuntu (Focal) | 20.04 | USN | Fixed, Active, Pending | Yes | Yes | 
| Ubuntu (Jammy) | 22.04 | USN | Fixed, Active, Pending | Yes | Yes | 
| Ubuntu (Noble) | 24.04 | USN | Fixed, Active, Pending | Yes | Yes | 
| Ubuntu (Resolute) | 26.04 | USN | Fixed, Active, Pending | Yes | Yes | 
| Windows Server | 2016 | MSKB | Fixed | Yes | Yes | 
| Windows Server | 2019 | MSKB | Fixed | Yes | Yes | 
| Windows Server | 2022 | MSKB | Fixed | Yes | Yes | 
| Windows Server | 2025 | MSKB | Fixed | Yes | Yes | 
| macOS (Mojave) | 10.14 | APPLE-SA | Fixed | No | Yes | 
| macOS (Catalina) | 10.15 | APPLE-SA | Fixed | No | Yes | 
| macOS (Big Sur) | 11 | APPLE-SA | Fixed | No | Yes | 
| macOS (Monterey) | 12 | APPLE-SA | Fixed | No | Yes | 
| macOS (Ventura) | 13 | APPLE-SA | Fixed | No | Yes | 
| macOS (Sonoma) | 14 | APPLE-SA | Fixed | No | Yes | 
| macOS (Sequoia) | 15 | APPLE-SA | Fixed | No | Yes | 
| macOS (Tahoe) | 26 | APPLE-SA | Fixed | No | Yes | 

### Supported operating systems: machine image scanning
<a name="supported-os-ami"></a>

 The following table lists the operating systems Amazon Inspector supports for the scanning of machine images (AMIs). It specifies the advisory source and advisory status for each operating system. 

 Machine image scanning doesn't use an agent. Amazon Inspector reads the software inventory directly from the Amazon EBS snapshots that back the image, so you don't need to install the SSM Agent or launch an instance from the image. For more information, see [Scanning machine images with Amazon Inspector](scanning-machine-images.md). 

 Linux operating system detections are supported only for the default package manager repository (rpm and dpkg). Detections don't include third-party applications, extended support repositories, or optional repositories (application streams) unless otherwise specified below. 

 The snapshots that back the machine image must use a supported file system format: `ext3`, `ext4`, `ntfs`, or `xfs`. For more information about supported file system formats, see [Eligible machine images](scanning-machine-images.md#machine-image-eligible). 

**Note**  
 Amazon Inspector doesn't support machine image scanning for macOS. Amazon Inspector reports a scan status of `UNSUPPORTED_OS` for a machine image that runs an operating system that isn't listed in the following table, and for a machine image whose snapshots use a configuration that Amazon Inspector can't read, such as Logical Volume Manager (LVM). 

 For definitions of the advisory status values and details about advisory sources, see [Supported operating systems](#supported-os). 


**Supported operating systems for machine image scanning**  

| Operating system | Version | Advisory source | Advisory status | 
| --- | --- | --- | --- | 
| AlmaLinux | 8 | CVE Errata | Fixed | 
| AlmaLinux | 9 | CVE Errata | Fixed | 
| AlmaLinux | 10 | CVE Errata | Fixed | 
| Amazon Linux 2023 (AL2023) | AL2023 | CVE Errata | Fixed | 
| Bottlerocket | 1.7.0 and later | CVE Errata | Fixed | 
| Debian Server (Bookworm) | 12 | DSA CVE | Fixed, Open | 
| Debian Server (Trixie) | 13 | DSA CVE | Fixed, Open | 
| Fedora | 43 | CVE Errata | Fixed | 
| Fedora | 44 | CVE Errata | Fixed | 
| Oracle Linux | 8 | CVE Errata | Fixed | 
| Oracle Linux | 9 | CVE Errata | Fixed | 
| Oracle Linux | 10 | CVE Errata | Fixed | 
| Red Hat Enterprise Linux (RHEL) | 8 | RHEL VEX CVE | Fixed | 
| Red Hat Enterprise Linux (RHEL) | 9 | RHEL VEX CVE | Fixed | 
| Red Hat Enterprise Linux (RHEL) | 10 | RHEL VEX CVE | Fixed | 
| Rocky Linux | 8 | CVE Errata | Fixed | 
| Rocky Linux | 9 | CVE Errata | Fixed | 
| Rocky Linux | 10 | CVE Errata | Fixed | 
| SUSE Linux Enterprise Server (SLES) | 15.7 | CVE Errata | Fixed | 
| SUSE Linux Enterprise Server (SLES) | 16.0 | CVE Errata | Fixed | 
| Ubuntu (Bionic) | 18.04 | USN | Fixed, Active, Pending | 
| Ubuntu (Focal) | 20.04 | USN | Fixed, Active, Pending | 
| Ubuntu (Jammy) | 22.04 | USN | Fixed, Active, Pending | 
| Ubuntu (Noble) | 24.04 | USN | Fixed, Active, Pending | 
| Ubuntu (Resolute) | 26.04 | USN | Fixed, Active, Pending | 
| Windows Server | 2016 | MSKB | Fixed | 
| Windows Server | 2019 | MSKB | Fixed | 
| Windows Server | 2022 | MSKB | Fixed | 
| Windows Server | 2025 | MSKB | Fixed | 

### Supported operating systems: Amazon ECR scanning with Amazon Inspector
<a name="supported-os-ecr"></a>

 The following table lists the operating systems Amazon Inspector supports for the scanning of container images in Amazon ECR repositories. It also specifies the advisory source and advisory status for each operating system. 

 For definitions of the advisory status values and details about advisory sources, see [Supported operating systems](#supported-os). 

**Note**  
 Amazon Inspector uses the operating systems in this table to scan container images in Google Cloud Platform (GCP) Artifact Registry. Amazon Inspector scans images in standard Docker-format repositories only. 


| Operating system | Version | Advisory source | Advisory status | Basic scanning | Enhanced scanning | 
| --- | --- | --- | --- | --- | --- | 
| AlmaLinux | 8 | CVE Errata | Fixed | Yes | Yes | 
| AlmaLinux | 9 | CVE Errata | Fixed | Yes | Yes | 
| AlmaLinux | 10 | CVE Errata | Fixed | Yes | Yes | 
| Alpine Linux | 3.22 | CVE Errata | Fixed | Yes | Yes | 
| Alpine Linux | 3.23 | CVE Errata | Fixed | Yes | Yes | 
| Alpine Linux | 3.24 | CVE Errata | Fixed | Yes | Yes | 
| Alpine Linux | 3.25 | CVE Errata | Fixed | Yes | Yes | 
| Alpine Linux | 3.26 (edge) | CVE Errata | Fixed | Yes | No | 
| Amazon Linux 2023 (AL2023) | AL2023 | CVE Errata | Fixed | Yes | Yes | 
| Amazon Linux 2027 (AL2027) | AL2027 | CVE Errata | Fixed | No | Yes | 
| Azure Linux | 3 | CVE Errata | Fixed | Yes | Yes | 
| BusyBox | – | MITRE CVE | Fixed | Yes | Yes | 
| Debian Server (Bookworm) | 12 | DSA CVE | Fixed, Open | Yes | Yes | 
| Debian Server (Trixie) | 13 | DSA CVE | Fixed, Open | Yes | Yes | 
| Fedora | 43 | CVE Errata | Fixed | Yes | Yes | 
| Fedora | 44 | CVE Errata | Fixed | Yes | Yes | 
| Fedora | 45 | CVE Errata | Fixed | Yes | No | 
| Oracle Linux | 8 | CVE Errata | Fixed | Yes | Yes | 
| Oracle Linux | 9 | CVE Errata | Fixed | Yes | Yes | 
| Oracle Linux | 10 | CVE Errata | Fixed | Yes | Yes | 
| Photon OS | 4 | CVE Errata | Fixed | Yes | Yes | 
| Photon OS | 5 | CVE Errata | Fixed | Yes | Yes | 
| Red Hat Enterprise Linux (RHEL) | 8 | RHEL VEX CVE | Fixed | Yes | Yes | 
| Red Hat Enterprise Linux (RHEL) | 9 | RHEL VEX CVE | Fixed | Yes | Yes | 
| Red Hat Enterprise Linux (RHEL) | 10 | RHEL VEX CVE | Fixed | Yes | Yes | 
| Rocky Linux | 8 | CVE Errata | Fixed | Yes | Yes | 
| Rocky Linux | 9 | CVE Errata | Fixed | Yes | Yes | 
| Rocky Linux | 10 | CVE Errata | Fixed | Yes | Yes | 
| SUSE Linux Enterprise Server (SLES) | 15.7 | CVE Errata | Fixed | Yes | Yes | 
| SUSE Linux Enterprise Server (SLES) | 16.0 | CVE Errata | Fixed | Yes | Yes | 
| Ubuntu (Bionic) | 18.04 | USN | Fixed, Active, Pending | Yes | Yes | 
| Ubuntu (Focal) | 20.04 | USN | Fixed, Active, Pending | Yes | Yes | 
| Ubuntu (Jammy) | 22.04 | USN | Fixed, Active, Pending | Yes | Yes | 
| Ubuntu (Noble) | 24.04 | USN | Fixed, Active, Pending | Yes | Yes | 
| Ubuntu (Resolute) | 26.04 | USN | Fixed, Active, Pending | Yes | Yes | 
| Windows Server | 2019 | MSKB | Fixed | Yes | No | 
| Windows Server | 2022 | MSKB | Fixed | Yes | No | 
| Windows Server | 2025 | MSKB | Fixed | Yes | No | 

#### Supported hardened container images
<a name="supported-os-ecr-hardened"></a>

 The following table lists the hardened container images that Amazon Inspector supports for Amazon ECR scanning. 


| Operating system | Version | Advisory source | Advisory status | Basic scanning | Enhanced scanning | 
| --- | --- | --- | --- | --- | --- | 
| Chainguard | – | OSV | Fixed | Yes | Yes | 
| Chiseled Ubuntu | – | USN | Fixed | Yes | Yes | 
| CleanStart | – | OSV | Fixed | Yes | No | 
| Echo | 2 | CVE Errata | Fixed | Yes | Yes | 
| Hummingbird OS | – | RHEL VEX CVE | Fixed | Yes | Yes | 
| Wolfi | – | OSV | Fixed | Yes | Yes | 

### Supported operating systems: CIS scanning
<a name="supported-os-cis"></a>

 The following table lists the operating systems Amazon Inspector supports for CIS scans. It also specifies the CIS benchmark version for each operating system. 

**Note**  
 CIS standards are intended for x86\_64 operating systems. Some checks might not be evaluated or might return invalid remediation instructions on ARM-based resources. 


| Operating system | Version | CIS benchmark version | 
| --- | --- | --- | 
| Amazon Linux 2023 | AL2023 | 1.0.0 | 
| Red Hat Enterprise Linux (RHEL) | 8 | 4.0.0 | 
| Red Hat Enterprise Linux (RHEL) | 9 | 2.0.0 | 
| Rocky Linux | 8 | 3.0.0 | 
| Rocky Linux | 9 | 2.0.0 | 
| SUSE Linux Enterprise Server | 15 | 2.0.1 | 
| Ubuntu (Focal) | 20.04 | 3.0.0 | 
| Ubuntu (Jammy) | 22.04 | 3.0.0 | 
| Ubuntu (Noble) | 24.04 | 2.0.0 | 
| Windows Server | 2016 | 4.0.0 | 
| Windows Server | 2019 | 5.0.0 | 
| Windows Server | 2022 | 5.0.0 | 
| Windows Server | 2025 | 2.0.0 | 

### Supported operating systems: Amazon Inspector Scan API
<a name="supported-os-scan-inspector-scan"></a>

 The following table lists the supported operating systems for the Amazon Inspector Scan API. For more information, see [ScanSbom](https://docs.aws.amazon.com/inspector/v2/APIReference/API_scan_ScanSbom.html) in the *Amazon Inspector V2 API Reference*. 


| Operating system | Version | 
| --- | --- | 
| AlmaLinux | 8 | 
| AlmaLinux | 9 | 
| AlmaLinux | 10 | 
| Alpine Linux | 3.22 | 
| Alpine Linux | 3.23 | 
| Alpine Linux | 3.24 | 
| Alpine Linux | 3.25 | 
| Alpine Linux | 3.26 (edge) | 
| Amazon Linux 2023 (AL2023) | AL2023 | 
| Azure Linux | 3 | 
| Azure Linux | 4 | 
| Bottlerocket | – | 
| BusyBox | 1.36.0\+ | 
| Chainguard | – | 
| CleanStart | – | 
| Debian Server (Bookworm) | 12 | 
| Debian Server (Trixie) | 13 | 
| Debian Sid | – | 
| Echo | 2 | 
| Fedora | 43 | 
| Fedora | 44 | 
| Fedora | 45 | 
| Hummingbird OS | – | 
| macOS | 11\+ | 
| Oracle Linux | 8 | 
| Oracle Linux | 9 | 
| Oracle Linux | 10 | 
| Photon OS | 4 | 
| Photon OS | 5 | 
| Red Hat Enterprise Linux (RHEL) | 8 | 
| Red Hat Enterprise Linux (RHEL) | 9 | 
| Red Hat Enterprise Linux (RHEL) | 10 | 
| Rocky Linux | 8 | 
| Rocky Linux | 9 | 
| Rocky Linux | 10 | 
| SUSE Linux Enterprise Server (SLES) | 15.7 | 
| SUSE Linux Enterprise Server (SLES) | 16.0 | 
| Ubuntu (Bionic) | 18.04 | 
| Ubuntu (Focal) | 20.04 | 
| Ubuntu (Jammy) | 22.04 | 
| Ubuntu (Noble) | 24.04 | 
| Ubuntu (Resolute) | 26.04 | 
| Ubuntu (Stonking) | 26.10 | 
| Wolfi | – | 
| Windows Server | 2016 | 
| Windows Server | 2019 | 
| Windows Server | 2022 | 
| Windows Server | 2025 | 

## Discontinued operating systems
<a name="formerly-supported-os"></a>

 The following table lists operating systems that have been discontinued and when they were discontinued. 

 Even though Amazon Inspector doesn't provide full support for discontinued operating systems, Amazon Inspector continues to scan Amazon EC2 instances and Amazon ECR container images running them. As a security best practice, Amazon Inspector generates a CRITICAL finding for resources using a discontinued operating system and recommends moving to a supported version. Findings that Amazon Inspector generates for discontinued operating systems should be used for informational purposes only. 

 In accordance with vendor policy, discontinued operating systems no longer receive patch updates or security advisories. Vendors can also remove existing security advisories and detections from their feeds for operating systems that reach the end of standard support. As a result, Amazon Inspector stops generating findings for discontinued operating systems 12 months after the associated dates listed below. 


| Operating system | Version | Discontinued | 
| --- | --- | --- | 
| Alpine Linux | 3.2 | May 1, 2017 | 
| Alpine Linux | 3.3 | November 1, 2017 | 
| Alpine Linux | 3.4 | May 1, 2018 | 
| Alpine Linux | 3.5 | November 1, 2018 | 
| Alpine Linux | 3.6 | May 1, 2019 | 
| Alpine Linux | 3.7 | November 1, 2019 | 
| Alpine Linux | 3.8 | May 1, 2020 | 
| Alpine Linux | 3.9 | November 1, 2020 | 
| Alpine Linux | 3.10 | May 1, 2021 | 
| Alpine Linux | 3.11 | November 1, 2021 | 
| Alpine Linux | 3.12 | May 1, 2022 | 
| Alpine Linux | 3.13 | November 1, 2022 | 
| Alpine Linux | 3.14 | May 1, 2023 | 
| Alpine Linux | 3.15 | November 1, 2023 | 
| Alpine Linux | 3.16 | May 23, 2024 | 
| Alpine Linux | 3.17 | November 22, 2024 | 
| Alpine Linux | 3.18 | May 9, 2025 | 
| Alpine Linux | 3.19 | November 1, 2025 | 
| Alpine Linux | 3.20 | April 1, 2026 | 
| Alpine Linux | 3.21 | November 1, 2026 | 
| Amazon Linux (AL1) | 2012 | December 31, 2021 | 
| Amazon Linux 2 (AL2) | AL2 | June 30, 2026 | 
| CentOS Linux (CentOS) | 7 | June 30, 2024 | 
| CentOS Linux (CentOS) | 8 | December 31, 2021 | 
| Debian Server (Jessie) | 8 | June 30, 2020 | 
| Debian Server (Stretch) | 9 | June 30, 2022 | 
| Debian Server (Buster) | 10 | June 30, 2024 | 
| Debian Server (Bullseye) | 11 | August 31, 2026 | 
| Fedora | 33 | November 30, 2021 | 
| Fedora | 34 | June 7, 2022 | 
| Fedora | 35 | December 13, 2022 | 
| Fedora | 36 | May 16, 2023 | 
| Fedora | 37 | December 15, 2023 | 
| Fedora | 38 | May 21, 2024 | 
| Fedora | 39 | November 26, 2024 | 
| Fedora | 40 | May 13, 2025 | 
| Fedora | 41 | November 19, 2025 | 
| Fedora | 42 | May 13, 2026 | 
| MinimOS | – | October 22, 2026 | 
| OpenSUSE Leap | 15.2 | December 1, 2021 | 
| OpenSUSE Leap | 15.3 | December 1, 2022 | 
| OpenSUSE Leap | 15.4 | December 7, 2023 | 
| OpenSUSE Leap | 15.5 | December 31, 2024 | 
| OpenSUSE Leap | 15.6 | April 30, 2026 | 
| Oracle Linux | 6 | March 1, 2021 | 
| Oracle Linux | 7 | December 31, 2024 | 
| Photon OS | 2 | December 2, 2021 | 
| Photon OS | 3 | March 1, 2024 | 
| Red Hat Enterprise Linux (RHEL) | 6 | June 30, 2020 | 
| Red Hat Enterprise Linux (RHEL) | 7 | June 30, 2024 | 
| SUSE Linux Enterprise Server (SLES) | 12 | June 30, 2016 | 
| SUSE Linux Enterprise Server (SLES) | 12.1 | May 31, 2017 | 
| SUSE Linux Enterprise Server (SLES) | 12.2 | March 31, 2018 | 
| SUSE Linux Enterprise Server (SLES) | 12.3 | June 30, 2019 | 
| SUSE Linux Enterprise Server (SLES) | 12.4 | June 30, 2020 | 
| SUSE Linux Enterprise Server (SLES) | 12.5 | October 31, 2024 | 
| SUSE Linux Enterprise Server (SLES) | 15 | December 31, 2019 | 
| SUSE Linux Enterprise Server (SLES) | 15.1 | January 31, 2021 | 
| SUSE Linux Enterprise Server (SLES) | 15.2 | December 31, 2021 | 
| SUSE Linux Enterprise Server (SLES) | 15.3 | December 31, 2022 | 
| SUSE Linux Enterprise Server (SLES) | 15.4 | December 31, 2023 | 
| SUSE Linux Enterprise Server (SLES) | 15.5 | December 31, 2024 | 
| SUSE Linux Enterprise Server (SLES) | 15.6 | December 31, 2025 | 
| Ubuntu (Precise) | 12.04 | April 28, 2017 | 
| Ubuntu (Trusty) | 14.04 | April 1, 2024 | 
| Ubuntu (Xenial) | 16.04 | April 1, 2026 | 
| Ubuntu (Groovy) | 20.10 | July 22, 2021 | 
| Ubuntu (Hirsute) | 21.04 | January 20, 2022 | 
| Ubuntu (Impish) | 21.10 | July 31, 2022 | 
| Ubuntu (Kinetic) | 22.10 | July 20, 2023 | 
| Ubuntu (Lunar) | 23.04 | January 25, 2024 | 
| Ubuntu (Mantic) | 23.10 | July 11, 2024 | 
| Ubuntu (Oracular) | 24.10 | July 10, 2025 | 
| Ubuntu (Plucky) | 25.04 | January 15, 2026 | 
| Ubuntu (Questing) | 25.10 | July 9, 2026 | 
| Windows Server | 2012 | October 10, 2023 | 
| Windows Server | 2012 R2 | October 10, 2023 | 

## Supported programming languages
<a name="w2aac68c19"></a>

 This section lists the programming languages Amazon Inspector supports. 

### Supported programming languages: Amazon EC2 agentless scanning
<a name="supported-programming-languages-agentless"></a>

 Amazon Inspector currently supports the following programming languages when performing agentless scans on eligible Amazon EC2 instances. For more information, see [agentless scanning](https://docs.aws.amazon.com/inspector/latest/user/scanning-ec2.html#agentless). 

**Note**  
 Amazon Inspector doesn't scan for toolchain vulnerabilities in Go and Rust. The version of the programming language compiler used to build the application introduces these vulnerabilities. 
+ C\#
+ Go
+ Java
+ JavaScript
+ PHP
+ Python
+ Ruby
+ Rust

### Supported programming languages: Amazon Inspector VM Scanner
<a name="supported-programming-languages-enhanced-ec2-scanning"></a>

 The Amazon Inspector VM Scanner supports the same programming languages as Amazon EC2 agentless scanning. For the list of supported languages, see [Supported programming languages: Amazon EC2 agentless scanning](#supported-programming-languages-agentless). 

### Supported programming languages: Amazon Inspector SSM plugin
<a name="supported-programming-languages-deep-inspection"></a>

 Amazon Inspector currently supports the following programming languages when performing deep inspection scans on Amazon EC2 Linux instances using the Amazon Inspector SSM plugin. Deep inspection through the Amazon Inspector SSM plugin supports a subset of the programming languages supported by the Amazon Inspector VM Scanner. For more information, see [Amazon Inspector deep inspection for Linux-based Amazon EC2 instances](deep-inspection.md). 

 The languages listed here apply to deep inspection through the Amazon Inspector SSM plugin on Linux instances. For deep inspection with Enhanced EC2 Scanning (the Amazon Inspector VM Scanner), see [Amazon Inspector VM Scanner](https://docs.aws.amazon.com/inspector/latest/user/inspector-vm-scanner.html). The Amazon Inspector VM Scanner supports Linux, Windows, and macOS instances. 
+ Java (.ear, .jar, .par, and .war archive formats)
+ JavaScript
+ Python

 Amazon Inspector uses Systems Manager Distributor to deploy the plugin for deep inspection of your Amazon EC2 instance. 

**Note**  
Deep inspection is not supported for Bottlerocket operating systems.

 To perform deep inspection scans, Systems Manager Distributor and Amazon Inspector must support your Amazon EC2 instance operating system. For information about supported operating systems in Systems Manager Distributor, see [Supported package platforms and architectures](https://docs.aws.amazon.com/systems-manager/latest/userguide/distributor.html#what-is-a-package-platforms) in the *Systems Manager User Guide*. 

### Supported programming languages: Amazon ECR scanning
<a name="supported-programming-languages-ecr"></a>

 Amazon Inspector currently supports the following programming languages when scanning container images in Amazon ECR repositories: 

**Note**  
 Amazon Inspector doesn't scan for toolchain vulnerabilities in Rust. The version of the programming language compiler used to build the application introduces these vulnerabilities. For Python, Java, and JavaScript applications using Chainguard Libraries or Echo Libraries, Amazon Inspector recognizes the back-ported security fixes and excludes them from findings. For more information, see [Chainguard Libraries](https://www.chainguard.dev/libraries) on the Chainguard website and [Echo Libraries](https://www.echo.ai/product/libraries) on the Echo website. 
+ C\#
+ Go
+ Go toolchain
+ Java (including Chainguard and Echo Libraries)
+ Java JDK
+ JavaScript (including Echo Libraries)
+ PHP
+ Python (including Chainguard and Echo Libraries)
+ Ruby
+ Rust

## Supported runtimes
<a name="w2aac68c21"></a>

 This section lists the runtimes Amazon Inspector supports. 

### Supported runtimes: Amazon Inspector Lambda standard scanning
<a name="supported-programming-languages-lambda-standard"></a>

 Amazon Inspector Lambda standard scanning currently supports the following runtimes for the programming languages it can use when scanning Lambda functions for vulnerabilities in third-party software packages: 

**Note**  
 Amazon Inspector doesn't scan for toolchain vulnerabilities in Rust. The version of the programming language compiler used to build the application introduces these vulnerabilities. 
+ Go
  + go1.x
+ Java
  + java8
  + java8.al2
  + java11
  + java17
  + java21
  + java25
+ .NET
  + .NET 6
  + .NET 8
  + .NET 10
+ Node.js
  + nodejs12.x
  + nodejs14.x
  + nodejs16.x
  + nodejs18.x
  + nodejs20.x
  + nodejs22.x
  + nodejs24.x
  + nodejs26.x
+ Python
  + python3.7
  + python3.8
  + python3.9
  + python3.10
  + python3.11
  + python3.12
  + python3.13
  + python3.14
+ Ruby
  + ruby2.7
  + ruby3.2
  + ruby3.3
+ Custom runtimes
  + AL2
  + AL2023

### Supported runtimes: Amazon Inspector Lambda code scanning
<a name="supported-programming-languages-lambda-code"></a>

 Amazon Inspector Lambda code scanning currently supports the following runtimes for the programming languages it can use when scanning Lambda functions for vulnerabilities in code: 
+ Java
  + java8
  + java8.al2
  + java11
  + java17
  + java21
  + java25
+ .NET
  + .NET 6
  + .NET 8
+ Node.js
  + nodejs12.x
  + nodejs14.x
  + nodejs16.x
  + nodejs18.x
  + nodejs20.x
  + nodejs22.x
  + nodejs24.x
  + nodejs26.x
+ Python
  + python3.7
  + python3.8
  + python3.9
  + python3.10
  + python3.11
  + python3.12
  + python3.13
  + python3.14
+ Ruby
  + ruby2.7
  + ruby3.2
  + ruby3.3

### Supported runtimes: Google Cloud Platform function scanning
<a name="supported-programming-languages-gcp-functions"></a>

 Amazon Inspector currently supports the following runtimes for the programming languages it can use when scanning the deployed source of Cloud Run functions, including 1st gen and 2nd gen functions, for vulnerabilities in third-party software packages: 

**Note**  
 Amazon Inspector doesn't scan Cloud Run function code for code vulnerabilities. Amazon Inspector scans only Cloud Run functions. It doesn't scan Cloud Run services or jobs as functions. 
+ Go
  + go122
  + go123
  + go124
  + go125
  + go126
+ Java
  + java17
  + java21
  + java25
+ .NET
  + dotnet8
  + dotnet10
+ Node.js
  + nodejs20
  + nodejs22
  + nodejs24
+ Python
  + python310
  + python311
  + python312
  + python313
  + python314
+ Ruby
  + ruby32
  + ruby33

 Amazon Inspector doesn't support nodejs26, ruby34, ruby40, or any PHP runtime. A function that uses an unsupported runtime shows as unsupported in coverage and gets no findings. 