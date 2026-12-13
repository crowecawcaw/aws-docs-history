

# Migrate from the bedrock-mantle endpoint

Starting on December 1, 2026, BMA has a new endpoint on Amazon Bedrock, with the `bedrock` IAM namespace. New capabilities are added to the new endpoint only. Move your applications to it as soon as possible. Paths and request bodies are the same, so most clients change only their endpoint, signing service, IAM policies, and model IDs. Sessions, items, and environments created on `bedrock-mantle` aren't available on the new endpoint. Follow the checklist in this section to migrate.

The following table lists what changes between the two endpoints.


|  | bedrock-mantle | bedrock | 
| --- | --- | --- | 
| Endpoint | `https://bedrock-mantle.<region>.api.aws/openai/v1` | `https://bedrock.<region>.amazonaws.com/openai/v1` | 
| SigV4 signing service | `bedrock-mantle` | `bedrock` | 
| Authentication | SigV4 or an Amazon Bedrock API key | SigV4 from an IAM role session only | 
| IAM actions | `bedrock-mantle:<Operation>` on the project | `bedrock:<Verb>OpenAI<Noun>` on the project, session, agent, or environment | 
| Session role trust | `bedrock-mantle.amazonaws.com` | `bedrock.amazonaws.com` with `aws:SourceAccount` and `aws:SourceArn` | 
| Session role tag | Not required | `ManagedAgentsExecutionRole=enabled` | 
| Session role permissions | `bedrock-mantle:CreateInference` | `bedrock:InvokeModel`, plus `bedrock-agentcore:InvokeAgentRuntime` and `bedrock-agentcore:StopRuntimeSession`, `bedrock-agentcore:InvokeGateway`, and `s3:GetObject` as the session uses them ([Step 1: Create the session role](bedrock-managed-agents-openai-prerequisites.md#bedrock-managed-agents-openai-prerequisites-step-1-create-the-session-role)) | 
| `iam:PassedToService` | `bedrock-mantle.amazonaws.com` | `bedrock.amazonaws.com` | 
| Model IDs | `openai.gpt-5.4` | `us.openai.gpt-5.4` or `global.openai.gpt-5.4` | 
| Existing sessions | Not applicable | Not carried over. Create new sessions on the new endpoint. | 

## Checklist
<a name="bedrock-managed-agents-openai-migrate-checklist"></a>

1. Change the endpoint and signing service in your client and in any `codex exec-server` you run.

1. Call with an IAM role session, signed with SigV4.

1. Replace `bedrock-mantle:*` actions with `bedrock:*OpenAI*` actions, on the session and environment ARNs as well as the project. To use saved agents, add the agent actions on `project/default/openai-agent/*`, with the inference profiles and gateways the agents use.

1. Change `iam:PassRole` conditions to `bedrock.amazonaws.com` and the session ARN.

1. Update the session role: trust, tag, and model permissions.

1. Update an AgentCore Runtime's execution role to the new environment actions. A Runtime image that hard-codes `--remote` or `--aws-service bedrock-mantle` must change.

1. Name models by inference profile.

1. Create new sessions on the new endpoint.

1. Review what's new on the Amazon Bedrock endpoint, such as saved agents, subagents, image input and structured output, and AgentCore Gateway tools. For more details, see [Create and reuse saved agents](bedrock-managed-agents-openai-saved-agents.md), [Split work across subagents](bedrock-managed-agents-openai-subagents.md), [Send images and get structured output](bedrock-managed-agents-openai-inputs-outputs.md), and [Add tools and skills](bedrock-managed-agents-openai-skills-tools.md).