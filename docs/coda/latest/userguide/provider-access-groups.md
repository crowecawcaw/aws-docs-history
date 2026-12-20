

# Managing access groups

In AWS IAM Cross Organization Delegation and Access (IAM CODA), an access group controls which of your operators can use your capability grants. When a customer accepts a delegation request, IAM CODA associates the delegation's capability grants with the access group that you specified in the delegation request. To change which operators can use the capability grants, set the resource policy of the access group, or move the capability grants to other access groups. For more information, see [Access groups](concepts-access-groups.md).

## Create an access group
<a name="provider-access-groups-create"></a>

An access group has a name, an optional description, and optional tags. The name can be up to 256 characters, and the description up to 1,024 characters. Two access groups can have the same name, but we recommend that you give each access group a different name.

You can set the description only with the AWS Command Line Interface (AWS CLI) or the API. You can add up to 50 tags. A quota limits the number of access groups that you can create. For more information, see [IAM CODA service quotas](quotas.md).

A new access group has a default resource policy. The default policy allows a principal in your account to use the access group's capability grants if the principal's identity-based policy also allows the `coda-access:IssueGrantContext` action. Operators call this action to get access, as described in [How access works](concepts-access-works.md). To restrict access, see [Set the resource policy](#provider-access-groups-policy).

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Access management**.

1. Choose **Create access group**.

1. Under **Access group details**, for **Access group name**, enter a name for the access group.

1. (Optional) Under **Access group tags**, choose **Add new tag**, and then enter a key and an optional value.

1. Choose **Create access group**.

The access group appears in the **Access groups** table.

------
#### [ AWS CLI ]

Run the following command. The description and the tags are optional.

```bash
aws coda create-access-group \
    --name "{{Billing operators}}" \
    --description "{{Operators who work with customer billing data}}" \
    --tags {{cost-center}}={{12345}}
```

In the output, note the value of `AccessGroup.AccessGroupArn`. You use this Amazon Resource Name (ARN) to set the resource policy, to associate capability grants, and to create delegation requests.

------

## List access groups
<a name="provider-access-groups-list"></a>

You can list your access groups and filter the list by name or by capability grant. A name filter returns the access groups whose names contain the value that you specify. The match is case sensitive. You can specify one value for each filter. You can also list capability grants and filter that list by properties such as the access group, the delegation, or the status.

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Access management**.

1. View your access groups in the **Access groups** table.

1. (Optional) To filter the table, choose **Find access group(s)**, choose **Name**, and then enter all or part of a name.

1. (Optional) To view the capability grants that are associated with an access group, choose the name of the access group.

------
#### [ AWS CLI ]

To list all of your access groups, run the following command. The output includes the Amazon Resource Name (ARN) of each access group (`AccessGroupArn`). Use this ARN in the other commands for access groups.

```bash
aws coda list-access-groups
```

To list the access groups whose names contain a value, run the following command.

```bash
aws coda list-access-groups \
    --name Comparison=CONTAINS,Value={{Billing}}
```

To list the access groups that a capability grant is associated with, run the following command.

```bash
aws coda list-access-groups \
    --capability-grant-arn Comparison=EQUALS,Value={{arn:aws:coda::111122223333:capability-grant/examplecapabilitygrant1}}
```

To view one access group, including its description and tags, run the following command.

```bash
aws coda get-access-group \
    --access-group-arn {{arn:aws:coda::111122223333:access-group/exampleaccessgroup1}}
```

To list the capability grants that are associated with an access group, run the following command. The output includes the ARN of each capability grant (`CapabilityGrantArn`), and the ARNs of its capability (`CapabilityArn`), its delegation (`DelegationArn`), and its linked account (`LinkedAccountArn`). The last part of the linked account ARN is the ID of the customer account.

```bash
aws coda list-capability-grants \
    --access-group-arn Comparison=EQUALS,Value={{arn:aws:coda::111122223333:access-group/exampleaccessgroup1}}
```

To list the capability grants of a delegation, run the following command.

```bash
aws coda list-capability-grants \
    --delegation-arn Comparison=EQUALS,Value={{arn:aws:coda::111122223333:delegation/exampledelegation1}}
```

To list the capability grants whose status is `ACTIVE`, run the following command.

```bash
aws coda list-capability-grants \
    --status Comparison=EQUALS,Value=ACTIVE
```

To list the capability grants for one customer account, see [List linked accounts](provider-linked-accounts.md#provider-linked-accounts-list).

------

## Set the resource policy
<a name="provider-access-groups-policy"></a>

To restrict which principals can use the capability grants in an access group, set a resource policy. An access group has one resource policy, so the policy that you set replaces the existing one. A policy change can take a short time to take effect.

The following rules apply to the policy:

Principals  
Only principals in your account can use the capability grants in an access group. A statement that allows a principal in another account has no effect. If the policy names an AWS Identity and Access Management (IAM) role or user that doesn't exist, the request to set the policy fails with `ValidationException`.

Identity-based permissions  
If a statement allows a specific IAM role or user, that principal can call `coda-access:IssueGrantContext` without an identity-based policy that allows the action. If a statement allows your account, the principal's identity-based policy must also allow the action. In both cases, an explicit deny denies the call.

Resource  
The resource is the capability grant, not the access group. Specify `"Resource": "*"` or the ARNs of capability grants.

Condition keys  
You can use AWS global condition context keys, including `aws:PrincipalArn` and `aws:PrincipalTag/{{tag-key}}`. For the list of keys, see [AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html) in the *IAM User Guide*. You can also use the IAM CODA condition keys. For example, use `coda:LinkedAccountId` to limit access by customer account. For more information, see [Policy condition keys for IAM CODA](security_iam_service-with-iam.md#security_iam_service-with-iam-id-based-policies-conditionkeys). A condition on `aws:ResourceTag/{{tag-key}}` uses the tags of the capability grant, not the tags of the access group.

Size  
The policy can be up to 20,480 characters, including white space.

The following example policy allows principals in account `111122223333` that have the tag `team=billing`. The statement allows the account, so each principal's identity-based policy must also allow `coda-access:IssueGrantContext`.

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

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Access management**.

1. In the **Access groups** table, choose the name of the access group.

1. In the **Resource policy** section, choose **Edit**.

1. In the JSON editor, enter the policy.

1. Choose **Save resource policy**.

The **Resource policy** section shows the policy that you saved.

------
#### [ AWS CLI ]

1. Save the policy in a file named `policy.json`.

1. Run the following command.

   ```bash
   aws coda put-access-group-policy \
       --access-group-arn {{arn:aws:coda::111122223333:access-group/exampleaccessgroup1}} \
       --policy-document file://policy.json
   ```

   There is no output for this command.

1. (Optional) To view the policy, run the following command.

   ```bash
   aws coda get-access-group-policy \
       --access-group-arn {{arn:aws:coda::111122223333:access-group/exampleaccessgroup1}}
   ```

------

## Restore the default policy
<a name="provider-access-groups-restore-policy"></a>

To restore the default resource policy of an access group, set an empty string as the policy document. You can restore the default policy only with the AWS CLI or the API.

------
#### [ AWS CLI ]

Run the following command.

```bash
aws coda put-access-group-policy \
    --access-group-arn {{arn:aws:coda::111122223333:access-group/exampleaccessgroup1}} \
    --policy-document ""
```

There is no output for this command.

------

## Associate a capability grant
<a name="provider-access-groups-associate"></a>

When a customer accepts a delegation request, IAM CODA associates the capability grants with the access group that the request specifies. When an account later joins the customer's organization in AWS Organizations or the targeted organizational units, IAM CODA associates that account's capability grants with the same access group. This applies even after you move the delegation's other capability grants to another access group, because you can't change the access group of a delegation.

To give the operators of another access group access to a capability grant, associate the capability grant with that access group. A capability grant can be associated with more than one access group. To give another access group access to everything in a delegation, associate each of the delegation's `ACTIVE` capability grants with that access group. When accounts join later, associate their capability grants with that access group too.

You can associate a capability grant only while its status is `ACTIVE`. For the statuses, see [Capability grant status reference](concepts-lifecycle.md#concepts-lifecycle-grant-statuses). To find the capability grants in this status, see [List access groups](#provider-access-groups-list).

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Access management**.

1. In the **Access groups** table, choose the name of the access group that you want to add the capability grant to.

1. In the **Capability grants** section, choose **Actions**, and then choose **Add capability grant**.

1. (Optional) To show only capability grants that you can associate, filter by **Status**.

1. In the **Available capability grants** table, select one or more capability grants.

1. Choose **Add grant(s)**.

The capability grants appear in the **Capability grants** table of the access group.

------
#### [ AWS CLI ]

Run the following command. To associate more capability grants, repeat the command for each one.

```bash
aws coda associate-capability-grant \
    --access-group-arn {{arn:aws:coda::111122223333:access-group/exampleaccessgroup1}} \
    --capability-grant-arn {{arn:aws:coda::111122223333:capability-grant/examplecapabilitygrant1}}
```

There is no output for this command.

------

## Disassociate a capability grant
<a name="provider-access-groups-disassociate"></a>

Disassociating a capability grant doesn't delete it. If you disassociate a capability grant from every access group, operators can't use it until you associate it with an access group again. To move a capability grant without losing access, associate it with the new access group, and then disassociate it from the old one.

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Access management**.

1. In the **Access groups** table, choose the name of the access group.

1. In the **Capability grants** table, select the capability grant.

1. Choose **Actions**, and then choose **Remove grant**.

1. In the **Remove capability grant** dialog box, choose **Remove**.

The capability grant no longer appears in the **Capability grants** table of the access group.

------
#### [ AWS CLI ]

Run the following command.

```bash
aws coda disassociate-capability-grant \
    --access-group-arn {{arn:aws:coda::111122223333:access-group/exampleaccessgroup1}} \
    --capability-grant-arn {{arn:aws:coda::111122223333:capability-grant/examplecapabilitygrant1}}
```

There is no output for this command.

------

## Rename or tag an access group
<a name="provider-access-groups-update"></a>

You can change the name of an access group, and add or remove its tags, at any time. Tags on an access group don't affect which operators can use its capability grants. To control which operators can use them, set the resource policy.

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Access management**.

1. In the **Access groups** table, choose the name of the access group.

1. Do one or both of the following:
   + To rename the access group, under **Access group details**, choose the edit icon next to the name, enter the new name, and then choose **Save**.
   + To change the tags, in the **Tags** section, choose **Edit**, add or remove tags, and then choose **Save**.

------
#### [ AWS CLI ]

To rename the access group, run the following command.

```bash
aws coda update-access-group \
    --access-group-arn {{arn:aws:coda::111122223333:access-group/exampleaccessgroup1}} \
    --name "{{EMEA support}}"
```

To add tags, or to change the value of an existing tag, run the following command.

```bash
aws coda tag-resource \
    --resource-arn {{arn:aws:coda::111122223333:access-group/exampleaccessgroup1}} \
    --tags {{team}}={{support}}
```

There is no output for this command.

To remove tags, run the following command.

```bash
aws coda untag-resource \
    --resource-arn {{arn:aws:coda::111122223333:access-group/exampleaccessgroup1}} \
    --tag-keys {{team}}
```

There is no output for this command.

------

## Delete an access group
<a name="provider-access-groups-delete"></a>

Deleting an access group is permanent. You can delete an access group only when both of the following are true:
+ No capability grants are associated with it. If any are, disassociate them first.
+ No delegation in `REQUESTED`, `ACCEPTED`, or `SUSPENDED` status specifies it as its access group. This applies even after you move the delegation's capability grants to another access group, because you can't change the access group of a delegation. Cancel or revoke the delegation, or wait until it ends.

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Access management**.

1. In the **Access groups** table, select the access group.

1. Choose **Delete**.

1. In the **Delete access group** dialog box, choose **Delete**.

The access group no longer appears in the **Access groups** table.

------
#### [ AWS CLI ]

Run the following command.

```bash
aws coda delete-access-group \
    --access-group-arn {{arn:aws:coda::111122223333:access-group/exampleaccessgroup1}}
```

There is no output for this command.

------