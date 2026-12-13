

# Send requests through a gateway

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

A gateway only governs requests that name it in the URL path. This page covers the endpoint and paths a gateway serves, how to authenticate, and how to name models. It also covers the response headers that report the gateway's decision, and how to point Claude Code and Codex at a gateway.

## How a request reaches a gateway
<a name="gateway-send-requests-path"></a>

You send governed requests to the Amazon Bedrock Runtime endpoint in the gateway's Region, with the gateway ID in the path:

```
https://bedrock-runtime.<region>.amazonaws.com/gateway/<gatewayId>/<api_namespace>/<api>
```
+ `<gatewayId>` is the gateway's ID, for example `gw_EXAMPLE1234567890abcd`. The gateway must be in the same Region as the endpoint.
+ `<api_namespace>` is `openai` for OpenAI-compatible APIs and `anthropic` for the Anthropic Messages API.
+ Only the path selects the gateway. A request to any other Amazon Bedrock route, including the `bedrock-mantle.<region>.api.aws` endpoint, is not governed by any gateway, even if it carries gateway-related headers. Creating a gateway doesn't change existing Amazon Bedrock traffic.
+ A gateway serves requests only after a policy version is active on it. A request to a gateway with no active policy is refused with `400 gateway_not_configured`.

### Supported APIs
<a name="gateway-send-requests-apis"></a>


| API | Method and path | Request and response format | 
| --- | --- | --- | 
| Responses | POST /gateway/<gatewayId>/openai/v1/responses | OpenAI Responses API | 
| Chat Completions | POST /gateway/<gatewayId>/openai/v1/chat/completions | OpenAI Chat Completions API | 
| Messages | POST /gateway/<gatewayId>/anthropic/v1/messages | Anthropic Messages API. Send the anthropic-version header, for example anthropic-version: 2023-06-01. | 
| List models (OpenAI format) | GET /gateway/<gatewayId>/openai/v1/models | OpenAI model list, or the Codex model catalog when the request carries a client\_version query parameter | 
| List models (Anthropic format) | GET /gateway/<gatewayId>/anthropic/v1/models | Anthropic model list | 

Any other path under `/gateway/<gatewayId>/` is refused with `400 validation_error` and the message "No API is served under a gateway on this path." This includes Messages token counting (`/v1/messages/count_tokens`), single-model lookups (`/v1/models/{id}`), embeddings, and image generation. The model listing paths accept only `GET`.

The following aren't supported through a gateway:
+ **Background requests.** A Responses request with `"background": true` is refused with `400 validation_error`.
+ **Application inference profiles.** A request that names an application inference profile ARN is refused with `400 validation_error`.

### Request and response bodies
<a name="gateway-send-requests-bodies"></a>

A gateway doesn't reshape requests or responses. Bodies use the format of the API you call. Streaming (`"stream": true`) works on all three inference APIs and returns the provider's own server-sent events.

There is one exception for Anthropic Messages. When a request's `anthropic-beta` header contains `advanced-tool-use-2025-11-20`, and an Amazon Bedrock model serves the request, the gateway sends Amazon Bedrock's equivalent tool search beta, `tool-search-tool-2025-10-19`.

## Authenticate requests
<a name="gateway-send-requests-auth"></a>

Each request must carry exactly one credential, of a type that the gateway's authorizer accepts. The gateway's active policy decides which types those are. For details, see [Authenticate callers to a gateway](gateway-authentication.md).


| Credential | How to send it | Accepted when | 
| --- | --- | --- | 
| AWS Signature Version 4 | Sign the request for service bedrock and the endpoint's Region. | The authorizer is AWS\_IAM with sigv4 in credential\_types. | 
| Amazon Bedrock API key | Authorization: Bearer <key> or x-api-key: <key> | The authorizer is AWS\_IAM with api\_key in credential\_types. | 
| OIDC token (JWT) from your identity provider | Authorization: Bearer <token> | The authorizer is CUSTOM\_JWT. | 

If a request carries two credentials, such as an `Authorization` header and a different `x-api-key` header, it is refused with `401` and the message "Send one credential." The only exception is the same value sent in both `Authorization: Bearer` and `x-api-key`, which is how Claude Code's `apiKeyHelper` sends a key. The gateway treats that as one credential.

