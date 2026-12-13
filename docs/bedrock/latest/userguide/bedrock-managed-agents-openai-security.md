

# Security and IAM

A session involves three identities: the caller, the session role that BMA assumes, and the identity of the execution environment. Use separate roles and give each only what it needs.

## Sign requests
<a name="bedrock-managed-agents-openai-security-sign-requests"></a>

Sign every request with SigV4 for the service `bedrock` and the endpoint's Region, using IAM role credentials. Include the session token for temporary credentials. BMA refuses Amazon Bedrock API keys with 401, and a signed request from an account that isn't eligible for the preview returns 401 with `not available for this account`. It also refuses requests signed by an IAM user, the root user, or a federated user, with 403.

## Actions and resources
<a name="bedrock-managed-agents-openai-security-actions-and-resources"></a>

The following table lists each route, its IAM action, and the resource it's authorized on.


| Route | Action | Resource | 
| --- | --- | --- | 
| `POST /agents/sessions` | `bedrock:CreateOpenAISession` | `openai-session/*`, plus the agent, inference profile, and gateways when a saved agent or override names them | 
| `GET /agents/sessions` | `bedrock:ListOpenAISessions` | project | 
| `GET /agents/sessions/{id}` | `bedrock:GetOpenAISession` | session | 
| `DELETE /agents/sessions/{id}` | `bedrock:DeleteOpenAISession` | session | 
| `GET /agents/sessions/{id}/events` | `bedrock:GetOpenAISessionEventsWithResponseStream` | session | 
| `POST /agents/sessions/{id}/events` | `bedrock:SendOpenAISessionEvents` | session | 
| `GET /agents/sessions/{id}/items` | `bedrock:GetOpenAISessionItems` | session | 
| `GET .../subagents` | `bedrock:GetOpenAISessionSubagents` | session | 
| `GET .../subagents/{subagent_id}` | `bedrock:GetOpenAISessionSubagent` | session | 
| `GET .../subagents/{subagent_id}/items` | `bedrock:GetOpenAISessionSubagentItems` | session | 
| `POST /agents` | `bedrock:CreateOpenAIAgent` | agent (`openai-agent/*`), plus inference profile and gateways | 
| `GET /agents` | `bedrock:ListOpenAIAgents` | project | 
| `GET /agents/{agent_id}` | `bedrock:GetOpenAIAgent` | agent | 
| `POST /agents/{agent_id}` | `bedrock:UpdateOpenAIAgent` | agent, plus any new inference profile and gateways | 
| `DELETE /agents/{agent_id}` | `bedrock:DeleteOpenAIAgent` | agent | 
| `POST /cloud/environment/{id}/direct/register` | `bedrock:RegisterOpenAIEnvironment` | environment | 
| `GET /cloud/environment/{id}/connect` | `bedrock:CreateOpenAIEnvironmentConnection` | environment | 

The following table lists each resource type and its ARN.


| Resource | ARN | 
| --- | --- | 
| project | `arn:aws:bedrock:<region>:<account>:project/default` | 
| session | `arn:aws:bedrock:<region>:<account>:project/default/openai-session/<session-id>` | 
| agent | `arn:aws:bedrock:<region>:<account>:project/default/openai-agent/<agent-id>` | 
| environment | `arn:aws:bedrock:<region>:<account>:project/default/openai-environment/<environment-id>` | 

Every ARN uses the account's `default` project. Lists are authorized on `project/default`. Creates are authorized on the new resource, with `*` as its ID (`project/default/openai-session/*` or `project/default/openai-agent/*`). A grant on `project/default` alone doesn't allow creating sessions or agents.

Grant actions on `project/default/openai-session/*`, `project/default/openai-agent/*`, and `project/default/openai-environment/*` (for exec server roles), or on `project/default/*`. An agent or session in another account returns 404.

Creating or updating a saved agent is also authorized on the model's inference profile ARN and each gateway ARN the agent uses. A session that overrides a saved agent's model or tools is authorized on those ARNs too. A session with an inline agent isn't checked against them.

## Condition keys
<a name="bedrock-managed-agents-openai-security-condition-keys"></a>

`bedrock:OpenAIAgentsOverrideModel`, `bedrock:OpenAIAgentsOverrideInstructions`, `bedrock:OpenAIAgentsOverrideTools`, and `bedrock:OpenAIAgentsOverrideMultiAgent` (Bool) say which of a saved agent's fields a session changes. For more information, see [Create and reuse saved agents](bedrock-managed-agents-openai-saved-agents.md).

## Passing the session role
<a name="bedrock-managed-agents-openai-security-passing-the-session-role"></a>

`iam:PassRole` on the session role is required when a session or agent names a role. Use `iam:PassedToService` = `bedrock.amazonaws.com` and `iam:AssociatedResourceArn` = the new session's or agent's ARN. A session that inherits a saved agent's role doesn't need it.

