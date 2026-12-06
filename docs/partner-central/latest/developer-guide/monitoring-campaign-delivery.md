

The AWS Partner Central API Reference was restructured. For more information about the supported API operations, see the [AWS Partner Central API Reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/Welcome.html).

# Monitoring campaign delivery

Monitor delivery when you want to know whether a campaign's emails and social posts reached their recipients. Each asset carries a `DeliveryStatus` that you read with `GetCampaignAsset` or `ListCampaignAssets`, for emails and social posts only.

The Marketing API also publishes Amazon EventBridge events for campaign asset delivery, so you react to an outcome without polling. For more information about the delivery events and how to receive them, see [Notifications for the AWS Partner Central Marketing API](marketing-api-events.md).