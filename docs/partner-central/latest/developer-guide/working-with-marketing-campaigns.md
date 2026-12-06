

The AWS Partner Central API Reference was restructured. For more information about the supported API operations, see the [AWS Partner Central API Reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/Welcome.html).

# Working with campaigns

A campaign is the container for the assets you deliver, the schedule you run them on, and the audience you send to. You create a campaign from a template, set its delivery details, and read or list campaigns as you manage them. A campaign is the only resource in the Marketing API that has an ARN and that you can tag.

## Creating a campaign
<a name="creating-a-campaign"></a>

Create a campaign when you have chosen the template its assets come from. Use the `CreateCampaign` API action. The campaign starts empty: you add its assets afterward with `BatchCreateCampaignAsset`.

When you create a campaign, you must provide:
+ **`Catalog`** — `AWS` or `Sandbox`.
+ **`Name`** — a display name of 1 to 100 characters.
+ **`CampaignTemplateId`** — the ID or ARN of the template the campaign draws its assets from. This value is set once and can't change.

You can also provide delivery and scheduling details. Each one is optional at create time, but some are required before an asset can activate:
+ **`SenderEmail`** — the address your campaign emails are sent from. Its domain must match the domain of your alliance lead's email in AWS Partner Central. The domain must also carry the DomainKeys Identified Mail (DKIM) and Domain-based Message Authentication, Reporting, and Conformance (DMARC) DNS records that Partner Central names. A shared mail provider's domain can't carry these records.
+ **`PrivacyPolicyUrl`** — the `https` URL of your privacy policy, linked from every email and landing page footer.
+ **`PartnerAddress`** — your postal address, shown in every email footer.
+ **`PartnerBadge`** — a staged PNG or JPEG badge of at most 2 MB, shown in the badge slot of your assets.
+ **`EmailTarget`** — a staged comma-separated values (CSV) recipient list. The file needs a header row that names the email column `Email`, `E-mail`, `Email Address`, or `E-mail Address`. The list holds at most 10,000 distinct addresses.
+ **`EmailTargetEngagementGroupIds`** — 1 to 10 AWS Partner Central Selling engagement group IDs whose contacts also receive the campaign's emails.
+ **`EstimatedBudget` and `TotalBudget`** — monetary values, each an `Amount` decimal string and an ISO 4217 `CurrencyCode`.
+ **`StartOn` and `EndOn`** — the first and last days of the run window, as `YYYY-MM-DD` UTC dates. `StartOn` can't be after `EndOn`.
+ **`Tags`** — up to 200 key-value pairs. A key that begins with `aws:` is reserved and is rejected.
+ **`ClientToken`** — an idempotency token.

**Best Practice:** Set `EndOn` before you activate any asset. Every asset needs it, and `StartCampaignAssetActivationTask` refuses an asset while the campaign is missing a setting the asset needs. The campaign completes at the UTC midnight after `EndOn` passes, and a completed campaign is read-only.

The response returns the new campaign's `Id` and `Arn` only. Read the full campaign with `GetCampaign`.

Replace the example values that follow with your own. The following JSON request body creates a campaign:

```json
{
    "Catalog": "AWS",
    "Name": "Q4 GenAI Campaign",
    "CampaignTemplateId": "catmpl-a1b2c3d4e5f",
    "TotalBudget": { "Amount": "25000.00", "CurrencyCode": "USD" },
    "StartOn": "2026-11-01",
    "EndOn": "2026-12-31"
}
```

The following JSON shows the response:

```json
{
    "Id": "abc123def456",
    "Arn": "arn:aws:partnercentral:us-east-1:111122223333:catalog/AWS/campaign/abc123def456"
}
```

## Updating a campaign
<a name="updating-a-campaign"></a>

Update a campaign when you need to change its name, budget, schedule, or delivery settings. Use the `UpdateCampaign` API action. The update is a partial, change-only update: a field you omit keeps its stored value, and there is no way to clear a field back to empty.

You must provide the `Catalog` and the `CampaignIdentifier`. You can then set any of the campaign's own fields, such as `Name`, `SenderEmail`, `PrivacyPolicyUrl`, `PartnerAddress`, `EmailTarget`, `SocialConnections`, `TotalBudget`, `StartOn`, and `EndOn`. The update uses last-writer-wins and takes no concurrency token.

