

# Live screen monitoring in Amazon Connect Customer

With live screen monitoring, a supervisor can see the agent's desktop in real time, during a contact. Live screen monitoring sends no audio. To hear the agent and the customer during a contact, use it together with [silent monitoring](monitor-conversations-howto.md) or [barge-in](monitor-barge.md).

**Important**  
Currently, live screen monitoring is available only when the agent workstation runs Windows. The supervisor can monitor from any operating system that has a supported browser.  
[Policy-based redaction](rule-based-redaction-screen-recording.md) does not apply to live screen monitoring. The supervisor sees the agent's desktop as it is, including sensitive data.

Live screen monitoring uses the Amazon Connect Customer Client Application on the agent workstation. For installation instructions, see [Amazon Connect Customer Client Application](amazon-connect-client-app.md).

**Topics**
+ [What the supervisor sees](#lsm-supervisor-view)
+ [How live screen monitoring works](#lsm-how-it-works)
+ [Specifications](#lsm-specifications)
+ [Next steps](#lsm-next-steps)
+ [Set up live screen monitoring in Amazon Connect Customer](set-up-live-screen-monitoring.md)
+ [Monitor an agent's screen in real time in Amazon Connect Customer](monitor-agent-screen.md)
+ [Review live screen monitoring recordings in Amazon Connect Customer](review-lsm-recordings.md)
+ [Frequently asked questions about live screen monitoring in Amazon Connect Customer](faq-live-screen-monitoring.md)

## What the supervisor sees
<a name="lsm-supervisor-view"></a>

The following image shows the supervisor's view. The monitoring window, on the right, shows the agent's desktop. In this example, the agent workstation has three monitors. The window shows all three together, in the same layout as on the agent workstation. In the Contact Control Panel (CCP), on the left, the supervisor [monitors the chat conversation](monitor-conversations.md) for the same contact.

![An agent's three monitors in the Live Screen Monitor window, next to the supervisor's Contact Control Panel in monitor mode.](https://docs.aws.amazon.com/connect/latest/adminguide/images/live-screen-monitoring-supervisor-view.png)


## How live screen monitoring works
<a name="lsm-how-it-works"></a>

The following diagram shows the high-level components of live screen monitoring. The components are the agent workstation (with the CCP and the Amazon Connect Customer Client Application), Amazon Connect Customer, the supervisor, and the optional Amazon S3 bucket.

![A supervisor starts monitoring from a dashboard. The Client Application sends the live view to the monitoring window.](https://docs.aws.amazon.com/connect/latest/adminguide/images/live-screen-monitoring-flow.png)


The monitoring session ends when the last supervisor leaves, or when the agent has no more contacts. For the other conditions, see [When a monitoring session stops](monitor-agent-screen.md#lsm-session-end). For the network calls between the components, see [Sequence diagram](sr-system-req.md#sequence-diagram).

Optionally, Amazon Connect Customer can save a recording of the monitoring session to Amazon S3. These recordings do not support policy-based redaction. For the steps, see [Step 2: (Optional) Save recordings of monitoring sessions to Amazon S3](set-up-live-screen-monitoring.md#lsm-setup-step2).

## Specifications
<a name="lsm-specifications"></a>

The following table lists the requirements, the screen capture specifications, and the limits of live screen monitoring.


| Item | Value | 
| --- | --- | 
| Agent workstation | Windows, with version 4.0.0 or later of the Amazon Connect Customer Client Application. | 
| Captured area | The full desktop, with all monitors together. The mouse pointer is visible. | 
| Maximum resolution | 3840 x 2160 pixels for all monitors together. Live screen monitoring scales down a larger desktop to fit. | 
| Frame rate | Approximately 5 frames per second | 
| Audio | To monitor the conversation between the agent and the customer, use [silent monitoring](monitor-conversations-howto.md). | 
| Maximum number of supervisors that can monitor the same agent at the same time | 2 | 
| Maximum number of agents that one supervisor can monitor at the same time | 1 | 
| Contact channels | Any channel. The agent must be on a contact that is connected, on hold, paused, or in After Contact Work (ACW). | 
| Network bandwidth for the agent workstation (upload) | Approximately 500 Kbps during typical office work. We recommend at least 1.2 Mbps of upload bandwidth for agents with multiple monitors and rapid motion. | 
| Network bandwidth for the supervisor (download) | Approximately the same as the upload bandwidth of the agent workstation, for each monitoring session. | 

## Next steps
<a name="lsm-next-steps"></a>

1. Check the requirements. See [System and network requirements](sr-system-req.md).

1. Install the Amazon Connect Customer Client Application on the agent workstations. See [Amazon Connect Customer Client Application](amazon-connect-client-app.md).

1. Set up live screen monitoring. See [Set up live screen monitoring](set-up-live-screen-monitoring.md).

1. Monitor an agent's screen. See [Monitor an agent's screen](monitor-agent-screen.md).

1. Review the recordings of monitored contacts. See [Review live screen monitoring recordings](review-lsm-recordings.md).

For answers to common questions, see [Frequently asked questions about live screen monitoring in Amazon Connect Customer](faq-live-screen-monitoring.md).