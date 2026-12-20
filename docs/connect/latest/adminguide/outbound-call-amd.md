

# Detect answering machines on agent-initiated outbound calls in Connect Customer

Answering machine detection (AMD) determines whether a person or an answering machine answered an agent-initiated outbound call or an agent-first callback. Your outbound whisper flow checks whether an answering machine answered the call before Connect Customer connects the agent. The flow can then, for example, connect the agent only when a person answers, or schedule a callback when the call reaches voicemail.

AMD for agent-initiated outbound and agent-first callback contacts requires Connect Customer. It isn't supported in Connect Customer Basic.

AMD doesn't apply to consult, conference, and transfer calls to external numbers, which use the [EXTERNAL\_OUTBOUND](contact-initiation-methods.md#external-outbound-initiation-method) initiation method. No outbound whisper flow runs for these calls.

## How it works
<a name="outbound-call-amd-how-it-works"></a>
+ For an agent-initiated outbound call or an agent-first callback, Connect Customer runs the outbound whisper flow of the queue for that call. For an agent-initiated outbound call, this is the **Default outbound queue** in the agent's routing profile. For a callback, it's the queue that the callback is routed to.
+ The [Call phone number](call-phone-number.md) block in that flow places the call. With **Enable answering machine detection** selected, the flow waits for the AMD result after the call is answered, and then continues to the next block.
+ The [Check call progress](check-call-progress.md) block routes the contact on the result. When the flow ends, Connect Customer connects the agent to the customer. To end the call instead, use the [Disconnect / hang up](disconnect-hang-up.md) block.

## Set up answering machine detection
<a name="outbound-call-amd-set-up"></a>

1. On the left navigation menu, choose **Routing**, **Flows**.

1. To create a flow, choose the down arrow next to **Create flow**, and then choose **Create outbound whisper flow**. To use an existing outbound whisper flow, open it.

1. Add a [Call phone number](call-phone-number.md) block, and connect the **Entry point** block to it. Under **AMD**, select **Enable answering machine detection**, and then choose an **Answer machine prompt** option. For details on the options, see [Answering machine detection](call-phone-number.md#call-phone-number-amd).

1. Add a [Check call progress](check-call-progress.md) block after it, and connect each of its branches. For an example, see the next section.

1. Publish the flow.

1. Set the flow as the outbound whisper flow of each queue it applies to: the agents' default outbound queue, and the queues that callbacks are routed to. Choose **Routing**, **Queues**, open the queue, and in the **Outbound whisper flow** box, choose the flow. For more information about queue settings, see [Create a queue using the Connect Customer admin website](create-queue.md).

## Example: Route the call based on who answers
<a name="outbound-call-amd-example"></a>

In this example, the outbound whisper flow uses the following blocks and branches:

1. **Call phone number**, with **Enable answering machine detection** selected.

1. **Check call progress**.

1. **Call answered**, **Not detected** and **Error**: to play a message first, such as a call recording notice, add **Play prompt**. When the flow ends, Connect Customer connects the agent to the customer.

1. **Voicemail (beep)** and **Voicemail (no beep)**: add **Disconnect / hang up**. To leave a voicemail message first, add **Play prompt** before it, and choose **Await voicemail prompt** so that the message starts after the voicemail prompt. To call the customer back later, add **Transfer to queue** (**Transfer to callback**) before **Disconnect / hang up**. For details, see [Transfer to Callback (scheduling callbacks)](transfer-to-queue.md#transfer-to-queue-callback).

**Important**  
A callback runs the outbound whisper flow of the queue it's routed to. If that flow also schedules a callback, each callback that reaches voicemail schedules another one. Route callbacks to a queue whose outbound whisper flow doesn't schedule callbacks.

The following image shows this example in the flow designer. **Call answered** connects to **Play prompt**, and then to **End flow / Resume**. **Not detected** and **Error** connect to **End flow / Resume**. **Voicemail (beep)** and **Voicemail (no beep)** connect to **Transfer to queue**, and then to **Disconnect / hang up**.

![Outbound whisper flow that connects the agent when a person answers and schedules a callback on voicemail.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-phone-number-amd-example-flow.png)


## Tell the agent why a call ended
<a name="outbound-call-amd-agent-whisper"></a>

If your outbound whisper flow ends some calls, for example calls that reach voicemail, you can play a short whisper to tell the agent why. Add a [Set event flow](set-event-flow.md) block before the **Call phone number** block. Choose **Set whisper flow for Agent post AMD**, and then select an agent whisper flow.

In the agent whisper flow, add a [Check call progress](check-call-progress.md) block. Play a message only on the branches where your outbound whisper flow ends the call, and connect the other branches to **End flow / Resume**. Don't play a message on **Call answered**, because the customer waits in silence while the whisper plays. The following image shows an example agent whisper flow. When the call reaches voicemail, it plays "Voicemail detected" to the agent.

![Agent whisper flow that plays a message to the agent on both voicemail branches and ends the flow on the other branches.](https://docs.aws.amazon.com/connect/latest/adminguide/images/outbound-call-amd-agent-whisper-flow.png)


**Important**  
Keep the agent whisper after AMD under 5 seconds. If it runs longer, Connect Customer disconnects the call to the customer. While the whisper plays, the customer hears silence.