**Important**  
**No per-user isolation in the preview.** Access is decided by IAM, not by individual users. Anyone who can call the BMA API in your account and Region, with permissions on its sessions and agents, can see, use, and delete every session and saved agent there. This includes sessions and agents that someone else created. Give access only to people and applications that may fully access each other's sessions and agents.

## Shared responsibility
<a name="bedrock-managed-agents-openai-security-shared-responsibility"></a>

AWS operates the API, the agent loop, session storage, and model inference. You are responsible for your session role, your execution environments and what they can reach, your tools and their authorization, your data stores, and what you allow the agent to do.

## Protect the execution environment
<a name="bedrock-managed-agents-openai-security-protect-the-execution-environment"></a>
+ Commands and MCP tools run with the access of the execution environment. Use a dedicated workspace and a restricted operating-system identity.
+ Self-hosted: run the exec server in a container that mounts nothing from your home directory, or as a separate OS user. Never mount `~/.aws`. Sign its connection with a role that may only register and connect.
+ On Amazon EC2, require IMDSv2 with a hop limit of 1 so containers can't get the instance role's credentials, and restrict outbound network access.
+ Treat instructions from documents, websites, and tool responses as untrusted input. For actions with external effects, enforce authorization and human review in your application or tool.
+ Don't put credentials in instructions, MCP environment values, or logs.

## What a command can do on AgentCore Runtime
<a name="bedrock-managed-agents-openai-security-what-a-command-can-do-on-agentcore-runtime"></a>

Two things are true of every command on an AgentCore Runtime, whatever the agent's instructions say:
+ **It can get the Runtime role's credentials.** The Runtime's metadata service gives temporary credentials for the Runtime's execution role to any code in the container. A command, and any program it starts, can read them and use every permission the role has. The credentials stay valid until they expire, also after you delete the session.
+ **In public network mode, it can connect to any host on the internet.** A command can send what it reads, including the role's credentials and the session's files, to any host.

Text that steers the model can run commands that use the role's permissions. This includes instructions hidden in a web page or a file the agent reads. Keep the limits outside the container:
+ **Keep credentials the agent shouldn't hold out of the container.** Put calls that need credentials behind an AgentCore Gateway and give the agent the gateway as an MCP tool. BMA calls the gateway as the session role, and the credentials stay with the gateway's targets.
+ **Give the Runtime's execution role only what your agents' commands need** – `bedrock:RegisterOpenAIEnvironment` and `bedrock:CreateOpenAIEnvironmentConnection`, image and log access, and no IAM, network, or firewall write permissions. Use a separate Runtime and role for agents that need different permissions or read content you trust to different degrees.
+ **Limit where the container can connect.** Create the Runtime in VPC network mode, in subnets whose route tables, security groups, and firewall rules allow only the hosts you need. The exec server must still reach the BMA endpoint.
+ **Grant `bedrock-agentcore:InvokeAgentRuntime` on a session's Runtime to the session role only.** BMA invokes the Runtime as the session role. Anyone else you grant it to can reach a session's container by its session ID, which isn't a secret.

## Monitor API activity with AWS CloudTrail
<a name="bedrock-managed-agents-openai-security-monitor-api-activity-with-aws-cloudtrail"></a>

AWS CloudTrail records calls to the BMA API as Amazon Bedrock events, with the IAM action as the event name, such as CreateOpenAISession. Management events are logged automatically. Sending events, and reading a session's items, events, and subagents, are data events: to log them, add an advanced event selector for the `AWS::Bedrock::OpenAISession` resource type, and CloudTrail data-event charges apply. CloudTrail records name the resource types `AWS::Bedrock::Project` and `AWS::Bedrock::OpenAISession`.

To follow a session's work, stream its events or list its items ([Run and manage sessions](bedrock-managed-agents-openai-sessions.md)). Model usage appears in Amazon Bedrock's model invocation metrics and on your bill.

## Data protection
<a name="bedrock-managed-agents-openai-security-data-protection"></a>

BMA keeps what it needs to run a session: its conversation items and events. They're stored in Amazon Bedrock in the session's Region until you delete the session. By default, BMA encrypts this stored content at rest with an AWS owned key. You can instead encrypt it with a customer managed AWS KMS key in your account; see [Encrypt your data with a customer managed key](bedrock-managed-agents-openai-encryption.md).

**Model inference follows your account's data retention mode.** BMA calls the model as your session role, so inference follows your account's Amazon Bedrock data retention settings, the same as direct Amazon Bedrock calls. Session items and events are kept as session data even when inference keeps nothing.

**Nothing is shared with OpenAI.** BMA calls the OpenAI models hosted on Amazon Bedrock; it doesn't send your session data to OpenAI.

**Model calls follow the inference profile's geography.** A `us.` model ID is served in US Regions, and a `global.` model ID can be served in any commercial Region.

Deleting a session makes it inaccessible immediately. Erasure of its data begins at 28 days and completes within 31 days. Files your tools write stay where they wrote them, in your Runtime's storage, your machine, your S3 buckets, or systems the agent changed. Keep credentials out of instructions, messages, and MCP configuration: the service stores them, and the model sees the instructions and messages.