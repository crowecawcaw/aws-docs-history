

# Send requests through a gateway

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

A gateway only governs requests that name it in the URL path. This page covers the endpoint and paths a gateway serves, how to authenticate, and how to name models. The response headers report the gateway's decision. For client setup, see [Connect a coding tool to a Bedrock gateway](gateway-coding-tools.md).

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
| Retrieve a stored response | GET /gateway/<gatewayId>/openai/v1/responses/{response\_id} | OpenAI Responses API | 
| Delete a stored response | DELETE /gateway/<gatewayId>/openai/v1/responses/{response\_id} | OpenAI Responses API | 
| Chat Completions | POST /gateway/<gatewayId>/openai/v1/chat/completions | OpenAI Chat Completions API | 
| Messages | POST /gateway/<gatewayId>/anthropic/v1/messages | Anthropic Messages API. Send the anthropic-version header, for example anthropic-version: 2023-06-01. | 
| List models (OpenAI format) | GET /gateway/<gatewayId>/openai/v1/models | OpenAI model list, or the Codex model catalog when the request carries a client\_version query parameter | 
| List models (Anthropic format) | GET /gateway/<gatewayId>/anthropic/v1/models | Anthropic model list | 

When you configure multiple clients to use the same gateway, use the same Region and gateway ID in each client. Choose the base URL for the API the client calls. The client appends the operation path when it sends a request.
+ In Cursor, set the OpenAI base URL to `https://bedrock-runtime.<region>.amazonaws.com/gateway/<gatewayId>/openai/v1`. Cursor appends `/chat/completions` for Chat Completions or `/responses` for Responses.
+ In Claude Code, set `ANTHROPIC_BASE_URL` to `https://bedrock-runtime.<region>.amazonaws.com/gateway/<gatewayId>/anthropic`. Claude Code appends `/v1/messages` for Messages requests.

Any other path under `/gateway/<gatewayId>/` is refused with `400 validation_error` and the message "No API is served under a gateway on this path." This includes Messages token counting (`/v1/messages/count_tokens`), Responses compaction (`/responses/compact`), single-model lookups (`/v1/models/{id}`), embeddings, and image generation. The model listing paths accept only `GET`.

The path is checked first, before the gateway is looked up and before any credential is checked. A request on an unserved path is refused with that `400` whatever credential it carries, and even when the gateway ID names a gateway that no longer exists. So a client pointed at the wrong base URL never reaches the `401` that would report a credential problem, and a request that is wrong in both ways reports only the path. Correct the path first, then read the next error.

The following aren't supported through a gateway:
+ **Background requests.** A Responses request with `"background": true` is refused with `400 validation_error`.
+ **Application inference profiles.** A request that names an application inference profile ARN is refused with `400 validation_error`.

### Request and response bodies
<a name="gateway-send-requests-bodies"></a>

A gateway doesn't reshape requests or responses. Bodies use the format of the API you call. Streaming (`"stream": true`) works on all three inference APIs and returns the provider's own server-sent events.

A model is served only on the APIs it supports in Amazon Bedrock. Use Messages for Anthropic Claude models and Responses or Chat Completions for OpenAI models. An unsupported model and API combination returns HTTP 400. A gateway refusal can carry `gateway_model_not_served`. For example, a GPT request on Messages can instead return an error saying the model does not support `/anthropic/v1/messages`, with no `x-amzn-gateway-refusal` header. For each model's APIs, see [API compatibility](models-api-compatibility.md).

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
+ **A system inference profile ID**, such as `us.anthropic.claude-haiku-4-5` or `global.openai.gpt-oss-120b`, or the profile's ARN. A `bedrock-runtime` provider must match the profile's `geo` and set `allow_provider_model_passthrough` to `true`. For example, a provider with `geo` set to `us` can serve the first profile. The gateway uses the matching provider for target filtering and limits.
+ **A model served by a third-party provider that the policy declares**, when that provider sets `allow_provider_model_passthrough` to `true`.

