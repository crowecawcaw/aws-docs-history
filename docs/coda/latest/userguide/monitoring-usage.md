

# Monitoring IAM CODA usage with Amazon CloudWatch

Amazon CloudWatch reports two kinds of usage metrics for AWS IAM Cross Organization Delegation and Access (IAM CODA) in the `AWS/Usage` namespace: how often each API operation is called, and how much of each quota your account uses. You don't need to turn on these metrics.

## API usage metrics
<a name="monitoring-usage-api"></a>

Use the API usage metrics to graph how often an operation is called in your account and to set alarms when usage approaches a threshold. Metrics for IAM CODA API operations are in the US East (N. Virginia) Region. Metrics for IAM CODA Access API operations are in the AWS Region where you call the operation.

The `CallCount` metric is the number of times that an operation was called in your account. The metric has no unit. The most useful statistic is `Sum`.

To find the metrics for IAM CODA, use the following dimensions.


| Dimension | Value | Description | 
| --- | --- | --- | 
| `Service` | `CODA` | The AWS service that the operation belongs to. | 
| `Type` | `API` | The type of usage that the metric tracks. | 
| `Resource` | The operation name | The API operation that was called, for example, `CreateDelegation` or `IssueGrantContext`. | 
| `Class` | `None` | The class of usage. API usage metrics use the value `None`. | 

For more information, see [AWS API usage metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AWS-API-Usage-Metrics.html) in the *Amazon CloudWatch User Guide*.

## Quota usage metrics
<a name="monitoring-usage-quotas"></a>

The quota usage metrics are in the US East (N. Virginia) Region. Use them to graph your usage against a quota and to set an alarm when usage approaches the quota. The metric name is `ResourceCount`, and the most useful statistic is `Maximum`. For more information, see [Visualizing your service quotas and setting alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Quotas-Visualize-Alarms.html) in the *Amazon CloudWatch User Guide*.

Each metric has the dimensions `Service` with the value `CODA`, `Type` with the value `Resource`, and `Class` with the value `None`. The following table lists the `Resource` and `ResourceId` dimension values for each quota.


| Quota | `Resource` | `ResourceId` | 
| --- | --- | --- | 
| Pending delegation requests per account | `Delegation` | `type/pending-delegation` | 
| Active delegations per account | `Delegation` | `type/active-delegation` | 
| Custom capabilities per account | `Capability` | `type/capability` | 
| Packages per account | `Package` | `type/package` | 
| Access groups per account | `AccessGroup` | `type/access-group` | 
| Delegations sent per target per day | `DailyDelegationsPerAccount` | `type/delegation` | 

For the quotas, see [IAM CODA service quotas](quotas.md).