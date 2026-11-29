

# AmazonSageMakerAIPromptOptimizationAccess

**Description**: Grants permissions for prompt optimization in Amazon SageMaker AI, including creating and managing Amazon Bedrock prompt optimization jobs and prompt versions, AWS Lambda grader functions, and the pipeline executions that produce optimized prompts.

`AmazonSageMakerAIPromptOptimizationAccess` is an [AWS managed policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies).

## Using this policy
<a name="AmazonSageMakerAIPromptOptimizationAccess-how-to-use"></a>

You can attach `AmazonSageMakerAIPromptOptimizationAccess` to your users, groups, and roles.

## Policy details
<a name="AmazonSageMakerAIPromptOptimizationAccess-details"></a>
+ **Type**: AWS managed policy 
+ **Creation time**: November 25, 2026, 22:47 UTC 
+ **Edited time:** November 25, 2026, 22:47 UTC
+ **ARN**: `arn:aws:iam::aws:policy/AmazonSageMakerAIPromptOptimizationAccess`

## Policy version
<a name="AmazonSageMakerAIPromptOptimizationAccess-version"></a>

**Policy version:** v1 (default)

The policy's default version is the version that defines the permissions for the policy. When a user or role with the policy makes a request to access an AWS resource, AWS checks the default version of the policy to determine whether to allow the request. 

## JSON policy document
<a name="AmazonSageMakerAIPromptOptimizationAccess-json"></a>

