

# How gateway policies work

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

Everything a gateway enforces is written in its policy. This page explains how a policy document is structured, how you store it as an immutable version, how validation reports problems, how you activate and roll back versions, and how you test a policy with `SimulateGatewayPolicy` before it serves traffic.

## Policy lifecycle at a glance
<a name="gateway-policies-lifecycle"></a>

1. **Write** a policy document in JSON.

1. **Validate** it with `CreateGatewayPolicyVersion` and `dryRun: true`. Nothing is stored.

1. **Simulate** sample requests against the draft with `SimulateGatewayPolicy` (optional).

1. **Create** a version with `CreateGatewayPolicyVersion`. The version starts in `CREATING` and becomes `READY`.

1. **Activate** the version with `UpdateGateway` and `activePolicyVersion`. The gateway enforces it within about a minute.

1. **Roll back** by activating an earlier version, and **delete** versions you no longer need.

## Structure of a policy document
<a name="gateway-policies-structure"></a>

A policy document is one JSON object with three top-level fields:

```json
{
  "schema_version": 1,
  "gateway": {
    "authorizers": [ ... ],
    "resource_based_policy": { ... },
    "owner_role_arn": "arn:aws:iam::111122223333:role/..."
  },
  "models": {
    "resource_providers": [ ... ],
    "user_models": { ... },
    "target_filtering": [ ... ],
    "limits": [ ... ],
    "routing": [ ... ]
  }
}
```


| Field | What it holds | 
| --- | --- | 
| schema\_version | The version of the policy language. Must be 1. | 
| gateway | Settings that apply to the whole gateway: the one authorizer that authenticates callers and maps their identity labels, an optional IAM resource-based policy that controls who can use the gateway (including callers in other accounts), and an optional role for AWS Marketplace subscriptions. See [Authenticate callers to a gateway](gateway-authentication.md) and [Identity and access management for gateways](gateway-iam.md). | 
| models | Everything the gateway serves for model requests, on both the anthropic and openai paths and their model listings: where models come from (resource\_providers), the names callers can send (user\_models), which targets each caller may reach (target\_filtering), spend and rate caps (limits), and how requests are ordered across providers (routing). | 

The rules that apply everywhere in a document:
+ **Every object is closed.** A field that the language doesn't define, including a misspelling, is an error rather than being ignored. A duplicate key anywhere is also an error.
+ **Amounts are strings.** Write `"10"` or `"0.25"`, not `10`, so that every reader takes the same value from the same text.
+ **IDs are unique and lowercase.** Every `id` in `target_filtering`, `limits`, and `routing` is unique across all three, is made of lowercase letters, digits, and `-`, and is never `serve` or `refuse`.
+ **Size.** A document is at most 256 KiB of text.

