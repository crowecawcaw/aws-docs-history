

# Reviewing recommendations

A recommendation is one finding about one resource, such as a sending domain, or about your whole account. You can list your recommendations, get one recommendation in full with the change that Amazon SES proposes, when it has one, and view its history.

Each recommendation has an `Impact`, which is the assessment by SES of how much the problem can affect your sending. Use the impact, not your health score, to judge how soon to act. For more information about being notified based on impact, see [Getting notified about recommendations](vdm-health.md#vdm-health-notifications).

## Reviewing recommendations using the Amazon SES console
<a name="vdm-health-recommendations-console"></a>

Use the following procedure to review a recommendation in the Amazon SES console.

**To review a recommendation using the Amazon SES console**

1. Sign in to the AWS Management Console and open the Amazon SES console at [https://console.aws.amazon.com/ses/](https://console.aws.amazon.com/ses/).

1. In the left navigation pane, choose **Advisor** under **Virtual Deliverability Manager**.

1. The **Needs improvement** and **Fixed** lists show your recommendations. To see all of them, choose **Show all**. The **Recommendations** page opens, where you can filter by **Status**.

1. The table shows **Recommendation**, **Vital**, **Status**, **Impact**, and **Next step** for each recommendation. A problem that affects several resources appears as one row that shows the number of affected resources. Expand the row to see them.

   **Next step** shows **Review proposed change** when the recommendation is waiting for your decision. It shows **View fix** when you accepted the change or SES is monitoring it, and **View details** otherwise.

1. Choose a recommendation to open **Recommendation details**. The page shows **What SES detected**, **Success condition**, **Vital**, **Impact**, **Resource ARN**, **Recommendation ID**, **Created**, and **Last updated**. When SES proposes a change, the **Proposed change** section describes it. **What SES found** lists the evidence.

The console shows each recommendation status with the following labels.


| Console label | `Status` value | 
| --- | --- | 
| **Open** | `OPEN` | 
| **Waiting for your review** | `PENDING_REVIEW` | 
| **Approved** | `ACCEPTED` | 
| **Rejected** | `REJECTED` | 
| **Monitoring** | `MONITORING` | 
| **Fixed** | `FIXED` | 

## Listing recommendations using the AWS CLI
<a name="vdm-health-recommendations-list-cli"></a>

To list your recommendations, use the [ListRecommendations](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_ListRecommendations.html) operation. Each recommendation has a `RecommendationId`, a `Title`, and the `Vital` that it belongs to. You can filter the list with the keys `STATUS`, `VITAL`, `TYPE`, `IMPACT`, and `RESOURCE_ARN`.

The following AWS Command Line Interface (AWS CLI) example lists the Delivery recommendations that are open or waiting for your review:

```bash
aws sesv2 list-recommendations \
    --filter '{"STATUS": "OPEN,PENDING_REVIEW", "VITAL": "DELIVERY"}' \
    --region us-east-1
```

The command returns output that resembles the following example:

```json
{
    "Recommendations": [
        {
            "RecommendationId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE44444",
            "Title": "Turn on bounce suppression for your account",
            "Type": "BOUNCE",
            "Vital": "DELIVERY",
            "Status": "PENDING_REVIEW",
            "Impact": "MEDIUM",
            "Description": "Bounce suppression is not turned on for your account. A bounce is an email that could not be delivered, and a permanent bounce means it never will be, for example because the address does not exist. Without bounce suppression, you keep sending to addresses that permanently bounce, which can harm your deliverability (how much of your email reaches inboxes). With it on, SES adds an address to your account suppression list when an email to it permanently bounces, and stops sending to that address.",
            "CreatedTimestamp": "2026-12-01T09:40:00.214000+00:00",
            "LastUpdatedTimestamp": "2026-12-01T09:40:00.214000+00:00"
        }
    ]
}
```

Filter on one of `STATUS`, `VITAL`, `TYPE`, or `RESOURCE_ARN`. You can also filter on `STATUS` together with one of `IMPACT`, `TYPE`, or `VITAL`. `STATUS` can hold several statuses separated by commas.

Use `PageSize` to set the number of recommendations on a page, from 1 to 100. When a response includes `NextToken`, pass it in your next request to get the next page. A page can have fewer recommendations than the page size, or none, and still include a `NextToken`. Keep calling until a response has no `NextToken`.

Each recommendation in the list has the following members:
+ `RecommendationId` – The ID that you pass to `GetRecommendation`, `UpdateRecommendation`, and `ListRecommendationEvents`.
+ `Title` – A one-line summary of the recommendation, up to 128 characters.
+ `Description` – The problem that SES found and how to fix it.
+ `Vital` – The vital that the recommendation belongs to.
+ `Status` – Where the recommendation is in its lifecycle, such as `OPEN` or `PENDING_REVIEW`. For more information about each status, see [Recommendation lifecycle](vdm-health-actions.md#vdm-health-actions-lifecycle).
+ `Impact` – The assessment by SES of how much the problem can affect your sending, such as `LOW`, `MEDIUM`, or `HIGH`.
+ `Type` – The kind of problem. `Type` can be absent, and SES can add values, so make sure that your code handles a value that it doesn't recognize.
+ `ResourceArn` – The ARN of the resource that the recommendation is about, such as an email identity or a tenant. It's absent when the recommendation isn't about a single resource, for example when it's about your whole account.
+ `CreatedTimestamp` – When SES first found the problem.
+ `LastUpdatedTimestamp` – When the recommendation last changed.

`Status` and `Impact` can have values that your code doesn't recognize, so make sure that your code handles them.

A recommendation stays listed for about 30 days after SES last updates it. A recommendation that you reject keeps the status `REJECTED`. SES doesn't mark it fixed, even after you fix the problem yourself. It lowers your score until it expires, about 30 days after SES last updates it.

While Virtual Deliverability Manager isn't enabled, recommendations that depend on it aren't listed, and `GetRecommendation` returns `NotFoundException` for them. For more information about what changes while Virtual Deliverability Manager isn't enabled, see [Account health when Virtual Deliverability Manager isn't enabled](vdm-health.md#vdm-health-vdm-off).

## Getting a recommendation using the AWS CLI
<a name="vdm-health-recommendations-get-cli"></a>

To get one recommendation in full, use the [GetRecommendation](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_GetRecommendation.html) operation with a `RecommendationId` from `ListRecommendations`.

The following AWS CLI example gets one recommendation. Replace the recommendation ID with the ID of your recommendation:

```bash
aws sesv2 get-recommendation \
    --recommendation-id {{a1b2c3d4-5678-90ab-cdef-EXAMPLE44444}} \
    --region us-east-1
```

The command returns output that resembles the following example:

```json
{
    "Recommendation": {
        "RecommendationId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE44444",
        "Title": "Turn on bounce suppression for your account",
        "Type": "BOUNCE",
        "Vital": "DELIVERY",
        "Status": "PENDING_REVIEW",
        "Impact": "MEDIUM",
        "Description": "Bounce suppression is not turned on for your account. A bounce is an email that could not be delivered, and a permanent bounce means it never will be, for example because the address does not exist. Without bounce suppression, you keep sending to addresses that permanently bounce, which can harm your deliverability (how much of your email reaches inboxes). With it on, SES adds an address to your account suppression list when an email to it permanently bounces, and stops sending to that address.",
        "SuccessCondition": "SES marks this fixed when bounce suppression is on for your account.",
        "CreatedTimestamp": "2026-12-01T09:40:00.214000+00:00",
        "LastUpdatedTimestamp": "2026-12-01T09:40:00.214000+00:00",
        "Actions": [
            {
                "Description": "Turns bounce suppression on for your account, so SES adds an address to your suppression list when an email to it permanently bounces. Suppression for addresses that marked your email as spam (complaints) stays as it is.",
                "ActionType": "SES_MANAGED",
                "Status": "PENDING",
                "Reversibility": "REVERSIBLE"
            }
        ]
    }
}
```

The response has the members that the list has, and the following:
+ `SuccessCondition` – The result that SES looks for before it marks the recommendation fixed. It's present when the recommendation has one.
+ `Actions` – The change that SES can make to fix the problem. It's present only when SES can make the change itself. Its `Description` says what SES changes.
+ `ActionType` – Who makes the change. `SES_MANAGED` means that SES makes it.
+ `Status` (in an action) – How far SES is in making the change: `PENDING`, `IN_PROGRESS`, or `SUCCESS`. Your decision is in the recommendation's `Status`, not here. A change that you rejected stays `PENDING`.
+ `Reversibility` – Whether you can change the setting back after SES changes it: `REVERSIBLE` or `NOT_REVERSIBLE`. SES doesn't change it back for you.

For more information about accepting or rejecting the change, see [Accepting or rejecting a proposed change](vdm-health-actions.md).

## Viewing the history of a recommendation
<a name="vdm-health-recommendations-history"></a>

To view the history of a recommendation, use the Amazon SES console or the [ListRecommendationEvents](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_ListRecommendationEvents.html) operation. The history lists what SES observed, the decisions and changes, and the result. It's a summary, not a message log. To look up a single message, use the [GetMessageInsights](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_GetMessageInsights.html) operation.

Use the following procedure to view the history of a recommendation in the Amazon SES console.

**To view the history of a recommendation using the Amazon SES console**

1. Open the recommendation, as described in [Reviewing recommendations using the Amazon SES console](#vdm-health-recommendations-console).

1. The **History** section lists the events, with **Time (UTC)**, **Event type**, and **Description**. To show one type of event, choose **Evidence**, **Action**, or **Outcome** in the filter. To show every event, choose **All events**.

To get the history using the AWS CLI, call `ListRecommendationEvents`. The following AWS CLI example shows the history of the same recommendation at a later time, after you accepted the change and SES made it. It asks for the oldest event first, so that the response reads as a timeline. Replace the recommendation ID with the ID of your recommendation:

```bash
aws sesv2 list-recommendation-events \
    --recommendation-id {{a1b2c3d4-5678-90ab-cdef-EXAMPLE44444}} \
    --sort-order ASCENDING \
    --region us-east-1
```

The command returns output that resembles the following example:

```json
{
    "Events": [
        {
            "EventId": "e1f2a3b4-5678-90ab-cdef-EXAMPLE11111",
            "Type": "EVIDENCE",
            "Timestamp": "2026-12-01T09:40:00.214000+00:00",
            "Description": "SES found the issue this recommendation describes."
        },
        {
            "EventId": "e1f2a3b4-5678-90ab-cdef-EXAMPLE22222",
            "Type": "ACTION",
            "Timestamp": "2026-12-01T10:05:13.587000+00:00",
            "Description": "You approved the proposed change.",
            "Metadata": {
                "Api": ["PutAccountSuppressionAttributes"]
            }
        },
        {
            "EventId": "e1f2a3b4-5678-90ab-cdef-EXAMPLE33333",
            "Type": "ACTION",
            "Timestamp": "2026-12-01T10:06:02.941000+00:00",
            "Description": "SES made the change you approved.",
            "Metadata": {
                "Api": ["PutAccountSuppressionAttributes"]
            }
        },
        {
            "EventId": "e1f2a3b4-5678-90ab-cdef-EXAMPLE44444",
            "Type": "OUTCOME",
            "Timestamp": "2026-12-02T09:45:27.062000+00:00",
            "Description": "SES checked again and the issue is fixed."
        }
    ]
}
```

Keep the following in mind when you read the history:
+ Events are newest first unless you set `SortOrder` to `ASCENDING`.
+ To get one type of event, set `Type` to `EVIDENCE`, `ACTION`, or `OUTCOME`.
+ A page can have fewer events than the page size, or none, and still include a `NextToken`. Keep calling until a response has no `NextToken`.
+ `Metadata` holds optional data about an event. Each name has one or more values. The names depend on the recommendation and can change, so make sure that your code handles a name that it doesn't recognize.
+ Metadata values can contain recipient email addresses. Handle them as you handle other recipient data.

## Errors when reviewing recommendations
<a name="vdm-health-recommendations-errors"></a>

`GetRecommendation` returns `NotFoundException` when the recommendation doesn't exist in this account and Region. It returns the same error when the recommendation depends on Virtual Deliverability Manager and Virtual Deliverability Manager isn't enabled for your account. For the same recommendation, `ListRecommendationEvents` returns an empty list of events.