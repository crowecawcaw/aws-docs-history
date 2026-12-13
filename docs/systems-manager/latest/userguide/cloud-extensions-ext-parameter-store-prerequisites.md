

# Prerequisites and required IAM permissions for the Parameter Store extension in AWS Systems Manager Cloud Extensions

Review the resources and IAM permissions that you need before you use the Parameter Store extension.

**Topics**
+ [Prerequisites](#cloud-extensions-ext-parameter-store-prerequisites-prerequisites)
+ [Required IAM permissions](#cloud-extensions-ext-parameter-store-prerequisites-required-iam-permissions)

## Prerequisites
<a name="cloud-extensions-ext-parameter-store-prerequisites-prerequisites"></a>

Before you use the Parameter Store extension, complete the following tasks:

1. Create any parameters that you need in Parameter Store.

1. Create an IAM execution role that has permissions to read the parameters. In the trust policy of the role, allow the role that the runtime runs as to assume the role. For the trust policy, see [IAM execution role](cloud-extensions-security.md#cloud-extensions-security-iam-execution-role).

1. For SecureString parameters, make sure that the role can use the AWS Key Management Service (AWS KMS) key that encrypts the parameters.

1. Approve the capability of the extension on the profile entry. For the steps, see [Approving capabilities](cloud-extensions-ext-parameter-store-add-to-profile.md#cloud-extensions-ext-parameter-store-add-to-profile-approving-capabilities).

## Required IAM permissions
<a name="cloud-extensions-ext-parameter-store-prerequisites-required-iam-permissions"></a>

The Parameter Store extension needs an execution role with the following IAM permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameter",
        "ssm:GetParameters"
      ],
      "Resource": "arn:aws:ssm:{{region}}:{{account-id}}:parameter/my-app/*"
    },
    {
      "Effect": "Allow",
      "Action": "kms:Decrypt",
      "Resource": "arn:aws:kms:{{region}}:{{account-id}}:key/{{key-id}}"
    }
  ]
}
```

This policy allows the parameters under `/my-app/`, which the examples on these pages read. Replace the path with the path of your own parameters.

The role needs `ssm:GetParameter` on each parameter that you read with GetParameter. The role also needs `ssm:GetParameters` on each parameter that you read with GetParameters. For a SecureString, the role also needs `kms:Decrypt` on the key. A cross-account read by ARN also needs the owning account to share the parameter. The extension reads parameters in the AWS Region where the runtime runs.

You need the KMS permission only to read SecureString values with `WithDecryption` set to `true`. Scope `Resource` to the parameters and AWS KMS keys that the extension reads. Use `"*"` only for testing.

These permissions apply to the role that the extension uses. That role is the execution role of the profile entry. If the entry has no execution role, the extension uses the execution role of the profile. If neither has an execution role, the extension uses the credentials of the runtime.

### Permissions for Secrets Manager references
<a name="cloud-extensions-ext-parameter-store-prerequisites-permissions-for-secrets-manager-references"></a>

To read a Secrets Manager secret through the `/aws/reference/secretsmanager/` path, the role needs the following additional permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameter",
        "ssm:GetParameters"
      ],
      "Resource": "arn:aws:ssm:{{region}}:{{account-id}}:parameter/aws/reference/secretsmanager/*"
    },
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:{{region}}:{{account-id}}:secret:{{secret-name}}-*"
    }
  ]
}
```

Without `secretsmanager:GetSecretValue` on the secret, Parameter Store returns `ValidationException` with the message `An error occurred while calling one AWS dependency service.` Set `WithDecryption` to `true` when you read a reference. Otherwise, Parameter Store returns `ValidationException` with the message `WithDecryption flag must be True for retrieving a Secret Manager secret.`