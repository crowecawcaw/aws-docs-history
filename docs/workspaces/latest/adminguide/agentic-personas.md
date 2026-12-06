

# Agentic persona configurations

**Note**  
This feature is in public preview. Features and behavior are subject to change.

An agentic persona configuration is a launch template for a type of user, such as a developer or a business analyst. It defines the models, Model Context Protocol (MCP) connectors, contexts, and policies that the agent uses on agent-ready WorkSpaces that you create from it. You choose a persona configuration when you create a WorkSpace.

Create one persona configuration for each group of users who need the same agent setup. For example, you might create one for application developers and another for data analysts.

## What a persona configuration includes
<a name="agentic-personas-includes"></a>

The following table describes the settings in a persona configuration and whether each is required.


| Setting | Required | Description | 
| --- | --- | --- | 
| Name | Yes | Up to 64 characters. | 
| Description | No | What the persona configuration is for. | 
| Management mode | No. Defaults to Managed by WorkSpaces. | How users sign in to Claude Code. Managed by WorkSpaces uses Amazon Bedrock in your account through the WorkSpaces gateway, and applies the rest of the persona configuration. Self-managed lets users sign in with any method that Claude Code supports. It doesn't apply the persona configuration's models, connectors, contexts, or policies. You can't change the mode after you create the persona configuration. For more information, see [Choose how users sign in to Claude Code](agentic-claude-signin.md). | 
| Models | Yes | The models that the agent can use. Choose at least one. Only models allowed for your account are shown. | 
| MCP connectors | No | The services that the agent can use as tools. Only connectors activated for your account are shown. | 
| Contexts | No | The Agent.md files, skills, and workflows that the agent uses. | 
| OS policy | No | The policy that Windows enforces on the WorkSpace. It controls internet access and which folders the agent can read, which it can change, and which it can't access. If you don't choose one, the built-in protections apply. | 
| Agent Harness policy | No | The policy that the agent enforces for tools and approvals. If you don't choose one, the agent uses its default settings. | 

## Starter kits
<a name="agentic-personas-starter-kits"></a>

AWS provides starter kits for common roles. A starter kit is a ready-made persona configuration that you use as a starting point. The following table lists the starter kits and what each is intended for.


| Starter kit | Intended for | 
| --- | --- | 
| Developer | Writing, testing, and reviewing code | 
| Business | Analyzing data and writing documents | 
| General | Everyday tasks such as summarizing documents and drafting email | 
| Graphic designer | Reviewing designs and creating assets | 

When you create a persona configuration from a starter kit, the console runs these steps for you:

1. Activates the MCP connectors that the kit uses.

1. Creates the kit's contexts in your account.

1. Creates the kit's OS policy and Agent Harness policy in your account.

1. Allows the kit's models for your account.

1. Creates the persona configuration.

A starter kit allows its models for your account if they aren't allowed yet. Models that you allow apply to your whole account, so review the kit's models before you choose **Create Persona Configuration**.

The console shows the status of each step. If a step fails, review the reason, and then choose **Retry**.

The contexts and policies that a starter kit creates belong to you, and you can review and change them in the Agentic Catalog. Starter kits themselves belong to AWS. You can't edit or delete them.

## Create a persona configuration
<a name="agentic-personas-create"></a>

Before you begin, do the following:
+ Complete account setup. The Agentic Catalog isn't available until setup is complete. For more information, see [Get started with agent-ready WorkSpaces](agentic-get-started.md).
+ If you aren't starting from a starter kit, allow the models that you want, and optionally activate connectors, create contexts, and create policies. For more information, see [Security policies](agentic-security-policies.md).

**To choose a starting point and name the persona configuration**

