

# Quotas for AWS Transform

Your AWS account has default quotas, formerly referred to as limits, for each AWS service. Unless otherwise noted, each quota is Region-specific. You can request increases for some quotas, and other quotas cannot be increased.

To view the quotas for AWS Transform, open the [Service Quotas console](https://console.aws.amazon.com/servicequotas/home). In the navigation pane, choose **AWS services** and select **AWS Transform**.

To request a quota increase, see [Requesting a Quota Increase](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html) in the *Service Quotas User Guide*. If the quota is not yet available in Service Quotas use the [limit increase form](https://console.aws.amazon.com/support/home#/case/create?issueType=service-limit-increase).

Your AWS account has the following quotas related to AWS Transform.


| Workload | Dimension | Quota | Adjustable | Description | 
| --- | --- | --- | --- | --- | 
| Platform | Workspaces per AWS Region per AWS Transform-enabled account | 100 workspaces for each supported AWS Region | Yes | The maximum number of workspaces per AWS Transform-enabled account per AWS Region | 
| VMWare Migration | Server count for each wave | Each wave: 150 servers | No | The maximum number of servers in a wave | 
| Mainframe | Concurrent jobs for each IAM Identity Center account | 10 jobs for each supported Region | Yes | The maximum number of concurrent Mainframe jobs in an IAM Identity Center account | 
|  | Lines of code for each job | 30,000,000 lines of code for each supported region | No | The maximum number of lines of code for each job. | 
|  | Analysis monthly lines of code | 100,000,000 lines of code for each supported region | Yes | The maximum number of lines of code for Analyze Code job objective in a calendar month | 
|  | Business document generation monthly lines of code | 50,000,000 lines of code for each supported region | Yes | The maximum number of lines of code for Business Documentation Generation job objective in a calendar month | 
|  | Technical document generation monthly lines of code | 50,000,000 lines of code for each supported region | Yes | The maximum number of lines of code for Technical Documentation Generation job objective in a calendar month | 
|  | Transform of lines of code | 10,000,000 lines of code for each supported region | Yes | The maximum number of lines of code transformed in a calendar month | 
|  | Decomposition monthly lines of code | 50,000,000 lines of code for each supported region | Yes | The maximum number of lines of code for Decomposition job objective in a calendar month | 
|  | Reforge monthly lines of code | 50,000,000 lines of code for each supported region | Yes | The maximum number of lines of code for Reforge job objective in a calendar month | 
|  | Extracted business logic monthly lines of code | 50,000,000 lines of code for each supported region | Yes | The maximum number of lines of code for Extracted Business Logic job objective in a calendar month | 
|  | Modernization build agent lines of code for each job (preview) | 500,000 lines of code for each job | No | The maximum number of input lines of code for each job that uses the modernization build agent during preview | 
| .NET | .NET monthly lines of code (web & IDE) | 3,000,000 lines of code for each supported Region | Yes | The maximum lines of .NET application code that can be transformed in a calendar month in each supported AWS Region of an IAM Identity Center account | 
|  | Concurrent .NET jobs with the Microsoft Visual Studio Extension for each IAM Identity Center account | 10 jobs for each supported Region | Yes | The maximum number of concurrent .NET transformation jobs in each supported AWS Region of an IAM Identity Center account when using the Microsoft Visual Studio Extension. | 
|  | Concurrent .NET web jobs for each IAM Identity Center account | 5 jobs for each supported Region | Yes | The maximum number of concurrent .NET transformation jobs in each supported AWS Region of an IAM Identity Center account when using the AWS Transform web app. | 
| Custom transformations | Custom transformation definitions | 1,000 | Yes | The maximum number of custom transformation definitions | 
|  | Custom transformation definition size  | 10 MB | No | The maximum total size of all files included in the transformation definition, including document references. | 
|  | Custom transformation monthly CLI conversation requests  | 10,000,000 | Yes | The maximum number of custom transformation conversation requests made in the CLI allowed in a calendar month | 
| Assessment | Server count limit for each assessment | Each assessment: 30,000 servers | No | The maximum number of servers in a single assessment | 