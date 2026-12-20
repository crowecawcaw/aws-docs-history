

# Regions and IP ranges for AWS Quick

This topic provides Region-specific information for AWS Quick, including the website for user access, API endpoints, IP address ranges, where inference requests are handled, and where web search requests are handled for each AWS Region.

**Note**  
AWS Quick is available in many AWS Regions. AWS hosts its cloud-computing resources in secure facilities around the world, such as in North America, Europe, and Asia. Each facility is part of an AWS Region. To learn more about AWS Regions and Availability Zones (AZs), see [Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/) on the AWS website.

## URLs, endpoints, and IP addresses
<a name="regions-qs"></a>

AWS Quick is currently supported in the following AWS Regions. The following table provides websites, IP address ranges, and endpoints for AWS Quick in each AWS Region. The IP address ranges are for AWS Quick outbound traffic. AWS Quick uses these ranges to connect to your databases. These are not the ranges you use to reach the AWS Quick website or service API. To learn how to authorize AWS Quick, see [Authorizing connections to AWS data sources](https://docs.aws.amazon.com/quick/latest/userguide/network-and-database-requirements.html#enabling-access).



| Region name | Region code | Agentic Features | Website for user access | API endpoints (HTTPS) | IP address range for data source connectivity | 
| --- | --- | --- | --- | --- | --- | 
| US East (Ohio) | us-east-2 | No |  https://us-east-2.quicksight.aws.amazon.com  |  quicksight.us-east-2.amazonaws.com  | 52.15.247.160/27 | 
| US East (N. Virginia) | us-east-1 | Yes |  https://us-east-1.quicksight.aws.amazon.com  |  quicksight.us-east-1.amazonaws.com  | 52.23.63.224/27 | 
| US West (Oregon) | us-west-2 | Yes |  https://us-west-2.quicksight.aws.amazon.com  |  quicksight.us-west-2.amazonaws.com  | 54.70.204.128/27 | 
| Africa (Cape Town) | af-south-1 | No |  https://af-south-1.quicksight.aws.amazon.com  |  quicksight.af-south-1.amazonaws.com  | 13.246.220.192/27 | 
| Asia Pacific (Jakarta) | ap-southeast-3 | No |  https://ap-southeast-3.quicksight.aws.amazon.com  |  quicksight.ap-southeast-3.amazonaws.com  | 43.218.71.192/27 | 
| Asia Pacific (Malaysia) | ap-southeast-5 | No |  https://ap-southeast-5.quicksight.aws.amazon.com  |  quicksight.ap-southeast-5.amazonaws.com  | 56.68.33.0/27 | 
| Asia Pacific (Mumbai) | ap-south-1 | Yes |  https://ap-south-1.quicksight.aws.amazon.com  |  quicksight.ap-south-1.amazonaws.com  | 52.66.193.64/27 | 
| Asia Pacific (Seoul) | ap-northeast-2 | No |  https://ap-northeast-2.quicksight.aws.amazon.com  |  quicksight.ap-northeast-2.amazonaws.com  | 13.124.145.32/27 | 
| Asia Pacific (Singapore) | ap-southeast-1 | Yes |  https://ap-southeast-1.quicksight.aws.amazon.com  |  quicksight.ap-southeast-1.amazonaws.com  | 13.229.254.0/27 | 
| Asia Pacific (Sydney) | ap-southeast-2 | Yes |  https://ap-southeast-2.quicksight.aws.amazon.com  |  quicksight.ap-southeast-2.amazonaws.com  | 54.153.249.96/27 | 
| Asia Pacific (Tokyo) | ap-northeast-1 | Yes |  https://ap-northeast-1.quicksight.aws.amazon.com  |  quicksight.ap-northeast-1.amazonaws.com  | 13.113.244.32/27 | 
| Canada (Central) | ca-central-1 | No |  https://ca-central-1.quicksight.aws.amazon.com  |  quicksight.ca-central-1.amazonaws.com  | 15.223.73.0/27 | 
| China (Beijing) | cn-north-1 | No |  https://cn-north-1.quicksight.amazonaws.cn  |  quicksight.cn-north-1.amazonaws.com.cn  | 71.136.65.64/27 | 
| Europe (Frankfurt) | eu-central-1 | Yes |  https://eu-central-1.quicksight.aws.amazon.com  |  quicksight.eu-central-1.amazonaws.com  | 35.158.127.192/27 | 
| Europe (Ireland) | eu-west-1 | Yes |  https://eu-west-1.quicksight.aws.amazon.com  |  quicksight.eu-west-1.amazonaws.com  | 52.210.255.224/27 | 
| Europe (London) | eu-west-2 | Yes |  https://eu-west-2.quicksight.aws.amazon.com  |  quicksight.eu-west-2.amazonaws.com  | 35.177.218.0/27 | 
| Europe (Milan) | eu-south-1 | No |  https://eu-south-1.quicksight.aws.amazon.com  |  quicksight.eu-south-1.amazonaws.com  | 18.102.150.128/27 | 
| Europe (Paris) | eu-west-3 | Yes |  https://eu-west-3.quicksight.aws.amazon.com  |  quicksight.eu-west-3.amazonaws.com  | 13.38.202.0/27 | 
| Europe (Spain) | eu-south-2 | Yes |  https://eu-south-2.quicksight.aws.amazon.com  |  quicksight.eu-south-2.amazonaws.com  | 18.101.99.160/27 | 
| Europe (Stockholm) | eu-north-1 | No |  https://eu-north-1.quicksight.aws.amazon.com  |  quicksight.eu-north-1.amazonaws.com  | 13.53.191.64/27 | 
| Europe (Zurich) | eu-central-2 | No |  https://eu-central-2.quicksight.aws.amazon.com  |  quicksight.eu-central-2.amazonaws.com  | 16.63.53.32/27 | 
| South America (São Paulo) | sa-east-1 | Yes |  https://sa-east-1.quicksight.aws.amazon.com  |  quicksight.sa-east-1.amazonaws.com  | 18.230.46.192/27 | 
| AWS GovCloud (US-East) | us-gov-east-1 | No |  https://quicksight.us-gov-east-1.amazonaws.com  |  quicksight.us-gov-east-1.amazonaws.com  | 18.252.165.64/27 | 
| AWS GovCloud (US-West) | us-gov-west-1 | Yes |  https://quicksight.us-gov-west-1.amazonaws.com  |  quicksight.us-gov-west-1.amazonaws.com  | 160.1.180.32/27 | 
| Israel (Tel Aviv) | il-central-1 | No |  https://il-central-1.quicksight.aws.amazon.com  |  quicksight.il-central-1.amazonaws.com  | 51.17.195.32/27 | 
| Middle East (UAE) | me-central-1 | No |  https://me-central-1.quicksight.aws.amazon.com  |  quicksight.me-central-1.amazonaws.com  | 51.112.11.224/27 | 

If your IAM Identity Center instance is replicated to multiple Regions, you can create your Quick Enterprise subscription in an active additional Region. For more information, see [Set up AWS Quick with IAM Identity Center multi-Region](configuring-iam-identity-center.md#idc-multi-region).

## Cross-Region web search
<a name="web-search-cross-region"></a>

AWS Quick makes cross-Region calls for web search in the Chat, Agents, and Research features. Web search requests are processed in the Region shown in the following table.

### Web search regional availability
<a name="web-search-regional-availability"></a>



| Region name and code | Web search processing Region | 
| --- | --- | 
| US East (N. Virginia) (us-east-1) | US East (N. Virginia) (us-east-1) | 
| US West (Oregon) (us-west-2) | US East (N. Virginia) (us-east-1) | 
| Asia Pacific (Mumbai) (ap-south-1) | Asia Pacific (Tokyo) (ap-northeast-1) | 
| Asia Pacific (Singapore) (ap-southeast-1) | Asia Pacific (Singapore) (ap-southeast-1) | 
| Asia Pacific (Sydney) (ap-southeast-2) | Asia Pacific (Sydney) (ap-southeast-2) | 
| Asia Pacific (Tokyo) (ap-northeast-1) | Asia Pacific (Tokyo) (ap-northeast-1) | 
| Europe (Frankfurt) (eu-central-1) | Europe (Ireland) (eu-west-1) | 
| Europe (Ireland) (eu-west-1) | Europe (Ireland) (eu-west-1) | 
| Europe (London) (eu-west-2) | Europe (Ireland) (eu-west-1) | 
| Europe (Paris) (eu-west-3) | Europe (Frankfurt) (eu-central-1) | 
| Europe (Spain) (eu-south-2) | Europe (Frankfurt) (eu-central-1) | 
| South America (São Paulo) (sa-east-1) | US East (N. Virginia) (us-east-1) | 

## Cross-Region inference
<a name="cross-region-inference"></a>

With cross-Region inference, AWS Quick picks the best AWS Region in your geography to handle your request. This gives you access to more compute resources and models. With it, you get:
+ Complete access to the most advanced AWS Quick AI capabilities and features
+ Access to a variety of models suitable for different tasks
+ Improved performance for all your applications

Cross-Region inference requests stay within the AWS Regions in your geography. For example, a request made in the US stays in AWS Regions in the US. Your data is stored only in your primary Region. But when you use cross-Region inference, your prompts and results might move to another Region. Amazon encrypts all data that it sends across its network.

**Note**  
There is no additional cost for using cross-Region inference.  
Amazon CloudWatch and AWS CloudTrail logs do not specify the AWS Region in which data inference occurs.

### Supported Regions for cross-Region inference
<a name="cross-region-inference-supported-regions"></a>

The following table summarizes the inference Regions for each AWS Region where AWS Quick agentic features are available.



| Region name and code | Inference Regions | 
| --- | --- | 
| US East (N. Virginia) (us-east-1) | US East (N. Virginia) (us-east-1)<br />US East (Ohio) (us-east-2)<br />US West (Oregon) (us-west-2) | 
| US West (Oregon) (us-west-2) | US East (N. Virginia) (us-east-1)<br />US East (Ohio) (us-east-2)<br />US West (Oregon) (us-west-2) | 
| Asia Pacific (Mumbai) (ap-south-1) | Global CRIS | 
| Asia Pacific (Singapore) (ap-southeast-1) | Global CRIS | 
| Asia Pacific (Sydney) (ap-southeast-2) | Asia Pacific (Sydney) (ap-southeast-2)<br />Asia Pacific (Melbourne) (ap-southeast-4) | 
| Asia Pacific (Tokyo) (ap-northeast-1) | Asia Pacific (Tokyo) (ap-northeast-1)<br />Asia Pacific (Osaka) (ap-northeast-3) | 
| Europe (Frankfurt) (eu-central-1) | Europe (Frankfurt) (eu-central-1)<br />Europe (Ireland) (eu-west-1)<br />Europe (Paris) (eu-west-3)<br />Europe (Stockholm) (eu-north-1)<br />Europe (Milan) (eu-south-1)<br />Europe (Spain) (eu-south-2) | 
| Europe (Ireland) (eu-west-1) | Europe (Frankfurt) (eu-central-1)<br />Europe (Ireland) (eu-west-1)<br />Europe (Paris) (eu-west-3)<br />Europe (Stockholm) (eu-north-1)<br />Europe (Milan) (eu-south-1)<br />Europe (Spain) (eu-south-2) | 
| Europe (London) (eu-west-2) | Europe (Frankfurt) (eu-central-1)<br />Europe (Ireland) (eu-west-1)<br />Europe (London) (eu-west-2)<br />Europe (Paris) (eu-west-3)<br />Europe (Stockholm) (eu-north-1)<br />Europe (Milan) (eu-south-1)<br />Europe (Spain) (eu-south-2) | 
| Europe (Paris) (eu-west-3) | Europe (Frankfurt) (eu-central-1)<br />Europe (Ireland) (eu-west-1)<br />Europe (Paris) (eu-west-3)<br />Europe (Stockholm) (eu-north-1)<br />Europe (Milan) (eu-south-1)<br />Europe (Spain) (eu-south-2) | 
| Europe (Spain) (eu-south-2) | Europe (Frankfurt) (eu-central-1)<br />Europe (Ireland) (eu-west-1)<br />Europe (Paris) (eu-west-3)<br />Europe (Stockholm) (eu-north-1)<br />Europe (Milan) (eu-south-1)<br />Europe (Spain) (eu-south-2) | 
| South America (São Paulo) (sa-east-1) | Global CRIS | 

**Note**  
AWS Quick manages this cross-Region inference routing for you. You can't configure it, and Amazon Bedrock controls such as service control policies (SCPs) and IAM inference-profile permissions aren't available in AWS Quick.

## AWS Regions for Amazon Q in Quick
<a name="regions-q-in-quick"></a>

### Supported AWS Regions for Amazon Q in Quick
<a name="regions-aqs"></a>

Amazon Q in Quick Generative BI features including scenarios are currently supported in the following AWS Regions:



| Region | Scenarios | 
| --- | --- | 
| US East (N. Virginia) (us-east-1) | Yes | 
| US East (Ohio) (us-east-2) | Yes | 
| US West (Oregon) (us-west-2) | Yes | 
| Asia Pacific (Mumbai) (ap-south-1) | Yes | 
| Asia Pacific (Seoul) (ap-northeast-2) | Yes | 
| Asia Pacific (Singapore) (ap-southeast-1) | Yes | 
| Asia Pacific (Tokyo) (ap-northeast-1) | Yes | 
| Asia Pacific (Sydney) (ap-southeast-2) | Yes | 
| Canada (Central) (ca-central-1) | Not Available | 
| Europe (Frankfurt) (eu-central-1) | Yes | 
| Europe (Ireland) (eu-west-1) | Yes | 
| Europe (London) (eu-west-2) | Yes | 
| Europe (Paris) (eu-west-3) | Yes | 
| Europe (Stockholm) (eu-north-1) | Not Available | 
| Europe (Zurich) (eu-central-2) | Not Available | 
| South America (São Paulo) (sa-east-1) | Not Available | 

For the AWS Regions where AWS Quick processes cross-Region inference requests, see [Supported Regions for cross-Region inference](#cross-region-inference-supported-regions).