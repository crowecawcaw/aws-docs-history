

# Accepting or rejecting a proposed change

When Amazon SES can make the change that fixes a recommendation, the recommendation waits for your decision. You can accept the change, and SES makes it, or you can reject it. To record a decision, Virtual Deliverability Manager must be enabled for your account.

Before you accept, read the action's description, which says what SES changes. When a change turns on a feature that might have its own charge, the recommendation's description says so.

**Important**  
SES makes an accepted change itself, not with the permissions of the principal who accepts it. For more information about controlling who can accept a change, see [Permissions for account health and recommendations](vdm-health-permissions.md).

## Recommendation lifecycle
<a name="vdm-health-actions-lifecycle"></a>

A recommendation without a proposed change is `OPEN` until SES no longer detects the problem, and then it's `FIXED`.

A recommendation with a proposed change has one of the following statuses.


| Status | Meaning | 
| --- | --- | 
| `PENDING_REVIEW` | SES is waiting for your decision. | 
| `ACCEPTED` | You accepted the change, and SES makes it. | 
| `MONITORING` | SES made the change and is checking whether the problem is gone. | 
| `FIXED` | The recommendation's success condition holds. | 
| `REJECTED` | You rejected the change. SES doesn't make it, and the recommendation stays `REJECTED` until it expires. | 

After you accept, SES makes the change. Over the following days, it checks whether the problem is gone. The recommendation is `MONITORING` while SES checks, and `FIXED` when the success condition holds.

