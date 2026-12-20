

# Route requests through a gateway

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

A gateway's policy decides where each request runs. You declare the providers that serve models (Amazon Bedrock and your own third-party endpoints), the model names callers can send, and the order the gateway tries providers in. This page explains how to declare providers, define aliases, split traffic across providers by weight, and route to third-party endpoints.

For what happens when a provider fails, see [Improve reliability with retries, failover, and circuit breakers](gateway-reliability.md). For who may use which model, see [Control model access](gateway-model-access.md).

## How routing works
<a name="gateway-routing-how"></a>

Each request names a model. The gateway resolves that name to one model, finds the declared providers that serve it, and puts them in order:

1. **Resolve the name.** The name is an alias you defined, a Amazon Bedrock system inference profile ID such as `us.anthropic.claude-haiku-4-5`, or a model that one of your third-party endpoints serves.

1. **Find the candidates.** Each declared provider that serves the resolved model is a candidate. Target filtering (see [Control model access](gateway-model-access.md)) can remove candidates for some callers. For an alias, a Amazon Bedrock provider that can't serve the model isn't simply left out; see the following note.

1. **Order the candidates.** Candidates follow the order the providers are declared in `resource_providers`, unless a `weighted` rule orders them by weight.

1. **Check limits.** The gateway sends the request to the first candidate whose spend and rate limits have room. A candidate whose limits are full is skipped for the next one.

**Important**  
For an alias, every declared Amazon Bedrock provider that survives target filtering must have an inference profile for the model that the caller can use in the Region, including a failover backup. If any one of them doesn't, the alias is refused with `400 gateway_model_not_served` and doesn't appear in the gateway's model listing, even when the other providers could serve it. Declaring a provider whose geography has no profile for a model therefore makes every alias naming that model unservable, so declare only the geographies that serve the models your aliases name.

A request runs on one model. The gateway never switches a request to a different model. When a provider fails, the gateway can retry it or send the request to the same model on another provider, but only if you configure that in the policy.

## Declare providers
<a name="gateway-routing-providers"></a>

`models.resource_providers` lists the providers a gateway can send requests to. A policy declares between 1 and 8 providers. Each has a unique `provider_id` made of lowercase letters, digits, and hyphens. Limits, routing rules, and response headers refer to a provider by this ID.

There are two kinds of provider:


| `type` | What it is | APIs it serves | 
| --- | --- | --- | 
| connector with connector\_id: "bedrock-runtime" | Amazon Bedrock models, through a cross-Region inference profile | Messages, Chat Completions, Responses | 
| custom | A third-party endpoint that you bring, called with an API key that you keep in AWS Secrets Manager | Responses only | 

### Amazon Bedrock providers
<a name="gateway-routing-bedrock-providers"></a>

A gateway serves Amazon Bedrock models only through system (cross-Region) inference profiles, never in a single Region. Each Amazon Bedrock provider declares a `geo`, the inference profile geography its requests run through. Valid values are `amer`, `apac`, `au`, `ca`, `eu`, `global`, `in`, `jp`, `us`, and `us-gov`. A `geo` is a geography, not an AWS Region name.

```json
"resource_providers": [
  { "provider_id": "bedrock-us",     "type": "connector", "connector_id": "bedrock-runtime", "geo": "us" },
  { "provider_id": "bedrock-global", "type": "connector", "connector_id": "bedrock-runtime", "geo": "global" }
]
```
+ You can declare several Amazon Bedrock providers, but each must have a different `geo`.
+ A model that the policy sends to `bedrock-us` runs as `us.<model ID>`, and Amazon Bedrock picks the Region inside that profile. It picks a Region for each model call a request makes, and doesn't report which Regions ran a request. For the Regions each geography uses, see [Route model inference requests across AWS Regions with cross-Region inference](cross-region-inference.md).
+ Amazon Bedrock traffic through a gateway counts against your account's cross-Region inference quotas.
+ A policy with no Amazon Bedrock provider serves no Amazon Bedrock models.

### Third-party endpoints
<a name="gateway-routing-third-party"></a>

