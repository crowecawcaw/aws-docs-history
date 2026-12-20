

# Prerequisites for operators

Before you access customer accounts with AWS IAM Cross Organization Delegation and Access (IAM CODA), make sure that you have the required permissions and that your administrator has completed the setup for you.

## Permissions
<a name="operator-prerequisites-permissions"></a>

Your AWS Identity and Access Management (IAM) principal in the service provider account needs the permissions in the following policy.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "FindAccessGroupsAndCapabilityGrants",
            "Effect": "Allow",
            "Action": [
                "coda:ListAccessGroups",
                "coda:ListCapabilityGrants",
                "coda:GetCapability",
                "coda:GetCapabilityGrant"
            ],
            "Resource": "*"
        },
        {
            "Sid": "GetGrantContextForCapabilityGrants",
            "Effect": "Allow",
            "Action": "coda-access:IssueGrantContext",
            "Resource": "*"
        },
        {
            "Sid": "AssumeRolesInCustomerAccounts",
            "Effect": "Allow",
            "Action": [
                "sts:AssumeRole",
                "sts:SetContext"
            ],
            "Resource": "*",
            "Condition": {
                "ForAnyValue:StringEquals": {
                    "sts:RequestContextProviders": "arn:aws:iam::aws:contextProvider/CODA"
                }
            }
        }
    ]
}
```

The statements have the following purposes:
+ `FindAccessGroupsAndCapabilityGrants` – Required to find access groups and capability grants. The console uses all four actions. The AWS Command Line Interface (AWS CLI) lookups use the two list actions.
+ `GetGrantContextForCapabilityGrants` – Required when the access group's resource policy allows your account instead of naming your principal. The default resource policy allows your account.
+ `AssumeRolesInCustomerAccounts` – Required to assume the IAM roles in customer accounts.

This policy doesn't limit the customer accounts that you can access. The `AssumeRolesInCustomerAccounts` statement allows you to assume a role only in a request that includes a grant context from IAM CODA. To limit access further, your administrator can do one or both of the following:
+ Limit the `AssumeRolesInCustomerAccounts` statement to the customer accounts that you work with. For an example, see [Allow an operator to access one customer account](security_iam_id-based-policy-examples.md#security_iam_id-based-policy-examples-operator).
+ Use access groups to control which capability grants you can use. For more information, see [Managing access groups](provider-access-groups.md).

## Setup by your administrator
<a name="operator-prerequisites-setup"></a>

Make sure that your service provider administrator has completed the following setup:
+ The session context mapping is defined, and it resolves `Operator` and `OperatorEntity` for your principal. For example, if the mapping takes a value from a principal tag, your principal must have that tag. For more information, see [Managing the session context mapping](provider-session-context-mapping.md).
+ The resource policy of the access group that you use allows your principal. The default policy allows the principals in your account that have the `coda-access:IssueGrantContext` permission. For more information, see [Set the resource policy](provider-access-groups.md#provider-access-groups-policy).