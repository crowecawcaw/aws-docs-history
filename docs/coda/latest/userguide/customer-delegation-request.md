

# Accept or reject a delegation request

In AWS IAM Cross Organization Delegation and Access (IAM CODA), a service provider sends you a delegation request to ask for your approval of the capabilities in a package. You accept or reject the request in the delegation's target account. For the account and permissions that you need, see [Prerequisites for customers](customer-prerequisites.md).

You have 7 days to respond. If you don't respond in that time, the request expires, and you can no longer accept it. For more information, see [Delegation and capability grant lifecycle](concepts-lifecycle.md).

IAM CODA sends events when you receive a request and when you accept or reject it. For more information, see [Monitoring IAM CODA events in Amazon EventBridge](monitoring-events.md).

## Respond to the request
<a name="customer-delegation-request-respond"></a>

**Important**  
Before you accept a delegation request, review the request description and the underlying policies, and make sure that you understand the scope of access being granted. You are responsible for all actions taken by the delegated party under this delegation.

Before you respond, review the following:

Service provider and request  
Make sure that the request comes from a service provider that you expect, and confirm the service provider's account ID with them. IAM CODA doesn't verify that a request comes from a service provider that you work with. Then review the target and the end date. The request shows the ID of the package, not its name or description.

Capabilities and policies  
For each capability, review the description and the role's policies, and make sure that you understand the access that they grant.

Parameter values  
Review the parameter values together with the policies. An inline policy can show the variables `{{AccountId}}` and `{{params.{{name}}}}`. When IAM CODA provisions a role, it replaces `{{AccountId}}` with the ID of the account that the role is in, and each `{{params.{{name}}}}` variable with a value that the service provider specified in the request.

Role tags  
Review the role tags, if the service provider specified any. IAM CODA adds them to every role that it provisions for the delegation.

Role names  
Review the proposed role name of each capability that provisions a role. You can change a name when you accept, and you must enter one if the capability has none. A role name can be up to 64 characters. Each capability needs a different role name, or the request to accept fails. IAM CODA uses the same name in every account that the delegation covers.

