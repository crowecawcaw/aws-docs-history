

# Troubleshooting auto deployment

If a tenant or a deployment fails, the **Reason** field on the details page shows the cause. The API and the AWS CLI return the cause in the error message or in the status reason. Use the following information to correct common issues. If a service control policy (SCP), a resource control policy (RCP), or a CloudFormation hook blocks auto deployment, see [Organization controls that block auto deployment](securityhub-v2-extended-plan-deployment-org-controls.md).

**Topics**
+ [Retrying a failed deployment](#securityhub-v2-extended-plan-deployment-setup-start)
+ [Provider provisioning](#securityhub-v2-extended-plan-deployment-tshoot-provisioning)
+ [Tenant and key](#securityhub-v2-extended-plan-deployment-tshoot-tenant)
+ [Deployment](#securityhub-v2-extended-plan-deployment-tshoot-deployment)
+ [After a deployment](#securityhub-v2-extended-plan-deployment-org-controls-after-deployment)
+ [Organization controls](securityhub-v2-extended-plan-deployment-org-controls.md)

## Retrying a failed deployment
<a name="securityhub-v2-extended-plan-deployment-setup-start"></a>

If the deployment status is **Deployment failed**, find the cause in the **Reason** field and correct it. For common causes, see the following sections. Then retry the deployment.

**To retry a failed deployment**

1. Open the configuration details page. For instructions, see [Viewing the status of a tenant and its deployments](securityhub-v2-extended-plan-deployment-monitor.md#securityhub-v2-extended-plan-deployment-setup-status).

1. In the **Capabilities** section, choose **Retry deployment**.

1. To get the latest status, refresh the details page.

## Provider provisioning issues
<a name="securityhub-v2-extended-plan-deployment-tshoot-provisioning"></a>

The following entries describe issues that occur when the provider provisions your tenant or capability.

**Provider provisioning hasn't completed**  
This issue occurs when you start a deployment before the provider completes the provisioning. The message is similar to the following:  

```
Provider provisioning has not completed for this configuration. Current status: {{status}}
```
To correct this issue, wait until the deployment status is **Ready to deploy**. If `AutoDeploymentMode` is `ENABLED`, Security Hub then starts the deployment.

**The provider didn't complete the provisioning**  
The tenant status changes to **Tenant setup failed**, or the deployment status changes to **Capability setup failed**, when the provider doesn't respond in time. The **Reason** field shows one of the following messages:  
+ "The provider did not acknowledge the provisioning request." – The provider didn't acknowledge the request within 10 minutes.
+ "The provider stopped reporting provisioning progress." – The provider didn't report progress for 120 minutes.
+ "The provider did not finish provisioning within the allowed time." – The provider didn't finish within 3 days.
To correct this issue, follow these steps:  

1. To provision the tenant again, change the tenant encryption key. For instructions, see [Changing the encryption key or tags of a tenant](securityhub-v2-extended-plan-deployment-update.md#securityhub-v2-extended-plan-deployment-setup-edit-tenant).

1. To provision the capability again, change the target OUs or a deployment parameter. For instructions, see [Updating a deployment](securityhub-v2-extended-plan-deployment-update.md#securityhub-v2-extended-plan-deployment-setup-update).

1. If the issue occurs again, contact the provider.

**The provider reported that the setup failed**  
This issue occurs when the provider reports that the provisioning failed. The tenant status changes to **Tenant setup failed**, or the deployment status changes to **Capability setup failed**. The **Reason** field shows the message from the provider. The following are common causes:  
+ The provider can't assume `AWSSecurityHubProviderTenantAccess-{{provider-id}}`, because the role name or the trust policy is incorrect. For more information, see [Tenant access role](securityhub-v2-extended-plan-deployment-prereqs-native.md#securityhub-v2-extended-plan-deployment-prereqs-tenant-role).
+ The key policy doesn't have the `AllowProviderTenantDataDecryptionThroughSecurityHub` statement, or the tenant access role doesn't have the `DecryptProviderTenantData` statement. For more information, see [Key policy](securityhub-v2-extended-plan-deployment-key-policy.md#securityhub-v2-extended-plan-deployment-key-policy-policy) and [Tenant access role](securityhub-v2-extended-plan-deployment-prereqs-native.md#securityhub-v2-extended-plan-deployment-prereqs-tenant-role).
+ An identity-perimeter RCP in the delegated administrator account blocks the provider. For more information, see [Identity-perimeter RCP in the delegated administrator account](securityhub-v2-extended-plan-deployment-org-controls.md#securityhub-v2-extended-plan-deployment-org-controls-da-identity-perimeter).
+ A network-perimeter SCP in the delegated administrator account blocks the provider. For more information, see [Network-perimeter SCP in the delegated administrator account](securityhub-v2-extended-plan-deployment-org-controls.md#securityhub-v2-extended-plan-deployment-org-controls-da-network-perimeter).
After you correct the cause, the provider must provision your tenant again, or provision the capability again for a deployment.  
To provision the tenant again, change the tenant encryption key. To provision the capability again, change the target OUs or a deployment parameter of the deployment. For more information, see [Changing the encryption key or tags of a tenant](securityhub-v2-extended-plan-deployment-update.md#securityhub-v2-extended-plan-deployment-setup-edit-tenant) and [Updating a deployment](securityhub-v2-extended-plan-deployment-update.md#securityhub-v2-extended-plan-deployment-setup-update).

## Tenant and encryption key issues
<a name="securityhub-v2-extended-plan-deployment-tshoot-tenant"></a>

The following entries describe issues with the tenant or its encryption key.

**The console can't use the AWS KMS key**  
This issue occurs in the console with the following message:  

```
This AWS KMS key can't be used. Enter an enabled key in account {{account-id}}, or clear 'Customize encryption settings' to use the AWS owned key.
```
This message occurs in the following cases:  
+ The key isn't enabled.
+ The key doesn't meet the requirements.
+ The key isn't in your account.
+ The value isn't a key ARN.
+ The key policy doesn't let the IAM principal that configures auto deployment call `kms:DescribeKey` directly.
To correct this issue, enter the ARN of an enabled key in your account. Review the key policy for the `AllowKeyDescribeForConsole` statement. For more information, see [Key policy](securityhub-v2-extended-plan-deployment-key-policy.md#securityhub-v2-extended-plan-deployment-key-policy-policy).

**The tenant encryption key isn't usable**  
This issue occurs if you disable the tenant customer managed key, schedule its deletion, or delete it. The `GetProviderTenant` and `UpdateProviderTenant` operations return a `ConflictException` error.  
To correct this issue, follow these steps:  

1. If the key is disabled, enable it again. If the key is scheduled for deletion, cancel the deletion.

1. If AWS KMS deleted the key, you can't restore it, and the provider can't read the tenant data. Delete the deployments of the tenant, delete the tenant, and then configure the product again. For instructions, see [Deleting a deployment](securityhub-v2-extended-plan-deployment-delete.md#securityhub-v2-extended-plan-deployment-delete-deployment) and [Deleting a tenant](securityhub-v2-extended-plan-deployment-delete.md#securityhub-v2-extended-plan-deployment-delete-tenant).
For more information, see [Key availability](securityhub-v2-extended-plan-deployment-key-policy.md#securityhub-v2-extended-plan-deployment-key-policy-availability).

## Deployment issues
<a name="securityhub-v2-extended-plan-deployment-tshoot-deployment"></a>

The following entries describe issues that occur when Security Hub creates, starts, or runs a deployment.

**Security Hub created the tenant, but the deployment didn't start**  
This issue occurs in the console with the following message:  

```
Created your {{product}} tenant, but the deployment couldn't be started. Your tenant is listed on the Extended plan page.
```
Security Hub created the tenant, but didn't create the deployment. The following are common causes:  
+ The IAM principal that configures auto deployment doesn't have `iam:PassRole` permission on the deployment invoker role, or an SCP denies it. For more information, see [`iam:PassRole` SCP in the delegated administrator account](securityhub-v2-extended-plan-deployment-org-controls.md#securityhub-v2-extended-plan-deployment-org-controls-da-passrole).
+ The deployment invoker role isn't in the delegated administrator account.
+ The management account role ARN isn't in the management account.
+ Security Hub can't assume the deployment invoker role, or that role can't assume the management account role. For more information, see [Unable to assume role](#securityhub-v2-extended-plan-deployment-tshoot-assume-role).
To find the error, open the `CreateProviderDeployment` event in CloudTrail in the delegated administrator account.  
After you correct the cause, create the deployment again. With the API or the AWS CLI, create a deployment for the existing tenant (`CreateProviderDeployment` or `create-provider-deployment`). The console can't create a deployment for an existing tenant. In the console, delete the tenant, and then configure the product again. For more information, see [Deleting a tenant](securityhub-v2-extended-plan-deployment-delete.md#securityhub-v2-extended-plan-deployment-delete-tenant) and [Creating a tenant and a deployment](securityhub-v2-extended-plan-deployment-setup.md#securityhub-v2-extended-plan-deployment-setup-proc).

**The deployment stays at Ready to deploy**  
If `AutoDeploymentMode` is `ENABLED`, Security Hub starts the deployment when the status changes to **Ready to deploy**. If the start fails before the deployment begins, the status stays **Ready to deploy**, and the **Reason** field doesn't show the cause.  
To correct this issue, complete the following steps:  

1. Call the `StartProviderDeployment` operation. The error message shows the cause.

1. Correct the cause. Use the entry in this topic that matches the error message.

1. Call the `StartProviderDeployment` operation again.

**The message names the action to take**  
For the following messages, follow the recommended action in the table.  


<table>
<thead>
  <tr><th>Message</th><th>Action</th></tr>
</thead>
<tbody>
  <tr><td><code>Deployment did not start. Retry the deployment.</code></td><td>Retry the deployment. For instructions, see <a href="#securityhub-v2-extended-plan-deployment-setup-start">Retrying a failed deployment</a>.</td></tr>
  <tr><td><code>CloudFormation StackSets trusted access is not enabled for this organization</code></td><td>In the management account, enable trusted access for CloudFormation StackSets. For more information, see <a href="securityhub-v2-extended-plan-deployment-prereqs.md#securityhub-v2-extended-plan-deployment-org-controls-stacksets-access">Trusted access for AWS CloudFormation StackSets</a>. Then retry the deployment.</td></tr>
  <tr><td><code>Deployment did not complete in the expected time. Please check the CloudFormation stack status.</code></td><td>Review the stack status, the stack events, and the stack set operations in the account that has the deployment stack. Correct the cause, and then retry the deployment.</td></tr>
</tbody>
</table>


**Unable to assume role**  <a name="securityhub-v2-extended-plan-deployment-tshoot-assume-role"></a>
This issue occurs with the following message:  

```
Unable to assume role: {{role-arn}}. Verify the role exists and its trust policy is correctly configured.
```
Security Hub can't assume the deployment invoker role, or the deployment invoker role can't assume the management account role.  
To correct this issue, review the roles and their policies against [IAM roles for auto deployment](securityhub-v2-extended-plan-deployment-prereqs-native.md#securityhub-v2-extended-plan-deployment-prereqs-roles). Review the following:  
+ The deployment invoker role trust policy trusts `deployment.securityhub.amazonaws.com` for your delegated administrator account.
+ The deployment invoker role permissions policy allows `sts:AssumeRole` on the management account role.
+ The management account role trust policy specifies the deployment invoker role ARN.
+ No service control policy (SCP) or resource control policy (RCP) blocks the call. For more information, see [Organization controls that block auto deployment](securityhub-v2-extended-plan-deployment-org-controls.md).

**The management account role can't create or update the stack**  
This issue occurs with the following message:  

```
Deployment failed to start: Unable to complete {{action}} on stack {{stack-name}}. Ensure the deployment role is permitted to perform it (check its IAM policies, permissions boundary, and any service control policies).
```
CloudFormation denied the `cloudformation:CreateStack` or `cloudformation:UpdateStack` action. The message shows the denied action. The deployment status changes to **Deployment failed** immediately. The stack runs in the management account, where SCPs and RCPs don't apply. The following are common causes:  
+ The `cloudformation:TemplateUrl` conditions or the stack ARNs in the management account role have the wrong {{product-id}} or {{provider-id}}.
+ A permissions boundary on the management account role denies the action.
To correct this issue, follow these steps:  

1. Compare the management account role permissions policy with the policy in [Management account role](securityhub-v2-extended-plan-deployment-prereqs-native.md#securityhub-v2-extended-plan-deployment-prereqs-ma-role).

1. Review the role permissions boundary.

1. Retry the deployment. For instructions, see [Retrying a failed deployment](#securityhub-v2-extended-plan-deployment-setup-start).

**The stack is in status ROLLBACK\_COMPLETE**  <a name="securityhub-v2-extended-plan-deployment-setup-tshoot-rollback"></a>
This issue occurs with the following message:  

```
The CloudFormation stack for this deployment is in status ROLLBACK_COMPLETE and cannot be updated, because its creation failed and was rolled back. Review the stack events in CloudFormation to find the failure cause and resolve it. Then delete this deployment with DeleteProviderDeployment and create a new deployment.
```
The first creation of the stack failed, and CloudFormation can't update a stack in this status.  
To find the cause, open the CloudFormation console in the management account. Review the stack events in the **CloudFormation stack** field. An explicit deny in an SCP or a failed CloudFormation hook is a common cause. For more information, see [Organization controls that block auto deployment](securityhub-v2-extended-plan-deployment-org-controls.md).  
After you correct the cause, delete the deployment, and then create a new deployment. The console can't create a deployment for an existing tenant. In the console, also delete the tenant, and then configure the product again. For more information, see [Deleting a deployment](securityhub-v2-extended-plan-deployment-delete.md#securityhub-v2-extended-plan-deployment-delete-deployment), [Deleting a tenant](securityhub-v2-extended-plan-deployment-delete.md#securityhub-v2-extended-plan-deployment-delete-tenant), and [Creating a tenant and a deployment](securityhub-v2-extended-plan-deployment-setup.md#securityhub-v2-extended-plan-deployment-setup-proc).

**The deployment failed with a stack status message**  <a name="securityhub-v2-extended-plan-deployment-setup-tshoot-deploy-failed"></a>
This issue occurs with one of the following messages in the **Reason** field:  

```
Stack in unexpected status: {{status}}. Reason: {{reason}}
Unable to verify stack status in the expected time.
Stack not found
```
The deployment status changes to **Deployment failed** in the following cases:  
+ `Stack in unexpected status`: the deployment stack went to a status other than a complete or in-progress status, and the message shows the status and the CloudFormation reason, if any.
+ `Unable to verify stack status in the expected time`: Security Hub couldn't read the stack status, for example because it couldn't assume the deployment invoker role or the management account role.
+ `Stack not found`: the deployment stack doesn't exist.
The `Stack in unexpected status` and `Unable to verify stack status in the expected time` messages also occur when a deletion fails. For that case, see [Couldn't remove deployment](#securityhub-v2-extended-plan-deployment-setup-tshoot-delete-failed).  
To find the cause, in the management account, review the stack status, the stack events, and the stack set operations. If Security Hub couldn't read the stack, review the roles against [IAM roles for auto deployment](securityhub-v2-extended-plan-deployment-prereqs-native.md#securityhub-v2-extended-plan-deployment-prereqs-roles).  
If the stack status isn't `ROLLBACK_COMPLETE` and the message isn't `Stack not found`, correct the cause and retry the deployment. For instructions, see [Retrying a failed deployment](#securityhub-v2-extended-plan-deployment-setup-start).  
Otherwise, correct the cause, delete the deployment, and then create a new deployment. The console can't create a deployment for an existing tenant. In the console, also delete the tenant, and then configure the product again. For more information, see [Deleting a deployment](securityhub-v2-extended-plan-deployment-delete.md#securityhub-v2-extended-plan-deployment-delete-deployment), [Deleting a tenant](securityhub-v2-extended-plan-deployment-delete.md#securityhub-v2-extended-plan-deployment-delete-tenant), and [Creating a tenant and a deployment](securityhub-v2-extended-plan-deployment-setup.md#securityhub-v2-extended-plan-deployment-setup-proc).

**Stack instances failed or were cancelled**  
This issue occurs with a message similar to the following:  

```
{{operation}} SUCCEEDED, but {{count}} FAILED of {{total}} stack instances in StackSet {{stackset-name}}. View the stack instances on the detail page of the StackSet in the CloudFormation console. To debug a FAILED stack instance, log into its account, switch to its region, and check the events of the stack whose name starts with StackSet-{{stackset-name}}.
```
CloudFormation completed the stack in the management account, but some stack instances are `FAILED` or `CANCELLED`. The deployment status is **Deployment failed**. In the message, {{operation}} is `CREATE_STACK` or `UPDATE_STACK`. The message shows the number of `FAILED` stack instances, the number of `CANCELLED` stack instances, or both.  
To correct this issue, complete the following steps:  

1. In the management account, open the CloudFormation console.

1. On the stack set detail page, find the failed stack instances.

1. Use the table in [Organization controls that block auto deployment](securityhub-v2-extended-plan-deployment-org-controls.md) to find the control that blocked the account.

1. Correct the control that blocked the account.

1. Choose **Retry deployment**. For more information, see [Retrying a failed deployment](#securityhub-v2-extended-plan-deployment-setup-start).

**The stack no longer exists**  
This issue occurs with the following message:  

```
The CloudFormation stack for this deployment no longer exists. Delete this deployment and create a new one to deploy again.
```
Someone deleted the deployment stack outside Security Hub.  
To correct this issue, delete the deployment, and then create a new deployment. The console can't create a deployment for an existing tenant. In the console, also delete the tenant, and then configure the product again. For more information, see [Deleting a deployment](securityhub-v2-extended-plan-deployment-delete.md#securityhub-v2-extended-plan-deployment-delete-deployment), [Deleting a tenant](securityhub-v2-extended-plan-deployment-delete.md#securityhub-v2-extended-plan-deployment-delete-tenant), and [Creating a tenant and a deployment](securityhub-v2-extended-plan-deployment-setup.md#securityhub-v2-extended-plan-deployment-setup-proc).

**Couldn't remove deployment**  <a name="securityhub-v2-extended-plan-deployment-setup-tshoot-delete-failed"></a>
This issue occurs with one of the following messages:  

```
Deployment deletion did not complete in the expected time. Please retry the delete operation.
Stack in unexpected status: {{status}}. Reason: {{reason}}
Unable to verify stack status in the expected time.
```
The deployment status changes to **Couldn't remove deployment** in the following cases:  
+ The deletion doesn't complete in the expected time.
+ Security Hub can't read the stack status in the expected time.
+ The stack goes to a status other than `DELETE_IN_PROGRESS` or `DELETE_COMPLETE`.
The `Stack in unexpected status` and `Unable to verify stack status in the expected time` messages also occur for a failed deployment. For more information, see [The deployment failed with a stack status message](#securityhub-v2-extended-plan-deployment-setup-tshoot-deploy-failed).  
To correct this issue, complete the following steps:  

1. In the management account, review the stack events and the stack set operations.

1. Correct the cause.

1. Delete the deployment again. For instructions, see [Deleting a deployment](securityhub-v2-extended-plan-deployment-delete.md#securityhub-v2-extended-plan-deployment-delete-deployment).

## Issues after a deployment
<a name="securityhub-v2-extended-plan-deployment-org-controls-after-deployment"></a>

The following entries describe issues that can occur after the deployment status is **Deployed and active**.

**An SCP blocks roles that a deployment creates in member accounts**  <a name="securityhub-v2-extended-plan-deployment-org-controls-member-tag-network-perimeter"></a>
This issue occurs if a network-perimeter SCP on a member account exempts principals by tag. A network-perimeter SCP denies calls from outside your approved IP ranges and VPCs. For more information, see [Establish permissions guardrails using data perimeters](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html) in the *IAM User Guide*. The roles that a deployment creates don't have the exception tag.  
You have this SCP if it has a `Deny` statement with a condition on `aws:SourceIp`, `aws:SourceVpc`, or `aws:SourceVpce`. The statement also exempts principals with an `aws:PrincipalTag/{{exception-tag-key}}` condition. For example:  

```json
{
  "Sid": "{{your-statement-id}}",
  "Effect": "Deny",
  "NotAction": [ ... ],
  "Resource": "*",
  "Condition": {
    "BoolIfExists": {"aws:ViaAWSService": "false"},
    "NotIpAddressIfExists": {"aws:SourceIp": ["{{your-ip-ranges}}"]},
    "StringNotEquals": {"aws:SourceVpc": "{{your-central-vpc-ids}}"},
    "StringNotEqualsIfExists": {
      "aws:PrincipalTag/{{exception-tag-key}}": "{{exception-tag-value}}",
      ...,
      "aws:SourceVpc": ["{{your-account-vpc-ids}}"]
    },
    "ArnNotLikeIfExists": {"aws:PrincipalArn": ["{{existing-exempt-role-arns}}"]}
  }
}
```
To correct this issue, complete the following steps:  

1. Find the exception tag in the `aws:PrincipalTag/{{exception-tag-key}}` condition of the statement.

1. If another statement protects the exception tag, ask an administrator who can add the tag to do the next step.

1. In each member account, tag each IAM role that the deployment created.

   ```bash
   aws iam tag-role --role-name {{role-name}} --tags Key={{exception-tag-key}},Value={{exception-tag-value}}
   ```
Each new deployment creates roles with new names. Tag the new roles after each new deployment.  
**Security considerations**  
The tag exemption lets the tagged roles make calls from all IP addresses.