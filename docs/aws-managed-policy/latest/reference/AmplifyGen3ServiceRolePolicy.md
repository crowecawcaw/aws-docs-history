

# AmplifyGen3ServiceRolePolicy

**Description**: Allows Amplify Gen 3 to call AWS services on your behalf.

`AmplifyGen3ServiceRolePolicy` is an [AWS managed policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies).

## Using this policy
<a name="AmplifyGen3ServiceRolePolicy-how-to-use"></a>

You can attach `AmplifyGen3ServiceRolePolicy` to your users, groups, and roles.

## Policy details
<a name="AmplifyGen3ServiceRolePolicy-details"></a>
+ **Type**: Service role policy 
+ **Creation time**: November 25, 2026, 18:57 UTC 
+ **Edited time:** November 27, 2026, 05:17 UTC
+ **ARN**: `arn:aws:iam::aws:policy/service-role/AmplifyGen3ServiceRolePolicy`

## Policy version
<a name="AmplifyGen3ServiceRolePolicy-version"></a>

**Policy version:** v2 (default)

The policy's default version is the version that defines the permissions for the policy. When a user or role with the policy makes a request to access an AWS resource, AWS checks the default version of the policy to determine whether to allow the request. 

## JSON policy document
<a name="AmplifyGen3ServiceRolePolicy-json"></a>

