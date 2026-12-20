

# Troubleshoot gateway errors

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

Use this page to find out why a gateway refused a request or a control plane call failed, and what to do about it. The first section explains how to read a gateway error. The reference lists every refusal code, and the last sections cover common problems.

## How to read a gateway error
<a name="gateway-troubleshooting-read"></a>

A gateway answers an error in the format of the API you called:
+ **OpenAI routes** (Responses, Chat Completions, and the OpenAI model list) return the OpenAI error body. The refusal code appears in `error.code`, and the message starts with the code:

  ```json
  {"error": {"code": "gateway_model_not_served",
             "message": "gateway_model_not_served: The gateway serves no model named 'gpt-5.4'.",
             "type": "invalid_request_error", "param": null}}
  ```
+ **The Anthropic route** (Messages and the Anthropic model list) returns the Anthropic error body. That body has no code field, so the message starts with the code instead:

  ```json
  {"type": "error", "request_id": "req_EXAMPLE",
   "error": {"type": "rate_limit_error",
             "message": "gateway_spending_limit_exceeded: The request exceeds spending limit per-user-daily of gateway arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd; retry after 2026-12-10T00:00:00Z."}}
  ```

In both cases the response also carries the code in the `x-amzn-gateway-refusal` header. **Read that header to tell a gateway refusal apart from a model's own error.** A `429` from a used-up gateway limit and a `429` from a model throttle look the same if you only read the body's `type`.

A response with `x-amzn-gateway-arn` but no `x-amzn-gateway-refusal` was governed by the gateway, and the error came from somewhere else, such as the model or your request. A response with `x-amzn-gateway-refusal` but no `x-amzn-gateway-arn` was refused before the gateway admitted it, such as `gateway_not_configured` or `gateway_model_not_served`; read the gateway ID from the request path to tell which gateway refused it. A response with no `x-amzn-gateway-*` headers at all wasn't governed by a gateway. That can mean the request used a route outside `/gateway/<gatewayId>/`, or that it failed before the gateway resolved.

The HTTP status is the same on both routes for every refusal code.

## Refusal code reference
<a name="gateway-troubleshooting-codes"></a>

### Gateway and path
<a name="gateway-troubleshooting-codes-path"></a>


| Code | Status | Meaning | What to do | 
| --- | --- | --- | --- | 
| gateway\_not\_found | 404 | No gateway with that ID exists in this Region, or it was deleted. | Check the gateway ID and the Region. A gateway is only served by the endpoint in its own Region. | 
| gateway\_not\_configured | 400 | The gateway has no active policy version. | Activate a policy version with UpdateGateway (activePolicyVersion). See [How gateway policies work](gateway-policies.md). | 
| gateway\_not\_supported | 400 | The request reached an endpoint that serves no gateways. Gateways are only served through Amazon Bedrock Runtime. | Send the request to https://bedrock-runtime.<region>.amazonaws.com/gateway/<gatewayId>/.... | 
| validation\_error | 400 | "The path names no gateway id." The path segment after /gateway/ isn't a valid gateway ID. | Use the gateway ID exactly as CreateGateway returned it: gw\_ followed by 20 lowercase characters. | 
| validation\_error | 400 | "No API is served under a gateway on this path." | Use one of the supported paths in [Send requests through a gateway](gateway-send-requests.md). Check for extra path segments, and for a method other than GET on a model listing. The path is checked before the gateway and the credential, so this refusal says nothing about either: fix the path, then send the request again to see whether a credential or policy error follows. | 
| gateway\_account\_stopped | 403 | "This gateway is not available." AWS has stopped serving the gateway owner's account. | Contact AWS Support. | 

### Authentication
<a name="gateway-troubleshooting-codes-auth"></a>


