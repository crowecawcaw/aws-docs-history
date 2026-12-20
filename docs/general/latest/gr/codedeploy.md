

# AWS CodeDeploy endpoints and quotas

To connect programmatically to an AWS service, you use an endpoint. AWS services offer the following endpoint types in some or all of the AWS Regions that the service supports: IPv4 endpoints, dual-stack endpoints, and FIPS endpoints. Some services provide global endpoints. For more information, see [AWS service endpoints](rande.md).

Service quotas, also referred to as limits, are the maximum number of service resources or operations for your AWS account. For more information, see [AWS service quotas](aws_service_limits.md).

The following are the service endpoints and service quotas for this service.

## Service endpoints
<a name="codedeploy_region"></a>


| Region Name | Region | Endpoint | Protocol | 
| --- | --- | --- | --- | 
| US East (Ohio) | us-east-2 |  codedeploy.us-east-2.amazonaws.com <br /> codedeploy-fips.us-east-2.amazonaws.com  | HTTPS<br />HTTPS | 
| US East (N. Virginia) | us-east-1 |  codedeploy.us-east-1.amazonaws.com <br /> codedeploy-fips.us-east-1.amazonaws.com  | HTTPS<br />HTTPS | 
| US West (N. California) | us-west-1 |  codedeploy.us-west-1.amazonaws.com <br /> codedeploy-fips.us-west-1.amazonaws.com  | HTTPS<br />HTTPS | 
| US West (Oregon) | us-west-2 |  codedeploy.us-west-2.amazonaws.com <br /> codedeploy-fips.us-west-2.amazonaws.com  | HTTPS<br />HTTPS | 
| Africa (Cape Town) | af-south-1 |  codedeploy.af-south-1.amazonaws.com  | HTTPS | 
| Asia Pacific (Hong Kong) | ap-east-1 |  codedeploy.ap-east-1.amazonaws.com  | HTTPS | 
| Asia Pacific (Hyderabad) | ap-south-2 |  codedeploy.ap-south-2.amazonaws.com  | HTTPS | 
| Asia Pacific (Jakarta) | ap-southeast-3 |  codedeploy.ap-southeast-3.amazonaws.com  | HTTPS | 
| Asia Pacific (Malaysia) | ap-southeast-5 |  codedeploy.ap-southeast-5.amazonaws.com  | HTTPS | 
| Asia Pacific (Melbourne) | ap-southeast-4 |  codedeploy.ap-southeast-4.amazonaws.com  | HTTPS | 
| Asia Pacific (Mumbai) | ap-south-1 |  codedeploy.ap-south-1.amazonaws.com  | HTTPS | 
| Asia Pacific (New Zealand) | ap-southeast-6 |  codedeploy.ap-southeast-6.amazonaws.com  | HTTPS | 
| Asia Pacific (Osaka) | ap-northeast-3 |  codedeploy.ap-northeast-3.amazonaws.com  | HTTPS | 
| Asia Pacific (Seoul) | ap-northeast-2 |  codedeploy.ap-northeast-2.amazonaws.com  | HTTPS | 
| Asia Pacific (Singapore) | ap-southeast-1 |  codedeploy.ap-southeast-1.amazonaws.com  | HTTPS | 
| Asia Pacific (Sydney) | ap-southeast-2 |  codedeploy.ap-southeast-2.amazonaws.com  | HTTPS | 
| Asia Pacific (Taipei) | ap-east-2 |  codedeploy.ap-east-2.amazonaws.com  | HTTPS | 
| Asia Pacific (Thailand) | ap-southeast-7 |  codedeploy.ap-southeast-7.amazonaws.com  | HTTPS | 
| Asia Pacific (Tokyo) | ap-northeast-1 |  codedeploy.ap-northeast-1.amazonaws.com  | HTTPS | 
| Canada (Central) | ca-central-1 |  codedeploy.ca-central-1.amazonaws.com  | HTTPS | 
| Canada West (Calgary) | ca-west-1 |  codedeploy.ca-west-1.amazonaws.com  | HTTPS | 
| Europe (Frankfurt) | eu-central-1 |  codedeploy.eu-central-1.amazonaws.com  | HTTPS | 
| Europe (Ireland) | eu-west-1 |  codedeploy.eu-west-1.amazonaws.com  | HTTPS | 
| Europe (London) | eu-west-2 |  codedeploy.eu-west-2.amazonaws.com  | HTTPS | 
| Europe (Milan) | eu-south-1 |  codedeploy.eu-south-1.amazonaws.com  | HTTPS | 
| Europe (Paris) | eu-west-3 |  codedeploy.eu-west-3.amazonaws.com  | HTTPS | 
| Europe (Spain) | eu-south-2 |  codedeploy.eu-south-2.amazonaws.com  | HTTPS | 
| Europe (Stockholm) | eu-north-1 |  codedeploy.eu-north-1.amazonaws.com  | HTTPS | 
| Europe (Zurich) | eu-central-2 |  codedeploy.eu-central-2.amazonaws.com  | HTTPS | 
| Israel (Tel Aviv) | il-central-1 |  codedeploy.il-central-1.amazonaws.com  | HTTPS | 
| Mexico (Central) | mx-central-1 |  codedeploy.mx-central-1.amazonaws.com  | HTTPS | 
| Middle East (Bahrain) | me-south-1 |  codedeploy.me-south-1.amazonaws.com  | HTTPS | 
| Middle East (UAE) | me-central-1 |  codedeploy.me-central-1.amazonaws.com  | HTTPS | 
| South America (Chile) | sa-west-1 |  codedeploy.sa-west-1.amazonaws.com <br /> codedeploy.sa-west-1.api.aws  | HTTPS<br />HTTPS | 
| South America (São Paulo) | sa-east-1 |  codedeploy.sa-east-1.amazonaws.com  | HTTPS | 
|  AWS GovCloud (US-East) | us-gov-east-1 |  codedeploy.us-gov-east-1.amazonaws.com <br /> codedeploy-fips.us-gov-east-1.amazonaws.com  | HTTPS<br />HTTPS | 
|  AWS GovCloud (US-West) | us-gov-west-1 |  codedeploy.us-gov-west-1.amazonaws.com <br /> codedeploy-fips.us-gov-west-1.amazonaws.com  | HTTPS<br />HTTPS | 

