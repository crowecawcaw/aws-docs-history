

# Getting started with your agent-ready WorkSpace

**Note**  
This feature is in public preview. Features and behavior are subject to change.

Your agent-ready WorkSpace is a Windows desktop on AWS that comes with an AI agent. You can ask the agent to write and review code, analyze data, and draft documents. Your administrator has already set up the agent. This includes the AI models it can use, the services it can connect to, the folders it can use, and the actions it can take. You don't need to install or configure anything.

After your administrator creates your WorkSpace, you receive an invitation email. Complete the following tasks to start working with the agent.

**Topics**
+ [Complete your user profile (if required)](#agentic-get-started-complete-profile)
+ [Connect to your WorkSpace](#agentic-get-started-connect)
+ [Sign in to Claude Code yourself](#agentic-get-started-claude-signin)
+ [Take the product tour](#agentic-get-started-tour)
+ [Ask the agent your first question](#agentic-get-started-first-question)
+ [Related topics](#agentic-get-started-next-steps)
+ [Work with the agent](agentic-work-with-agent.md)
+ [Connect to services](agentic-connect-services.md)
+ [Approve agent actions](agentic-approvals.md)
+ [What the agent can and can't access](agentic-what-agent-can-access.md)
+ [Disconnect and return to your WorkSpace](agentic-disconnecting.md)

## Complete your user profile (if required)
<a name="agentic-get-started-complete-profile"></a>

If your invitation email includes a link to set your password, complete your user profile within seven days; otherwise, the invitation expires. If it expires, ask your administrator for another invitation.

If you already have an account in your organization's existing directory, skip this step and sign in with that user name and password.

**To complete your user profile**

1. Open the link in the invitation email.

1. Enter a password.

1. Choose **Update User**.

For more information about password requirements, see [Complete your user profile](workspaces-user-getting-started.md#complete-registration).

## Connect to your WorkSpace
<a name="agentic-get-started-connect"></a>

The agent is available only in Web Access, in a web browser. If you connect with the WorkSpaces app for Windows or macOS, you see only the desktop, without the agent.

**To connect to your WorkSpace**

1. In a web browser, open the [Amazon WorkSpaces Clients](https://clients.amazonworkspaces.com/) page on the Amazon Web Services website, and choose **Web Access**.

1. Enter the registration code from your invitation email, and then choose **Register**.

1. Enter your user name and password, and then choose **Sign In**.

For more information about supported browsers, see [WorkSpaces Web Access](amazon-workspaces-web-access.md).

## Sign in to Claude Code yourself
<a name="agentic-get-started-claude-signin"></a>

Your administrator might let you sign in to Claude Code with your own account, for example a Claude account, an Anthropic API key, or Claude Platform on AWS. If so, the chat and terminal views in the web client aren't available. You use Claude Code from a terminal on your WorkSpace desktop instead.

**To sign in to Claude Code**

1. On your WorkSpace desktop, open Windows PowerShell or Windows Terminal.

1. Go to the folder that you want to work in, and then run `claude`.

1. The first time you run Claude Code, it asks you to sign in. Choose the sign-in method that your administrator told you to use, and follow the prompts.

If you're not sure which method to use, ask your administrator.

## Take the product tour
<a name="agentic-get-started-tour"></a>

The first time you open your WorkSpace, **Home** shows **Get to know your WorkSpace**. This short tour is a set of videos that cover chat, terminals, layout, the desktop, and connectors and skills. Choose a topic to watch it. To watch a topic again, choose your name at the bottom of the navigation rail, choose **Settings**, and then choose **Product tour**. 

**Note**  
The tour isn't available on a mobile device.

You can work with the agent in three views: **Chat**, **Terminal**, and **Desktop**.


**Agent views**  

| View | Use | 
| --- | --- | 
| Chat | Ask the agent questions and give it tasks in plain language. | 
| Terminal | Work with the agent at a command line. To use PowerShell or other Windows tools yourself, use the Desktop view. | 
| Desktop | Use the full Windows desktop and your own tools. You can show the chat side by side with the desktop. | 

## Ask the agent your first question
<a name="agentic-get-started-first-question"></a>

**To give the agent a task**

1. Open the **Chat** view.

1. (Optional) Choose a model from the model list below the message box. Your administrator chooses which models are available.

1. Describe what you want in plain language. For example:
   + "Explain what the project in my repos folder does and how it's organized."
   + "Summarize the spreadsheet in my Documents folder."
   + "Draft a one-page summary of these meeting notes."
   + "Write unit tests for the code in my workspace folder."

1. Review the agent's response. Before the agent changes files or runs commands, it might ask for your approval. Choose **Approve & run** to continue, or **Not now** to skip that action.

**Note**  
The agent can make mistakes. Review its work before you rely on it or share it.

**Tip**  
For larger tasks, ask the agent to propose a plan first, so you can review the approach before it starts. Accepting a plan doesn't approve its steps. The agent still asks for approval for each action that needs it.

## Related topics
<a name="agentic-get-started-next-steps"></a>

To learn more about working with your agent-ready WorkSpace, see the following topics:
+ [Work with the agent](agentic-work-with-agent.md)
+ [Connect to services](agentic-connect-services.md)
+ [Approve agent actions](agentic-approvals.md)
+ [What the agent can and can't access](agentic-what-agent-can-access.md)
+ [Disconnect and return to your WorkSpace](agentic-disconnecting.md)