**Important**  
Before you accept a delegation request, make sure that each role name isn't in use in any account that the delegation covers. IAM CODA doesn't check whether the names are in use when you accept. If a role with the same name already exists in an account, the role isn't created in that account, and the capability grants for that account have the status `FAILED`. To correct this, you remove the existing role, if you don't need it, and retry the deployment, or you revoke the delegation and get a new delegation request with a different role name. For more information, see [Capability grants are `FAILED` after you accept a delegation request](customer-troubleshooting.md#customer-troubleshooting-grants-failed).

Your response has the following effect:

If you accept  
IAM CODA creates a capability grant for each capability in each account that the delegation covers, except accounts that are suspended or closed. It also creates an AWS CloudFormation stack in the target account and provisions the AWS Identity and Access Management (IAM) role for each capability that has one. Each role uses the `AWSCODAPermissionsBoundary` AWS managed policy as its permissions boundary. For more information, see [How IAM CODA deploys roles in your accounts](customer-role-deployment.md) and [AWS managed policy: AWSCODAPermissionsBoundary](security-iam-awsmanpol.md#security-iam-awsmanpol-AWSCODAPermissionsBoundary).  
Capability grants appear after provisioning completes. If a role can't be created in an account, the capability grants for that account have the status `FAILED`. To resolve the failure, see [Capability grants are `FAILED` after you accept a delegation request](customer-troubleshooting.md#customer-troubleshooting-grants-failed). The service provider can use a capability grant when its status is `ACTIVE`.  
For an organization in AWS Organizations or its organizational units, IAM CODA also applies later changes in membership automatically. For more information, see [Changes in organization membership](concepts-lifecycle.md#concepts-lifecycle-membership).  
While the delegation's status is `ACCEPTED` or `SUSPENDED`, don't delete or change the stack, the StackSet, the roles, or the roles' policies, except to retry a failed deployment. To end access, revoke the delegation.

If you reject  
The delegation's status becomes `REJECTED`, and IAM CODA doesn't create capability grants or provision roles.

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a customer**. In the navigation pane, choose **Delegations**.

1. Under **Pending delegation requests**, find the request, and then choose **View**. Each request shows the service provider's account ID and the delegation's ID.

1. Under **Delegation details**, review the package ID, the target, and the end date.

1. In the **Capabilities** table, review the description of each capability. To review the role's policies, choose **View policies**.

1. In the **Role name** column, review the name of the IAM role for each capability that provisions one. To change a name, edit the value. If a capability that provisions a role has no role name, you must enter one. Make sure that each role name isn't in use in any account that the delegation covers.

1. Do one of the following:
   + To accept the request, select the checkbox to confirm that you reviewed the request and understand the scope of access, and then choose **Accept**.
   + To reject the request, choose **Reject**. In the **Reject delegation request** dialog box, choose **Reject delegation request**.

The status of the delegation changes to **Accepted** or **Rejected**.

------
#### [ AWS CLI ]

1. To review the request, run the following command. To find the Amazon Resource Name (ARN) of the delegation, see [List delegations](#customer-delegation-request-list).

   ```bash
   aws coda get-delegation \
       --delegation-arn {{arn:aws:coda::111122223333:delegation/exampledelegation1}}
   ```

   In the output, `Delegation` contains the package (`PackageArn`), the target, the end date (`ExpiresAt`), and the role tags (`RoleTags`). The account ID in the delegation's ARN is the service provider's account. If the service provider set a description for the request, it is in `Delegation.Description`. `Capabilities` contains, for each capability, its description, the name of the IAM role, the role's policies (`ManagedPolicyArns` and `PolicyDocument`), and the parameter values that the service provider specified (`Parameters`). `PolicyDocument` shows the inline policy with its variables, not with their values.

1. Do one of the following:
   + To accept the request, run the following command. By specifying `POLICY_AND_SCOPE_REVIEWED`, you confirm that you reviewed the request description and the underlying policies, that you understand the scope of access being granted, and that you are responsible for all actions taken by the delegated party under this delegation.

     ```bash
     aws coda accept-delegation \
         --delegation-arn {{arn:aws:coda::111122223333:delegation/exampledelegation1}} \
         --acknowledgments POLICY_AND_SCOPE_REVIEWED
     ```

     To set role names, add `--capability-parameters file://role-names.json`. This option is required if a capability that provisions a role (`GrantType` is `DELEGATION_AND_ACCESS`) has no `RoleName` in the `get-delegation` output. Otherwise, you can omit it. The file has an entry for each capability whose role name you set. Use the `CapabilityArn` values from the `get-delegation` output. Make sure that each role name isn't in use in any account that the delegation covers.

     ```json
     [
         {
             "CapabilityArn": "arn:aws:coda::111122223333:capability/examplecapability1",
             "RoleName": "ExampleCorpBillingReadOnly"
         }
     ]
     ```
   + To reject the request, run the following command.

     ```bash
     aws coda reject-delegation \
         --delegation-arn {{arn:aws:coda::111122223333:delegation/exampledelegation1}}
     ```

   If you accept the request, the command returns the delegation with a `Delegation.Status` of `ACCEPTED`. If you reject it, the status is `REJECTED`.

------

## List delegations
<a name="customer-delegation-request-list"></a>

You can list the delegation requests and delegations that target your account, and filter the list by status or by renewal status. For a delegation that you accepted, you can also view its capability grants.

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a customer**. In the navigation pane, choose **Delegations**.

1. View the requests and renewals that are waiting for your response under **Pending delegation requests**. View all delegations in the **Delegations** table.

1. (Optional) To view the capability grants of a delegation that you accepted, choose the ID of the delegation. The **Accounts** table lists the accounts that the delegation covers, with a status for each account.

------
#### [ AWS CLI ]

To list all of the delegation requests and delegations that target your account, run the following command.

```bash
aws coda list-delegations \
    --direction INCOMING
```

The output includes the ARN of each delegation (`DelegationArn`). The account ID in the ARN is the service provider's account. Use the ARN to respond to a request or a renewal, or to revoke a delegation.

To list the requests that you haven't responded to, run the following command.

```bash
aws coda list-delegations \
    --direction INCOMING \
    --status Comparison=EQUALS,Value=REQUESTED
```

To list the delegations that have a pending renewal, run the following command.

```bash
aws coda list-delegations \
    --direction INCOMING \
    --renewal-status Comparison=EQUALS,Value=PENDING_RENEWAL
```

To view one delegation, run the following command.

```bash
aws coda get-delegation \
    --delegation-arn {{arn:aws:coda::111122223333:delegation/exampledelegation1}}
```

To list the capability grants of a delegation that you accepted, run the following command. As a customer, you must specify both the delegation and one of its capabilities. Use a `CapabilityArn` value from the `get-delegation` output.

```bash
aws coda list-capability-grants \
    --delegation-arn Comparison=EQUALS,Value={{arn:aws:coda::111122223333:delegation/exampledelegation1}} \
    --capability-arn Comparison=EQUALS,Value={{arn:aws:coda::111122223333:capability/examplecapability1}}
```

The output includes the capability grants for all of the delegation's capabilities, with the status of each (`Status`). The last part of each `LinkedAccountArn` is the ID of the account that the capability grant is for.

------

## Troubleshooting deployment failures
<a name="customer-delegation-request-troubleshoot"></a>

If your request to accept fails, the delegation's status doesn't change. While the status is `REQUESTED`, you can try again after you correct the cause. For more information, see [Accepting a delegation request fails](customer-troubleshooting.md#customer-troubleshooting-accept-fails). If capability grants have the status `FAILED` after you accept, see [Capability grants are `FAILED` after you accept a delegation request](customer-troubleshooting.md#customer-troubleshooting-grants-failed).