

# Set up the agentic layout for the agent workspace

To set up the agentic layout, complete the prerequisites. Then, in a workspace, choose **Agent Workspace - Agentic** as the page layout and assign the workspace to agents. For more information, see [Assign an agent workspace layout to agents](assign-agent-workspace-layout.md).

For more information about the layout, see [Agentic layout](agent-workspace-layouts.md#agent-workspace-layouts-agentic).

## Prerequisites
<a name="set-up-agentic-layout-prerequisites"></a>

When you choose the agentic layout, a checklist appears below the **Page layout** field. The checklist covers most of the following prerequisites. It marks each item it checks **Ready** or **Recommended** and links to the page where you fix it.


| Prerequisite | Ready when | 
| --- | --- | 
| Agent assist | An agent assist domain is enabled on the instance. | 
| Default AI agent for agent assist | A default AI agent for agent assist is set. A [Connect assistant](connect-assistant-block.md) block in a flow can set a different AI agent for its contacts. For more information, see [Default AI agents](default-ai-system.md#default-ai-agents). | 
| Answer recommendation | In AI agent designer, under Default AI Agent Configurations, Answer recommendation is set to N/A. The agentic layout does not work when an answer recommendation AI agent is selected. New instances select one by default. With N/A, agent assist uses the AgentAssistanceOrchestrator system AI agent. | 
| AI agent tools | The AI agent has the Search UI, Compose UI, Search UI Catalog, Search Guides, and Get App Catalog tools. | 
| Step-by-step guides | Published step-by-step guides have the tag Guide: True. The AI agent uses only guides that have the tag. We recommend at least 25 tagged guides. | 
| Guide descriptions | Every tagged guide has a description that says when to use it. | 
| Cases | Cases is enabled on the instance. Agents then see related cases at the start of each contact. | 
| Customer Profiles | Customer Profiles is enabled on the instance. Agents then see the customer's profile at the start of each contact. | 
| Encryption key policy | If you encrypt the agent assist domain with your own AWS KMS key, the key policy grants the connect.amazonaws.com service principal the kms:Decrypt, kms:GenerateDataKey\*, and kms:DescribeKey permissions. Without them, agent assist does not work on chats. For more information, see [(Optional) Create AWS KMS keys to encrypt the domain and the content](ai-agent-initial-setup.md#enable-awsmanagedkey-ai-agents). | 
| Real-time conversational analytics | Every inbound flow has a [Set recording, analytics, and processing behavior](set-recording-analytics-processing-behavior.md) block with real-time conversational analytics turned on. The AI agent reads the live transcript to detect customer problems. | 
| Agent permissions | Each agent's security profile has the Connect assistant - View permission. | 

The checklist counts only the resources that your security profile lets you view.

To suggest third-party applications as steps, clone the system AI agent. Then add the permission for each application to the AI agent's security profile. For more information, see [Recommend third-party applications in agent assist](agent-assist-recommend-3p-apps.md).

## Improve results
<a name="set-up-agentic-layout-improve"></a>

The AI agent chooses steps from the conversation transcript. It also reads the names, descriptions, and tags of your step-by-step guides. It also uses the third-party applications and knowledge bases in its tool configuration. To get better steps, do the following:
+ Build short step-by-step guides that each do one task, such as verifying identity or issuing a refund. The AI agent can select multiple guides for different customer problems.
+ Describe when to use each guide.
+ Limit the step-by-step guides that the AI agent sees. Use custom tags, or clone the AI agent and edit its tool filters.

AI agents on the latest system prompt get prompt updates automatically. If you clone an AI agent, you can copy prompt updates to your AI agent.

## Quotas
<a name="set-up-agentic-layout-quotas"></a>

Each guide that an agent opens creates a related chat contact. These contacts count against the **Concurrent active chats per instance** quota. Check this quota before you assign the agentic layout, and request an increase if you need one. For more information, see [Service quotas](amazon-connect-service-limits.md).