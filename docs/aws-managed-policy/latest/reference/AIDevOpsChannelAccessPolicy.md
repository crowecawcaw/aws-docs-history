

# AIDevOpsChannelAccessPolicy

**Description**: Provide access to chat and manage investigations through AWS DevOps Agent for your AgentSpaces

`AIDevOpsChannelAccessPolicy` is an [AWS managed policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies).

## Using this policy
<a name="AIDevOpsChannelAccessPolicy-how-to-use"></a>

You can attach `AIDevOpsChannelAccessPolicy` to your users, groups, and roles.

## Policy details
<a name="AIDevOpsChannelAccessPolicy-details"></a>
+ **Type**: Service role policy 
+ **Creation time**: August 26, 2026, 21:07 UTC 
+ **Edited time:** December 15, 2026, 21:17 UTC
+ **ARN**: `arn:aws:iam::aws:policy/service-role/AIDevOpsChannelAccessPolicy`

## Policy version
<a name="AIDevOpsChannelAccessPolicy-version"></a>

**Policy version:** v3 (default)

The policy's default version is the version that defines the permissions for the policy. When a user or role with the policy makes a request to access an AWS resource, AWS checks the default version of the policy to determine whether to allow the request. 

## JSON policy document
<a name="AIDevOpsChannelAccessPolicy-json"></a>

```json
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Sid" : "AllowChatActions",
      "Effect" : "Allow",
      "Action" : [
        "aidevops:CreateChat",
        "aidevops:SendMessage"
      ],
      "Resource" : "arn:aws:aidevops:*:*:agentspace/${aws:PrincipalTag/AgentSpaceId}",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "AllowAgentSpaceActions",
      "Effect" : "Allow",
      "Action" : [
        "aidevops:CreateAsset",
        "aidevops:UpdateAsset",
        "aidevops:DeleteAsset",
        "aidevops:CreateAssetFile",
        "aidevops:UpdateAssetFile",
        "aidevops:DeleteAssetFile",
        "aidevops:GetAsset",
        "aidevops:GetAssetContent",
        "aidevops:GetAssetFile",
        "aidevops:ListAssets",
        "aidevops:ListAssetFiles",
        "aidevops:CreateBacklogTask",
        "aidevops:UpdateBacklogTask",
        "aidevops:UpdateRecommendation",
        "aidevops:CreateTrigger",
        "aidevops:UpdateTrigger",
        "aidevops:DeleteTrigger",
        "aidevops:GetBacklogTask",
        "aidevops:ListBacklogTasks",
        "aidevops:GetRecommendation",
        "aidevops:ListRecommendations",
        "aidevops:ListTriggers",
        "aidevops:ListGoals",
        "aidevops:ListExecutions",
        "aidevops:ListJournalRecords",
        "aidevops:GetAssociation",
        "aidevops:ListAssociations",
        "aidevops:GetAgentSpace"
      ],
      "Resource" : [
        "arn:aws:aidevops:*:*:agentspace/${aws:PrincipalTag/AgentSpaceId}",
        "arn:aws:aidevops:*:*:agentspace/${aws:PrincipalTag/AgentSpaceId}/*"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "AllowSupportCaseActions",
      "Effect" : "Allow",
      "Action" : [
        "support:CreateCase",
        "support:DescribeCases",
        "support:DescribeSupportedLanguages"
      ],
      "Resource" : "*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        },
        "Null" : {
          "aws:PrincipalTag/AgentSpaceId" : "false"
        }
      }
    }
  ]
}
```

## Learn more
<a name="AIDevOpsChannelAccessPolicy-learn-more"></a>
+ [Create a permission set using AWS managed policies in IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtocreatepermissionset.html) 
+ [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html) 
+ [Understand versioning for IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-versioning.html)
+ [Get started with AWS managed policies and move toward least-privilege permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#bp-use-aws-defined-policies)