

# Managing your conversations in AWS Quick

AWS Quick saves your conversations, so you can come back to one, change direction partway through, and keep long work going while you do something else. When you don't want a conversation saved or remembered, use incognito instead.

## Finding and organizing conversations
<a name="conversation-mgmt"></a>

Your conversations are listed under **Recents** in the navigation pane, newest first, and Quick names each one for you. You can search them to find an older conversation.

**To find a conversation**

1. In **Recents**, choose **Search chats**.

1. Enter a word.

Quick matches conversation titles and, under **Content matches**, the text inside conversations, including archived ones.

To keep an important conversation in view, on its **More** menu, choose **Pin conversation**. Pinned conversations stay at the top of **Recents**. The same menu has **Rename** and **Archive**.

You can group conversations by project or topic in folders.

**To group conversations in a folder**

1. In **Recents**, choose **New folder**.

1. Drag conversations into the folder, or use **Move to** in a conversation's **More** menu.

To have Quick sort your conversations into folders by topic, choose **Auto-clean up** on the **Recents menu**.

When you're done with a conversation, choose **Archive**. Archived conversations move to the **Archived** list at the end of **Recents**, where you can open them or choose **Unarchive**.

Quick keeps conversations for a set time. It keeps pinned conversations and conversations in folders longer than the rest. For the retention periods, see [Usage limits](usage-limits.md). Your conversations also stay in sync across your devices, so you can continue one on your phone or in the desktop app. For more information about syncing conversations, see [AWS Quick on mobile](amazon-quick-mobile.md).

You can't share a conversation with other people, but you can export it and send the file to anyone who needs what it produced.

## Revising a conversation
<a name="revising-a-conversation"></a>

When a response misses the point, change the question instead of starting over.

**To edit a message and rerun it**

1. On one of your messages, choose **Edit message**.

1. Change the text.

1. Choose **Rerun**.

Quick answers the edited message and keeps the earlier version. To compare the answers, use **Previous branch** and **Next branch**. A count such as 2/2 shows which version you're looking at.

To follow up on one response without adding to the main conversation, reply in a thread. The response shows how many replies it has.

**To reply in a thread**

1. On the response, choose **Reply in thread**. The thread opens in the **Thread** panel.

1. Enter your reply.

1. (Optional) To post the reply in the main conversation as well, select **Also send to chat**.

1. Send the reply.

Quick can also route related discussions into threads.

## Keeping a long conversation going
<a name="afk-recap"></a>

A conversation can hold a limited amount of context. The context meter next to the message box shows how much of it the conversation uses. Choose the meter to see how much room is left before Quick summarizes the conversation on its own. You can also summarize it yourself.

**To summarize a conversation now**

1. Choose the context meter.

1. Choose **Summarize now**.

Entering `/compact` does the same. Quick condenses the earlier messages, marks the place with **Context summarized**, and the conversation continues. To start a new conversation with empty context, enter `/clear`.

When you come back to a conversation after some time away, Quick shows a **Recap** card with a short summary of where it stands. To get a recap at any time, enter `/recap`. **Dismiss recap** closes the card. A recap covers only the current conversation. To catch up on what happened across your connected services, see [Stay on top of your work with your proactive feed](working-with-feed.md).

## Sending work to the background
<a name="background-work"></a>

You can do other work during a long request. While Quick is responding, choose **Send to background**, or press Command\+B (Ctrl\+B on Windows). The conversation shows **Task sent to background**, and you can enter your next request, in this conversation or another one. Quick adds the result to the conversation as a **Background task**. If you're in another conversation when the task finishes, the conversation's entry in **Recents** shows an unread count. To follow background work across all your conversations, see [Monitor and manage agents and flows with Mission Control](mission-control.md).

If you think of something else while Quick is working, send it anyway. Quick holds the message and sends it as soon as it can. To interrupt Quick and send the message right away, choose **Stop and send now**. To take the message back, choose **Delete pending message**.

## Following a plan
<a name="plan-mode"></a>

For a request with several steps, Quick makes a plan before it starts. It does this on its own for long, multistep work, or when you ask for a plan. There's no setting to turn on. Quick summarizes the plan in the conversation and waits for you to approve it or ask for changes. Plans help with tasks such as creating a document that spans multiple files, running a staged data analysis, or managing a research project.