1. Open the [Agentic Catalog](https://console.aws.amazon.com/workspaces/v2/g/agentic-catalog?region=us-east-2) in the Amazon WorkSpaces console.

1. Under **Agentic persona configurations**, choose **Create Agentic persona configuration**.

1. (Optional) For **Start from**, choose a starter kit or an existing persona configuration.

1. For **Name**, enter a name. For **Description**, describe what the persona configuration sets up.

**Note**  
Choosing a different starter kit or persona configuration replaces the values in the form. The form leaves out any item that your account can't use, for example a connector that isn't activated or a model that isn't allowed. The console lists what it left out. To include an item, activate or allow it, and then choose it again.

**To choose resources and create the persona configuration**

1. For **Management mode**, keep **Managed by WorkSpaces**, or choose **Self-managed**. For more information, see [Choose how users sign in to Claude Code](agentic-claude-signin.md).

1. For **Models**, choose one or more models.

1. (Optional) For **MCP Connectors**, choose the connectors to include.

1. (Optional) Under **Contexts**, choose contexts for **Agent.md**, **Skills**, and **Workflows**.

1. (Optional) Under **Policies**, choose an OS policy and an Agent Harness policy.

1. Review your choices. You can't edit a persona configuration after you create it.

1. Choose **Create Persona Configuration**.

The new persona configuration appears under **Agentic persona configurations** in the Agentic Catalog, and you can choose it when you create a WorkSpace. If creation fails, the console shows the reason. Fix the cause, for example a model that isn't allowed or a quota that's exceeded, and then try again.

## View persona configurations
<a name="agentic-personas-view"></a>

**To view persona configurations**

1. In the Agentic Catalog, under **Agentic persona configurations**, choose **View all Agentic persona configurations**.

1. Choose a persona configuration name to see its models, connectors, contexts, and policies.

## Change a persona configuration
<a name="agentic-personas-change"></a>

You can't edit a persona configuration after you create it. To make changes, create a new persona configuration from the existing one.

**To change a persona configuration**

1. Start creating a persona configuration, and for **Start from**, choose the existing persona configuration. For more information, see [Create a persona configuration](#agentic-personas-create).

1. Make your changes, and then choose **Create Persona Configuration**.

1. Use the new persona configuration when you create WorkSpaces.

A persona configuration is a template. It takes effect when you create a WorkSpace, and changing or deleting it later doesn't affect existing WorkSpaces.

## Change the agent setup of an existing WorkSpace
<a name="agentic-personas-change-workspace"></a>

You can't switch an existing WorkSpace to a different persona configuration. Instead, change the agent setup on the WorkSpace directly. You can add or remove models, connectors, and contexts, and replace its policies.

The following table lists the API operations for each change.


| To change | API operations | 
| --- | --- | 
| Models | AssociateWorkspaceModels, DisassociateWorkspaceModels | 
| MCP connectors | AssociateWorkspaceAgenticConnectors, DisassociateWorkspaceAgenticConnectors | 
| Contexts | AssociateWorkspaceAgenticContexts, DisassociateWorkspaceAgenticContexts | 
| OS policy | AssociateWorkspaceEnforcedPolicy (replaces the current policy) | 
| Agent Harness policy | AssociateAgentEnforcedPolicy (replaces the current policy) | 

**Note**  
These changes don't apply to WorkSpaces in self-managed mode. The changes are saved, but Claude Code doesn't use them.

### When changes take effect
<a name="agentic-personas-when-changes"></a>

The following table shows when each change takes effect on an existing WorkSpace.


| Change | When it takes effect | 
| --- | --- | 
| Models | Within about 2 minutes. | 
| MCP connectors | The gateway applies the change within about a minute. The agent shows the change within about 10 minutes. | 
| Contexts | Right away if the WorkSpace is running, otherwise the next time it starts or resumes. Start a new agent session to use the change. | 
| OS policy, Agent Harness policy | Before the request completes. The WorkSpace must be running. If the policy can't be applied, the request fails, and the policy sync status shows Failed. | 

On the WorkSpace's details page, the policy sync status shows **Pending update** while a policy change is applied, **In sync** when it's done, and **Failed** if it couldn't be applied.

If a change removes access, such as a model, a connector, or a tool permission, the agent stops its current task and restarts with the new settings. If a change only adds access, the agent uses it after its current task.

## Delete a persona configuration
<a name="agentic-personas-delete"></a>

**To delete a persona configuration**

1. In the Agentic Catalog, under **Agentic persona configurations**, select the persona configuration.

1. Choose **Delete**, and then confirm.

Deleting a persona configuration doesn't affect existing WorkSpaces that you created from it, and doesn't delete the models, connectors, contexts, or policies that it uses.

**Note**  
If you deactivate a connector or remove a model from your account, you can no longer use persona configurations that include it to create WorkSpaces. Creating a WorkSpace from them fails with the error `AgenticWorkspaceInvalidPersona` in `FailedRequests` and the message "The specified agentic configuration does not exist or is not available." Create a new persona configuration without the connector or model. Agents on existing WorkSpaces lose access to the connector or model within about a minute.

## Quotas
<a name="agentic-personas-quotas"></a>

The following table lists the quotas for each persona configuration. These quotas are fixed and can't be increased.


| Resource | Quota per persona configuration | 
| --- | --- | 
| Models | 25 | 
| MCP connectors | 25 | 
| Contexts (Agent.md, skills, and workflows combined) | 50 | 
| Total size of contexts | 5 MiB | 
| OS policies | 1 | 
| Agent Harness policies | 1 | 

The following table lists the quotas for each account in a Region.


| Resource | Quota per account | 
| --- | --- | 
| Persona configurations | 100 | 
| Contexts | 100 | 
| Size of a context | 1 MiB | 