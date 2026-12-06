

# AWS managed policies for Amazon VPC SSE connect

An AWS managed policy is a standalone policy that is created and administered by AWS. AWS managed policies are designed to provide permissions for many common use cases. For more information, see [AWS managed policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies) in the *IAM User Guide*.

## AWS managed policy: SSEConnectServiceRolePolicy
<a name="security-iam-awsmanpol-SSEConnectServiceRolePolicy"></a>

You can't attach SSEConnectServiceRolePolicy to your IAM entities. This policy is attached to the service-linked role named AWSServiceRoleForSSEConnect, which allows SSE connect to read your SSE provider integration secrets and their metadata in AWS Secrets Manager. For more information, see [Using service-linked roles for Amazon VPC SSE connect](sse-connect-service-linked-roles.md).

This policy grants the following permissions:
+ `secretsmanager:GetSecretValue` and `secretsmanager:DescribeSecret` – Read secrets in the same account whose names start with `sse-connect-` and contain `-key-`, and that have a `created_by` tag.
+ `secretsmanager:ListSecrets` – List secret metadata so that SSE connect can find the provider secret by name. This action doesn't return secret values.

To view the permissions for this policy, see [SSEConnectServiceRolePolicy](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/SSEConnectServiceRolePolicy.html) in the *AWS Managed Policy Reference*.

## SSE connect updates to AWS managed policies
<a name="sse-connect-security-iam-awsmanpol-updates"></a>

View details about updates to AWS managed policies for SSE connect since this service began tracking these changes. For automatic alerts about changes to this page, subscribe to the RSS feed on the SSE connect Document history page.


| Change | Description | Date | 
| --- | --- | --- | 
| [SSEConnectServiceRolePolicy](#security-iam-awsmanpol-SSEConnectServiceRolePolicy) - New policy | SSE connect added a new policy that allows it to read your SSE provider integration secrets and their metadata in AWS Secrets Manager. SSE connect started tracking changes for its AWS managed policies. | November 29, 2026 | 