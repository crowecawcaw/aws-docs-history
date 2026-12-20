

# Get started with agent-ready WorkSpaces

**Note**  
This feature is in public preview. Features and behavior are subject to change.

To give a user a WorkSpace with an AI agent, you set up your account and create a persona configuration. The persona configuration holds the resources that the agent uses. You then create a WorkSpace with that persona configuration. The quickest way is to start from a starter kit, which creates the resources for you.

**Note**  
You incur charges in your AWS account for the WorkSpaces you create and for Amazon Bedrock model usage by the agent.

## Before you begin
<a name="agentic-get-started-before-you-begin"></a>

Before you set up agent-ready WorkSpaces, make sure that you meet the following requirements:
+ Use the US East (Ohio) Region. Agent-ready WorkSpaces are available only in this Region during preview.
+ Have a directory in US East (Ohio). Supported directories are AWS Managed Microsoft Active Directory (AD), AD Connector, AWS Managed Microsoft AD with a trust relationship to your on-premises domain, and IAM Identity Center. For more information, see [Manage directories for WorkSpaces Personal](manage-workspaces-directory.md).
+ Make sure that your AWS Identity and Access Management (IAM) identity has permission to set up agent-ready WorkSpaces and to create IAM roles (`iam:GetRole`, `iam:CreateRole`, and `iam:PutRolePolicy`). Account setup creates the `AgenticWorkspacesInferenceRole` role for you. For the required permissions, see [Prerequisites for agent-ready WorkSpaces](agentic-prerequisites.md).
+ Make sure that Web Access is turned on for your directory. Users connect to the agent through the WorkSpaces web client.
+ If you use service control policies (SCPs) in AWS Organizations, allow Amazon Bedrock inference in US East (N. Virginia), US East (Ohio), and US West (Oregon).

## Step 1: Set up your account
<a name="agentic-get-started-step1"></a>

Account setup prepares agent-ready WorkSpaces for your account in the Region. It creates the IAM role that WorkSpaces uses to call Amazon Bedrock in your account, and it sets up the WorkSpaces gateway. You complete it once per Region. The Agentic Catalog isn't available until setup is complete.

**To set up your account**

