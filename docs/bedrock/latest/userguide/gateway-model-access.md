

# Control model access

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

A gateway policy controls which model names callers can send and which models each caller can reach. Use it to publish a curated catalog of names, such as `claude-latest`, and to restrict models by team, role, or data residency, without changing caller code. This page explains the names a gateway serves, how to narrow them with `target_filtering`, and how this works alongside IAM.

## Two layers decide access
<a name="gateway-model-access-layers"></a>

Two separate checks decide whether a request runs. Both must allow it.


| Layer | Where you write it | What it does | When it refuses | 
| --- | --- | --- | --- | 
| IAM authorization | Identity policies, the gateway's resource\_based\_policy, SCPs, and RCPs | Decides whether the caller may use the gateway (bedrock:InvokeModel on the gateway's ARN), and then whether it may invoke each model the request could run on. | HTTP 403 access\_denied, recorded in AWS CloudTrail. | 
| Target filtering | models.target\_filtering in the gateway policy | Narrows the set of models and providers a request may run on, based on identity labels, the model, the API, and the provider. Filtering is configuration, not authorization. | HTTP 400 gateway\_unroutable\_request when no target is left. | 

The gateway evaluates them in this order:

1. IAM decides whether the caller may use the gateway.

1. The policy resolves the model name the caller sent, and target filtering narrows its targets.

1. IAM authorizes every remaining target at once. If IAM denies any of them, the whole request fails with `access_denied`. The gateway never silently skips a denied target.

IAM is the hard boundary. Target filtering keeps requests inside it. For example, if contractors' roles may invoke only Claude Haiku, IAM enforces that. A filter node that removes Opus for contractors makes their requests for a multi-model name succeed on Haiku instead of failing on Opus.

For IAM callers, Amazon Bedrock models are authorized as the calling principal under its own identity policies. For token callers (`CUSTOM_JWT`), they are authorized as the session of the authorizer's `role_arn`. See [Identity and access management for gateways](gateway-iam.md).

## Names callers can send
<a name="gateway-model-access-names"></a>

Through a gateway, callers name a model in one of the following ways. All of them are set in `models.user_models`:


| What the caller sends | Example | Served when | 
| --- | --- | --- | 
| An alias the policy defines | claude-latest | The policy defines a model\_groups entry of type alias with that name. | 
| A system inference profile ID | us.anthropic.claude-haiku-4-5 | allow\_provider\_model\_passthrough is true, which is not the default, and the policy declares at least one bedrock-runtime provider. | 
| A third-party provider's model ID | my-model | allow\_provider\_model\_passthrough is true and a custom provider lists the model. See [Route requests through a gateway](gateway-routing.md). | 

A **bare Amazon Bedrock model ID**, such as `anthropic.claude-haiku-4-5`, is not a name a gateway serves unless an alias of that exact name exists. A gateway serves Amazon Bedrock models only through cross-Region inference profiles. Each `bedrock-runtime` provider declares a `geo` (for example `us`, `eu`, or `global`), and requests for an alias run through `<geo>.<model ID>`.

A request for any other name is refused with HTTP 400 `gateway_model_not_served`. The message names only what the caller sent, for example `The gateway serves no model named 'm'.`

### Define aliases
<a name="gateway-model-access-aliases"></a>

An alias maps a name of your choosing to one Amazon Bedrock foundation model ID. Change the alias in a new policy version to move every caller to a new model, with no client changes.

```json
"models": {
  "resource_providers": [
    { "provider_id": "bedrock-us", "type": "connector", "connector_id": "bedrock-runtime", "geo": "us" }
  ],
  "user_models": {
    "allow_provider_model_passthrough": false,
    "model_groups": [
      { "type": "alias", "name": "claude-latest", "model": "anthropic.claude-sonnet-4-5" },
      { "type": "alias", "name": "claude-fast",   "model": "anthropic.claude-haiku-4-5" },
      { "type": "alias", "name": "anthropic.claude-haiku-4-5", "model": "anthropic.claude-haiku-4-5" }
    ]
  }
}
```

Rules for aliases:
+ `model` is a foundation model ID, not an inference profile. Don't put a geo prefix (such as `us.`) or an inference profile ARN in `model`. The provider's `geo` decides the profile. An empty `model`, a pattern containing `*`, or a value that isn't a model ID is refused.
+ `name` is at most 128 bytes of lowercase letters, digits, `.`, `_`, `-`, and `:`, and is unique in the policy.
+ An alias always serves its one model. If you need a different model when one is unavailable, see [Improve reliability with retries, failover, and circuit breakers](gateway-reliability.md). Failover keeps the same model on another provider.

The third alias in the example keeps a bare model ID working for clients that already send it.

### Turn passthrough on or off
<a name="gateway-model-access-passthrough"></a>

`allow_provider_model_passthrough` defaults to `false`, so a new policy serves only the aliases you define and callers can't name inference profiles or third-party models directly. With passthrough off, a request for an inference profile ID is refused with `gateway_model_not_served`, before the model is looked up. The answer reveals nothing about whether the model exists.

Set it to `true` to let callers name any system inference profile they can use, and any model a custom provider lists.

`bedrock_prompt_router` and `lambda_router` model groups are not available. A policy that names one can't be made active.

## Narrow access with target filtering
<a name="gateway-model-access-filtering"></a>

A *target* is one model on one provider, in one geo. `target_filtering` is a list of filter *nodes*. Each node keeps or drops targets for the requests it applies to. The targets that every node keeps are the request's candidates. If none are left, the request is refused with HTTP 400 `gateway_unroutable_request`.

