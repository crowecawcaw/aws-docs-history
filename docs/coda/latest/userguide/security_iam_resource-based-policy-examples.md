

# Resource-based policy examples for IAM CODA

AWS IAM Cross Organization Delegation and Access (IAM CODA) supports one type of resource-based policy, the resource policy that you set on an access group. The policy controls which principals in your service provider account can use the capability grants that are associated with the access group. When a principal calls `IssueGrantContext`, IAM CODA evaluates the resource policy before authorizing the call. For the rules that apply to the policy, see [Set the resource policy](provider-access-groups.md#provider-access-groups-policy).

The following access group resource policy applies to principals in service provider account `111122223333` that have the principal tag `team` with the value `billing`. The policy allows those principals to get a grant context for the capability grants that are associated with the access group. The statement allows the account, so each principal's identity-based policy must also allow `coda-access:IssueGrantContext`.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowBillingTeamToGetGrantContext",
            "Effect": "Allow",
            "Principal": {
                "AWS": "111122223333"
            },
            "Action": "coda-access:IssueGrantContext",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "aws:PrincipalTag/team": "billing"
                }
            }
        }
    ]
}
```

To create an access group and set its policy, see [Create an access group](provider-access-groups.md#provider-access-groups-create) and [Set the resource policy](provider-access-groups.md#provider-access-groups-policy).