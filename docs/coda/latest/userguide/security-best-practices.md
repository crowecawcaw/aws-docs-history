

# Security best practices for IAM CODA

AWS IAM Cross Organization Delegation and Access (IAM CODA) provides a number of security features to consider as you develop and implement your own security policies. The following best practices are general guidelines and don't represent a complete security solution. Because these best practices might not be appropriate or sufficient for your environment, treat them as helpful considerations rather than prescriptions.

## Preventative security best practices
<a name="security-best-practices-preventative"></a>

The following best practices can help you prevent security incidents when you use IAM CODA.

### Best practices for service providers
<a name="security-best-practices-provider"></a>

As a service provider, follow these practices:
+ Apply the principle of least privilege. Create a separate capability for each level of access, such as read-only access and administrative access, and give each capability only the permissions that it needs. For instructions, see [Create a capability](provider-capabilities.md#provider-capabilities-create).
+ Confirm the IDs of the target with your customer before you create a delegation request: the account ID for a single account, or the management account ID and any organizational unit IDs for an organization in AWS Organizations. IAM CODA doesn't verify that the target belongs to your customer, and the account that receives the request can see the request. For more information, see [Create the request](provider-delegation-request.md#provider-delegation-request-create).
+ Choose the shortest end date that the work needs when you create a delegation request. For more information, see [Create a delegation request](provider-delegation-request.md).
+ Map `Operator` to a value that is unique to each operator, such as `${aws:userid}`, so that customers can attribute each action to one operator. Control who can set the principal tags and the role session names that the mapping uses. For an operator who uses an AWS Identity and Access Management (IAM) role, `${aws:userid}` includes the role session name. For more information, see [Managing the session context mapping](provider-session-context-mapping.md).
+ Limit which operators can use each access group. The default resource policy of an access group allows every principal in your account whose identity-based policy allows `coda-access:IssueGrantContext`. To limit access to a team, set the resource policy. For more information, see [Set the resource policy](provider-access-groups.md#provider-access-groups-policy).
+ Limit each operator's permission to assume roles to the customer accounts that the operator works with. For more information, see [Prerequisites for operators](operator-prerequisites.md).
+ When an operator changes teams, update the access group's resource policy or the operator's principal tags so that the operator can no longer use the capability grants. Don't revoke the delegation for this purpose, because revoking is permanent and ends access for all operators.
+ Don't log or share a grant context. The principal that requested it can use it to assume the role until it expires. For more information, see [Get programmatic access to a customer account](operator-programmatic-access.md).
+ Don't share or log a console sign-in URL. Anyone who opens the URL signs in to the customer account with the operator's session. For more information, see [Get console access to a customer account](operator-console-access.md).
+ If you act in a customer's account at that customer's request, keep your customers isolated from each other. For more information, see [Cross-service confused deputy prevention](cross-service-confused-deputy-prevention.md).

### Best practices for customers
<a name="security-best-practices-customer"></a>

As a customer, follow these practices:
+ Give permission to accept delegation requests only to the principals that need it. A principal that accepts a request can deploy IAM roles into every account that the delegation covers. For the permissions, see [Permissions for accepting a delegation request](customer-prerequisites.md#customer-prerequisites-accept-permissions).
+ Accept delegation requests only from service providers that you know and expect. IAM CODA doesn't verify that a request comes from a service provider that you work with. Before you accept, confirm the service provider's account ID with the service provider, and review the request, including the policies of each role. For more information, see [Accept or reject a delegation request](customer-delegation-request.md).
+ While a delegation's status is `ACCEPTED` or `SUSPENDED`, don't delete or change the stack, the StackSet, the roles, or the roles' policies that IAM CODA creates, except to retry a failed deployment. The trust policy of each role allows a principal to assume the role only with a grant context that IAM CODA issued. To end access, revoke the delegation. For more information, see [How IAM CODA deploys roles in your accounts](customer-role-deployment.md).
+ After a delegation ends, delete the stack that IAM CODA created, which removes the roles. IAM CODA doesn't remove them. For more information, see [Remove the resources for a delegation that has ended](customer-remove-resources.md).

### Best practices for service providers and customers
<a name="security-best-practices-both"></a>

As a service provider or a customer, follow these practices:
+ Revoke a delegation when the agreement with the other party ends. Revoking stops new access. Access that was already authorized can continue for up to about 1 hour. For more information, see [Revoke a delegation as a service provider](provider-revoke.md) and [Revoke a delegation as a customer](customer-revoke.md).
+ Require multi-factor authentication (MFA) for users who have permission to call IAM CODA API operations. For more information, see [AWS Multi-factor authentication in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html) in the *IAM User Guide*.

## Detective security best practices
<a name="security-best-practices-detective"></a>

The following best practice can help you detect potential security incidents when you use IAM CODA.
+ Monitor delegation and capability grant events in Amazon EventBridge, and monitor AWS CloudTrail logs in your account. Some changes, such as a delegation that expires, appear only as events. For more information, see [Monitoring IAM CODA events in Amazon EventBridge](monitoring-events.md) and [Logging IAM CODA API calls using AWS CloudTrail](logging-using-cloudtrail.md).