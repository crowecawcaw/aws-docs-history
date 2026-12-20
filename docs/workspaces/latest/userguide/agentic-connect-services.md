

# Connect to services

**Note**  
This feature is in public preview. Features and behavior are subject to change.

The agent can work with services such as GitHub and Asana for you. Your administrator chooses which services the agent can connect to. The first time the agent uses a service, you sign in with your own account. The agent can do only what your account can do in that service.

**Topics**
+ [See which services are available](#agentic-connect-services-available)
+ [Sign in to a service](#agentic-connect-services-signin)
+ [After you sign in](#agentic-connect-services-after)
+ [When you need to sign in again](#agentic-connect-services-again)
+ [Troubleshoot sign-in](#agentic-connect-services-troubleshoot)

## See which services are available
<a name="agentic-connect-services-available"></a>

Choose your name at the bottom of the navigation rail, choose **Settings**, and then choose **Connectors**. For each service, you can see the tools that the agent can use. When the agent needs you to sign in, it asks you in the chat or terminal.

## Sign in to a service
<a name="agentic-connect-services-signin"></a>

You don't need to sign in ahead of time. Ask the agent for something that uses the service, for example, "List the open pull requests in my repository." The first time, the agent asks you to sign in.

**To sign in from the chat**

1. When the chat shows **Sign-in needed**, choose **Show desktop**. The sign-in page is already open in the browser on your WorkSpace desktop.

1. Sign in to the service with your own account, and then allow access.

1. When the page says that authorization is complete, close the browser tab and return to the chat. The agent continues with your request.

If you closed the sign-in page, choose **Open again**. If the page didn't open, choose **Open on desktop**. To skip signing in, choose **Cancel**.

**To sign in from the terminal**

1. When the agent needs you to sign in, it asks to open the sign-in page. Accept the prompt.

1. The sign-in page opens in the browser on your WorkSpace desktop, and the **Desktop** view comes to the front. Sign in to the service with your own account, and then allow access.

1. When the page says that authorization is complete, close the browser tab and return to the **Terminal** view. The agent continues with your request.

**Important**  
The sign-in page opens in the default browser on your WorkSpace. Sign in there, not on your local computer. If you copy a sign-in link to another computer, the link doesn't work.
A sign-in link works once and expires after 10 minutes. If it expires, ask the agent again to get a new link.
If you have more than one account for the service, check which account you're signed in to in the default browser on your WorkSpace before you allow access. The service might use that account without asking.

## After you sign in
<a name="agentic-connect-services-after"></a>

Keep the following in mind:
+ Your sign-in applies to one service on this WorkSpace. If you use more than one WorkSpace, you sign in on each.
+ Your WorkSpace doesn't store your sign-in. Instead, agent-ready WorkSpaces store it for you and use it only for the agent's requests to that service.
+ The agent might ask for approval. Before the agent uses a service, for example, to create an issue, it might ask you to approve the action. Your administrator's settings decide which actions need approval. For more information, see [Approve agent actions](agentic-approvals.md).
+ The agent can make mistakes. Review changes that the agent makes in the service, such as comments and pull requests.

## When you need to sign in again
<a name="agentic-connect-services-again"></a>

You usually sign in to a service only once on each WorkSpace. The agent asks you to sign in again when:
+ You start using a new WorkSpace.
+ Your sign-in expires and can't be renewed.

## Troubleshoot sign-in
<a name="agentic-connect-services-troubleshoot"></a>

The following table lists common sign-in problems and how to fix them:


| Problem | Recommended action | 
| --- | --- | 
| The sign-in page didn't open. | In the chat, choose **Open on desktop**. | 
| The chat says that the sign-in expired. | Ask the agent again. You get a new sign-in link. | 
| After you allow access, the page says that authorization wasn't found or couldn't be completed. | Close the tab, and then ask the agent again. | 
| You signed in to GitHub, but the agent can't see your organization's repositories. | Your GitHub organization might need to approve the app. Ask an owner of the organization. If your organization uses single sign-on, sign in to it in the default browser on your WorkSpace, and then try again. | 

For more help, see [Troubleshoot agent-ready WorkSpaces](https://docs.aws.amazon.com/workspaces/latest/adminguide/agentic-troubleshooting.html) in the agent-ready WorkSpaces Administration Guide, or contact your administrator.