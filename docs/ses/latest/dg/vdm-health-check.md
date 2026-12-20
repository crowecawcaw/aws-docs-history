

# Checking your account health

Check your account health to see how your account's setup and sending compare with the practices that Amazon SES checks, and which problems lower your score.

Account health shows your health score, the status of your account, and each vital with the issues that lower it. The values are for your account in the current AWS Region.

**Note**  
Your score is an approximation that changes as you send email and as SES evaluates your account again. For more information about what the score does and doesn't tell you, see [Interpreting your health score](vdm-health.md#vdm-health-interpreting).

## Checking your account health using the Amazon SES console
<a name="vdm-health-check-console"></a>

Use the following procedure to check your account health in the Amazon SES console.

**To check your account health using the Amazon SES console**

1. Sign in to the AWS Management Console and open the Amazon SES console at [https://console.aws.amazon.com/ses/](https://console.aws.amazon.com/ses/).

1. In the left navigation pane, choose **Advisor** under **Virtual Deliverability Manager**.

1. In the **Health score** panel, review your score, the status of your account, and **Last updated**.

1. Under **Vitals**, review the points and the state of each vital, such as *40 of 46 points*.

1. To see the issues that lower a vital, choose **View details** for that vital. The **Deduction** column shows the points that each issue takes.

The console shows the status of your account with the following labels.


| Console label | Meaning | 
| --- | --- | 
| **Sending is healthy** | The account `Status` is `HEALTHY`. | 
| **Some opportunities to improve** | The account `Status` is `INFO`. | 
| **Needs attention** | The account `Status` is `WARNING`. | 
| **Not enough data** | The account `Status` is `INSUFFICIENT_DATA`. | 
| **Building your health score** | SES has no score for at least one vital. | 
| **Sender readiness only** | Virtual Deliverability Manager isn't enabled, and your score covers the Sender readiness vital only. For more information about your score while Virtual Deliverability Manager isn't enabled, see [Account health when Virtual Deliverability Manager isn't enabled](vdm-health.md#vdm-health-vdm-off). | 

These labels summarize the status value. For more information about what a status does and doesn't tell you, see [Interpreting your health score](vdm-health.md#vdm-health-interpreting).

Each vital shows one of the following states.


| Console label | Meaning | 
| --- | --- | 
| **Healthy** | The vital's `Status` is `HEALTHY`. | 
| **Needs attention** | The vital's `Status` is `WARNING`. | 
| **Building your score** | The vital has the reason `PENDING` or `NOT_APPLICABLE`. While Virtual Deliverability Manager isn't enabled, the Delivery and Engagement vitals show **Needs Virtual Deliverability Manager** instead. | 
| **Checks are stale** | The vital has the reason `STALE`. | 
| **Needs Virtual Deliverability Manager** | Virtual Deliverability Manager isn't enabled, and SES scores this vital only while Virtual Deliverability Manager is enabled. | 

## Checking your account health using the AWS CLI
<a name="vdm-health-check-cli"></a>

The [GetHealth](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_GetHealth.html) operation in the Amazon SES API v2 returns your account health in the current AWS Region. The request has no parameters.

To check your account health in a Region, run the following AWS Command Line Interface (AWS CLI) command:

```bash
aws sesv2 get-health --region us-east-1
```

The command returns output that resembles the following example:

```json
{
    "Score": 83,
    "Status": "INFO",
    "LastUpdatedTimestamp": "2026-12-08T09:15:42.318000+00:00",
    "Vitals": [
        {
            "VitalName": "READINESS",
            "Status": "WARNING",
            "Score": 19,
            "MaxScore": 30,
            "Issues": [
                {
                    "Title": "Add a default configuration set",
                    "Points": 6,
                    "RecommendationIds": [
                        "a1b2c3d4-5678-90ab-cdef-EXAMPLE11111",
                        "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222"
                    ]
                },
                {
                    "Title": "Turn on engagement metrics",
                    "Points": 5,
                    "RecommendationIds": [
                        "a1b2c3d4-5678-90ab-cdef-EXAMPLE33333"
                    ]
                }
            ]
        },
        {
            "VitalName": "DELIVERY",
            "Status": "WARNING",
            "Score": 40,
            "MaxScore": 46,
            "Issues": [
                {
                    "Title": "Turn on bounce suppression for your account",
                    "Points": 6,
                    "RecommendationIds": [
                        "a1b2c3d4-5678-90ab-cdef-EXAMPLE44444"
                    ]
                }
            ]
        },
        {
            "VitalName": "ENGAGEMENT",
            "Status": "HEALTHY",
            "Score": 24,
            "MaxScore": 24,
            "Issues": []
        }
    ]
}
```

The points in this example are examples only. Read the points from `MaxScore` and `Points` in your own response, because SES can change them.

## Reading the response
<a name="vdm-health-check-response"></a>

The `GetHealth` response contains the following members.
+ `Score` – The sum of the `Score` values of the vitals that have one, out of the sum of their `MaxScore` values. That sum is 100 only when every vital has a score.
+ `Status` – The status of your account. For more information about status values, see [Account and vital status](#vdm-health-check-status).
+ `LastUpdatedTimestamp` – The time when SES last updated your account health. It's absent until SES first evaluates your account.
+ `Vitals` – One entry for each vital, with its `VitalName`, `Status`, and `Issues`. The three vitals share 100 points, and a vital's share is its `MaxScore`. Its `Score` is the points that it keeps.
+ `Reason` – Why a vital has no score. A vital with a `Reason` has no `Score`, no `MaxScore`, and no issues. For more information about each reason, see [Reasons a vital has no score](#vdm-health-check-reasons).
+ `Issues` – The problems that cost the vital points. A vital has up to 50 issues. When every issue is listed, their `Points` add up to the vital's `MaxScore` minus its `Score`.
+ `Title`, `Points`, and `RecommendationIds` – An issue is one problem, not one resource. `Title` names the problem, and `Points` is what it costs the vital. `RecommendationIds` lists up to 100 recommendations that fix the problem, one for each affected resource.

To list every recommendation of a vital, call `ListRecommendations` with the `VITAL` filter. For more information about listing recommendations, see [Listing recommendations using the AWS CLI](vdm-health-recommendations.md#vdm-health-recommendations-list-cli).

## Account and vital status
<a name="vdm-health-check-status"></a>

The account and each vital have a `Status`. The following table describes each value.


| Status | For the account | For a vital | 
| --- | --- | --- | 
| `HEALTHY` | Your score is at least 90% of the points of the scored vitals. | No issue is listed for the vital. | 
| `INFO` | Your score is at least 70% and less than 90% of those points. You have some opportunities to improve. | Not used for a vital. | 
| `WARNING` | Your score is less than 70% of those points. Your account needs attention. | One or more issues are listed for the vital. | 
| `INSUFFICIENT_DATA` | SES can't give a full assessment of your account. The response might still include a `Score`. | SES has no score for the vital. The vital has a `Reason`. | 

SES sets the account `Status` from your `Score` as a percentage of the total `MaxScore` of the vitals that it scored. At 90% or more, the status is `HEALTHY` only when the Delivery vital has a score and no vital has the reason `STALE`. Otherwise the status is `INSUFFICIENT_DATA`, and the response still includes a `Score`.

The account `Status` is `INSUFFICIENT_DATA` and the response has no `Score` in the following cases:
+ SES hasn't evaluated your account yet. Every vital has the reason `PENDING`, and the response has no `LastUpdatedTimestamp`.
+ SES can't score any vital.

SES can change how it sets the account status. In your own logic, use `Status` rather than these percentages.

## Reasons a vital has no score
<a name="vdm-health-check-reasons"></a>

A vital with the status `INSUFFICIENT_DATA` has one of the following values in `Reason`.


| Reason | Meaning | What to do | 
| --- | --- | --- | 
| `PENDING` | SES hasn't evaluated your account yet. | Check again later. | 
| `STALE` | SES couldn't complete an evaluation of the vital. | Check again later. If your account isn't sending email, the vital can stay stale until the account sends again. | 
| `NOT_APPLICABLE` | None of the vital's checks has a result for your account. This includes when you haven't sent enough email for the vital's checks. Unlike `PENDING` and `STALE`, this reason can last, and your `Score` leaves the vital out. The Delivery and Engagement vitals have this reason while Virtual Deliverability Manager isn't enabled. | Send email. SES scores the vital when it has a result for one of its checks. If Virtual Deliverability Manager isn't enabled, see [Account health when Virtual Deliverability Manager isn't enabled](vdm-health.md#vdm-health-vdm-off). | 

## Errors when checking account health
<a name="vdm-health-check-errors"></a>

The following table lists the errors that have a cause specific to account health.


| Error | Cause | What the console shows | 
| --- | --- | --- | 
| `NotFoundException` | Account health isn't available for your account in this Region. | "Account health is not available for this account." | 
| `AccessDeniedException` | Your IAM policy doesn't allow `ses:GetHealth`. For more information about the permissions for account health, see [Permissions for account health and recommendations](vdm-health-permissions.md). | "You don't have permission to view account health. Ask your administrator for the `ses:GetHealth` permission." | 