

# Sending and monitoring transactional emails

Applications use Amazon Simple Email Service (Amazon SES) to send transactional messages such as order confirmations. This guide builds on the verified domain and default configuration set from [Getting started with sending email](getting-started-sending.md). The example application sends a confirmation after it saves an order, so an email failure leaves the order in place.

When SES accepts a send request, it returns a message ID. If the confirmation later bounces or the customer reports it as spam, the event includes that same ID. Use the SES mailbox simulator to trigger a bounce and see how the application can match the notification to the original order. The resources that you create might result in charges to your AWS account.

## Before you begin
<a name="getting-started-transactional-prerequisites"></a>
+ Use the verified domain and default configuration set from [Getting started with sending email](getting-started-sending.md). Run the examples in the AWS Region where the domain is verified. The mailbox simulator works in the SES sandbox.
+ Have the name of the IAM role the application runs as. For example, use the role associated with an Amazon EC2 instance profile, an Amazon ECS task role, or a Lambda execution role. If the application needs a role, see [Step 1](#getting-started-transactional-permission).
+ Python with the AWS SDK for Python (Boto3), or Node.js with the AWS SDK for JavaScript. The TypeScript examples run with tsx. Install the SDK for your language:

------
#### [ Python ]

  ```bash
  pip install boto3
  ```

------
#### [ TypeScript ]

  ```bash
  npm install @aws-sdk/client-sesv2 tsx
  ```

------

If you use the AWS CLI, set these variables once in the terminal where you run the commands. Replace `<YOUR_DOMAIN>` and `<YOUR_REGION>` with the domain and the Region that you used in Getting started, such as `example.com` and `us-east-1`. Replace `<YOUR_APPLICATION_ROLE>` with the name of the IAM role that your application runs as. The last two lines work out the name of your domain's default configuration set and your account ID. Getting started names the configuration set after the domain, so for `example.com` it is `default-example_com`.

```bash
export DOMAIN="<YOUR_DOMAIN>"
export AWS_REGION="<YOUR_REGION>"
export APP_ROLE="<YOUR_APPLICATION_ROLE>"
export CONFIG_SET="default-${DOMAIN//./_}"
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

Set `AWS_REGION` and `SES_FROM_ADDRESS` in the terminal that runs the sample code. Your application can keep them wherever it keeps its configuration.

```bash
export AWS_REGION="<YOUR_REGION>"
export SES_FROM_ADDRESS="no-reply@<YOUR_DOMAIN>"
```

## Step 1: Give your application permission to send
<a name="getting-started-transactional-permission"></a>

The application needs permission to send email from the verified domain. When the application runs on AWS, the SDK can obtain credentials from its IAM role. Add the `ses-send` inline policy to that role to allow the send used in this example.

If your application doesn't have a role yet, create one first. For instructions, see [IAM role creation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create.html) in the *IAM User Guide*. To test these permissions locally, run the examples with an AWS profile that assumes the application role. For instructions, see [Using an IAM role in the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-role.html) in the *AWS Command Line Interface User Guide*.

------
#### [ AWS CLI ]

Create the policy file and add it to the role with the following AWS CLI commands:

```bash
cat > ses-send-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ses:SendEmail",
      "Resource": [
        "arn:aws:ses:$AWS_REGION:$ACCOUNT_ID:identity/*",
        "arn:aws:ses:$AWS_REGION:$ACCOUNT_ID:configuration-set/$CONFIG_SET"
      ],
      "Condition": {
        "StringEquals": { "ses:ApiVersion": "2" },
        "StringLike": { "ses:FromAddress": "*@$DOMAIN" }
      }
    }
  ]
}
EOF

aws iam put-role-policy \
  --role-name "$APP_ROLE" \
  --policy-name ses-send \
  --policy-document file://ses-send-policy.json
