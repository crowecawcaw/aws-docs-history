

# Run your first agents

These tutorials use curl and jq so that you can see each request. Complete [Set up permissions and prerequisites](bedrock-managed-agents-openai-prerequisites.md) first.

## Step 1: Set up a shell
<a name="bedrock-managed-agents-openai-first-agents-step-1-set-up-a-shell"></a>

Set these variables and define a `bma` helper function. Replace `{{<a profile for a role with the caller policy>}}` with your own profile name:

```bash
export AWS_PROFILE={{<a profile for a role with the caller policy>}}
export AWS_REGION=us-west-2
export BMA_ENDPOINT_URL=https://bedrock.${AWS_REGION}.amazonaws.com/openai/v1
export SESSION_ROLE_ARN=arn:aws:iam::111122223333:role/BedrockManagedAgentsSessionRole
eval "$(aws configure export-credentials --format env)"

bma() {
  local method=$1 route=$2
  shift 2
  curl -sS -X "$method" --aws-sigv4 "aws:amz:${AWS_REGION}:bedrock" \
    --user "${AWS_ACCESS_KEY_ID}:${AWS_SECRET_ACCESS_KEY}" \
    -H "x-amz-security-token: ${AWS_SESSION_TOKEN}" \
    -H "content-type: application/json" \
    "$@" "${BMA_ENDPOINT_URL}/${route}"
}
```

The exported credentials last as long as the role session. When they expire, run the `eval` line again. Don't rename `route` to `path`: in zsh, `path` is tied to `PATH`.

**Topics**
+ [Step 1: Set up a shell](#bedrock-managed-agents-openai-first-agents-step-1-set-up-a-shell)
+ [Run a conversation-only session](bedrock-managed-agents-openai-conversation-only.md)
+ [Run an agent on Amazon Bedrock AgentCore Runtime](bedrock-managed-agents-openai-agentcore-runtime.md)
+ [Run an agent with self-hosted compute](bedrock-managed-agents-openai-self-hosted.md)