| Refusal code | Status | Meaning | What to do | 
| --- | --- | --- | --- | 
| (none) | 401 | "This gateway does not take this credential." The request carries a credential type that the gateway's authorizer doesn't accept. The message names what the gateway does accept. | Use a credential the authorizer lists. See [Authenticate callers to a gateway](gateway-authentication.md). | 
| (none) | 401 | "Send one credential." The request carries more than one credential, such as Authorization and a different x-api-key. The response omits the x-amzn-gateway-refusal header. On OpenAI routes, the response body sets error.code to invalid\_api\_key. | Send exactly one. The same key or token repeated in Authorization: Bearer and x-api-key counts as one. | 
| invalid\_token | 401 | "The token was not accepted." A CUSTOM\_JWT gateway couldn't verify the token's signature, issuer, audience, client, or expiry. | Get a fresh token from your identity provider, and check that its aud or client\_id matches the authorizer. | 
| insufficient\_scope | 403 | "The token's scopes or claims do not allow the request." | Check the authorizer's allowed\_scopes and custom\_claims against the token. | 
| gateway\_identity\_claim\_missing | 403 | The caller's credentials carry no value for an identity label that the policy requires. | Make sure the caller has the attribute: for example, a principal tag named in aws:PrincipalTag/<key>, or a top-level JWT claim. Nested JWT claims are never found. | 
| validation\_error | 400 | The credentials carry an identity value that the gateway can't key a limit on. For example, it's longer than 512 characters, contains control characters or leading or trailing spaces, or is a JWT list claim with more than one value. | Change the attribute or claim at its source, or map a single-valued claim in your identity provider. | 

### Authorization
<a name="gateway-troubleshooting-codes-authz"></a>


| Code | Status | Meaning | What to do | 
| --- | --- | --- | --- | 
| access\_denied | 403 | IAM denied bedrock:InvokeModel on the gateway. The message includes IAM's explanation, naming the action, the gateway ARN, and the policy that refused. | Grant the caller bedrock:InvokeModel on the gateway ARN. For a caller in another account, the gateway's resource\_based\_policy must allow it too. See [Identity and access management for gateways](gateway-iam.md). | 
| access\_denied | 403 | "Model access is not permitted for this gateway." IAM denied bedrock:InvokeModel on a model the request would run on, or, on a CUSTOM\_JWT gateway, denied the token caller role bedrock:CallWithBearerToken. The message is the same either way. | Grant bedrock:InvokeModel on the inference profile and its foundation models. For the Responses API, also grant it on arn:aws:bedrock:<region>:<account>:project/default. For a token caller, also grant the role bedrock:CallWithBearerToken. Check AWS CloudTrail to see which action was denied. See [Authenticate callers to a gateway](gateway-authentication.md). | 
| access\_denied | 403 | Denied on a model listing. | Grant bedrock:ListGatewayModels on the gateway ARN. | 
| gateway\_owner\_not\_subscribed | 403 | A caller in another account named an AWS Marketplace model, and the gateway owner isn't subscribed to it. The message gives the reason. | The gateway owner subscribes to the model, or names an owner\_role\_arn in the policy so the gateway can subscribe the owner. If the message says the subscription is still processing, try again in a few minutes. | 
| gateway\_owner\_marketplace\_denied | 403 | AWS Marketplace doesn't allow the gateway owner's account to use the model's offer. | The gateway owner resolves the account's standing with AWS Marketplace. | 

### Models and routing
<a name="gateway-troubleshooting-codes-models"></a>


