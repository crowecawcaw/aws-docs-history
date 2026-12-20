

# Choose how users sign in to Claude Code

**Note**  
This feature is in public preview. Features and behavior are subject to change.

Agent-ready WorkSpaces include Claude Code, installed as Anthropic publishes it. You choose how your users sign in to it by setting the management mode on the persona configuration. Every WorkSpace that you create from the persona configuration uses its mode.

The following table compares the two management modes:


| **Management mode** | How users sign in | Who bills you | 
| --- | --- | --- | 
| Managed by WorkSpaces (default) | Amazon Bedrock in your AWS account, through the WorkSpaces gateway | AWS, for Amazon Bedrock usage | 
| Self-managed | Any method that Claude Code supports, such as a Claude account with single sign-on (SSO), an Anthropic API key, Claude Platform on AWS, Amazon Bedrock in your own configuration, or Google Cloud | The provider that the user signs in with | 

For the full list of sign-in methods and how each one works, see [Authentication](https://code.claude.com/docs/en/authentication) on the Claude Code documentation website.

## Managed by WorkSpaces mode (default)
<a name="agentic-claude-signin-amazon-managed"></a>

In Managed by WorkSpaces mode, Claude Code uses Amazon Bedrock in your AWS account through the WorkSpaces gateway. With this mode, the following apply:
+ Requests run on the IAM role in your account, and Amazon Bedrock bills your account.
+ Users can use only the models that you allow in the Agentic Catalog and include in the persona configuration.
+ The persona configuration's Model Context Protocol (MCP) connectors and contexts apply.
+ The OS policy and Agent Harness policy for the WorkSpace apply. For more information, see [Security policies](agentic-security-policies.md).
+ WorkSpaces delivers usage logs for model requests to your account. For more information, see [Monitoring agent usage](agentic-monitoring.md).
+ Users can work with the agent through chat, the terminal, or the desktop in the web client.

If you want your users to use only this mode, you don't need to do anything. Managed by WorkSpaces is the default in the console and the API.

## Self-managed mode
<a name="agentic-claude-signin-self-managed"></a>

In self-managed mode, WorkSpaces installs Claude Code, and your organization manages how it's configured and used. Users sign in when they start Claude Code, using any method that you allow. Claude Code runs like a standard installation on the WorkSpace, and the following agent-ready WorkSpaces features don't apply to it:
+ **Governance:** The WorkSpaces gateway isn't used. Model allowlists, MCP connectors, and gateway usage logs don't apply.
+ **Agentic Catalog settings:** The persona configuration's models, MCP connectors, contexts, and policies are stored but not applied.
+ **Security containment:** Claude Code runs as the user, not the agent's separate Windows account. The OS policy and Agent Harness policy don't apply.
+ **Agent experience:** The chat and terminal views in the web client aren't available. Users run Claude Code from a terminal on the WorkSpace desktop, for example Windows PowerShell or Windows Terminal.
+ **Billing:** Usage runs on your organization's or the user's own credentials. The provider bills you or the user directly.

Claude Code connects directly to the provider that the user signs in with, such as Anthropic, Amazon Bedrock, or Google Cloud, through the WorkSpace's network interface in your Virtual Private Cloud (VPC). Make sure that your VPC allows this traffic, for example through a NAT gateway, or through a VPC endpoint for Amazon Bedrock.

Before you choose self-managed mode, review [Security considerations for self-managed mode](#agentic-claude-signin-security).

## Set the management mode
<a name="agentic-claude-signin-set-mode"></a>

You set the mode when you create a persona configuration. You can't change the mode of a persona configuration after you create it, because persona configurations can't be edited. A WorkSpace keeps the mode of the persona configuration that you created it from.

### Set the mode in the console
<a name="agentic-claude-signin-set-mode-console"></a>

**To set the mode in the console**

1. Open the [Agentic Catalog](https://console.aws.amazon.com/workspaces/v2/g/agentic-catalog?region=us-east-2) in the Amazon WorkSpaces console.

1. Under **Agentic persona configurations**, choose **Create Agentic persona configuration**.

1. For **Management mode**, select **Managed by WorkSpaces** or **Self-managed**. **Managed by WorkSpaces** is selected by default.

1. Complete the rest of the persona configuration, and then choose **Create Persona Configuration**. You still choose at least one model, in either mode.

1. Create WorkSpaces from the persona configuration.

### Set the mode with the API
<a name="agentic-claude-signin-set-mode-api"></a>

To set the mode with the API, call `CreateAgenticPersonaConfiguration` with `AgenticManagementMode` set to `AMAZON_MANAGED` or `SELF_MANAGED`. In the console, `AMAZON_MANAGED` is **Managed by WorkSpaces** and `SELF_MANAGED` is **Self-managed**. The parameter is optional. If you omit it, WorkSpaces uses `AMAZON_MANAGED`.

The following example creates a persona configuration in self-managed mode:

```bash
aws workspaces create-agentic-persona-configuration --region us-east-2 --name "self-managed-developers" --model-ids "model-id" --agentic-management-mode SELF_MANAGED
```

Replace `{{model-id}}` with the ID of the model that you want to use.

### View the mode
<a name="agentic-claude-signin-set-mode-view"></a>

To see a persona configuration's mode, call `BatchGetAgenticPersonaConfiguration` or `ListAgenticPersonaConfigurations`. 

To see a WorkSpace's mode, call `GetAgenticWorkspaceConfiguration`, which returns `AgenticManagementMode` in the `AgenticWorkspaceConfiguration`. 

`DescribeWorkspaces` returns only the persona configuration ID.

**Note**  
In self-managed mode, the console still shows the persona configuration's models, connectors, contexts, and policies on the WorkSpace's details page, and you can still change them. These settings aren't applied while the WorkSpace is in self-managed mode.

## Change the mode for a group of users
<a name="agentic-claude-signin-change-group"></a>

You can't change the mode of an existing WorkSpace. A rebuild keeps the WorkSpace's current mode. To move users to a different mode, create a persona configuration with the mode that you want, and then create new WorkSpaces from it.

## Limit which sign-in methods users can choose
<a name="agentic-claude-signin-limit"></a>

In self-managed mode, you can limit users to specific sign-in methods by using Claude Code's managed settings. For example, you can require users to sign in with your organization's Claude account. For the available settings, see [Restrict which API providers a machine may use](https://code.claude.com/docs/en/authentication#restrict-which-api-providers-a-machine-may-use) on the Claude Code documentation website.

Deploy the managed settings as the file `C:\Program Files\ClaudeCode\managed-settings.json` on the WorkSpace. For more information, see [Deploy managed settings](https://code.claude.com/docs/en/managed-settings) on the Claude Code documentation website.

## Security considerations for self-managed mode
<a name="agentic-claude-signin-security"></a>

In self-managed mode, you're responsible for securing Claude Code on the WorkSpace, the same as for any software that your users install and sign in to. Consider the following before you choose self-managed mode:
+ **Claude Code has the user's access.** Claude Code runs as the user. It can read and change everything the user can, including files, credential files such as `.ssh` and `.aws`, and network locations. The OS policy and Agent Harness policy don't apply. To limit it, use Claude Code's managed settings, such as permission rules and sandbox settings. For more information, see [Settings](https://code.claude.com/docs/en/settings) on the Claude Code documentation website.
+ **Credentials are stored on the WorkSpace.** Sign-in credentials, such as Claude account tokens or API keys, are stored in the user's profile on the WorkSpace, not in the WorkSpaces gateway. Your organization is responsible for issuing, rotating, and revoking them. We recommend short-lived credentials, such as your organization's Claude account with SSO, over long-lived API keys.
+ **Data goes directly to the provider.** Prompts, responses, and the code and files that Claude Code reads go to the provider that the user signs in with, under that provider's terms. Allow only providers and accounts that your organization has approved. Use managed settings to block other providers.
+ **WorkSpaces doesn't record usage.** There are no gateway usage logs for self-managed mode. Use the provider's own logs, for example AWS CloudTrail and Amazon Bedrock model invocation logging if users sign in to Amazon Bedrock in your account, or usage reports in your Claude organization.
+ **Network access isn't restricted by WorkSpaces.** Claude Code reaches the internet through your VPC. Use VPC routing, security groups, and network firewall to limit where the WorkSpace can connect.
+ **Control who can choose the mode.** Any administrator who can create persona configurations can create one in self-managed mode. Grant `workspaces:CreateAgenticPersonaConfiguration` only to administrators who should choose the mode. Grant `workspaces:CreateWorkspaces` only to those who should launch WorkSpaces from them. There's no IAM condition key for the mode, so you can't allow one mode and deny the other. Denying `workspaces:CreateAgenticPersonaConfiguration` blocks creating persona configurations in either mode.