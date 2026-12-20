

# Troubleshooting IAM CODA identity and access

Use the following information to help you diagnose and fix common issues that you might encounter when working with IAM CODA and IAM.

**Topics**
+ [I am not authorized to perform an action in IAM CODA](#security_iam_troubleshoot-no-permissions)
+ [I get an access denied error when I call IssueGrantContext](#security_iam_troubleshoot-issue-grant-context)
+ [I want to allow people outside of my AWS account to access my IAM CODA resources](#security_iam_troubleshoot-cross-account-access)

## I am not authorized to perform an action in IAM CODA
<a name="security_iam_troubleshoot-no-permissions"></a>

If you receive an error that you're not authorized to perform an action, your policies must be updated to allow you to perform the action.

The following example error occurs when the `mateojackson` IAM user tries to use the console to view details about a fictional `{{my-example-widget}}` resource but doesn't have the fictional `coda:{{GetWidget}}` permissions.

```
User: arn:aws:iam::123456789012:user/mateojackson is not authorized to perform: coda:{{GetWidget}} on resource: {{my-example-widget}}
```

In this case, the policy for the `mateojackson` user must be updated to allow access to the `{{my-example-widget}}` resource by using the `coda:{{GetWidget}}` action.

If you need help, contact your AWS administrator. Your administrator is the person who provided you with your sign-in credentials.

## I get an access denied error when I call IssueGrantContext
<a name="security_iam_troubleshoot-issue-grant-context"></a>

`IssueGrantContext` fails with `AccessDeniedException` in each of the following cases, and the error doesn't say which case applies:
+ The resource policy of the access group doesn't allow your principal. If the resource policy allows your account instead of naming your principal, your identity-based policy must also allow `coda-access:IssueGrantContext`. An explicit deny in either policy also denies the request.
+ The capability grant isn't associated with the access group.
+ The capability grant isn't `ACTIVE`, or its type is `DELEGATION_ONLY`.
+ The delegation isn't `ACCEPTED`, or it has 15 minutes or less left before its end date.
+ The access group or the capability grant doesn't exist or isn't in your account.
+ A value that the session context mapping provides for your principal can't be used as a session context value.

If the session context mapping isn't defined, or doesn't resolve for your principal, the request fails with `ValidationException` instead. For more information, see [Getting a grant context fails](operator-troubleshooting.md#operator-troubleshooting-grant-context).

## I want to allow people outside of my AWS account to access my IAM CODA resources
<a name="security_iam_troubleshoot-cross-account-access"></a>

You can create a role that users in other accounts or people outside of your organization can use to access your resources. You can specify who is trusted to assume the role. Access group resource policies don't grant access to principals in other accounts.

To learn more, consult the following:
+ To learn how to provide access to your resources across AWS accounts that you own, see [Access for an IAM user in another AWS account that you own](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_common-scenarios_aws-accounts.html) in the *IAM User Guide*.
+ To learn how to provide access to your resources to third-party AWS accounts, see [Access to AWS accounts owned by third parties](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_common-scenarios_third-party.html) in the *IAM User Guide*.