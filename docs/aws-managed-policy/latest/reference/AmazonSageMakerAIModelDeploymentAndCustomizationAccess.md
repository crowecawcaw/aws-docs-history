

# AmazonSageMakerAIModelDeploymentAndCustomizationAccess

**Description**: Grants permissions for deploying and customizing models in Amazon SageMaker AI, including updating endpoints, running inference benchmark and recommendation jobs, creating MLflow apps, configuring endpoint auto scaling with Application Auto Scaling (including its service-linked role) and Amazon CloudWatch alarms, deleting endpoint log groups in Amazon CloudWatch Logs, creating the SageMaker default Amazon S3 bucket, requesting SageMaker quota increases in Service Quotas, and updating AWS Lambda reward functions.

`AmazonSageMakerAIModelDeploymentAndCustomizationAccess` is an [AWS managed policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies).

## Using this policy
<a name="AmazonSageMakerAIModelDeploymentAndCustomizationAccess-how-to-use"></a>

You can attach `AmazonSageMakerAIModelDeploymentAndCustomizationAccess` to your users, groups, and roles.

## Policy details
<a name="AmazonSageMakerAIModelDeploymentAndCustomizationAccess-details"></a>
+ **Type**: AWS managed policy 
+ **Creation time**: November 25, 2026, 22:37 UTC 
+ **Edited time:** November 25, 2026, 22:37 UTC
+ **ARN**: `arn:aws:iam::aws:policy/AmazonSageMakerAIModelDeploymentAndCustomizationAccess`

## Policy version
<a name="AmazonSageMakerAIModelDeploymentAndCustomizationAccess-version"></a>

**Policy version:** v1 (default)

The policy's default version is the version that defines the permissions for the policy. When a user or role with the policy makes a request to access an AWS resource, AWS checks the default version of the policy to determine whether to allow the request. 

## JSON policy document
<a name="AmazonSageMakerAIModelDeploymentAndCustomizationAccess-json"></a>

