

# Troubleshooting for customers

Use the following information to diagnose and resolve issues that you might encounter as a customer of AWS IAM Cross Organization Delegation and Access (IAM CODA).

Several of the following entries refer to the delegation's stack. The stack is in the delegation's target account, in the US East (N. Virginia) Region (us-east-1). To identify it, see [What IAM CODA creates when you accept](customer-role-deployment.md#customer-role-deployment-resources).

## Accepting a delegation request fails
<a name="customer-troubleshooting-accept-fails"></a>

If your request to accept a delegation request fails, the delegation's status doesn't change. While the status is `REQUESTED`, you can accept the request again after you correct the cause. Unless noted otherwise, the request fails with `ValidationException`, and the message describes the cause. The request can fail for the following reasons:

Your IAM principal is missing permissions  
The message names what couldn't be done, such as viewing the organization, activating trusted access for StackSets, creating the stack, or creating the service-linked role. If you don't have permission for `coda:AcceptDelegation`, the request fails with `AccessDeniedException`. Add the permissions in [Permissions for accepting a delegation request](customer-prerequisites.md#customer-prerequisites-accept-permissions), and then accept the request again.

You aren't using the organization's management account  
A delegation request that targets an organization in AWS Organizations or its organizational units must be accepted in the organization's management account. A delegated administrator account can't accept it. You can accept a request only in the account that it was sent to, so you can't accept this request in the management account. Reject it, and then ask the service provider to create a new delegation request with the ID of the management account.

Trusted access for StackSets can't be activated  
For a delegation request that targets an organization or organizational units, IAM CODA activates trusted access for AWS CloudFormation StackSets if it isn't already active. Make sure that your organization has all features enabled and that you have permission to activate trusted access, or ask an administrator of the management account to activate it. For more information, see [Activate trusted access for StackSets with AWS Organizations](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacksets-orgs-activate-trusted-access.html) in the *AWS CloudFormation User Guide*.

A targeted organizational unit isn't in your organization  
Reject the request, and then ask the service provider to create a new delegation request with the correct organizational unit IDs.

A service control policy (SCP) prevents you from creating the stack  
If the delegation request targets a single account that is a member of an organization, and an SCP that applies to the account doesn't allow `cloudformation:CreateStack` in the US East (N. Virginia) Region, the request fails. Ask an administrator of the organization to change the SCP, and then accept the request again.

A stack from an earlier attempt to accept the request still exists  
An earlier attempt to accept the request can leave a stack in the target account. The request fails if that stack failed, is being deleted, or uses different role names. The message names the stack. Delete the stack, and then accept the request again. If the stack uses different role names, the request fails with `ConflictException`, and you can instead accept the request with the same role names as before. Don't delete the stack if the delegation's status is `ACCEPTED` or `SUSPENDED`.

Two capabilities have the same role name  
Each capability that provisions a role needs a different role name. Names that differ only in case are the same name. The message names the role name and the capabilities. Enter a different role name for one of the capabilities, and accept the request again.

The capabilities can't be deployed  
The message tells you to contact the service provider. You can't correct this cause. Reject the request, and then contact the service provider.

The service provider has reached its quota for active delegations  
The request fails with `ServiceQuotaExceededException`. You can't correct this cause. Contact the service provider, and accept the request again after the service provider resolves it. For what the service provider can do, see [A customer can't accept a delegation request because your account is at a quota](provider-troubleshooting.md#provider-troubleshooting-accept-quota).

The delegation request is no longer `REQUESTED`  
If the request expired, or the service provider canceled it, the request to accept fails with `ConflictException`, and the message states the delegation's status. Ask the service provider to create a new delegation request.

## Capability grants are `FAILED` after you accept a delegation request
<a name="customer-troubleshooting-grants-failed"></a>

After you accept a delegation request, IAM CODA uses an AWS CloudFormation stack and, for an organization or organizational units, StackSets to deploy an AWS Identity and Access Management (IAM) role for each capability that provisions one. If a role can't be created in an account, the capability grants for that account have the status `FAILED`. To view the status of the capability grants, see [List delegations](customer-delegation-request.md#customer-delegation-request-list). To find the cause, view the events of the delegation's stack in the target account. For a member account, view the status reason of the account's stack in the StackSet.

IAM CODA doesn't retry a failed deployment. After you correct the cause, retry the deployment in CloudFormation without changing the template:
+ For the stack in the target account, choose to retry the failed stack operation. Don't choose to roll back. Rolling back deletes the stack, and the capability grants of the delegation end.
+ For a member account, edit the StackSet details, and keep the current template, the same organizational units, and the same options.

To retry, you need permission for `cloudformation:UpdateStack` and, for member accounts, `cloudformation:UpdateStackSet`. You also need the CloudFormation and IAM actions in [Permissions for accepting a delegation request](customer-prerequisites.md#customer-prerequisites-accept-permissions), without the condition on `aws:CalledVia`. You make a retry request to CloudFormation directly, not through IAM CODA, so a statement that has the condition doesn't allow it. After the roles are deployed, the status of the capability grants changes to `ACTIVE`. This can take some time. For more information, see [Choose how to handle failures when provisioning resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stack-failure-options.html) and [Troubleshooting CloudFormation StackSets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacksets-troubleshooting.html) in the *AWS CloudFormation User Guide*.

Role deployment can fail for the following reasons:

A role with the same name already exists in the account  
If you no longer need the existing role, delete it. If it belongs to a delegation that has ended, remove that delegation's resources as described in [Remove the resources for a delegation that has ended](customer-remove-resources.md). Then retry the deployment.  
You can't change the role name of a delegation that you accepted. To use a different role name, revoke the delegation, remove its resources, and then ask the service provider to create a new delegation request. When you accept the new request, enter a role name that isn't in use. If you don't remove the resources, the names of the roles that the revoked delegation deployed are still in use when you accept the new request.

Your IAM principal was missing permissions to create the roles or the StackSet  
The request to accept succeeds, because CloudFormation creates these resources afterward with your permissions. If the StackSet can't be created, the member accounts have no capability grants at all. Make sure that you have the permissions that a retry needs, which this section describes before this list, and then retry the deployment.

A service control policy (SCP) prevents CloudFormation from creating the roles in an account  
SCPs apply to the member accounts of an organization and don't apply to the management account. A single account that a delegation targets is affected only if it is a member account. Review the SCPs that apply to the account, including SCPs that are attached to its parent organizational units and to the root. Make sure that they allow CloudFormation to create stacks and to create, tag, and attach policies to IAM roles, with actions such as `cloudformation:CreateStack`, `iam:CreateRole`, `iam:TagRole`, `iam:AttachRolePolicy`, and `iam:PutRolePolicy`.  
IAM CODA deploys in the US East (N. Virginia) Region. If an SCP limits the AWS Regions that the account can use, make sure that it allows these actions in that Region. Then retry the deployment.

A CloudFormation quota is exceeded  
Each delegation that targets an organization or organizational units uses one StackSet in the management account, with one stack for each member account. If the management account has reached its quota for StackSets, or the StackSet would exceed the quota for stacks in a StackSet, the roles aren't deployed. If the StackSet can't be created, the member accounts have no capability grants at all. Remove the resources of delegations that have ended, as described in [Remove the resources for a delegation that has ended](customer-remove-resources.md), or request a quota increase. For the quotas, see [Understand CloudFormation quotas](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-limits.html) in the *AWS CloudFormation User Guide*.

Don't delete the stack of a delegation whose status is `ACCEPTED` or `SUSPENDED`. If you can't correct the deployment, revoke the delegation, remove its resources, and then ask the service provider to create a new delegation request.

## A role that IAM CODA deployed was changed or deleted
<a name="customer-troubleshooting-role-changed"></a>

If a role that IAM CODA deployed for a delegation is deleted, the service provider can't assume it. The same is true if the role's trust policy is changed so that it no longer allows the service provider. The status of the capability grant can still be `ACTIVE`. If the role's policies are changed, the service provider's sessions have different permissions than the capability. IAM CODA doesn't detect or correct these changes.

To find out whether a role was changed or deleted, use CloudFormation drift detection. Drift detection compares only the properties that the stack sets, so it can miss a policy that was added to a role. For a delegation that targets a single account, and for the management account of a delegation that targets an organization, detect drift on the delegation's stack. For the member accounts of a delegation that targets an organization or organizational units, detect drift on the StackSet in the delegation's stack. For more information, see [Detect unmanaged configuration changes to stacks and resources with drift detection](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-drift.html) and [Performing drift detection on CloudFormation StackSets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacksets-drift.html) in the *AWS CloudFormation User Guide*.

If a role was changed, reverse the change so that the role matches the stack again. The drift details show the expected and current values. The delegation also shows the role name and the policies that you accepted for each capability.

If the role can't be restored, revoke the delegation, remove its resources, and then ask the service provider to create a new delegation request. If you don't remove the resources, the role names can still be in use when you accept the new request. For more information, see [Revoke a delegation as a customer](customer-revoke.md) and [Remove the resources for a delegation that has ended](customer-remove-resources.md).

## The stack can't be deleted after a delegation ends
<a name="customer-troubleshooting-stack-delete"></a>

If you can't delete the delegation's stack because the StackSet in it still has stacks in member accounts, delete those stacks from the StackSet, and then delete the delegation's stack again. The StackSet is listed on the **Resources** tab of the delegation's stack. When you delete the stacks from the StackSet, specify the organizational units that the delegation targets, or the root for a delegation that targets the organization. Trusted access for StackSets must be active.

If a stack in a member account can't be deleted, for example because the account is suspended, choose to retain stacks so that CloudFormation removes the stack from the StackSet without deleting it. For more information, see [Delete stacks from CloudFormation StackSets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stackinstances-delete.html) in the *AWS CloudFormation User Guide*. To remove the resources for a delegation, see [Remove the resources for a delegation that has ended](customer-remove-resources.md).