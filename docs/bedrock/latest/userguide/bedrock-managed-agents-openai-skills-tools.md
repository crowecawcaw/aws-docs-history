

# Add tools and skills

Skills give an agent reusable instructions, and tools let it perform operations. BMA reads skills and runs STDIO MCP servers in your execution environment, and calls AgentCore Gateways as your session role.

## Built-in tools
<a name="bedrock-managed-agents-openai-skills-tools-built-in-tools"></a>

In a self-hosted or AgentCore Runtime environment, the agent can run shell commands and read, write, and edit files in its workspace. These tools run in your execution environment, through the `codex exec-server` process that connects it to BMA.

## Skills
<a name="bedrock-managed-agents-openai-skills-tools-skills"></a>

A skill is a directory containing a `SKILL.md` file. Place skill directories under a path listed in `environment.capability_directories` (absolute paths, at most 32). Skills are filesystem content: include them in a container image, mount them from storage such as Amazon S3 Files, or place them on a host. The skill's commands and dependencies must exist where it runs.

```text
skills/invoice-check/SKILL.md
---
name: invoice-check
description: Check an invoice's totals against its line items.
---
Run check.py with the invoice path and report any difference.
```

## STDIO MCP servers
<a name="bedrock-managed-agents-openai-skills-tools-stdio-mcp-servers"></a>

An MCP server can run in the session's execution environment over STDIO. Define it as an `mcp` tool with a `transport`:

```json
"tools": [{
  "type": "mcp",
  "server_label": "warehouse",
  "transport": {"type": "stdio", "command": "python3",
                "args": ["warehouse_mcp.py"], "cwd": "/mnt/workspace"},
  "allowed_tools": ["get_stock"]
}]
```

STDIO servers need a self-hosted or AgentCore Runtime environment. Labels must be unique and non-empty, `cwd` must be absolute, and `connection_origin` must be `environment` or omitted. Set `env` for explicit values (write-only: never returned, and not stored on saved agents) or `env_vars` to name variables to inherit. Set `required` if the session shouldn't run without the server. On AgentCore Runtime, the executable and its dependencies must be in the image. Use `allowed_tools` to expose only the tools the task needs, and validate arguments in the tool.

## MCP tools from an AgentCore Gateway
<a name="bedrock-managed-agents-openai-skills-tools-mcp-tools-from-an-agentcore-gateway"></a>

Remote tools include AWS Lambda functions, APIs, and the managed Web Search Tool. To give an agent these, put them behind an Amazon Bedrock AgentCore Gateway and name the gateway's ARN as `connector_id`:

```json
"tools": [{"type": "mcp", "server_label": "web",
           "connector_id": "arn:aws:bedrock-agentcore:us-west-2:111122223333:gateway/web-a1b2c3d4e5"}]
```

BMA calls the gateway as the session role, which needs `bedrock-agentcore:InvokeGateway`. The gateway must be in your account, and `connection_origin` must be `service` or omitted. The gateway calls its targets as its own role. Gateway tools work in any environment, including `none`. The model sees each tool as `<target>___<tool>`, for example `web___WebSearch`. Set exactly one of `connector_id` or `transport`.

## Memory across sessions
<a name="bedrock-managed-agents-openai-skills-tools-memory-across-sessions"></a>

A session keeps its conversation across turns, and the execution environment's files can act as a working area. To share data across sessions, use storage you control, such as S3 Files ([Manage files, storage, and the Runtime lifecycle](bedrock-managed-agents-openai-files-storage.md)) or a database your tools can reach.