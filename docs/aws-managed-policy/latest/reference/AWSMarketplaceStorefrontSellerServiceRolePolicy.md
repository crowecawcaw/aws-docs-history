

# AWSMarketplaceStorefrontSellerServiceRolePolicy

**Description**: Provides AWS Marketplace Storefront access to manage your selling and co-selling activity on your behalf, including managing your AWS Marketplace and AWS Partner Central resources.

`AWSMarketplaceStorefrontSellerServiceRolePolicy` is an [AWS managed policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies).

## Using this policy
<a name="AWSMarketplaceStorefrontSellerServiceRolePolicy-how-to-use"></a>

This policy is attached to a service-linked role that allows the service to perform actions on your behalf. You cannot attach this policy to your users, groups, or roles.

## Policy details
<a name="AWSMarketplaceStorefrontSellerServiceRolePolicy-details"></a>
+ **Type**: Service-linked role policy 
+ **Creation time**: December 17, 2026, 14:41 UTC 
+ **Edited time:** December 17, 2026, 14:41 UTC
+ **ARN**: `arn:aws:iam::aws:policy/aws-service-role/AWSMarketplaceStorefrontSellerServiceRolePolicy`

## Policy version
<a name="AWSMarketplaceStorefrontSellerServiceRolePolicy-version"></a>

**Policy version:** v1 (default)

The policy's default version is the version that defines the permissions for the policy. When a user or role with the policy makes a request to access an AWS resource, AWS checks the default version of the policy to determine whether to allow the request. 

## JSON policy document
<a name="AWSMarketplaceStorefrontSellerServiceRolePolicy-json"></a>