Each decision that you record and each change that SES makes appears in the history of the recommendation. For more information about the history, see [Viewing the history of a recommendation](vdm-health-recommendations.md#vdm-health-recommendations-history).

When you accept a change, you authorize SES to make it in your account. When you turn on automatic mode, you authorize SES to make each eligible change. Your approval is the permission. SES doesn't check whether you can call the operation that the change uses, such as `PutAccountSuppressionAttributes`. An IAM policy or a service control policy that denies that operation doesn't stop the change. To control who can approve changes, use `ses:UpdateRecommendation` and `ses:PutAccountVdmAttributes`, as described in [Permissions for account health and recommendations](vdm-health-permissions.md).

AWS CloudTrail records your `UpdateRecommendation` and `PutAccountVdmAttributes` calls. The change that SES makes isn't recorded as a separate CloudTrail event. It appears in the history of the recommendation.

## Accepting or rejecting a change using the Amazon SES console
<a name="vdm-health-actions-console"></a>

Use the following procedure to accept or reject a proposed change in the Amazon SES console.

**To accept or reject a proposed change using the Amazon SES console**

1. Sign in to the AWS Management Console and open the Amazon SES console at [https://console.aws.amazon.com/ses/](https://console.aws.amazon.com/ses/).

1. In the left navigation pane, choose **Advisor** under **Virtual Deliverability Manager**.

1. Choose a recommendation whose status is **Waiting for your review**.

1. In the **Proposed change** section, choose **Review proposed change**. The dialog shows the **Exact change**.

1. Choose one of the following:
   + **Approve** – SES makes the change.
   + **Reject** – SES doesn't make the change.

## Accepting or rejecting a change using the AWS CLI
<a name="vdm-health-actions-cli"></a>

To record a decision, use the [UpdateRecommendation](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_UpdateRecommendation.html) operation with the recommendation ID and your decision in `Status`. `Status` is required. The response is empty.

The following AWS Command Line Interface (AWS CLI) example accepts a proposed change. Replace the recommendation ID with the ID of your recommendation:

```bash
aws sesv2 update-recommendation \
    --recommendation-id {{a1b2c3d4-5678-90ab-cdef-EXAMPLE44444}} \
    --status ACCEPTED \
    --region us-east-1
```


| `Status` | When you can send it | What happens | 
| --- | --- | --- | 
| `ACCEPTED` | The recommendation is `PENDING_REVIEW`. | The recommendation moves to `ACCEPTED`, and SES makes the change. | 
| `REJECTED` | The recommendation is `PENDING_REVIEW`. | SES doesn't make the change and doesn't offer it again for this recommendation. You can still make the change yourself. The recommendation keeps the status `REJECTED` and lowers your score until it expires, about 30 days after SES last updates it. | 

Sending the decision that is already recorded succeeds and changes nothing, so a retried call is safe. To check the result, call `GetRecommendation` or `ListRecommendationEvents`.

SES doesn't undo a change that it made, and `UpdateRecommendation` doesn't accept the status `REVERTED`. To undo a change, change the setting back yourself. The description of the action says what SES changed.

## Choosing manual or automatic mode
<a name="vdm-health-actions-automatic"></a>

Manual mode is the default. In manual mode, every proposed change waits for your decision.

In automatic mode, SES makes a proposed change without waiting for your decision only when the change can be reversed (its `Reversibility` is `REVERSIBLE`). Automatic mode applies only to recommendations that SES creates after you turn it on. Some changes always wait for your decision, including every change that can't be reversed.

**Important**  
In automatic mode, you don't review a change before SES makes it. To review every change before SES makes it, including whether it can add charges, stay in manual mode.

Use the following procedure to choose the mode in the Amazon SES console. Choose automatic mode if you want SES to make the changes that can be reversed without waiting for your decision.

**To choose the mode using the Amazon SES console**

1. Sign in to the AWS Management Console and open the Amazon SES console at [https://console.aws.amazon.com/ses/](https://console.aws.amazon.com/ses/).

1. In the left navigation pane, choose **Advisor** under **Virtual Deliverability Manager**.

1. Choose **Action settings**.

1. Under **Action mode**, choose **Manual** or **Automatic**.

1. Choose **Save**.

The mode is the `ActionMode` member of `GuardianAttributes` in your Virtual Deliverability Manager attributes. You save it with the [PutAccountVdmAttributes](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_PutAccountVdmAttributes.html) operation, and the [GetAccount](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_GetAccount.html) operation returns it.

**Important**  
`PutAccountVdmAttributes` replaces all of your Virtual Deliverability Manager attributes. Include every value that you want to keep. An attribute that you leave out is turned off, and leaving out `ActionMode` sets manual mode.

Use the following procedure to turn on automatic mode with the AWS CLI. You need permission to call `GetAccount` and `PutAccountVdmAttributes`.

**To turn on automatic mode using the AWS CLI**

1. Save your current Virtual Deliverability Manager attributes to a file:

   ```bash
   aws sesv2 get-account \
       --query "{VdmAttributes: VdmAttributes}" \
       --region us-east-1 > attributes.json
   ```

1. In the file, add `"ActionMode": "AUTO"` to `GuardianAttributes`, and change nothing else. The file then resembles the following example, with your own values:

   ```json
   {
       "VdmAttributes": {
           "VdmEnabled": "ENABLED",
           "DashboardAttributes": {
               "EngagementMetrics": "ENABLED"
           },
           "GuardianAttributes": {
               "OptimizedSharedDelivery": "ENABLED",
               "ActionMode": "AUTO"
           }
       }
   }
   ```

1. Save the attributes:

   ```bash
   aws sesv2 put-account-vdm-attributes \
       --cli-input-json file://attributes.json \
       --region us-east-1
   ```

1. Verify the mode:

   ```bash
   aws sesv2 get-account \
       --query "VdmAttributes.GuardianAttributes" \
       --region us-east-1
   ```

   The command returns output that resembles the following example:

   ```json
   {
       "OptimizedSharedDelivery": "ENABLED",
       "ActionMode": "AUTO"
   }
   ```


| `ActionMode` | Meaning | 
| --- | --- | 
| `MANUAL` | Every proposed change waits for your decision. This is the default. | 
| `AUTO` | SES can make a proposed change that can be reversed without waiting for your decision. | 

## Errors when accepting or rejecting a change
<a name="vdm-health-actions-errors"></a>


| Error | Cause | 
| --- | --- | 
| `NotFoundException` | The recommendation doesn't exist in this account and Region, it has no change to accept or reject, or Virtual Deliverability Manager isn't enabled for your account. | 
| `ConflictException` | The recommendation isn't waiting for a decision. | 