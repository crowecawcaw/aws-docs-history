

AWS Migration Hub and AWS Application Discovery Service retire on March 31, 2027. To keep your migrations moving forward, move to AWS Transform. With AWS Transform, you can accelerate and simplify transforming infrastructure, applications, and code by using AI agents. For more information about AWS Transform, see [AWS Transform](https://aws.amazon.com/transform) on the AWS website.

# Understanding your Amazon EC2 recommendations in AWS Migration Hub

The downloaded `EC2InstanceRecommendations-{type}-{date}.csv` file contains the following information.
+ **Server identification** – This information identifies each server. Each row of the CSV file contains information specific to a single server identified by a `ServerID`, `HostName`, and/or `ExternalId`.
+ **Requested recommendations** – These are your generated results based on your CPU/RAM sizing preferences.
+ **User preferences** – These are the preferences that were specified while requesting recommendations. This information can be used to track and compare different results from generating multiple recommendations for the same set of servers.
+ **Server configuration** – This information defines the set of on-premises servers that were used to generate your recommendations.

The following table defines the different columns for an Amazon EC2 recommendations CSV file.


| Import Field Name | Description | Examples | 
| --- | --- | --- | 
| ServerId | A unique ID created by AWS and applied to a server after it's been discovered. | d-server-00qag3caex2sjm<br />d-server-01op2h5rnypwjy | 
| Server.ExternalId | A custom identifier that allows you to mark each record as unique. For example, ExternalId can be the inventory ID for the server in your data center. | Inventory Id 1<br />Server 2<br />CMBD Id 3 | 
| Server.HostName | The host name of the server. We recommend using the fully qualified domain name (FQDN) for this value. | ip-1-2-3-4<br />localhost.domain | 
| Server.VMware.VMName | The name of the virtual machine. | Corp1 | 
| Recommendation.EC2.Remarks | Error messages and other important information about a specific server's Amazon EC2 instance recommendation. | Server.OS.Name wasn't recognized. "Linux" was used as the default operating system for this instance recommendation. | 
| Server.OS.Name | The name of the operating system. | Linux<br />Windows.Hat | 
| Server.OS.Version | The version of the operating system. | 16.04.3<br />NT 6.2.8 | 
| Server.CPU.NumberOfProcessors | For bare hardware servers discovered by an agent, this is the number of Physical CPUs. For data collected by agents running in virtualized environments, this can be the number of vCPUs allocated. However this varies depending on the virtualization platform. | 4 | 
| Server.CPU.NumberOfCores | For bare hardware servers discovered by an agent, this is the total number of physical cores for all processors. For data collected by agents in virtualized environments, this varies depending on the virtualization platform. | 8 | 
| Server.CPU.NumberOfLogicalCores | The total number of threads that can run concurrently on all CPUs in a server. Some CPUs support multiple threads to run concurrently on a single CPU core. In those cases, this number will be larger than the number of physical (or virtual) cores. | 16 | 
| Recommendation.EC2.RequestedCPU.UsagePct | The percent of `Server.CPU.NumberOfCores` used to create the recommendation. | 0.9 | 
| Recommendation.EC2.RequestedvCPU | The `Server.CPU.NumberOfLogicalCores` value multiplied by the `Recommendation.EC2.RequestedCPUPercentUse` value, rounded up to the next integer. | 16 | 
| Server.RAM.TotalSizeInMB | The total RAM, in MB, available on the server. | 64<br />128 | 
| Recommendation.EC2.RequestedRAM.UsagePct | The percent of the RAM usage for a discovered server. This is used if you chose Current server specification with a Custom match when you chose your sizing preferences. | 0.8 | 
| Recommendation.EC2.RequestedRAMinMB | The Server.RAM.TotalSizeInMB value multiplied by the Recommendation.EC2.RequestedRAMPercentUse value. | 800 | 
| Recommendation.EC2.Instance.Model | The recommended Amazon EC2 instance model. | c5.18xlarge | 
| Recommendation.EC2.Instance.vCPUCount | The number of vCPUs in the recommended Amazon EC2 instance model. | 12 | 
| Recommendation.EC2.Instance.RAM.TotalSizeinMB | The amount of memory for the recommended Amazon EC2 instance model. |  1000 | 
| Recommendation.EC2.Instance.Price.UpfrontCost | This is the upfront cost to reserve the instance, in US dollars. | 1343.50 | 
| Recommendation.EC2.Instance.Price.HourlyRate | The hourly rate for the instance, in US dollars. | 1.32 | 
| Recommendation.EC2.Instance.Price.AmoritzedHourlyRate | The hourly price based on the instance type preferences you chose, in US dollars. For long term contracts this value includes the upfront cost plus the hourly cost averaged over the contract. For all upfront pricing, this value is zero. | 2.12 | 
| Recommendation.EC2.Instance.Price.EffectiveDate.UTC | The effective date for an hourly instance price, recorded in the UTC time zone. | 2019-04-23 14:23:00 | 
| Recommendation.EC2.Instance.OSType | The operating system used to create the recommendation and pricing. Currently only Linux, Windows, RHEL, and SLES are supported. | Red Hat Enterprise Linux | 
| UserPreference.Recommendation.CPUSizing | The CPU preference you chose for CPU/RAM sizing on the sizing preferences. | Custom Match - 50% of CPU Spec | 
| UserPreference.Recommendation.RAMSizing | The RAM preference you chose for CPU/RAM sizing on the preferences. | Custom Match - 70% of RAM Spec | 
| UserPreference.Region | The region you selected for the price and availability of Amazon EC2 recommendations. | US West (Oregon) | 
| UserPreference.EC2.Tenancy | Tenancy used to determine instance type and instance price per hour. | Shared | 
| UserPreference.EC2.PricingModel | Pricing model to determine the instance price per model. This value can be either On Demand or Reserved. | On Demand | 
| UserPreference.EC2.PricingModel.ContractTerm | Contract term to determine instance price per hour. | 3-year Standard "ONE\_YEAR"\|"THREE\_YEAR" | 
| UserPreference.EC2.PricingModel.Payment | Payment model to determine instance price per hour. | "ALL\_UPFRONT"\|"PARTIAL\_UPFRONT"\|"NO\_UPFRONT" | 
| UserPreference.EC2.ExcludedInstances | The instances that you chose to exclude from your recommendations. | t2.large, m4 family | 
| Applications | A comma-delimited list of applications that include this server, in quotes. This value can include existing applications and/or new applications that are created upon import. | Application1<br />"Application2, Application3" | 
| Tags | A comma-delimited list of tags formatted as name:value. | "zone:1, critical:yes"<br />"zone:3, critical:no, zone:1" | 
| Server.SMBiosId | System management BIOS (SMBIOS) ID. |  | 
| Server.VMware.MoRefId | The managed object reference ID. Must be provided with a VMware.VCenterId. |  | 
| Server.VMware.VCenterId | Virtual machine unique identifier. Must be provided with a VMware.MoRefId. |  | 
| Server.VMware.vCenterName | The name of the Center where the VM is managed. |  | 
| Server.VMware.vmFolderPath | The directory path of the VM files. |  | 
| Server.CPU.UsagePct.Avg | The average CPU utilization when the discovery tool was collecting data. | 45<br />23.9 | 
| Server.CPU.UsagePct.Max | The maximum CPU utilization when the discovery tool was collecting data. | 55.34<br />24 | 
| Server.RAM.UsedSizeInMB.Avg | The average amount of RAM used in the given server, in MB. |  | 
| Server.RAM.UsedSizeInMB.Max | The maximum amount of RAM used in the given server, in MB. |  | 
| Server.RAM.UsagePct.Avg | The average RAM utilization when the discovery tool was collecting data. |  | 
| Server.RAM.UsagePct.Max | The maximum RAM utilization when the discovery tool was collecting data. |  | 
| Server.NumberOfDisks | The number of physical hard disks on a host. |  | 
| Server.DiskReadsPerSecondInKB.Avg | The average number of disk reads per second, in KB. | 1159<br />84506 | 
| Server.DiskWritesPerSecondInKB.Avg | The average number of disk writes per second, in KB. | 199<br />6197 | 
| Server.DiskReadsPerSecondInKB.Max | The maximum number of disk reads per second, in KB. | 37892<br />869962 | 
| Server.DiskWritesPerSecondInKB.Max | The maximum number of disk writes per second, in KB. | 18436<br />1808 | 
| Server.DiskReadsOpsPerSecond.Avg | The average number of disk read operations per second. | 45<br />28 | 
| Server.DiskWritesOpsPerSecond.Avg | The average number of disk write operations per second. | 8<br />3 | 
| Server.DiskReadsOpsPerSecond.Max | The maximum number of disk read operations per second. | 1083<br />176 | 
| Server.DiskWritesOpsPerSecond.Max | The maximum number of disk write operations per second. | 535<br />71 | 
| Server.NetworkReadsPerSecondInKB.Avg | The average number of network read operations per second, in KB. | 45<br />28 | 
| Server.NetworkWritesPerSecondInKB.Avg | The average number of network write operations per second, in KB. | 8<br />3 | 
| Server.NetworkReadsPerSecondInKB.Max | The maximum number of network read operations per second, in KB. | 1083<br />176 | 
| Server.NetworkWritesPerSecondInKB.Max | The maximum number of network write operations per second, in KB. | 535<br />71 | 