```json
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Sid" : "S3BucketValidation",
      "Effect" : "Allow",
      "Action" : [
        "s3:ListBucket"
      ],
      "Resource" : "arn:aws:s3:::*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "DsqlClusterValidation",
      "Effect" : "Allow",
      "Action" : [
        "dsql:GetCluster"
      ],
      "Resource" : "arn:aws:dsql:*:*:cluster/*"
    },
    {
      "Sid" : "BedrockModelDiscovery",
      "Effect" : "Allow",
      "Action" : [
        "bedrock:ListFoundationModels",
        "bedrock:ListInferenceProfiles"
      ],
      "Resource" : "*"
    },
    {
      "Sid" : "BedrockInferenceProfileRead",
      "Effect" : "Allow",
      "Action" : [
        "bedrock:GetInferenceProfile"
      ],
      "Resource" : "arn:aws:bedrock:*:*:inference-profile/*"
    },
    {
      "Sid" : "LogGroupProvisioning",
      "Effect" : "Allow",
      "Action" : [
        "logs:CreateLogGroup",
        "logs:PutRetentionPolicy"
      ],
      "Resource" : "arn:aws:logs:*:*:log-group:/aws/amplifygen3/*"
    },
    {
      "Sid" : "LogDeliveryManagement",
      "Effect" : "Allow",
      "Action" : [
        "logs:PutDeliverySource",
        "logs:PutDeliveryDestination",
        "logs:CreateDelivery",
        "logs:DeleteDelivery",
        "logs:DeleteDeliverySource",
        "logs:DeleteDeliveryDestination"
      ],
      "Resource" : [
        "arn:aws:logs:*:*:delivery:*",
        "arn:aws:logs:*:*:delivery-source:*",
        "arn:aws:logs:*:*:delivery-destination:*"
      ]
    },
    {
      "Sid" : "LogGroupResourcePolicyManagement",
      "Effect" : "Allow",
      "Action" : [
        "logs:DescribeLogGroups",
        "logs:DescribeResourcePolicies",
        "logs:PutResourcePolicy"
      ],
      "Resource" : "*"
    },
    {
      "Sid" : "VendedLogDelivery",
      "Effect" : "Allow",
      "Action" : [
        "amplifygen3:AllowVendedLogDeliveryForResource"
      ],
      "Resource" : "*"
    },
    {
      "Sid" : "LogDeliveryDescribe",
      "Effect" : "Allow",
      "Action" : [
        "logs:DescribeDeliveries"
      ],
      "Resource" : "*"
    },
    {
      "Sid" : "GitTriggeredDeployment",
      "Effect" : "Allow",
      "Action" : [
        "amplifygen3:CreateDeployment"
      ],
      "Resource" : "arn:aws:amplifygen3:*:*:app/*/environment/*"
    },
    {
      "Sid" : "IdcDiscovery",
      "Effect" : "Allow",
      "Action" : [
        "sso:ListInstances",
        "sso:DescribeInstance"
      ],
      "Resource" : "*"
    },
    {
      "Sid" : "IdcApplicationProvisioning",
      "Effect" : "Allow",
      "Action" : [
        "sso:CreateApplication"
      ],
      "Resource" : [
        "arn:aws:sso::*:application/*",
        "arn:aws:sso:::instance/*",
        "arn:aws:sso::aws:applicationProvider/amplifygen3"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:RequestTag/ManagedByAmplifyGen3" : "true"
        },
        "ForAllValues:StringEquals" : {
          "aws:TagKeys" : [
            "ManagedByAmplifyGen3"
          ]
        }
      }
    },
    {
      "Sid" : "IdcApplicationTagOnCreate",
      "Effect" : "Allow",
      "Action" : [
        "sso:TagResource"
      ],
      "Resource" : [
        "arn:aws:sso:::instance/*",
        "arn:aws:sso::aws:applicationProvider/amplifygen3"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:RequestTag/ManagedByAmplifyGen3" : "true"
        },
        "ForAllValues:StringEquals" : {
          "aws:TagKeys" : [
            "ManagedByAmplifyGen3"
          ]
        }
      }
    },
    {
      "Sid" : "IdcApplicationTagManagement",
      "Effect" : "Allow",
      "Action" : [
        "sso:TagResource"
      ],
      "Resource" : "arn:aws:sso::*:application/*",
      "Condition" : {
        "StringEquals" : {
          "aws:RequestTag/ManagedByAmplifyGen3" : "true",
          "aws:ResourceTag/ManagedByAmplifyGen3" : "true"
        },
        "ForAllValues:StringEquals" : {
          "aws:TagKeys" : [
            "ManagedByAmplifyGen3"
          ]
        }
      }
    },
    {
      "Sid" : "IdcApplicationConfigurationSameAccount",
      "Effect" : "Allow",
      "Action" : [
        "sso:PutApplicationAssignmentConfiguration",
        "sso:PutApplicationGrant",
        "sso:PutApplicationAuthenticationMethod",
        "sso:CreateApplicationAssignment",
        "sso:DeleteApplication"
      ],
      "Resource" : "arn:aws:sso::*:application/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "aws:ResourceTag/ManagedByAmplifyGen3" : "true"
        }
      }
    },
    {
      "Sid" : "IdcApplicationConfigurationSameOrganization",
      "Effect" : "Allow",
      "Action" : [
        "sso:PutApplicationAssignmentConfiguration",
        "sso:PutApplicationGrant",
        "sso:PutApplicationAuthenticationMethod",
        "sso:CreateApplicationAssignment",
        "sso:DeleteApplication"
      ],
      "Resource" : "arn:aws:sso::*:application/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceOrgID" : "${aws:PrincipalOrgID}",
          "aws:ResourceTag/ManagedByAmplifyGen3" : "true"
        }
      }
    },
    {
      "Sid" : "IdcAdminGroupResolution",
      "Effect" : "Allow",
      "Action" : [
        "identitystore:GetGroupId"
      ],
      "Resource" : [
        "arn:aws:identitystore::*:identitystore/*",
        "arn:aws:identitystore:::group/*"
      ]
    },
    {
      "Sid" : "Route53HostedZoneDiscoveryAndCreation",
      "Effect" : "Allow",
      "Action" : [
        "route53:ListHostedZonesByName",
        "route53:CreateHostedZone"
      ],
      "Resource" : "*"
    },
    {
      "Sid" : "Route53HostedZoneRead",
      "Effect" : "Allow",
      "Action" : [
        "route53:GetHostedZone",
        "route53:ListResourceRecordSets"
      ],
      "Resource" : "arn:aws:route53:::hostedzone/*"
    },
    {
      "Sid" : "Route53RecordManagement",
      "Effect" : "Allow",
      "Action" : [
        "route53:ChangeResourceRecordSets"
      ],
      "Resource" : "arn:aws:route53:::hostedzone/*",
      "Condition" : {
        "ForAllValues:StringEquals" : {
          "route53:ChangeResourceRecordSetsRecordTypes" : [
            "A",
            "AAAA",
            "CNAME",
            "TXT"
          ]
        }
      }
    }
  ]
}
```

## Learn more
<a name="AmplifyGen3ServiceRolePolicy-learn-more"></a>
+ [Create a permission set using AWS managed policies in IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtocreatepermissionset.html) 
+ [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html) 
+ [Understand versioning for IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-versioning.html)
+ [Get started with AWS managed policies and move toward least-privilege permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#bp-use-aws-defined-policies)