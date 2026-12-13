

# Set spend and rate limits

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

Use limits in a gateway policy to cap how much your callers can spend, in US dollars, and how many requests they can send. You can apply a limit to the whole gateway, or keep a separate balance for each user, team, model, or API. A request that a limit has no room for is refused before it reaches a model.

## How limits work
<a name="gateway-spend-how"></a>

Limits are defined in the `models.limits` array of a gateway policy (see [How gateway policies work](gateway-policies.md)). Each limit counts the requests that it applies to and keeps one *bucket* (a running balance) for each distinct combination of the values it is grouped by.

```json
"limits": [
  {
    "id": "per-user-daily",
    "group_by": ["identity.caller_id"],
    "entries": [
      { "spend": [{ "amount": "25", "unit": "USD", "period": "day" }] }
    ]
  }
]
```

This limit gives every caller, identified by the `caller_id` identity label, their own $25 balance that resets at 00:00 UTC each day.

A limit has these fields:


| Field | Required | Description | 
| --- | --- | --- | 
| id | Yes | A name for the limit. It appears in response headers, error messages, logs, and metrics. Must be unique across the policy's target filtering, limits, and routing rules. | 
| group\_by | Yes | The keys whose values each get their own bucket. Use [] for one bucket shared by every request the limit counts. At most 8 keys, each listed once. | 
| match | No | Which requests the limit counts. If you leave it out, the limit counts every request through the gateway. | 
| entries | Yes | One or more entries, each holding the caps for the buckets it selects. | 

A request must have room in **every** limit that counts it. If any limit is out of room, the request is refused.

### Keys you can group and match by
<a name="gateway-spend-keys"></a>


| Key | Value | 
| --- | --- | 
| identity.<label> | The value of an identity label that the policy's authorizer declares, such as the caller's IAM role ARN or a claim from their OIDC token. See [Authenticate callers to a gateway](gateway-authentication.md). | 
| model | The model that serves the request, however the caller named it. | 
| user\_model | The model group (for example, an alias) the caller named. A request that names a model directly has no user\_model, so a limit keyed on user\_model never counts it. See [Control model access](gateway-model-access.md). | 
| api | The API the request was sent on: messages, chat\_completions, or responses. | 
| provider | The provider that serves the request. A request that names an inference profile whose geo no declared provider has is matched only by "provider": "\*" or by no provider selector. Under group\_by: ["provider"], all such requests share one bucket that the policy can't name. | 

You can't group or match by `geo` or `region`. Each Amazon Bedrock provider in your policy already declares its own geography, so to cap a geography, group by `provider` or match the provider IDs that serve it.

### Entries and specificity
<a name="gateway-spend-entries"></a>

An entry is `{ "match"?, "spend"?, "rate"? }` and must hold at least one cap. An entry's `match` can name only the limit's own `group_by` keys, and compares values exactly (no `*`).

When several entries match the same bucket, the entry that names the most keys decides that bucket's caps. This lets you set a default and then override it for specific values:

```json
{
  "id": "per-team-monthly",
  "group_by": ["identity.team"],
  "entries": [
    { "spend": [{ "amount": "500", "unit": "USD", "period": "month" }] },
    { "match": { "identity.team": "research" },
      "spend": [{ "amount": "5000", "unit": "USD", "period": "month" }] }
  ]
}
```

Every team gets $500 a month, except `research`, which gets $5,000. Two entries that could both decide the same bucket with the same number of keys, or where neither entry's keys include the other's, are refused when you create the policy version.

A limit's own `match` (not an entry's) can use `*` to stand for any run of characters, for example `"match": { "model": "anthropic.*" }`.

## Caps
<a name="gateway-spend-caps"></a>

Each entry holds a list of `spend` caps, a list of `rate` caps, or both.


