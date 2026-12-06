

The AWS Partner Central API Reference was restructured. For more information about the supported API operations, see the [AWS Partner Central API Reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/Welcome.html).

# Notifications for the AWS Partner Central Marketing API

The Marketing API, which powers Demand Center, sends EventBridge events to the default event bus in the US East (N. Virginia) Region when a scheduled campaign asset, such as an email or a social post, is delivered or fails to deliver. These events come from the `aws.partnercentral-marketing` source.

**Topics**
+ [Complete the prerequisite to monitor events](#marketing-events-prerequisites)
+ [Event types](#marketing-event-types)
+ [Event detail fields](#marketing-event-fields)
+ [Example – Campaign Asset Delivery Failed event](#marketing-event-example)
+ [Example – Event pattern](#marketing-event-pattern)

## Complete the prerequisite to monitor events
<a name="marketing-events-prerequisites"></a>

Users require the appropriate IAM permissions to access and manage events published by the marketing API. For more information about the available actions, resources, and condition keys for EventBridge, see [Using IAM policy conditions in Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-use-conditions.html#events-pattern-detail-type) in the *Amazon EventBridge User Guide*. One of the condition keys is `events:detail-type`, which can be used to scope permissions to specific event types.

## Event types
<a name="marketing-event-types"></a>

The following table lists the marketing API event types and their triggers.


| Detail type | Trigger | 
| --- | --- | 
| Campaign Asset Delivery Succeeded | The asset's deliveryStatus becomes DELIVERED. | 
| Campaign Asset Delivery Failed | The asset's deliveryStatus becomes FAILED at the scheduled send time. | 

## Event detail fields
<a name="marketing-event-fields"></a>

The following table describes the fields in the `detail` object of a marketing API event.


| Field | Description | 
| --- | --- | 
| catalog | The catalog of the event, either AWS or Sandbox. | 
| campaignId | The identifier of the campaign. | 
| campaignName | The name of the campaign. | 
| campaignAssetId | The identifier of the campaign asset. | 
| campaignAssetName | The name of the campaign asset. | 
| category | The type of the campaign asset, either EMAIL or SOCIAL\_POST. | 
| deliveryStatus | The delivery status of the asset, either DELIVERED or FAILED. | 
| deliveryStatusReason | The reason the delivery failed. This field is present on failed events only. The value is MAILING\_CREDITS\_EXHAUSTED, SOCIAL\_CONNECTION\_PAGE\_REQUIRED, or SOCIAL\_CONNECTION\_MISSING. | 
| scheduledSendAt | The scheduled send time of the asset, in ISO 8601 format and UTC. | 

The `resources` array holds the campaign ARN.

## Example – Campaign Asset Delivery Failed event
<a name="marketing-event-example"></a>

The following JSON example shows a Campaign Asset Delivery Failed event:

```json
{
  "version": "0",
  "id": "01234567-89ab-cdef-0123-456789abcdef",
  "detail-type": "Campaign Asset Delivery Failed",
  "source": "aws.partnercentral-marketing",
  "account": "111122223333",
  "time": "2026-11-01T10:00:05Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:partnercentral:us-east-1:111122223333:catalog/AWS/campaign/abc123def456"
  ],
  "detail": {
    "catalog": "AWS",
    "campaignId": "abc123def456",
    "campaignName": "Spring launch",
    "campaignAssetId": "xyz789abc012",
    "campaignAssetName": "Launch email",
    "category": "EMAIL",
    "deliveryStatus": "FAILED",
    "deliveryStatusReason": "MAILING_CREDITS_EXHAUSTED",
    "scheduledSendAt": "2026-11-01T10:00:00Z"
  }
}
```

## Example – Event pattern
<a name="marketing-event-pattern"></a>

The following JSON event pattern matches both Campaign Asset Delivery event types:

```json
{
    "source": ["aws.partnercentral-marketing"],
    "detail-type": ["Campaign Asset Delivery Succeeded", "Campaign Asset Delivery Failed"]
}
```

After a failure, fix the cause, such as adding email credits or reconnecting the social account, and then reschedule the asset.