| Code | Status | Meaning | What to do | 
| --- | --- | --- | --- | 
| gateway\_model\_not\_served | 400 | The gateway serves no model named '<name>'. The gateway cannot serve the requested name. For an alias, this can also mean the caller cannot use one of its Amazon Bedrock inference profiles, including a failover target. | Choose an alias or passthrough model from the gateway's model list. For a direct Amazon Bedrock request through the gateway, use a system inference profile whose provider enables passthrough. For an existing alias, check the caller's access to each target profile. | 
| gateway\_model\_not\_served | 400 | The gateway serves '<name>' on no provider for this API. The gateway recognizes the name, but none of its targets serves the requested API. | Use an API the model supports, or ask the administrator to configure the alias with a target that serves this API. | 
| gateway\_model\_not\_served | 400 | The gateway cannot identify the single model target required to continue this response. More than one target matches a request to continue a previous response. | Use a model name that resolves only to the original target, or start a new response without referencing the previous one. | 
| (none) | 404 | "The model '<name>' does not exist." The inference profile isn't offered in this Region or isn't available to the caller. | Pick a name from GET /gateway/<gatewayId>/<namespace>/v1/models. | 
| validation\_error | 400 | "Application inference profiles are not supported on Gateway routes." | Name a system inference profile or an alias. | 
| gateway\_unroutable\_request | 400 | The policy's target filtering removes every target for this caller and model. Callers in the gateway's account also see which filtering rules removed them. | Name another model, or ask the administrator to change target filtering. See [Control model access](gateway-model-access.md). | 
| validation\_error | 400 | "A gateway serves no background request." | Send the Responses request without "background": true. | 

### Limits and quotas
<a name="gateway-troubleshooting-codes-limits"></a>


| Code | Status | Meaning | What to do | 
| --- | --- | --- | --- | 
| gateway\_spending\_limit\_exceeded | 429 | A spend limit or request limit is used up. The response carries retry-after, and x-should-retry: false when the wait is more than 60 seconds. Callers who are allowed to see the limit are told its name and when it resets. Other callers see a generic message. | Wait until the time in the message or in retry-after, or ask the administrator to add balance with UpdateGatewayLimitBalance. See [Set spend and rate limits](gateway-spend.md). | 
| gateway\_bucket\_quota\_exceeded | 400 | The request would create a new limit bucket, such as a new user under a per-user limit, past the account's bucket quota. The response carries x-amzn-ErrorType: ServiceQuotaExceededException. Requests that use existing buckets are unaffected. | Request a quota increase. See [Quotas for Amazon Bedrock Gateway](gateway-quotas.md). | 
| gateway\_throttled | 429 | Too many requests are being admitted, or too many model listings are in flight, for the gateway's account at once. The response carries Retry-After: 1. | Retry after a short backoff. | 
| admission\_unavailable | 503 | "The gateway's limits could not be checked, so the request was not run." Limits never fail open, so the gateway refuses the request instead of serving it unchecked. | Retry with backoff. If it continues, contact AWS Support with the request ID. | 

### Third-party providers
<a name="gateway-troubleshooting-codes-third-party"></a>

These codes apply only to models served by a third-party endpoint that the policy declares. For more information, see [Route requests through a gateway](gateway-routing.md).


| Code | Status | Meaning | What to do | 
| --- | --- | --- | --- | 
| third\_party\_unavailable | 503 | The endpoint couldn't be reached, its credential couldn't be read, or it returned a server error. | Retry with backoff. If it lasts minutes, the administrator checks the endpoint and its secret. | 
| third\_party\_model\_not\_found | 404 | "The endpoint serves no model by the name the gateway sends it." | The administrator checks the policy's endpoint\_model for the model. | 
| third\_party\_credential\_rejected | 424 | The endpoint refused the gateway's key (its own 401 or 403). | The administrator rotates or fixes the key in AWS Secrets Manager, or what the key is allowed to call. | 
| third\_party\_credential\_denied | 424 | The gateway couldn't read the endpoint's key from its secret. | The administrator checks the secret and the permissions the gateway uses to read it. | 
| third\_party\_quota\_exhausted | 424 | The endpoint account for the gateway's key is out of credit or quota. | The administrator adds credit or quota with the provider. Resending doesn't help until then. | 
| third\_party\_throttled | 429 | The endpoint throttled the request, or the gateway is resolving as many of the account's endpoint names as it can at once. | Retry after Retry-After if present, or with your client's backoff. | 
| validation\_error | 400 | A hosted tool, such as web\_search, was sent to a third-party endpoint. Third-party endpoints only run function and custom tools. | Remove hosted tools from requests to third-party models. | 

