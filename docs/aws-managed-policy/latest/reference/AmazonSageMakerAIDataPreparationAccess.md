

# AmazonSageMakerAIDataPreparationAccess

**Description**: Grants permissions for data preparation in Amazon SageMaker AI, including generating, transforming, evaluating, and labeling datasets with SageMaker jobs, and managing spaces for human review.

`AmazonSageMakerAIDataPreparationAccess` is an [AWS managed policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies).

## Using this policy
<a name="AmazonSageMakerAIDataPreparationAccess-how-to-use"></a>

You can attach `AmazonSageMakerAIDataPreparationAccess` to your users, groups, and roles.

## Policy details
<a name="AmazonSageMakerAIDataPreparationAccess-details"></a>
+ **Type**: AWS managed policy 
+ **Creation time**: November 25, 2026, 22:37 UTC 
+ **Edited time:** November 25, 2026, 22:37 UTC
+ **ARN**: `arn:aws:iam::aws:policy/AmazonSageMakerAIDataPreparationAccess`

## Policy version
<a name="AmazonSageMakerAIDataPreparationAccess-version"></a>

**Policy version:** v1 (default)

The policy's default version is the version that defines the permissions for the policy. When a user or role with the policy makes a request to access an AWS resource, AWS checks the default version of the policy to determine whether to allow the request. 

## JSON policy document
<a name="AmazonSageMakerAIDataPreparationAccess-json"></a>

```json
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Sid" : "DataPrepBucketLocation",
      "Effect" : "Allow",
      "Action" : "s3:GetBucketLocation",
      "Resource" : "arn:aws:s3:::*sagemaker*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "DataPrepMultipartUploadCleanup",
      "Effect" : "Allow",
      "Action" : "s3:AbortMultipartUpload",
      "Resource" : "arn:aws:s3:::*sagemaker*/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "DataPrepPublicHubModelLookup",
      "Effect" : "Allow",
      "Action" : "sagemaker:DescribeHubContent",
      "Resource" : [
        "arn:aws:sagemaker:*:aws:hub/SageMakerPublicHub",
        "arn:aws:sagemaker:*:aws:hub-content/SageMakerPublicHub/Model/*"
      ]
    },
    {
      "Sid" : "HumanReviewDomainDiscovery",
      "Effect" : "Allow",
      "Action" : [
        "sagemaker:ListDomains",
        "sagemaker:ListUserProfiles"
      ],
      "Resource" : "*",
      "Condition" : {
        "StringEqualsIfExists" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "HumanReviewSpaceWrites",
      "Effect" : "Allow",
      "Action" : [
        "sagemaker:CreateSpace",
        "sagemaker:UpdateSpace"
      ],
      "Resource" : "arn:aws:sagemaker:*:*:space/${sagemaker:DomainId}/label-studio-*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "sagemaker:SpaceSharingType" : "Shared"
        },
        "ArnLike" : {
          "sagemaker:OwnerUserProfileArn" : "arn:aws:sagemaker:*:*:user-profile/${sagemaker:DomainId}/${sagemaker:UserProfileName}"
        }
      }
    },
    {
      "Sid" : "HumanReviewSpaceAppWrites",
      "Effect" : "Allow",
      "Action" : [
        "sagemaker:CreateApp",
        "sagemaker:DeleteApp"
      ],
      "Resource" : "arn:aws:sagemaker:*:*:app/${sagemaker:DomainId}/label-studio-*/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        },
        "StringEqualsIfExists" : {
          "sagemaker:SpaceSharingType" : "Shared"
        }
      }
    },
    {
      "Sid" : "HumanReviewExportBucketSettings",
      "Effect" : "Allow",
      "Action" : [
        "s3:GetBucketPublicAccessBlock",
        "s3:GetBucketPolicyStatus",
        "s3:GetBucketOwnershipControls",
        "s3:GetBucketAcl",
        "s3:GetEncryptionConfiguration"
      ],
      "Resource" : "arn:aws:s3:::*sagemaker*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "HumanReviewExportProbeCleanup",
      "Effect" : "Allow",
      "Action" : "s3:DeleteObject",
      "Resource" : "arn:aws:s3:::*sagemaker*/*.hil-write-check-*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    }
  ]
}
```

## Learn more
<a name="AmazonSageMakerAIDataPreparationAccess-learn-more"></a>
+ [Create a permission set using AWS managed policies in IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtocreatepermissionset.html) 
+ [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html) 
+ [Understand versioning for IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-versioning.html)
+ [Get started with AWS managed policies and move toward least-privilege permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#bp-use-aws-defined-policies)