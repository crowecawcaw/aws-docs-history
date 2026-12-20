

# Flow block in Connect Customer: Transfer to voicemail

This topic defines the flow block that lets a caller leave a voicemail.

## Description
<a name="transfer-to-voicemail-description"></a>
+ Use this block to let a caller leave a voicemail. The block plays a greeting that you choose, and then records the caller's message.
+ Connect Customer stores the recording and delivers it to your agents as a voicemail task, which a flow that you choose handles.
+ Recording stops when the caller presses \#, when the recording reaches the maximum duration, or when the caller hangs up.
+ This block doesn't end the call. After this block, the contact continues to the next block.
+ If the caller hangs up after recording starts, Connect Customer still delivers the voicemail. If the caller hangs up during the greeting, Connect Customer creates no voicemail.

## Supported channels
<a name="transfer-to-voicemail-channels"></a>

The following table lists how this block routes a contact who is using the specified channel.


| Channel | Supported? | 
| --- | --- | 
| Voice | Yes | 
| Chat | No - Error branch | 
| Task | No - Error branch | 
| Email | No - Error branch | 

## Flow types
<a name="transfer-to-voicemail-types"></a>

You can use this block in the following [flow types](create-contact-flow.md#contact-flow-types):
+ Inbound flow
+ Customer queue flow
+ Customer hold flow
+ Customer whisper flow
+ Outbound whisper flow
+ Agent hold flow
+ Agent whisper flow
+ Transfer to agent flow
+ Transfer to queue flow

This block isn't available in campaign flows or flow modules.

## Properties
<a name="transfer-to-voicemail-properties"></a>

![The Transfer to voicemail block properties.](https://docs.aws.amazon.com/connect/latest/adminguide/images/transfer-to-voicemail-block-config.png)


The following table lists the properties for this block.


| Property | Description | Required or default | Limits | 
| --- | --- | --- | --- | 
| Voicemail greeting | Audio the caller hears before recording starts: **Audio prompt from library**, **Audio prompt from S3**, or **Text-to-speech** (text or SSML). Each option accepts a contact attribute, so you can set the greeting dynamically. | Required. No default. | Exactly one source. | 
| Task configuration: Create manually | **Flow** (the flow that handles the voicemail task), **Task name**, and optional **Description**, **References**, and **Segment attributes**. | **Flow** and **Task name** are required when you don't use a template. | Reference types: URL, NUMBER, STRING, DATE, EMAIL. You can't set segment attributes that Connect Customer owns. | 
| Task configuration: Use template | The task template that defines the task fields. | Required when you use a template. | Static value only. A template that requires a **Schedule** field makes delivery fail. An optional **Schedule** field is ignored. | 
| Task attributes | Key-value pairs added to the task, set manually or dynamically. | Optional. |  | 
| Maximum voicemail duration | Longest recording allowed, in seconds. Select **Set maximum duration** to change it. Set manually or dynamically. | Optional. Default 120 seconds. | 1–1800 seconds (30 minutes). | 

## Configured block
<a name="transfer-to-voicemail-configured"></a>

The following image shows an example of what this block looks like when it is configured. It has the following branches:
+ **Success**: the caller pressed \# to end the recording. Connect Customer delivers the voicemail task after it processes the recording.
+ **Timeout**: the recording reached the maximum duration. Connect Customer keeps the recording and delivers the voicemail task, as on **Success**.
+ **Error**: Connect Customer couldn't capture the voicemail, and creates no task.
+ If the caller hangs up while the block runs, the contact takes no branch, because the call has ended:
  + **After recording starts**: Connect Customer keeps the recording and delivers the voicemail task, as on **Success**.
  + **During the greeting, before recording starts**: Connect Customer creates no voicemail and delivers no task.

### What happens to a queued contact
<a name="transfer-to-voicemail-queued-contact"></a>

When the block runs while the contact is in a queue, for example in a customer queue flow, Connect Customer removes the contact from the queue before the greeting plays. Agents can't be offered the contact while the caller leaves a voicemail.

After recording starts, the contact isn't counted in Contacts abandoned, Average queue abandon time, or Contacts abandoned in X seconds. If the caller hangs up during the greeting, before recording starts, the contact is counted as abandoned.

After the block, what happens depends on the next block in the flow:
+ **Disconnect**: the call ends.
+ **Transfer to queue**: Connect Customer transfers the contact to that queue, whether it's the same queue or a different one.
+ The flow reaches its end: the contact goes back into its queue. To avoid this, end the path after the block with a **Disconnect** block.

## Error scenarios
<a name="transfer-to-voicemail-errorscenarios"></a>

A contact is routed down the **Error** branch in the following situations:
+ The contact isn't a voice contact.
+ A value resolved at run time is invalid. For example, no greeting source, no task name, no flow without a template, or a duration outside 1–1800.
+ The contact already has 3 voicemails.
+ The greeting fails to play.
+ Recording fails to start.

## Flow logs
<a name="transfer-to-voicemail-flow-logs"></a>

Before the block runs, the log entry includes `MaxDurationSeconds`, the greeting parameter (`GreetingPromptId`, `GreetingText`, `GreetingSSML`, or `GreetingMediaUri`), `TaskName`, `ContactFlowId`, `TaskDescription`, and `TaskTemplateId`, when set. Task attributes, references, and segment attributes aren't logged.

After the block runs, `Results` is empty for **Success**, `Timeout` for **Timeout**, and `NoMatchingError` for **Error**.

## Configuration tips
<a name="transfer-to-voicemail-tips"></a>
+ The block doesn't play a tone between the greeting and the recording. End the greeting with a clear cue, for example "Please leave your message now. Press pound when you're finished."
+ Callers end the recording by pressing \#. You can't change this key.
+ If automated interaction (IVR) recording is on, it also records the voicemail audio. To exclude it, add a [Set recording, analytics, and processing behavior](set-recording-analytics-processing-behavior.md) block before this block that turns off automated interaction recording, and another one after it that turns it back on.
+ A caller can leave at most 3 voicemails on one contact. After that, the block takes the **Error** branch.
+ This block is available only when next generation Connect Customer is enabled for your instance. For more information, see [Enable next generation Connect Customer](https://docs.aws.amazon.com/connect/latest/adminguide/enable-nextgeneration-amazonconnect.html).