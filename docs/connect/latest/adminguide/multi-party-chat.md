

# Handle multiple participants on an ongoing customer service chat

You can add up to four more participants to a customer chat, for a total of six: you, the customer, and four others. You add participants with quick connects.

## Prerequisites
<a name="prerequisites-multi-party-chats"></a>
+ Your administrator turns on multi-party chats. For more information, see [Update telephony and chat options](update-instance-settings.md#update-telephony-options).
+ Multi-party chats aren't available in the AWS GovCloud (US-West) Region.

## Multi-party chat behavior
<a name="important-things-multi-party-chats"></a>
+ Multi-party chats work for every supported form of chat: chat and SMS, WhatsApp, and Apple Messages for Business.
+ Every agent on the chat sees all participants and can disconnect any of them.
+ If the customer leaves, the chat ends for all participants.
+ If an agent transfers the chat to another agent, all other agents are disconnected.
+ Read and delivered receipts don't work in multi-party chats. They resume when the chat returns to two participants.

## Add participants
<a name="add-participants-multi-party-chat"></a>

------
#### [ CCP ]

**To add a participant**

1. While you're connected to the customer, choose the **Quick connects** icon at the bottom of the chat.

1. Choose the agent you want to add, and then choose **Add to chat**.  
![The Quick connects panel in the CCP, with a list of quick connects and the Add to chat button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-chat-quick-connects-ccp.png)

1. Follow the messages in the transcript to see the other agent join.  
![Messages in the CCP that show a second agent invited to and joining a chat, marked 1 to 3.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-chat-invite-ccp.png)

------
#### [ Agent workspace: legacy layout ]

**To add a participant**

1. While you're connected to the customer, choose the **Quick connects** icon at the bottom of the chat.

1. Choose the agent you want to add, and then choose **Add to chat**.  
![The Quick connects panel in the legacy layout of the agent workspace, with a list of quick connects and the Add to chat button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-chat-quick-connects-agent-workspace-original.png)

1. Follow the messages in the transcript to see the other agent join.  
![Messages in the legacy layout of the agent workspace that show a second agent invited to and joining a chat, marked 1 to 3.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-chat-invite-agent-workspace-original.png)

------
#### [ Agent workspace: Classic layout ]

**To add a participant**

1. While you're connected to the customer, choose the **Quick connects** icon at the bottom of the chat.

1. Choose the agent you want to add, and then choose **Add to chat**.  
![The Quick connects panel in the Classic layout of the agent workspace, with a list of quick connects and the Add to chat button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-chat-quick-connects-agent-workspace-classic.png)

1. Follow the messages in the transcript to see the other agent join.  
![Messages in the Classic layout of the agent workspace that show a second agent invited to and joining a chat, marked 1 to 3.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-chat-invite-agent-workspace-classic.png)

------
#### [ Agent workspace: Modern layout ]

**To add a participant**

1. While you're connected to the customer, choose **Transfer**.

1. Choose the agent you want to add, and then choose **Add participant**.  
![The Transfer dialog in the Modern layout of the agent workspace, with a list of quick connects and the Add participant button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-chat-quick-connects-agent-workspace-modern.png)

1. Follow the messages in the transcript to see the other agent join.  
![Messages in the Modern layout of the agent workspace that show a second agent invited to and joining a chat, marked 1 to 3.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-chat-invite-agent-workspace-modern.png)

------

The numbers in the last image mark these messages:

1. "Transferring now...": A message from the flow. Your administrator can change it.

1. "Another participant has been invited to join the chat": Confirms that you invited a participant.

1. "Chat started with John": The other agent accepted the chat.

## Manage participants
<a name="manage-participants-multi-party-chat"></a>

Every agent on a chat can disconnect any other participant. You can also transfer a multi-party chat to another agent or queue, or leave the chat.

------
#### [ CCP ]

**To disconnect a participant**

1. Choose the participants icon at the bottom of the chat. The **Manage participants** list opens.  
![The Manage participants list in the CCP, seen by the second agent, with the customer and the first agent marked 1 and 2.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-chat-participants-ccp.png)

1. Choose the red X next to the participant.

**To transfer a multi-party chat**

1. Choose the **More** icon (three dots) at the bottom of the chat.  
![The More menu on a multi-party chat in the CCP, with Quick connects at the top.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-chat-more-button-ccp.png)

1. Choose **Quick connects**.

1. Choose an agent or queue, and then choose **Transfer**.

**To leave the chat**
+ Choose **Leave chat**.

------
#### [ Agent workspace: legacy layout ]

**To disconnect a participant**

1. Choose the participants icon at the bottom of the chat. The **Manage participants** list opens.  
![The Manage participants list in the legacy layout of the agent workspace, seen by the second agent, with the customer and the first agent marked 1 and 2.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-chat-participants-agent-workspace-original.png)

1. Choose the red X next to the participant.

**To transfer a multi-party chat**

1. Choose the **More** icon (three dots) at the bottom of the chat.  
![The More menu on a multi-party chat in the legacy layout of the agent workspace, with Quick connects at the top.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-chat-more-button-agent-workspace-original.png)

1. Choose **Quick connects**.

1. Choose an agent or queue, and then choose **Transfer**.

**To leave the chat**
+ Choose **Leave chat**.

------
#### [ Agent workspace: Classic layout ]

**To disconnect a participant**

1. Choose the participants icon at the bottom of the chat. The **Manage participants** list opens.  
![The Manage participants list in the Classic layout of the agent workspace, seen by the second agent, with the customer and the first agent marked 1 and 2.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-chat-participants-agent-workspace-classic.png)

1. Choose the red X next to the participant.

**To transfer a multi-party chat**

1. Choose the **More** icon (three dots) at the bottom of the chat.  
![The More menu on a multi-party chat in the Classic layout of the agent workspace, with Quick connects at the top.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-chat-more-button-agent-workspace-classic.png)

1. Choose **Quick connects**.

1. Choose an agent or queue, and then choose **Transfer**.

**To leave the chat**
+ Choose **Leave chat**.

------
#### [ Agent workspace: Modern layout ]

**To disconnect a participant**

1. Choose the participants icon next to the customer's name.  
![The Participants list in the Modern layout of the agent workspace, seen by the second agent, with the customer and the first agent marked 1 and 2.](https://docs.aws.amazon.com/connect/latest/adminguide/images/multiparty-chat-participants-agent-workspace-modern.png)

1. Choose the red X next to the participant.

**To transfer a multi-party chat**

1. Choose **Transfer**.

1. Choose an agent or queue, and then choose **Transfer**.

**To leave the chat**
+ Choose **End chat**.

------

In the participants image, 1 marks the customer and 2 marks the agent who added the second agent to the chat.