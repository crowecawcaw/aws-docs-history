

# Cross-service confused deputy prevention

The confused deputy problem is a security issue where an entity that doesn't have permission to perform an action can coerce a more-privileged entity to perform the action. A service provider that works in the accounts of many customers can become a confused deputy if one customer can cause it to act in another customer's account. For more information, see [The confused deputy problem](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html) in the *IAM User Guide*.

AWS IAM Cross Organization Delegation and Access (IAM CODA) helps protect against the confused deputy problem in the trust policy of every role that it provisions. The trust policy allows `sts:AssumeRole` only when the request carries a context issued by IAM CODA. For a role provisioned from a service provider managed capability, the trust policy also requires that the principal assuming the role is the principal that called `IssueGrantContext`.

The grant context identifies the AWS Identity and Access Management (IAM) role to assume and contains the context to pass to AWS Security Token Service (AWS STS) `AssumeRole`. IAM CODA sets these values when it issues the grant context. The caller can't supply or change the values. In addition, `IssueGrantContext` requires a specific capability grant. No API operation returns a grant context for an account ID alone. For more information about how an operator gets access with a grant context, see [How access works](concepts-access-works.md).

If you're a customer, you don't need to add an external ID to the trust policies of the roles that IAM CODA provisions. You also don't need to add the `aws:SourceArn` or `aws:SourceAccount` condition key, because the trust policies already require a context that IAM CODA issues.

If you're a service provider and you act in a customer's account at that customer's request, follow these practices to maintain isolation between your customers:
+ Authenticate the requester, and identify the customer that the requester acts for, before you call the IAM CODA API or the IAM CODA Access API for the request.
+ When you onboard a customer, store the Amazon Resource Name (ARN) of the customer's delegation in your record for that customer. Don't let the requester supply or change it.
+ For each request, find the customer record of the authenticated requester, read the stored delegation ARN, and call `ListCapabilityGrants` to list the delegation's capability grants. Before you call `IssueGrantContext`, make sure that the requested account is in the returned capability grants.
+ Don't use an AWS account ID from the requester to find capability grants. Use it only to choose among the capability grants of the customer's stored delegation.
+ Don't present a list of delegations or access groups for the requester to choose from.
+ Don't rely on a stored list of capability grants. A capability grant can stop being usable at any time, for example when the customer revokes the delegation. List the capability grants each time.