## CodeDeploy agent endpoints
<a name="codedeploy_agent_region"></a>

**Note**  
These endpoints support IPv4 only. 


| Region name | Region | Endpoint | Protocol | 
| --- | --- | --- | --- | 
| US East (Ohio) | us-east-2 | codedeploy-commands.us-east-2.amazonaws.com<br />codedeploy-commands-fips.us-east-2.amazonaws.com<br />codedeploy-commands-secure.us-east-2.amazonaws.com | HTTPS<br />HTTPS<br />HTTPS | 
| US East (N. Virginia) | us-east-1 | codedeploy-commands.us-east-1.amazonaws.com<br />codedeploy-commands-fips.us-east-1.amazonaws.com<br />codedeploy-commands-secure.us-east-1.amazonaws.com | HTTPS<br />HTTPS<br />HTTPS | 
| US West (N. California) | us-west-1 | codedeploy-commands.us-west-1.amazonaws.com<br />codedeploy-commands-fips.us-west-1.amazonaws.com<br />codedeploy-commands-secure.us-west-1.amazonaws.com | HTTPS<br />HTTPS<br />HTTPS | 
| US West (Oregon) | us-west-2 | codedeploy-commands.us-west-2.amazonaws.com<br />codedeploy-commands-fips.us-west-2.amazonaws.com<br />codedeploy-commands-secure.us-west-2.amazonaws.com | HTTPS<br />HTTPS<br />HTTPS | 
| Africa (Cape Town) | af-south-1 | codedeploy-commands.af-south-1.amazonaws.com<br />codedeploy-commands-secure.af-south-1.amazonaws.com | HTTPS<br />HTTPS | 
| Asia Pacific (Hong Kong) | ap-east-1 | codedeploy-commands.ap-east-1.amazonaws.com<br />codedeploy-commands-secure.ap-east-1.amazonaws.com | HTTPS<br />HTTPS | 
| Asia Pacific (Taipei) | ap-east-2 | codedeploy-commands.ap-east-2.amazonaws.com<br />codedeploy-commands-secure.ap-east-2.amazonaws.com | HTTPS<br />HTTPS | 
| Asia Pacific (Hyderabad) | ap-south-2 | codedeploy-commands.ap-south-2.amazonaws.com<br />codedeploy-commands-secure.ap-south-2.amazonaws.com | HTTPS<br />HTTPS | 
| Asia Pacific (Jakarta) | ap-southeast-3 | codedeploy-commands.ap-southeast-3.amazonaws.com<br />codedeploy-commands-secure.ap-southeast-3.amazonaws.com | HTTPS<br />HTTPS | 
| Asia Pacific (Melbourne) | ap-southeast-4 | codedeploy-commands.ap-southeast-4.amazonaws.com<br />codedeploy-commands-secure.ap-southeast-4.amazonaws.com | HTTPS<br />HTTPS | 
| Asia Pacific (Malaysia) | ap-southeast-5 | codedeploy-commands.ap-southeast-5.amazonaws.com<br />codedeploy-commands-secure.ap-southeast-5.amazonaws.com | HTTPS<br />HTTPS | 
| Asia Pacific (New Zealand) | ap-southeast-6 | codedeploy-commands.ap-southeast-6.amazonaws.com<br />codedeploy-commands-secure.ap-southeast-6.amazonaws.com | HTTPS<br />HTTPS | 
| Asia Pacific (Thailand) | ap-southeast-7 | codedeploy-commands.ap-southeast-7.amazonaws.com<br />codedeploy-commands-secure.ap-southeast-7.amazonaws.com | HTTPS<br />HTTPS | 
| Asia Pacific (Mumbai) | ap-south-1 | codedeploy-commands.ap-south-1.amazonaws.com<br />codedeploy-commands-secure.ap-south-1.amazonaws.com | HTTPS<br />HTTPS | 
| Asia Pacific (Osaka) | ap-northeast-3 | codedeploy-commands.ap-northeast-3.amazonaws.com<br />codedeploy-commands-secure.ap-northeast-3.amazonaws.com | HTTPS<br />HTTPS | 
| Asia Pacific (Seoul) | ap-northeast-2 | codedeploy-commands.ap-northeast-2.amazonaws.com<br />codedeploy-commands-secure.ap-northeast-2.amazonaws.com | HTTPS<br />HTTPS | 
| Asia Pacific (Singapore) | ap-southeast-1 | codedeploy-commands.ap-southeast-1.amazonaws.com<br />codedeploy-commands-secure.ap-southeast-1.amazonaws.com | HTTPS<br />HTTPS | 
| Asia Pacific (Sydney) | ap-southeast-2 | codedeploy-commands.ap-southeast-2.amazonaws.com<br />codedeploy-commands-secure.ap-southeast-2.amazonaws.com | HTTPS<br />HTTPS | 
| Asia Pacific (Tokyo) | ap-northeast-1 | codedeploy-commands.ap-northeast-1.amazonaws.com<br />codedeploy-commands-secure.ap-northeast-1.amazonaws.com | HTTPS<br />HTTPS | 
| Canada (Central) | ca-central-1 | codedeploy-commands.ca-central-1.amazonaws.com<br />codedeploy-commands-secure.ca-central-1.amazonaws.com | HTTPS<br />HTTPS | 
| Canada West (Calgary) | ca-west-1 | codedeploy-commands.ca-west-1.amazonaws.com<br />codedeploy-commands-secure.ca-west-1.amazonaws.com | HTTPS<br />HTTPS | 
| Europe (Frankfurt) | eu-central-1 | codedeploy-commands.eu-central-1.amazonaws.com<br />codedeploy-commands-secure.eu-central-1.amazonaws.com | HTTPS<br />HTTPS | 
| Europe (Ireland) | eu-west-1 | codedeploy-commands.eu-west-1.amazonaws.com<br />codedeploy-commands-secure.eu-west-1.amazonaws.com | HTTPS<br />HTTPS | 
| Europe (London) | eu-west-2 | codedeploy-commands.eu-west-2.amazonaws.com<br />codedeploy-commands-secure.eu-west-2.amazonaws.com | HTTPS<br />HTTPS | 
| Europe (Milan) | eu-south-1 | codedeploy-commands.eu-south-1.amazonaws.com<br />codedeploy-commands-secure.eu-south-1.amazonaws.com | HTTPS<br />HTTPS | 
| Europe (Paris) | eu-west-3 | codedeploy-commands.eu-west-3.amazonaws.com<br />codedeploy-commands-secure.eu-west-3.amazonaws.com | HTTPS<br />HTTPS | 
| Europe (Spain) | eu-south-2 | codedeploy-commands.eu-south-2.amazonaws.com<br />codedeploy-commands-secure.eu-south-2.amazonaws.com | HTTPS<br />HTTPS | 
| Europe (Stockholm) | eu-north-1 | codedeploy-commands.eu-north-1.amazonaws.com<br />codedeploy-commands-secure.eu-north-1.amazonaws.com | HTTPS<br />HTTPS | 
| Europe (Zurich) | eu-central-2 | codedeploy-commands.eu-central-2.amazonaws.com<br />codedeploy-commands-secure.eu-central-2.amazonaws.com | HTTPS<br />HTTPS | 
| Israel (Tel Aviv) | il-central-1 | codedeploy-commands.il-central-1.amazonaws.com<br />codedeploy-commands-secure.il-central-1.amazonaws.com | HTTPS<br />HTTPS | 
| Middle East (Bahrain) | me-south-1 | codedeploy-commands.me-south-1.amazonaws.com<br />codedeploy-commands-secure.me-south-1.amazonaws.com | HTTPS<br />HTTPS | 
| Middle East (UAE) | me-central-1 | codedeploy-commands.me-central-1.amazonaws.com<br />codedeploy-commands-secure.me-central-1.amazonaws.com | HTTPS<br />HTTPS | 
| Mexico (Central) | mx-central-1 | codedeploy-commands.mx-central-1.amazonaws.com<br />codedeploy-commands-secure.mx-central-1.amazonaws.com | HTTPS<br />HTTPS | 
| South America (São Paulo) | sa-east-1 | codedeploy-commands.sa-east-1.amazonaws.com<br />codedeploy-commands-secure.sa-east-1.amazonaws.com | HTTPS<br />HTTPS | 
| AWS GovCloud (US-East) | us-gov-east-1 | codedeploy-commands.us-gov-east-1.amazonaws.com<br />codedeploy-commands-fips.us-gov-east-1.amazonaws.com<br />codedeploy-commands-secure.us-gov-east-1.amazonaws.com | HTTPS<br />HTTPS<br />HTTPS | 
| AWS GovCloud (US-West) | us-gov-west-1 | codedeploy-commands.us-gov-west-1.amazonaws.com<br />codedeploy-commands-fips.us-gov-west-1.amazonaws.com<br />codedeploy-commands-secure.us-gov-west-1.amazonaws.com | HTTPS<br />HTTPS<br />HTTPS | 

