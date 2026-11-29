

# AmazonSageMakerAIKnowledgeBaseEvaluationAccess

**Description**: Grants permissions for evaluating models with retrieval from Amazon Bedrock Knowledge Bases in Amazon SageMaker AI, including reading and retrieving from Knowledge Bases, creating, versioning, and reading Amazon Bedrock prompt templates, and listing trial components to record evaluation lineage.

`AmazonSageMakerAIKnowledgeBaseEvaluationAccess` is an [AWS managed policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies).

## Using this policy
<a name="AmazonSageMakerAIKnowledgeBaseEvaluationAccess-how-to-use"></a>

You can attach `AmazonSageMakerAIKnowledgeBaseEvaluationAccess` to your users, groups, and roles.

## Policy details
<a name="AmazonSageMakerAIKnowledgeBaseEvaluationAccess-details"></a>
+ **Type**: AWS managed policy 
+ **Creation time**: November 25, 2026, 22:37 UTC 
+ **Edited time:** November 25, 2026, 22:37 UTC
+ **ARN**: `arn:aws:iam::aws:policy/AmazonSageMakerAIKnowledgeBaseEvaluationAccess`

## Policy version
<a name="AmazonSageMakerAIKnowledgeBaseEvaluationAccess-version"></a>

**Policy version:** v1 (default)

The policy's default version is the version that defines the permissions for the policy. When a user or role with the policy makes a request to access an AWS resource, AWS checks the default version of the policy to determine whether to allow the request. 

## JSON policy document
<a name="AmazonSageMakerAIKnowledgeBaseEvaluationAccess-json"></a>

```json
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Sid" : "KnowledgeBaseReadAndRetrieve",
      "Effect" : "Allow",
      "Action" : [
        "bedrock:GetKnowledgeBase",
        "bedrock:ListDataSources",
        "bedrock:ListIngestionJobs",
        "bedrock:Retrieve"
      ],
      "Resource" : "arn:aws:bedrock:*:*:knowledge-base/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "KnowledgeBaseList",
      "Effect" : "Allow",
      "Action" : "bedrock:ListKnowledgeBases",
      "Resource" : "*",
      "Condition" : {
        "StringEqualsIfExists" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "RagPromptTemplateRead",
      "Effect" : "Allow",
      "Action" : "bedrock:GetPrompt",
      "Resource" : "arn:aws:bedrock:*:*:prompt/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "RagPromptTemplateList",
      "Effect" : "Allow",
      "Action" : "bedrock:ListPrompts",
      "Resource" : "*",
      "Condition" : {
        "StringEqualsIfExists" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "RagPromptTemplateCreate",
      "Effect" : "Allow",
      "Action" : "bedrock:CreatePrompt",
      "Resource" : "arn:aws:bedrock:*:*:prompt/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        },
        "StringLike" : {
          "aws:RequestTag/sagemaker:rag-evaluation" : [
            "true",
            "p-*"
          ]
        },
        "Null" : {
          "aws:RequestTag/sagemaker:rag-evaluation" : "false"
        },
        "ForAnyValue:StringEquals" : {
          "aws:TagKeys" : [
            "sagemaker:rag-evaluation"
          ]
        },
        "ForAllValues:StringEquals" : {
          "aws:TagKeys" : [
            "sagemaker:rag-evaluation"
          ]
        }
      }
    },
    {
      "Sid" : "RagPromptTemplateVersion",
      "Effect" : "Allow",
      "Action" : "bedrock:CreatePromptVersion",
      "Resource" : "arn:aws:bedrock:*:*:prompt/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        },
        "StringLike" : {
          "aws:RequestTag/sagemaker:rag-evaluation" : [
            "true",
            "p-*"
          ]
        },
        "Null" : {
          "aws:RequestTag/sagemaker:rag-evaluation" : "false"
        },
        "ForAnyValue:StringEquals" : {
          "aws:TagKeys" : [
            "sagemaker:rag-evaluation"
          ]
        },
        "ForAllValues:StringEquals" : {
          "aws:TagKeys" : [
            "sagemaker:rag-evaluation"
          ]
        }
      }
    },
    {
      "Sid" : "RagPromptTemplateTagging",
      "Effect" : "Allow",
      "Action" : "bedrock:TagResource",
      "Resource" : "arn:aws:bedrock:*:*:prompt/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "aws:RequestTag/sagemaker:rag-evaluation" : "${aws:ResourceTag/sagemaker:rag-evaluation}"
        },
        "StringLike" : {
          "aws:RequestTag/sagemaker:rag-evaluation" : [
            "true",
            "p-*"
          ],
          "aws:ResourceTag/sagemaker:rag-evaluation" : [
            "true",
            "p-*"
          ]
        },
        "Null" : {
          "aws:RequestTag/sagemaker:rag-evaluation" : "false",
          "aws:ResourceTag/sagemaker:rag-evaluation" : "false"
        },
        "ForAnyValue:StringEquals" : {
          "aws:TagKeys" : [
            "sagemaker:rag-evaluation"
          ]
        },
        "ForAllValues:StringEquals" : {
          "aws:TagKeys" : [
            "sagemaker:rag-evaluation"
          ]
        }
      }
    },
    {
      "Sid" : "RagEvaluationLineageList",
      "Effect" : "Allow",
      "Action" : "sagemaker:ListTrialComponents",
      "Resource" : "*",
      "Condition" : {
        "StringEqualsIfExists" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    }
  ]
}
```

## Learn more
<a name="AmazonSageMakerAIKnowledgeBaseEvaluationAccess-learn-more"></a>
+ [Create a permission set using AWS managed policies in IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtocreatepermissionset.html) 
+ [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html) 
+ [Understand versioning for IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-versioning.html)
+ [Get started with AWS managed policies and move toward least-privilege permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#bp-use-aws-defined-policies)