

The AWS Partner Central API Reference was restructured. For more information about the supported API operations, see the [AWS Partner Central API Reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/Welcome.html).

# Understanding the Marketing API

The AWS Partner Central Marketing API powers Demand Center, where you build and run marketing campaigns that promote your offerings with AWS. You start from an AWS-authored campaign template and create a campaign. You fill in the campaign's assets, then activate them so that the delivery platform publishes or sends them.

The Marketing API manages five kinds of resources:
+ **Campaigns** — a campaign groups the assets you send, the schedule you run them on, and the audience you send to.
+ **Campaign assets** — the individual emails, landing pages, social posts, banner ads, and documents that a campaign delivers.
+ **Campaign templates** — AWS-authored kits of asset blueprints that you create campaigns from.
+ **Social connections** — the social accounts you authorize the service to publish from.
+ **Tags** — key-value pairs that organize your campaigns.

The examples in these topics use fictitious identifiers, account IDs, and values. Replace them with your own values before you call the API.

## Choosing a catalog
<a name="marketing-api-catalog"></a>

Every operation takes a `Catalog` that selects the environment the request runs in. Use `AWS` for production and `Sandbox` for testing. The two catalogs hold separate campaigns, assets, and templates.

For more information about testing in the sandbox, see [Testing in a sandbox for the AWS Partner Central Marketing API](testing-sandbox-marketing.md).

## Connecting to the endpoint
<a name="marketing-api-endpoint"></a>

The Marketing API is available in the AWS US East (N. Virginia) Region (`us-east-1`) only, through a single dual-stack endpoint:

```
partnercentral-marketing.us-east-1.api.aws
```

The endpoint serves both IPv4 and IPv6 clients. For more information about the Region the Marketing API supports, see [Supported AWS regions for the AWS Partner Central Marketing API](marketing-regions.md).

## Managing permissions
<a name="marketing-api-permissions"></a>

AWS Identity and Access Management (IAM) controls who can call the Marketing API. Each operation maps to a `partnercentral` action, such as `partnercentral:CreateCampaign`, that you grant in an IAM policy. For more information about the actions and policies the Marketing API supports, see [Access for the Marketing API](permissions-marketing-api.md).

## Making requests idempotent
<a name="marketing-api-idempotency"></a>

Several mutating operations accept a `ClientToken`, an idempotency token that prevents a retry from creating a duplicate resource. AWS SDKs generate this token for you. `CreateCampaign`, `StartCampaignAssetActivationTask`, `StartCampaignAssetExportTask`, and `DeleteSocialConnection` use a client token.

`UpdateCampaign` and `UpdateCampaignAsset` accept a client token but don't store it, because each applies a last-writer-wins change that is safe to repeat. `BatchCreateCampaignAsset` needs no token: it derives each asset's ID from the campaign and the blueprint, so a replayed entry resolves to the same asset.

## Paginating results
<a name="marketing-api-pagination"></a>

List and search operations return results one page at a time. Set `MaxResults` (1 to 100) to control the page size. When more results remain, the response returns a `NextToken`. Pass that token in your next request to get the following page, and stop when the response returns no token.

## Handling errors
<a name="marketing-api-errors"></a>

The Marketing API operations can return these common errors:


| Error | When it occurs | 
| --- | --- | 
| AccessDeniedException | You lack the IAM permission for the action. A Reason of INCOMPATIBLE\_BENEFIT\_AWS\_PARTNER\_STATE means your AWS account holds no active AWS Partner benefit for the catalog. | 
| ValidationException | The request or one of its fields fails validation. Reason gives a coarse cause, and FieldList names each field that failed. | 
| ResourceNotFoundException | The campaign, asset, template, or other resource doesn't exist. | 
| ConflictException | The request conflicts with the resource's current state, such as editing a completed campaign or starting a second activation task. Reason gives the cause. | 
| ServiceQuotaExceededException | The request exceeds a service quota. For more information, see [Quotas for the AWS Partner Central Marketing API](marketing-quotas.md). | 
| ThrottlingException | Requests arrive faster than the service accepts them. Retry after the RetryAfterSeconds value. | 
| InternalServerException | The service encountered an unexpected error. The error is retryable, so try the request again later. | 