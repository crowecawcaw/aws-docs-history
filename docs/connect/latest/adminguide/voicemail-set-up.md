

# Set up voicemail for your Connect Customer instance

This page guides you through setting up basic voicemail for your Amazon Connect Customer instance. It covers permissions and the required flows, plus optional capabilities such as conversational analytics and notifications. This page covers the following:
+ Set up voicemail permissions
+ Set up voicemail task handling flow
+ Configure the Transfer to Voicemail block
+ Enable conversational analytics (optional)
+ Enable email, SMS, or WhatsApp notifications (optional)

## Prerequisites
<a name="voicemail-prerequisites"></a>

Before you begin, confirm that the following are in place:
+ **Next generation Connect Customer** – Voicemail is available only when next generation Connect Customer is enabled for your instance. For more information, see [Enable next generation Connect Customer](https://docs.aws.amazon.com/connect/latest/adminguide/enable-nextgeneration-amazonconnect.html).
+ **AWS account with permissions** – You need an AWS account with permission to manage Connect Customer and Amazon S3 resources. For more information, see [Set up required permissions](https://docs.aws.amazon.com/connect/latest/adminguide/security-iam-amazon-connect-permissions.html).
+ **Connect Customer instance** – You must have administrator permissions on your Connect Customer instance. For more information, see [Create an Connect Customer instance](https://docs.aws.amazon.com/connect/latest/adminguide/amazon-connect-instances.html).
+ **Call recording storage enabled** – Voicemail recordings are stored in your instance's call recording Amazon S3 bucket. If call recording is not enabled, the voicemail is collected but fails to be delivered. For more information, see [Enable data storage](https://docs.aws.amazon.com/connect/latest/adminguide/update-instance-settings.html).
+ **Task channel enabled** – Voicemails are delivered to agents as tasks. Confirm that the target agents' routing profiles include the Task channel with at least one concurrent task slot. For more information, see [Create a routing profile](https://docs.aws.amazon.com/connect/latest/adminguide/routing-profiles.html).
+ **Voicemail task queue created** – Create a queue dedicated to voicemail tasks. Assign it to the routing profiles of the agents who handle voicemails. For more information, see [Create a queue](https://docs.aws.amazon.com/connect/latest/adminguide/create-queue.html).

## Set up voicemail permissions
<a name="voicemail-set-up-permissions"></a>

Voicemail does not have a single dedicated permission. Four new security profile permissions control access to voicemail recordings and transcripts, all under the **Recordings and Transcripts** category. For recordings, **Access** and **Enable download button** are separate permissions.

### New voicemail permissions
<a name="voicemail-new-permissions"></a>

The following permissions are new for voicemail, under **Recordings and Transcripts** in your security profile:


| **Permission** | **Options** | **What it allows** | 
| --- | --- | --- | 
| **Voicemail recordings (unredacted)** | Access, Enable download button | **Access** lets the user play the original voicemail recording on the Contact details page. **Enable download button** lets the user download that recording. | 
| **Voicemail recordings (redacted)** | Access, Enable download button | **Access** lets the user play the redacted voicemail recording, which has sensitive speech removed by conversational analytics. **Enable download button** lets the user download the redacted recording. | 
| **Voicemail transcripts (unredacted)** | Access | Lets the user read the full voicemail transcript, with no redaction applied. | 
| **Voicemail transcripts (redacted)** | Access | Lets the user read the voicemail transcript with PII removed. | 

The following screenshot shows these permissions on the **Recordings and Transcripts** section of the security profile, where each permission has an **Access**, **Enable download button**, or **Delete** option.

![The Recordings and Transcripts permissions section, with Type, All, Access, Enable download button, and Delete columns.](https://docs.aws.amazon.com/connect/latest/adminguide/images/voicemail-security-profile-permissions.png)


### Grant voicemail permissions
<a name="voicemail-grant-permissions"></a>

1. In the Connect Customer admin website, choose **Users**, **Security profiles**.

1. Select the security profile to update, for example, the profile assigned to your voicemail agents.

1. Under **Recordings and Transcripts**, select the voicemail permissions appropriate for the user:
   + For agents handling voicemails, grant **Access** for recordings and transcripts.
   + For supervisors who need to download recordings, also grant **Enable download button**.
   + Choose redacted or unredacted versions based on your data protection requirements.

1. Choose **Save**.

For the full list of security profile permissions, see [List of security profile permissions](https://docs.aws.amazon.com/connect/latest/adminguide/security-profile-list.html).

### Existing permissions also needed
<a name="voicemail-existing-permissions"></a>

In addition to the voicemail-specific permissions, agents and supervisors need these existing permissions to interact with voicemails:


| **Permission** | **Usage** | **Notes** | 
| --- | --- | --- | 
| **Access Contact Control Panel** | Lets an agent receive and open the voicemail task. | Required for agents. | 
| **View my contacts** (MyContacts.View) | Lets an agent play the voicemail recording in the Contact Control Panel (CCP). The transcript, caller number and call time show without it. | Required for agents who play voicemail recordings in the CCP. | 
| **Conversational analytics - View** | Optional. Shows conversational analytics output, such as sentiment, for the voicemail. It isn't needed to read the voicemail transcript; the Voicemail transcripts permissions control transcript access. | Only applies when conversational analytics is enabled in the voicemail task handling flow. | 
| **Delete recorded conversations** | Deletes voicemail recordings, and their transcripts, from the Contact search and Contact details pages. | For supervisors and admins who need to remove voicemail recordings. | 

## Set up voicemail task handling flow
<a name="voicemail-task-handling-flow"></a>

Before you configure the **Transfer to Voicemail** block in your inbound contact flow for voice calls, you need a task handling flow. This flow defines how the resulting voicemail task contact is handled, such as routing to a queue, running conversational analytics, and sending notifications. If you already have a task handling flow, you can skip this section. Otherwise, follow these steps to create a basic voicemail task handling flow that routes the voicemail task to a queue. If multiple voicemail blocks share the same task handling, they can reuse the same flow.

**Important**  
If your inbound voice flow sets a customer queue flow with a [Set customer queue flow](set-customer-queue-flow.md) block, the voicemail task inherits it. If no agent is available when the task is queued, Connect Customer runs that customer queue flow on the task. If the flow ends with a **Disconnect** block, the task is disconnected and no agent receives the voicemail. To prevent this, add a **Set customer queue flow** block to the task handling flow before the **Transfer to queue** block, and set it to a customer queue flow that doesn't disconnect, for example a flow that contains only an **End flow / Resume** block.

The following diagram shows a basic voicemail task handling flow. The flow enters at the entry point, sets the working queue with a **Set working queue** block, and routes the task with a **Transfer to queue** block. The success path delivers the task, and the error paths lead to a **Disconnect** block.

![The voicemail task handling flow with Set working queue and Transfer to queue blocks.](https://docs.aws.amazon.com/connect/latest/adminguide/images/voicemail-task-flow-basic.png)


### Create the task handling flow
<a name="voicemail-create-task-handling-flow"></a>

1. In the Connect Customer admin website, choose **Routing**, **Flows**, then choose **Create flow**.

1. Name the flow descriptively, for example, `Voicemail-Task-Handling`.

1. From the block library, drag a **Set working queue** block onto the flow designer. Open its properties and choose the queue you created for voicemail tasks.

1. Drag a **Transfer to queue** block. Connect the **Success** output of **Set working queue** to the input of **Transfer to queue**.

1. Connect error outputs to appropriate fallback blocks, for example, **Disconnect**.

1. Choose **Save**, then choose **Publish**.

## Configure the Transfer to Voicemail block
<a name="voicemail-configure-transfer-block"></a>

The **Transfer to Voicemail** block enables voicemail in a flow. When a call reaches this block in your contact flow, Connect Customer plays a greeting and records the caller's message. The recording is stored in your instance's call recording Amazon S3 bucket. Connect Customer creates a voicemail task that carries the recording. A contact flow you define handles the task. Settings such as the greeting, task configuration, and maximum duration are additional configurations on the block.

Place this block in your inbound contact flow for voice calls, at the point where you want to offer voicemail. For example, place it after a "no agent available" check or an "after hours" branch. This section shows a minimum setup for a flow with the **Transfer to Voicemail** block.

The following diagram shows a minimum flow that uses the **Transfer to Voicemail** block. The flow starts with the **Transfer to Voicemail** block and branches through two **Play prompt** blocks, one on the success output and one on the error output, before reaching a **Disconnect** block.

![The minimum Transfer to Voicemail flow, with two Play prompt blocks and a Disconnect block.](https://docs.aws.amazon.com/connect/latest/adminguide/images/transfer-to-voicemail-flow.png)


### Configuration reference
<a name="voicemail-configuration-reference"></a>

**Note**  
This section summarizes the block settings used for voicemail. For the full reference, including branches, error scenarios, and flow logs, see [Transfer to voicemail block](https://docs.aws.amazon.com/connect/latest/adminguide/transfer-to-voicemail.html).

The block has the following settings. The following sections describe each setting in detail.


| **Field** | **Description** | **Mandatory and default** | **Notes** | 
| --- | --- | --- | --- | 
| Voicemail greeting | Audio played to the caller before recording starts. Choose an audio prompt from the library, an audio file in Amazon S3, or text-to-speech. Set each one manually or dynamically with a contact attribute. | Required, no default. |  | 
| Task configuration | How the voicemail task is created, either manual (select a flow and task name) or template. | Required, no default. | Uses the task handling flow you created earlier. | 
| Maximum voicemail duration | Longest recording accepted before the block auto-ends and takes the timeout branch. | Optional, 120 seconds. | Set manually or dynamically. Maximum: 1800 seconds (30 minutes). | 
| Task attributes | Key-value pairs attached to the voicemail task. | Optional, none. | See the Set task attributes section. | 

### Add the block to your flow
<a name="voicemail-add-block-to-flow"></a>

1. In the Connect Customer admin website, choose **Routing**, **Flows**.

1. Open the inbound contact flow for voice calls that you want to update.

1. From the block library, drag the **Transfer to Voicemail** block onto the flow designer.

1. Open the block's properties and configure the settings:
   + **Voicemail greeting** – See the Voicemail greeting section.
   + **Task configuration** – See the Task configuration section.
   + (Optional) **Maximum voicemail duration** – See the Maximum voicemail duration section.
   + (Optional) **Task attributes** – See the Set task attributes section.

1. Connect the block's outputs:
   + **Success** – The caller finished recording, and the voicemail task is created. Connect to the next step, such as a confirmation prompt.
   + **Error** – The voicemail could not be captured and no task is created. Connect to a fallback, such as an apology prompt and Disconnect.
   + **Timeout** – The caller hit the maximum duration, but the recording was still captured and the voicemail task is delivered. Connect the same way as **Success**, after a prompt.
   + **Caller hangs up** – The contact takes no branch, because the call has ended. If the caller hangs up after recording starts, the voicemail task is still delivered. If they hang up during the greeting, before recording starts, no voicemail is created.

1. Choose **Save**, then choose **Publish**.

**Important**  
The **Transfer to Voicemail** block is non-terminal. Voicemail does not end the call, and the caller continues through the flow after leaving a message.

**Important**  
Voicemail audio is captured if automated interaction (IVR) recording is enabled. To exclude it, add a **Set recording, analytics, and processing behavior** block before the **Transfer to Voicemail** block that turns off automated interaction recording, and another one after it that turns it back on.

The following screenshot shows the **Transfer to Voicemail** block configuration pane. It provides the **Voicemail greeting** options (**Audio prompt from library**, **Audio prompt from Amazon S3**, and **Text-to-speech**), the **Task configuration** and flow selection, and the **Maximum voicemail duration** control.

![The Transfer to Voicemail block configuration pane.](https://docs.aws.amazon.com/connect/latest/adminguide/images/transfer-to-voicemail-block-config.png)


### Voicemail greeting
<a name="voicemail-greeting"></a>

The greeting is the audio the caller hears before recording begins. The greeting options work the same way as in the **Play prompt** block. For more information, see [Play prompt](https://docs.aws.amazon.com/connect/latest/adminguide/play.html). Choose one of the following options:
+ **Audio prompt from library** – Select an existing prompt from your instance's prompt library. To manage prompts, see [Prompt](https://docs.aws.amazon.com/connect/latest/adminguide/prompts.html).
+ **Audio prompt from Amazon S3** – Reference an audio file stored in an Amazon S3 bucket.
+ **Text-to-speech** – Enter text or SSML that Connect Customer converts to speech.

You can set each option manually, or dynamically with a contact attribute so that the greeting is chosen at runtime.

**Note**  
The block doesn't play a tone between the greeting and the recording. End the greeting with a clear cue so the caller knows when to start speaking, for example, "Please leave your message now."

### Task configuration
<a name="voicemail-task-configuration"></a>

When the caller finishes recording, the block creates a voicemail task. Configure how the task is created:
+ **Manual creation** – Select the voicemail task handling flow you created in the Set up voicemail task handling flow section, and enter a name for the task.
+ **Use template** – Select a task template that defines the task fields. For more information, see [Task templates](https://docs.aws.amazon.com/connect/latest/adminguide/task-templates.html).

### Maximum voicemail duration
<a name="voicemail-maximum-duration"></a>

This setting is optional. If you don't set it, the maximum recording length is 120 seconds. To change it, select **Set maximum duration** and enter a value up to 1800 seconds (30 minutes), either manually or dynamically with a contact attribute. If the caller's recording reaches this limit, the block ends the recording and proceeds through the **Timeout** output.

### Set task attributes (optional)
<a name="voicemail-set-task-attributes"></a>

Task attributes are key-value pairs attached to the voicemail task when it is created. They add context that travels with the task. The agent can see them while handling the task, and the voicemail task's contact flow can read them to make routing and other decisions. They are also available for notifications, Lambda functions, and reporting.

Each attribute has two parts:
+ **Key** – A name you enter. It is free text, and there is no predefined list. Do not use `$` or `.` in the key name.
+ **Value** – Set either manually (a fixed text value) or dynamically by referencing an attribute from the voice contact. For dynamic values, choose the **Namespace** and **Key** from the dropdown list, or type the JSONPath reference directly, for example, `$.ContactId`.

**To set task attributes**

1. Open the **Transfer to Voicemail** block's properties and locate the **Task configuration** section.

1. Under **Task attributes**, choose **Add task attributes**. The following screenshot shows two example task attributes.  
![Two task attributes: source, set to Voicemail, and contactId, set from the contact ID.](https://docs.aws.amazon.com/connect/latest/adminguide/images/voicemail-task-attributes.png)

1. Enter the **Destination Key**, which is the attribute name.

1. Set the **Value**:
   + Choose **Set manually** to enter a fixed value, or
   + Choose **Set dynamically** and select a **Namespace** and **Key**.

1. Repeat for each attribute you want to add.

1. Choose **Save**, then choose **Publish**.

**Note**  
Attribute names and JSONPath references come from the [List of available contact attributes](https://docs.aws.amazon.com/connect/latest/adminguide/connect-attrib-list.html).

The following example attributes are useful on voicemail tasks. Dynamic values are read from the voice contact's context when the voicemail task is created.


| **Key (you type)** | **Value type** | **Namespace and key** | **Purpose** | 
| --- | --- | --- | --- | 
| `voiceContactId` | Dynamic | `System - Contact Id` | The original voice contact ID, to correlate the task with the call. | 
| `queueName` | Dynamic | `System - Queue Name` | The queue the caller came through. | 
| `callingNumber` | Dynamic | `System - Customer Endpoint` | The customer's calling number. | 

## Enable conversational analytics (optional)
<a name="voicemail-enable-analytics"></a>

Conversational analytics provides voicemail transcription, PII redaction, and sentiment analysis. You configure this in the voicemail task handling flow, using a **Set recording, analytics, and processing behavior** block placed before the **Transfer to queue** block.

The following diagram shows the task handling flow with conversational analytics enabled. A **Set recording, analytics, and processing behavior** block runs before the **Transfer to queue** block, and its **Success** and **Time limit exceeded** outputs connect to **Transfer to queue**.

![The voicemail task handling flow with conversational analytics before Transfer to queue.](https://docs.aws.amazon.com/connect/latest/adminguide/images/voicemail-task-flow-analytics.png)


### Prerequisites for conversational analytics
<a name="voicemail-analytics-prerequisites"></a>

Before you configure conversational analytics, confirm the following:
+ Conversational analytics is enabled on your instance. For setup instructions, see [Enable conversational analytics](https://docs.aws.amazon.com/connect/latest/adminguide/enable-analytics.html#enable-cl).

### Configure analytics in the task handling flow
<a name="voicemail-configure-analytics"></a>

The following screenshot shows the **Set recording, analytics, and processing behavior** block configured for voicemail. The dialog provides the **Analytics languages** setting, redaction, AI sentiment analysis, and a timeout.

![The Set recording, analytics, and processing behavior dialog configured for voicemail.](https://docs.aws.amazon.com/connect/latest/adminguide/images/voicemail-analytics-config.png)


1. In the Connect Customer admin website, choose **Routing**, **Flows**, and open your voicemail task handling flow.

1. From the block library, drag a **Set recording, analytics, and processing behavior** block onto the flow designer. Place it before the **Transfer to queue** block so that conversational analytics is active when the task is processed.

1. Open the block's properties:
   + Under **Select action**, select **Set recording and analytics behavior**.
   + Under **Select Channel**, select **Voicemail (Task)**.
   + Under **Enable conversational analytics**, select **Enable conversational analytics**. This enables transcripts, PII redaction, and sentiment analysis.
   + Under **Configure conversational analytics**:
     + Select the **Analytics languages** that matches the expected caller language.
     + (Optional) Under **Redaction**, select **Enable conversational analytics redaction** to remove PII from the voicemail transcript before agents see it.
     + (Optional) Under **AI analytics**, choose **Sentiment analysis** for sentiment analysis during the voicemail recording.
   + Under **Timeout**, set the maximum time to wait for analytics to be ready before the voicemail task is sent to the agent, for example, 120 seconds.
**Note**  
Analysis time grows with the length of the recording, so set this timeout with your maximum voicemail duration in mind. If the analysis finishes within the timeout, the task is delivered with the transcript, redaction, and sentiment attached. If the timeout expires first, the task is delivered without them, so the agent is not kept waiting. The analysis still completes in the background and attaches to the voicemail contact, so the transcript appears on the contact shortly after.

1. Connect the block's **Success** and **Time limit exceeded** outputs to **Transfer to queue**.

1. Choose **Save**, then choose **Publish**.

### Configure CORS on your call recordings bucket
<a name="voicemail-configure-cors"></a>

To show voicemail recordings and transcripts in the agent workspace, Connect Customer reads the recording and transcript files from the Amazon S3 bucket that stores your call recordings. Add a cross-origin resource sharing (CORS) rule to that bucket that allows `GET` requests from your Connect Customer instance.

The CORS rule doesn't grant access to your bucket. Each request still uses a pre-signed URL, which Connect Customer issues only to users who have permission to view the voicemail.

**Important**  
Without this rule, voicemail recordings and transcripts don't load in the agent workspace.

1. In the Connect Customer console, choose your instance, choose **Data storage**, and note the Amazon S3 bucket under **Call recordings**.

1. Open the Amazon S3 console and choose that bucket.

1. On the **Permissions** tab, under **Cross-origin resource sharing (CORS)**, choose **Edit**.

1. Add the following rule. Replace `{{instance-alias}}` with the alias of your Connect Customer instance. If the bucket already has CORS rules, such as the rule for email attachments, add this rule to the list. Don't replace the existing rules.

   ```json
   [
       {
           "AllowedMethods": ["GET"],
           "AllowedOrigins": [
               "https://{{instance-alias}}.my.connect.aws",
               "https://{{instance-alias}}.awsapps.com"
           ]
       }
   ]
   ```

1. Choose **Save changes**.

For more information, see [Cross-origin resource sharing (CORS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html) in the *Amazon S3 User Guide*.

## Enable email, SMS, or WhatsApp notifications (optional)
<a name="voicemail-enable-notifications"></a>

When a voicemail task is created, you can send an email, SMS, or WhatsApp notification to your team that a voicemail is waiting. This uses a **Send message** block placed in the voicemail task handling flow. This section shows how to enable email notification as an example.

The following diagram shows a voicemail task handling flow that sends an email notification. A **Send message** block runs after **Set working queue** and before **Transfer to queue**.

![The voicemail task handling flow with a Send message block for email notification.](https://docs.aws.amazon.com/connect/latest/adminguide/images/voicemail-task-flow-email-notification.png)


### Prerequisites for notifications
<a name="voicemail-notifications-prerequisites"></a>

Before you configure notifications, confirm the following:
+ Email, SMS, or WhatsApp messaging is enabled on your instance. See [Set up email](https://docs.aws.amazon.com/connect/latest/adminguide/setup-email-channel.html), [Set up SMS messaging](https://docs.aws.amazon.com/connect/latest/adminguide/setup-sms-messaging.html), or [Set up WhatsApp](https://docs.aws.amazon.com/connect/latest/adminguide/whatsapp-integration.html).

The following screenshot shows the **Send message** block configured for an email notification.

![The Send message block configured for an email notification.](https://docs.aws.amazon.com/connect/latest/adminguide/images/voicemail-send-message-email.png)


### Configure the Send message block
<a name="voicemail-configure-send-message"></a>

1. In the Connect Customer admin website, choose **Routing**, **Flows**, and open your voicemail task handling flow.

1. From the block library, drag a **Send message** block onto the flow designer. Place it after the **Set working queue** block and before the **Transfer to queue** block. This ordering matters for two reasons:
   + Blocks placed after **Transfer to queue** never run, because that block places the task in the queue and ends the flow.
   + Placing the block after **Set working queue** means queue attributes, such as the queue name, are already set and can be referenced in the notification message.

1. Open the block's properties and configure the message:
   + **Message type** – Choose **Email**. You can also choose **SMS** or **WhatsApp**.
   + **From** – Select the email address configured for your instance.
   + **To** – Choose **Set manually** to enter the recipient, or **Set dynamically** to set it from a contact attribute.
   + **Message** – Choose **Use template** to select a prepared notification template, or **Use text** to enter the message directly. WhatsApp messages must use a template; **Use text** isn't available for WhatsApp.
   + (SMS and WhatsApp only) **Flow** – Select the flow that handles the outbound contact created for the notification message.
   + **Link to contact** – Choose whether to associate the outbound notification contact with the voicemail task. Linking makes the notification visible in the task's contact detail page. Leave it unlinked to keep the records separate.

1. Connect the **Send message** block's **Success** output to **Transfer to queue**.

1. Connect the **Error** output to **Transfer to queue** as well.
**Note**  
This example routes the task to the queue on both the **Success** and **Error** outputs, so a failed notification does not block the voicemail from being routed. If you want different behavior on failure, such as a retry or an alert, wire the **Error** output to that handling instead.

1. Choose **Save**, then choose **Publish**.

**Note**  
For more information about the **Send message** block, including message size limits and template usage, see [Send message](https://docs.aws.amazon.com/connect/latest/adminguide/send-message.html).

## Related topics
<a name="voicemail-related-topics"></a>
+ [Transfer to voicemail block](https://docs.aws.amazon.com/connect/latest/adminguide/transfer-to-voicemail.html)
+ [The task channel in Connect Customer](https://docs.aws.amazon.com/connect/latest/adminguide/tasks.html)
+ [Analyze conversations using conversational analytics](https://docs.aws.amazon.com/connect/latest/adminguide/analyze-conversations.html)
+ [List of security profile permissions](https://docs.aws.amazon.com/connect/latest/adminguide/security-profile-list.html)
+ [Send message block](https://docs.aws.amazon.com/connect/latest/adminguide/send-message.html)
+ [Set up SMS messaging](https://docs.aws.amazon.com/connect/latest/adminguide/setup-sms-messaging.html)
+ [Update instance settings: Data storage](https://docs.aws.amazon.com/connect/latest/adminguide/update-instance-settings.html)