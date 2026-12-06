

# SSEConnectServiceRolePolicy

**Description**: Provides SSEConnect read-only access to onboarded-partner integration secrets and their metadata in your account's AWS Secrets Manager, used to provision and operate your connection.

`SSEConnectServiceRolePolicy` is an [AWS managed policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies).

## Using this policy
<a name="SSEConnectServiceRolePolicy-how-to-use"></a>

This policy is attached to a service-linked role that allows the service to perform actions on your behalf. You cannot attach this policy to your users, groups, or roles.

## Policy details
<a name="SSEConnectServiceRolePolicy-details"></a>
+ **Type**: Service-linked role policy 
+ **Creation time**: November 29, 2026, 19:57 UTC 
+ **Edited time:** November 29, 2026, 19:57 UTC
+ **ARN**: `arn:aws:iam::aws:policy/aws-service-role/SSEConnectServiceRolePolicy`

## Policy version
<a name="SSEConnectServiceRolePolicy-version"></a>

**Policy version:** v1 (default)

The policy's default version is the version that defines the permissions for the policy. When a user or role with the policy makes a request to access an AWS resource, AWS checks the default version of the policy to determine whether to allow the request. 

## JSON policy document
<a name="SSEConnectServiceRolePolicy-json"></a>

```json
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Sid" : "ReadPartnerApiKeySecret",
      "Effect" : "Allow",
      "Action" : [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource" : "arn:aws:secretsmanager:*:*:secret:sse-connect-*-key-*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        },
        "Null" : {
          "aws:ResourceTag/created_by" : "false"
        }
      }
    },
    {
      "Sid" : "ListSecretsForNameResolution",
      "Effect" : "Allow",
      "Action" : "secretsmanager:ListSecrets",
      "Resource" : "*"
    }
  ]
}
```

## Learn more
<a name="SSEConnectServiceRolePolicy-learn-more"></a>
+ [Understand versioning for IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-versioning.html)
+ [Get started with AWS managed policies and move toward least-privilege permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#bp-use-aws-defined-policies)