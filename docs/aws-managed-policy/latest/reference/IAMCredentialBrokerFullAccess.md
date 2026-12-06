

# IAMCredentialBrokerFullAccess

**Description**: Provides full access to IAM Credential Broker

`IAMCredentialBrokerFullAccess` is an [AWS managed policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies).

## Using this policy
<a name="IAMCredentialBrokerFullAccess-how-to-use"></a>

You can attach `IAMCredentialBrokerFullAccess` to your users, groups, and roles.

## Policy details
<a name="IAMCredentialBrokerFullAccess-details"></a>
+ **Type**: AWS managed policy 
+ **Creation time**: November 30, 2026, 00:37 UTC 
+ **Edited time:** November 30, 2026, 00:37 UTC
+ **ARN**: `arn:aws:iam::aws:policy/IAMCredentialBrokerFullAccess`

## Policy version
<a name="IAMCredentialBrokerFullAccess-version"></a>

**Policy version:** v1 (default)

The policy's default version is the version that defines the permissions for the policy. When a user or role with the policy makes a request to access an AWS resource, AWS checks the default version of the policy to determine whether to allow the request. 

## JSON policy document
<a name="IAMCredentialBrokerFullAccess-json"></a>

```json
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Sid" : "CredentialBrokerAccess",
      "Effect" : "Allow",
      "Action" : [
        "credentialbroker:*"
      ],
      "Resource" : "*"
    },
    {
      "Sid" : "CredentialBrokerManagedSecretsAccess",
      "Effect" : "Allow",
      "Action" : [
        "secretsmanager:CreateSecret",
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret",
        "secretsmanager:PutSecretValue",
        "secretsmanager:DeleteSecret"
      ],
      "Resource" : "arn:aws:secretsmanager:*:*:secret:credentialbroker!*"
    },
    {
      "Sid" : "SecretsListAccess",
      "Effect" : "Allow",
      "Action" : "secretsmanager:ListSecrets",
      "Resource" : "*"
    },
    {
      "Sid" : "KMSListAccess",
      "Effect" : "Allow",
      "Action" : "kms:ListAliases",
      "Resource" : "*"
    },
    {
      "Sid" : "KMSDescribeKeyAccess",
      "Effect" : "Allow",
      "Action" : "kms:DescribeKey",
      "Resource" : "arn:aws:kms:*:*:key/*"
    },
    {
      "Sid" : "KMSBranchKeyAccess",
      "Effect" : "Allow",
      "Action" : [
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:GenerateDataKeyWithoutPlaintext",
        "kms:ReEncryptFrom",
        "kms:ReEncryptTo"
      ],
      "Resource" : "arn:aws:kms:*:*:key/*",
      "Condition" : {
        "ForAnyValue:StringEquals" : {
          "aws:CalledVia" : [
            "credentialbroker.amazonaws.com"
          ]
        },
        "StringLike" : {
          "kms:EncryptionContext:aws-crypto-ec:aws:credentialbroker:credentialproviderpool-arn" : "arn:aws:credentialbroker:*:*:credentialproviderpool/*"
        }
      }
    },
    {
      "Sid" : "KMSGrantsAccess",
      "Effect" : "Allow",
      "Action" : "kms:CreateGrant",
      "Resource" : "arn:aws:kms:*:*:key/*",
      "Condition" : {
        "ForAnyValue:StringEquals" : {
          "aws:CalledVia" : [
            "credentialbroker.amazonaws.com"
          ]
        },
        "ForAllValues:StringEquals" : {
          "kms:GrantOperations" : [
            "GenerateDataKeyWithoutPlaintext",
            "ReEncryptFrom",
            "ReEncryptTo"
          ]
        },
        "StringEquals" : {
          "kms:GrantConstraintType" : "EncryptionContextSubset"
        },
        "ArnLike" : {
          "kms:GrantConstraintSourceArn" : "arn:aws:credentialbroker:*:*:credentialproviderpool/*"
        }
      }
    },
    {
      "Sid" : "KMSIdentityCenterKeyAccess",
      "Effect" : "Allow",
      "Action" : "kms:Decrypt",
      "Resource" : "arn:aws:kms:*:*:key/*",
      "Condition" : {
        "ForAnyValue:StringEquals" : {
          "aws:CalledVia" : [
            "credentialbroker.amazonaws.com"
          ],
          "kms:EncryptionContextKeys" : [
            "aws:sso:instance-arn",
            "aws:identitystore:identitystore-arn"
          ]
        },
        "StringLike" : {
          "kms:ViaService" : [
            "sso.*.amazonaws.com",
            "identitystore.*.amazonaws.com"
          ]
        }
      }
    },
    {
      "Sid" : "IdentityCenterListInstances",
      "Effect" : "Allow",
      "Action" : "sso:ListInstances",
      "Resource" : "*"
    },
    {
      "Sid" : "IdentityCenterCreateApplication",
      "Effect" : "Allow",
      "Action" : "sso:CreateApplication",
      "Resource" : [
        "arn:aws:sso:::instance/*",
        "arn:aws:sso::aws:applicationProvider/credentialbroker",
        "arn:aws:sso::*:application/*/*"
      ],
      "Condition" : {
        "ForAnyValue:StringEquals" : {
          "aws:CalledVia" : [
            "credentialbroker.amazonaws.com"
          ]
        }
      }
    },
    {
      "Sid" : "IdentityCenterManageApplication",
      "Effect" : "Allow",
      "Action" : [
        "sso:DeleteApplication",
        "sso:PutApplicationAuthenticationMethod",
        "sso:PutApplicationGrant",
        "sso:PutApplicationAssignmentConfiguration"
      ],
      "Resource" : "arn:aws:sso::*:application/*/*",
      "Condition" : {
        "ForAnyValue:StringEquals" : {
          "aws:CalledVia" : [
            "credentialbroker.amazonaws.com"
          ]
        },
        "StringEquals" : {
          "sso:ApplicationAccount" : "${aws:PrincipalAccount}"
        }
      }
    }
  ]
}
```

## Learn more
<a name="IAMCredentialBrokerFullAccess-learn-more"></a>
+ [Create a permission set using AWS managed policies in IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtocreatepermissionset.html) 
+ [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html) 
+ [Understand versioning for IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-versioning.html)
+ [Get started with AWS managed policies and move toward least-privilege permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#bp-use-aws-defined-policies)