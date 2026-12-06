

# Start a build

**Note**  
The modernization build agent is in preview release for AWS Transform for mainframe and is subject to change.

You can start a build from the AWS Transform web application or from your coding agent. Every surface starts the same build, and you can follow it from any of them. For more information, see [Monitor and manage a build](transform-app-mainframe-build-agent.md#transform-app-mainframe-build-agent-monitor).

**Topics**
+ [Prerequisites](#transform-app-mainframe-build-agent-start-prereqs)
+ [Start a build from the AWS Transform web application](#transform-app-mainframe-build-agent-start-webapp)
+ [Start a build from your coding agent](#transform-app-mainframe-build-agent-start-coding-agent)
+ [Review the recommended architecture](#transform-app-mainframe-build-agent-start-architecture)
+ [Best practices](#transform-app-mainframe-build-agent-start-best-practices)

## Prerequisites
<a name="transform-app-mainframe-build-agent-start-prereqs"></a>

Before you start a build, make sure you have the following:
+ A job that has completed the assess and reimagine or standalone reimagine workflow, with requirements generated for the business functions that you want to build. The build covers the business functions that you selected in the reimagine step, and runs in the same job. For more information, see [Assess and reimagine job plan](transform-app-mainframe-workflow.md#transform-app-mainframe-workflow-assess-and-reimagine).
+ Requirements that your architects have approved. Your architects approve the requirements by reviewing them and the requirements coverage report. For more information, see [Review the requirements coverage report](transform-app-mainframe-workflow.md#transform-app-mainframe-workflow-requirements-coverage-report).
+ The Administrator, Approver, or Contributor role in the workspace. Readers can view a build but can't start or stop it. For more information about roles, see [What is AWS Transform?](what-is-service.md).
+ A job with no more than 500,000 lines of input code. For more information, see [Quotas for AWS Transform](transform-limits.md).

The build uses the same mainframe reimagine connector as the assess and reimagine and standalone reimagine workflows, so you don't need to set up a new connector. The build delivers its outputs to the same Amazon S3 bucket.

## Start a build from the AWS Transform web application
<a name="transform-app-mainframe-build-agent-start-webapp"></a>

**To start a build from the web application**

1. Sign in to the AWS Transform web application, and open the job where you're generating the requirements.

1. After the **Generate requirements** step completes, the chat asks whether you want to start a build. Confirm in the chat that you want to start the build.

1. Review the recommended architecture, and accept or adjust it. For more information, see [Review the recommended architecture](#transform-app-mainframe-build-agent-start-architecture).

After you accept the architecture, the build starts.

## Start a build from your coding agent
<a name="transform-app-mainframe-build-agent-start-coding-agent"></a>

You can start a build from the following coding agents:
+ **Kiro**, with the AWS Transform Kiro Power.
+ **Claude Code, OpenAI Codex, and Cursor**, with the AWS Transform agent plugin.
+ **Any coding agent that supports the Model Context Protocol (MCP)**, with the AWS Transform MCP server.

**To start a build from your coding agent**

1. Install the Kiro Power, the agent plugin, or the MCP server, and authenticate to AWS Transform. For more information, see [Developer tools](developer-tools.md).

1. In your coding agent, ask to start the modernization build agent for your job, for example **Start the modernization build agent for my CardDemo job**.

1. Review the recommended architecture, and accept or adjust it. For more information, see [Review the recommended architecture](#transform-app-mainframe-build-agent-start-architecture).

After you accept the architecture, the build starts. If you use the AWS Transform Kiro Power, it generates a live monitoring dashboard that shows the progress of the build. The dashboard is an HTML file that you can open in Kiro's integrated browser or in any web browser. You can close your coding agent session. The build keeps running, and you can reattach later from any surface.

## Review the recommended architecture
<a name="transform-app-mainframe-build-agent-start-architecture"></a>

Before the build starts, the build agent recommends an architecture, a technology stack, and a breakdown of the application into services. By default, it breaks the application into services by using domain-driven design, and it offers a few alternative service breakdowns to choose from.

Your architects can accept the recommendation, choose an alternative service breakdown, or adjust it. In preview, you can't provide your own architecture standards or existing code as input to a build.

When you accept the architecture, the build starts. The architecture is the direction for the whole build, so review it before you accept it.

## Best practices
<a name="transform-app-mainframe-build-agent-start-best-practices"></a>
+ **Start with a pilot.** Select one business function in the reimagine step, and build it first. Review the code and the coverage report before you build more of the application.
+ **Review before you accept.** Have your architects review the requirements, the requirements coverage report, and the recommended architecture before the build starts.
+ **Don't let your coding agent accept for you.** When you start a build from a coding agent, ask it to show you the recommended architecture and wait for your decision.
+ **Use least-privilege credentials.** When you start a build from a coding agent, use credentials that are scoped to the permissions that you need.