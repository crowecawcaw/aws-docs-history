

# Custom Agents

Custom agents are user-defined AI agents that automate operational tasks specific to your infrastructure and workflows. Unlike the built-in AWS Ops Agent capabilities — which focus on incident response, on-demand queries, and proactive prevention — custom agents let you define your own agent with a tailored system prompt, a curated set of tools, specialized skills, and attached memory stores.

Custom agents execute autonomously, using the MCP tools and skills available in your Agent Space. You can run them on demand or on a schedule to perform recurring operational work such as generating reports, auditing configurations, analyzing trends, or executing multi-step workflows across your connected tools.

Custom agents appear in the **Custom agents** section of the **Agents** page, alongside the **Managed agents** section. Custom agents are the agents you build and configure for your own workflows, whereas managed agents are the ones AWS Ops Agent provides and maintains for you. For the managed agents, including the learning agent, see [Managed agents](working-with-devops-agent-managed-agents.md).

## Key concepts
<a name="key-concepts"></a>

**System prompt** – A set of instructions written in Markdown that defines what the agent does, how it approaches tasks, and what output it produces. The system prompt is the core of your custom agent's behavior.

**Tools** – MCP tools available in your Agent Space that the custom agent can invoke during invocation. You select which tools the agent has access to from the full set of tools provided by your connected integrations and custom MCP servers.

**Skills** – Modular instruction sets that provide additional domain knowledge, investigation procedures, or specialized capabilities to the agent at runtime. Skills can also enable output capabilities such as creating artifacts or recommendations. For more information about skills, see [Ops Agent Skills](about-aws-devops-agent-devops-agent-skills-index.md).

**Memory stores** – Collections of memory that you attach to give the agent focused, informational context, such as your topology, past root causes, standing directives, or a store you created. A custom agent reads the memory stores you attach to it, and can write to the custom stores among them (managed stores such as `monitors` and `directives` stay read-only), so you give it the knowledge its job needs and leave the rest out. A new custom agent starts with no memory stores attached, so it has no memory access until you attach one. For more information, see [Ops Agent Memories](about-aws-devops-agent-devops-agent-memories-index.md).

**Triggers** – Events or conditions that automatically invoke a custom agent. AWS Ops Agent supports two types of triggers. A schedule trigger runs the agent at recurring intervals with cron or rate expressions. An event trigger runs the agent when a webhook event arrives from a connected integration. For more information, see [Configuring triggers](custom-agents-executing-custom-agents.md#configuring-triggers).

**Invocation** – A single run of a custom agent. Each invocation produces a trajectory showing the agent's reasoning steps, tool calls, and outputs.

## How custom agents work
<a name="how-custom-agents-work"></a>

When a custom agent executes, it:

1. Loads its system prompt, tools, skills, and attached memory stores from the configuration you defined.

1. Connects to the Agent Space MCP toolbox and accesses only the tools you assigned to it.

1. Loads its assigned skill documents, making their instructions and domain knowledge available during invocation.

1. Reads the memory stores you attached, using their descriptions to open only the memories relevant to the task, and records what it learns back to any attached custom stores.

1. Reasons through the task, calling tools and following skill instructions to accomplish its objective.

1. Produces outputs — text responses, artifacts, or recommendations — based on its instructions and assigned skills.

1. Records a complete invocation trajectory, including all reasoning steps, tool calls, and results.

Custom agents have access to the same tools that power the built-in AWS Ops Agent capabilities — including tools for your connected AWS accounts, observability platforms, CI/CD pipelines, ticketing systems, and custom MCP servers — but only the specific tools you assign to each agent.

## Custom agents compared to built-in capabilities
<a name="custom-agents-compared-to-built-in-capabilities"></a>


| Capability | Built-in Agent | Custom Agent | 
| --- | --- | --- | 
| Purpose | Incident response, prevention, on-demand queries | User-defined operational tasks | 
| Configuration | Managed by AWS Ops Agent | You define the prompt, tools, skills, and attached memory stores | 
| Invocation | Automatic (incidents, schedules) or conversational | On demand or through triggers you configure | 
| Tools available | All tools in the Agent Space | Only the tools you select | 
| Memory | All memory stores in the Agent Space | Only the memory stores you attach | 
| Outputs | Investigations, recommendations, chat responses | Text responses, artifacts, recommendations | 
| Concurrency | Subject to built-in concurrency quotas | Subject to custom agent concurrency quota | 

## What custom agents can do
<a name="what-custom-agents-can-do"></a>

Custom agents are flexible and can automate a wide range of operational tasks. Common use cases include:
+ **Operational reporting** – Generate daily or weekly health summaries, deployment reports, or compliance audits across your infrastructure.
+ **Configuration auditing** – Periodically check resource configurations against your organization's standards and produce findings.
+ **Trend analysis** – Analyze metrics, error patterns, or cost trends over time and surface actionable insights.
+ **Multi-step workflows** – Orchestrate sequences of tool calls across multiple integrations to complete complex operational procedures.
+ **Cross-tool correlation** – Combine data from observability platforms, CI/CD pipelines, and AWS services to answer complex operational questions.

For information about custom agent limits, see [Quotas](quotas.md).

## Dynamic subagent delegation
<a name="dynamic-subagent-delegation"></a>

Custom agents can delegate work to subagents during long-running or complex invocations. When an invocation approaches its context window limit, the agent automatically creates a subagent to continue the work. The subagent has access to the same tools and skills as the parent agent.

Dynamic subagent delegation lets your custom agents complete detailed analyses, long multi-step workflows, and other tasks that would otherwise exceed context limits. You do not need to configure anything to use this capability.

If you added a specialist to the Agent Space, a custom agent can hand work in that specialist's domain to the specialist. You don't need to assign the specialist to the custom agent. The custom agent gets the specialist's tools and knowledge without extra setup. The specialist uses its own tools, not the tools that you assigned to the custom agent. For more information about specialists, see [Specialists](working-with-devops-agent-specialists-index.md).

## Next steps
<a name="next-steps"></a>
+ [Creating a custom agent](custom-agents-creating-a-custom-agent.md) – Define your first custom agent with a system prompt, tools, skills, and memory stores.
+ [Executing custom agents](custom-agents-executing-custom-agents.md) – Run agents on demand or set up scheduled triggers, in the console or with the AWS SDK and AWS CloudFormation.
+ [Managing custom agents](custom-agents-managing-custom-agents.md) – Edit, disable, or delete custom agents and view invocation history.
+ [Custom agent outputs](custom-agents-custom-agent-outputs.md) – Configure agents to produce artifacts and recommendations.

For more information about managing custom agents and other assets as infrastructure as code, see [Managing assets](about-aws-devops-agent-managing-assets.md).