```json
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Sid" : "JobCreate",
      "Effect" : "Allow",
      "Action" : "bedrock:CreateAdvancedPromptOptimizationJob",
      "Resource" : [
        "arn:aws:bedrock:*:*:inference-profile/*",
        "arn:aws:bedrock:*:*:application-inference-profile/*",
        "arn:aws:bedrock:*::foundation-model/*",
        "arn:aws:bedrock:*:*:advanced-prompt-optimization-job/*"
      ],
      "Condition" : {
        "StringEqualsIfExists" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        },
        "StringEquals" : {
          "aws:RequestTag/sagemaker:prompt-optimization-managed" : "true"
        },
        "ForAllValues:StringLike" : {
          "aws:TagKeys" : [
            "sagemaker:prompt-optimization-*",
            "sagemaker:project-id"
          ]
        },
        "Null" : {
          "aws:TagKeys" : "false"
        }
      }
    },
    {
      "Sid" : "JobControl",
      "Effect" : "Allow",
      "Action" : [
        "bedrock:GetAdvancedPromptOptimizationJob",
        "bedrock:StopAdvancedPromptOptimizationJob"
      ],
      "Resource" : "arn:aws:bedrock:*:*:advanced-prompt-optimization-job/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "aws:ResourceTag/sagemaker:prompt-optimization-managed" : "true"
        }
      }
    },
    {
      "Sid" : "PromptCreate",
      "Effect" : "Allow",
      "Action" : "bedrock:CreatePrompt",
      "Resource" : "*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "aws:RequestTag/sagemaker:prompt-optimization-managed" : "true"
        },
        "ForAllValues:StringLike" : {
          "aws:TagKeys" : [
            "sagemaker:prompt-optimization-*",
            "sagemaker:project-id"
          ]
        },
        "Null" : {
          "aws:TagKeys" : "false"
        }
      }
    },
    {
      "Sid" : "PromptVersionCreate",
      "Effect" : "Allow",
      "Action" : "bedrock:CreatePromptVersion",
      "Resource" : "arn:aws:bedrock:*:*:prompt/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "aws:RequestTag/sagemaker:prompt-optimization-managed" : "true",
          "aws:ResourceTag/sagemaker:prompt-optimization-managed" : "true"
        },
        "ForAllValues:StringLike" : {
          "aws:TagKeys" : [
            "sagemaker:prompt-optimization-*",
            "sagemaker:project-id"
          ]
        },
        "Null" : {
          "aws:TagKeys" : "false"
        }
      }
    },
    {
      "Sid" : "PromptRead",
      "Effect" : "Allow",
      "Action" : "bedrock:ListPrompts",
      "Resource" : "arn:aws:bedrock:*:*:prompt/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "PromptReadUpdate",
      "Effect" : "Allow",
      "Action" : [
        "bedrock:GetPrompt",
        "bedrock:UpdatePrompt"
      ],
      "Resource" : "arn:aws:bedrock:*:*:prompt/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "aws:ResourceTag/sagemaker:prompt-optimization-managed" : "true"
        }
      }
    },
    {
      "Sid" : "BedrockTagOnCreate",
      "Effect" : "Allow",
      "Action" : "bedrock:TagResource",
      "Resource" : [
        "arn:aws:bedrock:*:*:advanced-prompt-optimization-job/*",
        "arn:aws:bedrock:*:*:prompt/*"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "aws:ResourceTag/sagemaker:prompt-optimization-managed" : "true"
        },
        "ForAllValues:StringLike" : {
          "aws:TagKeys" : [
            "sagemaker:prompt-optimization-*",
            "sagemaker:project-id"
          ]
        },
        "Null" : {
          "aws:TagKeys" : "false"
        }
      }
    },
    {
      "Sid" : "ModelInvoke",
      "Effect" : "Allow",
      "Action" : [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream"
      ],
      "Resource" : [
        "arn:aws:bedrock:*:*:inference-profile/*",
        "arn:aws:bedrock:*:*:application-inference-profile/*"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "FoundationModelInvoke",
      "Effect" : "Allow",
      "Action" : [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream"
      ],
      "Resource" : "arn:aws:bedrock:*::foundation-model/*",
      "Condition" : {
        "StringEqualsIfExists" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        },
        "ArnLike" : {
          "bedrock:InferenceProfileArn" : "arn:aws:bedrock:*:*:application-inference-profile/*"
        }
      }
    },
    {
      "Sid" : "GraderRead",
      "Effect" : "Allow",
      "Action" : [
        "lambda:GetFunctionConfiguration",
        "lambda:ListTags"
      ],
      "Resource" : "arn:aws:lambda:*:*:function:SageMakerPromptOptimization*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "GraderUpdate",
      "Effect" : "Allow",
      "Action" : [
        "lambda:UpdateFunctionCode",
        "lambda:PublishVersion"
      ],
      "Resource" : "arn:aws:lambda:*:*:function:SageMakerPromptOptimization*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "aws:ResourceTag/sagemaker:prompt-optimization-managed" : "true"
        }
      }
    },
    {
      "Sid" : "GraderTagOnCreate",
      "Effect" : "Allow",
      "Action" : "lambda:TagResource",
      "Resource" : "arn:aws:lambda:*:*:function:SageMakerPromptOptimization*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "aws:ResourceTag/sagemaker:prompt-optimization-managed" : "true"
        },
        "ForAllValues:StringLike" : {
          "aws:TagKeys" : [
            "sagemaker:prompt-optimization-*",
            "sagemaker:project-id"
          ]
        },
        "Null" : {
          "aws:TagKeys" : "false"
        }
      }
    },
    {
      "Sid" : "PipelineExecutions",
      "Effect" : "Allow",
      "Action" : [
        "sagemaker:RetryPipelineExecution",
        "sagemaker:StopPipelineExecution",
        "sagemaker:ListPipelineParametersForExecution"
      ],
      "Resource" : "arn:aws:sagemaker:*:*:pipeline/apo-*/execution/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "ProjectRead",
      "Effect" : "Allow",
      "Action" : "sagemaker:DescribeProject",
      "Resource" : "arn:aws:sagemaker:*:*:project/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "EndpointConfigCleanup",
      "Effect" : "Allow",
      "Action" : "sagemaker:DeleteEndpointConfig",
      "Resource" : "arn:aws:sagemaker:*:*:endpoint-config/po-*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "ModelCleanup",
      "Effect" : "Allow",
      "Action" : "sagemaker:DeleteModel",
      "Resource" : "arn:aws:sagemaker:*:*:model/po-*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "ContextRead",
      "Effect" : "Allow",
      "Action" : "sagemaker:DescribeContext",
      "Resource" : "arn:aws:sagemaker:*:*:context/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "ListOperations",
      "Effect" : "Allow",
      "Action" : [
        "bedrock:ListAdvancedPromptOptimizationJobs",
        "sagemaker:ListProjects",
        "sagemaker:ListContexts"
      ],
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
<a name="AmazonSageMakerAIPromptOptimizationAccess-learn-more"></a>
+ [Create a permission set using AWS managed policies in IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtocreatepermissionset.html) 
+ [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html) 
+ [Understand versioning for IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-versioning.html)
+ [Get started with AWS managed policies and move toward least-privilege permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#bp-use-aws-defined-policies)