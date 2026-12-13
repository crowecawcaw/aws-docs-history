

# Track ENA Windows driver version releases

Windows AMIs include the ENA Windows driver to enable enhanced networking.

For Windows Server versions 2016 and above, we recommend that you use the latest driver version. For earlier versions of Windows Server, refer to the following table to determine which ENA driver version to use.


| Windows Server version | ENA driver version | 
| --- | --- | 
| Windows Server 2012 R2 | 2.6.0 and earlier | 
| Windows Server 2012 | 2.6.0 and earlier | 
| Windows Server 2008 R2 | 2.2.3 and earlier | 

## ENA Windows driver version history
<a name="ena-win-driver-release-history"></a>

The following table summarizes the changes for each release.


| Driver version | Details | Release date | 
| --- | --- | --- | 
| [2.12.0](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/x64/2.12.0/AwsEnaNetworkDriver.zip) |  +  Added support for dynamic queue allocation with scaling up to 128 I/O queues, subject to instance type limits. <br />+  Increased the maximum Receive Buffers setting to 16384, subject to instance type limits.  <br />+  Fixed a race condition during adapter reset and queue teardown that could free Rx buffers still in use by the device, leading to memory corruption. <br />+  Improved stability and fixed minor issues in input validation, statistics reporting, and event logging.   | November 16, 2026 | 
| [2.11.0](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/x64/2.11.0/AwsEnaNetworkDriver.zip) |  +  Added support for dynamic queue allocation with scaling up to 64 I/O queues, subject to instance type limits.  <br />+  Fixed missing handling of error conditions when retrieving the physical DMA address width from the device.   | August 1, 2025 | 
| [2.10.0](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/x64/2.10.0/AwsEnaNetworkDriver.zip) |  +  Fixed improper handling of memory allocation failures during queue initialization to prevent unexpected reboots. <br />+  Fixed possible misconfiguration of network offloads where device capabilities were ignored.   | June 24, 2025 | 
| [2.9.0](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/x64/2.9.0/AwsEnaNetworkDriver.zip) |  +  Added support for asynchronous reset requests initiated by the device. <br />+  Added support for handling the maximum large LLQ depth value provided by the device. <br />+  Added Event ID `58001` in the Windows Event Viewer to enhance visibility into unexpected power state transitions caused by device misconfiguration.  <br />+  Fixed improper handling of memory allocation failures during device initialization to prevent unexpected reboots. <br />+  Fixed an issue in the interrupt service routine that could enqueue a DPC during device stop, preventing unexpected reboots.   | December 12, 2024 | 
| [2.8.0](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/x64/2.8.0/AwsEnaNetworkDriver.zip) |  +  Fixed a race condition in the complete flow of egress network buffer list (NBL) processing, which could lead to memory corruption caused by attempting to release an NBL that was already released. <br />+  Fixed misdetection of L3 protocol when disabling all LSO and checksum offloads that could lead to unexpected behavior.   | September 30, 2024 | 
| [2.7.0](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/x64/2.7.0/AwsEnaNetworkDriver.zip) |  +  Removed support for Windows Server 2012 (Windows 8) and Windows Server 2012 R2 (Windows 8.1). These operating system versions have reached the end of support from AWS. Driver install will fail on Windows Server 2012 and earlier. <br />+  Added support for offloading IPv6 Tx checksum calculation to the device. <br />+  Added wide Low Latency Queuing (LLQ) support. This is dynamically enabled based on device recommendation. You can override this setting with the new "WideLLQ" registry key. <br />+  Added reporting for packet drops resulting from Rx overrun, which indicates insufficient space in the Rx ring for incoming packets. <br />+  Added support for suboptimal configuration notifications from the device. See event ID `59000` in the Windows event viewer.  <br />+  Avoid unnecessary device reset caused by Tx packets with headers that exceed the maximum Low Latency Queuing (LLQ) header size.   | May 1, 2024 | 
| [2.6.0](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/x64/2.6.0/AwsEnaNetworkDriver.zip) |  +  Adds the following network performance metrics for instance types that support ENA Express.   `ena_srd_mode`   `ena_srd_tx_pkts`   `ena_srd_eligible_tx_pkts`   `ena_srd_rx_pkts`   `ena_srd_resource_utilization`   <br />+  Adds `conntrack_allowance_available` network performance metric for Nitro based instance types. <br />+  Adds new adapter reset reason due to detection of RX data corruption. <br />+  Updates driver logging infrastructure.  <br />+  Prevents adapter reset in the event that CPU starvation causes a network performance metrics update to fail. <br />+  Prevents false detection of an interruption to the device heartbeat. <br />+  Fixes driver installation script to support downgrade operation. <br />+  Fixes the receive error count statistic.   | June 20, 2023 | 
| 2.5.0 |   Announcement ENA Windows driver version 2.5.0 has been rolled back due to failure to initialize on the Windows domain controller. Windows Client and Windows Server are unaffected.   | February 17, 2023 | 
| [2.4.0](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/x64/2.4.0/AwsEnaNetworkDriver.zip) |  +  Adds support for Windows Server 2022. <br />+  Removes support for Windows Server 2008 R2. <br />+  Sets Low Latency Queuing (LLQ) to always on to improve performance on sixth generation Amazon EC2 instances.  <br />+  Fixes a failure to publish network performance metrics to the Performance Counters for Windows (PCW) system. <br />+  Fixes a memory leak during the registry key reading operation.  <br />+  Prevents an infinite reset loop in the event of an unrecoverable error during the adapter reset process.   | April 28, 2022 | 
| 2.2.4 |   Announcement ENA Windows driver version 2.2.4 has been rolled back due to potential performance degradation on the sixth generation EC2 instances. We recommend that you downgrade the driver, using one of the following methods:  <br />+  Install the previous version  Download the previous version package from the link in this table (version 2.2.3).   Run the **install.ps1** PowerShell installation script.   For more details for pre- and post-installation steps see [Enable enhanced networking on Windows](enabling_enhanced_networking.md#enable-enhanced-networking-ena-windows). <br />+  Use Amazon EC2 Systems Manager for a bulk update  Perform a bulk update via SSM document `AWS-ConfigureAWSPackage`, with the following parameters:   **Name**: AwsEnaNetworkDriver   **Version**: 2.2.3       | October 26, 2021 | 
| [2.2.3](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/x64/2.2.3/AwsEnaNetworkDriver.zip) |  +  Adds support for new Nitro cards with up to 400 Gbps instance networking.  <br />+  Fixes race condition between system time change and system time query by the ENA driver, which causes false-positive detection of HW unresponsiveness. <br />  Announcement Windows ENA driver version 2.2.3 is the final version that supports Windows Server 2008 R2. Currently available instance types that use ENA will continue to be supported on Windows Server 2008 R2, and the drivers are available by download. No future instance types will support Windows Server 2008 R2, and you cannot launch, import, or migrate Windows Server 2008 R2 images to future instance types.    | March 25, 2021 | 
| [2.2.2](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/2.2.2/AwsEnaNetworkDriver.zip) |  +  Adds support to query network adapter performance metrics with CloudWatch and the Performance Counters for Windows consumers.  <br />+  Fixes performance issues on bare metal instances.  | December 21, 2020 | 
| [2.2.1](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/2.2.1/AwsEnaNetworkDriver.zip) |  +  Adds a method to allow the host to query the Elastic Network Adapter for network performance metrics.  | October 1, 2020 | 
| [2.2.0](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/2.2.0/AwsEnaNetworkDriver.zip) |  +  Adds support for next generation hardware types. <br />+  Improves instance start time after resuming from stop-hibernate, and eliminates false positive ENA error messages.   <br />+  Optimizes processing of inbound traffic. <br />+  Improves shared memory management in low resource environment.   <br />+  Avoids system crash upon ENA device removal in rare scenario where driver fails to reset.   | August 12, 2020 | 
| [2.1.5](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/2.1.5/AwsEnaNetworkDriver.zip) |  +  Fixes occasional network adapter initialization failure on bare metal instances.  | June 23, 2020 | 
| [2.1.4](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/2.1.4/AwsEnaNetworkDriver.zip) |  +  Prevent connectivity issues caused by corrupted LSO packet metadata arriving from the network stack. <br />+  Prevent system crash caused by a rare race condition that results in accessing an already released packet memory.   | November 25, 2019 | 
| [2.1.2](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/2.1.2/AwsEnaNetworkDriver.zip) |  +  Added support for vendor ID report to allow OS to generate MAC-based UUIDs.  <br />+  Improved DHCP network configuration performance during initialization. <br />+  Properly calculate L4 checksum on inbound IPv6 traffic when the maximum transmission unit (MTU) exceeds 4K. <br />+  General improvements to driver stability and minor bug fixes.   | November 4, 2019 | 
| [2.1.1](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/2.1.1/AwsEnaNetworkDriver.zip) |  +  Prevent drops of highly fragmented TCP LSO packets arriving from operating system. <br />+  Properly handle Encapsulating Security Payload (ESP) protocol within the IPSec in IPv6 networks.   | September 16, 2019 | 
| [2.1.0](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/2.1.0/AwsEnaNetworkDriver.zip) | ENA Windows driver v2.1 introduces new ENA device capabilities, provides a performance boost, adds new features, and includes multiple stability improvements.<br />+  Use standardized Windows registry key for Jumbo frames configuration. <br />+  Allow VLAN ID setting through the ENA driver properties GUI. <br />+  Improved Recovery flows   Improved failure identification mechanism.   Added support for tunable recovery parameters.   <br />+  Support up to 32 I/O queues for newer EC2 instances that have more than 8 vCPUs. <br />+  \~90% reduction of driver memory footprint. <br />+  Reduced transmit path latency. <br />+  Support for receive checksum offload. <br />+  Performance optimization for heavily loaded system (optimized usage of locking mechanisms). <br />+  Further enhancements to reduce CPU utilization and improve system responsiveness under load. <br />+  Fix crash due to invalid parsing of non-contiguous Tx headers. <br />+  Fix driver v1.5 crash during the elastic network interface detach on Bare Metal instances. <br />+  Fix LSO pseudo-header checksum calculation error over IPv6. <br />+  Fix potential memory resource leak upon initialization failure. <br />+  Disable TCP/UDP checksum offload for IPv4 fragments. <br />+  Fix for VLAN configuration. VLAN was incorrectly disabled when only VLAN priority should have been disabled.  <br />+  Enable correct parsing of custom driver messages by the event viewer. <br />+  Fix failure to initialize driver due to invalid timestamp handling. <br />+  Fix race condition between data processing and ENA device disabling.  | July 1, 2019 | 
| [1.5.0](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/1.5.0/AwsEnaNetworkDriver.zip) |  +  Improved stability and performance fixes. <br />+  Receive Buffers can now be configured up to a value of 8192 in Advanced Properties of the ENA NIC. <br />+  Default Receive Buffers of 1k.   | October 4, 2018 | 
| [1.2.3](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/1.2.3/AwsEnaNetworkDriver.zip) | Includes reliability fixes and unifies support for Windows Server 2008 R2 through Windows Server 2016. | February 13, 2018 | 
| [1.0.8](https://s3.amazonaws.com/ec2-windows-drivers-downloads/ENA/1.0.8/AwsEnaNetworkDriver.zip) | The initial release. Included in AMIs for Windows Server 2008 R2, Windows Server 2012 RTM, Windows Server 2012 R2, and Windows Server 2016. | July 2016 | 

## Subscribe to ENA Windows driver release notifications from Amazon SNS
<a name="ena-win-driver-release-notification"></a>

Amazon SNS can notify you when new versions of EC2 Windows Drivers are released. Use the following procedure to subscribe to these notifications.

**Subscribe to EC2 notifications**

1. Open the Amazon SNS console at [https://console.aws.amazon.com/sns/v3/home](https://console.aws.amazon.com/sns/v3/home).

1. In the navigation bar, change the Region to **US East (N. Virginia)**, if necessary. You must select this Region because the SNS notifications that you are subscribing to are in this Region.

1. In the navigation pane, choose **Subscriptions**.

1. Choose **Create subscription**.

1. In the **Create subscription** dialog box, do the following:

   1. For **TopicARN**, copy the following Amazon Resource Name (ARN):

      **arn:aws:sns:us-east-1:801119661308:ec2-windows-drivers**

   1. For **Protocol**, choose `Email`.

   1. For **Endpoint**, enter an email address where you want notifications sent.

   1. Choose **Create subscription**.

1. You'll receive a confirmation email. Open the email and follow the directions to complete your subscription.

Whenever new EC2 Windows drivers are released, we send notifications to subscribers. If you no longer want to receive these notifications, use the following procedure to unsubscribe.

**Unsubscribe from Amazon EC2 Windows driver notification**

1. Open the Amazon SNS console at [https://console.aws.amazon.com/sns/v3/home](https://console.aws.amazon.com/sns/v3/home).

1. In the navigation pane, choose **Subscriptions**.

1. Select the checkbox for the subscription and then choose **Actions**, **Delete subscriptions**. When prompted for confirmation, choose **Delete**.