While the plan runs, a plan card in the conversation shows its status. You can open the plan to follow along in more detail.

**To follow a plan**

1. In the conversation, choose the plan card to see the steps.

1. On the card, choose the option that opens the plan, such as **View research progress** on a research plan.

The plan opens in **Session tabs**, with a progress bar and the status of each step, such as **Complete** or **Needs your approval**.

## Giving Quick a goal
<a name="giving-a-goal"></a>

A goal tells Quick what finished work looks like, and Quick keeps working until it gets there. Enter `/goal`, followed by the goal, for example `/goal Draft the launch email, and check that it gives the date, the price, and the sign-up link`. Before Quick hands the result back, it checks its work against the goal. A marker in the conversation shows the progress: **Goal underway**, **Verifying goal**, and then **Goal achieved**, **Goal not achieved**, or **Goal stopped**.

## Exporting a conversation
<a name="export-conversation"></a>

To keep a record of a conversation or share it outside Quick, export it as a Markdown file or a PDF. You can also enter `/export md` or `/export pdf`.

**To export a conversation as Markdown**

1. In the conversation header, choose **Export conversation**.

1. Choose **Markdown**.

1. Choose **No, just conversation**, or choose **Yes, include tools** to add the tools Quick used.

**To print a conversation or save it as a PDF**

1. In the conversation header, choose **Export conversation**.

1. Choose **PDF (Print)**. The desktop app names this option **PDF**.

## Chatting privately with incognito
<a name="incognito-mode"></a>

Use incognito for a conversation that Quick doesn't save or learn from. Before you send the first message, choose **Turn on incognito** at the top right of the chat home. The heading changes to **You are chatting privately**, and the message box shows **Incognito**.

In an incognito conversation, Quick doesn't read or update your memories or your knowledge graph, and it doesn't search your past conversations or personalize responses from them. It still follows the conversation from turn to turn. It can also search files that are already indexed, such as a local folder that you added in the desktop app. The conversation doesn't appear in **Recents**. When you leave it, Quick deletes it and keeps nothing from it.

After a conversation has messages, you can't turn incognito on or off. To change it, start a new conversation.

**Note**  
If your administrator set up chat log delivery, Quick still delivers incognito conversations to the chat logs. For more information about chat log delivery, see [Monitoring with CloudWatch Logs in AWS Quick](monitoring-with-cloudwatch-logs.md).

## Using slash commands
<a name="slash-commands"></a>

Slash commands run an action from the message box, in the web app and the desktop app.

**To run a slash command**

1. At the start of a message, enter a forward slash (**/**). The **Slash commands** list opens.

1. In the **Slash commands** list, choose a command, or enter more of its name to filter the list.

The following table lists the commands and the section that covers each one.


| Command | What it does | More information | 
| --- | --- | --- | 
| /clear | Starts a new conversation with empty context. The current conversation stays in Recents. | [Keeping a long conversation going](#afk-recap) | 
| /compact | Summarizes the conversation to free up context. | [Keeping a long conversation going](#afk-recap) | 
| /connectors | Lists your connectors. | [Work with integrations in AWS Quick](working-with-integrations.md) | 
| /copy | Copies the last response to the clipboard. | [Copying and reacting to a response](checking-and-reusing-responses.md#copy-responses) | 
| /customize | Opens the Customize page. | [Customize with agents, skills, flows, and connectors](customize.md) | 
| /export md or /export pdf | Exports the conversation as Markdown or PDF. | [Exporting a conversation](#export-conversation) | 
| /goal {{goal}} | Works toward the goal until it's verified done. | [Giving Quick a goal](#giving-a-goal) | 
| /help | Lists the available commands. | None | 
| /mcps | Lists your Model Context Protocol (MCP) servers. | [Model Context Protocol (MCP) integration](mcp-integration.md) | 
| /mode | Opens the menu where you choose the response mode (Fast, Balanced, or Smart) and Thinking. | [Choosing a response mode](chat-in-aws-quick.md#response-preferences) | 
| /my-context | Opens the My context page. | [My context](settings.md#settings-my-context) | 
| /recap | Shows a one-line recap of the conversation. | [Keeping a long conversation going](#afk-recap) | 
| /rename {{title}} | Renames the current conversation. | [Finding and organizing conversations](#conversation-mgmt) | 
| /skills | Lists the available skills. | [Teach agents with skills](working-with-skills.md) | 