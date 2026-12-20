

# AWSMarketplaceStorefrontBuyerServiceRolePolicy

**Description**: Provides AWS Marketplace Storefront access to manage your AWS Marketplace procurement and software spend on your behalf, including managing your AWS Marketplace resources, purchasing products, reading your billing data and resource inventory, and exporting your cost data.

`AWSMarketplaceStorefrontBuyerServiceRolePolicy` is an [AWS managed policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies).

## Using this policy
<a name="AWSMarketplaceStorefrontBuyerServiceRolePolicy-how-to-use"></a>

This policy is attached to a service-linked role that allows the service to perform actions on your behalf. You cannot attach this policy to your users, groups, or roles.

## Policy details
<a name="AWSMarketplaceStorefrontBuyerServiceRolePolicy-details"></a>
+ **Type**: Service-linked role policy 
+ **Creation time**: December 15, 2026, 19:07 UTC 
+ **Edited time:** December 15, 2026, 19:07 UTC
+ **ARN**: `arn:aws:iam::aws:policy/aws-service-role/AWSMarketplaceStorefrontBuyerServiceRolePolicy`

## Policy version
<a name="AWSMarketplaceStorefrontBuyerServiceRolePolicy-version"></a>

**Policy version:** v1 (default)

The policy's default version is the version that defines the permissions for the policy. When a user or role with the policy makes a request to access an AWS resource, AWS checks the default version of the policy to determine whether to allow the request. 

## JSON policy document
<a name="AWSMarketplaceStorefrontBuyerServiceRolePolicy-json"></a>

