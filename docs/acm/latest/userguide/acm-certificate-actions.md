

# Manage certificates across your organization

**Applies to:** All plans

With certificate actions for organizations, a capability of AWS Certificate Manager (ACM), an AWS Organizations management account or its registered delegated administrator can manage existing ACM certificates and AWS Private Certificate Authority (AWS Private CA) resources. These resources can be in the management account or in member accounts, across AWS Regions. You use [Certificate inventory for organizations](acm-inventory.md) to identify the ACM and AWS Private CA resources behind a certificate, select one of them, and call the matching member operation with its ARN. For what each operation does, see [Perform certificate actions across your organization](acm-certificate-actions-perform.md).

Certificate actions are a separate opt-in from certificate inventory for organizations. You can use the inventory without giving ACM permission to change certificates or certificate authorities in your accounts.

**Topics**
+ [Who can use certificate actions](#acm-certificate-actions-who)
+ [Target Region](#acm-certificate-actions-region)
+ [Supported actions](#acm-certificate-actions-supported)
+ [How ACM authorizes a member operation](#acm-certificate-actions-authz)
+ [CloudTrail records](#acm-certificate-actions-cloudtrail)
+ [Set up and manage certificate actions](acm-certificate-actions-setup.md)
+ [Perform certificate actions across your organization](acm-certificate-actions-perform.md)

## Who can use certificate actions
<a name="acm-certificate-actions-who"></a>

Your organization's management account or its delegated administrator can turn certificate actions on or off, and, while they're on, call member operations. Other member accounts can't. Certificate inventory must be on, or you turn it on in the same request. For more information, see [Prerequisites](acm-certificate-actions-setup.md#acm-certificate-actions-prereqs).

ACM determines your organization and the calling account from the request's credentials, so no request takes an organization ID. Each member operation names one target resource by its ARN, in the management account or in an active member account.

## Target Region
<a name="acm-certificate-actions-region"></a>

Send every certificate actions request to your organization's inventory home Region. This is the Region that you send requests to, not the Region of the resource that you act on. `GetInventoryConfiguration` returns it. For more information, see [Home Region](acm-inventory.md#acm-inventory-home-region).

A member operation can still name a resource in another Region. The ARN identifies the target account and Region, and ACM performs the action there.

## Supported actions
<a name="acm-certificate-actions-supported"></a>

Certificate actions work on existing resources. They don't request or issue certificates, create certificate authorities, or manage tags.

The following table lists the supported actions for each resource type.


| Resource | Supported actions | 
| --- | --- | 
| ACM certificate | Renew, revoke, or delete the certificate, or update its certificate options | 
| AWS Private CA certificate authority | Change its status or revocation configuration, schedule its deletion, or restore it during its recovery period | 
| Certificate issued by AWS Private CA | Revoke the certificate through the certificate authority that issued it | 

## How ACM authorizes a member operation
<a name="acm-certificate-actions-authz"></a>

Before ACM handles a member operation, IAM authorizes the caller to use the matching action with `Resource` set to `"*"`. ACM then verifies all of the following, and returns `AccessDeniedException`, with a message that names the condition, if one isn't met:
+ The caller is the management account or the registered delegated administrator.
+ The target belongs to the management account or an active member account.
+ Certificate actions are turned on, and the service-linked role in the target account is ready.
+ The target account is in your inventory's `AccountScope`, and the target's Region is in its `RegionalScope`. Member operations don't look up the resource in the inventory.
+ The target isn't in the calling account. For resources in your own account, call the regular ACM or AWS Private CA operation instead.

A target Region that isn't enabled for the target account returns `ValidationException`. A request sent to a Region other than your home Region returns `ResourceNotFoundException`.

After these checks, ACM uses the target account's service-linked role to call ACM or AWS Private CA on the ARN in the request. The caller's IAM policy and the target account's service-linked role make separate authorization decisions. Permission to call a member operation doesn't give the caller direct access to the target account or its IAM roles.

If ACM or AWS Private CA rejects the operation in the target account, the member operation returns the matching error: `ResourceNotFoundException` if the resource doesn't exist, `ConflictException` if its state doesn't allow the change, `ValidationException` if the request isn't valid, or `ThrottlingException` if the call is throttled. If the service-linked role exists but doesn't allow the action, the member operation returns `InternalServerException`. For the full list, see [Understand operation results](acm-certificate-actions-perform.md#acm-certificate-actions-results).

In IAM policies for member operations, you can use the following condition keys. All eight member operations support them.
+ `acm:MemberAccountId`: the account that owns the target resource.
+ `acm:MemberRegion`: the Region of the target resource.
+ `acm:MemberResourceArn`: the ARN of the target resource.

## CloudTrail records
<a name="acm-certificate-actions-cloudtrail"></a>

AWS CloudTrail (CloudTrail) records a successful member operation in both the calling account and the target account:
+ The calling account records the member operation under the caller's identity, with event source `acm.amazonaws.com`.
+ The target account records the AWS STS `AssumeRole` call that starts the service-linked role session, and then the ACM or AWS Private CA operation that the role performs. It also receives the member operation's event from the calling account.

For details, see [Certificate actions operations](acm-supported-actions-in-cloudtrail.md#ct-acm-certificate-actions).