### Permissions callers need
<a name="gateway-send-requests-permissions"></a>

IAM callers (SigV4 or a Amazon Bedrock API key) need the following permissions:
+ `bedrock:InvokeModel` on the gateway's ARN, `arn:aws:bedrock:<region>:<account>:gateway/<gatewayId>`.
+ `bedrock:InvokeModel` on each model the request can run on, including the inference profile and its foundation models.
+ For the Responses API, `bedrock:InvokeModel` on your own account's default project, `arn:aws:bedrock:<region>:<account>:project/default`.
+ To list models, `bedrock:ListGatewayModels` on the gateway's ARN.

Every authorization check made for a gateway request carries the `bedrock:GatewayArn` condition key. Use it to let a role call models only through a specific gateway. For example policies, and for callers in other AWS accounts, see [Identity and access management for gateways](gateway-iam.md).

## Name a model
<a name="gateway-send-requests-naming"></a>

A request names a model in its `model` field. A gateway serves Amazon Bedrock models only through system inference profiles. A request can name one of the following:
+ **An alias that the gateway's policy defines**, such as `claude-eng-default`. The gateway resolves the alias to its model. For more information, see [Route requests through a gateway](gateway-routing.md). An administrator can name an alias exactly as a Amazon Bedrock model ID, such as `openai.gpt-5.4`, so that existing callers can keep sending that ID.
+ **A system inference profile ID**, such as `us.anthropic.claude-haiku-4-5` or `global.openai.gpt-oss-120b`, or the profile's ARN. This works when the policy sets `allow_provider_model_passthrough` to `true`, which is not the default, and declares at least one `bedrock-runtime` provider. Every such provider declares a `geo`, such as `us` or `global`. A profile whose geo matches a declared provider counts as that provider for target filtering and limits. You can name a profile of another geo, but only rules and limits that apply to every provider (`"provider": "*"`) or that use no provider selector reach it.
+ **A model served by a third-party provider that the policy declares**, when passthrough is on.

A gateway refuses the following:
+ A bare Amazon Bedrock model ID that no alias names, such as `anthropic.claude-haiku-4-5` or `gpt-5.4`, gets `400 gateway_model_not_served`. Name its inference profile, such as `us.anthropic.claude-haiku-4-5`, or ask the gateway administrator for an alias.
+ An inference profile that isn't offered in the Region, or isn't available to the caller, gets `404` with "The model '<name>' does not exist".
+ A model that the policy's target filtering removes for the caller gets `400 gateway_unroutable_request`.
+ An inference profile ID or ARN sent when `allow_provider_model_passthrough` is `false`, or when the policy declares no `bedrock-runtime` provider, gets `400 gateway_model_not_served`. This happens before the model is looked up.
+ An alias gets `400 gateway_model_not_served` when any of its Amazon Bedrock targets, including a failover backup, is an inference profile that the caller can't use at the request's service tier. The message names the alias, not the profile.
+ An application inference profile ARN gets `400 validation_error`, "Application inference profiles are not supported on Gateway routes." A system inference profile ARN for another partition, Region, or account gets `400 validation_error`, "The provided model identifier is invalid."

To see the exact names a caller can use, list the gateway's models.

## List the models a gateway serves
<a name="gateway-send-requests-list-models"></a>

```bash
curl -sS --aws-sigv4 "aws:amz:us-east-1:bedrock" \
  --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
  -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
  "https://bedrock-runtime.us-east-1.amazonaws.com/gateway/gw_EXAMPLE1234567890abcd/openai/v1/models"
```

The list is specific to the caller. It includes the policy's aliases and, when passthrough is on, every inference profile the caller can use on that API after target filtering. It never includes bare Amazon Bedrock model IDs. Spend limits don't hide models: a model whose limit is used up stays listed, and requests to it are refused with `429`.
+ The Anthropic list (`/anthropic/v1/models`) includes `display_name`, `max_input_tokens`, and `max_tokens` for each model.
+ The OpenAI list (`/openai/v1/models`) includes `id`, `object`, `created`, and `owned_by`.
+ Neither list is paginated.
+ Responses carry `Cache-Control: private, no-store`.

Model listing calls count against your account's Amazon Bedrock metadata request quota, and AWS CloudTrail records them as `ListGatewayModels` data events on the gateway.