```json
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Sid" : "BuyerAgreementRead",
      "Effect" : "Allow",
      "Action" : [
        "aws-marketplace:DescribeAgreement",
        "aws-marketplace:GetAgreementTerms",
        "aws-marketplace:SearchAgreements"
      ],
      "Resource" : "*",
      "Condition" : {
        "StringEquals" : {
          "aws-marketplace:PartyType" : "Acceptor"
        }
      }
    },
    {
      "Sid" : "BuyerAgreementWrite",
      "Effect" : "Allow",
      "Action" : [
        "aws-marketplace:CreateAgreementRequest",
        "aws-marketplace:AcceptAgreementRequest",
        "aws-marketplace:UpdatePurchaseOrders",
        "aws-marketplace:GetAgreementRequest",
        "aws-marketplace:GetAgreementRequestApprovalPlans",
        "aws-marketplace:StartAgreementApprovals",
        "aws-marketplace:GetAgreementApproval"
      ],
      "Resource" : "*",
      "Condition" : {
        "ForAllValues:StringEquals" : {
          "aws-marketplace:AgreementType" : [
            "PurchaseAgreement"
          ]
        },
        "Null" : {
          "aws-marketplace:AgreementType" : "false"
        },
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "BuyerManagedRuleWrite",
      "Effect" : "Allow",
      "Action" : [
        "events:PutRule",
        "events:PutTargets",
        "events:RemoveTargets",
        "events:DeleteRule"
      ],
      "Resource" : [
        "arn:aws:events:*:*:rule/AWSMarketplaceStorefront-BuyerAgreementEvents",
        "arn:aws:events:*:*:rule/AWSMarketplaceStorefront-BuyerDiscoveryEvents",
        "arn:aws:events:*:*:rule/AWSMarketplaceStorefront-BuyerPrivateMarketplaceEvents"
      ],
      "Condition" : {
        "StringEquals" : {
          "events:creatorAccount" : "${aws:PrincipalAccount}",
          "events:ManagedBy" : "storefront.marketplace.amazonaws.com"
        }
      }
    },
    {
      "Sid" : "BuyerManagedRuleRead",
      "Effect" : "Allow",
      "Action" : [
        "events:DescribeRule",
        "events:ListTargetsByRule"
      ],
      "Resource" : [
        "arn:aws:events:*:*:rule/AWSMarketplaceStorefront-BuyerAgreementEvents",
        "arn:aws:events:*:*:rule/AWSMarketplaceStorefront-BuyerDiscoveryEvents",
        "arn:aws:events:*:*:rule/AWSMarketplaceStorefront-BuyerPrivateMarketplaceEvents"
      ],
      "Condition" : {
        "StringEquals" : {
          "events:creatorAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "BuyerDiscoveryRead",
      "Effect" : "Allow",
      "Action" : [
        "aws-marketplace:GetProduct",
        "aws-marketplace:GetOffer",
        "aws-marketplace:GetOfferTerms",
        "aws-marketplace:GetOfferSet",
        "aws-marketplace:ListPurchaseOptions"
      ],
      "Resource" : [
        "arn:aws:aws-marketplace:::catalog/AWSMarketplace*/product/*",
        "arn:aws:aws-marketplace:::catalog/AWSMarketplace*/offer/*",
        "arn:aws:aws-marketplace:::catalog/AWSMarketplace*/offerSet/*",
        "arn:aws:aws-marketplace:::catalog/AWSMarketplace*/purchaseOption/*"
      ]
    },
    {
      "Sid" : "PrivateMarketplaceEntityList",
      "Effect" : "Allow",
      "Action" : [
        "aws-marketplace:ListEntities"
      ],
      "Resource" : "*"
    },
    {
      "Sid" : "PrivateMarketplaceChangeSetRead",
      "Effect" : "Allow",
      "Action" : [
        "aws-marketplace:DescribeChangeSet"
      ],
      "Resource" : "arn:aws:aws-marketplace:*:*:AWSMarketplace/ChangeSet/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "PrivateMarketplaceEntityRead",
      "Effect" : "Allow",
      "Action" : [
        "aws-marketplace:DescribeEntity"
      ],
      "Resource" : [
        "arn:aws:aws-marketplace:*:*:AWSMarketplace/Experience/*",
        "arn:aws:aws-marketplace:*:*:AWSMarketplace/Audience/*",
        "arn:aws:aws-marketplace:*:*:AWSMarketplace/BrandingSettings/*",
        "arn:aws:aws-marketplace:*:*:AWSMarketplace/ProcurementPolicy/*"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "PrivateMarketplaceOrgSharedEntityRead",
      "Effect" : "Allow",
      "Action" : [
        "aws-marketplace:DescribeEntity"
      ],
      "Resource" : [
        "arn:aws:aws-marketplace:*:*:AWSMarketplace/Experience/*",
        "arn:aws:aws-marketplace:*:*:AWSMarketplace/Audience/*",
        "arn:aws:aws-marketplace:*:*:AWSMarketplace/BrandingSettings/*",
        "arn:aws:aws-marketplace:*:*:AWSMarketplace/ProcurementPolicy/*"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceOrgID" : "${aws:PrincipalOrgID}"
        }
      }
    },
    {
      "Sid" : "PrivateMarketplaceChangeSetWrite",
      "Effect" : "Allow",
      "Action" : "aws-marketplace:StartChangeSet",
      "Resource" : [
        "arn:aws:aws-marketplace:*:*:AWSMarketplace/Experience/*",
        "arn:aws:aws-marketplace:*:*:AWSMarketplace/ChangeSet/*"
      ],
      "Condition" : {
        "StringEquals" : {
          "catalog:ChangeType" : [
            "CreateExperience",
            "UpdateExperience",
            "RestrictExperience",
            "ReviveExperience",
            "AssociateAudience",
            "DisassociateAudience",
            "AllowProductProcurement",
            "DenyProductProcurement",
            "CreateProcurementPolicy",
            "UpdateProcurementPolicy",
            "CreateBrandingSettings",
            "UpdateBrandingSettings"
          ],
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "BillingConnectorExportCreate",
      "Effect" : "Allow",
      "Action" : "bcm-data-exports:CreateExport",
      "Resource" : [
        "arn:aws:bcm-data-exports:*:*:export/*",
        "arn:aws:bcm-data-exports:*:*:table/COST_AND_USAGE_REPORT",
        "arn:aws:billing::*:billingview/*"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "BillingConnectorExportUpdate",
      "Effect" : "Allow",
      "Action" : "bcm-data-exports:UpdateExport",
      "Resource" : [
        "arn:aws:bcm-data-exports:*:*:export/awsmarketplacestorefront-cur*",
        "arn:aws:bcm-data-exports:*:*:table/COST_AND_USAGE_REPORT",
        "arn:aws:billing::*:billingview/*"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "BillingConnectorExportReadDelete",
      "Effect" : "Allow",
      "Action" : [
        "bcm-data-exports:GetExport",
        "bcm-data-exports:DeleteExport"
      ],
      "Resource" : "arn:aws:bcm-data-exports:*:*:export/awsmarketplacestorefront-cur*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "BillingConnectorExportTableRead",
      "Effect" : "Allow",
      "Action" : "bcm-data-exports:GetTable",
      "Resource" : "arn:aws:bcm-data-exports:*:*:table/COST_AND_USAGE_REPORT",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "BillingConnectorSameAccount",
      "Effect" : "Allow",
      "Action" : [
        "cur:PutReportDefinition",
        "ce:GetCostAndUsage",
        "organizations:DescribeOrganization",
        "organizations:ListAccounts",
        "ecs:ListClusters",
        "ecs:ListTasks",
        "eks:ListClusters",
        "ecs:DescribeTaskDefinition",
        "bcm-data-exports:ListExports",
        "ce:ListCostAllocationTags",
        "ec2:DescribeInstances",
        "ec2:DescribeVolumes",
        "ec2:DescribeSnapshots"
      ],
      "Resource" : "*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "BillingConnectorECSInventoryRead",
      "Effect" : "Allow",
      "Action" : [
        "ecs:DescribeTasks",
        "ecs:DescribeContainerInstances"
      ],
      "Resource" : [
        "arn:aws:ecs:*:*:task/*",
        "arn:aws:ecs:*:*:container-instance/*"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "BillingConnectorEKSAddonRead",
      "Effect" : "Allow",
      "Action" : [
        "eks:ListAddons",
        "eks:DescribeAddon"
      ],
      "Resource" : [
        "arn:aws:eks:*:*:cluster/*",
        "arn:aws:eks:*:*:addon/*/*/*"
      ],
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
<a name="AWSMarketplaceStorefrontBuyerServiceRolePolicy-learn-more"></a>
+ [Understand versioning for IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-versioning.html)
+ [Get started with AWS managed policies and move toward least-privilege permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#bp-use-aws-defined-policies)