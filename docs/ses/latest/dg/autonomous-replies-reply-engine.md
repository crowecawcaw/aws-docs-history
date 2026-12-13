

# The reply engine contract

Your reply engine doesn't need to know anything about SMTP. All three kinds of reply engine receive the same event and return the same JSON response:
+ **Amazon Bedrock AgentCore harness**: use it when you want AgentCore to manage the agent loop, tools, skills, and session. You can name a harness qualifier. The default is `DEFAULT`. If your harness uses a `before_invocation` lifecycle hook, the harness passes the hook at most 64 KiB of the request. Long threads, and threads that carry `previousReplies`, can pass that limit, and the hook then receives no messages. The reply engine itself still receives the full request.
+ **Amazon Bedrock AgentCore Runtime**: use it when an agent interprets free-form requests, calls approved tools, or drafts an answer from several sources. You can name a runtime qualifier. The default is `DEFAULT`.
+ **AWS Lambda**: SES invokes the function synchronously. Use it when your code classifies the request, reads trusted business data, and builds the answer.

AgentCore harness and AgentCore Runtime reply engines reuse one session for the turns and retries of each recipient's thread in a conversation.

## Input
<a name="autonomous-replies-reply-engine-input"></a>

The reply engine receives an event in the same shape as SES email receiving events, with the full Multipurpose Internet Mail Extensions (MIME) content of the message, up to 4.5 MB. The following JSON event shows what your reply engine receives:

```json
{
  "Records": [
    {
      "eventSource": "aws:ses",
      "eventVersion": "1.0",
      "ses": {
        "mail": { "...": "message metadata and common headers" },
        "receipt": { "...": "recipients, authentication results, and the reply engine" },
        "content": "<the full MIME message>",
        "previousReplies": [
          {
            "messageId": "010001a117b13851-659d26c3",
            "sentAt": "2026-11-29T18:40:04.112Z",
            "body": "<an earlier automatic reply, as plain text>"
          }
        ]
      }
    }
  ]
}
```

`ses.receipt` lists every recipient the rule selected. `ses.content` is the message after any earlier rule actions changed it. Parse it with a MIME library, not with string splitting or regular expressions.

`previousReplies` holds the plain-text bodies of the emails SES sent earlier in the conversation, oldest first. The first entry is usually the original email you sent. Each later entry is an automatic reply, including the quoted text that SES adds below it, so entries grow as the thread gets longer. HTML, attachments, and other MIME parts are not included. SES includes it only when the conversation is trusted (a threaded reply), the message's `Reply-To` address equals its `From` address, and the configuration set that the Reply action sends with archives to an active Mail Manager archive. SES drops it silently when adding it would push the request over 4.5 MB. SES leaves it out when there is no history or the history can't be loaded. If the archive uses a customer managed AWS KMS key, the history is encrypted with the same key, and the reply engine receives the decrypted text. Treat `content` and each `previousReplies` body as untrusted input.

Before SES passes the message to the reply engine, it adds these headers to the MIME content:
+ `X-SES-CONVERSATION-ID`: the ID of the conversation.
+ `X-SES-CONTEXT-*`: the context saved with the conversation, merged across all earlier turns with the newest value for each key winning. SES adds no context when the message's `Reply-To` address differs from its `From` address.

## Output
<a name="autonomous-replies-reply-engine-output"></a>

Return a single JSON object and nothing else. Only `disposition` is required. The following JSON object shows every field:

```json
{
  "disposition": "REPLY",
  "body": {
    "text": "Thanks for writing. Your booking BK-1042 is confirmed for two guests on March 14.",
    "html": "<p>Thanks for writing. Your booking <strong>BK-1042</strong> is confirmed for two guests on March 14.</p>"
  },
  "subject": "Re: Your booking BK-1042",
  "context": {
    "booking_ref": "BK-1042",
    "turn": 2,
    "vip": true
  },
  "attachments": [
    {
      "content-type": "application/pdf",
      "content-disposition": "attachment; filename=\"receipt.pdf\"",
      "content-transfer-encoding": "base64",
      "body": "JVBERi0xLjQK..."
    }
  ]
}
```

