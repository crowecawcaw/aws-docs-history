

# Security Hub Extended plan

 With the Security Hub Extended plan, you can protect your entire enterprise estate across cloud, endpoint, network, identity, data, email, and browser. Use AWS Security Hub as the center of an integrated security operations experience. With the Security Hub Extended plan, you can select partner solutions that address your security needs and sign up for flexible pay-as-you-go pricing with no upfront investments or long-term commitments required. You can add or remove partner solutions as your business needs evolve. 

 The Security Hub Extended plan is available to all customers who have enabled Security Hub, with or without the Security Hub Essentials plan. Charges for Security Hub Extended plan appear on your monthly AWS bill with AWS as the seller of record. 

 Security Hub Extended plan pricing for all solutions is available on the Extended plan tab of the [Security Hub pricing details page](https://aws.amazon.com/security-hub/pricing/#pricing_details). 

## Permissions for the Security Hub Extended plan
<a name="securityhub-extended-plan-access"></a>

 To subscribe to a partner product from the Security Hub Extended plan, you need the following permissions, in addition to your Security Hub permissions: 
+ `aws-marketplace:ViewSubscriptions`
+ `aws-marketplace:Subscribe`

 To unsubscribe from a partner product in the Security Hub Extended plan, you need the following permissions, in addition to your Security Hub permissions: 
+ `license-manager:ListReceivedLicenses`
+ `aws-marketplace:ListAgreementCharges`
+ `aws-marketplace:Unsubscribe`

 To configure auto deployment for an Extended plan product, you need the following permissions, in addition to your Security Hub permissions: 
+ `securityhub:CreateProviderTenant`
+ `securityhub:GetProviderTenant`
+ `securityhub:ListProviderTenants`
+ `securityhub:UpdateProviderTenant`
+ `securityhub:DeleteProviderTenant`
+ `securityhub:CreateProviderDeployment`
+ `securityhub:GetProviderDeployment`
+ `securityhub:ListProviderDeployments`
+ `securityhub:UpdateProviderDeployment`
+ `securityhub:StartProviderDeployment`
+ `securityhub:DeleteProviderDeployment`
+ `iam:PassRole`

Grant the `iam:PassRole` permission on the deployment invoker role. For more information, see [Deployment invoker role](securityhub-v2-extended-plan-deployment-prereqs-native.md#securityhub-v2-extended-plan-deployment-prereqs-invoker-role).

 To configure auto deployment in the Security Hub console, you also need the following permissions: 
+ `securityhub:DescribeProductsV2`
+ `securityhub:TagResource`
+ `securityhub:UntagResource`
+ `securityhub:ListTagsForResource`
+ `iam:ListRoles`
+ `organizations:ListRoots`
+ `organizations:ListOrganizationalUnitsForParent`
+ `organizations:ListAccountsForParent`
+ `organizations:ListAccounts`
+ `organizations:DescribeOrganizationalUnit`
+ `organizations:DescribeAccount`
+ `organizations:DescribeOrganization`
+ `kms:DescribeKey`
+ `kms:ListAliases`, to list the keys in the key selector

 To fill the sign-up contact fields from your AWS Marketplace agreement, you can also add the optional `aws-marketplace:GetAgreementContacts` permission. Without it, the contact fields are blank. 

 If you use a customer managed key to encrypt your tenant data, you also need access to the key. For more information, see [Encryption at rest for Extended plan tenant data](securityhub-v2-extended-plan-deployment-key-policy.md). 

 For more information on AWS Marketplace permissions, see [Controlling access to AWS Marketplace subscriptions](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-iam-users-groups-policies.html) in the *AWS Marketplace Buyer Guide*. 

## Reviewing and signing up for Extended plan partners
<a name="securityhub-extended-plan-subscribe"></a>

 The Security Hub Extended plan is accessible through the Security Hub delegated administrator account or standalone accounts. On the Security Hub Extended plan page, you can view details about each partner, initiate a subscription to a partner solution, and begin the onboarding process to each partner's solution through the partner's onboarding page. 

**To access the Security Hub Extended plan and sign up for a partner's product**

1. Sign in to the AWS Management Console using your delegated administrator or standalone account credentials.

1. Open the Security Hub console at [https://console.aws.amazon.com/securityhub/v2/home](https://console.aws.amazon.com/securityhub/v2/home).

1. In the navigation pane, choose **Management**, and then choose **Extended plan**.

1. For each partner solution that you want to sign up for, choose **View product**.

1. Review the product pricing details, and then choose **Subscribe** when you are ready to start the process of onboarding to the partner product.

1. If the product supports auto deployment, complete the prerequisites after the subscription is active. Then, on the **Providers** tab of the **Extended plan** page, choose **Configure** on the product card. For more information, see [Deploying Extended plan products with auto deployment](securityhub-v2-extended-plan-deployment.md) and [Prerequisites for auto deployment of Extended plan products](securityhub-v2-extended-plan-deployment-prereqs.md).

1. If the product doesn't support auto deployment, complete the following steps:

   1. Choose **Set up your account** to open the sign-up page of the partner.

   1. Enter your information on the sign-up page of the partner.

   1. Complete the onboarding steps that the partner gives.

**Important**  
You are not billed for the partner solution until you complete the onboarding process for the partner product.

## Unsubscribing from an Extended plan partner
<a name="securityhub-extended-plan-unsubscribe"></a>

 If you no longer want to use an Extended plan partner solution, you can unsubscribe from the partner listing. 

 To unsubscribe from a partner solution, follow the guidance at [Canceling your SaaS subscription](https://docs.aws.amazon.com/marketplace/latest/buyerguide/cancel-subscription.html#cancel-saas-subscription) in the *AWS Marketplace Buyer Guide*. 

**Important**  
In addition to canceling your subscription, follow any additional offboarding steps that are required for the partner solution, based on how you configured the solution for your company.

**Topics**
+ [Permissions for Extended Plan](#securityhub-extended-plan-access)
+ [Signing up for Extended plan partners](#securityhub-extended-plan-subscribe)
+ [Unsubscribing from a partner](#securityhub-extended-plan-unsubscribe)
+ [Auto deployment](securityhub-v2-extended-plan-deployment.md)