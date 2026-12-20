

# Use Systems Manager with an AI coding agent

With the Agent Toolkit for AWS, your AI coding agent has the tools, knowledge, and guardrails it needs to work with AWS services. It works with coding agents such as Kiro, Cursor, Claude Code, and Devin. The toolkit includes the `aws-systems-manager` agent skill, a curated package of instructions and reference material that guides your AI coding agent through AWS Systems Manager tasks.

With the agent skill loaded, your AI coding agent can manage your nodes from your terminal or IDE. The agent skill covers Systems Manager fundamentals. For example, it covers making an Amazon EC2 instance a managed node that runs SSM Agent, and setting up the network path that Systems Manager needs. It also covers Session Manager, Run Command, and State Manager. It also runs Patch Manager workflows, from patch compliance reports to patch installation.

Your AI coding agent can also diagnose problems. The agent skill directs the coding agent to get patch failure details and error logs and proposes remediation for failed patches. It also covers common node errors such as `TargetNotConnected`.

**Note**  
The agent skill runs in your own AI coding agent, with your AWS credentials. It isn't related to SSM Agent, the software that runs on your managed nodes.

## Prerequisites
<a name="agent-toolkit-skill-prerequisites"></a>

Make sure that the following prerequisites are in place before you install the agent skill:
+ AWS CLI version 2.35.0 or later. For instructions on installing or updating the AWS CLI, see [Installing or updating to the latest version of the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) in the *AWS Command Line Interface User Guide*.
+ One or more supported AI coding agents on your system. The AWS CLI detects a coding agent by its configuration directory, for example `~/.kiro` for Kiro.
+ An AWS account and credentials that the AWS CLI can use. Your AI coding agent uses these credentials to call Systems Manager and related services. If you haven't configured credentials, see [Configuring settings for the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html) in the *AWS Command Line Interface User Guide*.

## What the agent skill covers
<a name="agent-toolkit-skill-tasks"></a>

The following table lists the tasks that the `aws-systems-manager` agent skill covers. When a request spans more than one task, for example a request to install patches and report compliance, your AI coding agent completes each task in order. It then summarizes the combined result.


| Task | What your AI coding agent can do | 
| --- | --- | 
| Managed node setup | Make an Amazon EC2 instance a managed node with SSM Agent, an instance profile, or Default Host Management Configuration, and check node status. | 
| Network path | Set up the network path or the Amazon VPC endpoints that Systems Manager needs. | 
| Session Manager | Configure Session Manager prerequisites, session preferences, session logging and encryption, and IAM access control. | 
| Run Command and State Manager | Run commands with Run Command, and create State Manager associations. | 
| Node troubleshooting | Diagnose errors such as TargetNotConnected. | 
| Patch compliance | Summarize patch compliance for a patch group or for instances, and describe the patch status and severity for a specific instance. | 
| Patch baselines | Create a patch baseline for an operating system. | 
| Patch policies | Create a patch schedule or patch policy with Quick Setup, including the IAM roles that Quick Setup needs. | 
| Patch installation | Install specific patches on an instance, and check the status of a submitted install command. | 
| Patch failures and remediation | Get patch failure details and error logs, and propose remediation for failed patches. | 

## Get the agent skill
<a name="agent-toolkit-skill-get"></a>

**To install the Systems Manager agent skill (AWS CLI)**

1. In a terminal, run the following AWS CLI command.

   ```bash
   aws agent-toolkit add-skill --skill-name aws-systems-manager
   ```

   The command uses the following option:
   + `--skill-name`: The name of the agent skill to install. For the Systems Manager agent skill, use `aws-systems-manager`.

   The command installs the latest agent skill version for every AI coding agent that the AWS CLI detects.

1. (Optional) Set up the Agent Toolkit for AWS. In a terminal, run the following AWS CLI command.

   ```bash
   aws configure agent-toolkit
   ```

   The `aws configure agent-toolkit` command starts an interactive setup wizard. The wizard installs the default AWS agent skills and configures the AWS MCP Server for your AI coding agents.

1. Restart your AI coding agent client so that it loads the agent skill and the new configuration.

**Tip**  
The AWS CLI detects a coding agent by its configuration directory, for example `~/.kiro` for Kiro. If the AWS CLI doesn't detect your AI coding agent, check that the configuration directory exists. To install the agent skill for one coding agent, add the `--agent` option. To see the valid values, run `aws agent-toolkit add-skill --help`.

After you restart your AI coding agent, you can ask it to do any of the tasks in the previous table, for example to set up a managed node or to summarize patch compliance.

To install the agent skill for one AI coding agent only, or to install a specific version, see [AWS CLI](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/aws-cli.html) in the *Agent Toolkit for AWS User Guide*. The source of the Agent Toolkit for AWS is in the [Agent Toolkit for AWS repository](https://github.com/aws/agent-toolkit-for-aws) on GitHub.

## Use the agent skill with the AWS MCP Server
<a name="agent-toolkit-skill-mcp-server"></a>

The AWS MCP Server is a managed server that gives AI coding agents access to AWS through the Model Context Protocol (MCP). The agent skill works with or without the AWS MCP Server. Each step in the agent skill uses an AWS CLI command, so your AI coding agent can run the same operations with the AWS CLI or an AWS SDK.

For sandboxed API calls and an audit trail, use the AWS MCP Server. It runs your coding agent's AWS API calls in a sandbox, and AWS CloudTrail logs every call.

To set up the AWS MCP Server for your AI coding agent, see [What is the Agent Toolkit for AWS?](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/what-is-agent-toolkit.html) in the *Agent Toolkit for AWS User Guide*.

## Considerations
<a name="agent-toolkit-skill-considerations"></a>

Note the following when you use the agent skill:
+ Your AI coding agent uses your AWS credentials to call Systems Manager and related services. Use IAM roles, and scope their permissions to the resources that the task needs.
+ Before your AI coding agent makes a change, such as sending a command, creating an association, installing patches, or creating an IAM role, the agent skill directs the coding agent to show you the operation, its parameters, and its targets. The coding agent then waits for your approval.
+ AI generates the responses. Verify the analysis and recommendations before you modify your resources.