For every policy field, its type, and its allowed values, see [Gateway policy reference](gateway-policy-reference.md). Gateway settings such as `loggingConfig` are configured separately. After changing log delivery, use `GetGateway` to verify which destination settings were saved. See [Destinations](gateway-monitoring-logs.md#gateway-monitoring-destinations).

## Policy versions
<a name="gateway-policies-versions"></a>

A policy version is an immutable, numbered copy of a document, stored under a gateway.
+ **Numbers.** Versions are numbered with decimal strings, `"1"`, `"2"`, and so on. Numbers increase and are never reused, even after you delete a version. Pass a version number as a string in every API call.
+ **Immutability.** You can't edit a version. To change a policy, create a new version and activate it.
+ **Stored as written.** `GetGatewayPolicyVersion` returns the document exactly as you sent it, byte for byte, so it compares equal to your source file. Only an embedded `resource_based_policy` can be rendered differently, with principals shown as IAM renders them.
+ **Creating a version doesn't change enforcement.** Only `UpdateGateway` changes which version a gateway enforces.
+ **Which version is active.** `GetGateway` returns `activePolicyVersion`. `GetGatewayPolicyVersion` and `ListGatewayPolicyVersions` don't say whether a version is active.

A version's `status` is one of the following:


| Status | Meaning | 
| --- | --- | 
| CREATING | Amazon Bedrock is setting the version up. Wait for READY before you activate it. | 
| READY | The version can be activated. | 
| FAILED | Setting the version up failed. statusReason says why. Delete it; it counts toward the version quota until you do. | 
| DELETING | Returned only by DeleteGatewayPolicyVersion, in its own answer. A read never returns this status, because the version is already gone. | 

`ListGatewayPolicyVersions` returns versions newest first, up to `maxResults` (1 to 1,000, default 100) per page. A page can hold fewer items even when more remain, so keep calling with `nextToken` until it is absent.

To list a gateway's policy versions:

```http
GET /gateways/gw_EXAMPLE1234567890abcd/policy-versions?maxResults=100
Host: bedrock.us-east-1.amazonaws.com
```

The response holds `policyVersionSummaries`, each with the version's number, its status, and when it was created, and a `nextToken` while more pages remain.

To see which version the gateway enforces:

```http
GET /gateways/gw_EXAMPLE1234567890abcd
Host: bedrock.us-east-1.amazonaws.com
```

The response's `activePolicyVersion` names it. The field is absent until you activate a version, so a gateway that has never had one serves no requests.

## Validate a policy
<a name="gateway-policies-validate"></a>

`CreateGatewayPolicyVersion` checks every document before it stores it. To check a document without storing anything, set `dryRun` to `true`. A dry run ignores `clientToken` and doesn't count toward the version quota.

```http
POST /gateways/gw_EXAMPLE1234567890abcd/policy-versions
Content-Type: application/json

{ "policyDocument": "<the document as a JSON string>", "dryRun": true }
```

The `policyDocument` field is a string that contains your JSON document, not a nested object.

The response has two lists of findings. Each finding has a `location`, a JSON path into your document such as `$.models.limits[1].entries[0].spend[0].amount` (or `$` for the whole document), and a `message`.


| List | Meaning | Effect | 
| --- | --- | --- | 
| errors | The document can't mean what it appears to say, for example a misspelled field, a value of the wrong type, two entries that both decide the same bucket, or a duplicate id. | A dry run returns them. Without dryRun, any error fails the request with ValidationException and nothing is stored. | 
| warnings | The document is valid but probably isn't what you intended, for example a model group that no caller can reach, a target filtering node that removes every target, a retry entry that can never fire, or an identity label that might hold personal data. | A warning never refuses a document. | 

Each list holds at most 100 findings.

**Important**  
A dry run returns HTTP 202 whether or not the document is valid. Check that `errors` is empty, not the status code.

### Warnings about activation
<a name="gateway-policies-activation-warnings"></a>

Some fields can be stored but not yet activated. When a document contains one, the first warning says so, for example:

```json
{
  "location": "$.models.orchestration",
  "message": "the policy can be stored but not activated as written: `orchestration` can't be activated yet; remove it"
}
```

Activation also runs checks that no dry run reports, such as whether a rate card that the policy names exists. A version with no warnings can still be refused at activation for those reasons.

## Activate a version
<a name="gateway-policies-activate"></a>

To make a version the one the gateway enforces, call `UpdateGateway` with `activePolicyVersion`:

```http
PATCH /gateways/gw_EXAMPLE1234567890abcd
Content-Type: application/json

{ "activePolicyVersion": "2", "expectedPolicyVersion": "1", "clientToken": "a1b2c3d4-..." }
```
+ **The version must be `READY`.** Activating one that isn't fails with `ConflictException`.
+ **Conditional activation.** Set `expectedPolicyVersion` to the version you believe is active now. If another version is active, the call fails with `ConflictException` and nothing changes. Use this to avoid overwriting a change someone else made. Omit it for a gateway that has no active version, or to switch regardless.
+ **Passing roles.** Activating a version requires `iam:PassRole` for each IAM role the version names, such as a `CUSTOM_JWT` authorizer's `role_arn`, a provider's credential role, or `owner_role_arn`. Creating the version doesn't check this; activation does.
+ **What activation refuses.** Activation refuses any field that [Gateway policy reference](gateway-policy-reference.md) doesn't document, and the error names the field. It also refuses a policy that asks for more than a gateway can enforce: more than one `weighted` routing rule, more than 100 caps across all limits, or a `rate_card_ref` whose rate card doesn't exist.
+ **Idempotency.** A retry with the same `clientToken` and request is safe. A retry that sets `activePolicyVersion` is authorized and checked again.

### How long activation takes
<a name="gateway-policies-activation-time"></a>

Activation returns as soon as the gateway records the new version, but each host that serves the gateway path picks up the change on its own schedule. Allow up to 60 seconds before you rely on the new version everywhere. During that time some requests can still be served under the previous version.

### What activation does to limit balances
<a name="gateway-policies-activation-balances"></a>

Activating a new version keeps each caller's running balance, unless the change alters what the balance means:
+ **Raising a cap** doesn't add the difference to a running balance. A caller who was refused stays refused until the cap refills or its period ends.
+ **Lowering a cap** clamps balances to the new amount, and a balance that is already overdrawn stays overdrawn.
+ **Changing a limit's `id`, `group_by`, period, `refill`, unit, or entry `match`**, or the authorizer's settings, starts new buckets at full capacity.
+ **Leaving a limit out** removes it along with its balances. If a later version has the limit again, including a rollback to a version that had it, the limit is treated as new, and every bucket starts full. Keep a limit in every version you activate, interim versions included, and raise its amount rather than removing it when you need to relax it for a while.

For details and how to unblock a caller, see [Set spend and rate limits](gateway-spend.md).

### Roll back
<a name="gateway-policies-rollback"></a>

To roll back, activate an earlier `READY` version. There is no separate rollback operation.

```http
PATCH /gateways/gw_EXAMPLE1234567890abcd

{ "activePolicyVersion": "1", "expectedPolicyVersion": "2" }
```

## Simulate a policy
<a name="gateway-policies-simulate"></a>

`SimulateGatewayPolicy` runs up to 10 sample requests against a policy and reports, for each one, whether it would be routed or refused, what the model name resolved to, which targets were kept or removed and why, and what each limit decided. A simulation serves nothing, charges nothing, and calls no model.

You can simulate one of three policies:


| `policy` | Simulates | 
| --- | --- | 
| { "activePolicy": {} } | The version the gateway enforces now | 
| { "policyVersion": "3" } | A stored version, whatever its status | 
| { "policyDocument": "<JSON string>" } | An unstored draft. It's checked as CreateGatewayPolicyVersion checks it, so a draft with errors is refused with ValidationException. A draft that passes can still be refused when you create it, because creation also checks your identity providers and roles. | 

### Describe a sample request
<a name="gateway-policies-sample-request"></a>

Each sample has:
+ `model`: the name as a caller would send it, such as `us.anthropic.claude-haiku-4-5` or an alias.
+ `api`: `MESSAGES`, `CHAT_COMPLETIONS`, or `RESPONSES`.
+ `caller`: the caller's attributes, keyed as the authorizer reads them, such as `aws:PrincipalArn`, `aws:userid`, `aws:PrincipalTag/team`, or `$.jwt.sub`. Put an attribute that holds a list, such as a token's `groups` claim, in `listAttributes`. Set `credentialType` to `SIGV4` (the default), `API_KEY`, or `JWT`. Nothing is authenticated, and no attribute is derived from another.
+ `assumedBalances` (optional): the remaining amount of specific caps, so you can ask what happens when a caller is out of budget. A cap you don't name is assumed to be full. For a spend cap, `remaining` can be negative, because spend is charged after the response and a cap refuses only once it is overdrawn.
+ `routingPins` (optional): for a `weighted` routing rule, the provider to treat as drawn, so results are repeatable.
+ `sampleId` (optional): a name that is echoed in the result.

```json
{
  "policy": { "policyVersion": "2" },
  "sampleRequests": [
    {
      "sampleId": "contractor-opus",
      "model": "claude-latest",
      "api": "MESSAGES",
      "caller": {
        "attributes": {
          "aws:PrincipalArn": "arn:aws:iam::111122223333:role/Contractor",
          "aws:PrincipalTag/job_family": "contractor"
        }
      }
    }
  ]
}
```

### Read the result
<a name="gateway-policies-simulate-result"></a>

Each result has a `decision` and the detail behind it:

```json
{
  "sampleId": "contractor-opus",
  "decision": {
    "result": "REFUSED",
    "httpStatus": 400,
    "errorCode": "gateway_unroutable_request",
    "summary": "..."
  },
  "resolvedModel": { "requested": "claude-latest", "type": "ALIAS", "models": ["anthropic.claude-opus-4-7"] },
  "caller": { "labels": { "caller_id": "arn:aws:iam::111122223333:role/Contractor", "job_family": "contractor" }, "missingLabels": [] },
  "targets": [
    { "target": { "model": "anthropic.claude-opus-4-7", "provider": "bedrock-us", "geo": "us" },
      "result": "FILTERED", "reason": { "filterNodeIds": ["contractors-no-opus"] } }
  ],
  "limits": [ ... ],
  "routing": [ ... ],
  "assumedBalanceEffects": [],
  "notConsidered": 0
}
```


| Field | What it tells you | 
| --- | --- | 
| decision.result | ROUTED or REFUSED. For ROUTED, firstTarget is the target tried first. For REFUSED, httpStatus and errorCode are what a real request would get. | 
| decision.summary | One or two sentences for people. The wording can change, so programs should read the other fields. | 
| resolvedModel | What the name resolved to: MODEL or ALIAS, and the models. | 
| caller.labels, caller.missingLabels | The identity labels the attributes produced, and the declared labels they didn't. A sample missing a label is refused with HTTP 403 and gateway\_identity\_claim\_missing. | 
| targets[] | Every target the name resolved to, in routing order, with ELIGIBLE, NO\_ROOM, UNKNOWN\_ROOM, UNAVAILABLE, FILTERED, or HELD\_FOR\_FAILOVER, and the limit or filter node that decided it. | 
| limits[] | Every limit in the policy and what it did: HAS\_ROOM, NO\_ROOM, UNKNOWN\_ROOM, NOT\_CHECKED, LABEL\_MISSING, UNCAPPED, NOT\_COUNTED, or NOT\_REACHED, with each bucket checked (dimensions) and each cap's amount and remaining. | 
| routing[] | Each weighted routing rule, with each option's weight and share. | 
| assumedBalanceEffects[], warnings[] | Whether each assumed balance was used. An assumption that changed nothing produces an ASSUMPTION\_NOT\_REACHED warning. | 

The response's `policyWarnings` lists the policy's own warnings, as a dry run would.

### Limits of simulation
<a name="gateway-policies-simulate-limits"></a>
+ **It checks the policy only.** It doesn't check the caller's IAM permissions on the gateway or its models (use the IAM policy simulator for those), or quotas enforced outside the policy, such as Amazon Bedrock service quotas.
+ A routed result identifies the provider selected by the policy. A live request can still fail if the model does not support the requested API. For example, a simulation can select a provider for Claude Haiku 4.5 on Responses, although the model requires Messages.
+ **It uses the attributes you give it.** Supply the values a real request produces. For example, for an IAM role session, `aws:PrincipalArn` is the role's ARN (`arn:aws:iam::111122223333:role/MyAppRole`), not the session's assumed-role ARN, and `aws:userid` is `<role ID>:<session name>`. If a simulation is routed but live requests are refused, compare the labels in `caller.labels` with what the caller really presents.
+ **Weighted routing is random** unless you pin it with `routingPins`.
+ **Balances are assumed, not read.** A simulation never reads real balances.

## Delete a policy version
<a name="gateway-policies-delete"></a>

```http
DELETE /gateways/gw_EXAMPLE1234567890abcd/policy-versions/1
```
+ You can delete any version except the active one, whatever its status. Deleting the active version fails with `ConflictException`; activate another version first.
+ The call returns HTTP 202 with the status `DELETING`. The version is gone by then: `GetGatewayPolicyVersion` returns `404` `ResourceNotFoundException`, `ListGatewayPolicyVersions` no longer lists it, a repeated delete returns `404`, and it no longer counts toward the version quota. There is no readable `DELETING` state to poll for.
+ The version number is never reused.
+ If the version is the only one that uses a particular `CUSTOM_JWT` authorizer configuration, wait about a minute after you activate another version before you delete it.

Deleting a gateway deletes all of its versions.

## Make requests safe to retry
<a name="gateway-policies-idempotency"></a>

`CreateGateway`, `CreateGatewayPolicyVersion`, `UpdateGateway`, and `UpdateGatewayLimitBalance` take a `clientToken`. A retry with the same token and the same request returns the original result. Reusing a token with a different request fails with `ValidationException`. A `CreateGatewayPolicyVersion` retry whose document differs only in formatting, such as whitespace or key order, counts as the same request.