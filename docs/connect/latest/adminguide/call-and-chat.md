

# Make a call while on a chat

While you're on a chat, you can make an outbound call with the number pad or a [phone number quick connect](quick-connects.md#external-quick-connect-type).

Limitations:
+ You can't use agent quick connects while you're on a chat.
+ You can receive calls while on a chat only if your routing profile allows [cross-channel concurrency](routing-profiles.md).

------
#### [ CCP ]

**To make an external call while you're on a chat**

1. Choose the phone tab.  
![A connected chat in the CCP, with the phone tab marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-start-ccp.png)

1. Choose **Number pad**.  
![The Quick connects panel on the phone tab of the CCP, with the Number pad button marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-number-pad-ccp.png)

1. Enter the phone number.  
![The number pad in the CCP, with a phone number entered and the Call button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-dial-ccp.png)

1. Choose **Call**. The call connects, and the chat stays open.  
![A connected outbound call in the CCP while a chat stays open on the chat tab.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-connected-ccp.png)

1. To return to the chat, choose the chat tab.

1. To end the call, choose the phone tab, and then choose **End call**.

1. Choose **Close contact**. You're still connected to the chat.

------
#### [ Agent workspace: legacy layout ]

**To make an external call while you're on a chat**

1. Choose the **More** icon (three dots) next to your status.  
![A connected chat in the legacy layout of the agent workspace, with an arrow at the More icon next to the status.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-start-agent-workspace-original-1.png)

1. Choose **Make a call**. The number pad opens.  
![The More menu in the legacy layout of the agent workspace, with Make a call at the top.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-start-agent-workspace-original-2.png)

1. In **Phone number**, enter the number.  
![The empty number pad in the legacy layout of the agent workspace, with an arrow at the Phone number box.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-number-pad-agent-workspace-original.png)

1. Choose **Call**. The call connects, and the chat stays in the contact list.  
![The number pad in the legacy layout of the agent workspace, with a phone number entered and an arrow at the Call button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-dial-agent-workspace-original.png)  
![A connected outbound call above an open chat in the contact list of the legacy layout of the agent workspace.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-connected-agent-workspace-original.png)

1. To return to the chat, choose the chat in the contact list.

1. To end the call, choose the call in the contact list, and then choose **End call**.

1. Choose **Close contact**. You're still connected to the chat.

------
#### [ Agent workspace: Classic layout ]

**To make an external call while you're on a chat**

1. In the contact list, choose **New contact**.  
![A connected chat in the Classic layout of the agent workspace, with an arrow at New contact.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-start-agent-workspace-classic-1.png)

1. Choose **New call**. The **Quick connects** panel opens.  
![The New contact menu in the Classic layout of the agent workspace, with New call at the top.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-start-agent-workspace-classic-2.png)

1. In **Quick connect or phone number**, enter the number.  
![The Quick connects panel in the Classic layout of the agent workspace, with an arrow at the Quick connect or phone number box.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-number-pad-agent-workspace-classic.png)

1. Choose **Call**. The call connects, and the chat stays in the contact list.  
![The Quick connects panel in the Classic layout of the agent workspace, with a phone number entered and an arrow at the Call button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-dial-agent-workspace-classic.png)  
![A connected outbound call below an open chat in the contact list of the Classic layout of the agent workspace.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-connected-agent-workspace-classic.png)

1. To return to the chat, choose the chat in the contact list.

1. To end the call, choose the call in the contact list, and then choose **End call**.

1. Choose **Close contact**. You're still connected to the chat.

------
#### [ Agent workspace: Modern layout ]

**To make an external call while you're on a chat**

1. In the contact controls, choose the **More** icon (three dots).  
![A connected chat in the Modern layout of the agent workspace, with an arrow at the More icon in the contact controls.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-start-agent-workspace-modern-1.png)

1. Choose **New call**. The **New call** dialog opens.  
![The More menu in the Modern layout of the agent workspace, with New call at the top.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-start-agent-workspace-modern-2.png)

1. In **Quick connect or phone number**, enter the number.  
![The New call dialog in the Modern layout of the agent workspace, with an arrow at the Quick connect or phone number box.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-number-pad-agent-workspace-modern.png)

1. Choose **Call**. The call connects, and the chat stays in the contact list.  
![The New call dialog in the Modern layout of the agent workspace, with a phone number entered and an arrow at the Call button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-dial-agent-workspace-modern.png)  
![A connected outbound call in the Modern layout of the agent workspace, with the chat still in the contact list.](https://docs.aws.amazon.com/connect/latest/adminguide/images/call-during-chat-connected-agent-workspace-modern.png)

1. To return to the chat, choose the chat in the contact list.

1. To end the call, choose **End call**.

1. Choose **Close contact**. You're still connected to the chat.

------

## Can't make outbound call to another agent
<a name="call-and-chat-troubleshooting1"></a>

If you're on a chat and can't call another agent, that agent's routing profile might not allow calls during a chat or task. The agent needs a routing profile that allows [cross-channel concurrency](routing-profiles.md).

## Can't see phone number quick connects
<a name="call-and-chat-troubleshooting2"></a>

If you can't see [phone number quick connects](quick-connects.md#external-quick-connect-type), ask your administrator to add them to your queue. For more information, see [Step 2: Enable agents to see quick connects](quick-connects.md#step2-enable-agents-to-see-quick-connects).

## Enable agent quick connects for calls during a chat
<a name="call-and-chat-enable-agent-quick-connects"></a>

To consult another agent by phone while you're on a chat, your administrator sets up a direct dial number (DID) that routes to that agent. This configuration incurs additional costs.