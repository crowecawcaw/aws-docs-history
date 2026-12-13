

# How Autonomous Replies works

Autonomous Replies uses standard SES outbound and Mail Manager resources. The setup wizard creates and connects them for you.

The following table describes each building block.


| Building block | What it does | 
| --- | --- | 
| Message threading | A setting on an SES configuration set. When it's on, SES gives each message sent with the configuration set its own `Reply-To` address on your custom MAIL FROM domain, or on an SES-owned domain if the identity has none, and adds an `X-SES-CONVERSATION-ID` header. This is how SES matches each reply to the message and conversation it belongs to. For more information about custom MAIL FROM domains, see [Using a custom MAIL FROM domain](mail-from.md). | 
| Reply action | A Mail Manager rule action. It passes each matching email to a reply engine and sends the reply engine's answer back in the same thread. | 
| Reply engine | What writes the answer: an Amazon Bedrock AgentCore harness, an agent on Amazon Bedrock AgentCore Runtime, or a Lambda function. A function can run your own logic, return a fixed message, or call an agent hosted outside of Amazon Bedrock AgentCore. | 
| Ingress endpoint | A Mail Manager endpoint that receives new email sent to your domain. Needed only to answer email you receive. | 
| Conversation archive | Optional. A Mail Manager archive that stores the email you send, the replies you receive, and the automatic replies, so you can search and export a whole conversation. | 

## Ways to use Autonomous Replies
<a name="autonomous-replies-ways"></a>

There are three ways to use Autonomous Replies, and they differ by where the conversation starts. You can answer replies to the email you send, answer new email sent to an address on your domain, or answer both with one setup. The following sections describe how email flows through each one.


| Way | Where the conversation starts | Example | 
| --- | --- | --- | 
| Replies to email you send | A recipient replies to an email you sent with SES | You send a booking confirmation from `news@example.com`. The customer replies "Can I move this to Friday?", and your reply engine answers in the same thread. | 
| New email you receive | Someone writes to an address at your ingress endpoint | A customer writes to `bookings@example.com` to ask about opening hours, and your reply engine answers. | 
| Both | Either of the above, with one setup | Your reply engine answers replies to your confirmations and new questions sent to `bookings@example.com`, through one rule set. | 

### Replies to email you send
<a name="autonomous-replies-flow-send"></a>

For example, a customer replies to a booking confirmation you sent from `news@example.com`.

SES threads and answers replies to the email you send as follows:

1. Your application sends email with a configuration set that has message threading turned on.

1. SES adds a threaded `Reply-To` address to the message.

1. The recipient replies to the `Reply-To` address.

1. SES matches the reply to its thread and runs the configuration set's reply rule set.

1. The Reply action invokes your reply engine, and SES sends its answer in the same thread.

No ingress endpoint is needed. In this mode, SES answers only replies to email you sent with the threading configuration set. It doesn't answer new email that someone sends you without replying to one of your messages. To answer that email too, see [Replies to email you send and receive](#autonomous-replies-flow-both).

### New email you receive
<a name="autonomous-replies-flow-receive"></a>

For example, a customer writes to `bookings@example.com` to ask about opening hours.

A Mail Manager ingress endpoint receives and answers new email sent to your domain as follows:

1. A sender writes to an address at your Mail Manager ingress endpoint, such as `bookings@example.com`.

1. The ingress endpoint accepts the message according to its traffic policy.

1. The endpoint's rule set runs the Reply action, which invokes your reply engine.

1. SES sends the answer to the sender.

The endpoint answers only the email delivered to it. SES does not answer replies to the email you send unless you also turn on threading.

### Replies to email you send and receive
<a name="autonomous-replies-flow-both"></a>

For example, your reply engine answers both replies to your booking confirmations and new questions sent to `bookings@example.com`.

When you answer both, the reply address on the email you send is on your domain. The MX record delivers replies to the same ingress endpoint that receives new email. One rule set handles both kinds of message, and SES sends one answer for each message, even if it arrives both ways.

## What SES decides for you
<a name="autonomous-replies-decisions"></a>

