

# Permissions for account health and recommendations

Each account health operation is an IAM action with the same name, in the `ses` namespace. The following table lists the actions.


| Action | What it allows | Resource types | 
| --- | --- | --- | 
| `ses:GetHealth` | Read the health score, the account status, the vitals, and their issues. | None. Use `"Resource": "*"`. | 
| `ses:ListRecommendations` | List recommendations. | `identity` (optional) | 
| `ses:GetRecommendation` | Read one recommendation and its proposed change. | `identity`, `tenant` (optional) | 
| `ses:ListRecommendationEvents` | Read the history of a recommendation. | `identity`, `tenant` (optional) | 
| `ses:UpdateRecommendation` | Accept or reject the change that Amazon SES proposes for a recommendation. | `identity`, `tenant` (optional) | 
| `ses:PutAccountVdmAttributes` | Change your Virtual Deliverability Manager settings, including whether SES accepts eligible changes automatically. | None. Use `"Resource": "*"`. | 

Each of these actions supports the `ses:ApiVersion` condition key.

**Important**  
When you accept a proposed change, SES makes the change itself. It doesn't use the permissions of the principal who accepted it. The permission that controls an accepted change is `ses:UpdateRecommendation`. A policy that denies the underlying operation, such as `ses:PutAccountSuppressionAttributes`, doesn't stop a change that someone accepts. To stop a principal from accepting changes, deny `ses:UpdateRecommendation`.  
By design, the approval is the permission. Accepting a change with `UpdateRecommendation` or turning on automatic mode with `PutAccountVdmAttributes` authorizes SES to make the change. A service control policy that denies the underlying operation doesn't stop it either. AWS CloudTrail records the `UpdateRecommendation` and `PutAccountVdmAttributes` calls. The change that SES makes is recorded in the history of the recommendation, not as a separate CloudTrail event.

## Resource-level permissions
<a name="vdm-health-permissions-resources"></a>

You can limit `ses:GetRecommendation`, `ses:ListRecommendationEvents`, and `ses:UpdateRecommendation` to the resource that a recommendation is about. A recommendation's `ResourceArn` member shows that resource. Use one of the following ARN formats:
+ For a recommendation about a sending identity, such as a domain, use the following ARN format: `arn:aws:ses:{{region}}:{{account-id}}:identity/{{identity-name}}`
+ For a recommendation about a tenant, use the following ARN format: `arn:aws:ses:{{region}}:{{account-id}}:tenant/{{tenant-name}}/{{tenant-id}}`

SES authorizes a recommendation about your whole account, or about a dedicated IP address, against `"Resource": "*"`. To allow these recommendations, the policy must allow the action on `"*"`.

You can also limit `ses:ListRecommendations` to an identity. SES checks the identity when the request has the `RESOURCE_ARN` filter. For more information about combining these permissions, see [Granting granular access to recommendations](#vdm-health-permissions-granular).

`ses:GetHealth` has no resource type. A principal that can call `GetHealth` sees the issues for your whole account. This includes the IDs of recommendations about resources that the principal's other permissions don't cover.

## Granting granular access to recommendations
<a name="vdm-health-permissions-granular"></a>

You can give a principal access to every recommendation in your account, or only to the recommendations about specific resources. What a policy allows depends on the resource that SES checks for each request. The following table shows that resource.


| Operation | Resource that SES checks | 
| --- | --- | 
| `GetHealth` | `"*"`, for every request. | 
| `ListRecommendations` | The identity in the `RESOURCE_ARN` filter. When the request has no `RESOURCE_ARN` filter, `"*"`. | 
| `GetRecommendation`, `ListRecommendationEvents`, and `UpdateRecommendation` | The identity or the tenant that the recommendation is about. When the recommendation is about your whole account or a dedicated IP address, `"*"`. | 
| `PutAccountVdmAttributes` | `"*"`, for every request. | 

A recommendation isn't a resource, so a policy can't name one recommendation. A statement for an identity or a tenant covers every recommendation about it.

### Access to every recommendation
<a name="vdm-health-permissions-granular-all"></a>

To give a principal access to every recommendation, allow the actions on `"Resource": "*"`. For read-only access, leave out `ses:UpdateRecommendation` and `ses:PutAccountVdmAttributes`. For an example of each policy, see [Example policies](#vdm-health-permissions-examples).

Allow `"*"` only for a principal that needs it. The preceding table shows the requests that need `"*"`. For a principal that works with specific identities, name the identities, as described in [Access to the recommendations about specific identities](#vdm-health-permissions-granular-identities).

Accepting a change and rejecting a change use the same action, `ses:UpdateRecommendation`. A policy can't allow a principal to reject changes without also allowing the principal to accept them.

### Access to the recommendations about specific identities
<a name="vdm-health-permissions-granular-identities"></a>

Use this form for a principal that works with only some of your identities, such as a team that owns one domain. Allow the recommendation actions on the ARNs of those identities, and don't allow them on `"*"`.

The following policy allows a principal to list, read, and accept or reject the recommendations about the identity `example.com`. The second ARN has a wildcard, so the policy also covers every identity whose name ends with `.example.net`.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ses:ListRecommendations",
                "ses:GetRecommendation",
                "ses:ListRecommendationEvents",
                "ses:UpdateRecommendation"
            ],
            "Resource": [
                "arn:aws:ses:us-east-1:111122223333:identity/example.com",
                "arn:aws:ses:us-east-1:111122223333:identity/*.example.net"
            ]
        }
    ]
}
```

With this policy, the principal lists the recommendations for one identity at a time. The following AWS Command Line Interface (AWS CLI) command lists the recommendations about `example.com`. Replace the ARN with the ARN of your identity.

```bash
aws sesv2 list-recommendations \
    --filter '{"RESOURCE_ARN": "{{arn:aws:ses:us-east-1:111122223333:identity/example.com}}"}' \
    --region us-east-1
