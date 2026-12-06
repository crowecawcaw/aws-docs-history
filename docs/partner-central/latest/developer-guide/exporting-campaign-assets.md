

The AWS Partner Central API Reference was restructured. For more information about the supported API operations, see the [AWS Partner Central API Reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/Welcome.html).

# Exporting campaign assets

Export a campaign's assets when you want to download them as files, for example to use them in your own channels. The export packages the assets into a single ZIP archive, and you can export any campaign, including one you have never activated.

## Starting an export task
<a name="starting-an-export-task"></a>

Start an export task to package a campaign's assets. Use the `StartCampaignAssetExportTask` API action with the campaign. The operation returns right away: it validates the campaign, records a task, starts the packaging, and returns the task's `Id` with the status `IN_PROGRESS`.

The following JSON request body starts an export task:

```json
{
    "Catalog": "AWS",
    "CampaignIdentifier": "abc123def456"
}
```

The following JSON shows the response:

```json
{
    "Id": "campastetask-3f8k2m9x4qp1w",
    "Status": "IN_PROGRESS"
}
```

## Downloading an export
<a name="downloading-an-export"></a>

Poll the export task to learn when the archive is ready. Use the `GetCampaignAssetExportTask` API action with the campaign and the export task ID. Poll it about every 2 to 5 seconds until the task reaches a terminal status.

The response returns the task's `Status` (`IN_PROGRESS`, `COMPLETED`, or `FAILED`). When the status is `COMPLETED`, the response also returns a `DownloadUrl` and its `ExpiresAt` time. The `DownloadUrl` is a freshly minted presigned URL that is valid for at most 15 minutes. Download the archive promptly rather than caching the URL. When the status is `FAILED`, the response returns a `FailureReason` with a `Code` such as `EXPORT_TIMEOUT`, `EXPORT_TOO_LARGE`, `PACKAGING_ERROR`, or `SOURCE_OBJECT_MISSING`.

The following JSON shows the response for a completed task, with the presigned URL shortened:

```json
{
    "Id": "campastetask-3f8k2m9x4qp1w",
    "Status": "COMPLETED",
    "DownloadUrl": "https://partner-central-exports.s3.us-east-1.amazonaws.com/abc123def456/export.zip?X-Amz-Algorithm=...",
    "ExpiresAt": 1764547900
}
```