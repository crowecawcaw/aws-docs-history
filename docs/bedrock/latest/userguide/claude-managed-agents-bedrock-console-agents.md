

# Work with agents

An agent is a versioned configuration: a model, a system prompt, tools, subagents, and a session role. Each time you save changes to an agent, Claude Managed Agents for Amazon Bedrock creates a new version. Agents are archived, not deleted.

## Create an agent
<a name="claude-managed-agents-bedrock-console-create-an-agent"></a>

**To create an agent**

1. Open Claude Managed Agents. On the **Agents** tab, choose **Create agent**.

1. Fill in the sections that are described in the following table.

1. Choose **Create agent**.

The console opens the new agent's page. The success message includes **Create session**, which opens the **Create session** page with the new agent selected.


| Section | What you set | 
| --- | --- | 
| **Starter templates** (optional) | Choose a template to fill in the agent's name, description, system prompt, and model. The templates are **Deep researcher**, **Bug hunter**, **Data analyst**, **Structured extractor**, **Code reviewer**, and **Technical writer**. Each template picks the newest model of its tier that is available in the Region. If none is available, the console tells you to choose a model in **Agent details**. You can change any field after you choose a template. | 
| **Agent details** | **Agent name** (required, up to 256 characters). **Model** (required). **System prompt** (optional, up to 100,000 characters). Under **Additional details**, **Description** (optional, up to 2,048 characters). | 
| **Tools** (optional) | The built-in tools and the AgentCore Gateways that the agent can use, and the access control for each. For details, see [Tools and access control](#claude-managed-agents-bedrock-console-tools-and-access-control). | 
| **Multiagent** (optional) | Under **Subagent**, choose up to 19 agents in the project that this agent, the coordinator, can delegate parts of a task to. An agent that has subagents of its own can't be a subagent. To create an agent in a new tab, choose **Create new**. | 
| **Permission** | The agent's session role. For details, see [The agent's session role](#claude-managed-agents-bedrock-console-the-agents-execution-role). | 
| **Tags** (optional) | Up to 50 tags for the agent. For how tags work, see [Resource tags](claude-managed-agents-bedrock-security.md#claude-managed-agents-bedrock-security-resource-tags). | 

**The agent's model**

The **Model** field opens the Amazon Bedrock model selector. It lists the Anthropic models that are available in the Region. Choose the model, and then under **Inference profiles**, choose a cross-Region inference profile, such as a geographic profile (US or EU) or a global profile. You can't choose an on-demand model.

For a new agent, the console picks the newest Claude Opus model that the Region offers. If there's none, it picks the newest Claude model that the project can run. Claude Fable models are unavailable in the selector, which shows the reason, unless your account's data retention mode is `aws_review`. See [Step 6: Allow AWS review if your agents use Claude Fable](claude-managed-agents-bedrock-account-setup.md#claude-managed-agents-bedrock-account-setup-step-6-allow-aws-review-if-your-agents-use-claude-fable).

## Tools and access control
<a name="claude-managed-agents-bedrock-console-tools-and-access-control"></a>

The **Tools** section has two parts:
+ **Claude built-in tools** – Turn on this toggle to give the agent the built-in tools. The **Tools and permissions** table lists them: `bash`, `read`, `write`, `edit`, `glob`, and `grep`, which run commands and work with files in the session's sandbox, and the memory tools `memory_list`, `memory_read`, `memory_search`, `memory_write`, `memory_str_replace`, `memory_append`, and `memory_delete`, which work with the memory stores that are attached to a session.
+ **AgentCore Gateway** – Turn on this toggle to connect the agent to your own tools and APIs through AgentCore Gateway. Under **Gateway**, choose up to 20 gateways. The **Gateways and permissions** table lists them. To create a gateway in the AgentCore console, choose **Create a new Gateway**.

The built-in tools and the gateways that you add start on **Auto**. The memory tools start on **Always allow**, and **Auto** isn't offered for them. For each tool and each gateway, choose a value in the **Access control** column:

**Auto**  
A Claude model checks the call. The call then runs, is blocked as high risk, or waits for your approval. Calls to `read`, `glob`, and `grep` aren't checked.

**Always ask**  
The session waits for your approval before each call.

**Always allow**  
The call runs without asking.

**Always deny**  
The agent can't use the tool.

**Important**  
Auto's checks use Claude model tokens, and Amazon Bedrock charges your account for them.  
Auto isn't a human review. A call that Auto judges safe runs before anyone sees it, and its effects might not be reversible.  
Gateway tools can change systems outside the session's sandbox. Auto also checks tools that a gateway adds later, so their calls can run without your approval.  
If a person must approve a tool's calls before they run, choose **Always ask** for that tool or gateway.

For more information about how each policy works, see [Permission policies](claude-managed-agents-bedrock-tools.md#claude-managed-agents-bedrock-tools-permission-policies).

If any memory tool is on, `memory_read` must also be on. An agent needs `read` to load skills, and the memory tools to use memory stores. For more about tools, skills, and memory, see [Add tools and skills](claude-managed-agents-bedrock-tools.md).

**Note**  
The web tools `web_fetch` and `web_search` aren't available in Claude Managed Agents for Amazon Bedrock, so the console doesn't list them.

## The agent's session role
<a name="claude-managed-agents-bedrock-console-the-agents-execution-role"></a>

Each agent has one session role in your account. You choose it when you create the agent, and you can change it when you edit the agent. Sessions of the agent run as this role by default, and their model calls and gateway calls are signed with it. You don't choose a role when you create a session.

In the **Permission** section, under **IAM permissions**, choose one of the following:
+ **Create default role** – The console creates a role with the permissions that the agent needs, including permission to call the gateways that you added. Enter a **Role name**, or keep the generated name, which starts with `AmazonBedrockClaudeManagedAgentsServiceRole-`.
+ **Use another role** – Under **Role name**, choose an existing role. The list shows roles that Amazon Bedrock can assume. The role must trust Amazon Bedrock and have the tag `ManagedAgentsExecutionRole` with the value `enabled`. If the role that you choose doesn't have the tag, choose **Add tag** to add it.

For the permissions that the session role needs, see [Set up permissions and prerequisites](claude-managed-agents-bedrock-account-setup.md).

## View an agent
<a name="claude-managed-agents-bedrock-console-view-an-agent"></a>

To open an agent's page, choose its name on the **Agents** tab. The page has the following parts:
+ **Details** – The agent's name, status (**Active** or **Archived**), description, ID, ARN, and dates. To copy the ARN, choose **Copy ARN**.
+ **Configurations** tab:

  **View invocation code** – A code sample that starts a session with this agent, in **Python**, **TypeScript**, or **Java**.

  **Versions** – The agent's versions. To open a version, choose its number.

  **Model and system prompt**, **Tools**, **Multiagent**, and **Permission** – The agent's current configuration.
+ **Sessions** tab – The agent's sessions. To start one, choose **Create session**.

The page's buttons are **Archive**, **Edit**, **View metrics in CloudWatch**, and **Create session**. **View metrics in CloudWatch** opens the agent's page in CloudWatch GenAI Observability. See [Monitor agents with Amazon CloudWatch and AWS CloudTrail](claude-managed-agents-bedrock-observability.md).

## Edit an agent
<a name="claude-managed-agents-bedrock-console-edit-an-agent"></a>

When you save changes to an agent, Claude Managed Agents keeps your previous configuration as a version and creates a new version with your changes. You can't edit an archived agent.

**To edit an agent**

1. Open the agent's page, and then choose **Edit**. You can also select the agent on the **Agents** tab, and then choose **Actions**, **Edit**.

1. Change the agent's settings. The sections are the same as on **Create agent**, without **Starter templates**.

1. Choose **Save as new version**.

The success message names the new version and the version that holds your previous configuration.

If someone else saved the agent after you opened it, the console shows a warning and doesn't save your changes. Choose **Reload** to load the latest version, and then make your changes again.

## View an agent version
<a name="claude-managed-agents-bedrock-console-view-an-agent-version"></a>

Each version is read-only. To view one, open the agent's page. On the **Configurations** tab, under **Versions**, choose the version number. The version's page shows the model, system prompt, tools, and subagents that the version had.

## Archive an agent
<a name="claude-managed-agents-bedrock-console-archive-an-agent"></a>

Archiving makes an agent read-only. You can still view an archived agent and its sessions, but you can't change it or use it for new sessions. You can't unarchive an agent. Claude Managed Agents doesn't delete agents.

**To archive an agent**

1. Open the agent's page, and then choose **Archive**. You can also select the agent on the **Agents** tab, and then choose **Actions**, **Archive**.

1. In **Archive agent?**, type **confirm**.

1. Choose **Archive**.

Archived agents have the status **Archived**. The **Agents** tab shows them when you clear its **Status = Active** filter. The agent pickers on other pages don't list them.