### Errors with no refusal code
<a name="gateway-troubleshooting-codes-none"></a>


| Status | Meaning | What to do | 
| --- | --- | --- | 
| 500 internal\_server\_error | The gateway couldn't read the gateway or make the plan. A response with Retry-After: 1 is transient. A 500 with no Retry-After on every request can mean the active policy version can't be served. See [All requests fail with 500 after a service update](#gateway-troubleshooting-500). | Retry. If every request fails, check the active policy version. | 
| 503 service\_unavailable | The plan named no target the gateway can run. | Retry. SimulateGatewayPolicy reports the same status for the same request. | 

For errors related to retries, failover, and circuit breakers, including the `x-amzn-gateway-retry-reason` values, see [Improve reliability with retries, failover, and circuit breakers](gateway-reliability.md).

## Common problems
<a name="gateway-troubleshooting-common"></a>

### A policy change hasn't taken effect
<a name="gateway-troubleshooting-policy-lag"></a>

A newly activated policy version can take up to about a minute to be enforced everywhere. Until then, some requests still run under the previous version.
+ Check `GetGateway`. `activePolicyVersion` is the only authoritative record of which version is enforced. `GetGatewayPolicyVersion` doesn't tell you whether a version is active.
+ Check `x-amzn-gateway-limit-name` on a response. It names the limit, and so the version, that the request ran under.
+ In tests, wait at least 60 seconds after activation before sending requests that depend on the new version.

### Requests are refused with 401 for the credential type
<a name="gateway-troubleshooting-401"></a>

The gateway's authorizer decides which credentials it accepts, and the `401` message says which ones. Common causes:
+ A Amazon Bedrock API key was sent to a gateway whose `AWS_IAM` authorizer lists only `sigv4`.
+ SigV4 was sent to a `CUSTOM_JWT` gateway. A token gateway's refusal carries a Bearer challenge.
+ The request was signed for the wrong service. Sign for service `bedrock`, not `bedrock-runtime` or `bedrock-mantle`, and for the gateway's Region.
+ A client sends two different credentials, such as `ANTHROPIC_API_KEY` alongside `ANTHROPIC_AUTH_TOKEN` in Claude Code, or `x-api-key` in Codex's `http_headers` alongside `env_key`.

### The model isn't found or isn't served
<a name="gateway-troubleshooting-model-not-found"></a>
+ **`400 gateway_model_not_served` for a model that works on Amazon Bedrock.** The request named a bare model ID, such as `anthropic.claude-haiku-4-5`. Name the inference profile, such as `us.anthropic.claude-haiku-4-5`, or an alias. If the policy sets `allow_provider_model_passthrough` to `false`, only aliases are served.
+ **`404 "The model '<name>' does not exist"`.** The inference profile isn't offered in the Region or isn't available to your account. List the gateway's models to see what you can use.
+ **Claude Code or Codex shows models that the gateway refuses.** Claude Code caches the model list in `~/.claude/cache/gateway-models.json`, and Codex caches its catalog for about 5 minutes. Delete the Claude Code cache file, or restart Codex.

### Requests are refused for a limit, and retry-after is very long
<a name="gateway-troubleshooting-long-retry-after"></a>

`retry-after` on a limit refusal is the number of seconds until the limit can first admit the request (for a windowed limit, when its period ends), not a short backoff. For a daily limit this can be many hours. When the wait is more than 60 seconds, the response also carries `x-should-retry: false`, so the OpenAI and Anthropic SDKs stop retrying. Don't write clients that sleep for the full `retry-after` without a cap.

A dollar limit can be overrun by the request that uses it up. Requests are admitted when the balance is above zero, and charged for what they actually use. A request that costs more than the remaining balance is still served, and the *next* request is refused until the balance is back to zero or above.

### Added balance doesn't unblock a user
<a name="gateway-troubleshooting-credit"></a>

`UpdateGatewayLimitBalance` credits exactly the bucket that its `dimensions` name. A value that matches no bucket the gateway actually charges still returns `CREDITED`, but the credit goes to a bucket enforcement never reads, so the user stays refused.
+ Name the value that the policy's identity key resolves to, exactly. For example, `aws:PrincipalArn` for a role session resolves to the IAM role ARN (`arn:aws:iam::111122223333:role/MyAppRole`), not the STS assumed-role ARN.
+ To find the right value, run `SimulateGatewayPolicy` with the caller's attributes. The resolved labels are under `results[].caller.labels`, and the bucket dimensions under `results[].limits[].checks[].dimensions`.
+ Only daily, weekly, or monthly windowed caps can be credited, and each bucket only a few times per period. See [Quotas for Amazon Bedrock Gateway](gateway-quotas.md).

### Control plane calls fail
<a name="gateway-troubleshooting-control-plane"></a>


| Symptom | Cause | What to do | 
| --- | --- | --- | 
| 400 ValidationException "The requested operation is not recognized by the service." on every gateway operation | The account isn't admitted to Amazon Bedrock Gateway in this Region. | Complete the preview access form, and wait for confirmation that the account is enabled in the Region. | 
| 400 ValidationException, or a dry-run finding, at $.models.user\_models.allow\_provider\_model\_passthrough | A new policy version can't set passthrough policy-wide. The field is refused there at any value, false included. | Remove it. Set allow\_provider\_model\_passthrough on each resource\_providers entry that needs it, or omit it everywhere to keep passthrough off. See [Resource providers](gateway-policy-reference.md#gateway-policy-reference-providers). | 
| CreateGatewayPolicyVersion with dryRun returns 202 for a policy you expected to be rejected | A dry run always returns 202. Findings are in the response's errors array. | Check errors, not the status code. Each finding gives a JSON path into your document. | 
| 403 naming bedrock:DeleteResourcePolicy when storing a policy version | Storing a policy version requires that action on the gateway. | Grant bedrock:DeleteResourcePolicy on the gateway. See [Identity and access management for gateways](gateway-iam.md). | 
| ConflictException on UpdateGateway | The version isn't READY yet, or expectedPolicyVersion doesn't match the version that's active. | Poll GetGatewayPolicyVersion until READY, and read activePolicyVersion again before retrying. | 
| ConflictException on DeleteGatewayPolicyVersion | You can't delete the active version. | Activate another version first. | 
| HTTP 404 ResourceNotFoundException on UpdateGatewayLimitBalance | The error says the selected policy version has no limit with the requested limitId. | Read the selected version with GetGatewayPolicyVersion and use the ID of the limit whose bucket you want to credit. | 
| ResourceNotFoundException | The gateway or version doesn't exist, or the gateway is being deleted. | Check the ID. Deleted version numbers are never reused. | 
| ValidationException when reusing a clientToken | The same token was sent with a different request. | Use a new token for each distinct request. | 

The error's exception name is in the `x-amzn-ErrorType` response header.

### All requests fail with 500 after a service update
<a name="gateway-troubleshooting-500"></a>

If every request through a gateway that used to work returns `500 internal_server_error` with no `Retry-After`, its active policy version might use a format the service no longer serves. For example, a `bedrock-runtime` provider must now declare a `geo`. Validate the policy with a dry run, store a corrected version, and activate it.

## Getting help
<a name="gateway-troubleshooting-support"></a>

When you contact AWS Support, include:
+ The request ID from the response (`x-amzn-requestid`, or the `request_id` in an Anthropic error body).
+ The gateway ARN from `x-amzn-gateway-arn`.
+ The value of `x-amzn-gateway-refusal`, if present.
+ For third-party models, `x-amzn-gateway-provider-request-id`.