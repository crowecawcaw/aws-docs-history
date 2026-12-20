

# Handle a chat

When your status is **Available**, Connect Customer delivers chats to you based on your [routing profile](routing-profiles.md). You can receive up to 10 chats at once, depending on your routing profile.

You can't start a chat from the Contact Control Panel (CCP) or agent workspace. If your administrator turned on auto-accept for chat, chats connect automatically.

------
#### [ CCP ]

**To accept a chat**

1. If you're on another tab, such as the phone tab, choose the chat tab. A red alert icon on the chat tab marks a new chat.  
![The phone tab of the CCP, with a red alert icon on the chat tab for a new chat.](https://docs.aws.amazon.com/connect/latest/adminguide/images/incoming-chat-banner-ccp.png)

1. Choose **Accept chat**. You have 20 seconds to accept or reject the chat.  
![An incoming chat in the CCP, with the Accept chat and Reject chat buttons.](https://docs.aws.amazon.com/connect/latest/adminguide/images/incoming-chat-ccp.png)

1. Review the transcript. It shows what the customer typed before you joined, and what a bot or another agent entered. In the following image, Nikki Wolf is the customer, BOT is the Amazon Lex bot, and Mary is the agent.  
![A connected chat in the CCP, with the bot conversation before the agent joined.](https://docs.aws.amazon.com/connect/latest/adminguide/images/chat-bot-handoff-ccp.png)

If you turned on notifications in your browser, a notification also appears when a chat arrives.

![A browser notification for an incoming chat.](https://docs.aws.amazon.com/connect/latest/adminguide/images/chat-notify.png)


If you don't accept a chat in 20 seconds, its tab reads **Missed chat**.

![A connected chat tab next to a Missed chat tab in the CCP.](https://docs.aws.amazon.com/connect/latest/adminguide/images/missed-chat-tab-ccp.png)


------
#### [ Agent workspace: legacy layout ]

**To accept a chat**

1. When a chat arrives, choose **Accept chat**. You have 20 seconds to accept or reject the chat. If you turned on notifications in your browser, a browser notification also appears.

1. Review the transcript. It shows what the customer typed before you joined, and what a bot or another agent entered. In the following image, Nikki Wolf is the customer, BOT is the Amazon Lex bot, and Mary is the agent.  
![A connected chat in the legacy layout of the agent workspace, with the bot conversation before the agent joined.](https://docs.aws.amazon.com/connect/latest/adminguide/images/chat-bot-handoff-agent-workspace-original.png)

If you don't accept a chat in 20 seconds, it shows as **Missed chat**.

![A missed chat in the legacy layout of the agent workspace, below a connected chat in the contact list.](https://docs.aws.amazon.com/connect/latest/adminguide/images/missed-chat-tab-agent-workspace-original.png)


------
#### [ Agent workspace: Classic layout ]

**To accept a chat**

1. When a chat arrives, choose **Accept chat**. You have 20 seconds to accept or reject the chat. A notification with the same buttons also appears at the top of the page. If you turned on notifications in your browser, a browser notification also appears.  
![An incoming chat in the Classic layout of the agent workspace, with the Accept chat and Reject chat buttons.](https://docs.aws.amazon.com/connect/latest/adminguide/images/incoming-chat-agent-workspace-classic.png)

1. Review the transcript. It shows what the customer typed before you joined, and what a bot or another agent entered. In the following image, Nikki Wolf is the customer, BOT is the Amazon Lex bot, and Mary is the agent.  
![A connected chat in the Classic layout of the agent workspace, with the bot conversation before the agent joined.](https://docs.aws.amazon.com/connect/latest/adminguide/images/chat-bot-handoff-agent-workspace-classic.png)

If you don't accept a chat in 20 seconds, it shows as **Missed chat**.

![A missed chat in the Classic layout of the agent workspace, below a connected chat in the contact list.](https://docs.aws.amazon.com/connect/latest/adminguide/images/missed-chat-tab-agent-workspace-classic.png)


------
#### [ Agent workspace: Modern layout ]

**To accept a chat**

1. When a chat arrives, choose **Accept chat**. You have 20 seconds to accept or reject the chat. A notification with the same buttons also appears at the top of the page. If you turned on notifications in your browser, a browser notification also appears.  
![An incoming chat in the Modern layout of the agent workspace, with the Accept chat and Reject chat buttons.](https://docs.aws.amazon.com/connect/latest/adminguide/images/incoming-chat-agent-workspace-modern.png)

1. Review the transcript. It shows what the customer typed before you joined, and what a bot or another agent entered. In the following image, Nikki Wolf is the customer, BOT is the Amazon Lex bot, and Mary is the agent.  
![A connected chat in the Modern layout of the agent workspace, with the bot conversation before the agent joined.](https://docs.aws.amazon.com/connect/latest/adminguide/images/chat-bot-handoff-agent-workspace-modern.png)

If you don't accept a chat in 20 seconds, it shows as **Missed chat**.

![A missed chat in the Modern layout of the agent workspace, below a connected chat in the contact list.](https://docs.aws.amazon.com/connect/latest/adminguide/images/missed-chat-tab-agent-workspace-modern.png)


------

## Chat timers
<a name="timer-in-chat-windows"></a>

Two timers appear next to the customer's name on a connected chat:

1. How long the contact has been connected to your contact center. This includes time with a bot.

1. How long since the last message between you and the customer. A message from the other side resets the timer. A second message in a row from the same side doesn't.

------
#### [ CCP ]

![The two chat timers on a connected chat in the CCP, marked 1 and 2.](https://docs.aws.amazon.com/connect/latest/adminguide/images/chat-timers-ccp.png)


------
#### [ Agent workspace: legacy layout ]

![The two chat timers on a connected chat in the legacy layout of the agent workspace, marked 1 and 2.](https://docs.aws.amazon.com/connect/latest/adminguide/images/chat-timers-agent-workspace-original.png)


------
#### [ Agent workspace: Classic layout ]

![The two chat timers on a connected chat in the Classic layout of the agent workspace, marked 1 and 2.](https://docs.aws.amazon.com/connect/latest/adminguide/images/chat-timers-agent-workspace-classic.png)


------
#### [ Agent workspace: Modern layout ]

![The two chat timers on a connected chat in the Modern layout of the agent workspace, marked 1 and 2.](https://docs.aws.amazon.com/connect/latest/adminguide/images/chat-timers-agent-workspace-modern.png)


------

If you have more than one chat, an hourglass icon marks each chat in after contact work (ACW). Its timer shows how long the chat has been in ACW.

------
#### [ CCP ]

![A chat in after contact work in the CCP, marked by the hourglass icon.](https://docs.aws.amazon.com/connect/latest/adminguide/images/chat-three-contacts-acw-ccp.png)


------
#### [ Agent workspace: legacy layout ]

![A chat in after contact work in the legacy layout of the agent workspace, marked by the hourglass icon.](https://docs.aws.amazon.com/connect/latest/adminguide/images/chat-three-contacts-acw-agent-workspace-original.png)


------
#### [ Agent workspace: Classic layout ]

![A chat in after contact work in the Classic layout of the agent workspace, marked by the hourglass icon.](https://docs.aws.amazon.com/connect/latest/adminguide/images/chat-three-contacts-acw-agent-workspace-classic.png)


------
#### [ Agent workspace: Modern layout ]

![A chat in after contact work in the Modern layout of the agent workspace, marked by the hourglass icon.](https://docs.aws.amazon.com/connect/latest/adminguide/images/chat-three-contacts-acw-agent-workspace-modern.png)


------

## Missed chats
<a name="missed-chats"></a>

If you leave your status set to **Available** while on break, Connect Customer tries to route each chat to you for 20 seconds. Your administrator can't change this limit.

After 20 seconds, the contact counts as [Agent non-response](metrics-definitions.md#agent-non-response) in the real-time metrics report and the historical metrics report.

Each missed contact occupies a slot. When all your slots are occupied, Connect Customer doesn't route more contacts to you. A missed contact blocks all channels until you close it.

------
#### [ CCP ]

**To close a missed chat**

1. Choose the chat tab, and then choose the missed chat. The message "Cannot accept more contacts until this chat is closed." appears.

1. Choose **Close contact**.  
![A missed chat in the CCP, with the Close contact button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/missed-chat-agent-name-ccp.png)

------
#### [ Agent workspace: legacy layout ]

**To close a missed chat**

1. In the contact list, choose the missed chat. The message "Cannot accept more contacts until this chat is closed." appears.

1. Choose **Close contact**.  
![A missed chat in the legacy layout of the agent workspace, with the Close contact button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/missed-chat-agent-workspace-original.png)

------
#### [ Agent workspace: Classic layout ]

**To close a missed chat**

1. In the contact list, choose the missed chat. The message "Cannot accept more contacts until this chat is closed." appears.

1. Choose **Close contact**.  
![A missed chat in the Classic layout of the agent workspace, with the Close contact button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/missed-chat-agent-workspace-classic.png)

------
#### [ Agent workspace: Modern layout ]

**To close a missed chat**

1. In the contact list, choose the missed chat. The message "Cannot accept more contacts until this chat is closed." appears.

1. Choose **Close contact**.  
![A missed chat in the Modern layout of the agent workspace, with the Close contact button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/missed-chat-agent-workspace-modern.png)

------

## Format chat messages
<a name="format-chats"></a>

You can format chat messages:
+ Bold
+ Italic
+ Bulleted list
+ Numbered list
+ Links
+ Emoji
+ Attachments

------
#### [ CCP ]

**To format a message**

1. Highlight the text you want to format.

1. Choose a formatting option on the toolbar above the message box. The message box shows how the message looks before you send it.  
![The formatting toolbar above the message box in the CCP.](https://docs.aws.amazon.com/connect/latest/adminguide/images/chat-rich-text-toolbar-ccp.png)

------
#### [ Agent workspace: legacy layout ]

**To format a message**

1. Highlight the text you want to format.

1. Choose a formatting option on the toolbar above the message box. The message box shows how the message looks before you send it.  
![The formatting toolbar above the message box in the legacy layout of the agent workspace.](https://docs.aws.amazon.com/connect/latest/adminguide/images/chat-rich-text-toolbar-agent-workspace-original.png)

------
#### [ Agent workspace: Classic layout ]

**To format a message**

1. Highlight the text you want to format.

1. Choose a formatting option on the toolbar above the message box. The message box shows how the message looks before you send it.  
![The formatting toolbar above the message box in the Classic layout of the agent workspace.](https://docs.aws.amazon.com/connect/latest/adminguide/images/chat-rich-text-toolbar-agent-workspace-classic.png)

------
#### [ Agent workspace: Modern layout ]

**To format a message**

1. Highlight the text you want to format.

1. Choose a formatting option on the toolbar above the message box. The message box shows how the message looks before you send it.  
![The formatting toolbar above the message box in the Modern layout of the agent workspace.](https://docs.aws.amazon.com/connect/latest/adminguide/images/chat-rich-text-toolbar-agent-workspace-modern.png)

------

Your administrator sets up attachments and message formatting. For more information, see [Enable attachments in your CCP so customers and agents can share and upload files](enable-attachments.md) and [Enable text formatting in Connect Customer for your customer's chat experience](enable-text-formatting-chat.md).