## Examples
<a name="gateway-send-requests-examples"></a>

The examples use the placeholders `gw_EXAMPLE1234567890abcd` and `us-east-1`.

**Example curl with SigV4**  

```bash
RT=https://bedrock-runtime.us-east-1.amazonaws.com
GW=gw_EXAMPLE1234567890abcd
sig() { curl -sS -i --aws-sigv4 "aws:amz:us-east-1:bedrock" \
  --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
  -H "x-amz-security-token: $AWS_SESSION_TOKEN" -H "content-type: application/json" "$@"; }

# Responses
sig -X POST "$RT/gateway/$GW/openai/v1/responses" \
  --data-binary '{"model":"us.openai.gpt-5.4","input":"Say hello."}'

# Chat Completions
sig -X POST "$RT/gateway/$GW/openai/v1/chat/completions" \
  --data-binary '{"model":"us.openai.gpt-5.4","messages":[{"role":"user","content":"Say hello."}]}'

# Messages
sig -X POST "$RT/gateway/$GW/anthropic/v1/messages" -H "anthropic-version: 2023-06-01" \
  --data-binary '{"model":"us.anthropic.claude-haiku-4-5","max_tokens":64,"messages":[{"role":"user","content":"Say hello."}]}'
```

Use `--data-binary` so that curl signs the body exactly as it sends it.

**Example Python with SigV4**  

```python
import json
import boto3
import requests
from botocore.auth import SigV4Auth
from botocore.awsrequest import AWSRequest

region = "us-east-1"
url = f"https://bedrock-runtime.{region}.amazonaws.com/gateway/gw_EXAMPLE1234567890abcd/anthropic/v1/messages"
body = json.dumps({
    "model": "us.anthropic.claude-haiku-4-5",
    "max_tokens": 64,
    "messages": [{"role": "user", "content": "Say hello."}],
})
headers = {"content-type": "application/json", "anthropic-version": "2023-06-01"}

credentials = boto3.Session().get_credentials()
request = AWSRequest(method="POST", url=url, data=body, headers=headers)
SigV4Auth(credentials, "bedrock", region).add_auth(request)

response = requests.post(url, data=body, headers=dict(request.headers))
print(response.status_code, response.json())
print({k: v for k, v in response.headers.items() if k.lower().startswith("x-amzn-gateway")})
```

**Example OpenAI SDK with a Amazon Bedrock API key**  
Use this when the gateway accepts API keys (`api_key` in the authorizer's `credential_types`). The SDK sends the key as `Authorization: Bearer`.  

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://bedrock-runtime.us-east-1.amazonaws.com/gateway/gw_EXAMPLE1234567890abcd/openai/v1",
    api_key="<your Amazon Bedrock API key>",
)

response = client.responses.create(model="us.openai.gpt-5.4", input="Say hello.")
print(response.output_text)
```

**Example Anthropic SDK with a Amazon Bedrock API key**  
The SDK sends the key as `x-api-key`. Set the base URL to the gateway's `anthropic` namespace, and the SDK appends `/v1/messages` to it.  

```python
import anthropic

client = anthropic.Anthropic(
    base_url="https://bedrock-runtime.us-east-1.amazonaws.com/gateway/gw_EXAMPLE1234567890abcd/anthropic",
    api_key="<your Amazon Bedrock API key>",
)

with client.messages.stream(
    model="us.anthropic.claude-haiku-4-5",
    max_tokens=256,
    messages=[{"role": "user", "content": "Say hello."}],
) as stream:
    for text in stream.text_stream:
        print(text, end="")
