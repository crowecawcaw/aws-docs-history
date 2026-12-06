

# AWSCertificateManagerInventoryReadOnlyAccess

**Description**: Provides read-only access to AWS Certificate Manager Inventory and related AWS Organizations information.

`AWSCertificateManagerInventoryReadOnlyAccess` is an [AWS managed policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies).

## Using this policy
<a name="AWSCertificateManagerInventoryReadOnlyAccess-how-to-use"></a>

You can attach `AWSCertificateManagerInventoryReadOnlyAccess` to your users, groups, and roles.

## Policy details
<a name="AWSCertificateManagerInventoryReadOnlyAccess-details"></a>
+ **Type**: AWS managed policy 
+ **Creation time**: November 29, 2026, 20:27 UTC 
+ **Edited time:** November 29, 2026, 20:27 UTC
+ **ARN**: `arn:aws:iam::aws:policy/AWSCertificateManagerInventoryReadOnlyAccess`

## Policy version
<a name="AWSCertificateManagerInventoryReadOnlyAccess-version"></a>

**Policy version:** v1 (default)

The policy's default version is the version that defines the permissions for the policy. When a user or role with the policy makes a request to access an AWS resource, AWS checks the default version of the policy to determine whether to allow the request. 

## JSON policy document
<a name="AWSCertificateManagerInventoryReadOnlyAccess-json"></a>

```json
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Sid" : "CertificateManagerInventoryReadOnly",
      "Effect" : "Allow",
      "Action" : [
        "acm:GetInventoryConfiguration",
        "acm:GetInventoryInsights",
        "acm:ListInventoryFindings",
        "acm:ListInventoryRelatedResources",
        "acm:ListInventoryUsages",
        "acm:SearchInventory"
      ],
      "Resource" : "*"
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
    }
  ]
}
```

## Learn more
<a name="AWSCertificateManagerInventoryReadOnlyAccess-learn-more"></a>
+ [Create a permission set using AWS managed policies in IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtocreatepermissionset.html) 
+ [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html) 
+ [Understand versioning for IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-versioning.html)
+ [Get started with AWS managed policies and move toward least-privilege permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#bp-use-aws-defined-policies)