

# Coding agents

In addition to cloud connectors, you can add a coding agent, an external AI coding tool such as Kiro or Claude Code, that AWS Quick can hand development work to. AWS Quick communicates with the coding agent by using the Agent Client Protocol (ACP). A coding agent runs on your own machine, so it is available only when that machine is on and connected. For an overview of cloud connectors, see [Connectors](integrations-connectors.md). For information about local connectors, see [Local connectors](local-connectors.md).

**Note**  
Coding agents aren't available in the AWS Quick mobile app. A coding agent uses the local agent that is installed on your computer, so you can use it only from the AWS Quick desktop application.

**To add a coding agent**

1. Open the desktop application, go to **Customize**, and choose the **Connectors** tab.

1. Choose **Create**, and then choose **Coding agent**.

1. On the **Built-in** tab, choose a coding agent, such as Kiro. Built-in agents need no command to set up. The agent itself must be installed on your computer.

1. For the connection settings, review the values.

1. Choose **Save**.

To connect a coding agent that isn't listed, choose **Create your own** and enter the command that starts it. By default, AWS Quick forwards no Model Context Protocol (MCP) servers to a coding agent. For MCP server forwarding and the other settings, see [Coding agents](integrations-connectors.md#connectors-coding-agents).

Each coding agent shows its name, a description, and a toggle to turn it on or off. After you configure a coding agent, you can delegate tasks to it from chat. For example, you can ask AWS Quick to use Kiro to refactor a module, or ask Claude Code to write tests for a function. AWS Quick dispatches the work to the coding agent and reports the results to you.

## Handing off work to a coding agent
<a name="coding-handoff"></a>

You can research a problem and work out a plan in AWS Quick, and then hand the work to a coding agent from the same conversation. You can chat directly with a particular coding agent or have AWS Quick manage the work. AWS Quick can run several coding agent sessions at once, and you can keep working in AWS Quick while they run and send any session new instructions. AWS Quick can also resume coding sessions that started outside AWS Quick.

While a session runs, the coding agent can ask questions. You answer them and steer the session from AWS Quick.

In a handoff, the coding agent receives the handoff brief that AWS Quick prepares, the instructions that you add, and the answers that you approve. It doesn't receive your broader AWS Quick data. The coding agent can ask AWS Quick for clarification while it works.

The coding agent runs on your computer and uses its own steering files, settings, and configured MCP connections. These are separate from MCP server forwarding, which controls which of your AWS Quick MCP servers are also forwarded to the agent. A handoff needs the coding agent installed and configured on the computer where it runs, and that computer must be on and connected.

If you ask AWS Quick to complete a coding task, AWS Quick offers to connect to the coding agents that it detects on your computer. If no coding agent is installed, AWS Quick offers a link to download Kiro CLI. Connected coding agents stay available to mention in chat.

## Using your AWS Quick sign-in with Kiro
<a name="coding-kiro-sign-in"></a>

If your organization signs in to AWS Quick with AWS IAM Identity Center, Kiro can use your Quick sign-in. You don't sign in to Kiro separately or see a Kiro consent screen. Kiro runs as the same IAM Identity Center user who is signed in to Quick.

**Before you begin**
+ Your administrator has set up Kiro to use AWS Quick sign-in. For more information, see [Setting up Kiro sign-in with AWS Quick](setting-up-kiro-sign-in.md).
+ You have a Kiro subscription.
+ Your administrator has added the desktop connector, and you sign in to the Quick desktop application with your Quick sign-in.
+ Your Quick desktop application is version 1.1.4053 or later.
+ Kiro CLI version 3.0.0 or later is installed on your computer.

**To use Kiro with your AWS Quick sign-in**

1. Sign in to the Quick desktop application.

1. Add Kiro as a coding agent. On the **Built-in** tab, choose Kiro. For more information, see [Coding agents](coding-agents.md).

1. Start a chat with Kiro, or hand off work to Kiro from a chat.

**How your Kiro session works**
+ Quick renews your Kiro session, so Kiro stays signed in during long sessions.
+ When you sign out of Quick, the Kiro sessions that Quick started end.
+ If you also sign in to Kiro CLI from your own terminal, that sign-in is separate. Quick doesn't change it, and signing out of it doesn't affect Quick.

If Quick can't use your sign-in for Kiro, Kiro asks you to sign in to Kiro separately. For common causes, see [Kiro asks you to sign in](desktop-troubleshooting.md#desktop-ts-kiro-sign-in).

To use AWS Quick from Kiro CLI in your terminal, see [Connecting to AWS Quick from Kiro CLI (preview)](kiro-cli-connect.md).

## Kiro-specific settings
<a name="coding-kiro-settings"></a>

When you connect Kiro, you can control which tools it uses and when it asks before acting.
+ **Tool presets**: choose **Supervised**, **Trust all**, or **Read-only**.
+ **Individual tools**: set each tool to **Off**, **Ask**, or **Auto**.
+ **Read-only commands**: with **Shell** set to **Ask**, turn on **Run read-only commands without asking** to let Kiro run commands such as `ls`, `cat`, `git status`, and `git log` without a prompt. Kiro still asks before a command that changes files, redirects output, chains commands, or starts a program.
+ **Allowed paths**: list the folders where Kiro can edit files without asking.

Not every coding agent enforces these settings. Claude Code doesn't support ACP permission enforcement, so it runs with full access.