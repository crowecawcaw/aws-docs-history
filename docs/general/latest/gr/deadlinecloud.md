

# AWS Deadline Cloud endpoints and quotas

To connect programmatically to an AWS service, you use an endpoint. AWS services offer the following endpoint types in some or all of the AWS Regions that the service supports: IPv4 endpoints, dual-stack endpoints, and FIPS endpoints. Some services provide global endpoints. For more information, see [AWS service endpoints](rande.md).

Service quotas, also referred to as limits, are the maximum number of service resources or operations for your AWS account. For more information, see [AWS service quotas](aws_service_limits.md).

The following are the service endpoints and service quotas for this service.

## Service endpoints
<a name="deadlinecloud_region"></a>


| Region Name | Region | Endpoint | Protocol | 
| --- | --- | --- | --- | 
| US East (Ohio) | us-east-2 |  management.deadline.us-east-2.amazonaws.com <br /> scheduling.deadline.us-east-2.amazonaws.com <br /> scheduling.deadline.us-east-2.api.aws <br /> management.deadline.us-east-2.api.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 
| US East (N. Virginia) | us-east-1 |  management.deadline.us-east-1.amazonaws.com <br /> scheduling.deadline.us-east-1.amazonaws.com <br /> scheduling.deadline.us-east-1.api.aws <br /> management.deadline.us-east-1.api.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 
| US West (Oregon) | us-west-2 |  management.deadline.us-west-2.amazonaws.com <br /> scheduling.deadline.us-west-2.amazonaws.com <br /> scheduling.deadline.us-west-2.api.aws <br /> management.deadline.us-west-2.api.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 
| Asia Pacific (Seoul) | ap-northeast-2 |  management.deadline.ap-northeast-2.amazonaws.com <br /> scheduling.deadline.ap-northeast-2.amazonaws.com <br /> scheduling.deadline.ap-northeast-2.api.aws <br /> management.deadline.ap-northeast-2.api.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 
| Asia Pacific (Singapore) | ap-southeast-1 |  management.deadline.ap-southeast-1.amazonaws.com <br /> scheduling.deadline.ap-southeast-1.amazonaws.com <br /> scheduling.deadline.ap-southeast-1.api.aws <br /> management.deadline.ap-southeast-1.api.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 
| Asia Pacific (Sydney) | ap-southeast-2 |  management.deadline.ap-southeast-2.amazonaws.com <br /> scheduling.deadline.ap-southeast-2.amazonaws.com <br /> scheduling.deadline.ap-southeast-2.api.aws <br /> management.deadline.ap-southeast-2.api.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 
| Asia Pacific (Tokyo) | ap-northeast-1 |  management.deadline.ap-northeast-1.amazonaws.com <br /> scheduling.deadline.ap-northeast-1.amazonaws.com <br /> scheduling.deadline.ap-northeast-1.api.aws <br /> management.deadline.ap-northeast-1.api.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 
| Europe (Frankfurt) | eu-central-1 |  management.deadline.eu-central-1.amazonaws.com <br /> scheduling.deadline.eu-central-1.amazonaws.com <br /> scheduling.deadline.eu-central-1.api.aws <br /> management.deadline.eu-central-1.api.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 
| Europe (Ireland) | eu-west-1 |  management.deadline.eu-west-1.amazonaws.com <br /> scheduling.deadline.eu-west-1.amazonaws.com <br /> scheduling.deadline.eu-west-1.api.aws <br /> management.deadline.eu-west-1.api.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 
| Europe (London) | eu-west-2 |  management.deadline.eu-west-2.amazonaws.com <br /> scheduling.deadline.eu-west-2.amazonaws.com <br /> scheduling.deadline.eu-west-2.api.aws <br /> management.deadline.eu-west-2.api.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 

## Service quotas
<a name="deadlinecloud-quotas"></a>