```

The second command returns no output.

------
#### [ Console ]

1. Open the **Roles** page of the IAM console at [https://console.aws.amazon.com/iam/home#/roles](https://console.aws.amazon.com/iam/home#/roles), and choose your application's role.

1. On the **Permissions** tab, choose **Add permissions**, and then choose **Create inline policy**.

1. Choose **JSON**, and paste the following policy. Replace the Region, the account ID, the configuration set name, and the domain with your own.

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": "ses:SendEmail",
         "Resource": [
           "arn:aws:ses:{{us-east-1}}:{{111122223333}}:identity/*",
           "arn:aws:ses:{{us-east-1}}:{{111122223333}}:configuration-set/{{default-example_com}}"
         ],
         "Condition": {
           "StringEquals": { "ses:ApiVersion": "2" },
           "StringLike": { "ses:FromAddress": "*@{{example.com}}" }
         }
       }
     ]
   }
   ```

1. Choose **Next**. For **Policy name**, enter `ses-send`, and choose **Create policy**.

------

This policy grants `ses:SendEmail` under the following conditions:
+ The request uses the SES API v2. This is the `ses:ApiVersion` condition.
+ The From address is at your domain. This is the `ses:FromAddress` condition.
+ The email uses your domain's default configuration set. The policy lists the configuration set because SES checks permission for it on every send from your domain, even though your code doesn't name it.

The `identity/*` resource covers the account's SES identities in this Region. In the sandbox, SES also checks permissions for recipient identities.

This example sends a plain-text message using `Simple` content. For other message formats, see the [SES API v2 SendEmail reference](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_SendEmail.html). For more information about the parts of a policy, see [IAM JSON policy element reference](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html) in the *IAM User Guide*. For the actions and condition keys of SES, see [Identity and access management in Amazon SES](control-user-access.md).

## Step 2: Test your sending code
<a name="getting-started-transactional-send"></a>

The mailer handles the part of the application that calls SES. Keeping it in a separate module makes it possible to test a send before connecting it to an order. The first test sends a message to the SES mailbox simulator. The order confirmation uses the same mailer.

------
#### [ Python ]

Save the following code as `mailer.py`:

```python
import os

import boto3

# Create one client when your application starts, and reuse it for every send.
ses = boto3.client("sesv2", region_name=os.environ["AWS_REGION"])
FROM_ADDRESS = os.environ["SES_FROM_ADDRESS"]


def send_email(to_address, subject, body, email_type):
    """Send one email and return the message ID that SES assigns to it."""
    response = ses.send_email(
        FromEmailAddress=FROM_ADDRESS,
        Destination={"ToAddresses": [to_address]},
        Content={
            "Simple": {
                "Subject": {"Data": subject},
                "Body": {"Text": {"Data": body}},
            }
        },
        EmailTags=[{"Name": "email_type", "Value": email_type}],
    )
    return response["MessageId"]
```

------
#### [ TypeScript ]

Save the following code as `mailer.ts`:

```typescript
import { SESv2Client, SendEmailCommand } from "@aws-sdk/client-sesv2";

// Create one client when your application starts, and reuse it for every send.
// The client reads the Region from the AWS_REGION environment variable.
const ses = new SESv2Client({});
const FROM_ADDRESS = process.env.SES_FROM_ADDRESS;

// Send one email and return the message ID that SES assigns to it.
export async function sendEmail(
  toAddress: string,
  subject: string,
  body: string,
  emailType: string
): Promise<string | undefined> {
  const response = await ses.send(
    new SendEmailCommand({
      FromEmailAddress: FROM_ADDRESS,
      Destination: { ToAddresses: [toAddress] },
      Content: {
        Simple: {
          Subject: { Data: subject },
          Body: { Text: { Data: body } },
        },
      },
      EmailTags: [{ Name: "email_type", Value: emailType }],
    })
  );
  return response.MessageId;
}
```

------

Run the test send to `success@simulator.amazonses.com`.

------
#### [ Python ]

```bash
python3 -c 'from mailer import send_email
print(send_email("success@simulator.amazonses.com", "Test", "Test", "test"))'
```

------
#### [ TypeScript ]

```bash
npx tsx -e 'import { sendEmail } from "./mailer";
sendEmail("success@simulator.amazonses.com", "Test", "Test", "test").then(console.log);'
```

------

The command prints a message ID, as in the following example:

