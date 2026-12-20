

# Handle voicemail tasks

This page describes how you can handle voicemail tasks as an agent. When a caller leaves a voicemail, Amazon Connect Customer delivers it to you as a task. A voicemail task behaves like any other task: you accept it, handle it, and close it.

The key difference is that a voicemail task includes an embedded audio player for the recording and a transcript of the caller's message, if conversational analytics is enabled. For more information, see [Set up voicemail](voicemail-set-up.md).

You can receive voicemail tasks in the following interfaces:
+ **Contact Control Panel (CCP)** — You can use the standalone CCP or the CCP embedded in a custom application.
+ **Agent Workspace** — You can use the full Connect Customer agent workspace.

This page explains how to accept a voicemail task that Connect Customer automatically routes to you, listen to the recording, review the transcript, and close the task.

## Prerequisites
<a name="voicemail-agent-prerequisites"></a>

Before you can handle voicemails, confirm the following:
+ **Task channel enabled** — Your routing profile must include the Task channel. For more information, see [Routing profile channel settings](https://docs.aws.amazon.com/connect/latest/adminguide/routing-profiles.html#example-routing-concurrency).
+ **Voicemail permissions granted** — Your security profile must include access to voicemail recordings and transcripts. For more information, see [Set up voicemail](voicemail-set-up.md).

## Handle a voicemail task
<a name="voicemail-agent-handle"></a>

When a voicemail task is routed to you, you can receive it in the Contact Control Panel (CCP) or Agent Workspace like any other task. The task includes the voicemail recording and transcript.

When you handle a voicemail task, you work with three areas of the task management interface. An incoming task notification shows a new voicemail task that is waiting for you to accept it. After you accept the task, the connected task view shows the voicemail transcript and the caller's details. The quick connects panel provides the option to transfer the task to another agent or queue. Each area shows a timer with the task duration.

The following image shows these three areas in the Contact Control Panel: the incoming task notification with the **Accept task** button, the connected task with the voicemail player, transcript, caller number, date and time of the call, and queue, and the **Quick connects** panel with the **Transfer** button.

![Three Contact Control Panel views of a voicemail task: the incoming task, the connected task, and the Quick connects panel.](https://docs.aws.amazon.com/connect/latest/adminguide/images/voicemail-agent-ccp-task.png)


### Accept a voicemail task
<a name="voicemail-agent-accept"></a>

1. When a voicemail task arrives, respond to the notification in your Contact Control Panel or Agent Workspace.

1. Choose **Accept** to accept the task. Depending on the setting, Connect Customer can also auto-accept a voicemail task.

1. In the task view, review the following:  
**Audio player**  
Use the controls to play and pause the voicemail recording, move forward or backward in it, and adjust the playback speed.  
**Transcript**  
Read the full or redacted text of the caller's message, if conversational analytics is enabled. Connect Customer can also redact the recording.  
**Task attributes**  
Review the caller's phone number, timestamp, queue name, and any additional attributes that your administrator configured for the task.

**Note**  
Each voicemail arrives as a separate task. You can hold more than one voicemail task at a time if your administrator configured task concurrency in your routing profile.  
If you reject the voicemail task, it returns to the queue, where another agent in that queue can accept it.

### Listen to the voicemail
<a name="voicemail-agent-listen"></a>

The voicemail task view includes an audio player, where you can do the following:
+ Choose **Play** to listen to the recording.
+ Drag the **Progress Bar** to move forward or backward in the recording.
+ Choose **More options** to adjust the playback speed.

### (Optional) Transfer the voicemail to another agent
<a name="voicemail-agent-transfer"></a>

If a different agent or team needs to handle the voicemail, you can transfer the task:

1. While the voicemail task is open, choose **Quick connects**.

1. Select the agent or queue to transfer the voicemail task to.

1. Choose **Transfer task** to complete the transfer.

The voicemail task, including the recording and transcript, transfers to the selected agent or queue. For more information, see [Transfer a task](https://docs.aws.amazon.com/connect/latest/adminguide/transfer-task.html).

### Close the voicemail task
<a name="voicemail-agent-close"></a>

After you listen to the voicemail and complete any follow-up actions, such as calling the customer back, close the task:

1. Choose **End task** to close the voicemail task.

1. In After Contact Work (ACW), add notes or select a disposition code before the task closes, if your administrator configured it.

## Related topics
<a name="voicemail-agent-related"></a>
+ [Accept a task](https://docs.aws.amazon.com/connect/latest/adminguide/accept-task.html)
+ [Search for contacts](https://docs.aws.amazon.com/connect/latest/adminguide/contact-search.html)
+ [Transfer a task](https://docs.aws.amazon.com/connect/latest/adminguide/transfer-task.html)