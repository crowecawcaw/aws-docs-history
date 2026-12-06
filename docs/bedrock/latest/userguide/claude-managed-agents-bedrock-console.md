

# Use the Amazon Bedrock console

You can use the Amazon Bedrock console to create and manage Claude Managed Agents for Amazon Bedrock resources without writing code. Claude Managed Agents is in public preview.

In the console, you can do the following:
+ Create an agent and its first session in one flow with guided setup.
+ Create, edit, and archive agents, and view each agent's versions.
+ Create sessions that run on an Amazon Bedrock AgentCore Runtime in your account or on compute that you manage, then view, edit, archive, or delete them.
+ Create memory stores, and view, add, edit, redact, and delete the memories in them.

The console calls the same Claude Managed Agents API that you call from code. Resources that you create in the console appear in the API, and resources that you create with the API appear in the console.

**Where it is in the console**

Claude Managed Agents is on the left navigation pane of the Amazon Bedrock console, under **Agent solutions**. Choose **Claude Managed Agents**. Its pages belong to the project that is selected in the console. Each project has its own agents, sessions, and memory stores.

**Prerequisites**

Before you use Claude Managed Agents in the console, make sure of the following:
+ Your account has the IAM setup that's described in [Set up permissions and prerequisites](claude-managed-agents-bedrock-account-setup.md). This setup includes the permissions that you need to call Claude Managed Agents, and the session role that your agents' sessions run as. The console calls this role the execution role.
+ Your IAM identity can pass the session role to Amazon Bedrock (`iam:PassRole`). To let the console create a default session role for you, your identity also needs permission to create IAM roles and to tag them (`iam:TagRole`).
+ To run sessions on AgentCore Runtime, your identity can list and create AgentCore Runtimes. To connect tools through AgentCore Gateway, your identity can list and read gateways.
+ You use the Amazon Bedrock console with the Amazon Bedrock runtime endpoint (the console URL path `/bedrock-runtime/`), in an AWS Region where Claude Managed Agents is available. Claude Managed Agents doesn't appear in the navigation pane with other endpoint modes.

**Topics**
+ [Open Claude Managed Agents](#claude-managed-agents-bedrock-console-open)
+ [Create an agent and a session with guided setup](#claude-managed-agents-bedrock-console-guided-setup)
+ [Work with agents](claude-managed-agents-bedrock-console-agents.md)
+ [Work with sessions in the console](claude-managed-agents-bedrock-console-sessions.md)
+ [Work with memory stores](claude-managed-agents-bedrock-console-memory-stores.md)

## Open Claude Managed Agents
<a name="claude-managed-agents-bedrock-console-open"></a>

**To open Claude Managed Agents**

1. Sign in to the AWS Management Console and open the Amazon Bedrock console.

1. Choose the Region and the project that you want to work in.

1. In the left navigation pane, under **Agent solutions**, choose **Claude Managed Agents**.

The **Claude Managed Agents** page opens. It has the following parts:


| Part | What it shows | 
| --- | --- | 
| **How it works** | A short overview of the steps: **Create an agent**, **Run sessions**, and **Assess performance using observability**. You can collapse this section. | 
| **Agents** tab | The project's active agents. To see archived agents too, clear the **Status = Active** filter. | 
| **Sessions** tab | The project's sessions. | 
| **Memory stores** tab | The project's active memory stores. To see archived memory stores too, clear the **Status = Active** filter. | 
| **Create agent and session** | Opens guided setup, which creates an agent and, optionally, its first session. | 

Each tab has a filter box and an **Actions** menu that acts on the selected row. To open an agent, a session, or a memory store, choose its name.

## Create an agent and a session with guided setup
<a name="claude-managed-agents-bedrock-console-guided-setup"></a>

Guided setup is a wizard that creates an agent and its first session. The session step is optional, so you can also use guided setup to create only an agent.

The wizard has three steps:

1. **Configure agent** – The same fields as the **Create agent** page, including the agent's session role.

1. **Configure session** (optional) – The same fields as the **Create session** page, except **Agent**. The session uses the agent from step 1.

1. **Review and create** – A summary of both steps.

**To create an agent and a session with guided setup**

1. Open Claude Managed Agents, and then choose **Create agent and session**.

1. On **Configure agent**, enter the agent's settings. For a description of each section, see [Create an agent](claude-managed-agents-bedrock-console-agents.md#claude-managed-agents-bedrock-console-create-an-agent).

   (Optional) Under **Starter templates**, choose a template to fill in the name, description, system prompt, and model.

   Under **Agent details**, enter an **Agent name** and choose a **Model**.

   Under **Permission**, choose the session role. Choose **Create default role** to have the console create one, or **Use another role** to choose an existing role.

1. Choose **Next**.

1. On **Configure session**, do one of the following:

   To create a session, enter the session's settings. For a description of each section, see [Create a session](claude-managed-agents-bedrock-console-sessions.md#claude-managed-agents-bedrock-console-create-a-session). Under **Environment**, choose where the session runs.

   To create only the agent, leave the step's fields as they are. You can create sessions from the agent later.

1. Choose **Next**.

1. On **Review and create**, check the settings. To change a step, choose **Edit** next to **Step 1: Agent** or **Step 2: Session**.

1. Choose **Create agent and session**. If you skipped the session, the button is **Create agent**.

The console creates the agent first, and then the session. When it finishes, it opens the new session's page, or the agent's page if you created only an agent.

If the agent is created but the session isn't, the review step shows an error that explains why. The agent's settings become read-only in the wizard. You can then do one of the following:
+ Fix the session settings, and then choose **Create session**. The console creates only the session.
+ Choose **Open agent** to open the agent that was created.
+ Choose **Archive agent** to archive the agent that was created.

To leave the wizard without creating anything, choose **Cancel**.