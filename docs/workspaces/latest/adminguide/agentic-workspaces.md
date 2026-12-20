

# Agentic capabilities in Amazon WorkSpaces

**Note**  
This feature is in public preview. Features and behavior are subject to change.

Agent-ready WorkSpaces come with an AI agent and the services that AWS manages to run it, which you control from your own AWS account. The agent is installed and configured on each WorkSpace. AWS manages the services around it:
+ A gateway that routes the agent's model and tool requests
+ The Agentic Catalog, where you manage models, connectors, contexts, and policies
+ Policy enforcement on each WorkSpace
+ Usage logs delivered to your AWS account

Your users work with the agent through chat, a terminal, or the full Windows desktop. They don't install or configure anything.

Claude Code is preinstalled on each agent-ready WorkSpaces. By default it uses Amazon Bedrock in your AWS account through the WorkSpaces gateway, with the governance, policies, and agent experience described in this guide. You can also create persona configurations in self-managed mode, which let users sign in with any other method that Claude Code supports. In self-managed mode, Claude Code runs like a standard installation, and these features don't apply. For more information, see [Choose how users sign in to Claude Code](agentic-claude-signin.md).

With agent-ready WorkSpaces, you can do the following:
+ Give users a ready-to-use AI agent on their WorkSpace, for tasks such as writing and reviewing code, analyzing data, and drafting documents
+ Choose which AI models from Amazon Bedrock the agent can use, with model usage billed to your AWS account
+ Connect the agent to services such as GitHub and Asana through the managed WorkSpaces gateway
+ Share and manage your organization's standards and procedures with the agent as Agent.md files, Skills, and Workflows
+ Control the agent's internet access, file access, and tools with policies
+ Keep model credentials and connector sign-in tokens off the WorkSpace
+ Deliver agent usage logs, with token usage per user and per WorkSpace, to your own AWS account

## How agent-ready WorkSpaces work
<a name="agentic-how-it-works"></a>

Each user is assigned a WorkSpace, a Windows desktop that runs on AWS. The agent runs on the WorkSpace with permissions assigned to the agent, restricted by the policies that you set.

When the agent sends a model request or calls a connected tool, the request passes through the WorkSpaces gateway that is provisioned and managed for you. The gateway checks the request against your configuration, and then forwards it:
+ Model requests go to Amazon Bedrock in your AWS account. They use an AWS Identity and Access Management (IAM) role that WorkSpaces creates in your account during account setup.
+ Tool requests go to the connected service, such as GitHub, using the sign-in that the user completed for that service.

The model credentials and connector sign-in tokens are held, encrypted, by the managed WorkSpaces gateway, in accounts that AWS manages. They aren't stored on the WorkSpace or in your account.

For each model request, WorkSpaces can deliver a usage log record to Amazon CloudWatch Logs, Amazon S3, or Amazon Data Firehose in your account. Each record includes the WorkSpace, the user, the model, and the token counts. Records don't include prompts or responses. Records cover model requests only. Connector calls aren't included. For more information, see [Monitoring agent usage](agentic-monitoring.md).

## Concepts
<a name="agentic-concepts"></a>

You configure the following resources in the Agentic Catalog in the Amazon WorkSpaces console. You create each resource once and reuse it across WorkSpaces.

Account setup  
A one-time setup in each AWS Region. Setup prepares the managed WorkSpaces gateway in the Region. If your account doesn't have it yet, setup also creates the IAM role that allows WorkSpaces to call Amazon Bedrock in your account. After the setup status is Ready, you can use the Agentic Catalog. If you turn on agent-ready WorkSpaces when you create WorkSpaces, the console runs account setup for you if it isn't done yet. Whether setup runs from the Agentic Catalog or when you create WorkSpaces, it creates the same IAM role and requires the same permissions. For more information, see [Prerequisites for agent-ready WorkSpaces](agentic-prerequisites.md).

Agentic persona configuration  
A launch template for a type of user, such as a developer or a business analyst. A persona configuration combines the models, connectors, contexts, and policies that the agent on a WorkSpace uses. You choose a persona configuration when you create a WorkSpace. You can't edit a persona configuration after you create it. To make changes, create a new persona configuration from the existing one. Changing or deleting a persona configuration doesn't affect WorkSpaces that you already created from it. To change the agent setup of an existing WorkSpace, change its models, connectors, contexts, or policies directly. For more information, see [Agentic persona configurations](agentic-personas.md).

Starter kit  
A ready-made template that AWS provides for a common role: Developer, Business, General, or Graphic designer. When you create a persona configuration from a starter kit, the console creates the kit's contexts and policies in your account and activates its connectors. It also allows the kit's models for your account if they aren't allowed yet. You own the created resources. To change one, duplicate it and use the copy. You can delete resources that no persona configuration or WorkSpace uses.

