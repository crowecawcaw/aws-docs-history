

# Monitoring AWS Elemental Inference events in Amazon EventBridge

Elemental Inference automatically turns information about event clipping metadata into events in EventBridge. You can use Amazon EventBridge to manage these events. For example, you can create event rules and deliver the events in emails or SMS messages. You can deliver events to a number of destinations. 

For information about the specific events in Elemental Inference that are sent to EventBridge, see the sections that follow.

For information about working with AWS Elemental Inference events in EventBridge, see [Amazon EventBridge user guide](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html).

**Topics**
+ [Clip Metadata Generated event](#eventName)

## Clip Metadata Generated event
<a name="eventName"></a>

This event is published when Elemental Inference detects an interesting event in a stream that you are pushing to Elemental Inference. The event includes the following information:
+ `resources`: An array that contains the ARN of the Elemental Inference feed that this clipping event belongs to. The ARN includes your account ID, in the format `arn:aws:elemental-inference:{{region}}:{{account-id}}:feed/{{feed-id}}`. It's the same ARN that `CreateFeed` and `GetFeed` return.
+ `timescale`: The number of units per second that `startPts` and `endPts` use.
+ `startPts` and `endPts`: The start and end presentation time stamps of the clip, on the timeline of the source video, in `timescale` units. The clip can start before the interesting event becomes visible. One play can produce more than one event, and the clips of those events can overlap.
+ `description`: The field is optional.
+ `tags`
+ `callbackMetadata`: The callback metadata that you set on the event clipping output. You can filter events on this value. For more information, see [Configuring event clipping](create-feed-outputs.md#create-feed-console-event-clip).

The following message is an example of this event.

```
{
    "version": "0",
    "id": "12345678-1234-1234-1234-123456789012",
    "detail-type": "Clip Metadata Generated",
    "source": "aws.elemental-inference",
    "account": "111122223333",
    "time": "2026-03-09T08:41:11Z",
    "region": "us-west-2",
    "resources": [
        "arn:aws:elemental-inference:us-west-2:111122223333:feed/vbphju6m7nohlpcs3sd"
    ],
    "detail": {
        "timescale": 90000,
        "startPts": 159574109479500,
        "endPts": 159574109560500,
        "description": "",
        "tags": [
            "goal"
        ],
        "callbackMetadata": "game-1234"
    }
}
```

To receive the events for one feed, create an EventBridge rule with an event pattern that matches the feed ARN in `resources`. Use the complete ARN that `CreateFeed` or `GetFeed` returns. The following event pattern matches the events for the feed in the preceding example. To use it, replace the ARN with the ARN of your feed.

```
{
    "source": ["aws.elemental-inference"],
    "detail-type": ["Clip Metadata Generated"],
    "resources": ["arn:aws:elemental-inference:{{us-west-2}}:{{111122223333}}:feed/{{vbphju6m7nohlpcs3sd}}"]
}
```