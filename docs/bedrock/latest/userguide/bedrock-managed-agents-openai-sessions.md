

# Run and manage sessions

A session is one conversation with one agent. Use one session for a related sequence of tasks, and delete it when you no longer need it.

## Create a session
<a name="bedrock-managed-agents-openai-sessions-create-a-session"></a>

The following table describes the fields you can set when you create a session.


| Field | Required | Description | 
| --- | --- | --- | 
| `agent` | Yes, unless `agent_id` is given | An inline agent: `model`, `instructions`, `reasoning`, `text`, `service_tier`, `tools`, `multi_agent`. With `agent_id`, the fields it sets override the saved agent for this session. | 
| `agent_id` | No | A saved agent. The session copies its configuration. | 
| `role_arn` | Yes, unless `agent_id` names an agent with a role | The session role, in the caller's account. Naming it needs `iam:PassRole`. | 
| `environment` | Yes | `none`; `self_hosted` with `workspace_directory`; or `aws_bedrock_agentcore` with `runtime_arn`, `runtime_qualifier` (default `DEFAULT`), and `workspace_directory`. Executable types accept `capability_directories` (up to 32 absolute, unique paths). | 
| `input` | Yes, for `environment.type` `none` | Initial input: a string (one user text message) or an array of input messages. | 
| `stream` | No | Default `false`. With `true`, the response is an event stream that ends on `agent.session.idle` or `agent.session.failed`. | 

The response is 201 with the session. Validation is strict: an unknown field, an unknown type, or an out-of-range value returns 400 with a message that names the field. For example, sending `agent.temperature`, which isn't an agent setting, returns `Unknown parameter: 'agent.temperature'`. To change a session's tools, role, model, or capability directories, create a new session.

Set these model settings in the `agent` object when you create a session, or on a saved agent.


| Agent setting | Values | 
| --- | --- | 
| `reasoning.effort` | `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max` | 
| `reasoning.summary` | `auto`, `concise`, `detailed`. Summaries stream as events. | 
| `text.verbosity` | `low`, `medium`, `high` | 
| `text.format` | `{"type": "text"}` or a JSON schema ([Send images and get structured output](bedrock-managed-agents-openai-inputs-outputs.md)) | 
| `service_tier` | `auto`, `default`, `fast`, `flex`, `priority` | 

For example:

```json
{
  "role_arn": "arn:aws:iam::111122223333:role/BedrockManagedAgentsSessionRole",
  "agent": {
    "model": "us.openai.gpt-5.4",
    "reasoning": {"effort": "high", "summary": "auto"},
    "text": {"verbosity": "low"},
    "service_tier": "flex"
  },
  "environment": {"type": "none"},
  "input": "Name three AWS Regions in the US."
}
```

With `agent_id`, the settings you include override the saved agent's settings for this session only.

## Session status
<a name="bedrock-managed-agents-openai-sessions-session-status"></a>

A session's `status` field reports what it's doing. Read it with `GET /openai/v1/agents/sessions/{session_id}`, or follow the `agent.session.*` events on the event stream.


| Status | Meaning | 
| --- | --- | 
| `idle` | No turn is running. | 
| `in_progress` | A turn is running. | 
| `failed` | The session failed. Inspect `error`. | 

```bash
bma GET "agents/sessions/${SESSION_ID}" | jq .status
```

A turn ends with `agent.session.turn.completed`, `agent.session.turn.failed`, or `agent.session.turn.cancelled`, and the session reports `agent.session.idle` or `agent.session.failed`. An idle session isn't proof that the task worked: check command exit codes, tool results, and the agent's last message.

**Note**  
In the preview, a failed turn isn't recorded durably. After it, `GET` on the session shows `idle` with `error` set to `null`, and the items list holds only your input message. To detect a failed turn, open the event stream before you send work and watch for `agent.session.turn.failed` ([Stream events](#bedrock-managed-agents-openai-sessions-stream-events)).