```json
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Sid" : "DeploymentResourcelessLookups",
      "Effect" : "Allow",
      "Action" : [
        "pricing:GetAttributeValues",
        "ec2:DescribeRegions",
        "sagemaker:ListEndpointConfigs",
        "sagemaker:ListPipelines",
        "sagemaker:ListAIBenchmarkJobs",
        "sagemaker:ListAIRecommendationJobs",
        "s3:ListAllMyBuckets"
      ],
      "Resource" : "*",
      "Condition" : {
        "StringEqualsIfExists" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "EndpointScalingActivityReads",
      "Effect" : "Allow",
      "Action" : "application-autoscaling:DescribeScalingActivities",
      "Resource" : "*",
      "Condition" : {
        "StringEquals" : {
          "application-autoscaling:service-namespace" : "sagemaker"
        },
        "StringEqualsIfExists" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "AccountRegionList",
      "Effect" : "Allow",
      "Action" : "account:ListRegions",
      "Resource" : "arn:aws:account::*:account",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "SageMakerQuotaIncreaseRequest",
      "Effect" : "Allow",
      "Action" : "servicequotas:RequestServiceQuotaIncrease",
      "Resource" : "arn:aws:servicequotas:*:*:sagemaker/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "InferenceBenchmarkAndRecommendationCreate",
      "Effect" : "Allow",
      "Action" : [
        "sagemaker:CreateAIWorkloadConfig",
        "sagemaker:CreateAIBenchmarkJob",
        "sagemaker:CreateAIRecommendationJob"
      ],
      "Resource" : [
        "arn:aws:sagemaker:*:*:ai-workload-config/*",
        "arn:aws:sagemaker:*:*:ai-benchmark-job/*",
        "arn:aws:sagemaker:*:*:ai-recommendation-job/*"
      ],
      "Condition" : {
        "Null" : {
          "aws:TagKeys" : "true"
        },
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "InferenceBenchmarkAndRecommendationJobs",
      "Effect" : "Allow",
      "Action" : [
        "sagemaker:DescribeAIWorkloadConfig",
        "sagemaker:DescribeAIBenchmarkJob",
        "sagemaker:DescribeAIRecommendationJob",
        "sagemaker:StopAIRecommendationJob"
      ],
      "Resource" : [
        "arn:aws:sagemaker:*:*:ai-workload-config/*",
        "arn:aws:sagemaker:*:*:ai-benchmark-job/*",
        "arn:aws:sagemaker:*:*:ai-recommendation-job/*"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "EndpointTrafficUpdates",
      "Effect" : "Allow",
      "Action" : [
        "sagemaker:UpdateEndpoint",
        "sagemaker:UpdateEndpointWeightsAndCapacities",
        "sagemaker:UpdateInferenceComponent"
      ],
      "Resource" : [
        "arn:aws:sagemaker:*:*:endpoint/*",
        "arn:aws:sagemaker:*:*:endpoint-config/*",
        "arn:aws:sagemaker:*:*:inference-component/*"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "EndpointScalableTargetRegister",
      "Effect" : "Allow",
      "Action" : "application-autoscaling:RegisterScalableTarget",
      "Resource" : "arn:aws:application-autoscaling:*:*:scalable-target/*",
      "Condition" : {
        "Null" : {
          "aws:TagKeys" : "true"
        },
        "StringEquals" : {
          "application-autoscaling:service-namespace" : "sagemaker",
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "EndpointScalableTargetRegisterTagged",
      "Effect" : "Allow",
      "Action" : "application-autoscaling:RegisterScalableTarget",
      "Resource" : "arn:aws:application-autoscaling:*:*:scalable-target/*",
      "Condition" : {
        "ForAllValues:StringEquals" : {
          "aws:TagKeys" : [
            "created-by"
          ]
        },
        "ForAnyValue:StringEquals" : {
          "aws:TagKeys" : [
            "created-by"
          ]
        },
        "StringEquals" : {
          "application-autoscaling:service-namespace" : "sagemaker",
          "aws:RequestTag/created-by" : "sagemaker-agent-skill",
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "EndpointScalableTargets",
      "Effect" : "Allow",
      "Action" : [
        "application-autoscaling:DeregisterScalableTarget",
        "application-autoscaling:PutScalingPolicy",
        "application-autoscaling:DeleteScalingPolicy"
      ],
      "Resource" : "arn:aws:application-autoscaling:*:*:scalable-target/*",
      "Condition" : {
        "StringEquals" : {
          "application-autoscaling:service-namespace" : "sagemaker",
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "EndpointScalableTargetTagReads",
      "Effect" : "Allow",
      "Action" : "application-autoscaling:ListTagsForResource",
      "Resource" : "arn:aws:application-autoscaling:*:*:scalable-target/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "EndpointScalableTargetTagOnCreate",
      "Effect" : "Allow",
      "Action" : "application-autoscaling:TagResource",
      "Resource" : "arn:aws:application-autoscaling:*:*:scalable-target/*",
      "Condition" : {
        "ForAllValues:StringEquals" : {
          "aws:TagKeys" : [
            "created-by"
          ]
        },
        "ForAnyValue:StringEquals" : {
          "aws:TagKeys" : [
            "created-by"
          ]
        },
        "StringEquals" : {
          "aws:RequestTag/created-by" : "sagemaker-agent-skill",
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "aws:ResourceTag/created-by" : "sagemaker-agent-skill"
        }
      }
    },
    {
      "Sid" : "ScaleToZeroAlarmCreate",
      "Effect" : "Allow",
      "Action" : "cloudwatch:PutMetricAlarm",
      "Resource" : "arn:aws:cloudwatch:*:*:alarm:*-no-capacity-invocations",
      "Condition" : {
        "ForAllValues:StringEquals" : {
          "aws:TagKeys" : [
            "created-by"
          ]
        },
        "ForAllValues:StringLike" : {
          "cloudwatch:AlarmActions" : [
            "arn:aws:autoscaling:*:${aws:PrincipalAccount}:scalingPolicy:*:resource/sagemaker/inference-component/*"
          ]
        },
        "ForAnyValue:StringEquals" : {
          "aws:TagKeys" : [
            "created-by"
          ]
        },
        "Null" : {
          "cloudwatch:AlarmActions" : "false"
        },
        "StringEquals" : {
          "aws:RequestTag/created-by" : "sagemaker-agent-skill",
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "ScaleToZeroAlarmDelete",
      "Effect" : "Allow",
      "Action" : "cloudwatch:DeleteAlarms",
      "Resource" : "arn:aws:cloudwatch:*:*:alarm:*-no-capacity-invocations",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "aws:ResourceTag/created-by" : "sagemaker-agent-skill"
        }
      }
    },
    {
      "Sid" : "ScaleToZeroAlarmTagOnCreate",
      "Effect" : "Allow",
      "Action" : "cloudwatch:TagResource",
      "Resource" : "arn:aws:cloudwatch:*:*:alarm:*-no-capacity-invocations",
      "Condition" : {
        "ForAllValues:StringEquals" : {
          "aws:TagKeys" : [
            "created-by"
          ]
        },
        "ForAnyValue:StringEquals" : {
          "aws:TagKeys" : [
            "created-by"
          ]
        },
        "StringEquals" : {
          "aws:RequestTag/created-by" : "sagemaker-agent-skill",
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "aws:ResourceTag/created-by" : "sagemaker-agent-skill"
        }
      }
    },
    {
      "Sid" : "AlarmReads",
      "Effect" : "Allow",
      "Action" : "cloudwatch:DescribeAlarms",
      "Resource" : "arn:aws:cloudwatch:*:*:alarm:*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "EndpointAutoScalingServiceLinkedRole",
      "Effect" : "Allow",
      "Action" : "iam:CreateServiceLinkedRole",
      "Resource" : "arn:aws:iam::*:role/aws-service-role/sagemaker.application-autoscaling.amazonaws.com/AWSServiceRoleForApplicationAutoScaling_SageMakerEndpoint",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        },
        "StringLike" : {
          "iam:AWSServiceName" : "sagemaker.application-autoscaling.amazonaws.com"
        }
      }
    },
    {
      "Sid" : "EndpointLogGroupCleanup",
      "Effect" : "Allow",
      "Action" : "logs:DeleteLogGroup",
      "Resource" : [
        "arn:aws:logs:*:*:log-group:/aws/sagemaker/Endpoints/*",
        "arn:aws:logs:*:*:log-group:/aws/sagemaker/InferenceComponents/*"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "DefaultBucketCreate",
      "Effect" : "Allow",
      "Action" : "s3:CreateBucket",
      "Resource" : "arn:aws:s3:::sagemaker-*-${aws:PrincipalAccount}",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "MlflowAppCreate",
      "Effect" : "Allow",
      "Action" : "sagemaker:CreateMlflowApp",
      "Resource" : "arn:aws:sagemaker:*:*:mlflow-app/*",
      "Condition" : {
        "Null" : {
          "aws:TagKeys" : "true"
        },
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "RewardFunctionCodeUpdate",
      "Effect" : "Allow",
      "Action" : "lambda:UpdateFunctionCode",
      "Resource" : "arn:aws:lambda:*:*:function:SageMaker-evaluator-*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "aws:ResourceTag/sagemaker-studio-agent" : "true"
        }
      }
    },
    {
      "Sid" : "RewardFunctionTagging",
      "Effect" : "Allow",
      "Action" : "lambda:TagResource",
      "Resource" : "arn:aws:lambda:*:*:function:SageMaker-evaluator-*",
      "Condition" : {
        "ForAllValues:StringEquals" : {
          "aws:TagKeys" : [
            "sagemaker-studio-agent"
          ]
        },
        "ForAnyValue:StringEquals" : {
          "aws:TagKeys" : [
            "sagemaker-studio-agent"
          ]
        },
        "StringEquals" : {
          "aws:RequestTag/sagemaker-studio-agent" : "true",
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "aws:ResourceTag/sagemaker-studio-agent" : "true"
        }
      }
    },
    {
      "Sid" : "RewardFunctionProjectTagging",
      "Effect" : "Allow",
      "Action" : "lambda:TagResource",
      "Resource" : "arn:aws:lambda:*:*:function:SageMaker-evaluator-*",
      "Condition" : {
        "ForAllValues:StringEquals" : {
          "aws:TagKeys" : [
            "sagemaker:project-id",
            "sagemaker-studio-agent"
          ]
        },
        "ForAnyValue:StringEquals" : {
          "aws:TagKeys" : [
            "sagemaker-studio-agent"
          ]
        },
        "StringEquals" : {
          "aws:RequestTag/sagemaker-studio-agent" : "true",
          "aws:RequestTag/sagemaker:project-id" : "${aws:ResourceTag/sagemaker:project-id}",
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "aws:ResourceTag/sagemaker-studio-agent" : "true"
        },
        "StringLike" : {
          "aws:RequestTag/sagemaker:project-id" : "p-*"
        }
      }
    }
  ]
}
```

## Learn more
<a name="AmazonSageMakerAIModelDeploymentAndCustomizationAccess-learn-more"></a>
+ [Create a permission set using AWS managed policies in IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtocreatepermissionset.html) 
+ [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html) 
+ [Understand versioning for IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-versioning.html)
+ [Get started with AWS managed policies and move toward least-privilege permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#bp-use-aws-defined-policies)