A gateway refuses the following:
+ A bare Amazon Bedrock model ID that no alias names, such as `anthropic.claude-haiku-4-5` or `gpt-5.4`, gets `400 gateway_model_not_served`. Name its inference profile, such as `us.anthropic.claude-haiku-4-5`, or ask the gateway administrator for an alias.
+ An **in-Region inference profile ID**, such as `us-east-1.anthropic.claude-haiku-4-5`, gets `404` with "The model '<name>' does not exist". A gateway serves Amazon Bedrock models only through system inference profiles, whose IDs name a geography rather than a Region, such as `us.` or `global.`.
+ An inference profile that isn't offered in the Region, or isn't available to the caller, gets `404` with "The model '<name>' does not exist". A profile ID also has to match the form the gateway serves the model under, and that form varies by model: some models are served under a dated ID such as `us.anthropic.claude-sonnet-4-5-20250929-v1:0` and others under a short one such as `us.anthropic.claude-haiku-4-5`. An ID that `ListInferenceProfiles` returns can still get `404` here, so take the IDs you send from the gateway's own model listing rather than composing them.
+ A model that the policy's target filtering removes for the caller gets `400 gateway_unroutable_request`.
+ A system inference profile ID or ARN whose `geo` matches no `bedrock-runtime` provider with passthrough enabled gets `400 gateway_model_not_served`. This happens before the model is looked up.
+ An alias gets `400 gateway_model_not_served` when any of its Amazon Bedrock targets, including a failover backup, is an inference profile that Amazon Bedrock doesn't offer your AWS account at the request's service tier. The message names the alias, not the profile. A caller whose own IAM policy denies the requested tier is a separate case: that is checked after this one, as it is on the Amazon Bedrock Runtime APIs, and answered `403 access_denied`. See `bedrock:ServiceTier` in [Identity and access management for gateways](gateway-iam.md).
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

The list is specific to the caller. It includes the policy's aliases and the inference profiles that Amazon Bedrock offers the caller for each `geo` whose provider enables passthrough, after target filtering. It never includes bare Amazon Bedrock model IDs.

The list reflects the gateway's policy, not the caller's IAM permissions, so it can include a name whose request is then refused:
+ A model the caller isn't allowed `bedrock:InvokeModel` on stays listed, and the request is refused with `403` `access_denied`.
+ Choose a listed alias whose target model supports the API you call.
+ A model whose spend limit is used up stays listed, and the request is refused with `429`.

Each API's list carries its own fields:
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

Every response to a request the gateway admitted carries `x-amzn-gateway-arn`, whether the request was then served or returned an error. When a spend or rate limit applied, the response also reports the binding limit.

Two kinds of response carry no `x-amzn-gateway-arn`:
+ **A request refused before the gateway admitted it.** This includes `gateway_not_configured`, when the gateway has no active policy version, `gateway_model_not_served`, when the gateway serves no model with that name, a path the gateway doesn't serve, and a request body the route rejects. These responses still carry `x-amzn-gateway-refusal` where a refusal code applies. To tell which gateway refused the request, read the gateway ID from the request path.
+ **A caller who isn't shown the limit.** A caller from another AWS account sees the gateway and its limit only for limits grouped by an identity label. Otherwise the response carries no gateway ARN, and a refusal carries only `retry-after` and `x-should-retry`.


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
+ **Provider routing:** `x-amzn-gateway-provider` names the provider that answered the request. It goes only to callers in the gateway owner's account, and only when a circuit breaker moved or probed the request, a `stay` rule moved it, or a failover backup served it. A request that its primary provider answered with none of those in play carries no provider header, so don't use the header to confirm that failover happened. Use the `GatewayFailovers` metric for that. `x-amzn-gateway-circuit` is `open` or `probe` when a circuit breaker affected the request, and goes to every caller.
+ **Third-party providers:** `x-amzn-gateway-provider-request-id` is the provider's own request ID. The provider's `x-ratelimit-*` headers are passed through.
+ **Anthropic route:** `anthropic-ratelimit-unified-*` headers that mirror the binding limit.
+ **Codex:** `x-codex-primary-used-percent`, `x-codex-primary-window-minutes`, and `x-codex-primary-reset-at`, for requests that Codex sends.

Browser clients can read the gateway report's headers, the retry and circuit breaker headers, and `x-amzn-gateway-refusal`. Those are the ones CORS exposes. A provider's own headers, such as `x-amzn-gateway-provider-request-id` and the `x-ratelimit-*` headers passed through from a third-party provider, aren't exposed, so read them from a server-side client rather than a browser.

For a full description of refusals, see [Troubleshoot gateway errors](gateway-troubleshooting.md).