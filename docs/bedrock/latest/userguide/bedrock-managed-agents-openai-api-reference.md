

# API reference

Base URL: `https://bedrock.<region>.amazonaws.com/openai/v1`. Sign with SigV4 for `bedrock`. Send `content-type: application/json`. Treat IDs and cursors as opaque. A path ID that's empty, contains a forward slash (`/`), or is only dots is a 400.

## Operations
<a name="bedrock-managed-agents-openai-api-reference-operations"></a>

The following table lists the BMA operations.


| Operation | Method and path | Response | 
| --- | --- | --- | 
| Create an agent | `POST /agents` | 201 agent | 
| List agents | `GET /agents` | List | 
| Get an agent | `GET /agents/{agent_id}` | Agent | 
| Update an agent | `POST /agents/{agent_id}` | Agent (partial update) | 
| Delete an agent | `DELETE /agents/{agent_id}` | `agent.deleted` | 
| Create a session | `POST /agents/sessions` | 201 session, or an event stream | 
| List sessions | `GET /agents/sessions` | List | 
| Get a session | `GET /agents/sessions/{session_id}` | Session | 
| Delete a session | `DELETE /agents/sessions/{session_id}` | `agent.session.deleted` | 
| Send events | `POST /agents/sessions/{session_id}/events` | 202, no body | 
| Stream events | `GET /agents/sessions/{session_id}/events` | `text/event-stream` | 
| List items | `GET /agents/sessions/{session_id}/items` | List | 
| List subagents | `GET /agents/sessions/{session_id}/subagents` | List | 
| Get a subagent | `GET /agents/sessions/{session_id}/subagents/{subagent_id}` | Subagent | 
| List subagent items | `GET /agents/sessions/{session_id}/subagents/{subagent_id}/items` | List | 

## Input event types
<a name="bedrock-managed-agents-openai-api-reference-input-event-types"></a>

The following table lists the input event types.


| Type | Purpose | 
| --- | --- | 
| `agent.session.input.message` | Send a user message (starts or steers a turn) | 
| `agent.session.input.cancel` | Cancel the current turn | 

## Stream event types
<a name="bedrock-managed-agents-openai-api-reference-stream-event-types"></a>

The following table lists the stream event types by group.


| Group | Event types | 
| --- | --- | 
| Session | `agent.session.created`, `agent.session.in_progress`, `agent.session.idle`, `agent.session.failed` (each carries `session`) | 
| Turn | `agent.session.turn.created`, `.in_progress`, `.completed`, `.failed`, `.cancelled` (each carries `turn`) | 
| Items | `agent.session.turn.item.added`, `agent.session.turn.item.done` | 
| Text | `agent.session.turn.content_part.added` and `.done`, `agent.session.turn.output_text.delta` and `.done` | 
| Reasoning | `agent.session.turn.reasoning_summary_part.added` and `.done`, `agent.session.turn.reasoning_summary_text.delta` and `.done` | 
| Command output | `agent.output.command_execution_output.delta` | 
| Subagents | `agent.session.subagent.created`, `.active`, `.closed` (each carries `subagent`) | 
| Errors | `error` with `code`, `message`, `param`, `type` | 

## Errors
<a name="bedrock-managed-agents-openai-api-reference-errors"></a>

Every error body is `{"error": {"code", "message", "param", "type"}}`. The following table lists common requests and the responses they return.


