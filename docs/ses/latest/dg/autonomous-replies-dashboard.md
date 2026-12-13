

# Dashboard and testing

The Autonomous Replies dashboard shows the status of your Autonomous Replies resources and automatic replies in the current Region, and lets you test a reply configuration before you rely on it. To open it, in the navigation pane of the SES console, choose **Autonomous replies**, then **Dashboard**.

## Service overview
<a name="autonomous-replies-dashboard-overview"></a>

Shows the status of the Autonomous Replies resources in the account, and **Auto replies (last 24 hours)**.

## Successful replies and Unsuccessful replies
<a name="autonomous-replies-dashboard-charts"></a>

Two charts from Amazon CloudWatch metrics for the last 7 days:
+ **Successful replies**: automatic replies that the account sent.
+ **Unsuccessful replies**: automatic replies the account didn't send. These are either skipped or failed.
  + **Skipped**: SES or your reply engine decided not to answer. Examples are an automatic message such as an out-of-office reply, an unauthenticated sender, or a reply engine that returned `NO_REPLY`, `CLOSE_CONVERSATION`, or `STOP`.
  + **Failed**: your reply engine didn't return a valid answer in time, or SES couldn't send the reply.

The charts use the Mail Manager metrics `ReplySent`, `ReplySkipped`, and `ReplyFailed`. SES publishes them at the account and rule-set level, with an optional `Reason` dimension, and their unit is `Count`.


| Metric | What it counts | Reason values | 
| --- | --- | --- | 
| ReplySent | Automatic replies SES sent. | None. | 
| ReplySkipped | Messages SES or your reply engine chose not to answer. | `UnauthenticatedSender`, `AutoSubmitted`, `EngineNoReply`, `EngineStop`, `EngineCloseConversation`. | 
| ReplyFailed | Replies SES couldn't send. | `SESRejected`, `EngineFailure`, `InvalidPayload`. | 

Choose **View in CloudWatch** to break them down.

To be notified when replies fail, create a CloudWatch alarm on `ReplyFailed`. For more information about alarms, see [Using CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html).

## Reply configurations
<a name="autonomous-replies-dashboard-configurations"></a>

Lists every automatic reply configured in the account, one card for each Reply action. Each card is titled with its reply address, for example `reply@example.com`. Use **Search reply addresses** to find one. Each card shows the following fields.


| Field | Description | 
| --- | --- | 
| Replies on | Sent email, Received email, or Sent and received email | 
| Replies written by agent or Replies written by Lambda | The reply engine. Links open the Amazon Bedrock AgentCore console or the Lambda console. | 
| Reply action in rule set and Reply action in rule | The Mail Manager rule set and rule that carry the Reply action | 
| Replies with configuration set | The configuration set the Reply action sends with | 
| Used in ingress point | The ingress endpoint that uses the rule set, if any | 

Select a card, then choose **Configure reply** to edit the rule set, or **Test** to send a test message. If no rule set in the account has a Reply action, the section shows **No reply configurations**.

Choose **Search archived messages** to open the Mail Manager archive search, or **Bedrock AgentCore console** to open your agents.

## Testing a reply configuration
<a name="autonomous-replies-dashboard-testing"></a>

A test sends a message that should trigger an automatic reply, so you can confirm that SES invokes your reply engine and delivers its answer. There are two tests, one for each way a conversation starts. Run **Test reply on sent email** if your configuration answers replies to email you send, **Test reply on received email** if it answers email you receive, or run both if it answers both.

**To open the test panel**

1. Under **Reply configurations**, select the card for the configuration you want to test.

1. Choose **Test**.

1. Check the panel for a warning. If the Reply action names no configuration set, or the configuration set has message threading turned off, the panel shows a warning, and SES doesn't answer replies to the test message because it has no `Reply-To` address. Fix the configuration set before you run the sent email test.

The **Test reply configuration** panel shows the configuration's details, including its Reply-To local part prefix and display name, and **What will happen** for the test you choose.

### Test reply on sent email
<a name="autonomous-replies-dashboard-test-sent"></a>

SES sends a message from this account. You open the recipient mailbox and reply to it, and your reply engine answers that reply in the same thread.

**To send the test message**

1. For **From**, choose a verified identity to send from.

1. Enter the **Local part** of the sending address.

