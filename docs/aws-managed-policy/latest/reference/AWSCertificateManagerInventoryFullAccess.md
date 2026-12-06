

# AWSCertificateManagerInventoryFullAccess

**Description**: Provides full access to AWS Certificate Manager Inventory and permissions to configure related AWS Organizations and subscription settings.

`AWSCertificateManagerInventoryFullAccess` is an [AWS managed policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies).

## Using this policy
<a name="AWSCertificateManagerInventoryFullAccess-how-to-use"></a>

You can attach `AWSCertificateManagerInventoryFullAccess` to your users, groups, and roles.

## Policy details
<a name="AWSCertificateManagerInventoryFullAccess-details"></a>
+ **Type**: AWS managed policy 
+ **Creation time**: November 29, 2026, 20:37 UTC 
+ **Edited time:** November 29, 2026, 20:37 UTC
+ **ARN**: `arn:aws:iam::aws:policy/AWSCertificateManagerInventoryFullAccess`

## Policy version
<a name="AWSCertificateManagerInventoryFullAccess-version"></a>

**Policy version:** v1 (default)

The policy's default version is the version that defines the permissions for the policy. When a user or role with the policy makes a request to access an AWS resource, AWS checks the default version of the policy to determine whether to allow the request. 

## JSON policy document
<a name="AWSCertificateManagerInventoryFullAccess-json"></a>

```json
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Sid" : "CertificateManagerInventoryFullAccess",
      "Effect" : "Allow",
      "Action" : [
        "acm:DeleteMemberCertificate",
        "acm:DeleteMemberCertificateAuthority",
        "acm:GetInventoryConfiguration",
        "acm:GetInventoryInsights",
        "acm:ListInventoryFindings",
        "acm:ListInventoryRelatedResources",
        "acm:ListInventoryUsages",
        "acm:PutInventoryConfiguration",
        "acm:RenewMemberCertificate",
        "acm:RestoreMemberCertificateAuthority",
        "acm:RevokeMemberCertificate",
        "acm:RevokeMemberIssuedCertificate",
        "acm:SearchInventory",
        "acm:UpdateMemberCertificateAuthority",
        "acm:UpdateMemberCertificateOptions"
      ],
      "Resource" : "*"
    },
    {
      "Sid" : "CreateCertificateManagerInventoryServiceLinkedRole",
      "Effect" : "Allow",
      "Action" : "iam:CreateServiceLinkedRole",
      "Resource" : "arn:aws:iam::*:role/aws-service-role/inventory.acm.amazonaws.com/AWSServiceRoleForCertificateManagerInventory",
      "Condition" : {
        "StringEquals" : {
          "iam:AWSServiceName" : "inventory.acm.amazonaws.com"
        }
      }
    },
    {
      "Sid" : "CreateCertificateManagerOrganizationManagementServiceLinkedRole",
      "Effect" : "Allow",
      "Action" : "iam:CreateServiceLinkedRole",
      "Resource" : "arn:aws:iam::*:role/aws-service-role/management.acm.amazonaws.com/AWSServiceRoleForCertificateManagerOrganizationManagement",
      "Condition" : {
        "StringEquals" : {
          "iam:AWSServiceName" : "management.acm.amazonaws.com"
        }
      }
    },
    {
      "Sid" : "ReadOrganization",
      "Effect" : "Allow",
      "Action" : [
        "organizations:DescribeAccount",
        "organizations:DescribeOrganization",
        "organizations:DescribeOrganizationalUnit",
        "organizations:ListAccounts",
        "organizations:ListAccountsForParent",
        "organizations:ListAWSServiceAccessForOrganization",
        "organizations:ListDelegatedAdministrators",
        "organizations:ListOrganizationalUnitsForParent",
        "organizations:ListRoots"
      ],
      "Resource" : "*"
    },
    {
      "Sid" : "ManageCertificateManagerTrustedAccess",
      "Effect" : "Allow",
      "Action" : "organizations:EnableAWSServiceAccess",
      "Resource" : "*",
      "Condition" : {
        "StringEquals" : {
          "organizations:ServicePrincipal" : "inventory.acm.amazonaws.com"
        }
      }
    },
    {
      "Sid" : "ManageCertificateManagerDelegatedAdministrator",
      "Effect" : "Allow",
      "Action" : [
        "organizations:RegisterDelegatedAdministrator",
        "organizations:DeregisterDelegatedAdministrator"
      ],
      "Resource" : "arn:aws:organizations::*:account/o-*/*",
      "Condition" : {
        "StringEquals" : {
          "organizations:ServicePrincipal" : "inventory.acm.amazonaws.com"
        }
      }
    },
    {
      "Sid" : "ManageCertificateManagerInventoryTier",
      "Effect" : "Allow",
      "Action" : [
        "user-subscriptions:CreateClaim",
        "user-subscriptions:DeleteClaim",
        "user-subscriptions:ListApplicationClaims",
        "user-subscriptions:UpdateClaim"
      ],
      "Resource" : "*",
      "Condition" : {
        "ForAnyValue:StringEquals" : {
          "aws:CalledVia" : "inventory.acm.amazonaws.com"
        }
      }
    }
  ]
}
```

## Learn more
<a name="AWSCertificateManagerInventoryFullAccess-learn-more"></a>
+ [Create a permission set using AWS managed policies in IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtocreatepermissionset.html) 
+ [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html) 
+ [Understand versioning for IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-versioning.html)
+ [Get started with AWS managed policies and move toward least-privilege permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#bp-use-aws-defined-policies)