| Request | Response | 
| --- | --- | 
| A field the API doesn't have, such as `agent.temperature` | 400 `Unknown parameter: 'agent.temperature'.` | 
| A session with no environment and no `input` | 400 `conversation-only sessions currently require initial input` | 
| No `role_arn`, and no `agent_id` naming an agent with a role | 400 `role_arn is required unless agent_id names an agent that has a role` | 
| A role that doesn't exist, trust the service, or carry the tag | 400 naming the role and what its trust policy and tags need | 
| A model ID without an inference profile prefix | 400 | 
| An image URL that isn't `data:` or `s3://` | 400 `Only non-empty inline image data URLs and S3 URLs are supported.` | 
| A JSON schema whose top level isn't an object | 400 naming `agent.text.format.schema` | 
| The `web_search` tool or an HTTP MCP server | 400 saying the feature isn't supported | 
| An unsigned request, an API key, or a signed request from an account not eligible for the preview | 401 - an ineligible account gets `not available for this account` | 
| An IAM user, root, or federated caller; a role in another account; missing permissions | 403 | 
| An `agent_id` or session ID that doesn't exist or isn't yours | 404 `no agent found` / `no managed agent session found` | 
| A conflicting session or environment operation | 400 - re-read state before retrying | 
| Request or account limits | 429 - the account is over a request quota. Retry with exponential backoff. | 
| Service or dependency failure | 500/503 - retry a 503 with exponential backoff, and honor Retry-After when present. A 500 on a create or a send may already have been accepted: list your sessions or the session's items before you retry it. | 
| Items or subagents `limit` outside 1-100 | 400 | 

A turn that fails reports its cause in the turn's `error.code`, such as `invalid_request`, `context_length_exceeded`, `rate_limit_exceeded`, or `server_error`. For a model call that Amazon Bedrock refused, `error.message` carries the Amazon Bedrock message.

Sending events can also return the following errors, each with HTTP status 400.


| Error code | What to check | 
| --- | --- | 
| `environment_connection_timeout` | The environment didn't connect in time. Check that its exec server is running and can reach the endpoint, then send the message again. | 
| `environment_connection_failed` | The environment failed to connect. Check its exec server, then send the message again. | 
| `agentcore_session_role_missing` | The session has no role to start the AgentCore Runtime session. Set `role_arn`, or name a saved agent that has a role. | 
| `agentcore_customer_role_unassumable` | BMA couldn't assume the session role to start the AgentCore Runtime session. | 
| `agentcore_activation_failed` | The AgentCore Runtime refused the activation. The message gives the status AgentCore returned. For example, a 403 means the session role needs `bedrock-agentcore:InvokeAgentRuntime` on the Runtime. | 

## Encryption configuration
<a name="bedrock-managed-agents-openai-api-reference-encryption-configuration"></a>

Your encryption configuration names the customer managed AWS KMS key your content is stored under, and the key role the service uses the key as. Without one, your content is under the service's own key. To create the key role, write the key policy, grant your callers, and set the key, see [Encrypt your data with a customer managed key](bedrock-managed-agents-openai-encryption.md).


| Route | IAM action | Resource | 
| --- | --- | --- | 
| `GET /openai/v1/bedrock/encryption_configuration` | `bedrock:GetOpenAIEncryptionConfiguration` | `arn:aws:bedrock:<region>:<account>:project/default/openai-encryption-configuration/default` | 
| `PUT /openai/v1/bedrock/encryption_configuration` | `bedrock:PutOpenAIEncryptionConfiguration` | The same | 

Both routes are SigV4 only. Any other method on the path is refused with 403. CloudTrail logs the `Get` and `Put` calls automatically as management events, which carry the provisional resource type `AWS::Bedrock::OpenAIEncryptionConfiguration`. That type isn't registered and can't be selected for data events; only `AWS::Bedrock::OpenAISession` and `AWS::Bedrock::Project` are registered.

Both routes answer the same JSON object. The following table lists its fields.


| Field | Type | Meaning | 
| --- | --- | --- | 
| `encryption_configuration_arn` | string | The configuration's own ARN, which both actions are authorized on. | 
| `project_arn` | string | The project's ARN. | 
| `kms_key_arn` | string or `null` | The key your content is wrapped by now. `null` for the service's own key. During a switch, still the old key. | 
| `role_arn` | string or `null` | The key role used with `kms_key_arn`. `null` for the service's own key. | 
| `key_switch` | object | Present only while your key switches to another key. | 

