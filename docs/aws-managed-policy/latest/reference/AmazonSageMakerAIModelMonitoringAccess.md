

# AmazonSageMakerAIModelMonitoringAccess

**Description**: Grants permissions for model monitoring in Amazon SageMaker AI, including managing monitoring configurations and their executions, reading and writing the CloudWatch Logs data they evaluate, querying monitoring results with CloudWatch telemetry queries, and using customer managed AWS KMS keys through CloudWatch Logss

`AmazonSageMakerAIModelMonitoringAccess` is an [AWS managed policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies).

## Using this policy
<a name="AmazonSageMakerAIModelMonitoringAccess-how-to-use"></a>

You can attach `AmazonSageMakerAIModelMonitoringAccess` to your users, groups, and roles.

## Policy details
<a name="AmazonSageMakerAIModelMonitoringAccess-details"></a>
+ **Type**: AWS managed policy 
+ **Creation time**: November 29, 2026, 19:17 UTC 
+ **Edited time:** November 29, 2026, 19:17 UTC
+ **ARN**: `arn:aws:iam::aws:policy/AmazonSageMakerAIModelMonitoringAccess`

## Policy version
<a name="AmazonSageMakerAIModelMonitoringAccess-version"></a>

**Policy version:** v1 (default)

The policy's default version is the version that defines the permissions for the policy. When a user or role with the policy makes a request to access an AWS resource, AWS checks the default version of the policy to determine whether to allow the request. 

## JSON policy document
<a name="AmazonSageMakerAIModelMonitoringAccess-json"></a>

```json
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Sid" : "ModelMonitorListOperations",
      "Effect" : "Allow",
      "Action" : [
        "sagemaker:ListAssociations",
        "logs:GetQueryResults"
      ],
      "Resource" : "*",
      "Condition" : {
        "StringEqualsIfExists" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "MonitoringLogDiscovery",
      "Effect" : "Allow",
      "Action" : "logs:DescribeLogGroups",
      "Resource" : "*",
      "Condition" : {
        "StringEqualsIfExists" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "MonitoringSourceLogs",
      "Effect" : "Allow",
      "Action" : [
        "logs:StartQuery",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource" : "arn:aws:logs:*:*:log-group:*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        },
        "Null" : {
          "aws:ResourceTag/SageMakerModelMonitoring" : "false"
        }
      }
    },
    {
      "Sid" : "MonitoringTelemetryQueries",
      "Effect" : "Allow",
      "Action" : [
        "cloudwatch:ListTelemetryQuerySessions",
        "cloudwatch:StartTelemetryQuerySession",
        "cloudwatch:StopTelemetryQuerySession",
        "cloudwatch:StartTelemetryQuery",
        "cloudwatch:GetTelemetryQueryResults",
        "cloudwatch:GetRecords"
      ],
      "Resource" : "*",
      "Condition" : {
        "StringEqualsIfExists" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "MonitoringCustomerKeyUse",
      "Effect" : "Allow",
      "Action" : [
        "kms:Decrypt",
        "kms:GenerateDataKey"
      ],
      "Resource" : "arn:aws:kms:*:*:key/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        },
        "StringLike" : {
          "kms:ViaService" : "logs.*.amazonaws.com",
          "kms:EncryptionContext:aws:logs:arn" : "arn:aws:logs:*:${aws:PrincipalAccount}:log-group:*"
        }
      }
    }
  ]
}
```

## Learn more
<a name="AmazonSageMakerAIModelMonitoringAccess-learn-more"></a>
+ [Create a permission set using AWS managed policies in IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtocreatepermissionset.html) 
+ [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html) 
+ [Understand versioning for IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-versioning.html)
+ [Get started with AWS managed policies and move toward least-privilege permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#bp-use-aws-defined-policies)