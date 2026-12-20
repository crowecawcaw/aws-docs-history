

# Account health and recommendations

Account health gives you one view of how your Amazon SES account is set up to send email and how your sending is performing. SES checks your account against email sending practices. It reports the result as a *health score*, a *status*, and a list of *recommendations*. Each recommendation describes one problem and how to fix it.

For some problems, SES proposes a change that it can make for you. SES makes the change only after you accept it, unless you choose automatic mode. For more information about proposed changes, see [Accepting or rejecting a proposed change](vdm-health-actions.md).

Your health score is an approximation based on the checks that SES runs. It changes as you send email, and it doesn't measure your deliverability or whether your email reaches the inbox. For more information about what the score does and doesn't tell you, see [Interpreting your health score](#vdm-health-interpreting).

You can use account health in the Amazon SES console, as explained in [Checking your account health using the Amazon SES console](vdm-health-check.md#vdm-health-check-console). You can also use it with the Amazon SES API v2 through the AWS Command Line Interface (AWS CLI) and the AWS SDKs. The console shows the same values that the API returns.

## How account health works
<a name="vdm-health-how-it-works"></a>

Your account health has up to three *vitals*. Each vital covers one area of your sending.


| Vital | API value | What it covers | 
| --- | --- | --- | 
| Sender readiness | `READINESS` | How your account is set up to send email. Examples are a verified sending domain, a configuration set for your email, and engagement tracking turned on. SES scores this vital from your account's setup. | 
| Delivery | `DELIVERY` | How your account handles email that can't be delivered, such as whether your account suppresses addresses that bounced. SES scores this vital from your account's settings and from the email that you send. | 
| Engagement | `ENGAGEMENT` | How recipients respond to your email, such as how often they report it as spam. SES scores this vital from the email that you send. | 

The three vitals share 100 points. A problem that SES finds takes points away from its vital, and the vital keeps the rest. Your health score is the sum of the points that your vitals keep.

When SES can't score a vital, it leaves the vital out of your score. Your score is then out of the points of the vitals that SES can score, which is less than 100. For example, when SES has no result for the Delivery and Engagement vitals, it scores your account on Sender readiness only.

Account health uses the following terms.


| Term | Meaning | 
| --- | --- | 
| Health score | A number for your account in one AWS Region. It is out of 100 when SES can score every vital. | 
| Status | A summary of whether your account needs attention, such as `HEALTHY` or `WARNING`. Your account has a status, and so does each vital. A recommendation has a status of its own, which says whether the recommendation is open, waiting for you, or fixed. | 
| Issue | One problem that takes points from a vital. An issue has a title, the points that it takes, and the recommendations for the resources that it affects. | 
| Recommendation | One finding about one resource, such as a sending domain, or about your whole account. Each recommendation has an *impact*, which is the assessment by SES of how much the problem can affect your sending. | 
| Action | A change that SES proposes to fix a recommendation, and that SES can make for you. | 
| History event | One entry in the history of a recommendation: what SES observed, a decision or a change, or the result. | 

Account health and recommendations belong to your account in the AWS Region that you call. To check another Region, call the operation in that Region, or change the Region in the console.

## Interpreting your health score
<a name="vdm-health-interpreting"></a>

Your health score is an approximation of how well your account follows the sending practices that SES checks. It doesn't measure your deliverability, and it can change from one evaluation to the next. Keep the following in mind when you read it.

The score is based on a set of checks  
SES calculates the score from specific checks of your account's setup and of the email that you send. It doesn't cover everything that affects delivery. Mailbox providers decide what to do with your email, and they use information that SES doesn't have. A high score doesn't indicate that your email reaches the inbox. A lower score doesn't indicate that your email is blocked.

A high score doesn't mean that nothing needs attention  
A recommendation can describe a problem that takes no points from your score. A high score, or the status `HEALTHY`, doesn't tell you whether you have a recommendation with a high impact. It also doesn't tell you whether your bounce and complaint rates are within the limits that SES sets, or whether your account is under review. Review your open recommendations and your reputation metrics even when your score is high. For more information about the reputation metrics, see [Monitoring your Amazon SES sender reputation](monitor-sender-reputation.md).

The score changes as you send  
SES calculates the Engagement vital, and some checks of the Delivery vital, from email that you sent recently. A campaign to a different audience, a change in how much you send, or a period without sending can each change your score. The score changes at the next evaluation, even when your account's setup stays the same.

A vital can have no score  
SES scores a vital only when it has a result for at least one of the vital's checks. Some checks need a minimum amount of recent email, so a vital can have no score while you send little. A vital with no score doesn't indicate a problem with your sending. While the Delivery vital has no score, the status of your account can't be `HEALTHY`, regardless of your score.

Complaints are counted where they are reported  
SES counts spam complaints only for email that you send to mailbox providers that report complaints to SES.

The score is updated only while you send  
SES evaluates your account at intervals, typically about once a day, and only while the account is sending email. A change that you make, such as fixing a problem, shows in your score after the next evaluation. If your account isn't sending email, your account health stays as it was at the last evaluation. A fix doesn't show until the account sends again. To see when SES last updated your account health, check **Last updated** in the console, or `LastUpdatedTimestamp` in the API.

The score isn't always out of 100  
Your score is out of the points of the vitals that SES can score. Compare the score with that total, not with 100. For more information about reading the total, see [Reading the response](vdm-health-check.md#vdm-health-check-response).

How the score is calculated can change  
SES can add checks, for example when mailbox providers change their requirements. SES can also change the points for each vital and how it sets the status. Your score can change when you changed nothing. If you write code that reads account health, read the points and the status from each response instead of storing your own copy of them.

Because of this, use the score to see where to look, and not as a pass or fail result:
+ Follow the trend of your score and the status of your account, rather than a single value.
+ To decide whether to act, look at your open recommendations and the impact of each one. For more information about reviewing recommendations, see [Reviewing recommendations](vdm-health-recommendations.md).
+ To be notified when you need to act, don't watch the score. Use the events that SES sends for recommendations, as explained in [Getting notified about recommendations](#vdm-health-notifications).
+ Keep monitoring your reputation metrics. The health score doesn't replace them.

## Getting notified about recommendations
<a name="vdm-health-notifications"></a>

You can find out that your account needs attention without checking the console. Use the events that SES sends to Amazon EventBridge when it opens or resolves a recommendation. Each event includes the impact of the recommendation, which is `LOW`, `MEDIUM`, or `HIGH`. With an EventBridge rule that matches on the impact, you can be notified only about the recommendations that need you to act. For the steps, and for what these events don't tell you, see [Getting notified about Virtual Deliverability Manager advisor recommendations based on impact](monitoring-eventbridge.md#eventbridge-advisor-impact).

Use these events, and not your health score, to decide when to act. A change in the score doesn't tell you what happened or how much it matters.

## Prerequisites for account health
<a name="vdm-health-prerequisites"></a>
+ You need permission to call the account health and recommendation operations. For more information about these permissions, see [Permissions for account health and recommendations](vdm-health-permissions.md).
+ To get the Delivery and Engagement vitals, every recommendation, and proposed changes, enable Virtual Deliverability Manager for your account. Without it, SES scores Sender readiness only, as explained in [Account health when Virtual Deliverability Manager isn't enabled](#vdm-health-vdm-off). For pricing information, see [Amazon SES Pricing](https://aws.amazon.com/ses/pricing/).
+ SES scores the Engagement vital from the email that you send. This vital can have no score until you have sent enough email.

### Account health when Virtual Deliverability Manager isn't enabled
<a name="vdm-health-vdm-off"></a>

If you haven't enabled Virtual Deliverability Manager for your account, account health covers your account's setup only:
+ SES scores the Sender readiness vital only. The Delivery and Engagement vitals have no score, and the status of your account can't be `HEALTHY`.
+ You see recommendations about your account's setup. SES doesn't check for, or show, the recommendations that depend on Virtual Deliverability Manager data, such as recommendations about complaint rates, delayed email, and blocklists.
+ You can't accept or reject a proposed change.

In the console, the page states that Virtual Deliverability Manager isn't enabled and that your score covers Sender readiness only.

After you enable or disable Virtual Deliverability Manager, your account health changes the next time that SES evaluates your account. For more information about enabling Virtual Deliverability Manager, see [Getting started with Virtual Deliverability Manager](vdm-get-started.md).

**Topics**
+ [How account health works](#vdm-health-how-it-works)
+ [Interpreting your health score](#vdm-health-interpreting)
+ [Getting notified about recommendations](#vdm-health-notifications)
+ [Prerequisites for account health](#vdm-health-prerequisites)
+ [Checking your account health](vdm-health-check.md)
+ [Reviewing recommendations](vdm-health-recommendations.md)
+ [Accepting or rejecting a proposed change](vdm-health-actions.md)
+ [Permissions for account health and recommendations](vdm-health-permissions.md)