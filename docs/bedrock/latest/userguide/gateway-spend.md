

# Set spend and rate limits

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

Use a gateway policy to set dollar and request limits for the whole gateway or for each user, team, model, or API. The gateway checks the applicable limits before admitting a request. When a dollar balance is overdrawn, the gateway refuses new requests covered by that limit before they reach a model. The final cost of a request is known only after it runs. Several requests admitted at the same time can each add to the overdraft. For details, see [When a request is charged](#gateway-spend-charging).

If you use Claude Code or Codex, see [Check your spend limit in a coding tool](#gateway-spend-coding-tools).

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
| provider | The provider that serves the request. | 

You can't group or match by `geo` or `region`. Each Amazon Bedrock provider in your policy already declares its own geography, so to cap a geography, group by `provider` or match the provider IDs that serve it.

**Important**  
A limit that counts one Amazon Bedrock provider doesn't stop an alias from being served by another one. A limit with no room removes only the targets it counts, so when a policy declares more than one Amazon Bedrock provider, a full cap on `bedrock-us` leaves the alias's `bedrock-global` target eligible and the request runs there. A caller that names the `us` inference profile directly has no other target, so it gets `429`. The two answers to the same cap look inconsistent and aren't.  
To cap traffic across geographies, name every provider in one limit, so they share a bucket rather than getting one each:  

```json
{
  "id": "all-bedrock-daily",
  "group_by": ["identity.caller_id"],
  "match": { "provider": ["bedrock-us", "bedrock-global"] },
  "entries": [ { "spend": [ { "amount": "50", "unit": "USD", "period": "day" } ] } ]
}
```
To keep an alias inside one geography instead, declare only that geography's Amazon Bedrock provider, or add a target filtering node that keeps only it. See [Control model access](gateway-model-access.md).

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
| starts | Required with a duration period; not allowed with a named period, which starts at its own UTC boundary. Written exactly as YYYY-MM-DDTHH:MM:SSZ, such as 2026-12-15T00:00:00Z. An offset such as \+09:00, or fractional seconds, is refused. | Same as spend. | 

Amounts are JSON strings, not numbers.

**Note**  
Token-per-minute caps (`"unit": "tokens"`) are not available. A policy that uses them is refused.

### Periods
<a name="gateway-spend-periods"></a>

`period` is one of:
+ A calendar period in UTC: `minute`, `hour`, `day`, `week` (starting Monday), or `month` (starting on the 1st).
+ An ISO 8601 duration of whole days, hours, and minutes, from one minute to 30 days, such as `PT6H` or `P10D`. A duration needs `starts`, and its windows are aligned to that instant. To make a cap reset at a local time, use a duration period with the equivalent UTC instant: `"period": "P1D"` with `"starts": "2026-12-10T15:00:00Z"` resets daily at midnight JST.

### Windowed and continuous refill
<a name="gateway-spend-refill"></a>
+ A `windowed` cap refills at the start of each period, up to the cap's amount. For a spend cap, the refill first pays off any overdraft from the previous period. For `period: day`, the refill occurs at 00:00 UTC.
+ `continuous`: the bucket refills steadily, at `amount` per `period`, up to `amount`. A rate cap of 60 requests per minute refills one request every second, which smooths bursts. Use a continuous spend cap, for example $1 per minute, to stop a burst of traffic from using a whole day's budget at once.

A `month` cap must be `windowed`, because a calendar month has no fixed length.

You can put several caps in one entry. For example, a daily dollar cap plus a per-minute request cap; a request needs room in each.

Whichever refill a cap uses, a burst can be refused for a few seconds even while the cap has room, because a cap is checked against its headroom rather than its balance. So a cap of 6 requests per hour can admit 5 when the requests arrive back to back, and all 6 when they are spaced out. See [When a request is charged](#gateway-spend-charging).

## How cost is calculated
<a name="gateway-spend-cost"></a>
+ **Amazon Bedrock models** are charged for the tokens the request actually used (input, output, and prompt-cache reads and writes). A model that the Region's gateway price list names is charged at that model's published on-demand price, for the service tier it ran in.
+ **A Amazon Bedrock model the price list doesn't name** is still served and still charged, at the default rate that the price list carries for the models it doesn't name. That rate is not the model's own price and can be higher or lower than it. Nothing in the response headers or in the gateway's log records marks a request charged this way, so a recently launched model can count against a dollar limit at an unrelated rate. Before you rely on a dollar limit to cap a newly available model, send one request and compare `bedrock.request.priced_cost` in your gateway logs with the model's price on the [Amazon Bedrock pricing page](https://aws.amazon.com/bedrock/pricing/).
+ **Third-party endpoint models** are charged at the price in the rate card that the model names in your policy. A model that its rate card doesn't price is charged $0, so dollar limits don't cap it. Activation warns you about each such model. Price every model before you rely on a dollar limit. See [Route requests through a gateway](gateway-routing.md).

### When a request is charged
<a name="gateway-spend-charging"></a>

A request is checked against your limits before it runs, but its dollar cost is known only once it has run:

1. **At admission**, a request charges $0 to each dollar limit and 1 request to each rate limit. A dollar limit admits the request as long as its headroom isn't overdrawn.

1. **While a response streams**, the cost of the input, and then of the output so far, is charged as it is produced.

1. **When the request ends**, the balance is corrected to the request's final cost.

As a result, **a dollar limit can go over its amount**. A request that costs more than the remaining balance is still served, and the balance goes negative. The next request is refused until the balance refills back to zero or above. Concurrent requests that were admitted together can each overdraw the balance in the same way. Set dollar amounts with this margin in mind, especially for long-running or high-output requests.

For a windowed spend cap, overspend carries into the next window. For example, if a $100 daily cap ends the day $8 overdrawn, the next day's $100 refill covers the $8 and leaves $92 available.

A rate limit charges each request exactly 1 at admission, never a fraction.

**A cap is checked against its headroom, not its balance.** Headroom is the balance minus a short-lived estimate of use from requests that were only just charged, and the estimate clears within a few seconds. So for a few seconds after a burst, a cap can refuse a request with `429 gateway_spending_limit_exceeded` even though its balance still has room. Nothing is lost when that happens: the charge is unchanged, no allowance is consumed, the refusal happens before any model is called, and the request is served when you send it again after the time in its `retry-after` header. On an estimate-driven refusal that wait is about a second, even when the cap's own period resets much later. `retry-after` is the earliest time the limit can admit the request, not a promise that it will: while the estimate is still clearing, consecutive retries a second apart can each be refused for a few seconds. When you test a small cap, space the requests about 5 seconds apart.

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

A limit with no room removes only the targets it counts. The request is refused before it runs when no target is left:
+ **HTTP status** `429`.
+ **Error body** in the shape of the API that was called (Anthropic Messages or OpenAI). The OpenAI `error.code` is `gateway_spending_limit_exceeded`. The message names the limit and the gateway, and says when to retry, for example:

  ```
  gateway_spending_limit_exceeded: The request exceeds spending limit per-session-daily of gateway arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd; retry after 2026-12-16T00:00:00Z.
  ```

  The code is `gateway_spending_limit_exceeded` for both spend and rate limits. The message differs: a rate limit reads `request limit` where a dollar limit reads `spending limit`. The retry clause reads `retry after 1 second` whenever `retry-after` is `1`, and an RFC 3339 instant otherwise; a refusal that names no retry time reads `, which resets at <time>.` instead.
+ `x-amzn-gateway-refusal: gateway_spending_limit_exceeded`, so a client or proxy can tell a gateway refusal from a model throttle without parsing the body.
+ `retry-after`: the seconds until the limit can first admit the request. For a daily windowed cap this can be many hours. When the wait is over 60 seconds, the response also carries `x-should-retry: false` so that the OpenAI and Anthropic SDKs don't resend automatically. Read those two together to tell the two kinds of refusal apart: about a second with no `x-should-retry` means the limit was refused on its headroom and a retry is served once the estimate clears, which the SDKs do on their own; a wait that names the period's reset, with `x-should-retry: false`, means the balance itself is spent.

### Limit headers
<a name="gateway-spend-limit-headers"></a>

Responses from a gateway, allowed or refused, report the limit that is closest to running out:


| Header | Description | 
| --- | --- | 
| x-amzn-gateway-arn | The gateway that governed the request. Sent alone when no limit applied. | 
| x-amzn-gateway-limit-name | The limit's id. On an allowed request, the limit with the highest used percentage; on a refusal, the limit that refused. | 
| x-amzn-gateway-limit | The cap's amount. | 
| x-amzn-gateway-limit-unit | usd or requests. | 
| x-amzn-gateway-limit-remaining | The headroom left, never shown below 0: the balance minus a short-lived estimate of use not yet added to it. For a dollar limit, this is before the current request's cost. On a request cap it can read a fraction for a few seconds after a burst, even though each request is charged exactly 1. Because the estimate clears, this value can rise a second or two later with nothing refilled in between. See [When a request is charged](#gateway-spend-charging). | 
| x-amzn-gateway-limit-used-percent | Percentage used, to one decimal place, rounded down. 100.0 means exhausted or overdrawn. | 
| x-amzn-gateway-limit-refill | daily, monthly, continuous, or windowed (any other window). | 
| x-amzn-gateway-limit-reset-at | Unix seconds when the current window ends. For a continuous limit, which has no window, this is when the limit would be full again if nothing more were charged. | 

These headers let an application show a user their remaining budget without a separate call.

**Coding tools.** On Messages requests, the gateway also reports limit status in `anthropic-ratelimit-unified-*` headers. For Codex, the gateway sends `x-codex-primary-used-percent`, `x-codex-primary-window-minutes`, and `x-codex-primary-reset-at`.

**Callers from other accounts.** If a caller is from an AWS account other than the gateway owner's, the gateway shows them limit headers and the limit's name only for limits grouped by an identity label, whose balance is theirs alone. For shared limits, such as an organization-wide cap, the caller sees a refusal message that names no limit or gateway.

## Check your spend limit in a coding tool
<a name="gateway-spend-coding-tools"></a>

These commands show how much of your individual gateway spend limit you've used. They don't show team or organization usage.
+ **Claude Code.** Run `/usage` in your gateway session.
+ **Codex.** Send a prompt through the gateway, then run `/status` in the same session.

## See what a caller has spent
<a name="gateway-spend-seeing"></a>

A gateway has no API that reports a balance on demand.
+ **Headroom at admission.** On an admitted request, `x-amzn-gateway-limit-remaining` shows how much room was available for the reported limit before the current request’s dollar charge. It includes a short-lived estimate of recent usage and displays zero for an overdrawn balance. See [Limit headers](#gateway-spend-limit-headers).
+ **What counted toward a caller's limit.** Query the gateway's log records to see the charges it applied to the limit.
+ **Billed inference costs by IAM principal.** Query your AWS Cost and Usage Report (CUR) 2.0 export as shown in [Set a spending limit and report costs by IAM principal](gateway-cost-by-principal.md).

Turn logging on as described in [Configure gateway request logging](gateway-monitoring-logs.md). A request's records reach your Amazon S3 bucket within about a minute of the request ending, and the `year=` through `hour=` folders are Hive-style partitions, so Amazon Athena can prune by time.

Each request that a limit charged writes one `bedrock.gateway.policy` record per limit, alongside the `bedrock.gateway.request` record that carries the caller's identity labels. To attribute spend to a caller, sum `bedrock.limit.request_charge` over a limit's `bedrock.limit.definition_id`, restrict the rows to the window you care about with `bedrock.limit.window_start` and `bedrock.limit.window_end`, and group by the `bedrock.identity.<label>` attribute that names the caller. The cap those charges count against is in the policy document, which `GetGatewayPolicyVersion` returns. For the full record reference, see [What a record contains](gateway-monitoring-logs.md#gateway-monitoring-record-contents).

To receive a notification when requests approach a limit, configure a CloudWatch alarm as described in [CloudWatch metrics](gateway-monitoring.md#gateway-monitoring-metrics).

**Important**  
Treat a total from the records as a floor rather than an exact balance, for three reasons. A credit added with `UpdateGatewayLimitBalance` raises a balance without writing a charge, so a bucket that was credited holds more than the records imply. Records can be missing: a request made in the first few minutes after you turn logging on or change the destination might have no record, and records are dropped while a destination is broken. And a limit that isn't grouped by an identity label counts every caller in one bucket, so one caller's charges are not that bucket's usage.

Don't read `bedrock.limit.used_after_request` as the current balance. It is measured when the request was admitted, so consecutive rows can repeat or fall, and for a shared bucket it includes other callers' charges.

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
+ Set `credit` to `{ "amount": "<n>" }` to specify an amount, or to `{ "full": {} }` to request the amount needed to fill the bucket. A single spend credit, including `full`, adds at most $1,000,000. A spend credit can have up to 9 decimal places. A rate credit is a whole number.
+ `result` in the response is `CREDITED`, `NOT_CREDITED` (nothing was applied; you can safely retry), or `UNKNOWN`.

Restrictions:
+ Only `windowed` caps whose period is `day`, `week`, or `month` can be credited. Continuous caps and duration periods can't.
+ The gateway counts credits separately for each bucket under each cap definition. Each bucket can receive up to 3 credits per daily window or 10 per weekly or monthly window. If you remove a cap and later restore it, each bucket under the restored cap starts a new credit count.
+ An `amount` can't be larger than the cap's own amount. A larger one is refused with `400 ValidationException` and the message "The credit amount is above the cap's amount." To give a caller more than the cap allows, first raise the cap's `amount` in a new policy version. See [Change limits safely](#gateway-spend-change).
+ Each AWS account can make about one balance update a second. A call sent sooner is refused with `429 ThrottlingException` and the message "Too many requests. Retry after a few seconds." Nothing is credited, so send the same request again after a short wait, and leave a few seconds between calls.

**Important**  
A credit pays off an overdrawn balance before it adds anything spendable. A dollar limit can go negative (see [When a request is charged](#gateway-spend-charging)), so crediting $30 to a caller who is $40 overdrawn leaves them $10 overdrawn and still refused, even though `result` is `CREDITED`. If the cap allows a $45 credit, applying it to the original $40 overdraft leaves $5 available.  
`dimensions` must match exactly the value the gateway reads for the caller. A value that matches no caller's bucket still returns `CREDITED`, but credits a bucket that no request uses, and the user stays refused.  
For an IAM caller, `aws:PrincipalArn` resolves to the IAM role ARN (including its path), not the STS assumed-role session ARN. `aws:userid` resolves to the role's unique ID and session name, such as `AROAEXAMPLEID:jane`. For an OIDC caller, a claim resolves to the value as the token states it.  
To find the right value, read it from the caller's logs (the `bedrock.identity.<label>` attributes in gateway logs) or run `SimulateGatewayPolicy` with the caller's attributes and read `results[].limits[].checks[].dimensions`. See [Monitor a gateway](gateway-monitoring.md).

## Change limits safely
<a name="gateway-spend-change"></a>

You change limits by creating and activating a new policy version. A new version takes up to a minute to be enforced on every request. When it is, existing balances behave as follows:


| Change | Effect on existing balances | 
| --- | --- | 
| Raise a cap's amount | The current balance is preserved. For example, if $10 remains when you raise a $50 daily cap to $100, the caller still has $10 for the current window. To increase that balance before the next refill, use [Add to a caller's balance](#gateway-spend-credit). | 
| Lower a cap's amount | The balance is reduced to the new amount if it was higher. An overdrawn balance stays overdrawn. | 
| Change a limit's id, group\_by, an entry's match, or a cap's period, refill, or unit | The limit is treated as new, and every bucket starts full. | 
| Change the authorizer's settings or identity labels | Every bucket starts fresh. Reverting the authorizer makes the old balances apply again. | 
| Leave a limit out of a version | The limit is removed along with its balances. If a later version has it again, including a rollback to a version that had it, the limit is treated as new, and every bucket starts full. Unlike the authorizer, going back to the earlier version doesn't bring the old balances back. | 
| Change starts | Changes when the cap counts. A continuous cap's balance is kept. | 

To give a refused user room right away, credit their balance with `UpdateGatewayLimitBalance`.

To keep callers' balances across a series of changes, include every limit in every version you activate. To relax a limit for a while, raise its amount instead of removing it.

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