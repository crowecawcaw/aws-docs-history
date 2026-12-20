

# IAM CODA service quotas

The following table provides the default service quotas for AWS IAM Cross Organization Delegation and Access (IAM CODA). For information about quotas that can be changed, see [AWS service quotas](https://docs.aws.amazon.com/general/latest/gr/aws_service_limits.html) in the *AWS General Reference*. The quotas apply to a service provider account across all AWS Regions.


| Quota | Default | Adjustable | Description | 
| --- | --- | --- | --- | 
| Pending delegation requests per account | 50 | Yes | The maximum number of delegation requests with the status `REQUESTED` that your account can have at one time, across all targets. | 
| Active delegations per account | 1,000 | Yes | The maximum number of delegations that can be in effect in your account at one time, across all targets. | 
| Custom capabilities per account | 200 | Yes | The maximum number of capabilities that you can create. AWS managed capabilities don't count toward this quota. | 
| Packages per account | 50 | Yes | The maximum number of packages that you can create. | 
| Access groups per account | 50 | Yes | The maximum number of access groups that you can create. | 
| Delegations sent per target per day | 10 | Yes | The maximum number of delegation requests that you can send to the same target in 24 hours. | 

## How IAM CODA counts delegations
<a name="quotas-rules"></a>

IAM CODA counts delegations toward the quotas as follows:
+ A delegation whose status is `ACCEPTED` or `SUSPENDED` counts toward the active delegations quota.
+ IAM CODA checks your active delegations quota when the customer accepts a delegation request. If you're at the quota, the customer's request to accept fails.
+ For the delegations sent per target per day quota, a day is a rolling 24 hours. An organization in AWS Organizations, its organizational units, and its management account count as one target.

## Other limits
<a name="quotas-limits"></a>

Limits on individual values, such as the number of parameters in a capability, the number of organizational units in a delegation request, and the length of a policy, aren't quotas and can't be increased. They are described with each task. For more information, see [Parameters and policy variables](provider-capabilities.md#provider-capabilities-parameters), [Create a package](provider-packages.md#provider-packages-create), [Set the resource policy](provider-access-groups.md#provider-access-groups-policy), and [Create a delegation request](provider-delegation-request.md).

For a delegation that targets an organization or organizational units, IAM CODA uses AWS CloudFormation StackSets in the organization's management account to provision AWS Identity and Access Management (IAM) roles. StackSets have their own quotas, such as the number of StackSets in an account and the number of stacks in a StackSet. If the customer's account reaches one of them, the customer requests the increase. For more information, see [Understand CloudFormation quotas](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-limits.html) in the *AWS CloudFormation User Guide* and [Capability grants are `FAILED` after you accept a delegation request](customer-troubleshooting.md#customer-troubleshooting-grants-failed).

## Managing your IAM CODA service quotas
<a name="quotas-managing"></a>

You view the quotas and request increases in the US East (N. Virginia) Region (us-east-1), under the service name **AWS IAM Cross Organization Delegation and Access**. To view the quotas for your account and to request an increase, see [Viewing service quotas](https://docs.aws.amazon.com/servicequotas/latest/userguide/gs-request-quota.html) and [Requesting a quota increase](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html) in the *Service Quotas User Guide*. AWS might set a lower quota for an account to prevent fraud and abuse.

To track your usage of each quota, see [Quota usage metrics](monitoring-usage.md#monitoring-usage-quotas). The endpoints and quotas are also listed in [AWS IAM Cross Organization Delegation and Access endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/coda.html) in the *AWS General Reference*.