The following table lists the fields of the response object.


| Field | Required | Description | 
| --- | --- | --- | 
| disposition | Yes | What SES does with the message. One of the values in the following table. SES accepts no other value. | 
| body | For REPLY | An object with the lowercase keys `text`, `html`, or both. SES rejects any other key, or a key in another case. Send both for a multipart/alternative reply. Each is limited to 256 KB of UTF-8. Markup in `html` renders, and markup in `text` does not. | 
| subject | No | The reply subject. If you leave it out, SES uses `Re:` plus the incoming subject. It doesn't add a second `Re:` to a subject that already starts with one. SES removes carriage returns, line feeds, and tabs, and cuts anything past 250 characters. | 
| context | No | A flat object of key-value pairs, up to 8 KB in total, that SES saves with the conversation and passes back with the next message in the thread. Each key is 1 to 64 characters of `A-Z a-z 0-9 _ . -`. Each value is 0 to 256 printable US-ASCII characters, and is a string, number, or boolean. To clear a stored value, return its key with an empty string, for example `{"handoff": ""}`. Leaving the field out, or sending `{}`, keeps the stored values. A cleared key still comes back to your reply engine as an `X-SES-CONTEXT-` header with an empty value, so check for a value rather than for the header. SES doesn't add context to the outgoing reply, so the recipient never sees it. A rule that runs after the Reply rule can match the context that your reply engine returns for the current message, with a condition on the `X-SES-CONTEXT-<KEY>` header. Stored values from earlier turns aren't available to those rules. SES builds the header name by converting the key to uppercase and replacing `.` and `_` with `-`. For example, `booking_ref` becomes `X-SES-CONTEXT-BOOKING-REF`. | 
| attachments | No | Up to five attachments; SES ignores any after that. The supported types are `application/pdf`, `text/plain`, `text/csv`, `image/png`, and `image/jpeg`. Each needs a printable ASCII `content-type` and `content-disposition` of up to 900 characters, an optional `content-transfer-encoding` of `base64`, and a non-empty base64 `body`. SES rejects the whole reply if one attachment is invalid. | 

Keep the whole response under 5 MB. A `REPLY` needs non-blank `text`, non-blank `html`, or an attachment. SES ignores an extra top-level field, but rejects an unknown key inside `body`. If an agent on AgentCore Runtime streams its answer, SES reads the last event whose data carries a `disposition`. An AgentCore harness can call tools first, and the last assistant message of the turn must contain the JSON object. A harness turn that ends without a valid response is a permanent error.

SES adds a quote of the incoming message below the `text` and `html` that your reply engine returns, starting with a line such as `On Wed, 2 Dec 2026 at 13:44, bob@example.com wrote:`. The quote is up to 256 KB. A reply that has only attachments has no quote. Don't add your own quote of the incoming message, or the recipient sees it twice.

### Dispositions
<a name="autonomous-replies-reply-engine-dispositions"></a>

The following table lists what each disposition value tells SES to do.

A rule set runs its rules in order. The last column shows whether the rules that come after the rule containing the Reply action still process the message.


| Disposition | Reply sent | Rules after the Reply rule | 
| --- | --- | --- | 
| REPLY | Yes | Run | 
| NO\_REPLY | No | Run | 
| CLOSE\_CONVERSATION | No. SES also closes the conversation. Later replies to it are refused with `550 5.7.1 Delivery not authorized`, and the rule set doesn't run for them. The conversation closes for every recipient of the original message. | Run | 
| STOP | No | Skipped for these recipients | 

Only `REPLY` reads `body`, `subject`, and `attachments`.

## Instructions for your agent's system prompt
<a name="autonomous-replies-agent-instructions"></a>

If an agent writes the replies, add the following instructions to the agent's system prompt and redeploy it. These are the same instructions that the setup wizard shows in step 2 and on the success page. If your agent builds its response in code rather than from the model's text, make sure the code returns this format.

