

# How IAM CODA deploys roles in your accounts

When you accept a delegation request, AWS IAM Cross Organization Delegation and Access (IAM CODA) uses AWS CloudFormation to deploy an AWS Identity and Access Management (IAM) role, for each capability that provisions one, into the accounts that the delegation covers.

For the permissions that you need to accept a delegation request, see [Prerequisites for customers](customer-prerequisites.md). To remove the deployed resources after a delegation ends, see [Remove the resources for a delegation that has ended](customer-remove-resources.md).

## What IAM CODA creates when you accept
<a name="customer-role-deployment-resources"></a>

For every delegation request that you accept, IAM CODA creates the following in the target account:
+ **A CloudFormation stack** – IAM CODA creates one stack for each delegation, even when no capability in the package provisions a role. For a delegation that targets an organization in AWS Organizations or its organizational units, the stack also creates a StackSet, with a stack in each member account that the delegation covers.
+ **The IAM CODA service-linked role** – IAM CODA creates this role if the account doesn't have it, and uses it to check the status of the deployment. For more information, see [Using service-linked roles for IAM CODA](using-service-linked-roles.md).

For a delegation that targets an organization or organizational units, the target account is the organization's management account. Where IAM CODA creates the IAM roles depends on the target of the delegation:
+ **Single account** – The stack creates the roles in that account.
+ **Organization** – The stack creates the roles in the management account, and StackSets create the roles in the member accounts.
+ **Organizational units** – StackSets create the roles in the accounts in those organizational units and in the organizational units nested under them. The management account gets no roles, even if it is in one of those organizational units.

IAM CODA creates the stack in the US East (N. Virginia) Region (us-east-1). You can use tags to find the resources for a delegation. IAM CODA adds the following tags to the resources that it creates:
+ `coda:DelegationArn` – The delegation's Amazon Resource Name (ARN). IAM CODA adds this tag to the stack, the StackSet, and the roles.
+ `coda:ServiceProviderAccountId` – The ID of the service provider's account. IAM CODA adds this tag to the stack, the StackSet, and the roles.
+ `coda:CapabilityArn` – The capability's ARN. IAM CODA adds this tag only to the roles.

The roles also have the role tags that the service provider specified in the delegation request. You can view the role tags before you accept the request. For more information, see [Accept or reject a delegation request](customer-delegation-request.md).

**Important**  
While the delegation's status is `ACCEPTED` or `SUSPENDED`, don't delete or change the stack, the StackSet, the roles, or the roles' policies, except to retry a failed deployment as described in [Capability grants are `FAILED` after you accept a delegation request](customer-troubleshooting.md#customer-troubleshooting-grants-failed). If you do, the service provider can lose access, and IAM CODA doesn't deploy them again. To end access, revoke the delegation as described in [Revoke a delegation as a customer](customer-revoke.md). If a role was changed or deleted, see [A role that IAM CODA deployed was changed or deleted](customer-troubleshooting.md#customer-troubleshooting-role-changed).

## Organizations and organizational units
<a name="customer-role-deployment-organizations"></a>

For a delegation that targets an organization in AWS Organizations or its organizational units, the stack in the management account uses StackSets to deploy the roles to the member accounts. For more information about StackSets, see [Managing stacks across accounts and Regions with StackSets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/what-is-cfnstacksets.html) in the *AWS CloudFormation User Guide*.

### Trusted access for StackSets
<a name="customer-role-deployment-trusted-access"></a>

Trusted access lets CloudFormation StackSets deploy the roles to the accounts in your organization. When you accept a delegation request that targets an organization or organizational units, IAM CODA activates trusted access for CloudFormation StackSets in Organizations if it isn't already active. To activate it, you need the permissions in [Permissions for accepting a delegation request](customer-prerequisites.md#customer-prerequisites-accept-permissions). If trusted access can't be activated, the request isn't accepted, and the delegation's status remains `REQUESTED`.

Keep trusted access active until you delete the delegation's stack. If you deactivate it, StackSets can no longer deploy the roles to accounts that join.

For more information about trusted access, see [Activate trusted access for StackSets with AWS Organizations](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacksets-orgs-activate-trusted-access.html) in the *AWS CloudFormation User Guide*.

### Accounts that join or leave
<a name="customer-role-deployment-membership"></a>

IAM CODA uses automatic deployment for StackSets to deploy roles to accounts that join a targeted organization or organizational unit, and to remove the roles from accounts that leave. You don't need to act. For what changes for the delegation, see [Changes in organization membership](concepts-lifecycle.md#concepts-lifecycle-membership). For more information about automatic deployment, see [Enable or disable automatic deployments for StackSets in AWS Organizations](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacksets-orgs-manage-auto-deployment.html) in the *AWS CloudFormation User Guide*.