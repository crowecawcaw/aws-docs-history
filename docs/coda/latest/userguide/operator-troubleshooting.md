

# Troubleshooting for service provider operators

Use the following information to diagnose and resolve issues that you might encounter as a service provider operator of AWS IAM Cross Organization Delegation and Access (IAM CODA).

## Getting a grant context fails
<a name="operator-troubleshooting-grant-context"></a>

What to check depends on how your request for a grant context fails:

The request fails with `ValidationException`  
The session context mapping must set `Operator` and `OperatorEntity`, and both must resolve to a value for the principal that calls `IssueGrantContext`. Make sure that the mapping is defined, and that the calling principal has every principal tag or other value that the mapping references for `Operator` and `OperatorEntity`. For more information, see [Managing the session context mapping](provider-session-context-mapping.md).

The request fails with `AccessDeniedException`  
A condition for access isn't met, or a value that the session context mapping provides for your principal can't be used as a session context value. A request that specifies an access group or a capability grant that doesn't exist in your account fails with the same error. IAM CODA doesn't say which.  
Check the Amazon Resource Names (ARNs) in your request. Then check each condition for access, except the session context mapping, which fails with `ValidationException`. Also check that each mapped value for your principal meets the requirements for value expressions. For more information, see [Conditions for access](concepts-access-works.md#concepts-access-works-conditions) and [Value expressions](provider-session-context-mapping.md#provider-session-context-mapping-values).

You might not have permission to view the session context mapping, the resource policy of an access group, or a delegation. If you don't, ask your service provider administrator to check them.

## Assuming the role fails, or the session's permissions differ from the capability
<a name="operator-troubleshooting-assume-role"></a>

If you get a grant context for a capability grant whose status is `ACTIVE`, but the request to assume the role fails, first make sure that you have permission for `sts:AssumeRole` and `sts:SetContext` on the role. Also make sure that the same principal that requested the grant context uses it before it expires. If the request fails with `InvalidContextAssertion`, the grant context expired or its values were changed. Get a new grant context, and try again.

If your session has fewer permissions than the capability's policies allow, the permissions boundary of the role or an AWS Organizations policy in the customer's organization might limit them. For more information about the permissions boundary, see [AWS managed policy: AWSCODAPermissionsBoundary](security-iam-awsmanpol.md#security-iam-awsmanpol-AWSCODAPermissionsBoundary).

Otherwise, the customer might have changed or deleted the role. Contact the customer. For what the customer can do, see [A role that IAM CODA deployed was changed or deleted](customer-troubleshooting.md#customer-troubleshooting-role-changed).

## Getting a sign-in URL fails
<a name="operator-troubleshooting-console-url"></a>

You generate the sign-in URL with the `console_url.py` script. For instructions, see [Get console access to a customer account](operator-console-access.md).

If the script prints `Federation request failed`, make sure that the temporary credentials in the environment variables haven't expired. If you used `--duration`, run the script again without it. The request fails with `--duration` if you used an AWS Identity and Access Management (IAM) role, and not an IAM user, to assume the customer's role.

If the sign-in URL doesn't work when you open it, more than 15 minutes might have passed since the script printed it. Run the script again to get a new URL.