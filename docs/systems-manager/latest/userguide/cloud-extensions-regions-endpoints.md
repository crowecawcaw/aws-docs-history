

# Regions and endpoints for AWS Systems Manager Cloud Extensions

To call the AWS Systems Manager Cloud Extensions API programmatically, use the endpoint of the AWS Region that you work in.

The following table lists the AWS Regions and the endpoints of the Cloud Extensions API. A blank cell in the **FIPS endpoint** column means that the Region doesn't have a Federal Information Processing Standard (FIPS) endpoint.


| Region name | Region | Endpoint | FIPS endpoint | 
| --- | --- | --- | --- | 
| US East (N. Virginia) | `us-east-1` | `cloudextensions.us-east-1.api.aws` | `cloudextensions-fips.us-east-1.api.aws` | 
| US East (Ohio) | `us-east-2` | `cloudextensions.us-east-2.api.aws` | `cloudextensions-fips.us-east-2.api.aws` | 
| US West (N. California) | `us-west-1` | `cloudextensions.us-west-1.api.aws` | `cloudextensions-fips.us-west-1.api.aws` | 
| US West (Oregon) | `us-west-2` | `cloudextensions.us-west-2.api.aws` | `cloudextensions-fips.us-west-2.api.aws` | 
| Canada (Central) | `ca-central-1` | `cloudextensions.ca-central-1.api.aws` | `cloudextensions-fips.ca-central-1.api.aws` | 
| Europe (Ireland) | `eu-west-1` | `cloudextensions.eu-west-1.api.aws` |  | 
| Europe (London) | `eu-west-2` | `cloudextensions.eu-west-2.api.aws` |  | 
| Europe (Paris) | `eu-west-3` | `cloudextensions.eu-west-3.api.aws` |  | 
| Europe (Frankfurt) | `eu-central-1` | `cloudextensions.eu-central-1.api.aws` |  | 
| Europe (Stockholm) | `eu-north-1` | `cloudextensions.eu-north-1.api.aws` |  | 
| Asia Pacific (Mumbai) | `ap-south-1` | `cloudextensions.ap-south-1.api.aws` |  | 
| Asia Pacific (Tokyo) | `ap-northeast-1` | `cloudextensions.ap-northeast-1.api.aws` |  | 
| Asia Pacific (Seoul) | `ap-northeast-2` | `cloudextensions.ap-northeast-2.api.aws` |  | 
| Asia Pacific (Osaka) | `ap-northeast-3` | `cloudextensions.ap-northeast-3.api.aws` |  | 
| Asia Pacific (Singapore) | `ap-southeast-1` | `cloudextensions.ap-southeast-1.api.aws` |  | 
| Asia Pacific (Sydney) | `ap-southeast-2` | `cloudextensions.ap-southeast-2.api.aws` |  | 
| South America (São Paulo) | `sa-east-1` | `cloudextensions.sa-east-1.api.aws` |  | 

To reach the Cloud Extensions API privately, use an interface VPC endpoint. For more information, see [Security in AWS Systems Manager Cloud Extensions](cloud-extensions-security.md).