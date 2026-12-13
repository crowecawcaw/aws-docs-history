

# AWS billing and usage reports for FSx for ONTAP

AWS provides two usage reports for FSx for ONTAP:
+ The AWS billing report is a high-level view of all activity for AWS services that you're using, including FSx for ONTAP.
+ The AWS usage report is a summary of activity for a specific service, aggregated by hour, day, or month. It also includes usage charts that provide a graphical representation of your FSx for ONTAP usage. 

**Note**  
Like other AWS services, FSx for ONTAP charges you for only what you use. For more information, see [Amazon FSx for NetApp ONTAP Pricing](https://aws.amazon.com/fsx/netapp-ontap/pricing/).

## View the AWS billing report for FSx for ONTAP
<a name="billing-report"></a>

You can view a summary of your AWS usage and charges, listed by service, on the **Bills** page in the AWS Billing and Cost Management console.

<a name="billing-report-procedure"></a>

**To view the AWS billing report**

1. Sign in to the AWS Management Console and open the AWS Billing and Cost Management console at [https://console.aws.amazon.com/costmanagement/](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, choose **Bills**.

1. Choose a **Billing period** (for example, August 2024).

1. To see Amazon FSx charges, on the **Charges by service** tab, enter **FSx** in the filter by service text field, and then expand **FSx** to view charges by AWS Region.

   Charges for FSx for ONTAP file systems appear under *Amazon FSx CreateFileSystem:ONTAP* entries in the report.

1. To download the detailed billing report in CSV format, choose **Download all to CSV** at the top of the **Bills** page.

For more information about your AWS bill, see [Viewing your bill](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/getting-viewing-bill.html) in the AWS Billing User Guide.

The billing report includes the following usage types that apply to FSx for ONTAP file systems:

------
#### [ First generation FSx for ONTAP file systems ]


| Charge type | Units | Description | 
| --- | --- | --- | 
| ONTAP Single-AZ SSD storage | GB-Month | The amount of SSD storage provisioned on a first-generation Single-AZ ONTAP file system | 
| ONTAP Multi-AZ SSD storage | GB-Month | The amount of SSD storage provisioned on a first-generation Multi-AZ FSx for ONTAP file system | 
| ONTAP Single-AZ throughput capacity | MBps-Month | The amount of throughput capacity provisioned on a first-generation Single-AZ FSx for ONTAP file system | 
| ONTAP Multi-AZ throughput capacity | MBps-Month | The amount of throughput capacity provisioned on a first-generation Multi-AZ FSx for ONTAP file system | 
| Provisioned ONTAP Single-AZ SSD IOPS | IOPS-Month | The amount of provisioned SSD IOPS on a first-generation Single-AZ FSx for ONTAP file system | 
| Provisioned ONTAP Multi-AZ SSD IOPS | IOPS-Month | The amount of provisioned SSD IOPS on a first-generation Multi-AZ FSx for ONTAP file system | 

------
#### [ Second generation FSx for ONTAP file systems ]


| Charge type | Units | Description | 
| --- | --- | --- | 
| ONTAP Single-AZ-2 SSD storage | GB-Month | The amount of SSD storage provisioned on a second-generation Single-AZ FSx for ONTAP file system | 
| ONTAP Multi-AZ-2 SSD storage | GB-Month | The amount of SSD storage provisioned on a second-generation Multi-AZ FSx for ONTAP file system | 
| ONTAP Single-AZ-2 throughput capacity | MBps-Month | The amount of throughput capacity provisioned on a second-generation Single-AZ FSx for ONTAP file system | 
| ONTAP Multi-AZ-2 throughput capacity | MBps-Month | The amount of throughput capacity provisioned on a second-generation Multi-AZ FSx for ONTAP file system | 
| Provisioned ONTAP Single-AZ-2 SSD IOPS | IOPS-Month | The amount of provisioned SSD IOPS on a second-generation Single-AZ FSx for ONTAP file system | 
| Provisioned ONTAP Multi-AZ-2 SSD IOPS | IOPS-Month | The amount of provisioned SSD IOPS on a second-generation Multi-AZ FSx for ONTAP file system | 

------
#### [ Third generation FSx for ONTAP file systems ]


| Charge type | Units | Description | 
| --- | --- | --- | 
| ONTAP Single-AZ-3 SSD storage | GB-Month | The amount of SSD storage provisioned on a third-generation Single-AZ FSx for ONTAP file system | 
| ONTAP Multi-AZ-3 SSD storage | GB-Month | The amount of SSD storage provisioned on a third-generation Multi-AZ FSx for ONTAP file system | 
| ONTAP Single-AZ-3 throughput capacity | MBps-Month | The amount of throughput capacity provisioned on a third-generation Single-AZ FSx for ONTAP file system | 
| ONTAP Multi-AZ-3 throughput capacity | MBps-Month | The amount of throughput capacity provisioned on a third-generation Multi-AZ FSx for ONTAP file system | 
| Provisioned ONTAP Single-AZ-3 SSD IOPS | IOPS-Month | The amount of provisioned SSD IOPS on a third-generation Single-AZ FSx for ONTAP file system | 
| Provisioned ONTAP Multi-AZ-3 SSD IOPS | IOPS-Month | The amount of provisioned SSD IOPS on a third-generation Multi-AZ FSx for ONTAP file system | 

------
#### [ All FSx for ONTAP filesystems ]


| Charge type | Units | Description | 
| --- | --- | --- | 
| ONTAP standard capacity pool storage | GB-Month | The amount of capacity pool storage used by the FSx for ONTAP file system. | 
| ONTAP backup storage | GB-Month | The amount of storage capacity used for backups | 
| Read requests to ONTAP standard capacity pool storage | Operations | The number of read requests made to standard capacity pool storage on an FSx for ONTAP file system | 
| Write requests to ONTAP standard capacity pool storage | Operations | The number of write requests made to standard capacity pool storage on an FSx for ONTAP file system | 

------

## View the AWS usage report for FSx for ONTAP
<a name="usage-report"></a>

AWS provides an FSx usage report that is more detailed than the billing report. The usage report provides aggregate usage data by hour, day, or month, and it lists operations by region and usage type.

**To view the AWS usage report**

1. Sign in to the AWS Management Console and open the AWS Billing and Cost Management console at [https://console.aws.amazon.com/costmanagement/](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, choose **Cost Explorer**.

1. Under the **Report parameters** section, choose the **Date range** and granularity for your report.

1. Leave **Group by > dimension** set to **Service**.

1. Under **Filters > Service**, choose **FSx**

1. Choose the **Usage type**. See the table following this procedure for a list of FSx for ONTAP usage types.

1. Make any additional filter selections for your report.

1. To download the report details to a file, choose **Download as CSV**.

The following table lists the FSx for ONTAP usages types that you can use to filter the report to view usage data for ONTAP file systems. For more information about using the Cost Explorer, see [Analyzing your costs and usage with AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) in the AWS Cost Management User Guide.

------
#### [ First generation FSx for ONTAP file systems ]


| Usage Type | Units | Description | 
| --- | --- | --- | 
| {{region}}-Storage.SAZ\_2N:SSD | GB-Month | The amount of SSD storage provisioned on a first-generation Single-AZ FSx for ONTAP file system. | 
| {{region}}-Storage.MAZ:SSD | GB-Month | The amount of SSD storage provisioned on a first-generation Multi-AZ FSx for ONTAP file system. | 
| {{region}}-ThroughputCapacity.SAZ\_2N | MiBps-Mo | The amount of throughput capacity provisioned on a first-generation Single-AZ FSx for ONTAP file system. | 
| {{region}}-ThroughputCapacity.MAZ | MiBps-Mo | The amount of throughput capacity provisioned on a first-generation Multi-AZ FSx for ONTAP file system. | 
| {{region}}-ProvisionedSSDIOPS.SAZ\_2N | IOPS-Mo | The amount of SSD IOPS provisioned above 3 IOPS per GiB of SSD storage on a first-generation Single-AZ FSx for ONTAP file system. | 
| {{region}}-ProvisionedSSDIOPS.MAZ | IOPS-Mo | The amount of SSD IOPS provisioned above 3 IOPS per GiB of SSD storage on a first-generation Multi-AZ FSx for ONTAP file system. | 

------
#### [ Second generation FSx for ONTAP file systems ]


| Usage Type | Units | Description | 
| --- | --- | --- | 
| {{region}}-Storage.SAZ\_2N2:SSD | GB-Month | The amount of SSD storage provisioned on a second-generation Single-AZ FSx for ONTAP file system. | 
| {{region}}-Storage.MAZ2:SSD | GB-Month | The amount of SSD storage provisioned on a second-generation Multi-AZ FSx for ONTAP file system. | 
| {{region}}-ThroughputCapacity.SAZ\_2N2 | MiBps-Mo | The amount of throughput capacity provisioned on a second-generation Single-AZ FSx for ONTAP file system. | 
| {{region}}-ThroughputCapacity.MAZ2 | MiBps-Mo | The amount of throughput capacity provisioned on a second-generation Multi-AZ FSx for ONTAP file system. | 
| {{region}}-ProvisionedSSDIOPS.SAZ\_2N2 | IOPS-Mo | The amount of SSD IOPS provisioned above 3 IOPS per GiB of SSD storage on a second-generation Single-AZ FSx for ONTAP file system. | 
| {{region}}-ProvisionedSSDIOPS.MAZ2 | IOPS-Mo | The amount of SSD IOPS provisioned above 3 IOPS per GiB of SSD storage on a second-generation Multi-AZ FSx for ONTAP file system. | 

------
#### [ Third generation FSx for ONTAP file systems ]


| Usage Type | Units | Description | 
| --- | --- | --- | 
| {{region}}-Storage.SAZ\_2N3:SSD | GB-Month | The amount of SSD storage provisioned on a third-generation Single-AZ FSx for ONTAP file system. | 
| {{region}}-Storage.MAZ3:SSD | GB-Month | The amount of SSD storage provisioned on a third-generation Multi-AZ FSx for ONTAP file system. | 
| {{region}}-ThroughputCapacity.SAZ\_2N3 | MiBps-Mo | The amount of throughput capacity provisioned on a third-generation Single-AZ FSx for ONTAP file system. | 
| {{region}}-ThroughputCapacity.MAZ3 | MiBps-Mo | The amount of throughput capacity provisioned on a third-generation Multi-AZ FSx for ONTAP file system. | 
| {{region}}-ProvisionedSSDIOPS.SAZ\_2N3 | IOPS-Mo | The amount of SSD IOPS provisioned above 3 IOPS per GiB of SSD storage on a third-generation Single-AZ FSx for ONTAP file system. | 
| {{region}}-ProvisionedSSDIOPS.MAZ3 | IOPS-Mo | The amount of SSD IOPS provisioned above 3 IOPS per GiB of SSD storage on a third-generation Multi-AZ FSx for ONTAP file system. | 

------
#### [ All FSx for ONTAP file systems ]


| Usage Type | Units | Description | 
| --- | --- | --- | 
| {{region}}-Storage.SAZ\_2N:CPoolStd | GB-Mo | The amount of standard capacity pool storage used on a first, second, or third generation Single-AZ FSx for ONTAP file system. | 
| {{region}}-Storage.MAZ:CPoolStd | GB-Mo | The amount of standard capacity pool storage used on a first, second, or third generation Multi-AZ FSx for ONTAP file system. | 
| {{region}}-BackupUsage | GB-Month | The amount of storage capacity used for backups. | 
| {{region}}-Requests.SAZ\_2N:CPoolStdRd | Operations | The number of read requests made to standard capacity pool storage on a Single-AZ FSx for ONTAP file system. | 
| {{region}}-Requests.SAZ\_2N:CPoolStdWr | Operations | The number of write requests made to standard capacity pool storage on a Single-AZ FSx for ONTAP file system. | 
| {{region}}-Requests.MAZ:CPoolStdRd | Operations | The number of read requests made to standard capacity pool storage on a Multi-AZ FSx for ONTAP file system. | 
| {{region}}-Requests.MAZ:CPoolStdWr | Operations | The number of write requests made to standard capacity pool storage on a Multi-AZ FSx for ONTAP file system. | 

------