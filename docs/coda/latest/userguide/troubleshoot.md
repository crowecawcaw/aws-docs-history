

# Troubleshooting IAM CODA

To diagnose and resolve common issues when you work with AWS IAM Cross Organization Delegation and Access (IAM CODA), see the troubleshooting page that applies to you:
+ [Troubleshooting for service provider administrators](provider-troubleshooting.md)
  + [Creating a resource with tags fails](provider-troubleshooting.md#provider-troubleshooting-tagging)
  + [Capability grants are `FAILED` after the customer accepts a delegation request](provider-troubleshooting.md#provider-troubleshooting-grants-failed)
  + [A customer can't accept a delegation request because your account is at a quota](provider-troubleshooting.md#provider-troubleshooting-accept-quota)
  + [Creating a delegation request or proposing a renewal fails with `AccessDeniedException`](provider-troubleshooting.md#provider-troubleshooting-support-plan)
  + [Creating a delegation request fails with `ValidationException`](provider-troubleshooting.md#provider-troubleshooting-daily-limit)
+ [Troubleshooting for service provider operators](operator-troubleshooting.md)
  + [Getting a grant context fails](operator-troubleshooting.md#operator-troubleshooting-grant-context)
  + [Assuming the role fails, or the session's permissions differ from the capability](operator-troubleshooting.md#operator-troubleshooting-assume-role)
  + [Getting a sign-in URL fails](operator-troubleshooting.md#operator-troubleshooting-console-url)
+ [Troubleshooting for customers](customer-troubleshooting.md)
  + [Accepting a delegation request fails](customer-troubleshooting.md#customer-troubleshooting-accept-fails)
  + [Capability grants are `FAILED` after you accept a delegation request](customer-troubleshooting.md#customer-troubleshooting-grants-failed)
  + [A role that IAM CODA deployed was changed or deleted](customer-troubleshooting.md#customer-troubleshooting-role-changed)
  + [The stack can't be deleted after a delegation ends](customer-troubleshooting.md#customer-troubleshooting-stack-delete)
+ [Troubleshooting IAM CODA identity and access](security_iam_troubleshoot.md)
  + [I am not authorized to perform an action in IAM CODA](security_iam_troubleshoot.md#security_iam_troubleshoot-no-permissions)
  + [I get an access denied error when I call IssueGrantContext](security_iam_troubleshoot.md#security_iam_troubleshoot-issue-grant-context)
  + [I want to allow people outside of my AWS account to access my IAM CODA resources](security_iam_troubleshoot.md#security_iam_troubleshoot-cross-account-access)