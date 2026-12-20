

# Improve reliability with retries, failover, and circuit breakers

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

A gateway can retry a failed request on the same provider, send it once to the same model on a backup provider, and stop sending traffic to a provider that keeps failing. All three are off by default, and you turn each one on in the gateway policy. This page explains what each does, how they work together, and their limits.


| Feature | Where you set it | What it does | Availability | 
| --- | --- | --- | --- | 
| Same-provider retries | retry on a provider | Retries a failed attempt on the same provider and model | All accounts | 
| Failover | failover routing rule | After an attempt fails, sends the request once to the same model on a backup provider | All accounts | 
| Circuit breaker | circuit\_breaker routing rule | While a provider's recent health is poor, sends new requests to a backup before they are tried | Account opt-in | 

None of these features changes the model. A request is always served by the model it resolved to, and only the provider changes. To use a different model, change an alias (see [Route requests through a gateway](gateway-routing.md)).

## Order of operations
<a name="gateway-reliability-order"></a>

For each request, the gateway:

1. Picks the first provider (see [Route requests through a gateway](gateway-routing.md)). If a circuit breaker for that model and provider is open, it picks the breaker's backup instead.

1. Sends the request. If the attempt fails with a status the provider's `retry` list names, the gateway retries the same provider and model.

1. If the attempt still fails and a `failover` rule covers the model and provider, the gateway sends the request once to a backup provider. The backup gets no retries.

The gateway currently makes at most three attempts for a request. If both rules apply, it makes the initial attempt, retries once on the same provider, and then makes one attempt on the backup provider. Every attempt counts against your limits only for the work that was served. Retries and failover never bypass your spend or rate limits, and a backup whose limits have no room is skipped.

## Same-provider retries
<a name="gateway-reliability-retry"></a>

Add a `retry` list to any provider. Each entry names HTTP statuses and how many times to retry them:

```json
{
  "provider_id": "bedrock-us",
  "type": "connector",
  "connector_id": "bedrock-runtime",
  "geo": "us",
  "retry": [ { "on_status": [503, 529], "max_retries": 1 } ]
}
```
+ `on_status` lists one or more of `429`, `503`, and `529`. These statuses mean the provider refused the request before doing any work. Other statuses are refused when you create the policy version: another 5xx might mean the provider ran the request, so a retry could run and charge it twice, and another 4xx won't succeed on a retry.
+ `max_retries` is 0 to 2. Each status can appear in only one entry for a provider.
+ A policy can ask for at most 2 retries across all entries, but **the service limits each request to 1 retry** on Amazon Bedrock providers and on third-party endpoints, whatever the policy says.
+ Retries go to the same provider and model, never modify the request, and are charged only once, for the work served.
+ The gateway waits between attempts: a random wait of up to 8 seconds, and at most 10 seconds of waiting per request. It honors a provider's `Retry-After` of up to 2 seconds. A longer one ends the retries and is passed on to the caller. All retries must fit in 30 seconds from the request's arrival.

### What is retried on Amazon Bedrock providers
<a name="gateway-reliability-retry-bedrock"></a>

On a Amazon Bedrock provider, a listed status selects which failures to consider, but the gateway retries only a failure that it can prove didn't start:
+ Only capacity refusals at the start of a **streaming** request are retried. The gateway reports them as `503` on Chat Completions and Responses, and as `529` on Messages, so list `503` and `529`.
+ A Amazon Bedrock `429` is a quota refusal and is never retried. Listing `429` on a Amazon Bedrock provider has no effect, and the policy check warns you.
+ Non-streaming and background requests, requests that name an inference profile directly, requests with server-side tools, and errors after a response has started (including a `529` mid-stream) are never retried.

### What is retried on third-party endpoints
<a name="gateway-reliability-retry-third-party"></a>

