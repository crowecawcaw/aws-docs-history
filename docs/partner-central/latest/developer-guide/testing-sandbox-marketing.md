

The AWS Partner Central API Reference was restructured. For more information about the supported API operations, see the [AWS Partner Central API Reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/Welcome.html).

# Testing in a sandbox for the AWS Partner Central Marketing API

The Marketing API powers Demand Center.

## How to use the sandbox
<a name="marketing-use-sandbox"></a>

To use the sandbox, complete the following steps:

1. Create an IAM role:

   Create an IAM role in the AWS account linked with your AWS Partner Central account.

1. Assign Policy:

   For more information about attaching a policy, see [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html). Assign the following JSON policy to the IAM role:

   ```json
   {
       "Version": "2012-10-17",
       "Statement": [
           {
               "Sid": "MarketingCampaignAccess",
               "Effect": "Allow",
               "Action": [
                   "partnercentral:CreateCampaign",
                   "partnercentral:ListCampaigns",
                   "partnercentral:SearchCampaignTemplates"
               ],
               "Resource": "*",
               "Condition": {
                   "StringEquals": {
                       "partnercentral:Catalog": [
                           "Sandbox"
                       ]
                   }
               }
           },
           {
               "Sid": "MarketingCampaignManagement",
               "Effect": "Allow",
               "Action": [
                   "partnercentral:GetCampaign",
                   "partnercentral:UpdateCampaign",
                   "partnercentral:DeleteCampaign",
                   "partnercentral:BatchCreateCampaignAsset",
                   "partnercentral:GetCampaignAsset",
                   "partnercentral:ListCampaignAssets",
                   "partnercentral:UpdateCampaignAsset",
                   "partnercentral:DeleteCampaignAsset",
                   "partnercentral:StartCampaignAssetActivationTask",
                   "partnercentral:GetCampaignAssetActivationTask",
                   "partnercentral:DeactivateCampaignAsset",
                   "partnercentral:StartCampaignAssetExportTask",
                   "partnercentral:GetCampaignAssetExportTask",
                   "partnercentral:TagResource",
                   "partnercentral:UntagResource",
                   "partnercentral:ListTagsForResource"
               ],
               "Resource": "arn:aws:partnercentral:*:*:catalog/Sandbox/campaign/*",
               "Condition": {
                   "StringEquals": {
                       "partnercentral:Catalog": [
                           "Sandbox"
                       ]
                   }
               }
           },
           {
               "Sid": "MarketingSocialConnectionAccess",
               "Effect": "Allow",
               "Action": [
                   "partnercentral:CreateSocialConnectionAuthorizationUrl",
                   "partnercentral:ListSocialConnections",
                   "partnercentral:DeleteSocialConnection"
               ],
               "Resource": "*",
               "Condition": {
                   "StringEquals": {
                       "partnercentral:Catalog": [
                           "Sandbox"
                       ]
                   }
               }
           }
       ]
   }
   ```

1. Use IAM role credentials:

   Use the credentials (secret key and access key) of this IAM role in your solution to perform the API actions.

## Testing AWS actions
<a name="marketing-testing-aws-actions"></a>

During the testing phase, it is often necessary to simulate AWS actions. This simulation enables partners to thoroughly test the complete end-to-end flow of their integration with AWS services. Each request includes a catalog parameter, which determines the data environment.

### Simulating the creation of a campaign
<a name="simulating-campaign-creation"></a>

To simulate the creation of a campaign, in the payload of the `CreateCampaign` action, include `"catalog": "Sandbox"` in the payload.

For example:

```json
{
  "catalog": "Sandbox",
  "clientToken": "String",
  "name": "String"
}
```

## Additional testing notes
<a name="marketing-additional-testing-notes"></a>

1. To test other actions, set `"catalog": "Sandbox"` in the payload.

1. Sandbox templates and data can differ from production.

1. To move to production, change the catalog value from `Sandbox` to `AWS`.