```
EXAMPLE7c191be45-e9aedb9a-02f9-4d12-a87d-dd0099a07f8a-000000
```

A message ID confirms that SES accepted the request. Delivery happens separately.

The module creates one SES client and reuses it. It reads the Region and the From address from the environment variables that you set earlier, so the same code runs in every environment.

The function calls the `SendEmail` operation of the SES API v2. This request omits `ConfigurationSetName`, so SES uses the sending identity's default configuration set.

The `email_type` tag identifies the kind of email, such as `order_confirmation`. The message ID identifies the individual send. SES includes both in the event.

## Step 3: Handle send errors and store message IDs
<a name="getting-started-transactional-failures"></a>

Call the mailer after the application saves the order. If the send fails, log the error. The saved order remains available while the application handles the email failure. If SES accepts the request, store the message ID with the order ID. A later bounce carries the message ID, which the application can use to find the order.

------
#### [ Python ]

Save the following code as `orders.py`:

```python
import logging

from botocore.exceptions import BotoCoreError, ClientError

from mailer import send_email


def save_message_id(order_id, message_id):
    """Implement this function to save the message ID with the order in your application's data store."""


def send_order_confirmation(order):
    """Send the confirmation for an order. Return the message ID, or None if the email was not sent."""
    try:
        message_id = send_email(
            order["email"],
            "Your order " + order["id"],
            "Thanks for your order.",
            "order_confirmation",
        )
    except (BotoCoreError, ClientError) as error:
        logging.error("Confirmation for order %s not sent: %s", order["id"], error)
        return None  # the order stays in place
    save_message_id(order["id"], message_id)
    return message_id
```

------
#### [ TypeScript ]

Save the following code as `orders.ts`:

```typescript
import { sendEmail } from "./mailer";

export interface Order {
  id: string;
  email: string;
}

async function saveMessageId(orderId: string, messageId: string): Promise<void> {
  // Implement this function to save the message ID with the order in your application's data store.
}

// Send the confirmation for an order. Return the message ID, or undefined if the email was not sent.
export async function sendOrderConfirmation(order: Order): Promise<string | undefined> {
  let messageId: string | undefined;
  try {
    messageId = await sendEmail(
      order.email,
      `Your order ${order.id}`,
      "Thanks for your order.",
      "order_confirmation"
    );
  } catch (error) {
    const reason = error instanceof Error ? `${error.name}: ${error.message}` : String(error);
    console.error(`Confirmation for order ${order.id} not sent: ${reason}`);
    return undefined; // the order stays in place
  }
  if (messageId) {
    await saveMessageId(order.id, messageId);
  }
  return messageId;
}
```

------

The SDK can retry throttling and transient request failures. If the SDK returns an error, the sample logs it and leaves the order in place. For more information, see [Retry behavior](https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html) in the *AWS SDKs and Tools Reference Guide*.

Common send errors include the following:

`TooManyRequestsException`  
Your account sent faster than its maximum send rate, or it reached its sending quota for the 24-hour period. The message text says which.

`MessageRejected`  
SES can't send this email as it is. For example, your account is in the sandbox and the recipient isn't verified.

`SendingPausedException`  
Sending is paused for your account or for the configuration set.

For the other errors and the cause of each, see [Amazon SES email sending errors](troubleshoot-error-messages.md).

## Step 4: Receive bounce and complaint events
<a name="getting-started-transactional-events"></a>

**Note**  
The [Virtual Deliverability Manager dashboard](vdm-dashboard.md) in the Amazon SES console already shows the bounces and complaints for your email, because Getting started turned it on. You can also look up one email there to see what happened to it. Follow this step if you want to receive each event.

