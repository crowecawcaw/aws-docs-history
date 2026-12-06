

The AWS Partner Central API Reference was restructured. For more information about the supported API operations, see the [AWS Partner Central API Reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/Welcome.html).

# Access for the Marketing API

Access control and permissions are managed by AWS Identity and Access Management (IAM). This section provides guidance for configuring the necessary permissions to interact with the Marketing API, which powers AWS Partner Central Demand Center.

## Prerequisites
<a name="marketing-prerequisites"></a>

Before configuring permissions, ensure that your AWS account is linked to and that you created the necessary IAM roles and users. For more information, see [Setup and authentication](setup-authentication.md).

## Using AWS managed policies
<a name="marketing-using-aws-managed-policies"></a>

AWS provides managed policies that grant the required permissions to interact with the Marketing API. To provide the necessary access to manage Demand Center resources, attach the `AWSPartnerCentralFullAccess` policy to your IAM identities. There is no Marketing-specific managed policy. For more information, see [AWS managed policies for users](https://docs.aws.amazon.com/partner-central/latest/getting-started/managed-policies.html).

## Assigning policies to IAM roles and users
<a name="marketing-assigning-policies"></a>

Complete the following steps to assign policies to IAM roles and users:

1. Open the [Roles page](https://console.aws.amazon.com/iam/home#/roles) or the [Users page](https://console.aws.amazon.com/iam/home#/users) of the IAM console.

1. Select the IAM role or user that you want to attach a policy to.

1. Attach the `AWSPartnerCentralFullAccess` policy to the IAM role or user.

For more information, see [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html).

## Managing permissions using condition keys
<a name="marketing-managing-permissions-with-condition-keys"></a>

Condition keys in IAM policies provide resource-level permissions for when to enforce statement policies. You can use condition keys to specify conditions that dictate when certain permissions are allowed or denied.

For more information, see [IAM JSON policy elements: Condition operators](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition_operators.html).

The campaign is the only taggable resource in the Marketing API, so the tag condition keys apply only to campaign actions.


**Condition keys overview**  

| Condition key | Description | Applicable actions | Valid values | 
| --- | --- | --- | --- | 
| partnercentral:Catalog | Filters access by the type of the associated catalog entity | All actions | AWS, Sandbox | 
| aws:ResourceTag/${TagKey} | Filters access by the tags attached to the campaign | Campaign actions that name an existing campaign | The tag value for the tag key | 
| aws:RequestTag/${TagKey} | Filters access by the tags in the request | CreateCampaign, and TagResource when you create a campaign with tags | The tag value for the tag key | 
| aws:TagKeys | Filters access by the tag keys in the request | CreateCampaign, TagResource, and UntagResource | Tag keys | 

## Summary of required permissions
<a name="marketing-summary-of-required-permissions"></a>

Each Marketing API operation requires the IAM action with the same name. The `AWSPartnerCentralFullAccess` managed policy grants all of them.


**Summary of required permissions**  

| Action | Description | 
| --- | --- | 
| partnercentral:BatchCreateCampaignAsset | allows creating campaign assets in a batch | 
| partnercentral:CreateCampaign | allows creating marketing campaigns | 
| partnercentral:CreateSocialConnectionAuthorizationUrl | allows creating social connection authorization URLs | 
| partnercentral:DeactivateCampaignAsset | allows deactivating campaign assets | 
| partnercentral:DeleteCampaign | allows deleting campaigns | 
| partnercentral:DeleteCampaignAsset | allows deleting campaign assets | 
| partnercentral:DeleteSocialConnection | allows deleting social connections | 
| partnercentral:GetCampaign | allows retrieving campaign details | 
| partnercentral:GetCampaignAsset | allows retrieving campaign asset details | 
| partnercentral:GetCampaignAssetActivationTask | allows retrieving campaign asset activation task details | 
| partnercentral:GetCampaignAssetExportTask | allows retrieving campaign asset export task details | 
| partnercentral:ListCampaignAssets | allows listing campaign assets | 
| partnercentral:ListCampaigns | allows listing campaigns | 
| partnercentral:ListSocialConnections | allows listing social connections | 
| partnercentral:ListTagsForResource | allows listing the tags for a campaign | 
| partnercentral:SearchCampaignTemplates | allows searching campaign templates | 
| partnercentral:StartCampaignAssetActivationTask | allows starting campaign asset activation tasks | 
| partnercentral:StartCampaignAssetExportTask | allows starting campaign asset export tasks | 
| partnercentral:TagResource | allows adding tags to a campaign | 
| partnercentral:UntagResource | allows removing tags from a campaign | 
| partnercentral:UpdateCampaign | allows updating campaigns | 
| partnercentral:UpdateCampaignAsset | allows updating campaign assets | 

In the `Resource` element of a policy statement, you identify a campaign by its Amazon Resource Name (ARN). A campaign ARN has the form `arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/campaign/${CampaignId}`. The account in the ARN is always your own account.

The following actions don't act on a specific resource. A statement must allow them on all resources (`"Resource": "*"`): `partnercentral:ListCampaigns`, `partnercentral:SearchCampaignTemplates`, `partnercentral:ListSocialConnections`, `partnercentral:CreateSocialConnectionAuthorizationUrl`, and `partnercentral:DeleteSocialConnection`.

Every Marketing API action supports the `partnercentral:Catalog` condition key. Campaign actions also support the `aws:ResourceTag/${TagKey}`, `aws:RequestTag/${TagKey}`, and `aws:TagKeys` condition keys. For more information, see [Managing permissions using condition keys](#marketing-managing-permissions-with-condition-keys).

Some actions require additional permissions:
+ To create a campaign with tags, you also need `partnercentral:TagResource` on the campaign ARN. Both permissions must allow the request.
+ To update a campaign asset by copying an image from another campaign's asset, you also need `partnercentral:GetCampaignAsset` on the source campaign.
+ To launch a campaign that has a landing page, the launching principal also needs `iam:CreateServiceLinkedRole` for the Demand Center service-linked role.

`partnercentral:CreateSocialConnectionAuthorizationUrl` is a write action, because it creates a single-use authorization URL. Don't include it in read-only policies.