On a third-party endpoint, listing a status is your statement that the endpoint didn't process a request that got that response. The gateway retries the endpoint's own `429`, `503`, or `529`, streamed or not, with these exceptions:
+ A response that arrives 5 seconds or more after the request was sent isn't retried, because the endpoint might have run it.
+ A `402`, or a `429` that says the account is out of quota or credit, is never retried. The gateway answers `424` with `third_party_quota_exhausted`, which only you can fix.
+ Connection, DNS, and TLS failures, timeouts, and anything after the endpoint starts its response aren't retried.
+ Retries for each endpoint are rationed. A newly started gateway host makes no retries for an endpoint until about 10 requests there have succeeded, and retries for each caller account are capped at about 6 a minute in a Region, after an initial burst of 30.

Because many SDKs back off on their own, list `429` on an endpoint only where one quick retry is better than the client's own backoff.

### Ask for fewer retries from a client
<a name="gateway-reliability-client-retries"></a>

A request can send `x-amzn-gateway-max-retries: <n>` to lower its retries. The header can only lower the policy's count, never raise it. `0` turns off retries for that request.

### Retry response headers
<a name="gateway-reliability-retry-headers"></a>

When a provider in the policy has a `retry` list, gateway responses carry:


| Header | Meaning | 
| --- | --- | 
| x-amzn-gateway-retries | The retries the gateway sent to the provider. It doesn't include the first attempt, a failover, or retries by your SDK. | 
| x-amzn-gateway-retries-effective | The retries this request was entitled to: the lowest of the policy's count, the service's per-request cap, and your x-amzn-gateway-max-retries. | 
| x-amzn-gateway-retry-reason | On a failed request only: why the gateway retried fewer times than the policy allows. Values are not\_retryable, retry\_unsafe, status\_not\_listed, client\_limited, retries\_suspended, retries\_throttled, and insufficient\_time. Treat a value you don't recognize as "no specific action". | 
| retry-after, retry-after-ms | How long to wait before resubmitting. | 
| x-should-retry | false when resubmitting immediately won't help, for example after the gateway used every retry or a failover already failed. | 

## Failover to a backup provider
<a name="gateway-reliability-failover"></a>

A `failover` rule sends a request whose attempt at one provider failed to the same model on another provider, once:

`api` is `["responses"]`. A failover rule applies to the Responses API only, so requests on Chat Completions and on Anthropic Messages are never failed over. A client that uses Messages, such as Claude Code, gets no failover through a gateway. Same-provider retries aren't limited this way and apply on every API. See [Same-provider retries](#gateway-reliability-retry).

```json
"routing": [
  {
    "id": "openai-to-bedrock",
    "type": "failover",
    "api": ["responses"],
    "model": "gpt-latest",
    "provider": "openai",
    "to": ["bedrock-us"],
    "sealed_reasoning": "strip"
  }
]
```


