

# Run an agent on Amazon Bedrock AgentCore Runtime

On AgentCore Runtime, each session gets its own container that runs the exec server. BMA activates it when you send the first message, so you don't attach an exec server yourself.

## Step 1: Deploy a Runtime
<a name="bedrock-managed-agents-openai-agentcore-runtime-step-1-deploy-a-runtime"></a>

The agentcore-runtime example builds the shared examples image (ARM64). It deploys a stack with the Runtime, its execution role, and a policy so the session role can invoke it:

```bash
cd agentcore-runtime
./setup.sh "$CODEX_ARM64"
RUNTIME_ARN=$(aws cloudformation describe-stacks --stack-name bma-agentcore-runtime \
  --query "Stacks[0].Outputs[?OutputKey=='RuntimeArn'].OutputValue" --output text)
```

To create your own AgentCore Runtime instead of the example stack, build its image from the examples' `common/Dockerfile`. Give it the execution role described in [Manage files, storage, and the Runtime lifecycle](bedrock-managed-agents-openai-files-storage.md). Also give the session role `bedrock-agentcore:InvokeAgentRuntime` and `bedrock-agentcore:StopRuntimeSession` on the Runtime and its `runtime-endpoint/*` ARNs ([Set up permissions and prerequisites, Step 1](bedrock-managed-agents-openai-prerequisites.md#bedrock-managed-agents-openai-prerequisites-step-1-create-the-session-role)).

## Step 2: Create a session
<a name="bedrock-managed-agents-openai-agentcore-runtime-step-2-create-a-session"></a>

```bash
SESSION_ID=$(bma POST agents/sessions -d '{
  "role_arn": "'"$SESSION_ROLE_ARN"'",
  "agent": {"model": "us.openai.gpt-5.4",
            "instructions": "Use the workspace tools to complete the user'"'"'s task."},
  "environment": {"type": "aws_bedrock_agentcore",
                  "runtime_arn": "'"$RUNTIME_ARN"'",
                  "runtime_qualifier": "DEFAULT",
                  "workspace_directory": "/mnt/workspace",
                  "capability_directories": ["/opt/bma/skills/agentcore-runtime"]}
}' | jq -r .id)
```

## Step 3: Watch the session
<a name="bedrock-managed-agents-openai-agentcore-runtime-step-3-watch-the-session"></a>

In a second terminal, set up the same shell and open the event stream before you send work:

```bash
bma GET "agents/sessions/${SESSION_ID}/events" -N -H "accept: text/event-stream"
```

## Step 4: Send a message
<a name="bedrock-managed-agents-openai-agentcore-runtime-step-4-send-a-message"></a>

```bash
bma POST "agents/sessions/${SESSION_ID}/events" -d '{
  "events": [{"type": "agent.session.input.message",
              "input": [{"role": "user",
                         "content": [{"type": "input_text", "text": "Run uname -a and tell me what it says."}]}]}]
}'
```

The first message can take several seconds while the Runtime session starts. The response acknowledges the message; it doesn't wait for the turn. The stream shows text deltas, the command execution, and then `agent.session.turn.completed`.

## Step 5: Read the result
<a name="bedrock-managed-agents-openai-agentcore-runtime-step-5-read-the-result"></a>

```bash
bma GET "agents/sessions/${SESSION_ID}/items?order=asc&limit=100" \
  | jq -r '.data[] | [.type, (.command // ""), (.exit_code // "" | tostring)] | @tsv'
```

When the session returns to idle, the turn has ended. To confirm the task succeeded, check the command exit codes in the items and read the agent's last message.

## Step 6: Delete the session
<a name="bedrock-managed-agents-openai-agentcore-runtime-step-6-delete-the-session"></a>

```bash
bma DELETE "agents/sessions/${SESSION_ID}"
```

Deleting the session also ends its AgentCore Runtime session. The Runtime and the example stack aren't deleted. Delete them when you're finished ([Clean up resources](bedrock-managed-agents-openai-cleanup.md)).