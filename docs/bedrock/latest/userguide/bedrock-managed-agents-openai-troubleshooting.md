

# Troubleshooting

## Every request returns HTTP 404
<a name="bedrock-managed-agents-openai-troubleshooting-every-request-returns-http-404"></a>

Check the Region, endpoint, and path. A 404 `no agent found` or `no managed agent session found` means the ID isn't in this account. Check that the session belongs to this Region, wasn't created on the `bedrock-mantle` endpoint, and hasn't been deleted.

## Requests return HTTP 401 or 403
<a name="bedrock-managed-agents-openai-troubleshooting-requests-return-http-401-or-403"></a>

1. Run `aws sts get-caller-identity` with the profile and confirm it's an assumed role.

1. Check that you sign for `bedrock`, not `bedrock-mantle`, with the endpoint's Region, and include the session token.

1. Confirm the caller has the BMA actions on the right resources (session ARNs, not only `project/default`).

1. Confirm the caller can pass the exact session role with `iam:PassedToService` = `bedrock.amazonaws.com`.

## Requests return HTTP 429 or 503
<a name="bedrock-managed-agents-openai-troubleshooting-requests-return-http-429-or-503"></a>

A 429 means the account is over a request quota; retry with exponential backoff. A 503 is temporary; retry with backoff and honor `Retry-After` when present. A 429 or 503 changed nothing, so it's safe to retry.

## Creating a session returns HTTP 400
<a name="bedrock-managed-agents-openai-troubleshooting-creating-a-session-returns-http-400"></a>

Read the response body; it names the field. Check the model ID prefix, the role's trust policy and tag, the environment fields, and that conversation-only sessions have `input`. BMA refuses fields copied from OpenAI's API that it doesn't support.

## A turn fails
<a name="bedrock-managed-agents-openai-troubleshooting-a-turn-fails"></a>

Read the failed event and the session's `error`. A model ID that Amazon Bedrock doesn't recognize fails the first turn with `invalid_request`. Check the session role's model permissions and model access in the Region.

## A session stays in progress
<a name="bedrock-managed-agents-openai-troubleshooting-a-session-stays-in-progress"></a>

Check whether the exec server is connected and whether a command is still running. Read the event stream and the Runtime or host logs. Cancel the turn if it should stop.

## The stream shows nothing
<a name="bedrock-managed-agents-openai-troubleshooting-the-stream-shows-nothing"></a>

The events endpoint is a live server-sent events (SSE) connection, quiet while the session is idle. Open it before you send work, read it as SSE, not as one JSON document, and use items for completed work.

If the stream never delivers anything while other calls work, something between you and the endpoint may be holding the response back. A corporate proxy that inspects TLS commonly does this. Do one of the following:
+ If your security policy allows it, ask your network team to let SSE responses from `bedrock.<region>.amazonaws.com` pass through the proxy without buffering.
+ Call the API from inside AWS, such as from a VPC.
+ List the session's items every few seconds instead of streaming.

## The exec server doesn't connect
<a name="bedrock-managed-agents-openai-troubleshooting-the-exec-server-doesnt-connect"></a>

Check that the `codex` build matches the host OS and architecture and is 0.154.0 or later. Confirm that `--remote` is the Amazon Bedrock endpoint and `--aws-service` is `bedrock`. Confirm that the environment ID came from this session and that its role has the environment actions. Check that the host allows outbound HTTPS and WebSocket traffic. Look for the connection acknowledgement in its log.

## A skill or MCP server is missing
<a name="bedrock-managed-agents-openai-troubleshooting-a-skill-or-mcp-server-is-missing"></a>

Confirm `<skill-name>/SKILL.md` exists under a configured capability directory inside the actual host or container. For STDIO MCP, check the absolute command path, arguments, `cwd`, dependencies, and `allowed_tools`. The server must speak MCP on stdout and log to stderr. On AgentCore, create a new session after deploying a changed image.

## The CloudFormation stack fails or won't delete
<a name="bedrock-managed-agents-openai-troubleshooting-the-cloudformation-stack-fails-or-wont-delete"></a>

Read the failing resource's status reason. Common causes: an existing role with the same name, a non-ARM64 `codex` build, Docker without buildx, VPC or networking quotas. During deletion, subnets and security groups can wait for service-created network interfaces to be released; don't force-detach them.

## Information to retain for support
<a name="bedrock-managed-agents-openai-troubleshooting-information-to-retain-for-support"></a>

Record the AWS Region, the approximate time in UTC, the `x-amzn-requestid` of the failing request, the session ID, the HTTP status, the model ID, and the error message. For tool problems, add the environment type, the exec server version, and its log. Remove credentials and sensitive prompt or tool data first.