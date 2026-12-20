

# Gateway policy reference

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

This page lists every field of a gateway policy document, with its type, allowed values, default, and constraints. For how documents, versions, and activation work, see [How gateway policies work](gateway-policies.md).

**Availability.** Some fields can be stored in a policy version but are refused when you activate the version. Those fields are marked **Not available** below. A dry run warns you about them. Fields marked **Account opt-in** activate only where the feature is enabled for your account.

**General rules**
+ Every object is closed. An unknown or misspelled field, a duplicate key, or a key longer than 400 characters is an error.
+ A value of the wrong type is an error. An object must be written as an object.
+ Amounts are JSON strings.
+ Every `id` in `target_filtering`, `limits`, and `routing` is unique across the three lists, uses only lowercase letters, digits, and `-`, and isn't `serve` or `refuse`.
+ A document is at most 256 KiB of text.

## Top level
<a name="gateway-policy-reference-top"></a>

```json
{
  "schema_version": 1,
  "gateway": { ... },
  "models": { ... }
}
```


| Field | Type | Required | Description | 
| --- | --- | --- | --- | 
| schema\_version | Integer | Yes | Must be 1. | 
| gateway | Object | No | Gateway-wide settings. See [`gateway`](#gateway-policy-reference-gateway). | 
| models | Object | Yes | The model surface: everything the gateway serves on its anthropic and openai paths, including model listings. See [`models`](#gateway-policy-reference-models). | 

## `gateway`
<a name="gateway-policy-reference-gateway"></a>


| Field | Type | Required | Description | 
| --- | --- | --- | --- | 
| authorizers | Array of authorizer | Yes, in practice | Exactly one authorizer. See [Authorizer](#gateway-policy-reference-authorizer). | 
| resource\_based\_policy | Object | No. Required with a CUSTOM\_JWT authorizer | An IAM resource-based policy document, in IAM's own policy language, that IAM evaluates for every request to the gateway. It's how you admit callers from other accounts and token callers. See [Identity and access management for gateways](gateway-iam.md). | 
| owner\_role\_arn | String or null | No | An IAM role in the gateway's own account and partition that Amazon Bedrock assumes to subscribe you to an AWS Marketplace model on behalf of a caller in another account. Any other ARN is an error. null names no role. Activating the version requires iam:PassRole on it. | 

### Authorizer
<a name="gateway-policy-reference-authorizer"></a>

The authorizer's `type` decides its other fields.

**`AWS_IAM`**

```json
{
  "type": "AWS_IAM",
  "credential_types": ["sigv4"],
  "identity": [ { "label": "caller_id", "key": "aws:PrincipalArn" } ]
}
```


| Field | Type | Required | Description | 
| --- | --- | --- | --- | 
| type | String | Yes | AWS\_IAM | 
| credential\_types | Array of string | Yes | One or both of sigv4 (AWS Signature Version 4) and api\_key (Amazon Bedrock API keys). jwt is an error. | 
| identity | Array of identity mapping | Yes | The identity labels to read from each caller. To declare no labels, set it to an empty list ([]); leaving it out is refused. See [Identity mapping](#gateway-policy-reference-identity). | 

**`CUSTOM_JWT`**

```json
{
  "type": "CUSTOM_JWT",
  "custom_jwt_authorizer": {
    "discovery_url": "https://login.example.com/.well-known/openid-configuration",
    "allowed_audience": ["api://bedrock-gateway"]
  },
  "role_arn": "arn:aws:iam::111122223333:role/GatewayTokenCallers",
  "identity": [ { "label": "user", "key": "$.jwt.sub" } ]
}
```


| Field | Type | Required | Description | 
| --- | --- | --- | --- | 
| type | String | Yes | CUSTOM\_JWT | 
| custom\_jwt\_authorizer | Object | Yes | How tokens are verified. See the next table. | 
| role\_arn | String | Yes | The IAM role that verified token callers act as. Amazon Bedrock authorizes each model a token caller runs as a session of this role. Activating the version requires iam:PassRole on it. | 
| identity | Array of identity mapping | Yes | The identity labels to read from each verified token. To declare no labels, set it to an empty list ([]); leaving it out is refused. | 

A policy with a `CUSTOM_JWT` authorizer must also have a `resource_based_policy`, because only that policy can admit token callers. A `CUSTOM_JWT` policy with no limit grouped by an `identity.<label>` key gets a warning: token callers all count against the gateway owner's account, so without such a limit they share every limit. A `CUSTOM_JWT` authorizer can only be created in Regions where it is supported; elsewhere it's refused at `$.gateway.authorizers[0]`.

`custom_jwt_authorizer` fields:


| Field | Type | Required | Description | 
| --- | --- | --- | --- | 
| discovery\_url | String | Yes | Your identity provider's discovery document. An https:// URL whose path names /.well-known/openid-configuration or /.well-known/oauth-authorization-server, with no . or .. segment, whitespace, ?, \#, or control character. | 
| allowed\_audience | Array of string | Yes, unless you set allowed\_clients | Accepted aud values. No value can contain ", \\, or a control character. | 
| allowed\_clients | Array of string | Yes, unless you set allowed\_audience | Accepted client IDs. Same character rule as allowed\_audience. | 
| allowed\_scopes | Array of string | No | Accepted scopes, each 1 to 255 printable ASCII characters other than space, ", and \\. | 
| advertised\_scope\_mapping | Object | No | 1 to 50 entries, each mapping a scope to the scope a refusal advertises for it. | 
| custom\_claims | Array of claim rule | No | Claim rules that a token must all satisfy. See [Custom claim rule](#gateway-policy-reference-claim-rule). | 
| private\_endpoint, private\_endpoint\_overrides |  | No | Refused. The gateway reaches your identity provider over the internet. | 

`allowed_audience`, `allowed_clients`, or both are required, so that the authorizer admits only tokens issued to your application. `allowed_scopes` and `custom_claims` only narrow further: neither one is enough on its own, and an authorizer that lists neither `allowed_audience` nor `allowed_clients` is refused with "a `CUSTOM_JWT` authorizer lists `allowed_audience` or `allowed_clients`, so it admits only the tokens issued to them". A list that you include holds at least one item. For the provider-specific notes on which of the two to use, see [Authenticate callers to a gateway](gateway-authentication.md).

**`LAMBDA`** — **Not available.** A `LAMBDA` authorizer is refused when you create a version.

### Custom claim rule
<a name="gateway-policy-reference-claim-rule"></a>


| Field | Type | Description | 
| --- | --- | --- | 
| inbound\_token\_claim\_name | String | The claim, 1 to 255 letters, digits, \_, ., /, or :. Each claim is named by one rule. | 
| inbound\_token\_claim\_value\_type | String | STRING or STRING\_ARRAY | 
| authorizing\_claim\_match\_value | Object | claim\_match\_operator (EQUALS, CONTAINS, or CONTAINS\_ANY) and claim\_match\_value, which holds exactly one of match\_value\_string (a string) and match\_value\_string\_list (an array of strings). Each value is 1 to 255 letters, digits, \_, ., :, /, or -. | 

### Identity mapping
<a name="gateway-policy-reference-identity"></a>

Each entry of an authorizer's `identity` list maps one attribute of the caller to a label:


| Field | Type | Description | 
| --- | --- | --- | 
| label | String | The label's name. Starts with a letter and holds letters, digits, and \_. Each label is declared once. The rest of the policy refers to it as identity.<label>. | 
| key | String | Where to read the value. See the next table. | 

An authorizer declares at most 5 labels.


| Authorizer | Keys | 
| --- | --- | 
| AWS\_IAM | aws:PrincipalArn (for a role session, the role's ARN, shared by every session of the role), aws:PrincipalAccount, aws:PrincipalOrgID, aws:PrincipalTag/<tag-key>, aws:userid (for a role session, <role ID>:<session name>), and aws:SourceIdentity, spelled exactly as shown. | 
| CUSTOM\_JWT | $.jwt.<claim>: one top-level claim of the verified token, its name taken whole. A dotted name such as realm\_access.roles names one claim called that, not a nested path. A claim that holds a credential or key material is an error. Claims that rarely suit a label, such as a per-token ID or the issuer, are accepted with a warning. | 
| Any | $.header.<name> is not available and is refused. | 

At request time:
+ A caller that lacks an attribute a label reads is refused with HTTP 403 and `gateway_identity_claim_missing`.
+ A label holds one value. A token claim that lists more than one value is refused with HTTP 400 and `validation_error`. A list claim with one value gives the label that value.
+ A value longer than 512 characters, with a control character, or with a space at either end is refused with HTTP 400 and `validation_error`.

## `models`
<a name="gateway-policy-reference-models"></a>


| Field | Type | Required | Description | 
| --- | --- | --- | --- | 
| resource\_providers | Array of provider | Yes | At least one, at most 8. See [Resource providers](#gateway-policy-reference-providers). | 
| user\_models | Object | No | The names callers can send. See [`user_models`](#gateway-policy-reference-user-models). If user\_models is omitted, no groups are defined. Passthrough isn't set here: a resource provider opts itself in with its own allow\_provider\_model\_passthrough: true. | 
| target\_filtering | Array of filter node | No | Which targets each request may reach. If omitted, every target is kept. See [`target_filtering`](#gateway-policy-reference-filtering). | 
| limits | Array of limit | No | Spend and rate caps. See [`limits`](#gateway-policy-reference-limits). | 
| routing | Array of routing rule | No | How candidates are ordered across providers, and failover. See [`routing`](#gateway-policy-reference-routing). | 
| orchestration | Array | No | Not available. Steps of {id, on\_success, on\_failure}, where id is a limit or routing id, and each outcome names a step, serve, or refuse. | 
| response | Object | No | Not available. {"model\_id": "user\_model" \| "serving\_model" \| "provider\_model"}: which model name a response reports. Without it, a response reports the name the caller sent. | 
| observability |  | No | Refused. Configure gateway logs with loggingConfig on CreateGateway or UpdateGateway. See [Configure gateway request logging](gateway-monitoring-logs.md). | 

## Resource providers
<a name="gateway-policy-reference-providers"></a>

Each provider has a unique `provider_id` of lowercase letters, digits, and `-`, and a `type` of `connector` or `custom`.

### Amazon Bedrock provider (`connector`)
<a name="gateway-policy-reference-bedrock-provider"></a>

```json
{ "provider_id": "bedrock-us", "type": "connector", "connector_id": "bedrock-runtime", "geo": "us",
  "retry": [ { "on_status": [503, 529], "max_retries": 1 } ] }
```


| Field | Type | Required | Description | 
| --- | --- | --- | --- | 
| provider\_id | String | Yes | Any ID, such as bedrock-us. A custom provider can't use the ID bedrock. | 
| type | String | Yes | connector | 
| connector\_id | String | Yes | bedrock-runtime. No other connector can be activated. | 
| geo | String | Yes | The system inference profile geography that this provider sends requests through: amer, apac, au, ca, eu, global, in, jp, us, or us-gov. Not an AWS Region. Each geography is declared by at most one provider. | 
| credential\_provider | Object | No | See [Credential provider](#gateway-policy-reference-credential). | 
| retry | Array of retry entry | No | Same-model retries. See [Retry entry](#gateway-policy-reference-retry). | 
| model\_mapping | Object | No | Has no effect for Amazon Bedrock. | 
| allow\_provider\_model\_passthrough | Boolean | No | Defaults to false when the provider omits it. There's no policy-wide setting to inherit from. When true, this provider serves direct system inference profiles only for the exact geo this row declares. | 

You can declare several Amazon Bedrock providers, one per geography, such as `bedrock-us` with `us` and `bedrock-global` with `global`. Every Amazon Bedrock target runs through its provider's profile, `<geo>.<model ID>`, and Amazon Bedrock chooses the Region within that profile. A Amazon Bedrock provider with no `geo`, with a value outside the list, or with a geography another provider declares is an error, and so is a `geo` on any other provider.

### Custom provider (endpoint target)
<a name="gateway-policy-reference-custom-provider"></a>

A custom provider is a third-party endpoint that the gateway calls with an API key you store in AWS Secrets Manager.

```json
{
  "provider_id": "my-endpoint",
  "type": "custom",
  "endpoint": "https://models.example.com/v1/responses",
  "operations": [
    { "api": "responses",
      "models": [ { "model": "my-model", "max_output_tokens": 32768,
                    "rate_card_ref": { "id": "rc_examp234567abcdefghi" } } ] }
  ],
  "credential_provider": {
    "credential_provider_type": "API_KEY",
    "api_key_credential_provider": {
      "provider_arn": "arn:aws:secretsmanager:us-east-1:111122223333:secret:my-endpoint-key-AbCdEf",
      "role_arn": "arn:aws:iam::111122223333:role/GatewayEndpointKeyReader"
    }
  }
}
```


| Field | Type | Required | Description | 
| --- | --- | --- | --- | 
| provider\_id | String | Yes | Not bedrock. | 
| type | String | Yes | custom | 
| endpoint | String | Yes | An https:// URL on port 443. The host can't be under an internal suffix such as .internal or .local, or use a name reserved for Amazon Bedrock, Amazon S3, or Amazon DynamoDB. The endpoint isn't secret: any IAM policy evaluated for a caller can test it. | 
| operations | Array | Yes | At least one. Each is {api, models}, with each api at most once per provider. The grammar reads chat\_completions, responses, messages, completions, embeddings, and images; an endpoint target serves responses only. | 
| operations[].models | Array | Yes | At least one provider model. See [Provider model](#gateway-policy-reference-provider-model). | 
| operations[].path | String | No | Not available. The endpoint is called as written. | 
| credential\_provider | Object | Yes | API\_KEY with a Secrets Manager secret and a role. See [Credential provider](#gateway-policy-reference-credential). | 
| retry | Array of retry entry | No | Same-model retries. | 
| endpoint\_options | Object | No | {"store": "force\_false" \| "strip"}. force\_false (the default) sends store: false to the endpoint. strip sends no store field, for an endpoint that refuses it. | 
| model\_mapping | Object | No | Not available. {"provider\_prefix": {"strip": true, "separator": "."}} would let callers send a model without its family prefix. | 
| private\_endpoint | Object | No | Not available. | 
| allow\_provider\_model\_passthrough | Boolean | No | Defaults to false when the provider omits it. There's no policy-wide setting to inherit from. When true, callers can name this provider's models directly. | 

For how custom providers are priced and routed, see [Route requests through a gateway](gateway-routing.md).

### Provider model
<a name="gateway-policy-reference-provider-model"></a>


| Field | Type | Required | Description | 
| --- | --- | --- | --- | 
| model | String | Yes | The model ID callers and the policy use: at most 128 lowercase letters, digits, ., \_, -, and :, not starting with passthrough:. | 
| rate\_card\_ref | Object | Yes, for an endpoint target | {"id": "rc\_..."}: the stored rate card that prices this model. No other field. A policy's models can name at most 8 distinct rate cards. Activation refuses an ID that doesn't exist. | 
| endpoint\_model | String | No | The exact model string sent to the endpoint, 1 to 256 printable ASCII bytes. Defaults to model. | 
| max\_output\_tokens | Integer | No | 1 to 1,048,576. Sent when a request names none, the most a request may ask for, and the output that spend is reserved for. | 
| max\_input\_tokens | Integer | No | 1 to 1,048,576. Reported in model listings. Not enforced. | 
| omit | Array of string | No | Request fields removed before the request is sent, for an endpoint that refuses them: parallel\_tool\_calls, reasoning, reasoning.summary, reasoning.generate\_summary, include, prompt\_cache\_key, safety\_identifier, metadata, truncation, top\_logprobs, stream\_options, and service\_tier. service\_tier is removed only when it is auto or default; a request that names another tier is refused. | 

### Credential provider
<a name="gateway-policy-reference-credential"></a>


| Field | Type | Description | 
| --- | --- | --- | 
| credential\_provider\_type | String | IAM\_ROLE, OAUTH, or API\_KEY. | 
| iam\_credential\_provider | Object | {"role\_arn": "..."}. Given exactly when the type is IAM\_ROLE. | 
| oauth\_credential\_provider | Object | {"provider\_arn": "..."}. Given exactly when the type is OAUTH. | 
| api\_key\_credential\_provider | Object | {"provider\_arn": "<Secrets Manager secret ARN>", "role\_arn": "<IAM role ARN>"}. Given exactly when the type is API\_KEY. Only an endpoint target names role\_arn, the role Amazon Bedrock assumes to read the secret. | 

Every provider names a `credential_provider` except a Amazon Bedrock provider, which can omit it. An endpoint target uses `API_KEY`. The role and the secret must be in the gateway's own account and partition. The role must trust Amazon Bedrock to assume it and allow reading only that secret. Activating the version requires `iam:PassRole` on every role a version names.

### Retry entry
<a name="gateway-policy-reference-retry"></a>

```json
"retry": [ { "on_status": [503, 529], "max_retries": 2 }, { "on_status": [429], "max_retries": 1 } ]
```


| Field | Type | Description | 
| --- | --- | --- | 
| on\_status | Array of integer | One or more of 429, 503, and 529, each once. A status appears in at most one entry of a provider. Any other status is an error, because it can mean the provider already ran the request, or that a retry would fail the same way. | 
| max\_retries | Integer | 0 to 2. An entry at 0 never retries and gets a warning. | 

An empty `retry` list is an error. A policy can request up to two retries across its entries. At runtime, the gateway currently retries at most once on the same provider. If a failover rule applies, it can then make one attempt on the backup provider. On a Amazon Bedrock provider, a retry happens only when Amazon Bedrock refused a streaming request for capacity before starting it, which the gateway reports as 503 on Chat Completions and Responses and 529 on Messages; a listed 429 never fires there and gets a warning. For details, see [Improve reliability with retries, failover, and circuit breakers](gateway-reliability.md).

## `user_models`
<a name="gateway-policy-reference-user-models"></a>


| Field | Type | Default | Description | 
| --- | --- | --- | --- | 
| model\_groups | Array of model group | [] | Names that resolve to models. See [Model group](#gateway-policy-reference-model-group). | 

### Model group
<a name="gateway-policy-reference-model-group"></a>

Group names are unique, at most 128 lowercase letters, digits, `.`, `_`, `-`, and `:`, and can't start with a system inference profile prefix such as `us.`. A group whose name is also a provider's model ID takes precedence.


| `type` | Fields | Availability | 
| --- | --- | --- | 
| alias | name, model: one foundation model ID, such as anthropic.claude-haiku-4-5. Not an inference profile ID or ARN: the Amazon Bedrock provider's geo decides the profile. You can name an alias the same as a model ID, such as openai.gpt-5.4, so callers can keep sending that ID. | Available | 
| bedrock\_prompt\_router | name, model\_filter (at least one model), ordering\_config (anchor\_model, one of model\_filter, and optional calibration\_config with role\_arn, prompt\_dataset.s3\_uri, and scoring.lambda\_arn) | Not available | 
| lambda\_router | name, model\_filter, ordering\_config.lambda\_arn | Not available | 

No group lists models to try in turn. An alias is served by its one model, on whichever provider routing chooses.

## Selectors
<a name="gateway-policy-reference-selectors"></a>

`target_filtering`, `limits`, and limit entries use selectors. A selector is an object from key to a value or a non-empty array of values. Any value in an array matches, and every key must match.


| Key | Matches | 
| --- | --- | 
| identity.<label> | A declared label's value | 
| model | The model that serves the target, such as anthropic.claude-haiku-4-5 | 
| user\_model | The model group the request named, such as claude-latest. A request that names a model directly has no user\_model. | 
| api | messages, chat\_completions, or responses | 
| provider | A declared provider\_id, or \* for every eligible target. A direct system inference profile is eligible only if a declared Amazon Bedrock provider matches its geo and enables passthrough. See [Requests that name an inference profile](gateway-routing.md#gateway-routing-direct-profiles). | 

`geo` and `region` aren't selector keys. To select a geography, select its provider. A key with no value for a request matches nothing, even `*`; of these keys only `user_model` can be absent. A caller with no value for a declared identity label is refused with HTTP 403 `gateway_identity_claim_missing` before any selector runs.

## `target_filtering`
<a name="gateway-policy-reference-filtering"></a>

```json
{ "id": "contractors-no-opus", "type": "keep_by_default",
  "drop_if_any_match": [ { "identity.job_family": "contractor", "model": "anthropic.claude-opus-*" } ] }
```


| Field | Type | Description | 
| --- | --- | --- | 
| id | String | Unique ID. | 
| type | String | keep\_by\_default or drop\_by\_default. | 
| scope | Selector | Optional. The node applies only to targets this selects; outside it, the node keeps every target. | 
| drop\_if\_any\_match | Array of selector | For keep\_by\_default: the targets to drop. At least one selector. | 
| keep\_if\_any\_match | Array of selector | For drop\_by\_default: the targets to keep. At least one selector. | 

Each selector names at least one key. In a filter selector, a `model` value can end in `*`, and a `user_model` value can contain `*` anywhere. A target survives only if every node keeps it, so the order of nodes and selectors doesn't matter. A request left with no target is refused with HTTP 400 and `gateway_unroutable_request`. A node that removes every target, and a model group no identity can reach, get warnings. A policy can have at most 128 filter nodes. For examples, see [Control model access](gateway-model-access.md).

## `limits`
<a name="gateway-policy-reference-limits"></a>

```json
{
  "id": "team-daily",
  "group_by": ["identity.team"],
  "match": { "api": ["messages", "responses"] },
  "entries": [
    { "match": { "identity.team": "research" }, "spend": [ { "amount": "500", "unit": "USD", "period": "day" } ] },
    { "spend": [ { "amount": "100", "unit": "USD", "period": "day" } ],
      "rate":  [ { "amount": "600", "unit": "requests", "period": "minute" } ] }
  ]
}
```


| Field | Type | Required | Description | 
| --- | --- | --- | --- | 
| id | String | Yes | Unique ID, at most 64 characters. Returned in the x-amzn-gateway-limit-name header. | 
| group\_by | Array of string | Yes | At most 8 selector keys, each once. The limit keeps one bucket for each distinct combination of their values. [] keeps one bucket for all requests the limit counts. | 
| match | Selector | No | Which requests the limit counts. A user\_model value can contain \*. | 
| entries | Array of entry | Yes | At least one. See [Limit entry](#gateway-policy-reference-limit-entry). | 
| notifications | Array | No | Not available. Each is {threshold, unit: "percent", type} with threshold 1 to 100 and type email (with to), metric, or event\_bridge. | 

A policy can have at most 100 limits and at most 100 caps across all limits.

### Limit entry
<a name="gateway-policy-reference-limit-entry"></a>


| Field | Type | Description | 
| --- | --- | --- | 
| match | Selector | Optional. Names only the limit's group\_by keys, with exact values: no \*, no control character, no surrounding space. | 
| spend | Array of cap | Dollar caps. | 
| rate | Array of cap | Request-rate caps. | 

An entry has at least one cap. For each bucket, the matching entry that names the most keys decides its caps. Two entries that could both match a bucket are allowed only if one names every key the other names and more; otherwise it's an error.

### Cap
<a name="gateway-policy-reference-cap"></a>


| Field | Spend cap | Rate cap | 
| --- | --- | --- | 
| amount | Decimal string above 0, at most 9 decimal places, at most 9007199.254740991 | Whole number string from 1 to 9007199254740 | 
| unit | USD | requests. tokens is not available. | 
| period | See below | See below | 
| refill | windowed (default) or continuous | continuous (default) or windowed | 
| starts | Required with a duration period; not allowed with a named period | Same | 
+ `period` is `minute`, `hour`, `day`, `week`, or `month`, each starting at its boundary in UTC (a week on Monday, a month on the 1st), or an ISO 8601 duration of whole days, hours, and minutes from 1 minute to 30 days, such as `PT90M`, `P1DT12H`, or `P10D`.
+ `starts` is an instant such as `2026-12-01T00:00:00Z`. Before it, the cap counts and refuses nothing. A windowed duration's windows start from it.
+ `refill: windowed` adds the cap's amount at the start of each window, up to the cap's maximum balance. An overdrawn spend cap uses part or all of the refill to cover the overdraft. `continuous` refills it steadily over the period. A `month` cap must be `windowed`.
+ A spend cap refuses a request only once the bucket is overdrawn, because spend is charged after the response. A rate cap charges 1 on admission and refuses the request that would take it below 0.

## `routing`
<a name="gateway-policy-reference-routing"></a>

At most 32 rules in total.

### `weighted`
<a name="gateway-policy-reference-weighted"></a>

```json
{ "id": "split", "type": "weighted",
  "weights": [ { "provider": "bedrock-us", "weight": 70 }, { "provider": "my-endpoint", "weight": 30 } ] }
```


| Field | Type | Description | 
| --- | --- | --- | 
| id | String | Unique ID. | 
| weights | Array | At least one {provider, weight}. Each provider is a declared provider, named once. weight is at least 1. At most one Amazon Bedrock provider per rule. | 

A policy can activate only one `weighted` rule.

### `failover`
<a name="gateway-policy-reference-failover"></a>

```json
{ "id": "endpoint-to-bedrock", "type": "failover", "api": ["responses"],
  "model": "gpt-latest", "provider": "my-endpoint", "to": ["bedrock-us"], "sealed_reasoning": "hold" }
```

Sends a request whose attempt at one provider failed before it started to the same model on another provider, once. Every field is required.


| Field | Type | Description | 
| --- | --- | --- | 
| id | String | At most 64 bytes. | 
| api | Array | ["responses"], the only accepted value. Failover and circuit breaker rules apply to the Responses API only, so requests on Chat Completions and Messages are never moved by one. | 
| model | String | A model ID or an alias group's name. | 
| provider | String | A declared provider that serves the model on responses. At most 64 bytes. | 
| to | Array of string | 1 to 7 other declared providers that serve the model, none twice and not provider. A rule names at most one Amazon Bedrock provider across provider and to, so a hop can't reach Amazon Bedrock in another geography. A second Amazon Bedrock provider is refused at the to entry that names it. | 
| sealed\_reasoning | String | hold or strip. strip is refused where more than one custom provider lists the model on responses. | 

One `failover` rule per model and provider. A policy can have at most 32 routing rules.

### `circuit_breaker`
<a name="gateway-policy-reference-circuit-breaker"></a>

**Account opt-in.**

```json
{ "id": "cb-bedrock", "type": "circuit_breaker", "api": ["responses"],
  "model": "openai.gpt-oss-120b", "provider": "bedrock-us", "to": ["my-endpoint"],
  "open_when": { "health_below_percent": 80, "health_window": "PT10M" },
  "open_period": "PT1H", "close_after_successes": 3, "sealed_reasoning": "send" }
```


| Field | Type | Description | 
| --- | --- | --- | 
| id, api, model, provider, to |  | As for failover. A rule names at most one Amazon Bedrock provider across provider and to. | 
| open\_when.health\_below\_percent | Integer | 1 to 95. The share of successful outcomes below which the circuit opens (health, not a failure rate). | 
| open\_when.health\_window | String | ISO 8601 duration from 5 to 60 minutes, such as PT10M. | 
| open\_period | String | ISO 8601 duration from 1 to 12 hours, such as PT1H. | 
| close\_after\_successes | Integer | 3 to 100. | 
| sealed\_reasoning | String | Optional. send (default), strip, or stay. strip and stay are refused where more than one custom provider lists the model on responses. | 

For how these rules behave, see [Improve reliability with retries, failover, and circuit breakers](gateway-reliability.md).

## Example
<a name="gateway-policy-reference-example"></a>

A policy with two Amazon Bedrock geographies, an alias, a filter node, and a per-caller daily limit:

```json
{
  "schema_version": 1,
  "gateway": {
    "authorizers": [ {
      "type": "AWS_IAM",
      "credential_types": ["sigv4"],
      "identity": [
        { "label": "caller_id", "key": "aws:PrincipalArn" },
        { "label": "job_family", "key": "aws:PrincipalTag/job_family" }
      ]
    } ]
  },
  "models": {
    "resource_providers": [
      { "provider_id": "bedrock-us", "type": "connector", "connector_id": "bedrock-runtime", "geo": "us", "allow_provider_model_passthrough": true },
      { "provider_id": "bedrock-global", "type": "connector", "connector_id": "bedrock-runtime", "geo": "global", "allow_provider_model_passthrough": true }
    ],
    "user_models": {
      "model_groups": [ { "name": "claude-fast", "type": "alias", "model": "anthropic.claude-haiku-4-5" } ]
    },
    "target_filtering": [
      { "id": "contractors-us-only", "type": "drop_by_default",
        "scope": { "identity.job_family": "contractor" },
        "keep_if_any_match": [ { "provider": "bedrock-us" } ] }
    ],
    "limits": [
      { "id": "per-caller-daily", "group_by": ["identity.caller_id"],
        "entries": [ { "spend": [ { "amount": "25", "unit": "USD", "period": "day" } ] } ] }
    ],
    "routing": []
  }
}
```