`key_switch` has these fields.


| Field | Type | Meaning | 
| --- | --- | --- | 
| `kms_key_arn` | string or `null` | The key being switched to. `null` for the service's own key. | 
| `role_arn` | string or `null` | Its key role. `null` for the service's own key. | 
| `status` | string | `in_progress` or `failed`. | 
| `failure_reason` | string | Present only when `status` is `failed`: `old_key_refused` (KMS or STS refused the old key or its role), `new_key_refused` (KMS or STS refused the new key or its role), `unavailable` (a dependency did not answer or throttled), or `internal`. | 

A configuration switching to a customer managed key:

```json
{
  "encryption_configuration_arn": "arn:aws:bedrock:us-west-2:111122223333:project/default/openai-encryption-configuration/default",
  "project_arn": "arn:aws:bedrock:us-west-2:111122223333:project/default",
  "kms_key_arn": null,
  "role_arn": null,
  "key_switch": {
    "kms_key_arn": "arn:aws:kms:us-west-2:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab",
    "role_arn": "arn:aws:iam::111122223333:role/ManagedAgentsKeyRole",
    "status": "in_progress"
  }
}
```

### GET
<a name="bedrock-managed-agents-openai-api-reference-encryption-configuration-get"></a>

Answers your configuration. During a switch it answers the key that wraps your content now, the old one, with the switch in `key_switch`.

### PUT
<a name="bedrock-managed-agents-openai-api-reference-encryption-configuration-put"></a>

The body names the key and the key role:

```json
{
  "kms_key_arn": "arn:aws:kms:us-west-2:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab",
  "role_arn": "arn:aws:iam::111122223333:role/ManagedAgentsKeyRole"
}
```
+ `kms_key_arn` is required. It is a KMS key ARN, not an alias, in your Region, or `null` for the service's own key.
+ `role_arn` is required with a key and not allowed without one. It is an IAM role in your account.
+ `encryption_configuration_arn` and `project_arn` may be sent back as a `GET` answered them, or left out. `key_switch` is ignored. So a `GET`'s answer can be put back unchanged.
+ Any other member is refused.

The answer is the configuration after the put.

### Setting and switching the key
<a name="bedrock-managed-agents-openai-api-reference-encryption-configuration-switching"></a>

Your key is set before you have a branch key of your own. A put that names another key after that switches you to it: the service rewraps your keys under the new key and answers at once, with `key_switch`. A switch reseals no content.

Set the key before your first session, and your content is under your key from the start, with no switch. Your first session makes your branch key under the key you have then.
+ Keep both keys usable until `GET` shows no `key_switch`.
+ In a switch between two customer managed keys with a new `role_arn`, the new role must be able to use the old key as well.
+ Putting what you have already changes nothing, and answers 200.
+ Putting the key a switch is moving to again resumes it, and a failed switch starts again. Put it again once the cause in `failure_reason` is fixed.
+ A put naming any other key while a switch runs or has failed is refused with 409.
+ `kms_key_arn: null` switches you from a customer managed key back to the service's own key.
+ Content stored before you had your own branch key stays under the service's own key. A switch does not reseal it.

### Checks, in order
<a name="bedrock-managed-agents-openai-api-reference-encryption-configuration-checks"></a>

A put refuses before anything is written. Each refusal has the OpenAI error shape:

```json
{"error": {"message": "...", "type": "invalid_request_error", "param": null, "code": "validation_error"}}
```

1. **IAM.** `bedrock:PutOpenAIEncryptionConfiguration` on the configuration's ARN. Refused: 403, `permission_denied_error`, `access_denied`.