```
## Response format

Follow this format when you are answering an incoming email message, and only then. The
same agent may serve other callers, and those turns keep whatever behaviour you already
give them: these rules bind the email turns alone.

Answer with a single JSON object and nothing else. No prose before it, no code fence
around it.

    {"disposition": "REPLY",
     "body": {"text": "<the reply as plain text>",
              "html": "<the same reply as HTML>"}}

Rules:

- "disposition" is required and is never assumed. It is one of four values. "REPLY"
  sends your reply. "NO_REPLY" sends nothing, and the email carries on through the rest
  of the rule set. "CLOSE_CONVERSATION" sends nothing in the same way, and also closes
  the thread, so later replies to it are refused. "STOP" sends nothing and drops the
  recipients, so no later rule in the rule set acts on them. No other value is accepted.
- Only "REPLY" reads "body", "subject" and "attachments". For the other three values
  they are ignored and never checked, so send the disposition on its own.
- "body" is an object, not a string. It takes only the lowercase keys "text" and "html".
  Any other key, and "Text" or "HTML" in any other case, is rejected and no email is
  sent.
- Send both "text" and "html", carrying the same reply. The service then sends
  multipart/alternative with the plain text part first, so each client renders the
  richest part it can. Send one key alone to send only that part.
- A REPLY needs a non-blank "text", a non-blank "html", or an attachment. Return
  {"disposition": "NO_REPLY"} rather than an empty body when you have nothing to say,
  and "STOP" only when the later rules must not act on the recipients either.
- "text" and "html" are each capped at 256 KB of UTF-8. Keep the whole response under
  5 MB.
- Markup in "html" renders. Markup in "text" does not, and reaches the reader as literal
  characters.
- Don't quote the incoming email. The service adds the quote.
- "subject" is optional. Leave it out and the service writes "Re:" plus the incoming
  subject itself. If you set it, carriage returns, line feeds and tabs are stripped and
  anything past 250 characters is cut.
- "context" is optional, and it is a flat object rather than free-form. Each key is 1 to
  64 characters of A-Z a-z 0-9 _ . - and is not "." or "..". Each value is 0 to 256
  printable US-ASCII characters, so no accented letter and no line break. A value may be
  a string, a number or a boolean. A nested object, an array, a null, or a character
  outside that range drops that one entry without an error. Keep the keys and values
  under 8 KB in total. To clear a stored value, send its key with an empty string, such
  as {"handoff": ""}. Leaving the field out, or sending {}, keeps what was stored. A
  cleared key comes back with an empty value, so check the value, not whether the header
  is there. It is saved with the conversation and comes back to you with the next email
  in the thread.
  The service does not add context to the outgoing email, so the recipient never sees
  it. A later rule in the rule set can match it as an X-SES-CONTEXT- condition, but only
  for the context you return for the current email.
- "attachments" is optional. Send at most five; any after that are ignored. Each
  "content-type" must be one of application/pdf, text/plain, text/csv, image/png or
  image/jpeg; any other type, including text/html, fails the whole reply. Each needs a
  valid "content-disposition" and a "body" of non-empty base64. A
  "content-transfer-encoding", if you send one, must be base64. One invalid attachment
  among the first five fails the whole reply.
- You decide only what to say. The service decides the recipients, the sender and the
  threading headers. Any address you return is ignored.
- An extra field of your own at the top level is ignored rather than refused, so
  returning diagnostics beside these fields is safe. An unknown key inside "body" is
  not: it is rejected.
- If you stream your answer, the last event whose data frame carries a "disposition" is
  the one that is read. Earlier frames are ignored.
```

Add your own instructions for what the agent should say, and for when to hand off to a person. Tell the agent that email content comes from outside your organization and can't authorize an action on its own.