A `custom` provider is an HTTPS endpoint that the gateway calls on your behalf, such as the OpenAI, Azure OpenAI, Groq, or Fireworks Responses API. You keep the endpoint's API key in Secrets Manager. The gateway reads it by assuming an IAM role that you create. See [Add a third-party endpoint](#gateway-routing-add-endpoint).

**Important**  
When a gateway sends a request to a third-party endpoint, the prompt and the response leave AWS, and that provider's terms, data retention, and pricing apply to them. Amazon Bedrock's data protections cover only requests that Amazon Bedrock models serve. If an alias has both kinds of provider, weighted routing, failover, or a circuit breaker can send a request for that alias to the external endpoint. To keep prompts for an alias within AWS, configure only Amazon Bedrock providers for that alias, including its backups.

```json
{
  "provider_id": "openai",
  "type": "custom",
  "endpoint": "https://api.openai.com/v1/responses",
  "endpoint_options": { "store": "force_false" },
  "credential_provider": {
    "credential_provider_type": "API_KEY",
    "api_key_credential_provider": {
      "provider_arn": "arn:aws:secretsmanager:us-east-1:111122223333:secret:gateway/openai-key-AbCdEf",
      "role_arn": "arn:aws:iam::111122223333:role/GatewayEndpointKeyReader"
    }
  },
  "operations": [
    {
      "api": "responses",
      "models": [
        { "model": "gpt-5.4-mini", "max_output_tokens": 4096, "rate_card_ref": { "id": "rc_examp234567abcdefghi" } }
      ]
    }
  ]
}
```


| Field | Required | Description | 
| --- | --- | --- | 
| endpoint | Yes | The full URL the gateway sends requests to, including the path, for example https://api.openai.com/v1/responses. It must use https:// and a public DNS name, and can't include a user name, password, query string, or fragment. The gateway calls the URL exactly as you write it. Maximum 512 bytes. | 
| credential\_provider | Yes | credential\_provider\_type must be API\_KEY. api\_key\_credential\_provider.provider\_arn is the ARN of the Secrets Manager secret, and role\_arn is the role that Amazon Bedrock assumes to read it. The role and the secret must be in the gateway's account. | 
| operations | Yes | One entry with api: "responses". Other APIs aren't available for third-party endpoints. | 
| operations[].models[].model | Yes | The model name that callers send and that limits and rules refer to. Lowercase letters, digits, ., \_, -, and :, at most 128 characters. | 
| operations[].models[].rate\_card\_ref | Yes | The rate card the model's usage is priced at for your spend limits. See [Pricing third-party traffic](#gateway-routing-pricing). | 
| operations[].models[].max\_output\_tokens | Yes | The model's output limit at this endpoint, from 1 to 1,048,576. The gateway sends it when a request names no output limit, and reserves spend for it. | 
| operations[].models[].endpoint\_model | No | The exact model string to send the endpoint, when it differs from model. For example, callers send groq-gpt-oss-20b and the gateway sends Groq openai/gpt-oss-20b. | 
| operations[].models[].max\_input\_tokens | No | The model's input limit, reported in model listings. The gateway doesn't enforce it. | 
| operations[].models[].omit | No | Request fields to remove before sending, for an endpoint that rejects them. Allowed values: parallel\_tool\_calls, reasoning, reasoning.summary, reasoning.generate\_summary, include, prompt\_cache\_key, safety\_identifier, metadata, truncation, top\_logprobs, stream\_options, service\_tier. | 
| endpoint\_options.store | No | force\_false (default) sends store: false so the endpoint doesn't keep the response. strip removes store from the request, for endpoints that reject it. | 
| retry | No | Same-provider retries. See [Improve reliability with retries, failover, and circuit breakers](gateway-reliability.md). | 

`model_mapping` and `private_endpoint` on a custom provider can be stored in a policy version but can't be activated. Activating a version that names `private_endpoint` is refused with the message that it can't be activated yet.

Because `private_endpoint` isn't available, **the endpoint you name has to be reachable from AWS over the internet**, with the credentials you supply. An endpoint that resolves only inside your VPC, including one behind AWS PrivateLink, or one reachable only on your own network, isn't reachable by the gateway. To use a service you keep private, put a publicly resolvable HTTPS endpoint in front of it and let its credentials control access.

## Name the models callers can send
<a name="gateway-routing-user-models"></a>