## Send a message
<a name="bedrock-managed-agents-openai-sessions-send-a-message"></a>

```http
POST /openai/v1/agents/sessions/{session_id}/events
{
  "events": [{
    "type": "agent.session.input.message",
    "input": [{"role": "user",
               "content": [{"type": "input_text", "text": "Summarize the files in the workspace."}]}]
  }]
}
```

The response is 202 with no body: the input was accepted, not completed. A message sent while a turn is running steers that turn instead of starting a new one. If a request has several events and a later one fails, earlier ones aren't rolled back, so send one event per request when retries matter.

Sending events can return 400 with an error code that names what to fix, such as `environment_connection_timeout`, `environment_connection_failed`, `agentcore_session_role_missing`, or another `agentcore_` code. For the full list, see [API reference](bedrock-managed-agents-openai-api-reference.md).

## Cancel a turn
<a name="bedrock-managed-agents-openai-sessions-cancel-a-turn"></a>

```json
{"events": [{"type": "agent.session.input.cancel"}]}
```

A cancel event stops the session's current work. Cancellation doesn't undo tool actions that already completed. The session stays usable.

## Stream events
<a name="bedrock-managed-agents-openai-sessions-stream-events"></a>

`GET /openai/v1/agents/sessions/{session_id}/events` returns server-sent events (`text/event-stream`). Open the stream before you send work if you need that input's events. Parse SSE frames, tolerate event types you don't use, and reconcile with items after a disconnect. A client disconnect doesn't cancel work. For the event types, see [API reference](bedrock-managed-agents-openai-api-reference.md).

## List items
<a name="bedrock-managed-agents-openai-sessions-list-items"></a>

`GET /openai/v1/agents/sessions/{session_id}/items` returns the session's durable record. Set `limit` to 1-100 (default 20; BMA rejects values outside that range) and `order` to `asc` or `desc` (default `desc`). To page, pass the previous response's `last_id` as `after`. Each response includes `data`, `has_more`, `first_id`, and `last_id`. Items from a running turn appear only after the turn finishes, so stream events to follow it live.

Each item has a `type`, plus `id`, `turn_id`, and `status`. The other fields depend on the type.


| Item type | Key fields | 
| --- | --- | 
| `message` | `role` (`user` or `assistant`), `content` (`input_text`, `input_image`, `output_text`), `phase` (`commentary` or `final_answer`) | 
| `reasoning` | `summary` | 
| `command_execution` | `command`, `cwd`, `exit_code`, `duration_ms`, `output` | 
| `mcp_call` | `server_label`, `name`, `arguments`, `output`, `error` | 
| Subagent orchestration | BMA emits four types: `create_subagent_call`, `send_subagent_input_call`, `wait_for_subagents_call`, and `interrupt_subagent_call`. See [Split work across subagents](bedrock-managed-agents-openai-subagents.md). | 

## List, get, and delete sessions
<a name="bedrock-managed-agents-openai-sessions-list-get-and-delete-sessions"></a>
+ `GET /openai/v1/agents/sessions` accepts `limit` (BMA clamps values above the maximum), `order`, `after`, and `agent_id`.
+ `GET /openai/v1/agents/sessions/{session_id}` returns the session, including `status`, `created_at`, `last_active_at`, and `error`.
+ `DELETE /openai/v1/agents/sessions/{session_id}` returns `{id, object: "agent.session.deleted", deleted: true}` and cleans up the session's environment, including its AgentCore Runtime session. It doesn't delete your Runtime, stack, or files.

## Retries
<a name="bedrock-managed-agents-openai-sessions-retries"></a>

After an ambiguous network failure on a session create or a send, list your sessions or the session's items before retrying. That way you don't start a duplicate session or turn. Retry reads with bounded exponential backoff and jitter. For 429 responses, reduce concurrency. A 503 is safe to retry.