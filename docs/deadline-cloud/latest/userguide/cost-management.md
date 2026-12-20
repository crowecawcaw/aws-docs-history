

# Understand estimated and actual costs for Deadline Cloud

AWS Deadline Cloud budgets and the usage explorer estimate costs for your jobs. The estimates don't guarantee the amount that you owe for Deadline Cloud or other AWS services. Your actual bill can differ because of calculation limitations and charges from connected AWS services.

## Why estimates differ from actual costs
<a name="cost-estimate-differences"></a>

The estimates in the usage explorer and budgets might differ from your actual costs for the following reasons:
+ Customer-owned resources – The tools don't calculate the actual cost of resources that you provide from AWS, on-premises infrastructure, or another cloud provider.
+ *Idle workers* – The estimate includes idle worker cost, which the usage explorer shows as a separate usage type. Idle time can occur when a fleet has a minimum worker count greater than zero or while workers transition between jobs. For a long-running idle worker, the idle cost updates periodically, not only when the worker stops, so the most recent idle time might not appear yet. For more information, see [Charges for workers](#worker-charges).
+ Root volumes for service-managed fleets – The estimate doesn't include the root Amazon Elastic Block Store (Amazon EBS) volume of each service-managed fleet worker. Deadline Cloud bills the root Amazon EBS volume as part of the Deadline Cloud service, in addition to worker compute. The charge applies for the same time as the worker charge, including idle time. For rates, see [AWS Deadline Cloud pricing](https://aws.amazon.com/deadline-cloud/pricing/).
+ Worker start and stop time – The estimate doesn't include the time that workers spend starting or transitioning from `IDLE` to `STOPPING` and then to `STOPPED`.
+ Promotional credits, discounts, and custom pricing agreements – The tools don't automatically account for private pricing agreements or other discounts. Use the [Adjust usage explorer and budget estimates with the cost scale factor](using-usage-explorer.md#cost-scale-factor) to align displayed estimates with your organization's pricing.
+ Storage and connected services – The estimate doesn't include asset storage or charges from connected AWS services. The following table identifies common charges.
+ Price changes – The tools use the most recent publicly available prices, but a delay can occur after a price changes.
+ Taxes – The estimate doesn't include taxes applied to your purchase of the service.
+ Rounding – The tools round pricing and usage data during calculations.
+ Currency conversion – Estimates use U.S. dollars. Exchange-rate changes affect values that you convert to another currency.
+ Pre-purchased licenses – The tools can't account for licenses that you provide. For more information, see [Software licensing for service-managed fleets](smf-licensing.md).

## Charges for workers
<a name="worker-charges"></a>

Deadline Cloud charges for each worker for as long as the worker is running or connected to your farm, including when the worker is idle. The charge depends on your fleet type:

**Service-managed fleets**  
You pay for each worker while it's in a status that incurs a charge, including time that the worker waits for work. When a fleet scales to zero workers, worker compute charges stop. For rates, see [AWS Deadline Cloud pricing](https://aws.amazon.com/deadline-cloud/pricing/).

**Customer-managed fleets**  
You pay an hourly charge for each worker that is connected to your farm, prorated for partial hours. You pay the charge for workers on Amazon Elastic Compute Cloud (Amazon EC2) and workers on premises, whether the worker is idle or running tasks. The charge is separate from the cost of the instance or hardware that hosts the worker. For the rate, see [AWS Deadline Cloud pricing](https://aws.amazon.com/deadline-cloud/pricing/).

### Charges by worker status
<a name="worker-charges-status"></a>

The charge depends on the status of the worker. You pay for a worker in every status except `CREATED`, `STOPPED`, `NOT_RESPONDING`, and `NOT_COMPATIBLE`. The charge applies even when the worker is `IDLE`.

The charge starts when the worker enters `STARTED`. It ends when the worker enters `STOPPED`, `NOT_RESPONDING`, or `NOT_COMPATIBLE`, or when you delete the worker. Changes between `STARTED`, `IDLE`, `RUNNING`, and `STOPPING` don't start or stop the charge. If the worker enters `STARTED` again, the charge resumes. For descriptions of each worker status, see [Worker states and lifecycle](https://docs.aws.amazon.com/deadline-cloud/latest/developerguide/worker-states.html) in the *Deadline Cloud Developer Guide*.

### Stop the charge for a worker
<a name="worker-charges-stop"></a>

The charge for a worker ends when the worker's status changes to `STOPPED`. You don't need to delete the worker.

On a service-managed fleet, let the fleet scale in. Lower the fleet's minimum worker count, and workers scale in when they finish their tasks or when you cancel the jobs.

On a customer-managed fleet, stop the worker agent or shut down the worker host. Consider the following:
+ If something restarts the worker agent, such as a service manager that restarts the agent when it exits, the worker connects again and the charge resumes.
+ If the host stops without a clean shutdown, such as after a power loss, the charge continues until Deadline Cloud marks the worker as `NOT_RESPONDING`.
+ If you want Amazon EC2 instances to stop automatically when their workers stop, enable auto shutdown on the worker agent. For more information, see [Configure the Deadline Cloud worker agent](https://docs.aws.amazon.com/deadline-cloud/latest/developerguide/worker-host.html#worker-agent-config) in the *Deadline Cloud Developer Guide*.

## Costs incurred alongside Deadline Cloud
<a name="costs-alongside-deadline-cloud"></a>

<a name="cost-management-best-practices"></a>

Using Deadline Cloud creates charges from other AWS services, such as storing job attachments in Amazon S3 and collecting task logs in CloudWatch Logs. These charges aren't reflected in Deadline Cloud budgets or the usage explorer. They appear on your AWS bill as the underlying service, based on your usage of that service.

To track detailed costs across Deadline Cloud and the other AWS services that you use with it, activate [AWS cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html).

**Note**  
The table lists common connected-service costs, but it isn't exhaustive. The final cost of using Deadline Cloud depends on your configuration, the amount of work that you process, and the AWS Region where you run your jobs. The practices in the following sections are guidelines and might not significantly reduce costs.

The following table maps each cost to when you incur it and where it appears on your bill.


| Cost | When you incur it | Appears on your bill as | 
| --- | --- | --- | 
| [Storage costs](#costs-storage) | When you submit jobs that upload job attachments, and for as long as assets, job attachments, output, and exported logs stay stored. | [Amazon Simple Storage Service](https://aws.amazon.com/s3/pricing/) | 
| [Data transfer costs](#costs-data-transfer) | When you download job output, when workers outside the farm's AWS Region download input files, and when data moves between Regions. | Data transfer for [Amazon Simple Storage Service](https://aws.amazon.com/s3/pricing/) and [Amazon Elastic Compute Cloud](https://aws.amazon.com/ec2/pricing/on-demand/) | 
| [Compute costs](#costs-compute) | While workers in an EC2-backed customer-managed fleet run on instances that you own. | [Amazon Elastic Compute Cloud](https://aws.amazon.com/ec2/pricing/) | 
| [Logging costs](#costs-logging) | When workers send task and worker logs, and for as long as those logs stay stored. | [Amazon CloudWatch Logs](https://aws.amazon.com/cloudwatch/pricing/) | 
| [PrivateLink costs](#costs-endpoints) | Per hour, for each PrivateLink interface endpoint or usage-based licensing endpoint, for as long as the endpoint exists—even when it's idle. | [AWS PrivateLink](https://aws.amazon.com/privatelink/pricing/) and [Amazon Virtual Private Cloud](https://aws.amazon.com/vpc/pricing/) | 
| [Service-managed fleet VPC connection costs](#costs-smf-vpc) | While resources in your VPC are connected to a service-managed fleet, and for the traffic that flows through the connection. | [VPC Lattice](https://aws.amazon.com/vpc-lattice/pricing/) | 
| [Encryption key costs](#costs-encryption) | When you encrypt your farm with a customer managed key, based on how the key is used. The default AWS owned key is free. | [AWS Key Management Service](https://aws.amazon.com/kms/pricing/) | 

### Storage costs
<a name="costs-storage"></a>

<a name="best-practice-s3"></a>

Deadline Cloud uses Amazon S3 to store assets for processing, job attachments, output, and logs that you export from CloudWatch Logs. You incur storage charges when jobs upload attachments and output, when you export logs, and for as long as the files stay stored. These charges appear on your bill as [Amazon Simple Storage Service](https://aws.amazon.com/s3/pricing/).

Job attachments use content-addressable storage. If an unchanged file is already available, Deadline Cloud doesn't upload it again. Content-addressable storage limits repeated uploads and storage growth during iterative workflows. For more information, see [Use job attachments to share files](https://docs.aws.amazon.com/deadline-cloud/latest/developerguide/build-jobs-attachments.html) in the *Deadline Cloud Developer Guide*.

To reduce storage costs, reduce the amount of data that you store:
+ Only store assets that are currently in use or that will be used shortly. 
+ Use an [S3 Lifecycle configuration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-configuration-examples.html) to automatically delete unused files from an S3 bucket.

### Data transfer costs
<a name="costs-data-transfer"></a>

Most data transfer charges come from data that leaves an AWS Region, to the internet or to another Region. Data that moves into AWS from the internet carries no data transfer charge. Data that moves between Amazon S3 and compute in the same Region also carries no charge. AWS does charge for data that customer-managed fleet workers on Amazon EC2 instances exchange with shared storage in a different Availability Zone of the same Region. The Deadline Cloud cost management tools don't track data transfer charges.

The following table shows which Deadline Cloud transfers incur a data transfer charge.


| Transfer | Data transfer charge | 
| --- | --- | 
| Job attachments upload from a workstation or an on-premises worker | None. AWS doesn't charge for data that moves into AWS from the internet. | 
| Service-managed fleet workers | None for workers in the farm's Region. A service-managed fleet requires the job attachments bucket to be in the farm's Region, so the transfers stay in the Region. | 
| Multi-Region fleet workers in a satellite Region | Job attachment copies between the farm's Region bucket and the satellite Region bucket are charged as data transfer between Regions. Transfers between the workers and the satellite Region bucket stay in that Region. For more information, see [Costs and quotas](smf-multi-region.md#smf-multi-region-costs). | 
| Output download to a workstation, in the monitor or with the CLI | Charged as data transfer out to the internet, at the rate for the bucket's Region. | 
| Customer-managed fleet workers outside AWS | Input file downloads are charged as data transfer out to the internet. AWS doesn't charge for output uploads. | 
| Customer-managed fleet workers on Amazon EC2 instances in the farm's Region | None for the Amazon S3 transfers. A NAT gateway charges for the data that it processes, so give the workers' VPC a gateway endpoint for Amazon S3. | 
| Customer-managed fleet workers on Amazon EC2 instances in a different Region | Charged as data transfer between Regions, in both directions. | 

API calls for job submission, scheduling, and monitoring transfer little data, so they contribute little to data transfer costs.

To reduce data transfer costs, consider the following guidelines:
+ Keep the job attachments bucket in the farm's Region for queues that only customer-managed fleets use, so that workers on Amazon EC2 instances in that Region transfer files without a charge.
+ Download only the job output that you need.
+ Run customer-managed fleet workers in the farm's Region, or have them read assets from shared storage on their own network.
+ For customer-managed fleet workers on Amazon EC2 instances, route Amazon S3 traffic through a gateway endpoint instead of a NAT gateway. For more information, see [Gateway endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) in the *AWS PrivateLink Guide*.
+ If you move large volumes of data between your site and AWS, consider Direct Connect. It has lower data transfer out rates than the internet. It also has an hourly port charge. For more information, see [Direct Connect pricing](https://aws.amazon.com/directconnect/pricing/).

For more information about choosing a Region with data transfer costs in mind, see [How Region choice affects data transfer costs](https://docs.aws.amazon.com/deadline-cloud/latest/developerguide/multi-region.html#multi-region-data-transfer) in the *Deadline Cloud Developer Guide*.

### Compute costs
<a name="costs-compute"></a>

<a name="best-practice-ec2"></a>

If your customer-managed fleet uses Amazon EC2 instances, those instances appear on your bill as [Amazon Elastic Compute Cloud](https://aws.amazon.com/ec2/pricing/) for as long as they run. If your workers run on premises, in a co-location facility, or with another cloud provider, you are responsible for the costs of operating that infrastructure. Those costs aren't tracked by the Deadline Cloud cost management tools. Deadline Cloud also charges a separate worker charge for each customer-managed fleet worker. For more information, see [Charges for workers](#worker-charges).

Compute for service-managed fleets is billed at [AWS Deadline Cloud pricing](https://aws.amazon.com/deadline-cloud/pricing/) rates and is tracked by the Deadline Cloud cost management tools. The root Amazon EBS volume of each service-managed fleet worker also appears on your bill as Deadline Cloud, but the cost management tools don't track it. For more information, see [Why estimates differ from actual costs](#cost-estimate-differences).

To reduce compute costs for service-managed fleets and EC2-backed customer-managed fleets:
+ For service-managed fleets, you can choose to have one or more instances available at all times by setting the minimum worker count for the fleet. When you set the minimum worker count above 0, the fleet always has this many workers running. With this setting, you can reduce the time it takes for Deadline Cloud to start processing jobs. However, AWS charges you for the instance's idle time while it waits for work.
+ For service-managed fleets, set a maximum size for the fleet. This setting limits the number of instances that a fleet can auto scale to. Fleets won't grow past this size even if there are more jobs waiting to be processed. 
+ Choose Amazon EC2 instance types that match your workload. Smaller instances cost less per minute, but might take longer to complete a job. Conversely, a larger instance costs more per minute, but can reduce the time to complete a job. Understanding the demands that your jobs place on an instance can help reduce your costs.
+ When possible, use Amazon EC2 Spot capacity. Spot capacity costs less than On-Demand capacity, but it can be interrupted. AWS charges for On-Demand instances by the second, and they are not interrupted.

For an overview of the controls that cap peak compute, see [Control spending and capacity](manage-costs.md#cost-concurrency-controls).

### Logging costs
<a name="costs-logging"></a>

Deadline Cloud sends worker and task logs to CloudWatch Logs. You incur charges to collect logs while workers run tasks, and to store and analyze those logs afterward. These charges appear on your bill as [Amazon CloudWatch Logs](https://aws.amazon.com/cloudwatch/pricing/).

When you create a queue or fleet, Deadline Cloud creates a CloudWatch Logs log group with the following names:
+ `/aws/deadline/{{<FARM_ID>}}/{{<FLEET_ID>}}`
+ `/aws/deadline/{{<FARM_ID>}}/{{<QUEUE_ID>}}`

To reduce logging costs, log only the minimum amount of data required to monitor your tasks. By default, these logs never expire. You can adjust the retention policy of log groups to remove old logs and help reduce storage costs. You can also export logs to Amazon S3. Amazon S3 storage costs are lower than those for CloudWatch. For more information, see [Exporting log data to Amazon S3](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/S3Export.html).

### PrivateLink costs
<a name="costs-endpoints"></a>

<a name="best-practice-privateline"></a>

Two optional Deadline Cloud configurations create VPC endpoints in your account. You incur an hourly charge for each endpoint, for as long as it exists—even when it's idle. These charges appear on your bill as [AWS PrivateLink](https://aws.amazon.com/privatelink/pricing/) and [Amazon Virtual Private Cloud](https://aws.amazon.com/vpc/pricing/).
+ You can use AWS PrivateLink to create a connection between your VPC and Deadline Cloud using an interface endpoint. When you create a connection, you can call all of the Deadline Cloud API actions. AWS charges you per hour for each endpoint that you create. If you use PrivateLink, you must create at least three endpoints. Depending on your configuration, you might need up to five.
+ <a name="best-practice-vpc"></a>When you use usage-based licensing for your customer-managed fleet, you create a Deadline Cloud license endpoint, which is a Amazon VPC endpoint created in your account.

To reduce these costs, remove endpoints when you are not using them. For example, remove license endpoints when you are not using usage-based licenses.

These endpoints are separate from the VPC resource endpoints that connect a service-managed fleet to your VPC. For those costs, see [Service-managed fleet VPC connection costs](#costs-smf-vpc).

### Service-managed fleet VPC connection costs
<a name="costs-smf-vpc"></a>

You can connect resources in your VPC, such as file systems and license servers, to a service-managed fleet with VPC resource endpoints. The connection uses VPC Lattice and a resource gateway that you create in your account. You incur charges while the resource gateway exists and for the traffic that flows through the connection. These charges appear on your bill as [VPC Lattice](https://aws.amazon.com/vpc-lattice/pricing/). Connections between Availability Zones carry no additional charge.

To reduce these costs, remove the resource gateway and resource configuration when you are no longer connecting VPC resources to your fleet.

For more information, see [Connect VPC resources to your SMF with VPC resource endpoints](https://docs.aws.amazon.com/deadline-cloud/latest/developerguide/smf-vpc.html) in the *Deadline Cloud Developer Guide*.

### Encryption key costs
<a name="costs-encryption"></a>

<a name="best-practice-kms"></a>

By default, Deadline Cloud encrypts your data with an AWS owned key. You are not charged for this key.

You might choose to use a customer managed key to encrypt your data. When you use your own key, you incur charges based on how your key is used. If you use an existing key, the additional use is an incremental cost. These charges appear on your bill as [AWS Key Management Service](https://aws.amazon.com/kms/pricing/).