| Name | Default | Adjustable | Description | 
| --- | --- | --- | --- | 
| Associated members per farm | Each supported Region: 75 | No | The maximum number of principals (users or groups) that can be associated to each farm in the current AWS Region. Each associated group counts as one member, regardless of how many users it contains. | 
| Associated members per fleet | Each supported Region: 75 | No | The maximum number of principals (users or groups) that can be associated to each fleet in the current AWS Region. Each associated group counts as one member, regardless of how many users it contains. | 
| Associated members per job | Each supported Region: 75 | No | The maximum number of principals (users or groups) that can be associated to each job in the current AWS Region. Each associated group counts as one member, regardless of how many users it contains. | 
| Associated members per queue | Each supported Region: 75 | No | The maximum number of principals (users or groups) that can be associated to each queue in the current AWS Region. Each associated group counts as one member, regardless of how many users it contains. | 
| Budgets per farm | Each supported Region: 20 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-86C1F13E)  | The maximum number of budgets per farm in the current AWS Region | 
| Farms per region | Each supported Region: 2 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-2DEF7E07)  | The maximum number of farms that can be created in the current AWS Region. | 
| Fleets per farm | Each supported Region: 5 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-55A8E463)  | The maximum number of fleets that can be created for each farm in the current AWS Region. | 
| Jobs per farm | Each supported Region: 100,000 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-5369B22C)  | The maximum number of jobs per farm in the current AWS Region. | 
| License endpoints per region | Each supported Region: 5 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-F0DF6BC2)  | The maximum number of license endpoints in the current AWS Region. | 
| License sessions per license endpoint | Each supported Region: 500 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-EFCAFDCA)  | The maximum number of license sessions per license endpoint in the current AWS Region. | 
| Limits per farm | Each supported Region: 50 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-253A82CE)  | The maximum number of limits that can be created for each farm in the current AWS Region. | 
| Monitors per region | Each supported Region: 1 | No | The maximum number of monitors in the current AWS Region. | 
| OnDemand G instance GPUs per region | Each supported Region: 0 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-5D6BA491)  | The maximum number of on-demand G instance GPUs that can be provisioned across all service-managed fleets in the current AWS Region. | 
| OnDemand vCPUs per region | Each supported Region: 50 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-3ED8FD3C)  | The maximum number of on-demand vCPUs that can be provisioned across all service-managed fleets in the current AWS Region. | 
| Queue environments per queue | Each supported Region: 10 | No | The maximum number of queue environments that can be created for each queue in the current AWS Region. | 
| Queue fleet associations per farm | Each supported Region: 100 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-BF011D88)  | The maximum number of queue fleet associations per farm in the current AWS Region | 
| Queue limit associations per queue | Each supported Region: 10 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-55B7030C)  | The maximum number of limits that can be associated with each queue in the current AWS Region. | 
| Queues per farm | Each supported Region: 20 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-5E4FD3A4)  | The maximum number of queues that can be created for each farm in the current AWS Region. | 
| Resource configurations per fleet | Each supported Region: 1 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-9F7AA0C8)  | The maximum number of VPC Lattice resource configurations that can be added to each fleet. | 
| Satellite fleets per region | Each supported Region: 10 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-B0AA2D7C)  | The maximum number of satellite Regions that can be selected across all service-managed fleets in the current AWS Region. | 
| Spot G Instance GPUs per region | Each supported Region: 0 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-2CCF07BF)  | The maximum number of spot G instance GPUs that can be provisioned across all service-managed fleets in the current AWS Region. | 
| Spot vCPUs per region | Each supported Region: 50 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-F4A135EC)  | The maximum number of spot vCPUs that can be provisioned across all service-managed fleets in the current AWS Region. | 
| Step consumers per step | Each supported Region: 32 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-B38F4796)  | The maximum number of steps that may declare a dependency on (consume) a single step within a job in the current AWS Region. | 
| Step dependencies per step | Each supported Region: 128 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-3A262554)  | The maximum number of steps that a single step within a job may declare a dependency on in the current AWS Region. | 
| Steps per job | Each supported Region: 200 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-BABD8718)  | The maximum number of steps per job in the current AWS Region. | 
| Storage for General Purpose SSD (gp3) volumes, in TiB | Each supported Region: 1 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-711C7611)  | The maximum aggregated amount of EBS storage, measured in TiB, that can be used across all fleets in the current AWS Region. | 
| Storage for persistent General Purpose SSD (gp3) volumes, in TiB | Each supported Region: 4 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-49CA2379)  | The maximum aggregated amount of storage, in TiB, that can be provisioned across persistent General Purpose SSD (gp3) volumes in the current AWS Region. | 
| Storage profiles per farm | Each supported Region: 50 | No | The maximum number of storage profiles that can be created for each farm in the current AWS Region. | 
| Tasks per chunk | Each supported Region: 150 | No | The maximum number of tasks that can be combined into a single chunk when submitting a job. | 
| Tasks per job | Each supported Region: 10,000 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-CF66A041)  | The maximum number of tasks per job in the current AWS Region. | 
| Tasks per step | Each supported Region: 10,000 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-3DE82FE6)  | The maximum number of tasks per step in the current AWS Region. | 
| Wait-and-save vCPUs per region | Each supported Region: 50 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-B65B621C)  | The maximum number of wait-and-save vCPUs that can be provisioned across all service-managed fleets in the current AWS Region. | 
| Workers per farm | Each supported Region: 7,500 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/deadline/quotas/L-48CC9B8E)  | The maximum number of workers per farm in the current AWS Region. | 

For more information, see [Quotas](https://docs.aws.amazon.com/deadline-cloud/latest/userguide/deadline-cloud-quotas.html) in the Deadline Cloud user guide.