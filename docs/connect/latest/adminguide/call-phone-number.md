

# Flow block in Connect Customer: Call phone number

This topic defines the flow block for the call phone number used for voice interactions with contact center customers.

## Description
<a name="call-phone-number-description"></a>
+ Use this block to set the caller ID number for an outbound call in an **Outbound Whisper** flow.
+ You can also turn on answering machine detection (AMD), which determines whether a person or an answering machine answered the call.

**Important**  
To display a custom caller ID, the [Call phone number](call-phone-number.md) block must run before any block that plays audio, such as **Play prompt**. This includes audio blocks inside a module run by **Invoke module**. When the outbound whisper flow reaches its first audio block, Connect Customer places the call. If the flow hasn't set the caller ID yet, the call uses the queue's **Outbound caller ID number**, and Connect Customer returns no error.

## Supported channels
<a name="call-phone-number-channels"></a>

The following table lists how this block routes a contact who is using the specified channel. 


| Channel | Supported? | 
| --- | --- | 
| Voice | Yes | 
| Chat | No  | 
| Task | No | 
| Email | No | 

## Flow types
<a name="call-phone-number-types"></a>

You can use this block in the following [flow types](create-contact-flow.md#contact-flow-types):
+ Outbound Whisper flow

## Properties
<a name="call-phone-number-properties"></a>

The following image shows an example of what the **Call phone number** properties page looks like when you select a phone number manually. The **Select a number from your instance** option is selected, and the dropdown menu displays a list of available phone numbers claimed for your instance.

![The Call phone number properties page. The Select a number from your instance option.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-phone-number1.png)


The following image shows an example of what the **Call phone number** properties page looks like when you select a phone number dynamically. The **Use Attribute** option is selected. The **Namespace** box is set to **User-defined**. The **Attribute** box is set to **MainPhoneNumber**. 

![The properties page of the Call phone number block. The Use Attribute option is selected, Namespace is set to User-defined.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-phone-number2.png)


Outbound whisper flows run in Connect Customer immediately after an agent accepts the call during direct dial and callback scenarios. When the flow runs: 
+ The caller ID number is set if one is specified in the [Call phone number](call-phone-number.md) block.
+ If no caller ID is specified in the [Call phone number](call-phone-number.md) block, the caller ID number defined for the queue is used when the call is placed.
+ When there is an error with a call that is initiated by the [Call phone number](call-phone-number.md) block, the call is disconnected and the agent is placed in **AfterContactWork** (ACW).

Only published flows can be selected as the outbound whisper flow for a queue.

### Answering machine detection
<a name="call-phone-number-amd"></a>

Requires Connect Customer. Under **AMD**, select **Enable answering machine detection**, and then choose one of the following **Answer machine prompt** options:
+ **Immediate detection** (default): Returns the result as soon as a person or an answering machine is detected. Voicemail is reported as **Voicemail (no beep)**.
+ **Await voicemail prompt**: Waits for the voicemail beep before returning the result, so a message you play next starts after the voicemail prompt. Voicemail is reported as **Voicemail (beep)** or **Voicemail (no beep)**.

After the call is answered, the flow waits for the AMD result, and then continues to the next block. To route on the result, use [Check call progress](check-call-progress.md).

For campaign preview calls, the campaign's AMD setting is used instead.

AMD doesn't apply to consult, conference, and transfer calls to external numbers (the [EXTERNAL\_OUTBOUND](contact-initiation-methods.md#external-outbound-initiation-method) initiation method), because no outbound whisper flow runs for them.

The following image shows the **AMD** section of the **Call phone number** properties page, with **Enable answering machine detection** selected and **Immediate detection** chosen.

![AMD section with Immediate detection selected.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-phone-number-amd.png)


For how to set up answering machine detection, with an example flow, see [Detect answering machines on agent-initiated outbound calls in Connect Customer](outbound-call-amd.md).

**Note**  
To use a custom caller ID, you must open an Support ticket to enable this feature. For more information, see [Set up outbound caller ID](https://docs.aws.amazon.com/connect/latest/adminguide/queues-callerid.html).

## Configured block
<a name="call-phone-number-configured-block"></a>

The following image shows an example of what this block looks like when it is configured. It shows the **Caller ID** phone number, and a **Success** branch.

![A configured Call phone number block.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-phone-number-configured.png)


There is no error branch for the block. If a call is not successfully initiated, the flow ends and the agent is placed in an **AfterContactWork** (ACW). 

## Sample flows
<a name="call-phone-number-sample-flows"></a>

Connect Customer includes a set of sample flows. For instructions that explain how to access the sample flows in the flow designer, see [Sample flows in Connect Customer](contact-flow-samples.md). Following are topics that describe the sample flows which include this block.
+ [Sample customer queue priority flow in Connect Customer](sample-customer-queue-priority.md)
+  [Sample queue configurations flow in Connect Customer](sample-queue-configurations.md)

## Scenarios
<a name="call-phone-number-scenarios"></a>

See these topics for more information about caller ID works:
+ [Set up outbound caller ID in Connect Customer](queues-callerid.md)