1. Open the [Agentic Catalog](https://console.aws.amazon.com/workspaces/v2/g/agentic-catalog?region=us-east-2) in the Amazon WorkSpaces console. If your account isn't set up yet, the page shows the setup option.

1. Choose **Enable agent-ready WorkSpaces**.

1. Wait until setup is complete. You can leave the page while setup runs.

1. If setup fails, review the reason shown, fix the cause, and then choose **Retry**. For example, a service control policy might deny Amazon Bedrock. For more information, see [Troubleshoot agent-ready WorkSpaces](agentic-troubleshooting.md).

## Step 2: Create a persona configuration
<a name="agentic-get-started-step2"></a>

A persona configuration combines the models, Model Context Protocol (MCP) connectors, contexts, and policies for a type of user. You can create one in two ways: start from a starter kit, which sets up the resources for you (recommended), or create each resource yourself.

### Option A: Start from a starter kit (recommended)
<a name="agentic-get-started-starter-kit"></a>

A starter kit contains what the persona configuration needs. When you use it, the console activates the kit's connectors and creates its contexts and policies in your account. If the kit's models aren't allowed for your account yet, the console also allows them. Models that you allow apply to your whole account, so review the kit's models before you create the persona configuration.

**To create a persona configuration from a starter kit**

1. In the Agentic Catalog, under **Agentic persona configurations**, choose **Create Agentic persona configuration**.

1. For **Start from**, choose a starter kit: **Developer**, **Business**, **General**, or **Graphic designer**.

1. Review the settings, and enter a name and description.

1. Choose **Create Persona Configuration**. The console shows each setup step as it runs. If a step fails, review the reason, and then choose **Retry**.

The contexts and policies that the starter kit contains belong to you. You can review and change them in the Agentic Catalog.

### Option B: Create the resources yourself
<a name="agentic-get-started-create-resources"></a>

Create the resources in this order, and then create the persona configuration:

1. Allowed models

1. MCP connectors

1. Policy

**To allow models for your account**

1. In the Agentic Catalog, under **Allowed AI models**, choose **Edit allowed AI models**.

1. Select the models that agents in your account can use, and then save.

**To activate MCP connectors**

1. In the Agentic Catalog, under **MCP Connectors**, select the connectors that agents can use, such as GitHub or Asana.

1. Choose **Activate**.

Each WorkSpace can use one OS policy and one Agent Harness policy. If you don't choose an OS policy, the built-in protections apply. If you don't choose an Agent Harness policy, the agent asks before it edits files or runs commands. We recommend that you create one of each before you create the persona configuration.

**To create a policy**

1. In the Agentic Catalog, under **Policies**, choose **Create policy**.

1. Choose the policy type: 
   + **OS** – Windows enforces this policy; it controls whether the agent can reach the internet, and which folders the agent can't access, can only read, and can change.
   + **Agent Harness** – The agent enforces this policy; it controls tools, approval behavior, and working folders.

1. For **Name**, enter a name that is unique among policies of that type in your account.

1. Under **Rules**, set the rules by using **Visual** or **JSON**.

1. Choose **Create policy**.

The following OS policy turns off the agent's internet access and denies access to SSH keys and AWS credentials. The agent can still use models and connectors through the WorkSpaces gateway.

```
{
  "disableInternetAccess": true,
  "deniedPaths": ["~/.ssh", "~/.aws"]
}
```

The following Agent Harness policy asks the user before the agent changes files or runs commands, and blocks the agent's web tool.

```
{
  "disallowedTools": ["WebFetch"],
  "permissionMode": "default"
}
```

To view your existing policies, open the Agentic Catalog and choose **Policies**. For all policy settings and more examples, see [Security policies](agentic-security-policies.md).

**Important**  
Check each policy before you use it. If a policy can't be applied while a WorkSpace is being created, the WorkSpace fails to provision. For more information, see [Security policies](agentic-security-policies.md).

**To create a persona configuration**

1. In the Agentic Catalog, under **Agentic persona configurations**, choose **Create Agentic persona configuration**.

1. For **Name**, enter a name (up to 64 characters). For **Description**, describe what the persona configuration is for.

1. For **Models**, choose at least one model. Only models allowed for your account are shown.

1. (Optional) For **MCP Connectors**, choose up to 25 connectors. Only connectors activated for your account are shown.

1. (Optional) Under **Contexts**, choose **Agent.md**, **Skills**, and **Workflows** contexts, up to 50 in total.

1. (Optional) Under **Policies**, choose an OS policy and an Agent Harness policy.

1. Choose **Create Persona Configuration**.

You can't edit a persona configuration after you create it. To make changes, create a new one from it.

## Step 3: Create a WorkSpace
<a name="agentic-get-started-step3"></a>

You can create an agent-ready WorkSpace with **Get a Recommendation** or **Configure manually**.

**To create a WorkSpace from a recommendation**

1. In the navigation pane, choose **WorkSpaces**, **Personal**, and then choose **Create WorkSpaces**.

1. For **Creation method**, choose **Get a Recommendation**.

1. Under **Tell us about your use case**, for **Which best represents your end user?**, choose **Business**, **Developer**, **Graphics and design**, or **Not sure?**. Under **Details**, describe the tasks or applications the WorkSpace is for.

1. Under **Select a recommended bundle**, review the recommendation and choose a bundle. Only bundles marked **Compatible with agent-ready WorkSpaces** can use an agent.

1. Under **Select a running mode**, choose **AlwaysOn** or **AutoStop**, and then choose **Choose running mode**. An AutoStop WorkSpace stops after the idle time you set, and the agent stops with it.

1. Under **Confirm agentic configuration**, make sure **Enable agent-ready WorkSpace** is selected, choose a persona configuration, and then choose **Confirm configuration**. If your account isn't set up yet, enabling this option also sets up your account: it creates an IAM role for Amazon Bedrock access, configures the agent gateway, and enables models through cross-Region inference profiles.

1. Under **Directory and users**, choose a directory, and then choose **Use this directory**. Then choose or create the users.

1. Review the settings, and then choose **Create WorkSpaces**.

**To create a WorkSpace with Configure manually**

1. In the navigation pane, choose **WorkSpaces**, **Personal**.

1. Choose **Create WorkSpaces**.

1. For **Creation method**, choose **Configure manually**.

1. For **Bundle type**, choose a Power bundle or larger that runs Windows Server 2025 and uses the DCV streaming protocol. To filter the list, enter **Agentic** in the bundle field. Value, Standard, Performance, Linux, and bring your own license (BYOL) bundles aren't supported.

1. Under **Agentic configuration**, select **Enable agent-ready WorkSpace**, and then choose a persona configuration.

1. Under **User assignment**, choose your directory, and then choose or create the users.

1. Choose **Create WorkSpaces**. The initial status of the WorkSpace is `PENDING`. When creation is complete, the status is `AVAILABLE`.

**Note**  
You can turn on agent-ready capabilities only when you create a WorkSpace. You can't add them to an existing WorkSpace during preview.

### Send users their sign-in details
<a name="agentic-get-started-signin-details"></a>

If you created new users, WorkSpaces sends each user an invitation email. If the users already exist in your directory, send each user their registration code and sign-in instructions yourself. For more information, see [Send an invitation email](manage-workspaces-users.md#send-invitation).

## Step 4: Connect to the WorkSpace
<a name="agentic-get-started-step4"></a>

Your users complete these steps to connect to their agent-ready WorkSpace.

**To connect to the WorkSpace**

1. The user opens the link in the invitation email and registers the WorkSpaces web client by using the registration code.

1. The user signs in with their credentials.

1. The user works with the agent through chat, a terminal, or the desktop.

1. The first time the agent uses a connector, such as GitHub, the user signs in to that service in the WorkSpace browser.

For more information, see [Getting started with your agent-ready WorkSpace](https://docs.aws.amazon.com/workspaces/latest/userguide/agentic-user-get-started.html) in the agent-ready WorkSpaces User Guide.

## Step 5: Clean up
<a name="agentic-get-started-step5"></a>

To avoid further charges, delete the resources that you created for this tutorial.

**To clean up**

1. Delete the WorkSpace. For more information, see [Delete a WorkSpace in WorkSpaces Personal](delete-workspaces.md).

1. (Optional) In the Agentic Catalog, delete the persona configuration, and the policies and contexts that you created.

## Next steps
<a name="agentic-get-started-next-steps"></a>

To learn more about configuring and managing agent-ready WorkSpaces, see the following topics:
+ [Agentic persona configurations](agentic-personas.md)
+ [MCP connectors](agentic-connectors.md)
+ [Contexts](agentic-contexts.md)
+ [AI models](agentic-models.md)
+ [Security policies](agentic-security-policies.md)
+ [Choose how users sign in to Claude Code](agentic-claude-signin.md)
+ [Monitoring agent usage](agentic-monitoring.md)