```

The following table shows what the principal can do.


| Request | Result | 
| --- | --- | 
| `ListRecommendations` with the `RESOURCE_ARN` filter set to an identity in the policy | Allowed. | 
| `ListRecommendations` without the `RESOURCE_ARN` filter | Denied. The request needs `"*"`. | 
| `GetRecommendation`, `ListRecommendationEvents`, or `UpdateRecommendation` for a recommendation about an identity in the policy | Allowed. | 
| The same operations for a recommendation about another identity or about a tenant | Denied. | 
| The same operations for a recommendation about your whole account or a dedicated IP address | Denied. The request needs `"*"`. | 
| `GetHealth` | Denied. The request needs `"*"`. | 

SES returns `AccessDeniedException` for a request that is denied.

### Access to every recommendation except those about specific identities
<a name="vdm-health-permissions-granular-except"></a>

You can stop a principal from opening or deciding on the recommendations about one identity. Allow the actions on `"*"`, and deny them on the ARN of that identity. The following policy does this for the identity `blocked.example.com`.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ses:GetHealth",
                "ses:ListRecommendations",
                "ses:GetRecommendation",
                "ses:ListRecommendationEvents",
                "ses:UpdateRecommendation"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Deny",
            "Action": [
                "ses:ListRecommendations",
                "ses:GetRecommendation",
                "ses:ListRecommendationEvents",
                "ses:UpdateRecommendation"
            ],
            "Resource": "arn:aws:ses:us-east-1:111122223333:identity/blocked.example.com"
        }
    ]
}
```

The Deny statement applies to `GetRecommendation`, `ListRecommendationEvents`, and `UpdateRecommendation` for every recommendation about the identity. It also applies to `ListRecommendations` when the `RESOURCE_ARN` filter names the identity.

**Important**  
The Deny statement doesn't hide the recommendations about the identity. A `ListRecommendations` request without the `RESOURCE_ARN` filter checks `"*"`, which the Deny statement doesn't match. The response includes those recommendations, with their titles and descriptions. `GetHealth` also returns their IDs.  
If a principal must not see the recommendations about a resource, don't allow the actions on `"*"`. Allow them only on the identities that the principal can see, as described in [Access to the recommendations about specific identities](#vdm-health-permissions-granular-identities).

### What a policy can't limit
<a name="vdm-health-permissions-granular-limits"></a>

Keep the following limits in mind when you write a policy.
+ An Allow statement on `"*"` covers every recommendation, including the recommendations about each identity and each tenant. You can't allow the recommendations about your whole account without `"*"`.
+ To give a principal the recommendations about your whole account and about only some identities, allow `"*"` and deny every other identity by ARN. An identity that you create later isn't denied until you add it to the policy.
+ These actions have no condition key for the type, vital, impact, or status of a recommendation. A policy can't limit access by those values.
+ A policy that denies the operation behind a proposed change doesn't stop a principal from accepting that change. The permission that controls an accepted change is `ses:UpdateRecommendation` on the resource that the recommendation is about.

## Example policies
<a name="vdm-health-permissions-examples"></a>

**Read-only access to account health and recommendations**  
The following policy allows a principal to read account health and every recommendation, and to read the history of each recommendation.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ses:GetHealth",
                "ses:ListRecommendations",
                "ses:GetRecommendation",
                "ses:ListRecommendationEvents"
            ],
            "Resource": "*"
        }
    ]
}
```

**Decisions on the recommendations for one domain**  
The following policy allows a principal to list, read, and accept or reject the recommendations about the domain `example.com` only.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ses:ListRecommendations",
                "ses:GetRecommendation",
                "ses:ListRecommendationEvents",
                "ses:UpdateRecommendation"
            ],
            "Resource": "arn:aws:ses:us-east-1:111122223333:identity/example.com"
        }
    ]
}
```

The principal gets the IDs of the recommendations from `ListRecommendations`, with the `RESOURCE_ARN` filter set to this ARN. This policy doesn't allow `ses:GetHealth`, or `ses:ListRecommendations` without that filter.

**Decisions on a tenant's recommendations**  
The following policy allows a tenant's administrators to read, and to accept or reject, the recommendations about that tenant. Replace {{MyTenant}} with the name of the tenant and {{tenant-id}} with its ID.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ses:GetRecommendation",
                "ses:ListRecommendationEvents",
                "ses:UpdateRecommendation"
            ],
            "Resource": "arn:aws:ses:us-east-1:111122223333:tenant/{{MyTenant}}/{{tenant-id}}"
        }
    ]
}
```

**Read access without decisions**  
The following policy allows a principal to read account health and every recommendation, but not to accept or reject a proposed change.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ses:GetHealth",
                "ses:ListRecommendations",
                "ses:GetRecommendation",
                "ses:ListRecommendationEvents"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Deny",
            "Action": "ses:UpdateRecommendation",
            "Resource": "*"
        }
    ]
}
```

In automatic mode, SES accepts eligible changes itself, so a deny on `ses:UpdateRecommendation` doesn't stop them. To stop a principal from turning on automatic mode, deny `ses:PutAccountVdmAttributes`. This also stops the principal from changing your other Virtual Deliverability Manager settings. For more information about automatic mode, see [Choosing manual or automatic mode](vdm-health-actions.md#vdm-health-actions-automatic).

For more information about the actions, resources, and condition keys that SES supports, see [Actions, resources, and condition keys for Amazon Simple Email Service v2](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sesv2.html) in the *Service Authorization Reference*.