| Field | Spend cap | Rate cap | 
| --- | --- | --- | 
| amount | A decimal string, such as "25" or "0.50", with up to 9 decimal places. Must be positive. | A whole number as a string, at least "1". | 
| unit | USD | requests | 
| period | See [Periods](#gateway-spend-periods). | See [Periods](#gateway-spend-periods). | 
| refill | windowed (default) or continuous | continuous (default) or windowed | 
| starts | Optional. The UTC instant the cap starts counting, such as 2026-12-15T00:00:00Z. Required with a duration period. | Same as spend. | 

Amounts are JSON strings, not numbers.

**Note**  
Token-per-minute caps (`"unit": "tokens"`) are not available. A policy that uses them is refused.

### Periods
<a name="gateway-spend-periods"></a>

`period` is one of:
+ A calendar period in UTC: `minute`, `hour`, `day`, `week` (starting Monday), or `month` (starting on the 1st).
+ An ISO 8601 duration of whole days, hours, and minutes, from one minute to 30 days, such as `PT6H` or `P10D`. A duration needs `starts`, and its windows are aligned to that instant.

### Windowed and continuous refill
<a name="gateway-spend-refill"></a>
+ `windowed`: the bucket is full at the start of each period and isn't refilled until the next period starts. A $25 daily windowed cap gives $25 at 00:00 UTC; once it's used, requests are refused until the next day.
+ `continuous`: the bucket refills steadily, at `amount` per `period`, up to `amount`. A rate cap of 60 requests per minute refills one request every second, which smooths bursts. Use a continuous spend cap, for example $1 per minute, to stop a burst of traffic from using a whole day's budget at once.

A `month` cap must be `windowed`, because a calendar month has no fixed length.

You can put several caps in one entry. For example, a daily dollar cap plus a per-minute request cap; a request needs room in each.

## How cost is calculated
<a name="gateway-spend-cost"></a>
+ **Amazon Bedrock models** are charged at the Region's published on-demand price for the model that served the request, for the service tier it ran in, using the tokens the request actually used (input, output, and prompt-cache reads and writes).
+ **Third-party endpoint models** are charged at the price in the rate card that the model names in your policy. A model that its rate card doesn't price is charged $0, so dollar limits don't cap it. Activation warns you about each such model. Price every model before you rely on a dollar limit. See [Route requests through a gateway](gateway-routing.md).
+ If a dollar limit applies to a request whose model has no price, the request is refused with HTTP 503 rather than served unmetered.

### When a request is charged
<a name="gateway-spend-charging"></a>

A request is checked against your limits before it runs, but its dollar cost is known only once it has run:

1. **At admission**, a request charges $0 to each dollar limit and 1 request to each rate limit. A dollar limit admits the request as long as its balance isn't overdrawn.

1. **While a response streams**, the cost of the input, and then of the output so far, is charged as it is produced.

1. **When the request ends**, the balance is corrected to the request's final cost.

As a result, **a dollar limit can go over its amount**. A request that costs more than the remaining balance is still served, and the balance goes negative. The next request is refused until the balance refills back to zero or above. Concurrent requests that were admitted together can each overdraw the balance in the same way. Set dollar amounts with this margin in mind, especially for long-running or high-output requests.

A rate limit charges each request at admission, so it refuses the request that would take its balance below zero.

### Limits fail closed
<a name="gateway-spend-fail-closed"></a>

If the gateway can't check your limits for a request, it refuses the request with HTTP 503 and the refusal code `admission_unavailable` instead of running it unmetered. Clients can retry these requests.

### Limits are per Region
<a name="gateway-spend-regional"></a>

A gateway, and every balance it keeps, belongs to one Region. A limit counts only the traffic that the gateway serves in that Region. Traffic sent through a gateway in another Region has its own balances.

## Examples
<a name="gateway-spend-examples"></a>

Each example shows only the `limits` array. For a complete policy, see [Getting started with Amazon Bedrock Gateway](gateway-getting-started.md).

**Example Per-session daily dollar limit**  

```json
"limits": [
  {
    "id": "per-session-daily",
    "group_by": ["identity.session_id"],
    "entries": [{ "spend": [{ "amount": "10", "unit": "USD", "period": "day" }] }]
  }
]
```

The session name comes from whoever assumes the role. A caller who assumes the role directly chooses it, so each new session name starts a new balance. To cap people who assume roles directly, give each person a role and key the limit on `aws:PrincipalArn`, or use a `CUSTOM_JWT` authorizer with a user claim.

**Example Per-team monthly dollar limit**  
Give each team, read from an OIDC token claim mapped to the label `team`, $2,000 a month, with a larger allowance for one team.  

```json
"limits": [
  {
    "id": "per-team-monthly",
    "group_by": ["identity.team"],
    "entries": [
      { "spend": [{ "amount": "2000", "unit": "USD", "period": "month" }] },
      { "match": { "identity.team": "platform" },
        "spend": [{ "amount": "10000", "unit": "USD", "period": "month" }] }
    ]
  }
]
```

**Example Organization-wide cap**  
One shared balance for everything the gateway serves: $50,000 a month, plus a continuous $100 an hour so a runaway job can't use the month's budget in an afternoon.  

```json
"limits": [
  {
    "id": "org-wide",
    "group_by": [],
    "entries": [{
      "spend": [
        { "amount": "50000", "unit": "USD", "period": "month" },
        { "amount": "100", "unit": "USD", "period": "hour", "refill": "continuous" }
      ]
    }]
  }
]
```

**Example Per-caller requests per minute**  
Let each caller send at most 60 requests a minute, refilling continuously.  

```json
"limits": [
  {
    "id": "per-caller-rpm",
    "group_by": ["identity.caller_id"],
    "entries": [{ "rate": [{ "amount": "60", "unit": "requests", "period": "minute" }] }]
  }
]
```

**Example Cap spend on a model alias**  
Cap spending through the alias `claude-eng-auto` at $1,000 a day, whichever model the alias points to. Requests that name a model directly aren't counted by this limit.  

```json
"limits": [
  {
    "id": "eng-auto-daily",
    "group_by": ["user_model"],
    "match": { "user_model": "claude-eng-auto" },
    "entries": [{ "spend": [{ "amount": "1000", "unit": "USD", "period": "day" }] }]
  }
]
```

To cap a model however callers name it, key the limit on `model` instead of `user_model`.

## What happens when a limit is reached
<a name="gateway-spend-reached"></a>

When a limit has no room, the request is refused before it runs:
+ **HTTP status** `429`.
+ **Error body** in the shape of the API that was called (Anthropic Messages or OpenAI). The OpenAI `error.code` is `gateway_spending_limit_exceeded`. The message names the limit and the gateway, and says when to retry, for example:

  ```
  gateway_spending_limit_exceeded: The request exceeds spending limit per-session-daily of gateway arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd; retry after 2026-12-16T00:00:00Z.
  ```

  The code is `gateway_spending_limit_exceeded` for both spend and rate limits.
+ `x-amzn-gateway-refusal: gateway_spending_limit_exceeded`, so a client or proxy can tell a gateway refusal from a model throttle without parsing the body.
+ `retry-after`: the seconds until the limit can first admit the request. For a daily windowed cap this can be many hours. When the wait is over 60 seconds, the response also carries `x-should-retry: false` so that the OpenAI and Anthropic SDKs don't resend automatically.

### Limit headers
<a name="gateway-spend-limit-headers"></a>

Responses from a gateway, allowed or refused, report the limit that is closest to running out:


| Header | Description | 
| --- | --- | 
| x-amzn-gateway-arn | The gateway that governed the request. Sent alone when no limit applied. | 
| x-amzn-gateway-limit-name | The limit's id. On an allowed request, the limit with the highest used percentage; on a refusal, the limit that refused. | 
| x-amzn-gateway-limit | The cap's amount. | 
| x-amzn-gateway-limit-unit | usd or requests. | 
| x-amzn-gateway-limit-remaining | The balance left, never shown below 0. For a dollar limit, this is the balance before the current request's cost. | 
| x-amzn-gateway-limit-used-percent | Percentage used, to one decimal place, rounded down. 100.0 means exhausted or overdrawn. | 
| x-amzn-gateway-limit-refill | daily, monthly, continuous, or windowed (any other window). | 
| x-amzn-gateway-limit-reset-at | Unix seconds when the current window ends. | 

These headers let an application show a user their remaining budget without a separate call.

**Coding tools.** On the Anthropic Messages path, the gateway also sends the `anthropic-ratelimit-unified-*` headers that Claude Code reads, so Claude Code shows its own usage warnings (from 75% used) and limit message. For Codex, the gateway sends `x-codex-primary-used-percent`, `x-codex-primary-window-minutes`, and `x-codex-primary-reset-at`. See [Send requests through a gateway](gateway-send-requests.md).

**Callers from other accounts.** If a caller is from an AWS account other than the gateway owner's, the gateway shows them limit headers and the limit's name only for limits grouped by an identity label, whose balance is theirs alone. For shared limits, such as an organization-wide cap, the caller sees a refusal message that names no limit or gateway.

## Add to a caller's balance
<a name="gateway-spend-credit"></a>

Use `UpdateGatewayLimitBalance` to add funds or requests to one bucket of one cap in the gateway's active policy version, for example to unblock a user who ran out. The credit is added to the current window's balance. It doesn't change the cap, restart its period, or raise the balance above the cap's amount.

```http
POST /gateways/gw_EXAMPLE1234567890abcd/limit-balance
Host: bedrock.us-east-1.amazonaws.com

{
  "limitId": "per-session-daily",
  "dimensions": { "identity.session_id": "AROAEXAMPLEID:jane" },
  "cap": { "kind": "SPEND", "unit": "USD", "period": "day", "refill": "WINDOWED" },
  "credit": { "amount": "5" },
  "reason": "Approved by manager",
  "clientToken": "6f1c2b0e-2d0b-4a7e-9a52-1b5b0d1f7c11"
}
```
+ `dimensions` names one value for each of the limit's `group_by` keys.
+ `cap` identifies the cap in the decisive entry: `kind` is `SPEND` or `RATE`, `unit` is `USD` or `REQUESTS`, and `refill` is `WINDOWED`.
+ `credit` is either `{ "amount": "<n>" }` or `{ "full": {} }`, which refills the bucket to the cap's amount. A spend credit can have up to 9 decimal places; a rate credit is a whole number.
+ `result` in the response is `CREDITED`, `NOT_CREDITED` (nothing was applied; you can safely retry), or `UNKNOWN`.

Restrictions:
+ Only `windowed` caps whose period is `day`, `week`, or `month` can be credited. Continuous caps and duration periods can't.
+ Each bucket of a cap can be credited at most 3 times per daily window and 10 times per weekly or monthly window.
+ A single credit can add at most $1,000,000.

**Important**  
`dimensions` must match exactly the value the gateway reads for the caller. A value that matches no caller's bucket still returns `CREDITED`, but credits a bucket that no request uses, and the user stays refused.  
For an IAM caller, `aws:PrincipalArn` resolves to the IAM role ARN (including its path), not the STS assumed-role session ARN. `aws:userid` resolves to the role's unique ID and session name, such as `AROAEXAMPLEID:jane`. For an OIDC caller, a claim resolves to the value as the token states it.  
To find the right value, read it from the caller's logs (the `bedrock.identity.<label>` attributes in gateway logs) or run `SimulateGatewayPolicy` with the caller's attributes and read `results[].limits[].checks[].dimensions`. See [Monitor a gateway](gateway-monitoring.md).

## Change limits safely
<a name="gateway-spend-change"></a>

You change limits by creating and activating a new policy version. A new version takes up to a minute to be enforced on every request. When it is, existing balances behave as follows:


| Change | Effect on existing balances | 
| --- | --- | 
| Raise a cap's amount | The current balance is kept; it isn't topped up by the difference. Raising a $50 cap to $100 doesn't add $50 to a user who has used $40. A refused user stays refused until the cap refills. | 
| Lower a cap's amount | The balance is reduced to the new amount if it was higher. An overdrawn balance stays overdrawn. | 
| Change a limit's id, group\_by, an entry's match, or a cap's period, refill, or unit | The limit is treated as new, and every bucket starts full. | 
| Change the authorizer's settings or identity labels | Every bucket starts fresh. Reverting the authorizer makes the old balances apply again. | 
| Change starts | Changes when the cap counts. A continuous cap's balance is kept. | 

To give a refused user room right away, credit their balance with `UpdateGatewayLimitBalance`.

Before you activate a version, use `SimulateGatewayPolicy` to check which limits a request would be counted against and whether it would be refused. You can pass `assumedBalances` to ask what happens when a caller is out of budget, without spending anything. See [How gateway policies work](gateway-policies.md).

## Limits and quotas
<a name="gateway-spend-quotas"></a>


| Resource | Quota | 
| --- | --- | 
| Limits per policy | 100 | 
| Entries per limit | 100 | 
| group\_by keys per limit | 8 | 
| Active buckets per account, per Region | 100,000 by default. You can request an increase up to 1,000,000. | 

A request that would create a new bucket past your account's bucket quota is refused with HTTP 400, `x-amzn-ErrorType: ServiceQuotaExceededException`, and the refusal code `gateway_bucket_quota_exceeded`. Requests that only use existing buckets are unaffected. For example, a per-user daily limit uses one bucket per active user. See [Quotas for Amazon Bedrock Gateway](gateway-quotas.md).