1. For **To**, enter a recipient address whose mailbox you can open.

1. (Optional) For **CC** and **BCC**, enter more recipients. Separate several addresses with a comma.

1. For **Subject**, enter a subject.

1. For **Email body**, enter a message.

1. Choose **Send test email**.

**To reply and check the answer**

1. In the recipient mailbox, find the test message.

1. (Optional) Confirm that the message has a `Reply-To` address on your custom MAIL FROM domain. If you have no custom MAIL FROM domain, the address is on an SES-owned domain. For more information about custom MAIL FROM domains, see [Using a custom MAIL FROM domain](mail-from.md).

1. In that mailbox, reply to the test message.

1. In that mailbox, wait for the answer from your reply engine.

The test succeeded if both of these are true:
+ An answer from your reply engine arrives in the same email thread.
+ The **Successful replies** chart counts it.

A reply engine can take up to 930 seconds (15.5 minutes) to answer, so wait at least that long before you treat a test as failed. For more information about reply engine limits, see [Limits](autonomous-replies-reply-engine.md#autonomous-replies-reply-engine-limits).

The test failed if either of these is true:
+ No answer arrives after that time.
+ The dashboard counts the reply as **Skipped** or **Failed**.

### Test reply on received email
<a name="autonomous-replies-dashboard-test-received"></a>

You send a new message to the reply address shown in the panel. The ingress endpoint receives it, the rule set invokes your reply engine, and the answer arrives at the address you sent from.

**Note**  
If no ingress endpoint uses the rule set, the panel shows **No ingress endpoint uses this rule set**. Create an ingress endpoint with the setup wizard before you test. For more information about the setup wizard, see [Setting up Autonomous Replies with the setup wizard](autonomous-replies-setup.md).

**To run the received email test**

1. Choose **Open mail client**, or open any mail client.

1. Send a message to the reply address shown in the panel, with any subject and body.

1. In your mail client, wait for the answer at the address you sent from.

**Note**  
The reply address you send to depends on your configuration. When your configuration answers email you send and receive, the reply address is on your domain, so the domain must publish the ingress endpoint's Mail Exchange (MX) record for your test message to reach the endpoint. The panel reminds you to publish this record. When your configuration answers only email you receive, send the test message to the ingress endpoint address directly.

The test succeeded if both of these are true:
+ An answer from your reply engine arrives at the address you sent from.
+ The **Successful replies** chart counts it.

A reply engine can take up to 930 seconds (15.5 minutes) to answer, so wait at least that long before you treat a test as failed. For more information about reply engine limits, see [Limits](autonomous-replies-reply-engine.md#autonomous-replies-reply-engine-limits).

The test failed if either of these is true:
+ No answer arrives after that time.
+ The dashboard counts the reply as **Skipped** or **Failed**.

### If a test fails
<a name="autonomous-replies-dashboard-test-failed"></a>

On the dashboard, check whether the reply is counted as **Skipped** or **Failed**. Choose **View in CloudWatch** and check the `Reason` dimension. The reason points to the cause.
+ **Skipped**: in a test, this is usually because you sent from an address whose domain doesn't pass DKIM or SPF, your mail client marked the reply as automatic, or your reply engine returned `NO_REPLY`, `CLOSE_CONVERSATION`, or `STOP`. Send from a regular mailbox at an authenticated domain, or check your reply engine's logic.
+ **Failed**: find the reason and act on it.
  + `SESRejected`: confirm that the reply-from identity is verified and that sending isn't paused for the account or the configuration set.
  + `EngineFailure`: confirm that your reply engine returns the required response format, and review its logs.
  + `InvalidPayload`: check for an oversized message or more than one `From` address in the test email.
+ Nothing counted: the message didn't reach SES. For the sent email test, check the `Reply-To` address on the message you replied to. For the received email test, check that an ingress endpoint uses the rule set, and, when you answer email you send and receive, that the domain's MX record points at that endpoint.

A Reply action logged with `action_status` of `SUCCESS` doesn't prove a reply was sent, because SES also logs a skipped reply as `SUCCESS`. Confirm the answer from the metrics or the recipient's mailbox.

For more information about troubleshooting Autonomous Replies, see [Troubleshooting Autonomous Replies](autonomous-replies-troubleshooting.md).