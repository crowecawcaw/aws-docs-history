

# Connect

Ask the gateway owner for the Region, gateway ID, credential type, and a model name available to your application. These settings travel together. For example, the API tutorial accepts signed requests, while both quickstarts configure the gateway to accept a Amazon Bedrock API key from a coding tool.

1. **Authenticate as the application.** For an `AWS_IAM` authorizer, sign the request with SigV4 or use a Amazon Bedrock API key, according to the credential types enabled in the policy. For `CUSTOM_JWT`, send an access token issued by the configured identity provider.

1. **Discover a model.** With the application's credentials, send `GET /gateway/<gatewayId>/anthropic/v1/models` or `GET /gateway/<gatewayId>/openai/v1/models` to the Regional `bedrock-runtime` endpoint. The list reflects the caller's access. Use the returned alias or profile name exactly as it appears.

1. **Choose the API the model supports.** For Claude, set the Anthropic client's base URL to the address below. The client appends `/v1/messages`. For an OpenAI model, use a base URL ending in `/gateway/<gatewayId>/openai/v1` and call Responses or Chat Completions.

```
https://bedrock-runtime.<region>.amazonaws.com/gateway/<gatewayId>/anthropic
```

For example, if the gateway lists a Claude alias named `claude-fast`, send the following Messages body with the authenticated client. The alias lets the gateway owner change its target without changing the model name in your application.

```json
{
  "model": "claude-fast",
  "max_tokens": 32,
  "messages": [{"role": "user", "content": "Reply with OK."}]
}
```


**Connect a coding tool**  

| Client | API used in the example | Setup instructions | 
| --- | --- | --- | 
| Claude Code | Anthropic Messages | [Configure Claude Code](gateway-coding-tools.md#gateway-send-requests-claude-code) | 
| Codex | OpenAI Responses | [Configure Codex](gateway-coding-tools.md#gateway-send-requests-codex) | 
| Cursor | OpenAI Chat Completions or Responses | [Cursor setup](gateway-coding-tools.md#gateway-quickstart-agent) | 
| OpenCode | OpenAI Chat Completions | [OpenCode setup](gateway-coding-tools.md#gateway-quickstart-agent) | 
| Pi | OpenAI Chat Completions | [Pi setup](gateway-coding-tools.md#gateway-quickstart-agent) | 

**Topics**
+ [Authenticate callers to a gateway](gateway-authentication.md)
+ [Send requests through a gateway](gateway-send-requests.md)
+ [Connect a coding tool to a Bedrock gateway](gateway-coding-tools.md)