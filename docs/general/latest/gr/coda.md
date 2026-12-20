

# IAM Cross Organization Delegation and Access endpoints and quotas

To connect programmatically to an AWS service, you use an endpoint. AWS services offer the following endpoint types in some or all of the AWS Regions that the service supports: IPv4 endpoints, dual-stack endpoints, and FIPS endpoints. Some services provide global endpoints. For more information, see [AWS service endpoints](rande.md).

Service quotas, also referred to as limits, are the maximum number of service resources or operations for your AWS account. For more information, see [AWS service quotas](aws_service_limits.md).

The following are the service endpoints and service quotas for this service.

## Service endpoints
<a name="coda_region"></a>


**IAM CODA**  

| Region Name | Region | Endpoint | Protocol | 
| --- | --- | --- | --- | 
| US East (N. Virginia) | us-east-1 | coda.global.api.aws | HTTPS | 


**IAM CODA Access**  

| Region Name | Region | Endpoint | Protocol | 
| --- | --- | --- | --- | 
| US East (Ohio) | us-east-2 | coda-access.us-east-2.api.aws | HTTPS | 
| US East (N. Virginia) | us-east-1 | coda-access.us-east-1.api.aws | HTTPS | 
| US West (N. California) | us-west-1 | coda-access.us-west-1.api.aws | HTTPS | 
| US West (Oregon) | us-west-2 | coda-access.us-west-2.api.aws | HTTPS | 
| Asia Pacific (Mumbai) | ap-south-1 | coda-access.ap-south-1.api.aws | HTTPS | 
| Asia Pacific (Osaka) | ap-northeast-3 | coda-access.ap-northeast-3.api.aws | HTTPS | 
| Asia Pacific (Seoul) | ap-northeast-2 | coda-access.ap-northeast-2.api.aws | HTTPS | 
| Asia Pacific (Singapore) | ap-southeast-1 | coda-access.ap-southeast-1.api.aws | HTTPS | 
| Asia Pacific (Sydney) | ap-southeast-2 | coda-access.ap-southeast-2.api.aws | HTTPS | 
| Asia Pacific (Tokyo) | ap-northeast-1 | coda-access.ap-northeast-1.api.aws | HTTPS | 
| Canada (Central) | ca-central-1 | coda-access.ca-central-1.api.aws | HTTPS | 
| Europe (Frankfurt) | eu-central-1 | coda-access.eu-central-1.api.aws | HTTPS | 
| Europe (Ireland) | eu-west-1 | coda-access.eu-west-1.api.aws | HTTPS | 
| Europe (London) | eu-west-2 | coda-access.eu-west-2.api.aws | HTTPS | 
| Europe (Paris) | eu-west-3 | coda-access.eu-west-3.api.aws | HTTPS | 
| Europe (Stockholm) | eu-north-1 | coda-access.eu-north-1.api.aws | HTTPS | 
| South America (São Paulo) | sa-east-1 | coda-access.sa-east-1.api.aws | HTTPS | 

## Service quotas
<a name="coda_quotas"></a>


| Name | Default | Adjustable | 
| --- | --- | --- | 
| Pending delegation requests per account | 50 | Yes | 
| Active delegations per account | 1,000 | Yes | 
| Custom capabilities per account | 200 | Yes | 
| Packages per account | 50 | Yes | 
| Access groups per account | 50 | Yes | 
| Delegations sent per target per day | 10 | Yes | 