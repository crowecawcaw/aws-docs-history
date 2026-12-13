

# Troubleshoot impaired Amazon EC2 Windows instance using EC2Rescue

EC2Rescue for Windows Server is an easy-to-use tool that you run on an Amazon EC2 Windows Server instance to diagnose and troubleshoot possible problems. It is valuable for collecting log files and troubleshooting issues and also proactively searching for possible areas of concern. It can even examine Amazon EBS root volumes from other instances and collect relevant logs for troubleshooting Windows Server instances using that volume. The following are some common issues that EC2Rescue can address:
+ Instance connectivity issues due to firewall, Remote Desktop Protocol (RDP), or network interface configuration
+ Operating system boot issues due to a stop error, boot loop, or corrupted registry
+ Issues that might need advanced log analysis and troubleshooting

EC2Rescue V1 (the GUI and `EC2RescueCmd.exe`) checks at startup that it is running on an Amazon EC2 instance. It has two different modules:
+ A **data collector module** that collects data from all different sources
+ An **analyzer module** that parses the data collected against a series of predefined rules to identify issues and provide suggestions

EC2Rescue V2 is the newest version of EC2Rescue for Windows, built as a PowerShell module. It has three actions:
+ **Collect** gathers logs and configuration into a ZIP file, from the running instance or from an attached volume
+ **Rescue** checks and repairs common connectivity and startup settings on an attached volume
+ **Restore** restores Windows registry state on an attached volume

Two versions of EC2Rescue for Windows instances are available. The following table compares them.


| Version | How you run it | More information | 
| --- | --- | --- | 
| EC2Rescue V1 | A graphical user interface (GUI) or the `EC2RescueCmd.exe` command line tool. Runs on Windows Server 2012 and later. The Systems Manager documents and runbooks for EC2Rescue use V1. | [Troubleshoot impaired Windows instance with the EC2Rescue GUI](ec2rw-gui.md), [Troubleshoot impaired Windows instance with the EC2Rescue CLI](ec2rw-cli.md), and [Troubleshoot impaired Windows instance with EC2Rescue and Systems Manager](ec2rw-ssm.md) | 
| EC2Rescue V2 | A PowerShell module with one command, `Invoke-EC2Rescue`, for Windows PowerShell 5.1. Runs on instances with Windows Server 2016 through Windows Server 2025. Returns result objects that you can use in scripts. With `-CheckOnly`, you can preview Rescue and Restore changes. When you preview on an attached volume, also specify `-NoFixSignature` so that post-processing doesn't repair the BCD disk signature. | [Troubleshoot impaired Windows instance with the EC2Rescue V2 PowerShell module](ec2rw-v2.md) | 

**Note**  
The `AWSSupport-ExecuteEC2Rescue` AWS Systems Manager Automation runbook uses EC2Rescue V1 to troubleshoot and, where possible, fix common connectivity issues with the specified EC2 instance. For more information, and to run this automation, see [ AWSSupport-ExecuteEC2Rescue](https://docs.aws.amazon.com/systems-manager-automation-runbooks/latest/userguide/automation-awssupport-executeec2rescue.html).

If you are using a Linux instance, see [Troubleshoot impaired Amazon EC2 Linux instance using EC2Rescue](Linux-Server-EC2Rescue.md).

**Topics**
+ [Troubleshoot using EC2Rescue V2](ec2rw-v2.md)
+ [Troubleshoot using EC2Rescue GUI](ec2rw-gui.md)
+ [Troubleshoot using EC2Rescue CLI](ec2rw-cli.md)
+ [Troubleshoot using EC2Rescue and Systems Manager](ec2rw-ssm.md)