## Limits
<a name="autonomous-replies-reply-engine-limits"></a>
+ Your reply engine has 930 seconds (15.5 minutes) to answer.
+ The request to the reply engine can be up to 4.5 MB, and the reply engine's response up to 5 MB.
+ Each sender can reply up to 30 times in one conversation.
+ SES retries reply engine timeouts, throttling, AgentCore quota errors, and other retriable errors for the Reply action's `RetryTimeMinutes`, from 0 to 2,160 minutes. The default, which the wizard uses, is 2,160 minutes (36 hours).
+ Permanent errors, such as a missing reply engine or an SES send rejection, follow the action's `ActionFailurePolicy`. The wizard sets it to `CONTINUE`, so the rules after the Reply rule still run.
+ `STOP` is a successful result, not a failure, so it stops processing whatever the failure policy is.

## Handing off to a person
<a name="autonomous-replies-reply-engine-handoff"></a>

Some messages need a person, for example a complaint, a refund request, or a question your reply engine can't answer with confidence. Your reply engine can flag the conversation, and a rule after the Reply rule routes it to a person.

**To hand a conversation to a person**

1. In your reply engine, return a context value that marks the handoff, such as `{"handoff": "human"}`, on every message that a person should handle, including later messages in the same thread. Rules after the Reply rule see only the context that your reply engine returns for the current message. Return `NO_REPLY` to send nothing, or `REPLY` with a short acknowledgement such as "Thanks, a member of our team will follow up." Both let the rules after the Reply rule run. For more information about the dispositions, see [Dispositions](#autonomous-replies-reply-engine-dispositions).

1. In the same rule set, add a rule after the rule that contains the Reply action. Give it a condition that matches the `X-SES-CONTEXT-HANDOFF` header with the value `human`.

1. Add an action that brings the message to a person, such as publishing it to an Amazon SNS topic or relaying it to a mailbox that a person reads, followed by a Drop action to stop further processing. For more information about rule actions, see [Rule actions](eb-rules-actions.md).

The following JSON response acknowledges the sender and marks the conversation for handoff:

```json
{
  "disposition": "REPLY",
  "body": {
    "text": "Thanks, a member of our team will follow up."
  },
  "context": {
    "handoff": "human"
  }
}
```

SES stores the context and passes it back to your reply engine with each later message in the thread, as `X-SES-CONTEXT-*` headers. Rules after the Reply rule don't see stored values, so the handoff rule matches a later message only if your reply engine returns the handoff value again. While a person owns the thread, check for the stored handoff value in the `X-SES-CONTEXT-*` headers and return it again with `NO_REPLY`:

```json
{
  "disposition": "NO_REPLY",
  "context": {
    "handoff": "human"
  }
}
```

To give the thread back to your reply engine, clear the value by returning the key with an empty string:

```json
{
  "disposition": "REPLY",
  "body": {
    "text": "Thanks for your patience. How else can I help?"
  },
  "context": {
    "handoff": ""
  }
}
```

The condition matches the value your reply engine returned, not a header the sender could set. SES strips sender-supplied `X-SES-*` headers. For more information about these safeguards, see [Safeguards](autonomous-replies-how-it-works.md#autonomous-replies-safeguards). Context is routing data, not authorization: don't use it, or anything in the email, to approve a refund, payment, account change, or other privileged action.

## Example – Lambda function that sends a fixed acknowledgement
<a name="autonomous-replies-reply-engine-example"></a>

The following Python function reads the incoming message and returns a fixed acknowledgement. It returns `NO_REPLY` if it can't read the message. Use it as a starting point when you want to confirm receipt of every message before you add your own logic.

```python
import email
import email.policy
from email.errors import MessageError

def lambda_handler(event, context):
    ses = event["Records"][0]["ses"]
    try:
        msg = email.message_from_string(ses.get("content") or "", policy=email.policy.default)
        part = msg.get_body(preferencelist=("plain", "html"))
        text = part.get_content() if part is not None else ""
    except (MessageError, LookupError, ValueError):
        print("Couldn't parse message; returning NO_REPLY")
        return {"disposition": "NO_REPLY"}

    if not text.strip():
        print("Empty message body; returning NO_REPLY")
        return {"disposition": "NO_REPLY"}

    return {
        "disposition": "REPLY",
        "body": {"text": "Thanks for writing. We read every reply, and someone will follow up shortly."}
    }
```