In every scope, SES applies these rules before and after it invokes your reply engine:
+ **SES safeguards every reply.** SES answers only authenticated senders (see the safeguards for how they're authenticated), doesn't answer automatic, list, or bulk email, and chooses the recipient and sender of every reply, so your reply engine can't redirect it or start a new conversation. For more information about these safeguards, see [Safeguards](#autonomous-replies-safeguards).
+ **One reply per message.** SES sends one reply for each received message, even when it was sent to several of your addresses.
+ **The response format is strict.** SES rejects a response that doesn't match [The reply engine contract](autonomous-replies-reply-engine.md), and sends no reply.

## Safeguards
<a name="autonomous-replies-safeguards"></a>

SES applies these protections to every automatic reply, whatever your reply engine returns.
+ **No replies to automatic messages.** To prevent mail loops, SES doesn't answer automatic, list, or bulk email. SES skips a message when any of the following is true:
  + It has an empty MAIL FROM or null return path.
  + Its `Auto-Submitted` header has a value other than `no`.
  + It has a `List-Id`, `List-Unsubscribe`, or `List-Post` header.
  + It has an `X-Auto-Response-Suppress` or `X-SES-Auto-Reply` header.
  + Its `Precedence` value is `bulk`, `list`, or `junk`.
  + It is already marked as an SES automatic reply.
+ **No replies to unauthenticated senders.** SES answers a reply to the email you send, or new email that it receives from the internet through an open ingress endpoint, only when the message passes DomainKeys Identified Mail (DKIM) or Sender Policy Framework (SPF) aligned with its `From` domain. When SES answers a reply at its `Reply-To` address, that domain must be authenticated too. For an ingress endpoint that authenticates senders, that endpoint authentication replaces this check.
+ **SES chooses the recipient and the sender.** Your reply engine can't choose who the reply goes to or who it comes from. The reply goes to the `From` address of the message. For a reply to email you sent, SES sends the answer to the `Reply-To` address instead only when that address was a recipient of your original message. For new email that someone sends to your address, SES answers the `From` address and ignores a different `Reply-To` address, unless the ingress endpoint authenticates senders. Then SES answers the `Reply-To` address. SES ignores the address fields (`to`, `from`, `recipients`, and `replyTo`) in the reply engine's response, and always replies within the conversation.
+ **Trusted conversation headers.** SES keeps the `X-SES-Outgoing` and `X-SES-MESSAGE-ID` headers, strips any other `X-SES-*` and conversation headers that a sender includes, and writes its own trusted values, so a sender can't spoof the conversation.
+ **Subject sanitizing.** SES strips carriage returns, line feeds, and tabs from a reply subject, which prevents header injection.
+ **Attachment content types.** A reply can carry attachments only from an allowed list of content types. Active and executable content is not allowed.

## Limits
<a name="autonomous-replies-limits"></a>

The following limits apply to each automatic reply.
+ **Size limits.** The request payload to the reply engine can be up to 4.5 MB, and the reply engine's response up to 5 MB. A reply body is up to 256 KB, and the context is up to 8 KB, with keys up to 64 characters and values up to 256 printable ASCII characters.
+ **Attachments.** A reply can carry up to five attachments.
+ **Subject length.** A reply subject is up to 250 characters.
+ **Limited conversation history.** The conversation history SES sends to the reply engine in `previousReplies` is the five most recent emails SES sent to that sender in the conversation, up to 2 MB in total.
+ **Bounded retries.** SES retries a failed reply engine call for up to 36 hours by default. To change this, set the Reply action's `RetryTimeMinutes`, from 0 to 2,160 minutes.
+ **Turns per sender.** Each sender can reply up to 30 times in one conversation. SES refuses the next reply with `550 5.7.1 Delivery not authorized`. Other recipients of the same message have their own 30 turns. Replies that arrive at the same time can occasionally exceed the limit.
+ **Reply engine timeout.** Your reply engine has 930 seconds (15.5 minutes) to answer.
+ **Conversation retention.** SES keeps the threading state of each message for 60 days after it's written. A reply to a message older than that no longer matches its conversation and isn't answered.
+ **Amazon Bedrock AgentCore harness.** A harness response must end with `end_turn`. If the harness reports `max_iterations_exceeded`, SES treats it as a permanent error and doesn't reply.

For more information about the size and attachment limits and the response format, see [The reply engine contract](autonomous-replies-reply-engine.md).

## Resources that Autonomous Replies sets up
<a name="autonomous-replies-resources"></a>

The setup wizard creates, or reuses, standard Amazon SES, Mail Manager, IAM, and Lambda resources in your account and AWS Region, and connects them. Each resource stays visible and editable in its own console page and API, and you pay for it at its normal rate. If you delete a resource that Autonomous Replies uses, the replies that depend on it stop.

The following table lists every resource, which way of using Autonomous Replies needs it (replies to email you send, email you receive, or both), and how the wizard configures it.


| Resource | Service | Needed for | How the wizard configures it | 
| --- | --- | --- | --- | 
| Verified identity | SES | All | The reply-from domain or email address. The wizard creates and verifies it only if you choose **Verify a domain or email address**. | 
| Configuration set | SES | All | `TrackingOptions.MessageThreading` with `Status` set to `ENABLED`, `ReplyRuleSetArn` set to the rule set in the following examples, and the optional `ReplyToLocalPartPrefix` and `ReplyToDisplayName`. With archiving on, `ArchivingOptions.ArchiveArn` points at the archive. The Reply action also sends its replies with this configuration set, so replies stay in the same conversation. | 
| Default configuration set of the identity | SES | Optional | Set only if you choose **Use as default configuration set**. | 
| Traffic policy | Mail Manager | Email you receive, Both | Default action `ALLOW` and no policy statements, so the endpoint accepts all email for the domain. | 
| Ingress endpoint | Mail Manager | Email you receive, Both | An open (unauthenticated) ingress endpoint that uses the traffic policy and the rule set. Its A record is the target of the domain's MX record. | 
| Rule set | Mail Manager | All | One rule, `autonomous-replies`, with a Reply action. If that name is already taken, the wizard appends a numeric suffix (`-2`, `-3`, and so on). For email you send only, the configuration set's `ReplyRuleSetArn` points at it and no ingress endpoint uses it. If you choose an existing ingress endpoint, the wizard adds this rule to the endpoint's existing rule set instead of creating one. | 
| Reply action | Mail Manager | All | Inside the rule. `Engine` names your reply engine, `FromEmailAddress` is the reply-from address, `ConfigurationSetName` is the configuration set, `RoleArn` is the IAM role, and `ActionFailurePolicy` is `CONTINUE`. The wizard leaves `RetryTimeMinutes` at its default of 36 hours. | 
| Archive action | Mail Manager | Optional | The wizard adds this action to the rule when you turn on message storage. | 
| Archive | Mail Manager | Optional | The wizard creates it if you choose **Create new archive**, with a default retention of 6 months and an optional customer managed AWS KMS key. | 
| IAM role and policy | IAM | All | A role that only SES can assume, limited by `aws:SourceAccount` and by `aws:SourceArn` to the rule set. Its managed policy allows invoking only the chosen reply engine, and `ses:SendEmail` and `ses:SendRawEmail`. | 
| Lambda function | Lambda | Optional | The wizard creates the function with Python starter code if you choose **Create new Lambda function**. | 
| MX record | Route 53 | Optional | The wizard publishes it if you choose **Publish the MX record to Route 53**. | 

The wizard never creates the agent. Your Amazon Bedrock AgentCore harness, or your agent on AgentCore Runtime, must already exist.

The following examples show the shape of the two resources that do the work, with example names and IDs.

The following JSON example shows the rule set, with one Reply rule:

```json
{
  "RuleSetName": "example-com-rules",
  "Rules": [
    {
      "Name": "autonomous-replies",
      "Actions": [
        {
          "Reply": {
            "RoleArn": "arn:aws:iam::111122223333:role/example-com-reply-role",
            "Engine": {
              "AgentCoreRuntime": {
                "AgentRuntimeArn": "arn:aws:bedrock-agentcore:us-east-1:111122223333:runtime/booking_agent-abc123"
              }
            },
            "FromEmailAddress": "reply@example.com",
            "ConfigurationSetName": "example-com-threading",
            "ActionFailurePolicy": "CONTINUE"
          }
        }
      ]
    }
  ]
}
```

The following JSON example shows the configuration set, with message threading and archiving:

```json
{
  "ConfigurationSetName": "example-com-threading",
  "TrackingOptions": {
    "MessageThreading": {
      "Status": "ENABLED",
      "ReplyToLocalPartPrefix": "reply",
      "ReplyToDisplayName": "Example Store",
      "ReplyRuleSetArn": "arn:aws:ses:us-east-1:111122223333:mailmanager-rule-set/rs-abc123"
    }
  },
  "ArchivingOptions": {
    "ArchiveArn": "arn:aws:ses:us-east-1:111122223333:mailmanager-archive/a-abc123"
  }
}
```

For more information about the message threading fields, see *Using message threading for automatic replies*. For more information about the Reply action, see [Rule actions](eb-rules-actions.md).