Suppose the customer mistyped their email address. SES can accept the order confirmation for sending and later receive a [bounce](send-email-concepts-deliverability.md#send-email-concepts-deliverability-bounce) from the receiving mail server. To receive the bounce notification, add an event destination to your configuration set. Configure it to publish bounce and complaint events to an Amazon SNS topic. Subscribe your own email address so you can read the notification when you trigger a test bounce.

------
#### [ AWS CLI ]

Create the topic with the following AWS CLI commands, and allow SES to publish to it:

```bash
export TOPIC_ARN=$(aws sns create-topic \
  --name "ses-events-${DOMAIN//./_}" \
  --query TopicArn --output text)

cat > topic-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ses.amazonaws.com" },
      "Action": "sns:Publish",
      "Resource": "$TOPIC_ARN",
      "Condition": {
        "StringEquals": {
          "AWS:SourceAccount": "$ACCOUNT_ID",
          "AWS:SourceArn": "arn:aws:ses:$AWS_REGION:$ACCOUNT_ID:configuration-set/$CONFIG_SET"
        }
      }
    }
  ]
}
EOF

aws sns set-topic-attributes \
  --topic-arn "$TOPIC_ARN" \
  --attribute-name Policy \
  --attribute-value file://topic-policy.json
```

Add the event destination and an email subscription with the following AWS CLI commands:

```bash
aws sesv2 create-configuration-set-event-destination \
  --configuration-set-name "$CONFIG_SET" \
  --event-destination-name app-events \
  --event-destination "Enabled=true,MatchingEventTypes=BOUNCE,COMPLAINT,SnsDestination={TopicArn=$TOPIC_ARN}"

aws sns subscribe \
  --topic-arn "$TOPIC_ARN" \
  --protocol email \
  --notification-endpoint "<YOUR_EMAIL_ADDRESS>"
```

The first command returns no output. The output of the second command contains `pending confirmation`.

------
#### [ Console ]

1. Open the Amazon SNS console at [https://console.aws.amazon.com/sns/v3/home](https://console.aws.amazon.com/sns/v3/home). Choose **Topics**, and then choose **Create topic**. For **Type**, choose **Standard**. Enter a name, such as `ses-events-example_com`, and choose **Create topic**. Copy the ARN of the topic, which you need for the clean-up.

1. On the topic's page, choose **Edit**, and expand **Access policy**. In the **JSON editor**, add the following statement to the `Statement` list, and then choose **Save changes**. Replace the Region, the account ID, the topic name, and the configuration set name with your own.

   ```json
   {
     "Effect": "Allow",
     "Principal": { "Service": "ses.amazonaws.com" },
     "Action": "sns:Publish",
     "Resource": "arn:aws:sns:{{us-east-1}}:{{111122223333}}:{{ses-events-example_com}}",
     "Condition": {
       "StringEquals": {
         "AWS:SourceAccount": "{{111122223333}}",
         "AWS:SourceArn": "arn:aws:ses:{{us-east-1}}:{{111122223333}}:configuration-set/{{default-example_com}}"
       }
     }
   }
   ```

1. Open the Amazon SES console at [https://console.aws.amazon.com/ses/](https://console.aws.amazon.com/ses/). Under **Configuration**, choose **Configuration sets**, and choose your configuration set, such as `default-example_com`. On the **Event destinations** tab, choose **Add destination**.

   Select **Hard bounces** and **Complaints**, and choose **Next**. Choose **Amazon SNS**. For **Name**, enter `app-events`. For **Event publishing**, select **Enabled**. Choose your topic for **SNS topic**, and choose **Next**. Then choose **Add destination**.

1. In the Amazon SNS console, open your topic. Choose **Create subscription**. For **Protocol**, choose **Email**. For **Endpoint**, enter your email address. Then choose **Create subscription**.

------

Amazon SNS sends a confirmation message to your email address. Choose the link in it.

A [complaint](send-email-concepts-deliverability.md#send-email-concepts-deliverability-complaint) event indicates that the recipient reported the message as spam.

The [event destination](monitor-using-event-publishing.md) publishes the selected events for messages that use this configuration set. The topic policy allows SES to publish events from this configuration set to the topic.

The [mailbox simulator](send-an-email-from-console.md#send-email-simulator) is a set of test addresses that SES provides. Each address produces one outcome. Email to the simulator works in the sandbox, and it doesn't affect your bounce and complaint rates. To see a bounce event, send an order confirmation to the simulator address that bounces:

------
#### [ Python ]

```bash
python3 -c 'from orders import send_order_confirmation
print(send_order_confirmation({"id": "1001", "email": "bounce@simulator.amazonses.com"}))'
```

------
#### [ TypeScript ]

```bash
npx tsx -e 'import { sendOrderConfirmation } from "./orders";
sendOrderConfirmation({ id: "1001", email: "bounce@simulator.amazonses.com" }).then(console.log);'
```

------

The command prints the message ID of the send, as in the following example:

```
EXAMPLE8d2a1cf37-4b6e0f52-9c1d-4e7a-b3f8-2a6c5d9e1f04-000000
```

Open the Amazon SNS notification and look for `Bounce` in `eventType`. Compare `mail.messageId` with the message ID printed by the bounce test. In this example, `mail.messageId` matches the ID printed by the test, and `bounce.bounceType` is `Permanent`.

```json
{
  "eventType": "Bounce",
  "bounce": {
    "bounceType": "Permanent",
    "bouncedRecipients": [{ "emailAddress": "bounce@simulator.amazonses.com" }],
    "feedbackId": "EXAMPLE57c44f053b-61b59c11-9236-11e6-8f96-7be8aexample-000000"
  },
  "mail": {
    "messageId": "EXAMPLE8d2a1cf37-4b6e0f52-9c1d-4e7a-b3f8-2a6c5d9e1f04-000000",
    "tags": { "email_type": ["order_confirmation"] }
  }
}
```

SES never adds a simulator address to your suppression list, so you can run the test again.

### Addresses that SES stops sending to
<a name="getting-started-transactional-suppression"></a>

With the suppression settings from the [setup guide](getting-started-sending.md#getting-started-settings), SES adds an address to the account-level suppression list after a permanent bounce or complaint. A later send to a suppressed address can still return a message ID. The event subtype `OnAccountSuppressionList` indicates that SES skipped delivery.
+ For an address that bounced, the bounce event has the `bounceType` `Permanent` and the `bounceSubType` `OnAccountSuppressionList`.
+ For an address that complained, the complaint event has the `complaintSubType` `OnAccountSuppressionList`.

SES stops sending to these addresses to protect your sender reputation. For more information, see [Using the Amazon SES account-level suppression list](sending-email-suppression-list.md).

Suppression settings can apply to the account or to an individual configuration set. To choose bounces, complaints, or both for your account, see [Enabling the Amazon SES account-level suppression list](sending-email-suppression-list.md#sending-email-suppression-list-enabling). To make a different choice for one configuration set, see [Using configuration set-level suppression to override your account-level suppression list](sending-email-suppression-list-config-level.md).

## Optional: Process bounce and complaint events in your application
<a name="getting-started-transactional-handle-events"></a>

Each bounce or complaint event includes the message ID that SES assigned when it accepted the email. Use that ID to find the record your application saved when it sent the message.

In the order confirmation example, the message ID connects the event to the customer's order. If the event reports a permanent bounce, flag the contact address for follow-up. If the event reports a complaint, record it with the order.

The following example shows where to add the lookup and update operations for your application.

------
#### [ Python ]

Adapt this handler to look up the order and update its contact record.

```python
def handle_event(event):
    """Use one bounce or complaint event that Amazon SES published."""
    message_id = event["mail"]["messageId"]
    # Your application code: look up the order that you saved with message_id.
    if event["eventType"] == "Bounce":
        if event["bounce"]["bounceType"] == "Permanent":
            # The address can't receive email, for example because it doesn't exist.
            # Your application code: flag the order's contact address for follow-up.
            pass
        else:
            # Transient or undetermined bounce. This email wasn't delivered, but the
            # address might still work, so leave the order as it is.
            pass
    elif event["eventType"] == "Complaint":
        # The recipient reported the email as spam.
        # Your application code: record the complaint with the order.
        pass
```

------
#### [ TypeScript ]

Adapt this handler to look up the order and update its contact record.

```typescript
// The parts of an Amazon SES event that this function reads.
interface SesEvent {
  eventType: string;
  mail: { messageId: string };
  bounce?: { bounceType: string };
}

// Use one bounce or complaint event that Amazon SES published.
export async function handleEvent(event: SesEvent): Promise<void> {
  const messageId = event.mail.messageId;
  // Your application code: look up the order that you saved with messageId.
  if (event.eventType === "Bounce") {
    if (event.bounce?.bounceType === "Permanent") {
      // The address can't receive email, for example because it doesn't exist.
      // Your application code: flag the order's contact address for follow-up.
    } else {
      // Transient or undetermined bounce. This email wasn't delivered, but the
      // address might still work, so leave the order as it is.
    }
  } else if (event.eventType === "Complaint") {
    // The recipient reported the email as spam.
    // Your application code: record the complaint with the order.
  }
}
```

------

Amazon SNS can deliver the same event more than once. Write your application code so that a repeated event gives the same result.

To process events automatically, subscribe an Amazon SQS queue, Lambda function, or HTTPS endpoint to the Amazon SNS topic. For a Lambda function, the Amazon SNS message is in `Records[].Sns.Message`. Amazon SQS and HTTPS payloads depend on the raw message delivery setting. For instructions, see [Creating a subscription to an Amazon SNS topic](https://docs.aws.amazon.com/sns/latest/dg/sns-create-subscribe-endpoint-to-topic.html) in the *Amazon Simple Notification Service Developer Guide*. If your application already uses Amazon EventBridge, see [Monitoring SES events using Amazon EventBridge](monitoring-eventbridge.md).

For more information about the fields in an event, see [Contents of event data that Amazon SES publishes to Amazon SNS](event-publishing-retrieving-sns-contents.md).

## Moving to production
<a name="getting-started-transactional-production"></a>

Before sending to customer addresses, check production access and sending quotas in the application's Region.
+ Check that your account has production access. Until it does, SES rejects email to any address that you haven't verified. To check, see [Step 5: Check that setup is complete](getting-started-sending.md#getting-started-verify).
+ If you added the function that handles events, subscribe your application to the topic.
+ Set an alarm on your bounce rate at 5% and on your complaint rate at 0.1%. For instructions, see [Creating reputation monitoring alarms using CloudWatch](reputationdashboard-cloudwatch-alarm.md).
+ Compare the volume that you expect with your sending quota. To see the quota or to raise it, see [Managing your Amazon SES sending limits](request-production-access.md#manage-sending-quotas).

## Clean up resources
<a name="getting-started-transactional-clean-up"></a>

To avoid ongoing charges, delete the resources that you created on this page when you no longer need them. They are the `app-events` event destination, the Amazon SNS topic, and the `ses-send` inline policy. Delete them in the Amazon SES, Amazon SNS, and IAM consoles, or with the following AWS CLI commands. The commands use the `AWS_REGION`, `CONFIG_SET`, `APP_ROLE`, and `TOPIC_ARN` variables, which the AWS CLI steps set, so run them in the same terminal. If you followed the Console steps, set `AWS_REGION`, `CONFIG_SET`, and `APP_ROLE` as shown in [Before you begin](#getting-started-transactional-prerequisites). Then set `TOPIC_ARN` to the topic ARN that you copied in Step 4.

```bash
aws sesv2 delete-configuration-set-event-destination \
  --configuration-set-name "$CONFIG_SET" \
  --event-destination-name app-events

aws sns delete-topic --topic-arn "$TOPIC_ARN"

aws iam delete-role-policy --role-name "$APP_ROLE" --policy-name ses-send
```

None of these commands return output. To remove the domain and the configuration set as well, see [Clean up resources](getting-started-sending.md#getting-started-clean-up).

## Next steps
<a name="getting-started-transactional-next-steps"></a>
+ Publish more event types, such as deliveries and delivery delays: [Monitor email sending using Amazon SES event publishing](monitor-using-event-publishing.md).
+ See and manage the addresses that SES no longer sends to: [Using the Amazon SES account-level suppression list](sending-email-suppression-list.md).
+ See how your email performs with each mailbox provider: [Virtual Deliverability Manager dashboard](vdm-dashboard.md).
+ Send HTML email or attachments: [Using the Amazon SES API to send email](send-email-api.md).