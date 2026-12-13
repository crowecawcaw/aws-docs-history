

# Run an agent with self-hosted compute

When using self-hosted compute, the session's commands run on a machine or container that you manage. Unlike AgentCore Runtime, you start the exec server yourself: `codex exec-server` connects out to BMA, which then sends it each command.

## Step 1: Create the session
<a name="bedrock-managed-agents-openai-self-hosted-step-1-create-the-session"></a>

```bash
mkdir -p ~/bma-workspace
SESSION=$(bma POST agents/sessions -d '{
  "role_arn": "'"$SESSION_ROLE_ARN"'",
  "agent": {"model": "us.openai.gpt-5.4"},
  "environment": {"type": "self_hosted",
                  "workspace_directory": "'"$HOME"'/bma-workspace"}
}')
SESSION_ID=$(echo "$SESSION" | jq -r .id)
ENVIRONMENT_ID=$(echo "$SESSION" | jq -r .environment.id)
```

## Step 2: Start the exec server
<a name="bedrock-managed-agents-openai-self-hosted-step-2-start-the-exec-server"></a>

In a second terminal, with a profile for a role that can register and connect the environment:

```bash
codex exec-server \
  --remote https://bedrock.us-west-2.amazonaws.com/openai/v1 \
  --environment-id "$ENVIRONMENT_ID" \
  --remote-transport direct \
  --aws-sigv4 --aws-service bedrock --aws-region us-west-2
```

Leave it running. Its log reports when the connection is established. Start the exec server before you send the first message.

## Step 3: Send work and read the result
<a name="bedrock-managed-agents-openai-self-hosted-step-3-send-work-and-read-the-result"></a>

Send messages and read items as in [Run an agent on Amazon Bedrock AgentCore Runtime](bedrock-managed-agents-openai-agentcore-runtime.md), Steps 4-5. When you finish, delete the session and stop the exec server with Ctrl-C. Files in the workspace stay on your machine.

**Important**  
The exec server runs each command as the operating-system user that started it, with no sandbox. A command can read that user's files and credentials and reach its network. For anything beyond a trial, run it in a container or as a separate OS user. That user's home directory should hold nothing you wouldn't give the model. Sign its connection with a role that may only register and connect. For more information, see [Security and IAM](bedrock-managed-agents-openai-security.md).