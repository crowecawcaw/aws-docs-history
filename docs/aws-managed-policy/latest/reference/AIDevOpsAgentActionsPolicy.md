

# AIDevOpsAgentActionsPolicy

**Description**: Provides elevated permissions required by the AWS DevOps Agent to perform operator-approved mutations or elevated actions on customer AWS resources during operational events.

`AIDevOpsAgentActionsPolicy` is an [AWS managed policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies).

## Using this policy
<a name="AIDevOpsAgentActionsPolicy-how-to-use"></a>

You can attach `AIDevOpsAgentActionsPolicy` to your users, groups, and roles.

## Policy details
<a name="AIDevOpsAgentActionsPolicy-details"></a>
+ **Type**: AWS managed policy 
+ **Creation time**: June 23, 2026, 22:27 UTC 
+ **Edited time:** November 30, 2026, 21:37 UTC
+ **ARN**: `arn:aws:iam::aws:policy/AIDevOpsAgentActionsPolicy`

## Policy version
<a name="AIDevOpsAgentActionsPolicy-version"></a>

**Policy version:** v3 (default)

The policy's default version is the version that defines the permissions for the policy. When a user or role with the policy makes a request to access an AWS resource, AWS checks the default version of the policy to determine whether to allow the request. 

## JSON policy document
<a name="AIDevOpsAgentActionsPolicy-json"></a>

```json
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Sid" : "AIDevOpsElevatedAccess",
      "Effect" : "Allow",
      "NotAction" : [
        "account:*",
        "cognito-identity:*",
        "iam:*",
        "identitystore:*",
        "organizations:*",
        "ram:*",
        "rolesanywhere:*",
        "sso:*",
        "sts:*"
      ],
      "Resource" : "*"
    },
    {
      "Sid" : "AIDevOpsElevatedCarveBacks",
      "Effect" : "Allow",
      "Action" : [
        "account:GetAccountInformation",
        "account:GetGovCloudAccountInformation",
        "account:GetPrimaryEmail",
        "account:ListRegions",
        "iam:ListRoles",
        "organizations:DescribeEffectivePolicy",
        "organizations:DescribeOrganization",
        "sts:DecodeAuthorizationMessage"
      ],
      "Resource" : "*"
    },
    {
      "Sid" : "AIDevOpsElevatedCreateInternetMonitorSLR",
      "Effect" : "Allow",
      "Action" : "iam:CreateServiceLinkedRole",
      "Resource" : "arn:aws:iam::*:role/aws-service-role/internetmonitor.amazonaws.com/AWSServiceRoleForInternetMonitor",
      "Condition" : {
        "StringEquals" : {
          "aws:CalledViaLast" : "internetmonitor.amazonaws.com",
          "iam:AWSServiceName" : "internetmonitor.amazonaws.com"
        }
      }
    },
    {
      "Sid" : "AIDevOpsElevatedCreateNetworkFlowMonitorSLR",
      "Effect" : "Allow",
      "Action" : "iam:CreateServiceLinkedRole",
      "Resource" : [
        "arn:aws:iam::*:role/aws-service-role/networkflowmonitor.amazonaws.com/AWSServiceRoleForNetworkFlowMonitor",
        "arn:aws:iam::*:role/aws-service-role/topology.networkflowmonitor.amazonaws.com/AWSServiceRoleForNetworkFlowMonitor_Topology"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:CalledViaLast" : "networkflowmonitor.amazonaws.com",
          "iam:AWSServiceName" : [
            "networkflowmonitor.amazonaws.com",
            "topology.networkflowmonitor.amazonaws.com"
          ]
        }
      }
    },
    {
      "Sid" : "AIDevOpsElevatedCreateNetworkMonitorSLR",
      "Effect" : "Allow",
      "Action" : "iam:CreateServiceLinkedRole",
      "Resource" : "arn:aws:iam::*:role/aws-service-role/networkmonitor.amazonaws.com/AWSServiceRoleForNetworkMonitor",
      "Condition" : {
        "StringEquals" : {
          "aws:CalledViaLast" : "networkmonitor.amazonaws.com",
          "iam:AWSServiceName" : "networkmonitor.amazonaws.com"
        }
      }
    },
    {
      "Sid" : "AIDevOpsElevatedGetNetworkObservabilitySLRs",
      "Effect" : "Allow",
      "Action" : "iam:GetRole",
      "Resource" : [
        "arn:aws:iam::*:role/AWSServiceRoleForNetworkFlowMonitor",
        "arn:aws:iam::*:role/AWSServiceRoleForNetworkFlowMonitor_Topology"
      ]
    }
  ]
}
```

## Learn more
<a name="AIDevOpsAgentActionsPolicy-learn-more"></a>
+ [Create a permission set using AWS managed policies in IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtocreatepermissionset.html) 
+ [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html) 
+ [Understand versioning for IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-versioning.html)
+ [Get started with AWS managed policies and move toward least-privilege permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#bp-use-aws-defined-policies)