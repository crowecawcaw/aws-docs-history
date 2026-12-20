

# Supported AWS Regions for IAM CODA

This topic describes the AWS Regions where you can use AWS IAM Cross Organization Delegation and Access (IAM CODA). IAM CODA has one global API and one Regional API, so the Region that you work in depends on what you do. For more information about AWS Regions, see [Enable or disable AWS Regions in your account](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-regions.html) in the *AWS Account Management Reference Guide*.

## How IAM CODA uses Regions
<a name="supported-regions-apis"></a>

IAM CODA has two APIs, which use Regions differently:

IAM CODA API  
The IAM CODA API is global. Its resources, such as capabilities, packages, and delegations, aren't specific to a Region. You call the IAM CODA API at a single endpoint, `https://coda.global.api.aws`, which is in the US East (N. Virginia) Region (us-east-1). If a policy limits the Regions that you can use, for example with the `aws:RequestedRegion` condition key, it must allow IAM CODA actions in that Region.

IAM CODA Access API  
The IAM CODA Access API is Regional. You call it in one of the supported Regions, at `https://coda-access.{{region}}.api.aws` (for example, `https://coda-access.us-west-2.api.aws`).

## Supported Regions for the IAM CODA Access API
<a name="supported-regions-list"></a>

The IAM CODA API is global, so it isn't limited to specific Regions. The IAM CODA Access API is available in the following Regions, which are the Regions that are enabled by default in an AWS account.


| Region name | Region code | 
| --- | --- | 
| US East (Ohio) | us-east-2 | 
| US East (N. Virginia) | us-east-1 | 
| US West (N. California) | us-west-1 | 
| US West (Oregon) | us-west-2 | 
| Asia Pacific (Mumbai) | ap-south-1 | 
| Asia Pacific (Osaka) | ap-northeast-3 | 
| Asia Pacific (Seoul) | ap-northeast-2 | 
| Asia Pacific (Singapore) | ap-southeast-1 | 
| Asia Pacific (Sydney) | ap-southeast-2 | 
| Asia Pacific (Tokyo) | ap-northeast-1 | 
| Canada (Central) | ca-central-1 | 
| Europe (Frankfurt) | eu-central-1 | 
| Europe (Ireland) | eu-west-1 | 
| Europe (London) | eu-west-2 | 
| Europe (Paris) | eu-west-3 | 
| Europe (Stockholm) | eu-north-1 | 
| South America (São Paulo) | sa-east-1 | 

For the endpoint in each Region, see [AWS IAM Cross Organization Delegation and Access endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/coda.html) in the *AWS General Reference*.

## Where IAM CODA activity appears
<a name="supported-regions-activity"></a>

IAM CODA resources, events, API activity, and metrics appear in the following Regions:

Role deployment  
IAM CODA creates the AWS CloudFormation stack for a delegation in the US East (N. Virginia) Region of the target account. For more information, see [How IAM CODA deploys roles in your accounts](customer-role-deployment.md).

Events  
IAM CODA sends events to Amazon EventBridge in the US East (N. Virginia) Region. For more information, see [Monitoring IAM CODA events in Amazon EventBridge](monitoring-events.md).

API activity  
AWS CloudTrail records calls to the IAM CODA API in the US East (N. Virginia) Region, and calls to the IAM CODA Access API in the Region where the operator makes the call. For more information, see [Logging IAM CODA API calls using AWS CloudTrail](logging-using-cloudtrail.md).

Usage metrics  
Amazon CloudWatch usage metrics for the IAM CODA API and for quotas are in the US East (N. Virginia) Region. Usage metrics for the IAM CODA Access API are in the Region where the operator makes the call. For more information, see [Monitoring IAM CODA usage with Amazon CloudWatch](monitoring-usage.md).

Service quotas  
You view quotas and request increases in the US East (N. Virginia) Region. For more information, see [IAM CODA service quotas](quotas.md).