```

For a gateway with a `CUSTOM_JWT` authorizer, pass your identity provider's token as the credential instead: `api_key` for the OpenAI SDK, or `auth_token` for the Anthropic SDK, which sends `Authorization: Bearer`.

## Response headers
<a name="gateway-send-requests-headers"></a>

Every response to a request the gateway governed carries `x-amzn-gateway-arn`, whether the request was served or refused. When a spend or rate limit applied, the response also reports the binding limit.


| Header | Meaning | 
| --- | --- | 
| x-amzn-gateway-arn | The gateway that governed the request. | 
| x-amzn-gateway-limit-name | The id of the binding limit in the policy. | 
| x-amzn-gateway-limit | The limit's amount. | 
| x-amzn-gateway-limit-unit | usd or requests. | 
| x-amzn-gateway-limit-remaining | What is left. For a dollar limit, this is the balance before this request. For a request limit, it includes this request. It is never below 0. | 
| x-amzn-gateway-limit-used-percent | Percentage used, with one decimal place. 100.0 means used up. | 
| x-amzn-gateway-limit-refill | daily, monthly, windowed (other periods), or continuous. | 
| x-amzn-gateway-limit-reset-at | When the current period ends, in Unix seconds. | 
| x-amzn-gateway-refusal | On a refusal only: the refusal code, such as gateway\_spending\_limit\_exceeded. | 
| retry-after | On a limit refusal: seconds until the request can fit. For a daily limit this can be many hours. | 
| x-should-retry | false when resending right away won't help, for example when the limit's wait is more than 60 seconds. | 

Limit headers only appear for callers who are allowed to see the limit. For callers in other accounts, that means the limit's `group_by` names an identity label.

Other headers can appear, depending on the policy:
+ **Retries:** `x-amzn-gateway-retries`, `x-amzn-gateway-retries-effective`, `x-amzn-gateway-retry-reason`, and `retry-after-ms`. To lower the number of retries for a single request, send the request header `x-amzn-gateway-max-retries`. It can lower the retry count but never raise it. For more information, see [Improve reliability with retries, failover, and circuit breakers](gateway-reliability.md).
+ **Provider routing:** `x-amzn-gateway-provider` names the provider that served the request, and is shown only to callers in the gateway owner's account. `x-amzn-gateway-circuit` is `open` or `probe` when a circuit breaker affected the request.
+ **Third-party providers:** `x-amzn-gateway-provider-request-id` is the provider's own request ID. The provider's `x-ratelimit-*` headers are passed through.
+ **Anthropic route:** `anthropic-ratelimit-unified-*` headers that mirror the binding limit.
+ **Codex:** `x-codex-primary-used-percent`, `x-codex-primary-window-minutes`, and `x-codex-primary-reset-at`, for requests that Codex sends.

Browser clients can read every gateway header. They are all exposed through CORS.

For a full description of refusals, see [Troubleshoot gateway errors](gateway-troubleshooting.md).

## Use Claude Code with a gateway
<a name="gateway-send-requests-claude-code"></a>

Claude Code calls the gateway's Anthropic namespace. It adds `/v1/messages` and `/v1/models` to the base URL you give it.

Before you start, make sure of the following:
+ The gateway's authorizer accepts the credential Claude Code will send. That is either a Amazon Bedrock API key (`AWS_IAM` with `api_key`) or an OIDC token from your identity provider (`CUSTOM_JWT`).
+ The caller is allowed `bedrock:InvokeModel` and `bedrock:ListGatewayModels` on the gateway, and `bedrock:InvokeModel` on the models.
+ The policy defines aliases, or turns on passthrough, for the Claude models you want to use. Claude Code only shows model IDs that contain `claude` or `anthropic`, so name your aliases accordingly.

**To configure Claude Code**

1. List the gateway's Anthropic models and choose which ones Claude Code should use:

   ```bash
   curl -sS -H "x-api-key: $BEDROCK_API_KEY" -H "anthropic-version: 2023-06-01" \
     "https://bedrock-runtime.us-east-1.amazonaws.com/gateway/gw_EXAMPLE1234567890abcd/anthropic/v1/models"
   ```

1. Add the settings to `.claude/settings.json` in your project, or to `~/.claude/settings.json`:

   ```json
   {
     "env": {
       "ANTHROPIC_BASE_URL": "https://bedrock-runtime.us-east-1.amazonaws.com/gateway/gw_EXAMPLE1234567890abcd/anthropic",
       "ANTHROPIC_AUTH_TOKEN": "<your Amazon Bedrock API key>",
       "ANTHROPIC_MODEL": "us.anthropic.claude-sonnet-4-5",
       "ANTHROPIC_DEFAULT_OPUS_MODEL": "us.anthropic.claude-opus-4-7",
       "ANTHROPIC_DEFAULT_SONNET_MODEL": "us.anthropic.claude-sonnet-4-5",
       "ANTHROPIC_DEFAULT_HAIKU_MODEL": "us.anthropic.claude-haiku-4-5",
       "CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY": "1",
       "CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS": "1"
     }
   }
   ```

   Replace the model names with names from the list in step 1.

1. Don't set `CLAUDE_CODE_USE_BEDROCK` or any other `CLAUDE_CODE_USE_*` variable. Bedrock mode calls the Amazon Bedrock Runtime InvokeModel API, which doesn't go through a gateway.

1. Don't also set `ANTHROPIC_API_KEY`. If it holds a different value, the gateway sees two credentials and refuses the request with `401`. Run `/logout` to remove any stored Anthropic Console key.

1. Start Claude Code and send a prompt, for example `claude -p "reply with OK"`.
+ **Set every default model.** Claude Code sends some requests, including background ones, on its default models. Set `ANTHROPIC_MODEL` and the three `ANTHROPIC_DEFAULT_*_MODEL` variables to names the gateway serves. Claude Code's built-in model IDs are bare model IDs, which the gateway refuses with `400 gateway_model_not_served`.
+ **Disable experimental betas.** Without `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`, Claude Code can send `anthropic-beta` values that Amazon Bedrock models refuse with `400`.
+ **Use a token from your identity provider.** If the gateway uses a `CUSTOM_JWT` authorizer, replace `ANTHROPIC_AUTH_TOKEN` with an `apiKeyHelper` script that prints a current token from your identity provider. Set `CLAUDE_CODE_API_KEY_HELPER_TTL_MS` shorter than the token's lifetime. Claude Code sends the helper's value in both `Authorization` and `x-api-key`, which the gateway accepts as one credential.
+ **Model list caching.** Claude Code caches the model list in `~/.claude/cache/gateway-models.json` and keeps it if a later fetch fails. After the administrator changes the policy, delete that file to refresh the list.
+ **Limit refusals.** When a spend or rate limit is used up, Claude Code shows a rate-limit error. The `retry-after` value can be long for a daily limit.

## Use Codex with a gateway
<a name="gateway-send-requests-codex"></a>

Codex calls the gateway's OpenAI namespace with the Responses API. Use Codex 0.166.0 or later.

**To configure Codex**

1. Add a custom model provider to `~/.codex/config.toml`. Put the top-level `model` and `model_provider` keys before the first table:

   ```toml
   model = "<a model name the gateway lists>"
   model_provider = "bedrock-gateway"
   
   [model_providers.bedrock-gateway]
   name = "Amazon Bedrock Gateway"
   base_url = "https://bedrock-runtime.us-east-1.amazonaws.com/gateway/gw_EXAMPLE1234567890abcd/openai/v1"
   model_catalog_url = "https://bedrock-runtime.us-east-1.amazonaws.com/gateway/gw_EXAMPLE1234567890abcd/openai/v1/models"
   wire_api = "responses"
   requires_openai_auth = false
   env_key = "BEDROCK_API_KEY"
   http_headers = { "x-amzn-mantle-client-agent" = "codex" }
   ```

1. Export your Amazon Bedrock API key in the variable that `env_key` names, then start Codex:

   ```bash
   export BEDROCK_API_KEY=<your Amazon Bedrock API key>
   codex
   ```
+ **Provider ID.** Don't use a reserved provider ID such as `openai`, `amazon-bedrock`, or `ollama`.
+ **One credential.** Use either `env_key` or an `[auth]` command, not both. Don't add `x-api-key` to `http_headers`, or the gateway sees two credentials. Short-term Amazon Bedrock API keys expire, so supply them through an `[auth]` command with `refresh_interval_ms`.
+ **Model picker.** With `model_catalog_url` set, Codex's picker lists the models the gateway serves to you. It only lists models that have a Codex catalog entry. Other models that the gateway serves on the Responses API still work when you name them. Catalog changes appear within about 5 minutes. Remove any `model_catalog_json` setting, which overrides the gateway's catalog.
+ **Web search.** Set `web_search = "disabled"`. Hosted tools aren't run on third-party endpoint targets.
+ **Usage limits.** The `x-amzn-mantle-client-agent = "codex"` header makes the gateway report its binding limit to Codex in the `x-codex-primary-*` headers. When a limit is used up, Codex shows its usage-limit message.