

# Policies and permissions for AWS Marketplace sellers

 AWS Marketplace provides a set of managed policies for use with AWS Partner Central. In addition, you can use individual permissions to create your own AWS Identity and Access Management (IAM) policy.

You can also provide fine-grained access to AWS Partner Central for the **Settings**, **File Upload**, and **Insights** tabs. For permissions to use the AWS Partner Central and Marketplace Support page, see [Example 6: Permissions to use the Support page](#example-support-page). Fine-grained access enables you to do the following:
+ Grant other people permission to administer and use resources in your AWS account without sharing your password or access key.
+ Grant granular permissions to multiple people for various resources. For example, you might allow some users access to view the **Settings** tab in AWS Partner Central. For other users, you might allow access to edit in the **Settings** tab.

**Note**  
For more information about policies and permissions in AWS Data Exchange for data products, see [Identity and Access Management in AWS Data Exchange](https://docs.aws.amazon.com/data-exchange/latest/userguide/auth-access.html) in the *AWS Data Exchange User Guide*.  
For more information about policies and permissions for AWS Marketplace buyers, see [ Controlling access to AWS Marketplace subscriptions](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-iam-users-groups-policies.html) in the *AWS Marketplace Buyer Guide*.

## Policies for AWS Marketplace sellers
<a name="seller-managed-policies"></a>

You can use the following managed policies to provide users with controlled access to AWS Partner Central:

**`AWSMarketplaceSellerFullAccess`**  
Allows full access to all of the pages in AWS Partner Central and other AWS services, such as Amazon Machine Image (AMI) management.

**`AWSMarketplaceSellerProductsFullAccess`**  
Allows full access to the [Products](https://aws.amazon.com/marketplace/management/products/) pages in AWS Partner Central.

**`AWSMarketplaceSellerProductsReadOnly`**  
Allows read-only access to the [Products](https://aws.amazon.com/marketplace/management/products/) pages in AWS Partner Central.

**Important**  
AWS Marketplace buyers can use managed policies to manage the subscriptions they purchase. The names of the managed policies that you use with AWS Partner Central start with `AWSMarketplaceSeller`. When you search for policies in IAM, make sure to search for policy names that start with `AWSMarketplaceSeller`. For more information about those policies, see the *AWS Managed Policy Reference*.

AWS Marketplace also provides specialized managed policies for specific scenarios. For a full list of AWS managed policies for AWS Marketplace sellers and descriptions of what permissions they provide, see [AWS managed policies for AWS Marketplace sellers](security-iam-awsmanpol.md).

## Permissions for AWS Marketplace sellers
<a name="seller-ammp-permissions"></a>

You can use the following permissions in IAM policies for AWS Partner Central:

**`aws-marketplace-management:PutSellerVerificationDetails`**  
Allows access to start the Know Your Customer (KYC) process.

**`aws-marketplace-management:GetSellerVerificationDetails`**  
Allows access to view the KYC status in AWS Partner Central.

**`aws-marketplace-management:PutBankAccountVerificationDetails`**  
Allows access to start the [bank account verification](https://docs.aws.amazon.com/marketplace/latest/userguide/registration-process.html#completing-bank-account-verification) process.

**`aws-marketplace-management:GetBankAccountVerificationDetails`**  
Allows access to view the bank account verification status in AWS Partner Central.

**`aws-marketplace-management:PutSecondaryUserVerificationDetails`**  
Allows access to add authorized users (previously called secondary users) in AWS Partner Central.

**`aws-marketplace-management:GetSecondaryUserVerificationDetails`**  
Allows access to view the authorized user status in AWS Partner Central. To view the authorized user status, you also need the `aws-marketplace:GetVerification` permission.

**`aws-marketplace:StartVerification`**  
Allows access to submit a business, bank account, or authorized user verification in AWS Partner Central. If you use the `aws-marketplace:VerificationType` condition key for a seller based in South Korea, also allow `BankAccountVerification`, because the South Korea business and bank account verification form also submits the bank account verification.

**`aws-marketplace:GetVerification`**  
Allows access to view the status of a business, bank account, or authorized user verification in AWS Partner Central. If you use the `aws-marketplace:VerificationType` condition key, also allow `BusinessVerification`, because the **Bank account verification** and **Authorized user verification** tabs check the business verification first, and for a seller based in South Korea also allow `BankAccountVerification`, because the South Korea business and bank account verification form checks the bank account verification.

**`aws-marketplace:ListVerifications`**  
Allows access to view the list of verification statuses in AWS Partner Central. If you use the `aws-marketplace:VerificationType` condition key, allow `BusinessVerification`, `BankAccountVerification`, and `AuthorizedUserVerification`, because AWS Partner Central lists all three verification types in one request.

**`aws-marketplace:CreateVerificationEvidence`**  
Allows access to save new verification information in AWS Partner Central.

**`aws-marketplace:UpdateVerificationEvidence`**  
Allows access to update saved verification information in AWS Partner Central.

**`aws-marketplace:GetVerificationEvidence`**  
Allows access to view saved verification information in AWS Partner Central.

**`aws-marketplace:ListVerificationEvidence`**  
Allows access to view the list of saved verification information in AWS Partner Central.

**`aws-marketplace:TagResource`**  
Allows access to add tags to AWS Marketplace resources, such as saved verification information.

**`aws-marketplace:UntagResource`**  
Allows access to remove tags from AWS Marketplace resources, such as saved verification information.

**`aws-marketplace:ListTagsForResource`**  
Allows access to view the tags on AWS Marketplace resources, such as saved verification information.

**`aws-marketplace-management:GetAdditionalSellerNotificationRecipients`**  
Allows access to view email contacts for AWS Marketplace notifications.

**`aws-marketplace-management:PutAdditionalSellerNotificationRecipients`**  
Allows access to update email contacts for AWS Marketplace notifications.

**`tax:PutTaxInterview`**  
Allows access to take the [tax interview](https://docs.aws.amazon.com/marketplace/latest/userguide/registration-process.html#tax-info-for-sellers) in AWS Partner Central.

**`tax:GetTaxInterview`**  
Allows access to view the tax interview status in AWS Partner Central.

**`tax:GetTaxInfoReportingDocument`**  
Allows AWS Marketplace sellers to view and download tax documents (for example, 1099-K forms) from the Tax and invoices page

**`payments:CreatePaymentInstrument`**  
Allows access to add a bank account to AWS Partner Central.

**`payments:GetPaymentInstrument`**  
Allows access to view existing bank accounts in AWS Partner Central.

**`payments:ListPaymentInstruments`**  
Allows access to view the list of existing bank accounts in AWS Partner Central.

**`tax:GetTaxRegistration`**  
Allows access to view your tax registration in AWS Partner Central.

**`tax:ListTaxRegistrations`**  
Allows access to view the list of your tax registrations in AWS Partner Central.

**`support:SearchForCases`**  
Allows access to list and search support cases on the AWS Partner Central and Marketplace Support page and in the support chat.

**`support:DescribeCases`**  
Allows access to view support case details and status.

**`support:DescribeCommunications`**  
Allows access to read support case correspondence.

**`support:CreateCase`**  
Allows access to create an AWS Marketplace support case on the AWS Partner Central and Marketplace Support page.

**`support:AddAttachmentsToSet`**  
Allows access to attach files to a support case.

**`support:AddCommunicationToCase`**  
Allows access to reply to a support case.

**`support:ResolveCase`**  
Allows access to resolve a support case.

**`support-console:*`**  
Allows access to view, reply to, and resolve support cases in AWS Support Center.

**`aws-marketplace-management:viewSupport`**  
You no longer need this legacy action. It gave access to the Customer Support Eligibility page, which AWS Marketplace has removed.

**`aws-marketplace-management:viewReports`**  
Allows access to the [Reports](https://aws.amazon.com/marketplace/management/reports/) page in AWS Partner Central. You can use the Reports page until January 20, 2027. After that, you still need this permission to use the **Set up customer data storage** page for data feeds.

**`aws-marketplace:ListEntities`**  
Allows access to list objects in AWS Partner Central. Required to access the [File Upload](https://aws.amazon.com/marketplace/management/product-load/), [Offers](https://aws.amazon.com/marketplace/management/offers) and [Partners](https://aws.amazon.com/marketplace/management/partners) pages in AWS Partner Central.   
To allow access to view the **Settings** tab, you can use this permission, the `ListEntity` permission, and the following Amazon Resource Name (ARN): `arn:{partition}:{aws-marketplace}:{region}:{account-id}:AWSMarketplace/Seller/{entity-id}`.

**`aws-marketplace:DescribeEntity`**  
Allows access to view details of objects in AWS Partner Central. Required to access the [File Upload](https://aws.amazon.com/marketplace/management/product-load/), [Offers](https://aws.amazon.com/marketplace/management/offers), [Partners](https://aws.amazon.com/marketplace/management/partners), and [Agreements](https://aws.amazon.com/marketplace/management/agreements) pages in AWS Partner Central.   
To allow access to view the **Settings** tab, you can use this permission, the `DescribeEntity` permission, and the following ARN: `arn:{partition}:{aws-marketplace}:{region}:{account-id}:AWSMarketplace/Seller/*`.

**`aws-marketplace:StartChangeSet`**  
Allows access to create product changes in AWS Partner Central. Required to make changes in the [File Upload](https://aws.amazon.com/marketplace/management/product-load/), [Offers](https://aws.amazon.com/marketplace/management/offers), [Partners](https://aws.amazon.com/marketplace/management/partners), and [**Agreements**](private-offers-upgrades-and-renewals.md) pages in AWS Partner Central.   
To allow access to register as a seller in AWS Marketplace, you can use this permission, the `catalog:ChangeType: "CreateSeller"` condition key, and the following ARN: `arn:{partition}:{aws-marketplace}:{region}:{account-id}:AWSMarketplace/Seller/{entity-id}`.  
To allow access to update the seller profile in AWS Marketplace, you can use this permission, the `catalog:ChangeType: "UpdateInformation"` condition key, and the following ARN: `arn:{partition}:{aws-marketplace}:{region}:{account-id}:AWSMarketplace/Seller/{entity-id}`.  
To allow access to update disbursement preferences for Amazon Web Services, you can use this permission, the `catalog:ChangeType: "UpdateDisbursementPreferences"` condition key, and the following ARN: `arn:{partition}:{aws-marketplace}:{region}:{account-id}:AWSMarketplace/Seller/{entity-id}`.

**`aws-marketplace:SearchAgreements`**  
Allows viewing the high-level list of agreements on the [**Agreements**](private-offers-upgrades-and-renewals.md) page, and opportunities between ISVs and channel partners on the [**Partners**](channel-partner-offers.md) page.

**`aws-marketplace:DescribeAgreement`**  
Allows viewing of high-level agreement details on the **Agreements** page, and opportunities between ISVs and channel partners on the **Partners** page.

**`aws-marketplace:GetAgreementTerms`**  
Allows viewing all agreement term details on the **Agreements** page, and opportunities between ISVs and channel partners on the **Partners** page.

**`aws-marketplace:GetSellerDashboard`**  
Allows access to the dashboards on the **Insights** page in AWS Partner Central.

**`aws-marketplace:ListAssessments`**  
Allows access to view a list of assessments pending seller action.

**`aws-marketplace:DescribeAssessment`**  
Allows access to view the details of assessments pending seller action.

**`s3:PutObject`**  
Allows access to upload files in AWS Partner Central. For example, you can upload custom legal terms and other offer documents when you create a private offer or amend an agreement. Use this permission with the following ARN: `arn:aws:s3:::aws-partner-central-marketplace-ephemeral-writeonly-files/{{account-id}}/*`. AWS Marketplace owns this bucket, and you can only upload files to it. The `AWSMarketplaceSellerFullAccess` and `AWSMarketplaceSellerProductsFullAccess` managed policies include this permission.

**Permissions for publishing with the Catalog API.** To create and manage RTB Fabric module, ECR Public, or SSE Connect products programmatically, the identity needs `aws-marketplace:StartChangeSet`, `aws-marketplace:DescribeChangeSet`, `aws-marketplace:ListChangeSets`, `aws-marketplace:CancelChangeSet`, `aws-marketplace:DescribeEntity`, and `aws-marketplace:ListEntities`. To read agreements and report usage, add `aws-marketplace:SearchAgreements`, `aws-marketplace:DescribeAgreement`, `aws-marketplace:GetAgreementTerms`, `aws-marketplace:BatchMeterUsage`, and `aws-marketplace:GetEntitlements`. The `AWSMarketplaceSellerFullAccess` managed policy includes all of these.

**Permissions for DaaS deployment configuration.** To set and check the fulfillment URL for a Data as a Service (DaaS) product with the deployment configuration APIs, the identity needs `aws-marketplace:GetDeploymentConfiguration`, `aws-marketplace:ListDeploymentConfigurationJobs`, `aws-marketplace:StartDeploymentConfigurationJob`, `aws-marketplace:GetDeploymentConfigurationJob`, `aws-marketplace:TagResource`, `aws-marketplace:UntagResource`, and `aws-marketplace:ListTagsForResource`. The `AWSMarketplaceSellerFullAccess` and `AWSMarketplaceFullAccess` managed policies include all of these. To start a deployment configuration job, the identity also needs `aws-marketplace:DescribeEntity`, which the seller managed policies include. For more information, see [Onboarding customers to your DaaS product through AWS Marketplace](daas-product-customer-setup.md).

**Note**  
 To enable a user to access the [Manage Products](https://aws.amazon.com/marketplace/management/products/) page, you must use either the `AWSMarketplaceSellerProductsFullAccess` or `AWSMarketplaceSellerProductsReadOnly` managed permissions. 

You can combine the preceding permissions into a single IAM policy to grant the permissions that you want. See the following examples.

## Example 1: Permissions to view the KYC status
<a name="seller-ammp-permissions-example1"></a>

To grant permissions to view KYC status in AWS Partner Central, use a policy similar to the following example.

To grant permissions to view the KYC status in AWS Partner Central, use a policy similar to the following example.

------
#### [ JSON ]

****  

```json
{"Version":"2012-10-17",		 	 	 
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "aws-marketplace-management:GetSellerVerificationDetails"
    ],
    "Resource": ["*"]
  }]
}
```

------

## Example 2: Permissions to create upgrades and renewals for private offers
<a name="seller-ammp-permissions-example2"></a>

To grant permissions to view and use the **Agreements** page to create upgrades and renewals for private offers, use a policy similar to the following example.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Action": [
                "aws-marketplace:SearchAgreements",
                "aws-marketplace:DescribeAgreement",
                "aws-marketplace:GetAgreementTerms",
                "aws-marketplace:DescribeEntity",
                "aws-marketplace:StartChangeSet"
            ],
            "Effect": "Allow",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "aws-marketplace:PartyType": "Proposer"
                },
                "ForAllValues:StringEquals": {
                    "aws-marketplace:AgreementType": [
                        "PurchaseAgreement"
                    ]
                }
            }
        }
    ]
}
```

------

## Example 3: Permissions to access the Offers page and create new private offers
<a name="seller-ammp-permissions-example3"></a>

To grant permissions to view and use the **Offers** page to view existing private offers and create private offers, use a policy similar to the following example.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Action": [
                "aws-marketplace:ListEntities",
                "aws-marketplace:DescribeEntity",
                "aws-marketplace:StartChangeSet"
            ],
            "Effect": "Allow",
            "Resource": "*"
        }
    ]
}
```

------

## Example 4: Permissions to access the Settings page
<a name="example-settings-page"></a>

To grant permissions to view and use the **Settings** page, use a policy similar to the following example.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Action": [
                "aws-marketplace:ListEntities",
                "aws-marketplace:DescribeEntity",
                "aws-marketplace:StartChangeSet"
            ],
            "Effect": "Allow",
            "Resource": "arn:aws:aws-marketplace:{{us-east-1}}:{{111122223333}}:AWSMarketplace/Seller/*"
        }
    ]
}
```

------

## Example 5: Permissions to access the File Upload page
<a name="example-5-file-upload"></a>

To grant permissions to view and use the **File Upload** page, use a policy similar to the following example.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Action": [
                "aws-marketplace:ListEntities",
                "aws-marketplace:DescribeEntity",
                "aws-marketplace:StartChangeSet"
            ],
            "Effect": "Allow",
            "Resource": "*"
        }
    ]
}
```

------

## Example 6: Permissions to use the Support page
<a name="example-support-page"></a>

If you use an AWS managed policy for AWS Marketplace or AWS Partner Central, you already have the permissions to use the AWS Partner Central and Marketplace Support page. The exception is `AWSMarketplaceSellerProductsReadOnly`, which covers only the `support` read actions in the following example. If you use a customer managed policy, use a policy similar to the following example. With this policy, you can create, track, reply to, and resolve support cases. With `aws-marketplace:ListEntities`, the support chat can confirm that your account is a seller.

You can't scope these actions to specific resources, so each statement must use `"Resource": "*"`. If your account is also an AWS Partner, add `partnercentral:ListPartners` for the `AWS` and `Sandbox` catalogs. For more information, see [Required permissions](https://docs.aws.amazon.com/partner-central/latest/getting-started/getting-support.html#support-permissions) in the *AWS Partner Central Getting Started Guide*.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PartnerCentralAndMarketplaceSupportCases",
      "Effect": "Allow",
      "Action": [
        "support:SearchForCases",
        "support:DescribeCases",
        "support:DescribeCommunications",
        "support:CreateCase",
        "support:AddAttachmentsToSet",
        "support:AddCommunicationToCase",
        "support:ResolveCase"
      ],
      "Resource": "*"
    },
    {
      "Sid": "SupportCenterConsole",
      "Effect": "Allow",
      "Action": "support-console:*",
      "Resource": "*"
    },
    {
      "Sid": "MarketplaceSellerAccountCheck",
      "Effect": "Allow",
      "Action": "aws-marketplace:ListEntities",
      "Resource": "*"
    }
  ]
}
```

## Using IAM groups
<a name="seller-ammp-permissions-iam-groups"></a>

Alternatively, you can create separate IAM groups for granting access to each individual page in AWS Partner Central. Users can belong to more than one group. So, if a user needs access to more than one page, you can add the user to all of the appropriate groups. For example, create one IAM group and grant that group permission to access the **Insights** page, create another group and grant that group permission to access the **File Upload** page, and so on. If a user needs permission to access both the **Insights** page and the **File Upload** page, add the user to both groups.

For more information about users and groups, see [IAM Identities (users, groups, and roles)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id.html) in the *IAM User Guide*. 