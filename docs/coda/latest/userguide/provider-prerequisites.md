

# Prerequisites for service providers

Before you set up your service offering in AWS IAM Cross Organization Delegation and Access (IAM CODA), make sure that your service provider account meets the following requirements.

IAM CODA is available in your account, but sending delegation requests is opt-in. Before you create delegation requests, contact AWS Support or your Technical Account Manager to enable delegation requests for your account.

## AWS Support plan
<a name="provider-prerequisites-support-plan"></a>

To create a delegation request or propose a renewal, your service provider account must have AWS Business Support\+, AWS Enterprise Support, AWS Unified Operations, or AWS Partner-Led Support. Otherwise, `CreateDelegation` and `CreateDelegationRenewal` fail with `AccessDeniedException`. Customer accounts don't need an AWS Support plan to accept a delegation request. For more information about AWS Support plans, see [AWS Support Plans](https://docs.aws.amazon.com/awssupport/latest/user/aws-support-plans.html) in the *AWS Support User Guide*.

## Permissions for administrators
<a name="provider-prerequisites-permissions"></a>

To set up IAM CODA by using the console or the API, your AWS Identity and Access Management (IAM) principal in the service provider account needs permissions for IAM CODA actions.

The following policy allows all actions that have the `coda` prefix. Use it for administrators who set up the service offering and manage delegations. The policy doesn't allow `coda-access:IssueGrantContext`, which operators use to get access. For the permissions that operators need, see [Prerequisites for operators](operator-prerequisites.md).

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ManageServiceOfferingAndDelegations",
            "Effect": "Allow",
            "Action": "coda:*",
            "Resource": "*"
        }
    ]
}
```

For more information about creating IAM policies, see [Define custom IAM permissions with customer managed policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_create.html) in the *IAM User Guide*.

Next, define the session context mapping. For instructions, see [Managing the session context mapping](provider-session-context-mapping.md).