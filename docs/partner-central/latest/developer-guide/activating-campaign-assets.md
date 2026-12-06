

The AWS Partner Central API Reference was restructured. For more information about the supported API operations, see the [AWS Partner Central API Reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/Welcome.html).

# Activating campaign assets

Activation is how a campaign's assets go live: the service hands each asset to the delivery platform, which publishes a landing page, arms an email, or posts to a social account. You activate assets as one task and then poll the task for the outcome.

## Starting an activation task
<a name="starting-an-activation-task"></a>

Start an activation task when the assets you want live are ready. Use the `StartCampaignAssetActivationTask` API action with the campaign and a list of 1 to 25 asset IDs. The operation always returns a task to poll.

You pass a list, not an order, because the service owns the ordering. Assets link to one another by URL: a document's URL is embedded in a landing page, and the landing page's URL in an email. A URL exists only after the asset it points at is live, so the service derives the dependencies and activates the assets in order.

The service evaluates everything it can decide without writing to the delivery platform before it returns. It validates the request shape synchronously and throws when a problem applies to the whole request, such as:
+ another activation task is already running on the campaign (`ConflictException` with `CAMPAIGN_ACTIVATION_IN_PROGRESS`).
+ a campaign setting an asset needs is missing (`ValidationException` with `CAMPAIGN_INCOMPLETE`).
+ the request names an email and the campaign's sender address no longer passes the sender rules (`ValidationException`).

A problem that applies to a single asset doesn't fail the request. The service puts that asset on the task already failed, with its reason, and runs the rest. One activation task runs on a campaign at a time.

The following JSON request body activates a four-asset campaign kit:

```json
{
    "Catalog": "AWS",
    "CampaignIdentifier": "abc123def456",
    "CampaignAssetIdentifiers": ["xyz789abc012", "lp345mno678", "doc456ghi789", "soc012pqr345"]
}
```

The following JSON shows the response, a task with each asset in progress:

```json
{
    "CampaignId": "abc123def456",
    "TaskId": "campassettask-7k2m9x4qp1w8n",
    "TaskStatus": "IN_PROGRESS",
    "StartedAt": 1764547200,
    "Assets": [
        { "CampaignAssetId": "xyz789abc012", "Status": "IN_PROGRESS" },
        { "CampaignAssetId": "lp345mno678", "Status": "IN_PROGRESS" },
        { "CampaignAssetId": "doc456ghi789", "Status": "IN_PROGRESS" },
        { "CampaignAssetId": "soc012pqr345", "Status": "IN_PROGRESS" }
    ]
}
```

When a refused asset is one that others embed, the refusal cascades. The assets that embed it fail with `PREREQUISITE_ASSET_NOT_ACTIVE`, and the independent assets still run. When every asset in the request is refused, the task is `FAILED` on the first response and runs nothing.

## Monitoring an activation task
<a name="monitoring-an-activation-task"></a>

Poll the task to learn the outcome of an activation. Use the `GetCampaignAssetActivationTask` API action with the campaign. The service keys the task on the campaign, because a campaign has at most one activation task, and returns the campaign's most recent task. It returns `ResourceNotFoundException` when the campaign has never had a task or its last one has expired.

The response returns the task's `TaskStatus` and one entry per asset:
+ **`TaskStatus`** — `IN_PROGRESS`, `SUCCEEDED`, `PARTIAL_FAILURE`, or `FAILED`, aggregated over every asset in the task.
+ **`Assets`** — each asset's `Status` (`IN_PROGRESS`, `SUCCEEDED`, or `FAILED`), and, when it failed, its `Reason` and a `Message`. A `Reason` of `SOCIAL_CONNECTION_EXPIRED` or `REQUIRED_FIELD_MISSING`, for example, tells you what to fix.

The task is not the durable record of whether an asset is live. A later activation supersedes an earlier task, so read `GetCampaignAsset` or `ListCampaignAssets` for an asset's current state. To retry a failed asset, fix it with `UpdateCampaignAsset` and start a new task.

The following JSON shows a finished task where three assets went live and one failed:

```json
{
    "CampaignId": "abc123def456",
    "TaskId": "campassettask-7k2m9x4qp1w8n",
    "TaskStatus": "PARTIAL_FAILURE",
    "StartedAt": 1764547200,
    "EndedAt": 1764547431,
    "Assets": [
        { "CampaignAssetId": "xyz789abc012", "Status": "SUCCEEDED" },
        { "CampaignAssetId": "lp345mno678", "Status": "SUCCEEDED" },
        { "CampaignAssetId": "doc456ghi789", "Status": "SUCCEEDED" },
        {
            "CampaignAssetId": "soc012pqr345",
            "Status": "FAILED",
            "Reason": "SOCIAL_CONNECTION_EXPIRED",
            "Message": "The connected social account is no longer authorized."
        }
    ]
}
```