## Service quotas
<a name="limits_codedeploy"></a>


| Name | Default | Adjustable | Description | 
| --- | --- | --- | --- | 
|  AWS Lambda deployment run in hours | Each supported Region: 50 | No | Maximum number of hours an AWS Lambda deployment can run (48 hours for the maximum time between the first and last traffic shift plus one hour for each of two possible lifecycle hooks) | 
| Applications associated per account per region | Each supported Region: 1,000 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/codedeploy/quotas/L-3F19B6A5)  | The maximum number of applications associated with an AWS account in a single region | 
| Associated alarms per deployment group | Each supported Region: 50 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/codedeploy/quotas/L-9F835576)  | The maximum number of alarms associated with a deployment group | 
| Auto Scaling groups in a deployment group | Each supported Region: 10 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/codedeploy/quotas/L-6DACB4EE)  | Maximum number of Amazon EC2 Auto Scaling groups in a deployment group | 
| Concurrent deployments per account | Each supported Region: 1,300 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/codedeploy/quotas/L-AB125F0B)  | Maximum number of concurrent deployments associated with an AWS account. Each deployment to a scaled-up Amazon EC2 instance in an Amazon EC2 Auto Scaling group counts as a single concurrent deployment for each application that the EC2 instance is associated with. | 
| Concurrent deployments per deployment group | Each supported Region: 1 | No | Maximum number of concurrent deployments to a deployment group. This limit prevents concurrent deployments of the same application to the same deployment group. | 
| Custom deployment configurations per account | Each supported Region: 50 | No | Maximum number of custom deployment configurations associated with an AWS account | 
| Deployment groups associated with a single application | Each supported Region: 1,000 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/codedeploy/quotas/L-D9088B77)  | Maximum number of deployment groups associated with a single application | 
| EC2/On-Premises blue/green deployment run in hours | Each supported Region: 109 | No | Maximum number of hours an EC2/On-Premises blue/green deployment can run (48 hours for each of the above two limits plus one hour for each of 13 possible lifecycle events) | 
| EC2/On-Premises in-place deployment run in hours | Each supported Region: 12 | No | Maximum number of hours an EC2/On-Premises in-place deployment can run | 
| Event notification triggers in a deployment group | Each supported Region: 10 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/codedeploy/quotas/L-877B748B)  | Maximum number of event notification triggers in a deployment group | 
| GitHub connection tokens per account | Each supported Region: 25 | No | Maximum number of GitHub connection tokens for a single AWS account | 
| Hours between the completion of a deployment and the termination of the original instances during an EC2/On-Premises blue/green deployment | Each supported Region: 48 | No | Maximum number of hours between the completion of a deployment and the termination of the original instances during an EC2/On-Premises blue/green deployment | 
| Hours between the deployment of a revision and when traffic shifts to the replacement instances during an EC2/On-Premises blue/green deployment | Each supported Region: 48 | No | Maximum number of hours between the deployment of a revision and when traffic shifts to the replacement instances during an EC2/On-Premises blue/green deployment | 
| Instances count per deployment | us-east-1: 2,000<br />us-east-2: 2,000<br />us-west-2: 2,000<br />eu-central-1: 2,000<br />Each of the other supported Regions: 1,000 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/codedeploy/quotas/L-6BCCFC85)  | Maximum number of instances in a single deployment | 
| Minutes a blue/green deployment can wait after a successful deployment before terminating instances from the original deployment | Each supported Region: 2,800 | No | Maximum number of minutes a blue/green deployment can wait after a successful deployment before terminating instances from the original deployment | 
| Minutes between the first and last traffic shift during an AWS Lambda canary or linear deployment | Each supported Region: 2,880 | No | Maximum number of minutes between the first and last traffic shift during an AWS Lambda canary or linear deployment | 
| Minutes until a deployment fails if a lifecycle event doesnt start | Each supported Region: 5 | No | Maximum number of minutes until a deployment fails if a lifecycle event doesnt start after (1) a deployment is triggered by using the console or the AWS CLI create-deployment command, or (2) the previous lifecycle event is completed. | 
| Number of deployment groups that can be associated with an Amazon ECS service | Each supported Region: 1 | No | Maximum number of deployment groups that can be associated with an Amazon ECS service | 
| Number of instances that can be passed to the BatchGetOnPremisesInstances API action | Each supported Region: 100 | No | Maximum number of instances that can be passed to the BatchGetOnPremisesInstances API action | 
| Number of instances used by concurrent deployments that are in progress per account | us-east-1: 3,000<br />Each of the other supported Regions: 1,000 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/codedeploy/quotas/L-464411D9)  | Maximum number of instances that can be used by concurrent deployments that are in progress and associated with one account | 
| Number of listeners for a traffic route during an Amazon ECS deployment | Each supported Region: 1 | No | Maximum number of listeners for a traffic route during an Amazon ECS deployment | 
| Seconds until a deployment lifecycle event fails if not completed | Each supported Region: 3,600 Seconds | No | Maximum number of seconds until a deployment lifecycle event fails if not completed | 
| Size of deployment group name | Each supported Region: 100 | No | Maximum number of characters in a deployment group name | 
| Size of tag key | Each supported Region: 128 | No | Maximum number of characters in a tag key | 
| Size of tag value | Each supported Region: 256 | No | Maximum number of characters in a tag value | 
| Tags in a deployment group | Each supported Region: 10 | No | Maximum number of tags in a deployment group | 
| Traffic that can be shifted in one increment during an AWS Lambda deployment | Each supported Region: 99 | No | Maximum percentage of traffic that can be shifted in one increment during an AWS Lambda deployment | 

For more information, see [Quotas in CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/limits.html) in the *AWS CodeDeploy User Guide*.