

# AWSBackupServiceRolePolicyForBackupAppliance

**Description**: Provides AWS Backup appliances permission to discover, back up, and restore your on-premises and self-managed workloads, and to copy backups between the appliance and AWS. Includes permissions to receive commands from AWS Backup through Amazon SQS, read AWS Secrets Manager secrets that you tag for AWS Backup, use AWS KMS keys to encrypt and decrypt backup data, write backup and restore reports to Amazon S3, and publish appliance metrics to Amazon CloudWatch.

`AWSBackupServiceRolePolicyForBackupAppliance` is an [AWS managed policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies).

## Using this policy
<a name="AWSBackupServiceRolePolicyForBackupAppliance-how-to-use"></a>

You can attach `AWSBackupServiceRolePolicyForBackupAppliance` to your users, groups, and roles.

## Policy details
<a name="AWSBackupServiceRolePolicyForBackupAppliance-details"></a>
+ **Type**: Service role policy 
+ **Creation time**: November 29, 2026, 18:27 UTC 
+ **Edited time:** November 29, 2026, 18:27 UTC
+ **ARN**: `arn:aws:iam::aws:policy/service-role/AWSBackupServiceRolePolicyForBackupAppliance`

## Policy version
<a name="AWSBackupServiceRolePolicyForBackupAppliance-version"></a>

**Policy version:** v1 (default)

The policy's default version is the version that defines the permissions for the policy. When a user or role with the policy makes a request to access an AWS resource, AWS checks the default version of the policy to determine whether to allow the request. 

## JSON policy document
<a name="AWSBackupServiceRolePolicyForBackupAppliance-json"></a>

```json
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Sid" : "ApplianceBackupControlPlaneAccess",
      "Effect" : "Allow",
      "Action" : "backup-external:AppliancePlatform",
      "Resource" : "*"
    },
    {
      "Sid" : "ApplianceBackupDataPlaneAccess",
      "Effect" : "Allow",
      "Action" : [
        "backup-storage:StartObject",
        "backup-storage:PutObject",
        "backup-storage:PutChunks",
        "backup-storage:NotifyObjectComplete",
        "backup-storage:CommitBackupJob",
        "backup-storage:DescribeBackupJob",
        "backup-storage:GetObjectMetadata",
        "backup-storage:GetChunk",
        "backup-storage:GetChunks",
        "backup-storage:ListObjects",
        "backup-storage:ListChunks",
        "backup-storage:ListInProcessObjects",
        "backup-storage:ListInProcessChunks",
        "backup-storage:DeleteObject",
        "backup-storage:DeleteChunk"
      ],
      "Resource" : "*"
    },
    {
      "Sid" : "ApplianceSQSAccess",
      "Effect" : "Allow",
      "Action" : [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueUrl",
        "sqs:GetQueueAttributes",
        "sqs:ChangeMessageVisibility"
      ],
      "Resource" : "arn:aws:sqs:*:*:backup-appliance-*-commands",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceTag/aws-backup-external-appliance" : "true"
        }
      }
    },
    {
      "Sid" : "ApplianceKMSVaultKeyAccess",
      "Effect" : "Allow",
      "Action" : [
        "kms:Decrypt",
        "kms:GenerateDataKey"
      ],
      "Resource" : "arn:aws:kms:*:*:key/*",
      "Condition" : {
        "StringLike" : {
          "kms:EncryptionContext:aws:local-vault:vault-id" : [
            "arn:aws:backup:*:*:backup-vault:*",
            "_DELETED_*_arn:aws:backup:*:*:backup-vault:*"
          ]
        }
      }
    },
    {
      "Sid" : "ApplianceKMSReadAccess",
      "Effect" : "Allow",
      "Action" : "kms:DescribeKey",
      "Resource" : "arn:aws:kms:*:*:key/*"
    },
    {
      "Sid" : "ApplianceSecretsManagerReadAccess",
      "Effect" : "Allow",
      "Action" : "secretsmanager:GetSecretValue",
      "Resource" : "arn:aws:secretsmanager:*:*:secret:*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceTag/aws-backup-external-appliance" : "true"
        }
      }
    },
    {
      "Sid" : "ApplianceS3SameAccountAccess",
      "Effect" : "Allow",
      "Action" : [
        "s3:PutObject",
        "s3:AbortMultipartUpload",
        "s3:ListMultipartUploadParts"
      ],
      "Resource" : [
        "arn:aws:s3:::*/backup/*",
        "arn:aws:s3:::*/restore/*"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "ApplianceS3SameOrgAccess",
      "Effect" : "Allow",
      "Action" : [
        "s3:PutObject",
        "s3:AbortMultipartUpload",
        "s3:ListMultipartUploadParts"
      ],
      "Resource" : [
        "arn:aws:s3:::*/backup/*",
        "arn:aws:s3:::*/restore/*"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceOrgID" : "${aws:PrincipalOrgID}"
        }
      }
    },
    {
      "Sid" : "ApplianceKMSViaS3Access",
      "Effect" : "Allow",
      "Action" : [
        "kms:GenerateDataKey",
        "kms:Decrypt"
      ],
      "Resource" : "arn:aws:kms:*:*:key/*",
      "Condition" : {
        "StringLike" : {
          "kms:ViaService" : "s3.*.amazonaws.com",
          "kms:EncryptionContext:aws:s3:arn" : "arn:aws:s3:::*"
        }
      }
    },
    {
      "Sid" : "ApplianceKMSViaSecretsManagerAccess",
      "Effect" : "Allow",
      "Action" : "kms:Decrypt",
      "Resource" : "arn:aws:kms:*:*:key/*",
      "Condition" : {
        "StringLike" : {
          "kms:ViaService" : "secretsmanager.*.amazonaws.com",
          "kms:EncryptionContext:SecretARN" : "arn:aws:secretsmanager:*:*:secret:*"
        }
      }
    },
    {
      "Sid" : "ApplianceCloudWatchMetricsAccess",
      "Effect" : "Allow",
      "Action" : "cloudwatch:PutMetricData",
      "Resource" : "*",
      "Condition" : {
        "StringEquals" : {
          "cloudwatch:namespace" : "AWS/Backup/Appliance"
        }
      }
    }
  ]
}
```

## Learn more
<a name="AWSBackupServiceRolePolicyForBackupAppliance-learn-more"></a>
+ [Create a permission set using AWS managed policies in IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtocreatepermissionset.html) 
+ [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html) 
+ [Understand versioning for IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-versioning.html)
+ [Get started with AWS managed policies and move toward least-privilege permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#bp-use-aws-defined-policies)