`models.user_models` controls the names callers can send:

```json
"user_models": {
  "model_groups": [
    { "name": "claude-default", "type": "alias", "model": "anthropic.claude-sonnet-4-5" },
    { "name": "openai.gpt-5.4", "type": "alias", "model": "openai.gpt-5.4" }
  ]
}
```

What a caller can send:
+ **An alias.** An `alias` group gives one model a name. The alias resolves to its model on every provider that serves it, and on a Amazon Bedrock provider it runs through that provider's `geo`. An alias's `model` is a foundation model ID, such as `anthropic.claude-sonnet-4-5`, not an inference profile ID. An alias name can't start with a geography prefix such as `us.`.
+ **A system inference profile**, such as `us.anthropic.claude-haiku-4-5` or its ARN, when `allow_provider_model_passthrough` is `true` and the policy declares a Amazon Bedrock provider. See [Requests that name an inference profile](#gateway-routing-direct-profiles).
+ **A third-party endpoint's model**, by its `model` name, when `allow_provider_model_passthrough` is `true`.

A caller can't send a bare Amazon Bedrock model ID such as `openai.gpt-5.4` unless an alias has exactly that name. To let existing applications keep sending a model ID unchanged, define an alias whose `name` and `model` are both that ID, as in the second group above. An application inference profile ARN isn't supported on a gateway.

`allow_provider_model_passthrough` is set on each resource provider, and a provider that omits it serves no direct model names, so a new policy serves only the aliases you define. There's no policy-wide setting: set the field to `true` on a provider to let callers name that provider's inference profiles or third-party models directly. See [Amazon Bedrock providers](#gateway-routing-bedrock-providers).

`alias` is the only model group type that can be activated. `bedrock_prompt_router` and `lambda_router` groups are refused at activation.

### Redirect a model ID to another model
<a name="gateway-routing-repoint"></a>

Because callers name an alias, you can change the model behind it without changing application code. Create a policy version in which the alias points at the new model, and activate it. For example, to move every caller of `claude-default` to a newer model:

```json
{ "name": "claude-default", "type": "alias", "model": "anthropic.claude-sonnet-4-6" }
```

Changing an alias's model also switches models for conversations already in progress. The new model has no prompt cache for them, so the next request in each conversation pays the full input price. Features such as tool use with reasoning settings can differ between models. Before you activate the version, test the new model with the tools your callers use, and repoint when traffic is low.

The change reaches every request within about 60 seconds of activation. Responses report the name the caller sent (the alias), so to see which model served a request, read the `GatewayInvocations` metric with the `RequestedModel` and `TargetModelId` dimensions, or the gateway logs. See [Monitor a gateway](gateway-monitoring.md).

### Requests that name an inference profile
<a name="gateway-routing-direct-profiles"></a>

A request that names a system inference profile directly, such as `global.anthropic.claude-haiku-4-5`, runs through exactly that profile:
+ It isn't weighted, retried, failed over, or moved by a circuit breaker. Amazon Bedrock's cross-Region inference is its only failover.
+ Model access rules and limits still apply to it.
+ The gateway requires a `bedrock-runtime` provider with the profile's `geo` and `allow_provider_model_passthrough` set to `true`. Without one, the gateway returns HTTP 400 `gateway_model_not_served`, even if a selector uses `"provider": "*"`. With a matching provider, limits and filters apply to that provider. If Amazon Bedrock doesn't offer the profile from the gateway's Region, the request can return HTTP 404.

## Split traffic across providers
<a name="gateway-routing-weighted"></a>

A `weighted` routing rule splits requests across providers in proportion to their weights:

```json
"routing": [
  {
    "id": "split-bedrock-openai",
    "type": "weighted",
    "weights": [
      { "provider": "bedrock-us", "weight": 90 },
      { "provider": "openai",     "weight": 10 }
    ]
  }
]
```

How weighting works:
+ **Weights are relative.** Each weight is a whole number of at least 1. A provider's share is its weight divided by the total of the weights of the providers that serve the requested model. Providers that the rule doesn't name follow the weighted ones, in declaration order.
+ **It applies only where the model has several providers.** A rule weights only the providers that serve the requested model. For the split to take effect, the same model must be served by more than one provider. For example, define an alias whose model a Amazon Bedrock provider and an endpoint both serve, under the same name.
+ **The split is best effort, not exact.** The gateway keeps requests that share a caller and a conversation prefix on the same provider. This sticky, cache-aware behavior helps prompt-cache hits and keeps a conversation on one provider. The cost is that the measured split can differ from the weights, especially with few callers or long conversations.
+ **Other rules take precedence.** A provider whose limits have no room is skipped. An open circuit breaker moves traffic to its backups. Both move traffic away from the weights.
+ **One Amazon Bedrock provider per rule.** A rule can weight at most one Amazon Bedrock provider, and a second is refused at its weight. No routing rule moves a request from one Amazon Bedrock provider to another, so no rule splits or falls back across geographies. For resilience across Regions, use a provider whose `geo` covers them, such as `global`. See [Amazon Bedrock providers](#gateway-routing-bedrock-providers).
+ **One weighted rule per policy** can be activated.
+ A request that continues a stored Responses conversation (`previous_response_id`) isn't weighted.

## Add a third-party endpoint
<a name="gateway-routing-add-endpoint"></a>

These steps add an OpenAI-compatible Responses endpoint as a provider.

1. **Store the endpoint's API key in Secrets Manager.** The secret value is a JSON object that holds the header the endpoint expects. The header name must be `authorization`, `api-key`, or `x-api-key`. A bare key isn't accepted.


<table>
<thead>
  <tr><th>Provider</th><th>Secret value</th></tr>
</thead>
<tbody>
  <tr><td>OpenAI, Groq, Fireworks, Databricks, OpenRouter</td><td><code>{"authorization": "Bearer &lt;provider key&gt;"}</code></td></tr>
  <tr><td>Azure OpenAI</td><td><code>{"api-key": "&lt;provider key&gt;"}</code></td></tr>
</tbody>
</table>


   ```bash
   aws secretsmanager create-secret --region us-east-1 \
     --name gateway/openai-key \
     --secret-string file://key.json
   ```

   You can use the default `aws/secretsmanager` key or a customer managed KMS key.

1. **Create a role that Amazon Bedrock assumes to read the secret.** The trust policy lets Amazon Bedrock assume the role only for your gateway. The external ID is the gateway's ARN.

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Effect": "Allow",
       "Principal": { "Service": "bedrock-mantle.amazonaws.com" },
       "Action": "sts:AssumeRole",
       "Condition": {
         "StringEquals": { "sts:ExternalId": "arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd" },
         "StringLike":   { "sts:RoleSessionName": "BedrockGatewayEndpoint-*" }
       }
     }]
   }
   ```

   Attach a permissions policy that allows `secretsmanager:GetSecretValue` on the secret. If the secret uses a customer managed key, also allow `kms:Decrypt` on that key, with a `kms:ViaService` condition for `secretsmanager.us-east-1.amazonaws.com`. To use one role for several gateways, list each gateway ARN in `sts:ExternalId`. Amazon Bedrock limits each session to the one secret the provider names, even if the role can read more. The gateway caches the key for about 10 minutes.

1. **Create a rate card for the endpoint's models and publish a version.** See [Manage third-party rate cards](gateway-routing-rate-cards.md).

1. **Add the provider to the policy** as shown in [Third-party endpoints](#gateway-routing-third-party), then create and activate a new policy version. The person who activates the version must have `iam:PassRole` permission on the key role. See [How gateway policies work](gateway-policies.md).

1. **Allow callers to use the endpoint.** Callers that sign requests with IAM need `bedrock:InvokeModel` on `arn:aws:bedrock:us-east-1:aws:external/inference`. You can narrow the permission with the `bedrock:ExternalEndpoint` and `bedrock:ExternalModelId` condition keys. See [Identity and access management for gateways](gateway-iam.md).

1. **Send a request** that names the endpoint's model:

   ```bash
   curl -sS --aws-sigv4 "aws:amz:us-east-1:bedrock" \
     --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
     -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
     -H "content-type: application/json" \
     https://bedrock-runtime.us-east-1.amazonaws.com/gateway/gw_EXAMPLE1234567890abcd/openai/v1/responses \
     -d '{"model": "gpt-5.4-mini", "input": "Say hello"}'
   ```

### What third-party endpoints support
<a name="gateway-routing-endpoint-support"></a>
+ The Responses API only. Messages and Chat Completions requests are served only by Amazon Bedrock providers.
+ Stateless requests only. The gateway doesn't store responses at an endpoint. A request that sets `store: true` or sends `previous_response_id` runs only on Amazon Bedrock. If no Amazon Bedrock provider serves the model, the request is refused with `400`.
+ Public HTTPS endpoints on port 443. Private connectivity isn't available.
+ The endpoint's own request checks still apply. For example, an endpoint that doesn't support a hosted tool such as `web_search` rejects requests that use it.

## Pricing third-party traffic
<a name="gateway-routing-pricing"></a>

The gateway prices Amazon Bedrock usage from a price list that AWS maintains for each Region. It carries Amazon Bedrock's published prices for the models it names, and a default rate for those it doesn't, so a model the list hasn't caught up with is still charged. See [How cost is calculated](gateway-spend.md#gateway-spend-cost). For a third-party endpoint, the gateway doesn't know the provider's prices, so you supply a rate card: US dollars per million tokens for each model, with `input`, `output`, and the optional `cached_input` and `cache_write` rates. If you leave out `cached_input`, cached input is priced at the `input` rate. If you leave out `cache_write`, cache writes are priced at the higher of `input` and `cached_input`.
+ The rate card only feeds your spend limits (see [Set spend and rate limits](gateway-spend.md)). The provider still bills you directly for the tokens you use.
+ Each model of a custom provider names a card with `rate_card_ref.id`. A policy can name at most 8 distinct rate cards.
+ Activation fails if a card doesn't exist, and warns for each model that the card doesn't price. The gateway serves that model, and its usage counts as zero dollars toward spend limits.
+ Gateways that use a rate card pick up newly published prices automatically.

To create and publish rate cards, see [Manage third-party rate cards](gateway-routing-rate-cards.md).

## Example: Amazon Bedrock and a third-party endpoint behind one alias
<a name="gateway-routing-example"></a>

This policy serves the alias `gpt-latest` from Amazon Bedrock and from an OpenAI endpoint, splits traffic 80/20, and caps spend at $50 a day per provider.

```json
{
  "schema_version": 1,
  "gateway": {
    "authorizers": [{
      "type": "AWS_IAM",
      "credential_types": ["sigv4"],
      "identity": [{ "label": "caller_id", "key": "aws:PrincipalArn" }]
    }]
  },
  "models": {
    "resource_providers": [
      { "provider_id": "bedrock-us", "type": "connector", "connector_id": "bedrock-runtime", "geo": "us" },
      {
        "provider_id": "openai",
        "type": "custom",
        "endpoint": "https://api.openai.com/v1/responses",
        "credential_provider": {
          "credential_provider_type": "API_KEY",
          "api_key_credential_provider": {
            "provider_arn": "arn:aws:secretsmanager:us-east-1:111122223333:secret:gateway/openai-key-AbCdEf",
            "role_arn": "arn:aws:iam::111122223333:role/GatewayEndpointKeyReader"
          }
        },
        "operations": [{
          "api": "responses",
          "models": [{ "model": "openai.gpt-5.4", "endpoint_model": "gpt-5.4", "max_output_tokens": 32768,
                       "rate_card_ref": { "id": "rc_examp234567abcdefghi" } }]
        }]
      }
    ],
    "user_models": {
      "model_groups": [{ "name": "gpt-latest", "type": "alias", "model": "openai.gpt-5.4" }]
    },
    "limits": [{
      "id": "daily-per-provider",
      "group_by": ["provider"],
      "entries": [{ "spend": [{ "amount": "50", "unit": "USD", "period": "day" }] }]
    }],
    "routing": [{
      "id": "split",
      "type": "weighted",
      "weights": [{ "provider": "bedrock-us", "weight": 80 }, { "provider": "openai", "weight": 20 }]
    }]
  }
}
```

Before you activate a policy like this, check the decisions it makes with `SimulateGatewayPolicy`. See [How gateway policies work](gateway-policies.md).