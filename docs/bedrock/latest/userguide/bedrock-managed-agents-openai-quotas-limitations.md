

# Quotas and limitations

## Quotas
<a name="bedrock-managed-agents-openai-quotas-limitations-quotas"></a>

Request quotas apply per account. A request over a quota returns HTTP 429; retry it with exponential backoff, for example waiting 1, 2, 4, and 8 seconds. Model capacity, token limits, and AgentCore quotas also apply.

The preview doesn't publish quota values or list them in Service Quotas. To request an increase, contact AWS Support.

## Request limits
<a name="bedrock-managed-agents-openai-quotas-limitations-request-limits"></a>

BMA checks each request against the following limits and returns HTTP 400 if a value is outside them. These limits are separate from your account's request quotas.


| Setting | Value | 
| --- | --- | 
| Item list page size | 1-100, default 20 | 
| Capability directories per environment | 32 unique absolute paths | 
| `multi_agent.max_concurrent_subagents` | A positive 32-bit integer | 
| `instructions` | 400,000 bytes, JSON-encoded | 
| Model ID | 256 characters | 
| `metadata` | At most 16 keys; keys 1-64 characters; values up to 512 characters | 

## Things to know
<a name="bedrock-managed-agents-openai-quotas-limitations-things-to-know"></a>
+ **Retries** – Creating a session and sending events aren't idempotent. Before you retry one, check whether the first request was accepted. For more information, see [Run and manage sessions](bedrock-managed-agents-openai-sessions.md).
+ **Items for a running turn** – A turn's items appear in `GET /items` after the turn finishes. To follow a turn while it runs, stream the session's events.
+ **Sessions from bedrock-mantle** – Sessions created on the `bedrock-mantle` endpoint aren't available on the Amazon Bedrock endpoint. Create new sessions after you migrate.
+ **Access control** – IAM decides who can use each session and saved agent. There's no isolation between users. For more information, see [Security and IAM](bedrock-managed-agents-openai-security.md).
+ **Streaming a session create without input** – `stream: true` without `input` is allowed only for a `self_hosted` environment.