The service refuses the update with `ConflictException` while an activation task is running on the campaign (`CAMPAIGN_ACTIVATION_IN_PROGRESS`), and after the campaign has completed (`CAMPAIGN_COMPLETED`). The response returns the campaign's `Id`.

The following JSON request body renames a campaign and raises its budget:

```json
{
    "Catalog": "AWS",
    "CampaignIdentifier": "abc123def456",
    "Name": "Q4 GenAI Campaign (EMEA)",
    "TotalBudget": { "Amount": "40000.00", "CurrencyCode": "USD" }
}
```

## Viewing a campaign
<a name="viewing-a-campaign"></a>

Retrieve a single campaign when you need its current settings and readiness. Use the `GetCampaign` API action with the campaign's ID or ARN. The read is strongly consistent, so it reflects your most recent write.

The response returns the campaign's name, template, language, partner profile branding, delivery settings, budgets, run window, and audit timestamps. It also returns:
+ **`State`** — `DRAFT`, `ACTIVE`, or `COMPLETED`. The service derives this value on every read from `EndOn` and the campaign's assets, and it gates nothing on its own.
+ **`ActivationIssues`** — campaign settings or partner profile values that must be set before the listed assets can activate. Each issue names the `CampaignSetting` or `PartnerProfileField` to fix and the `AffectedAssetIds` it blocks.

The following JSON shows the response for a draft campaign whose email can't activate yet because the campaign has no recipient list:

```json
{
    "Campaign": {
        "CampaignId": "abc123def456",
        "Arn": "arn:aws:partnercentral:us-east-1:111122223333:catalog/AWS/campaign/abc123def456",
        "Name": "Q4 GenAI Campaign",
        "State": "DRAFT",
        "ActivationIssues": [
            {
                "Code": "RECIPIENT_LIST_MISSING",
                "CampaignSetting": "EMAIL_TARGET",
                "AffectedAssetIds": ["xyz789abc012"],
                "Message": "The campaign has no recipient list."
            }
        ]
    }
}
```

## Listing campaigns
<a name="listing-campaigns"></a>

List your campaigns when you build a dashboard or look one up. Use the `ListCampaigns` API action. It returns a paginated list of campaign summaries, and combines its filters with AND.

You can filter and order the results by:
+ **`CampaignIdentifiers`** — up to 100 campaign IDs or ARNs. The service leaves out an identifier that names no campaign, rather than refusing the request.
+ **`Name`** — matches campaigns whose name contains this text, compared without case.
+ **`States`** — one or more of `DRAFT`, `ACTIVE`, and `COMPLETED`.
+ **`Sort`** — a `SortBy` of `NAME`, `STATE`, `START_ON`, or `CREATED_AT`, and a `SortOrder` of `ASCENDING` or `DESCENDING`. The default is `CREATED_AT` and `DESCENDING`.

The following JSON request body lists active campaigns whose name contains "genai", ordered by start date:

```json
{
    "Catalog": "AWS",
    "Name": "genai",
    "States": ["ACTIVE"],
    "Sort": { "SortBy": "START_ON", "SortOrder": "ASCENDING" },
    "MaxResults": 20
}
```

## Deleting a campaign
<a name="deleting-a-campaign"></a>

Delete a campaign when you no longer need it. Use the `DeleteCampaign` API action. The delete is permanent and has no undo: it removes the campaign, its assets, their stored files, and its tags.

The service refuses the delete with `ConflictException` while the campaign has a live asset (`CAMPAIGN_HAS_ACTIVE_ASSETS`), because deleting the record would orphan what the delivery platform still serves or sends. Deactivate those assets first. The service also refuses the delete while an activation task is running (`CAMPAIGN_ACTIVATION_IN_PROGRESS`). You can delete a completed campaign.

Deleting a campaign that is already gone returns `ResourceNotFoundException`.

The following JSON request body deletes a campaign:

```json
{
    "Catalog": "AWS",
    "CampaignIdentifier": "abc123def456"
}
```