```json
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Sid" : "SellerActionsWithNoResourceType",
      "Effect" : "Allow",
      "Action" : [
        "aws-marketplace:ListEntities",
        "aws-marketplace:ListChangeSets",
        "aws-marketplace:GetEntitlements",
        "aws-marketplace:BatchMeterUsage",
        "aws-marketplace:ResolveCustomer",
        "aws-marketplace:MeterUsage",
        "invoicing:ListInvoiceSummaries",
        "invoicing:GetInvoicePDF"
      ],
      "Resource" : "*"
    },
    {
      "Sid" : "SellerCatalogAccess",
      "Effect" : "Allow",
      "Action" : [
        "aws-marketplace:DescribeEntity",
        "aws-marketplace:DescribeChangeSet",
        "aws-marketplace:StartChangeSet"
      ],
      "Resource" : "arn:aws:aws-marketplace:*:*:AWSMarketplace*/*"
    },
    {
      "Sid" : "SellerAgreementRead",
      "Effect" : "Allow",
      "Action" : [
        "aws-marketplace:SearchAgreements",
        "aws-marketplace:DescribeAgreement",
        "aws-marketplace:GetAgreementTerms"
      ],
      "Resource" : "*",
      "Condition" : {
        "StringEquals" : {
          "aws-marketplace:PartyType" : "Proposer"
        },
        "ForAllValues:StringEquals" : {
          "aws-marketplace:AgreementType" : [
            "PurchaseAgreement"
          ]
        }
      }
    },
    {
      "Sid" : "SellerDiscoveryRead",
      "Effect" : "Allow",
      "Action" : [
        "aws-marketplace:GetListing",
        "aws-marketplace:GetProduct",
        "aws-marketplace:GetOffer",
        "aws-marketplace:GetOfferTerms",
        "aws-marketplace:SearchListings",
        "aws-marketplace:ListPurchaseOptions"
      ],
      "Resource" : [
        "arn:aws:aws-marketplace:::catalog/AWSMarketplace*/product/*",
        "arn:aws:aws-marketplace:::catalog/AWSMarketplace*/listing/*",
        "arn:aws:aws-marketplace:::catalog/AWSMarketplace*/offer/*",
        "arn:aws:aws-marketplace:::catalog/AWSMarketplace*/purchaseOption/*"
      ]
    },
    {
      "Sid" : "SellerNotificationTopicSubscribe",
      "Effect" : "Allow",
      "Action" : [
        "sns:Subscribe",
        "sns:ConfirmSubscription"
      ],
      "Resource" : "arn:aws:sns:*:*:aws-mp-*"
    },
    {
      "Sid" : "SellerManagedRuleWrite",
      "Effect" : "Allow",
      "Action" : [
        "events:PutRule",
        "events:PutTargets",
        "events:RemoveTargets",
        "events:DeleteRule"
      ],
      "Resource" : [
        "arn:aws:events:*:*:rule/AWSMarketplaceStorefront-SellerCatalogEvents",
        "arn:aws:events:*:*:rule/AWSMarketplaceStorefront-SellerAgreementEvents",
        "arn:aws:events:*:*:rule/AWSMarketplaceStorefront-SellerPartnerCentralEvents"
      ],
      "Condition" : {
        "StringEquals" : {
          "events:creatorAccount" : "${aws:PrincipalAccount}",
          "events:ManagedBy" : "storefront.marketplace.amazonaws.com"
        }
      }
    },
    {
      "Sid" : "SellerManagedRuleRead",
      "Effect" : "Allow",
      "Action" : [
        "events:DescribeRule",
        "events:ListTargetsByRule"
      ],
      "Resource" : [
        "arn:aws:events:*:*:rule/AWSMarketplaceStorefront-SellerCatalogEvents",
        "arn:aws:events:*:*:rule/AWSMarketplaceStorefront-SellerAgreementEvents",
        "arn:aws:events:*:*:rule/AWSMarketplaceStorefront-SellerPartnerCentralEvents"
      ],
      "Condition" : {
        "StringEquals" : {
          "events:creatorAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "SellerDataFeedBucketRead",
      "Effect" : "Allow",
      "Action" : [
        "s3:ListBucket",
        "s3:GetObject"
      ],
      "Resource" : [
        "arn:aws:s3:::feenix-df-s3-*",
        "arn:aws:s3:::feenix-df-s3-*/*",
        "arn:aws:s3:::awsstorefront-df-s3-${aws:PrincipalAccount}",
        "arn:aws:s3:::awsstorefront-df-s3-${aws:PrincipalAccount}/*"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "SellerDataFeedLegacyDecrypt",
      "Effect" : "Allow",
      "Action" : [
        "kms:Decrypt"
      ],
      "Resource" : "arn:aws:kms:*:*:key/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        },
        "StringLike" : {
          "kms:ViaService" : "s3.*.amazonaws.com",
          "kms:EncryptionContext:aws:s3:arn" : "arn:aws:s3:::feenix-df-s3-*"
        }
      }
    },
    {
      "Sid" : "SellerDataFeedDecrypt",
      "Effect" : "Allow",
      "Action" : [
        "kms:Decrypt"
      ],
      "Resource" : "arn:aws:kms:*:*:key/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        },
        "StringLike" : {
          "kms:ViaService" : "s3.*.amazonaws.com",
          "kms:EncryptionContext:aws:s3:arn" : [
            "arn:aws:s3:::awsstorefront-df-s3-${aws:PrincipalAccount}",
            "arn:aws:s3:::awsstorefront-df-s3-${aws:PrincipalAccount}/*"
          ]
        }
      }
    },
    {
      "Sid" : "SellerDataFeedBucketSetup",
      "Effect" : "Allow",
      "Action" : [
        "s3:CreateBucket",
        "s3:PutEncryptionConfiguration",
        "s3:PutBucketVersioning",
        "s3:PutBucketPolicy"
      ],
      "Resource" : "arn:aws:s3:::awsstorefront-df-s3-${aws:PrincipalAccount}",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "SellerDataFeedKeyCreate",
      "Effect" : "Allow",
      "Action" : [
        "kms:CreateKey"
      ],
      "Resource" : "*",
      "Condition" : {
        "StringEquals" : {
          "aws:RequestTag/AWSMarketplaceStorefrontManaged" : "true"
        },
        "ForAllValues:StringEquals" : {
          "aws:TagKeys" : [
            "AWSMarketplaceStorefrontManaged"
          ]
        }
      }
    },
    {
      "Sid" : "SellerDataFeedKeyAlias",
      "Effect" : "Allow",
      "Action" : [
        "kms:CreateAlias"
      ],
      "Resource" : "arn:aws:kms:*:*:alias/AWSMarketplaceDataFeeds-awsstorefront-df-s3-${aws:PrincipalAccount}"
    },
    {
      "Sid" : "SellerDataFeedKeyAliasTarget",
      "Effect" : "Allow",
      "Action" : [
        "kms:CreateAlias"
      ],
      "Resource" : "arn:aws:kms:*:*:key/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "aws:ResourceTag/AWSMarketplaceStorefrontManaged" : "true"
        }
      }
    },
    {
      "Sid" : "SellerDataFeedKeyTag",
      "Effect" : "Allow",
      "Action" : [
        "kms:TagResource"
      ],
      "Resource" : "arn:aws:kms:*:*:key/*",
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}",
          "aws:RequestTag/AWSMarketplaceStorefrontManaged" : "true",
          "aws:ResourceTag/AWSMarketplaceStorefrontManaged" : "true"
        },
        "ForAllValues:StringEquals" : {
          "aws:TagKeys" : [
            "AWSMarketplaceStorefrontManaged"
          ]
        }
      }
    },
    {
      "Sid" : "PartnerCentralOpportunityAndInvitation",
      "Effect" : "Allow",
      "Action" : [
        "partnercentral:ListOpportunities",
        "partnercentral:ListEngagementFromOpportunityTasks",
        "partnercentral:ListSolutions",
        "partnercentral:CreateOpportunity",
        "partnercentral:GetOpportunity",
        "partnercentral:GetAwsOpportunitySummary",
        "partnercentral:UpdateOpportunity"
      ],
      "Resource" : "*",
      "Condition" : {
        "StringEquals" : {
          "partnercentral:Catalog" : [
            "AWS",
            "Sandbox"
          ]
        }
      }
    },
    {
      "Sid" : "PartnerCentralOpportunityLink",
      "Effect" : "Allow",
      "Action" : [
        "partnercentral:AssociateOpportunity",
        "partnercentral:DisassociateOpportunity"
      ],
      "Resource" : "*",
      "Condition" : {
        "StringEquals" : {
          "partnercentral:Catalog" : [
            "AWS",
            "Sandbox"
          ]
        }
      }
    },
    {
      "Sid" : "PartnerCentralEngagementTask",
      "Effect" : "Allow",
      "Action" : [
        "partnercentral:StartEngagementFromOpportunityTask",
        "partnercentral:CreateEngagement",
        "partnercentral:SubmitOpportunity",
        "partnercentral:CreateResourceSnapshotJob",
        "partnercentral:StartResourceSnapshotJob",
        "partnercentral:CreateResourceSnapshot"
      ],
      "Resource" : "*",
      "Condition" : {
        "StringEquals" : {
          "partnercentral:Catalog" : [
            "AWS",
            "Sandbox"
          ],
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "PartnerCentralEngagementTaskViaService",
      "Effect" : "Allow",
      "Action" : [
        "partnercentral:CreateEngagementInvitation",
        "partnercentral:GetEngagement"
      ],
      "Resource" : "*",
      "Condition" : {
        "StringEquals" : {
          "partnercentral:Catalog" : [
            "AWS",
            "Sandbox"
          ]
        },
        "Bool" : {
          "aws:ViaAWSService" : "true"
        }
      }
    }
  ]
}
```

## Learn more
<a name="AWSMarketplaceStorefrontSellerServiceRolePolicy-learn-more"></a>
+ [Understand versioning for IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-versioning.html)
+ [Get started with AWS managed policies and move toward least-privilege permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#bp-use-aws-defined-policies)