

The AWS Partner Central API Reference was restructured. For more information about the supported API operations, see the [AWS Partner Central API Reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/Welcome.html).

# Working with campaign assets

A campaign asset is one deliverable in a campaign: an email, a landing page, a social post, a banner ad, or a document. Each asset comes from a blueprint in the campaign's template, which pins the asset's editable fields. You instantiate assets, edit their content, and read or stop them. Campaign assets have no ARN, so every asset operation is authorized on its campaign.

## Creating assets from a template
<a name="creating-campaign-assets"></a>

Create assets after you create the campaign, to turn the template's blueprints into assets you can edit. Use the `BatchCreateCampaignAsset` API action. It is the only way to create an asset: you pick which of the template's blueprints the campaign carries, and a batch of one adds a blueprint you skipped.

Each entry provides a `SourceAssetTemplateIdentifier`, the ID of a blueprint in the campaign's own template. A request carries 1 to 25 entries, and each blueprint can appear once.

The operation reports partial success. A per-entry failure doesn't fail the request: the failing entries return in the `Errors` list with a 200 status, and the created assets return in the `Successful` list. A whole-request problem, such as an unknown campaign (`ResourceNotFoundException`) or a missing prerequisite blueprint (`ConflictException` with `PREREQUISITE_ASSET_MISSING`), throws and writes nothing. Each asset's ID is derived from the campaign and the blueprint, so you can resend the same entry list to finish a partial batch.

The following JSON request body instantiates two blueprints, one of which the campaign's template doesn't carry:

```json
{
    "Catalog": "AWS",
    "CampaignIdentifier": "abc123def456",
    "Entries": [
        { "SourceAssetTemplateIdentifier": "ta000000email" },
        { "SourceAssetTemplateIdentifier": "ta00000absent" }
    ]
}
```

The following JSON shows the response, with one success and one error:

```json
{
    "Successful": [
        { "SourceAssetTemplateId": "ta000000email", "Id": "ast4b81e0c9f2a7bd" }
    ],
    "Errors": [
        {
            "SourceAssetTemplateId": "ta00000absent",
            "Code": "ResourceNotFoundException",
            "Message": "No asset template ta00000absent on this campaign's template."
        }
    ]
}
```

## Viewing an asset
<a name="viewing-a-campaign-asset"></a>

Retrieve a single asset when you need its content, its layout, or its readiness. Use the `GetCampaignAsset` API action. The response returns the asset's `Category`, `Name`, field values, layout previews, and:
+ **`State`** — `INACTIVE` or `ACTIVE`, which reports whether the asset is live.
+ **`LastActivationStatus`** — `IN_PROGRESS`, `SUCCEEDED`, or `FAILED`, the outcome of the last hand-over to the delivery platform. Absent before the first activation.
+ **`DeliveryStatus`** — `PENDING`, `DELIVERED`, or `FAILED`, for emails and social posts only. Other categories have no delivery event.
+ **`ActivationIssues`** — what to fix on the asset before it can activate, empty when the asset is ready.
+ **`PublicUrl`** — the live address a landing page or document activation produced. Absent until the asset activates, and for emails and social posts.

The following JSON shows the response for a live email that hasn't delivered yet:

```json
{
    "Asset": {
        "Id": "xyz789abc012",
        "CampaignId": "abc123def456",
        "Category": "EMAIL",
        "Name": "Intro email",
        "State": "ACTIVE",
        "LastActivationStatus": "SUCCEEDED",
        "DeliveryStatus": "PENDING",
        "FileFormat": "HTML",
        "ActivationIssues": []
    }
}
```

## Listing assets
<a name="listing-campaign-assets"></a>

List a campaign's assets when you build a progress view or choose which assets to activate. Use the `ListCampaignAssets` API action with the campaign's ID or ARN. It returns a paginated list of asset summaries.

Each summary carries the asset's `Id`, `Category`, `Name`, `State`, `LastActivationStatus`, `DeliveryStatus`, `SendMode`, and, for social posts, the `SocialPlatform`. The four status fields let you watch a launch without reading each asset in full.

## Updating an asset
<a name="updating-a-campaign-asset"></a>

Update an asset to edit its content, choose its layout, or set when it sends. Use the `UpdateCampaignAsset` API action. The update is a partial, value-only update: a field you omit keeps its stored value, and you clear a field by sending its entry with `Value` omitted.

You can set:
+ **`FieldValues`** — value-only updates to the asset's pinned template fields, keyed by `FieldId`. A text field takes a `Text` value. An image field takes an `ImageReference`. Use the `s3://` URI of a file you staged in the Partner Central staging bucket, or a suggested image URL from Build with AI.
+ **`Layout`** — selects a layout on a multi-layout asset, one of the asset's own layout options.
+ **`SendMode` and `ScheduledSendAt`** — for emails and social posts. `ON_ACTIVATION` sends the asset when its activation runs. `SCHEDULED` sends it at `ScheduledSendAt`, which must be at least an hour out and no later than the campaign's `EndOn`.

To reuse an image you already stored on another asset, send a `CampaignAssetImage` value that names the source campaign, asset, and field. The service copies that image into the field and checks it against the field's constraints.

**Validation:** The service validates the whole request and reports every field that failed in `FieldList`, each with its own `Code`, such as `VALUE_TOO_LONG` or `SCAN_REJECTED`. So you fix all of an asset's field errors in one round. The service refuses an update to a live email or social post with `ConflictException` (`ASSET_ALREADY_ACTIVE`): deactivate the asset first. It also refuses an update while the campaign's activation task still owns the asset (`ASSET_START_IN_PROGRESS`).

An update doesn't move the asset's state, and the response returns the asset's `Id`, its unchanged `State`, and its current `ActivationIssues`. The following JSON request body changes an email's subject line:

```json
{
    "Catalog": "AWS",
    "CampaignIdentifier": "abc123def456",
    "CampaignAssetIdentifier": "xyz789abc012",
    "FieldValues": [
        {
            "FieldId": "Subject",
            "Value": { "Text": "New subject line" }
        }
    ]
}
```

## Deactivating an asset
<a name="deactivating-a-campaign-asset"></a>

Deactivate an asset to stop it. Use the `DeactivateCampaignAsset` API action. It withdraws an email's scheduled send and removes a social post before it publishes. On a completed campaign, it also removes a published document, banner, or landing page. The operation is synchronous and safe to repeat, and it keeps the asset record so you can start a stopped email or social post again.

Not every asset can be stopped. An email that has begun sending can't be recalled. The service refuses a document, banner, or landing page with `ConflictException` (`ASSET_NOT_DEACTIVATABLE`) until the campaign has completed. Until then, you fix one by updating it and activating it again, which keeps its URL. Within an hour of a send, the service refuses the stop with `ASSET_HAS_LOCKED_SENDS`, and after the send with `ASSET_ALREADY_DELIVERED`.

The response returns the asset's `Id`, its `State` (`INACTIVE` once the stop is confirmed), and its `LastActivationStatus`. The following JSON request body deactivates an asset:

```json
{
    "Catalog": "AWS",
    "CampaignIdentifier": "abc123def456",
    "CampaignAssetIdentifier": "xyz789abc012"
}
```

## Deleting an asset
<a name="deleting-a-campaign-asset"></a>

Delete an asset when you no longer want it in the campaign. Use the `DeleteCampaignAsset` API action. The delete is permanent.

The service refuses the delete with `ConflictException` (`ASSET_HAS_DEPENDENTS`) when another asset on the campaign embeds this asset's output, because deleting it would leave that asset unable to activate. Delete the dependent assets first; the message names them.