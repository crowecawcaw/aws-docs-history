

# GuardDuty Lambda Protection

Lambda Protection helps you identify potential security threats when an [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) function is invoked in your AWS environment. When you enable Lambda Protection, GuardDuty starts monitoring Lambda network activity logs. This includes [VPC Flow Logs](guardduty_data-sources.md#guardduty_vpc) from all Lambda functions for your account, including those logs that don't use virtual private cloud (VPC) networking. It also includes logs that are generated when a Lambda function is invoked. GuardDuty identifies suspicious network traffic that indicates potentially malicious code in your Lambda function. When this happens, GuardDuty generates one or more [Lambda Protection finding types](lambda-protection-finding-types.md).

You can configure Lambda Protection along with all other protection plans from a single page in the GuardDuty console. For more information, see [Configuring protection plans](protection-plans.md).

## Lambda Network Activity Monitoring
<a name="gdu-lambda-flow-logs"></a>

When you enable Lambda Protection, GuardDuty monitors Lambda network activity logs that get generated when a Lambda function in your account is invoked. This helps you detect potential security threats to the Lambda function. For Lambda functions that are configured to use VPC networking, you don't need to enable VPC flow logs. This exemption applies to the elastic network interfaces (ENI) that Lambda creates for GuardDuty. GuardDuty only charges for the volume of Lambda network activity logs processed (in GB) to generate a finding. GuardDuty optimizes cost by applying smart filters and analyzing a subset of Lambda network activity logs that are relevant to threat detection.

**Note**  
Lambda Network Activity Monitoring doesn't include logs for [Lambda@Edge functions](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/edge-functions-logs.html) and [Lambda MicroVM functions](https://docs.aws.amazon.com/lambda/latest/dg/lambda-microvms-guide.html).

GuardDuty doesn't manage your Lambda network activity logs (including VPC and non-VPC flow logs), or make them accessible in your account.

Lambda network activity logs are subject to change, including expansion to other network activity such as Domain Name System (DNS) query data that is generated when Lambda functions are invoked. The expansion into other forms of network activity monitoring increases the volume of data that GuardDuty processes for Lambda Protection. This directly affects the usage costs of Lambda Protection. Whenever GuardDuty starts monitoring an additional network activity log, it notifies the accounts that have enabled Lambda Protection. GuardDuty sends this notice at least 30 days before the release.

## 30-day free trial
<a name="lambda-protection-free-trial"></a>

Lambda Protection includes a 30-day free trial that works as follows:
+ When you enable GuardDuty in an AWS account in a new Region for the first time, you get a 30-day free trial. In this case, GuardDuty also enables Lambda Protection, which is included in the free trial. 
+ When you are already using GuardDuty and decide to enable Lambda Protection for the first time, your account in this Region gets a 30-day free trial for Lambda Protection.
+ You can choose to disable Lambda Protection in any Region at any time.
+ During the 30-day free trial, you can get an estimate of your usage costs in that account and Region. After the 30-day free trial ends, GuardDuty doesn't automatically disable Lambda Protection. Your account in this Region starts incurring usage costs. For more information about usage costs, see [Monitoring GuardDuty Usage and Estimating Costs](monitoring_costs.md).