| Field | Description | 
| --- | --- | 
| id | A unique ID for the rule, at most 64 bytes. | 
| api | ["responses"]. Failover applies only to Responses API requests. | 
| model | A model ID, or the name of an alias group. The rule covers that model under every name callers send for it. | 
| provider | The provider whose failed attempt triggers the failover. | 
| to | 1 to 7 backup providers, in the order to try them. Each must serve the model on the Responses API. The gateway uses the first entry that passes its checks. | 
| sealed\_reasoning | Required. hold or strip. See [Encrypted reasoning](#gateway-reliability-reasoning). | 

A model and provider can have only one `failover` rule. A `routing` list holds at most 32 rules of all types.

### Which failures fail over
<a name="gateway-reliability-failover-when"></a>

A request fails over only when the failure proves the request didn't start and nothing has been sent to the caller yet:
+ **Fails over:** a provider's 5xx (including `529`), an endpoint's 3xx, or an endpoint's `429` that doesn't say the account is out of quota, each received within 5 seconds; or a failure to connect.
+ **Doesn't fail over:** any other 4xx; a `402` or an out-of-quota `429`; a failure received 5 seconds or more after the request was sent; a failure after the response started.
+ **Never moved:** requests that name a system inference profile directly, requests that store a response or continue a stored one, and Chat Completions and Messages requests.

### Checks before failover
<a name="gateway-reliability-failover-checks"></a>

The gateway sends the request to the first `to` entry that:
+ serves the model and can accept the request (for example, a third-party endpoint rejects requests with hosted tools such as `web_search`, which Codex sends by default);
+ can read the request's encrypted reasoning, or the rule's `strip` setting removes it;
+ has a closed circuit, if a circuit breaker tracks it;
+ has room in its spend and rate limits.

If no entry passes, the caller gets the first provider's failure, as it would without the rule.

### When failover fails
<a name="gateway-reliability-failover-fails"></a>

If the backup fails before its response starts, the caller gets the **first** provider's failure (status, body, and `Retry-After`), so callers don't see the backup's error. Once the backup's response has started, a failure reaches the caller as the backup's. A backup endpoint that accepts a request and doesn't answer holds the caller for up to 2 minutes for a streamed request and up to 15 minutes otherwise.

A backup that fails because of its own setup (its key, role, address, or model name) is tried on every failover until you fix it or remove it from `to`. Watch the `GatewayFailovers` and `GatewayInvocationAttempts` metrics for the backup. See [Monitor a gateway](gateway-monitoring.md).

### Routing rules and Amazon Bedrock geographies
<a name="gateway-reliability-failover-geo"></a>

No routing rule can move a request from one Amazon Bedrock provider to another, so no rule crosses Amazon Bedrock geographies. A `weighted` rule weights at most one Amazon Bedrock provider, and a `circuit_breaker` or `failover` rule names at most one across its `provider` and `to`. A second is refused when you validate the policy, at the weight or at the `to` entry that names it.

Rules aren't the only thing that decides which provider serves a request. If your policy declares more than one Amazon Bedrock provider, an alias has a target at each of them, and a limit with no room removes only the targets it counts. So a full cap on one geography's provider can leave an alias running in another. See [Set spend and rate limits](gateway-spend.md).

For resilience across Regions, use a cross-Region inference profile instead of a rule. A Amazon Bedrock provider's `geo` decides the profile, and the profile already moves a request between the Regions inside it. A provider whose `geo` is `global` gives the widest set of Regions. See [Amazon Bedrock providers](gateway-routing.md#gateway-routing-bedrock-providers) and [Route model inference requests across AWS Regions with cross-Region inference](cross-region-inference.md).

## Circuit breakers
<a name="gateway-reliability-breakers"></a>

Circuit breakers are an account opt-in feature. A `circuit_breaker` rule watches one model on one provider. When the provider's recent health falls below a threshold, the circuit opens and new requests for that model go to a backup before they're sent. After a while, the gateway tests the provider with real requests and closes the circuit when enough of them succeed.

Like a failover rule, a `circuit_breaker` rule's `api` is `["responses"]`, so it applies to the Responses API only.

```json
{
  "id": "cb-gpt-oss",
  "type": "circuit_breaker",
  "api": ["responses"],
  "model": "openai.gpt-oss-120b",
  "provider": "bedrock-us",
  "to": ["groq"],
  "open_when": { "health_below_percent": 80, "health_window": "PT10M" },
  "open_period": "PT1H",
  "close_after_successes": 3,
  "sealed_reasoning": "send"
}
```


| Field | Range | Description | 
| --- | --- | --- | 
| api | ["responses"] | Circuit breakers apply only to stateless Responses API requests. | 
| model |  | A model ID or alias name, as for a failover rule. | 
| provider |  | The provider whose circuit the rule controls. | 
| to | 1 to 7 | Backups, in order. A rule can name at most one Amazon Bedrock provider across provider and to. | 
| open\_when.health\_below\_percent | 1 to 95 | The circuit opens when the percentage of successful first attempts is below this value. This is health, not a failure rate: 80 opens the circuit when fewer than 80% succeed. | 
| open\_when.health\_window | PT5M to PT1H | The trailing window that health is measured over, as an ISO 8601 duration in whole minutes. | 
| open\_period | PT1H to PT12H | How long the circuit stays open before the gateway tests the provider again. | 
| close\_after\_successes | 3 to 100 | How many test requests in a row must succeed to close the circuit. | 
| sealed\_reasoning | send, strip, stay | See [Encrypted reasoning](#gateway-reliability-reasoning). | 

### How health is measured
<a name="gateway-reliability-health"></a>

Health is successes divided by successes plus failures, over `health_window`, counting only each request's first attempt at the provider.
+ **Counted as failures:** a provider's 5xx (including `529`), connection, TLS, DNS, and timeout failures, an endpoint's 3xx, and a response that breaks off after it starts.
+ **Not counted:** any 4xx (including `429`), refusals by the gateway itself (such as a spend-limit `429`), requests the caller abandoned, and requests that name an inference profile directly.
+ A first attempt that fails and then succeeds on a gateway retry counts as a failure. So a circuit can open while callers see their requests succeed.
+ Client resends count as new first attempts. An SDK that resends a failed call twice adds three outcomes.

The circuit opens only after the window holds a minimum number of outcomes: 5 per minute of `health_window`, up to 100 (25 at 5 minutes, 50 at 10 minutes, 100 from 20 minutes up). With steady traffic, a full outage opens a circuit about `health_window` × (1 − `health_below_percent` / 100) after it starts, for example 2 minutes at `PT10M` and `80`. A threshold below 50 opens late, and in a partial outage might not open at all.

### While a circuit is open
<a name="gateway-reliability-open"></a>
+ New requests go to the first `to` entry that can take them. They move further down `to` only while that entry can't take them (its own circuit is open, it can't serve the request, or its limits are full).
+ If no entry can take a request, it runs on the original provider and gets that provider's answer.
+ The circuit is either open or closed. No traffic is split between a provider and its backups, except for test requests.
+ Circuits are tracked per gateway, caller account, provider, and model. Accounts that share a gateway switch independently. All callers that present tokens count as the gateway owner's account and share one circuit.
+ Providers with the same endpoint URL share a circuit. Each Amazon Bedrock geography has its own circuit.

### How a circuit closes
<a name="gateway-reliability-close"></a>

After `open_period` (plus up to 25%, randomized), the gateway sends one real request to the provider as a test about every 5 minutes, backing off to 60 minutes after failed tests. The circuit closes after `close_after_successes` tests succeed in a row, and traffic returns to the provider immediately. A test request that fails before it starts moves to the serving backup. A test that fails any other way returns the provider's error to that caller.

### Circuit response headers
<a name="gateway-reliability-circuit-headers"></a>


| Header | Value | Who gets it | 
| --- | --- | --- | 
| x-amzn-gateway-circuit | probe when the request was a test request, open when it met an open circuit | Every caller | 
| x-amzn-gateway-provider | The provider\_id that answered | Callers in the gateway owner's account, including token callers | 

`x-amzn-gateway-provider` isn't limited to circuit breakers. It names the provider that answered whenever a circuit breaker moved or probed the request, a `stay` rule moved it, or a failover backup served it. A request whose circuit read closed and stayed closed, and that no `stay` rule or failover moved, carries neither header. A probe is the case to watch: the primary can answer it, and the response still carries both headers.

## Encrypted reasoning
<a name="gateway-reliability-reasoning"></a>

A provider can't read reasoning items that another provider encrypted. When a conversation moves between providers, `sealed_reasoning` decides what happens to those items:


| Value | Rules | Behavior | 
| --- | --- | --- | 
| send | Circuit breaker (default) | The request moves as sent and can fail at the new provider. A turn that carries Amazon Bedrock-encrypted reasoning isn't moved to an endpoint. Because Codex replays reasoning on every turn, only new Codex conversations move. | 
| stay | Circuit breaker | A turn that carries encrypted reasoning stays on the provider that produced it. Only new conversations move. | 
| hold | Failover | The request doesn't fail over if it carries reasoning the backup can't read, or asks for encrypted reasoning back (include: ["reasoning.encrypted\_content"]). Codex asks for this on every request, so under hold Codex requests never fail over. | 
| strip | Both | Before sending to a provider, the gateway removes the encrypted reasoning items that provider can't read, so a conversation can move and later return. The model answers without the removed reasoning. | 

Things to know about `strip`:
+ It applies to every stateless Responses request the rule governs, whether or not a circuit is open, so a conversation can return after a circuit closes.
+ Before a third-party endpoint, it also removes compaction summaries that Amazon Bedrock produced, and the context before the compaction point goes with them. The turn is answered from the turns after that point only, and the response doesn't say so. If you use Codex with a gateway that has endpoint targets, turn off remote compaction.
+ You can use `strip` and `stay` only when at most one third-party endpoint in the policy serves the model, because the gateway can't tell one endpoint's reasoning from another's.
+ If you later change `strip` to another value, conversations that `strip` moved fail on their next turn at the original provider (for models that read earlier turns' reasoning, until a new conversation starts).

## Things to consider
<a name="gateway-reliability-considerations"></a>
+ **Failover and circuit breakers are blunt tools.** Moving a request can fail conversations in flight, miss prompt caches when a circuit opens and again when it closes, and change what requests cost, because providers price the same model differently.
+ **"Same model" is your statement.** The gateway checks that each provider lists the model name, not that the providers behave the same. Output limits, tools, reasoning formats, and caching can differ.
+ **Stateful requests aren't moved.** Responses requests with `store: true` or `previous_response_id` run only on Amazon Bedrock, are never retried on another provider, and are never test requests. If no Amazon Bedrock provider serves the model, they're refused with `400`.
+ **IAM applies to every provider.** A caller that signs with IAM needs `bedrock:InvokeModel` on every provider that serves the model, not only the one it usually uses. A caller denied on any of them is refused every request for the model. See [Identity and access management for gateways](gateway-iam.md).
+ **Client retries add up.** Your SDK's retries happen on top of the gateway's. Clients that honor `x-should-retry` and `Retry-After` avoid redundant resends.
+ **Test first.** Use `SimulateGatewayPolicy` to check which providers a request is eligible for. See [How gateway policies work](gateway-policies.md).

## Example: an endpoint first, Amazon Bedrock as backup
<a name="gateway-reliability-example"></a>

This policy serves `gpt-latest` from an OpenAI endpoint, retries the endpoint's `503` and `529` once, and fails over to Amazon Bedrock.

```json
{
  "schema_version": 1,
  "gateway": {
    "authorizers": [{ "type": "AWS_IAM", "credential_types": ["sigv4"],
                      "identity": [{ "label": "caller_id", "key": "aws:PrincipalArn" }] }]
  },
  "models": {
    "resource_providers": [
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
        "operations": [{ "api": "responses", "models": [
          { "model": "openai.gpt-5.4", "endpoint_model": "gpt-5.4", "max_output_tokens": 32768,
            "rate_card_ref": { "id": "rc_examp234567abcdefghi" } } ] }],
        "retry": [ { "on_status": [503, 529], "max_retries": 1 } ]
      },
      { "provider_id": "bedrock-us", "type": "connector", "connector_id": "bedrock-runtime", "geo": "us" }
    ],
    "user_models": {
      "model_groups": [ { "name": "gpt-latest", "type": "alias", "model": "openai.gpt-5.4" } ]
    },
    "routing": [
      { "id": "openai-to-bedrock", "type": "failover", "api": ["responses"],
        "model": "gpt-latest", "provider": "openai", "to": ["bedrock-us"], "sealed_reasoning": "strip" }
    ]
  }
}
```