

# Split work across subagents

With subagents, an agent can split independent tasks among agents that work in parallel, each with its own context, and combine their results. Turn them on with `multi_agent`:

```json
"agent": {
  "model": "us.openai.gpt-5.4",
  "instructions": "...",
  "multi_agent": {"enabled": true, "max_concurrent_subagents": 8}
}
```

The following table lists the subagent operations.


| Operation | Request | 
| --- | --- | 
| List subagents | `GET /openai/v1/agents/sessions/{session_id}/subagents` | 
| Get a subagent | `GET /openai/v1/agents/sessions/{session_id}/subagents/{subagent_id}` | 
| List a subagent's items | `GET /openai/v1/agents/sessions/{session_id}/subagents/{subagent_id}/items` | 

The subagent routes are authorized on the parent session's ARN. A subagent is a child of the session's own agent, not another saved agent. A subagent resource has `id`, `session_id`, `parent_agent_id`, `name`, `instructions`, `status` (`active` or `closed`), `opened_at`, and `closed_at`. Its items have the same shape as session items. The event stream reports `agent.session.subagent.created`, `.active`, and `.closed`.

## Design guidance
<a name="bedrock-managed-agents-openai-subagents-design-guidance"></a>

A coordinator and its subagents share instructions and a workspace, but not their findings. Two patterns help, both shown in the contract-review example:
+ **Keep coordinator-only steps out of instructions.** Every subagent runs with the session agent's instructions, so anything only the coordinator should do belongs in its task message.
+ **Have subagents write results to files.** A subagent's final answer reaches the coordinator when the subagent finishes. For results that are long, or that several subagents produce in parallel, have each subagent also write its answer to a file in the shared workspace, and have the coordinator read those files.