1. **The body.** Refused: 400, `invalid_request_error`, `validation_error`, with one of these messages:
   + `the body: a JSON object with kms_key_arn and role_arn`
   + `kms_key_arn: the project's KMS key's ARN, or null for the service's own key`
   + `role_arn: the key role, with kms_key_arn`
   + `role_arn: only with kms_key_arn`
   + `kms_key_arn: a string or null` (or `role_arn: ...`), for a value that is not a non-empty string or `null`
   + `<member>: not a member of the configuration`
   + `encryption_configuration_arn: this project's, or leave it out` (or `project_arn: ...`)

1. **Your access to the key you use now**, when that is a customer managed key: a `kms:Decrypt` dry run as you, as every content request makes. Refused as a content request is:
   + 403, `permission_denied_error`, `access_denied`: `this project's content is encrypted with the KMS key <key ARN>, and your credentials don't allow kms:Decrypt on it`
   + 400, `invalid_request_error`, `kms_key_unusable`: `this project's KMS key <key ARN> is disabled, pending deletion, not found, or otherwise not in a state that allows kms:Decrypt`
   + 503, `server_error`, `service_unavailable`, with `Retry-After: 1`: `the project's KMS key couldn't be checked; retry`.

   Steps 4 to 6 apply only to a put that names a key.

1. **The key and role ARNs.** Refused: 400, `invalid_request_error`, `validation_error`:
   + `the KMS key: a key ARN, not an alias, in this project's Region`
   + `the role: an IAM role in this project's account`

1. **`iam:PassRole` on `role_arn`**, asked of you, with `bedrock.amazonaws.com` as `iam:PassedToService` and the configuration's ARN as `iam:AssociatedResourceArn`. Refused: 403, `permission_denied_error`, `access_denied`, with a message that names `iam:PassRole`, the role, and the `iam:PassedToService` value to allow.

1. **Your access to the key the put names**, as you: `kms:DescribeKey`, then dry runs of `kms:Decrypt` and `kms:GenerateDataKey` with the project's ARN in the encryption context. Refused:
   + 403, `permission_denied_error`, `access_denied`: `your credentials don't allow <action> on the KMS key <key ARN>. Whoever uses a project on a customer managed key needs kms:DescribeKey on it, and kms:Decrypt and kms:GenerateDataKey with the project's encryption context`. `<action>` is the one KMS refused.
   + 400, `invalid_request_error`, `kms_key_unusable`: `the KMS key <key ARN> is disabled, pending deletion, not found, or not a symmetric encryption key`
   + 503, `server_error`, `service_unavailable`, with `Retry-After: 1`: `the KMS key couldn't be checked; retry`

1. **The state.** Refused: 409, `invalid_request_error`, `conflict`:
   + `the project's key is switching to another key; wait for it to finish, or put that key again`
   + `the project's key is being set up; try again in a few minutes`, while your first session is making its key
   + `the project's encryption configuration changed; read it and try again`, when another put landed first. This one can also come after step 8, when the configuration is written.
   + `the project already has content, and its key can't change`, where switching is not available
   + `the project's encryption configuration can't be changed`

1. **The key role's use of the key.** The service assumes the role and checks, as the role, `kms:DescribeKey` and dry runs of `GenerateDataKeyWithoutPlaintext`, `ReEncrypt` from and to the key, and `Decrypt`, each with the project's ARN in the encryption context (`aws:bedrock:arn`). For a switch it also dry runs `kms:Encrypt` with the encryption context of each kind of item the switch wraps. Refused: 400, `invalid_request_error`, `validation_error`:
   + `The role named in this project's encryption configuration can't be assumed or can't use the KMS key.` The role does not trust the service, lacks the `ManagedAgentsKeyRole` tag, or the key policy refuses it one of the operations. In a switch between two customer managed keys with a new role, also when the new role can't use the old key.
   + `This project's KMS key is disabled, pending deletion, not found, or not a symmetric encryption key.`

A get or put the service can't complete answers 503, `server_error`, `service_unavailable`, with `Retry-After: 1` and `The project's encryption configuration is unavailable. Please try again.`