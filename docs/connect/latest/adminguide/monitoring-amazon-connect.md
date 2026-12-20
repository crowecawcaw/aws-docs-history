

# Monitor live and recorded conversations using Connect Customer conversational analytics

Managers can monitor or listen-in to live conversations between agents and contacts. They can also review and download recordings of past interactions for both automated interactions (IVR) and agent interactions. 

Supervisors can also use live screen monitoring to see an agent's screen in real time while the agent is on a contact. Live screen monitoring has its own setup and its own security profile permission. For more information, see [Live screen monitoring in Amazon Connect Customer](live-screen-monitoring.md).

Connect Customer provides two options to set up contact monitoring:
+ **Multi-party contacts**: Monitor live conversations that have up to six participants. There's no additional charge for this option.

  With this option, you can [barge](monitor-barge.md) into live conversations (voice and chats), and record chat transcripts.

  You enable this capability on the Connect Customer console by choosing **Enable Multi-Party Calls and Enhanced Monitoring for Voice** and **Enable Multi-Party Chats and Enhanced Monitoring for Chat**, as shown in the following image.   
![The Telephony and chat options page, the enhanced contact monitoring capabilities section.](https://docs.aws.amazon.com/connect/latest/adminguide/images/barge-voice-chat-enable.png)
+ **Three-party voice contacts**: Monitor conversations that have up to three participants. This is the default behavior. There's no additional charge for this option.

  You cannot barge into calls or chats.

  You enable this capability by adding a [Set recording and analytics behavior](set-recording-behavior.md) block to your flow.

How agents manage the conferencing experience is very different between these two options. Enhanced monitoring provides more functionality for the agents. See [Comparison of enhanced contact monitoring (multi-party) and three-party functionality in Connect Customer](three-party-multi-party-comparison.md).

**Important**  
New events are added to the agent event stream when you choose **Enhanced contact monitoring capabilities**.   
If you choose to start with the default three-party capability enabled by the [Set recording and analytics behavior](set-recording-behavior.md) block, and then later switch to **Enhanced contact monitoring capabilities**, know that new events will be added to the agent event stream. This will cause problems if you have customized your contact center based on the previous agent event stream.

**Topics**
+ [When, what, and where for contact recordings in Connect Customer](about-recording-behavior.md)
+ [How to set up S3 Object Lock for immutable call recordings](s3-object-lock-call-recordings.md)
+ [Comparison of enhanced contact monitoring (multi-party) and three-party functionality in Connect Customer](three-party-multi-party-comparison.md)
+ [Enable enhanced multi-party contact monitoring in Connect Customer](monitor-conversations.md)
+ [Enable three-party call monitoring in Connect Customer](enable-three-party-monitoring.md)
+ [Enable contact recording](set-up-recordings.md)
+ [Assign permissions to monitor live conversations in the Connect Customer Contact Control Panel (CCP)](monitor-conversations-permissions.md)
+ [Listen to live conversations or read live chats in Connect Customer](monitor-conversations-howto.md)
+ [Barge into live voice and chat conversations between contact center agents and customers](monitor-barge.md)
+ [Review recorded conversations between agents and customers using Connect Customer](review-recorded-conversations.md)
+ [Troubleshoot agent conversation monitoring ability in Connect Customer](ts-monitoring-conversations.md)