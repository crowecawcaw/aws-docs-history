

# Create and reuse saved agents

A saved agent stores a model, instructions, tools, subagent settings, and a role. Sessions reference it with `agent_id`, so you don't repeat the configuration in every session. You can also control who may run as the agent's role.

## Create an agent
<a name="bedrock-managed-agents-openai-saved-agents-create-an-agent"></a>

```bash
AGENT_ID=$(bma POST agents -d '{
  "name": "invoice-checker",
  "model": "us.openai.gpt-5.4",
  "instructions": "Check invoices against the purchase order and report differences.",
  "role_arn": "'"$SESSION_ROLE_ARN"'"
}' | jq -r .id)
```

The following table describes the fields you can set on an agent.


| Field | Required | Description | 
| --- | --- | --- | 
| `model` | Yes | The model the agent runs, as a system (cross-Region) inference profile ID. Application inference profile ARNs aren't supported. See [Set up permissions and prerequisites](bedrock-managed-agents-openai-prerequisites.md). | 
| `name` | No | A name for the agent, up to 128 characters. | 
| `metadata` | No | Key-value metadata for the agent. | 
| `instructions` | No | The agent's instructions, up to 400,000 bytes once JSON-encoded. | 
| `reasoning`, `text`, `service_tier` | No | Model settings. See [Run and manage sessions](bedrock-managed-agents-openai-sessions.md). | 
| `tools` | No | MCP tools. See [Add tools and skills](bedrock-managed-agents-openai-skills-tools.md). A saved agent can't store STDIO `transport.env` values; use `env_vars` to name variables to inherit instead. | 
| `multi_agent` | No | Subagent settings. See [Split work across subagents](bedrock-managed-agents-openai-subagents.md). | 
| `role_arn` | No | The IAM role that sessions run as when they don't name their own. If you leave it out, each session that uses the agent must name a role. | 

The response is 201 with the agent: `object: "agent"`, `id`, the fields from the preceding table, `created_at`, and `updated_at`.

Creating an agent that names a `role_arn` needs `iam:PassRole` on that role, with `bedrock.amazonaws.com` as `iam:PassedToService` and the agent's ARN as `iam:AssociatedResourceArn`. Creating or updating an agent is also authorized on the resources it uses: the model's inference profile and each AgentCore Gateway its MCP tools name.

## Get, list, update, and delete agents
<a name="bedrock-managed-agents-openai-saved-agents-get-list-update-and-delete-agents"></a>

The following table lists the operations for managing agents.


| Operation | Request | 
| --- | --- | 
| Get an agent | `GET /openai/v1/agents/{agent_id}` | 
| List agents | `GET /openai/v1/agents` (`limit`, `order`, `after`) | 
| Update an agent | `POST /openai/v1/agents/{agent_id}` | 
| Delete an agent | `DELETE /openai/v1/agents/{agent_id}` returns `{id, object: "agent.deleted", deleted: true}` | 

An update is partial: an omitted field keeps its value, and a `null` field is cleared or reset to its default. `role_arn` can be replaced but not cleared. Delete is final. Sessions copy their agent's configuration and role when they're created, so updating or deleting an agent doesn't affect existing sessions.

## Start a session from an agent
<a name="bedrock-managed-agents-openai-saved-agents-start-a-session-from-an-agent"></a>

```bash
bma POST agents/sessions -d '{
  "agent_id": "'"$AGENT_ID"'",
  "environment": {"type": "none"},
  "input": "Check invoice INV-1042."
}'
```

A session that leaves out `role_arn` runs as the agent's role and needs no `iam:PassRole`. Who can run as the agent's role is then decided by `bedrock:CreateOpenAISession` on the agent's ARN.

## Override an agent for one session
<a name="bedrock-managed-agents-openai-saved-agents-override-an-agent-for-one-session"></a>

A session that names `agent_id` can also include an `agent` object. Its fields override the saved agent's `model`, `instructions`, `reasoning`, `text`, `service_tier`, `tools`, or `multi_agent` for that session only. Overrides don't change the stored agent. A model override is authorized on its inference profile, and a tools override on its gateways.

Four Bool condition keys let a policy refuse overrides: `bedrock:OpenAIAgentsOverrideModel`, `bedrock:OpenAIAgentsOverrideInstructions`, `bedrock:OpenAIAgentsOverrideTools`, and `bedrock:OpenAIAgentsOverrideMultiAgent`. Each is `true` when the session's `agent` object includes that field, even with `null` or the agent's own value. It's `false` when the object leaves the field out. `reasoning`, `text`, and `service_tier` have no key, so a session can change them without a separate permission. For example, this statement refuses a session that changes the agent's tools:

```json
{
  "Effect": "Deny",
  "Action": "bedrock:CreateOpenAISession",
  "Resource": "arn:aws:bedrock:us-west-2:111122223333:project/default/openai-agent/<agent-id>",
  "Condition": {"Bool": {"bedrock:OpenAIAgentsOverrideTools": "true"}}
}
```

You might want a role to run sessions only as one saved agent, unchanged and with the agent's role. To do that, grant `CreateOpenAISession` on the session prefix and on the agent with all four keys `false`, and grant no `iam:PassRole`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {"Effect": "Allow", "Action": "bedrock:CreateOpenAISession",
     "Resource": "arn:aws:bedrock:us-west-2:111122223333:project/default/openai-session/*"},
    {"Effect": "Allow", "Action": "bedrock:CreateOpenAISession",
     "Resource": "arn:aws:bedrock:us-west-2:111122223333:project/default/openai-agent/AGENT_ID",
     "Condition": {"Bool": {
       "bedrock:OpenAIAgentsOverrideInstructions": "false",
       "bedrock:OpenAIAgentsOverrideTools": "false",
       "bedrock:OpenAIAgentsOverrideMultiAgent": "false",
       "bedrock:OpenAIAgentsOverrideModel": "false"}}},
    {"Effect": "Allow",
     "Action": ["bedrock:GetOpenAISession", "bedrock:GetOpenAISessionEventsWithResponseStream",
                "bedrock:SendOpenAISessionEvents", "bedrock:GetOpenAISessionItems",
                "bedrock:DeleteOpenAISession"],
     "Resource": "arn:aws:bedrock:us-west-2:111122223333:project/default/openai-session/*"}
  ]
}
```