Model  
An Amazon Bedrock foundation model that the agent uses. During the preview, the agent is Claude Code, which uses Anthropic Claude models in Amazon Bedrock. For the models you can allow, see [Supported models](agentic-models.md#agentic-models-supported). The agent's requests run through Amazon Bedrock in your AWS account, so Bedrock pricing and data terms apply. For where requests are processed, see [Cross-Region inference](#agentic-cross-region-inference). You allow models for your account, and then choose which allowed models each persona configuration offers.

MCP connector  
A connection to a service that the agent can use as a tool, such as GitHub. MCP (Model Context Protocol) is the open standard that AI agents use to call tools. Each user signs in to a connector once, in the browser on their WorkSpace.

Context  
A markdown file that gives the agent your organization's knowledge and ways of working. There are three types: Agent.md (instructions that the agent always follows, such as coding standards); Skill (a procedure for a specific task, such as reviewing a pull request); Workflow (a multi-step process, such as fixing a bug and opening a pull request). You can't edit a context after you create it. To make changes, duplicate the context, edit the copy, and use the copy in your persona configurations and WorkSpaces. You can't delete a context while a persona configuration or WorkSpace uses it.

OS policy  
A policy that Windows enforces on the WorkSpace. It controls whether the agent can access the internet and which folders the agent can read, which it can change, and which it can't access. Because Windows enforces the policy, it also restricts programs that the agent starts.

Agent Harness policy  
A policy that the agent enforces. It controls which tools the agent can use, which actions run without asking the user, and when the agent asks for approval. This policy doesn't restrict programs that the agent starts.

Every agent starts with built-in protections, with or without an OS policy. The agent runs under its own Windows account, separate from the user. It can change files only in its working folder. It can read but not change your Documents, Desktop, Downloads, and common code folders. It can never read credential files, such as `.ssh`, `.aws`, and `.npmrc`, unless a policy names the exact path. It has no internet access unless the OS policy turns it on. An OS policy changes these defaults. For example, it can turn on internet access or let the agent write to more folders.

When you create a persona configuration, you can choose one OS policy and one Agent Harness policy. Both are optional. If you don't choose an OS policy, the built-in protections apply. If you don't choose an Agent Harness policy, the agent asks before it edits files or runs commands. You can't edit a policy after you create it. To make changes, create a new policy with a new name, associate your WorkSpaces with it, and then delete the old one.

### How the resources fit together
<a name="agentic-concepts-how-resources-fit"></a>

The resources fit together in the following order:

1. Complete account setup in the Region.

1. In the Agentic Catalog, allow models for your account. Optionally, activate connectors and create contexts and policies.

1. Create a persona configuration that combines these resources, or create one from a starter kit. A starter kit allows the kit's models, activates its connectors, and creates its contexts and policies for you.

1. Create WorkSpaces and choose a persona configuration for each one.

1. Users sign in to their WorkSpace, connect to services, and work with the agent.

## Cross-Region inference
<a name="agentic-cross-region-inference"></a>

Model inference is the process of a model generating an output (response) from a given input (prompt). Agent-ready WorkSpaces use Amazon Bedrock cross-Region inference profiles from your AWS account for the US geography. Amazon Bedrock selects the AWS Region that processes each request from the Regions in the profile. All data is transmitted encrypted across Amazon's secure network. Amazon Bedrock doesn't store your prompts or responses, and cross-Region inference doesn't store data in the Region that processes the request. If you turn on Amazon Bedrock model invocation logging, prompts and responses are stored in your account in the source Region. For more information, see [Data protection](https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html) in the *Amazon Bedrock User Guide*.

The following table lists the inference Regions that agent-ready WorkSpaces might use. During the preview, agent-ready WorkSpaces are available only in US East (Ohio).


| Amazon WorkSpaces resource Region | Inference Regions | 
| --- | --- | 
| US East (Ohio) (us-east-2) | US East (N. Virginia) (us-east-1), US East (Ohio) (us-east-2), US West (Oregon) (us-west-2) | 

If you use service control policies (SCPs) in AWS Organizations, allow Amazon Bedrock inference in all of the inference Regions. If any inference Region is denied, requests fail. For more information, see [Prerequisites for agent-ready WorkSpaces](agentic-prerequisites.md).

## Availability in preview
<a name="agentic-availability"></a>

The following table describes what's available during the preview.


| Feature | Availability | 
| --- | --- | 
| AWS Regions | US East (Ohio) | 
| Agent | Claude Code | 
| WorkSpaces | New WorkSpaces only. You can't add agentic capabilities to an existing WorkSpace. | 
| Bundles | Agent-ready WorkSpaces require a Power bundle or larger (including GPU bundles), with Windows Server 2025 and the DCV protocol, or a custom bundle based on one. Value, Standard, Performance, and BYOL bundles, and bundles that use PCoIP, aren't supported. | 
| Operating system | Windows Server 2025 | 
| Client | WorkSpaces web client | 
| Directories | AWS Managed Microsoft AD, AD Connector, AWS Managed Microsoft AD with a trust relationship to your on-premises domain, and IAM Identity Center. Simple AD isn't supported. | 
| MCP connectors | GitHub, Asana | 
| Quotas per persona configuration | Up to 25 models, 25 MCP connectors, and 50 contexts. Each persona configuration can include one OS policy and one Agent Harness policy. | 

## Pricing
<a name="agentic-pricing"></a>

You pay for your WorkSpaces at standard Amazon WorkSpaces rates. Model usage is billed to your AWS account at Amazon Bedrock rates. If you deliver usage logs, Amazon CloudWatch Logs, Amazon S3, or Amazon Data Firehose charges apply. There's no additional charge for agent-ready capabilities during the preview. For more information, see [Amazon WorkSpaces Pricing](https://aws.amazon.com/workspaces/pricing/) and [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/) on the Amazon Web Services website.