Each node has:
+ `id`, a unique name. Error messages and simulation results use it to report which node removed a target.
+ `type`, which is either `keep_by_default` (drops the targets that `drop_if_any_match` selects and keeps the rest) or `drop_by_default` (keeps the targets that `keep_if_any_match` selects and drops the rest). A node holds only the list that matches its type, with at least one selector.
+ `scope` (optional), a selector that limits which requests and targets the node applies to. Outside its scope, a node keeps everything.

With no nodes, nothing is narrowed. Neither the order of nodes nor the order of selectors in a node changes the result.

### Selectors
<a name="gateway-model-access-selectors"></a>

A selector is an object that maps keys to a value, or to a list of values any one of which matches. Every key in a selector must match. A selector names at least one key.


| Key | Matches | 
| --- | --- | 
| identity.<label> | A label declared by the authorizer. See [Authenticate callers to a gateway](gateway-authentication.md). | 
| model | The foundation model ID that serves the target. A value can end in \*, for example anthropic.claude-opus-\*. | 
| user\_model | The alias the request named. \* matches any run of characters. A request that names an inference profile or provider model directly has no user\_model, so a selector on it never matches that request. | 
| api | The API the request uses: messages, chat\_completions, or responses. | 
| provider | A provider\_id the policy declares, or \* for every target. Use a provider to select a geo, for example "provider": "bedrock-eu". geo and region are not selector keys. | 

A key with no value for the request matches nothing. For example, a selector on `identity.team` never matches a caller without a `team` label.

### Examples
<a name="gateway-model-access-filter-examples"></a>

Keep contractors off Opus models, keep finance on Amazon Bedrock providers only, and keep EU staff in the EU geo:

```json
"target_filtering": [
  {
    "id": "contractors-no-opus",
    "type": "keep_by_default",
    "drop_if_any_match": [
      { "identity.job_family": "contractor", "model": "anthropic.claude-opus-*" }
    ]
  },
  {
    "id": "finance-bedrock-only",
    "type": "drop_by_default",
    "scope": { "identity.job_family": "finance" },
    "keep_if_any_match": [ { "provider": ["bedrock-us", "bedrock-eu"] } ]
  },
  {
    "id": "eu-staff-stay-in-eu",
    "type": "drop_by_default",
    "scope": { "identity.residency": "eu" },
    "keep_if_any_match": [ { "provider": "bedrock-eu" } ]
  }
]
```

Hold new models until you approve them. Only the models listed are reachable, so a model launched later reaches nobody until you add it:

```json
{
  "id": "approved-models",
  "type": "drop_by_default",
  "keep_if_any_match": [
    { "model": ["anthropic.claude-sonnet-4-5", "anthropic.claude-haiku-4-5"] }
  ]
}
```

Give one team every model and everyone else a short list:

```json
{
  "id": "model-tiers",
  "type": "drop_by_default",
  "keep_if_any_match": [
    { "identity.team": "research" },
    { "model": ["anthropic.claude-haiku-*"] }
  ]
}
```

Use `scope` to restrict some requests without affecting others. Without a scope, a `drop_by_default` node applies to every caller.

When you create a version, the policy check warns you about a node that removes every target whatever the request, and about an alias that no identity can reach.

**Note**  
An identity label holds one value. You can't filter on membership in one of several groups from a multi-valued token claim. Use the authorizer's `custom_claims` or the resource-based policy to admit callers by group. See [Admit token callers by group](gateway-authentication.md#gateway-authentication-groups).

## What callers see
<a name="gateway-model-access-what-callers-see"></a>

### Model listings
<a name="gateway-model-access-listings"></a>

`GET /gateway/<gateway-id>/openai/v1/models` and `GET /gateway/<gateway-id>/anthropic/v1/models` list only the names the caller can use on that route's API, after target filtering for the caller's identity. The listing includes aliases and, when passthrough is on, the inference profiles the caller can use. It never lists a bare Amazon Bedrock model ID. If every name is filtered out for the caller, the response is `200` with an empty list.

The listing doesn't check spend limits. A caller who has used up a limit still sees the model, and the request is refused with HTTP 429 when they use it. Listing requires `bedrock:ListGatewayModels` on the gateway. See [Send requests through a gateway](gateway-send-requests.md).

### Refusals
<a name="gateway-model-access-refusals"></a>


| Status | Code | Cause | 
| --- | --- | --- | 
| 400 | gateway\_model\_not\_served | The name isn't an alias, and passthrough is off or the name isn't a model passthrough serves. It is also returned for an alias when any of its Amazon Bedrock targets, including a failover backup, is an inference profile the caller can't use; the message names the alias. It is returned for an inference profile when the policy declares no Amazon Bedrock provider. | 
| 400 | gateway\_unroutable\_request | Target filtering removed every target. The message reads: The gateway's policy does not route this model for your request. Ask the gateway's administrator, or name another model. | 
| 403 | access\_denied | IAM denied the caller the gateway, or denied a model the request could run on. The message doesn't name the denied principal or resource. | 
| 404 | (none) | "The model '<name>' does not exist." for a direct inference profile that isn't offered in the Region or isn't visible to the caller. | 

The gateway also returns an `x-amzn-gateway-refusal` header with the code. See [Troubleshoot gateway errors](gateway-troubleshooting.md).

## Test access rules before you activate them
<a name="gateway-model-access-test"></a>

Use `SimulateGatewayPolicy` with sample callers to see which targets survive filtering, and which node removed each one, before any traffic flows. Simulation doesn't evaluate IAM permissions on the targets. See [How gateway policies work](gateway-policies.md).