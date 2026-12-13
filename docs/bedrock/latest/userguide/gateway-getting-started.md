

# Getting started with Amazon Bedrock Gateway

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

In this tutorial you create a gateway, give it a policy that limits each IAM role session to $10 a day, send a request through it, read the limit headers on the response, and then clean up. It takes about 15 minutes.

## Prerequisites
<a name="gateway-getting-started-prerequisites"></a>

Before you start, make sure you have the following:
+ **Preview access.** Your AWS account must be admitted to the Amazon Bedrock Gateway preview in the Region you use. Until it is, every gateway operation returns `ValidationException` with the message `The requested operation is not recognized by the service.`
+ **A Region where the gateway path is served.** This tutorial uses `us-east-1`. Replace it with your Region throughout.
+ **Access to the model.** This tutorial calls Anthropic Claude Haiku 4.5 through the `us` system inference profile, `us.anthropic.claude-haiku-4-5`. Your account must be able to use that profile in Amazon Bedrock.
+ **curl and jq.** The examples use curl 7.75 or later, which can sign requests with AWS Signature Version 4, and `jq` to build JSON. Export credentials for the IAM role you'll use:

  ```bash
  export AWS_REGION=us-east-1
  export AWS_ACCESS_KEY_ID=...
  export AWS_SECRET_ACCESS_KEY=...
  export AWS_SESSION_TOKEN=...
  CP="https://bedrock.${AWS_REGION}.amazonaws.com"
  RT="https://bedrock-runtime.${AWS_REGION}.amazonaws.com"
  SIGN=(--aws-sigv4 "aws:amz:${AWS_REGION}:bedrock" --user "${AWS_ACCESS_KEY_ID}:${AWS_SECRET_ACCESS_KEY}" -H "x-amz-security-token: ${AWS_SESSION_TOKEN}")
  ```
+ **IAM permissions.** The role that manages the gateway needs the gateway control plane actions. The role that sends requests needs `bedrock:InvokeModel` on the gateway and on the model it runs, and `bedrock:ListGatewayModels` to list models. In this tutorial one role does both. An example identity policy:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "ManageGateways",
        "Effect": "Allow",
        "Action": [
          "bedrock:CreateGateway", "bedrock:GetGateway", "bedrock:ListGateways",
          "bedrock:UpdateGateway", "bedrock:DeleteGateway",
          "bedrock:CreateGatewayPolicyVersion", "bedrock:GetGatewayPolicyVersion",
          "bedrock:ListGatewayPolicyVersions", "bedrock:DeleteGatewayPolicyVersion",
          "bedrock:SimulateGatewayPolicy", "bedrock:DeleteResourcePolicy"
        ],
        "Resource": "*"
      },
      {
        "Sid": "UseGateway",
        "Effect": "Allow",
        "Action": ["bedrock:InvokeModel", "bedrock:ListGatewayModels"],
        "Resource": "arn:aws:bedrock:us-east-1:111122223333:gateway/*"
      },
      {
        "Sid": "UseModelThroughProfile",
        "Effect": "Allow",
        "Action": "bedrock:InvokeModel",
        "Resource": [
          "arn:aws:bedrock:us-east-1:111122223333:inference-profile/us.anthropic.claude-haiku-4-5",
          "arn:aws:bedrock:*::foundation-model/anthropic.claude-haiku-4-5"
        ]
      }
    ]
  }
  ```

  Storing a policy version also needs `bedrock:DeleteResourcePolicy` on the gateway, which is why it appears above. For the full list of actions and condition keys, see [Identity and access management for gateways](gateway-iam.md).

## Step 1: Create a gateway
<a name="gateway-getting-started-create"></a>

Create a gateway with a name of 1 to 30 letters and digits, with single hyphens between them.

```bash
curl -sS "${SIGN[@]}" -X POST "$CP/gateways" \
  -H 'content-type: application/json' \
  --data-binary "{\"name\": \"getting-started\", \"description\": \"Tutorial gateway\", \"clientToken\": \"$(uuidgen)\"}"
```

The call returns HTTP 202:

```json
{
  "gatewayId": "gw_EXAMPLE1234567890abcd",
  "gatewayArn": "arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd",
  "status": "ACTIVE",
  "createdAt": "2026-12-09T17:00:00Z"
}
```

Save the ID:

```bash
GW=gw_EXAMPLE1234567890abcd
```

A gateway is ready when its status is `ACTIVE`. If the response shows `CREATING`, call `GetGateway` until it shows `ACTIVE`:

```bash
curl -sS "${SIGN[@]}" "$CP/gateways/$GW" | jq '{status, activePolicyVersion}'
```

The new gateway has no active policy version, so it serves no requests yet.

## Step 2: Write a policy
<a name="gateway-getting-started-write-policy"></a>

Save the following policy as `policy.json`. It does three things:
+ **Authorizer.** Callers sign requests with SigV4. The gateway labels each caller's IAM role ARN as `caller_id` and each role session as `session_id`.
+ **Provider.** Amazon Bedrock models are served through the `us` system inference profiles. Passthrough defaults to `false` at `models.user_models.allow_provider_model_passthrough` and at each provider when both are omitted. A connector or custom provider may set the same optional field; its explicit value wins over the top-level value, so providers can independently opt in or out. For Amazon Bedrock, an effectively enabled provider serves direct inference profiles only for the exact `geo` it declares; an undeclared or disabled geo is refused before model lookup. With passthrough on, callers can name any system inference profile they can use, such as `us.anthropic.claude-haiku-4-5`.
+ **Limit.** Each role session can spend $10 a day (UTC).

```json
{
  "schema_version": 1,
  "gateway": {
    "authorizers": [
      {
        "type": "AWS_IAM",
        "credential_types": ["sigv4"],
        "identity": [
          { "label": "caller_id",  "key": "aws:PrincipalArn" },
          { "label": "session_id", "key": "aws:userid" }
        ]
      }
    ]
  },
  "models": {
    "resource_providers": [
      { "provider_id": "bedrock-us", "type": "connector", "connector_id": "bedrock-runtime", "geo": "us" }
    ],
    "user_models": { "allow_provider_model_passthrough": true, "model_groups": [] },
    "limits": [
      {
        "id": "per-session-daily",
        "group_by": ["identity.session_id"],
        "entries": [
          { "spend": [ { "amount": "10", "unit": "USD", "period": "day" } ] }
        ]
      }
    ],
    "routing": []
  }
}
```

Amounts are JSON strings, such as `"10"`, not numbers.

## Step 3: Validate the policy
<a name="gateway-getting-started-validate"></a>

Run `CreateGatewayPolicyVersion` with `dryRun` set to `true`. A dry run runs every check and stores nothing. The `policyDocument` field is the document as a JSON *string*, so build the request body with `jq`:

```bash
jq -n --rawfile doc policy.json '{policyDocument: $doc, dryRun: true}' > dry-run.json
curl -sS "${SIGN[@]}" -X POST "$CP/gateways/$GW/policy-versions" \
  -H 'content-type: application/json' --data-binary @dry-run.json
```

A dry run returns HTTP 202 whether or not the policy is valid, so read the `errors` array, not the status code. A valid policy returns an empty array:

```json
{ "errors": [], "warnings": [] }
```

An invalid policy returns each problem with a JSON path into your document. For example, a negative amount returns:

```json
{
  "errors": [
    { "location": "$.models.limits[0].entries[0].spend[0].amount",
      "message": "`-5` carries a sign, and every decimal here is a capacity, a rate or a price" }
  ],
  "warnings": []
}
```

Fix every error and run the dry run again before you continue.

## Step 4: Create a policy version
<a name="gateway-getting-started-create-version"></a>

Send the same document without `dryRun`:

```bash
jq -n --rawfile doc policy.json --arg token "$(uuidgen)" \
  '{policyDocument: $doc, description: "Ten dollars a day per session", clientToken: $token}' > create.json
curl -sS "${SIGN[@]}" -X POST "$CP/gateways/$GW/policy-versions" \
  -H 'content-type: application/json' --data-binary @create.json
```

The call returns HTTP 202 with the new version number and the status `CREATING`:

```json
{ "policyVersion": "1", "status": "CREATING", "warnings": [], "createdAt": "2026-12-09T17:01:00Z" }
```

If the document has errors, the call fails with `ValidationException` and nothing is stored.

## Step 5: Wait for the version to be ready
<a name="gateway-getting-started-wait"></a>

A version can be activated when its status is `READY`. Poll `GetGatewayPolicyVersion`:

```bash
until [ "$(curl -sS "${SIGN[@]}" "$CP/gateways/$GW/policy-versions/1" | jq -r .status)" = READY ]; do sleep 2; done
```

If the status becomes `FAILED`, read `statusReason`, then delete the version. A failed version counts toward the version quota until you delete it.

## Step 6: Activate the version
<a name="gateway-getting-started-activate"></a>

Make version 1 the gateway's active version with `UpdateGateway`:

```bash
curl -sS "${SIGN[@]}" -X PATCH "$CP/gateways/$GW" \
  -H 'content-type: application/json' \
  --data-binary "{\"activePolicyVersion\": \"1\", \"clientToken\": \"$(uuidgen)\"}"
```

```json
{
  "gatewayId": "gw_EXAMPLE1234567890abcd",
  "gatewayArn": "arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd",
  "activePolicyVersion": "1",
  "updatedAt": "2026-12-09T17:01:30Z"
}
```

Activation also runs checks that a dry run doesn't. If activation is refused, the error names the field to change. For details, see [Activate a version](gateway-policies.md#gateway-policies-activate).

**Important**  
Wait about a minute before you test. A newly activated version can take up to 60 seconds to be enforced on every host that serves the gateway. Until then, some requests might be answered under the previous state, which for a new gateway is a refusal with `gateway_not_configured`.

## Step 7: Send a request through the gateway
<a name="gateway-getting-started-send"></a>

Send an Anthropic Messages request on the gateway path. Name the system inference profile, not the bare model ID:

```bash
curl -sS -D headers.txt "${SIGN[@]}" -X POST "$RT/gateway/$GW/anthropic/v1/messages" \
  -H 'content-type: application/json' -H 'anthropic-version: 2023-06-01' \
  --data-binary '{"model": "us.anthropic.claude-haiku-4-5", "max_tokens": 64,
                  "messages": [{"role": "user", "content": "Reply with just: hello"}]}'
```

The body is a normal Anthropic Messages response:

```json
{
  "type": "message",
  "role": "assistant",
  "model": "us.anthropic.claude-haiku-4-5",
  "content": [{ "type": "text", "text": "hello" }],
  "stop_reason": "end_turn",
  "usage": { "input_tokens": 12, "output_tokens": 4 }
}
```

To call an OpenAI model such as `us.openai.gpt-5.4`, send the Responses shape to `$RT/gateway/$GW/openai/v1/responses` or the Chat Completions shape to `$RT/gateway/$GW/openai/v1/chat/completions`. Anthropic Claude models are served on the Messages path only. For Responses, also grant `bedrock:InvokeModel` on `arn:aws:bedrock:<region>:<account>:project/default`.

To see the models this gateway offers you, list them:

```bash
curl -sS "${SIGN[@]}" "$RT/gateway/$GW/openai/v1/models" | jq -r '.data[].id'
```

## Step 8: Read the gateway headers
<a name="gateway-getting-started-headers"></a>

Every governed response carries headers that describe the gateway's decision:

```bash
grep -i '^x-amzn-gateway' headers.txt
```

```
x-amzn-gateway-arn: arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd
x-amzn-gateway-limit-name: per-session-daily
x-amzn-gateway-limit: 10
x-amzn-gateway-limit-unit: usd
x-amzn-gateway-limit-remaining: 10
x-amzn-gateway-limit-used-percent: 0.0
x-amzn-gateway-limit-refill: daily
x-amzn-gateway-limit-reset-at: 1796083200
```


| Header | Meaning | 
| --- | --- | 
| x-amzn-gateway-arn | The gateway that governed the request | 
| x-amzn-gateway-limit-name | The limit closest to running out, by its id in the policy | 
| x-amzn-gateway-limit, x-amzn-gateway-limit-unit | The cap's amount and unit (usd or requests) | 
| x-amzn-gateway-limit-remaining | What remains. For a spend cap, this is the balance before this request is charged | 
| x-amzn-gateway-limit-used-percent | The share of the cap used, to one decimal place | 
| x-amzn-gateway-limit-refill, x-amzn-gateway-limit-reset-at | How the cap refills, and when its current window ends, in Unix seconds | 

Spend is charged after the response completes, so `x-amzn-gateway-limit-remaining` drops on your next request. When the session's $10 is used up, the gateway refuses its requests with HTTP 429 and `gateway_spending_limit_exceeded` until 00:00 UTC. For more about limits, see [Set spend and rate limits](gateway-spend.md).

## Step 9 (optional): Simulate a refusal
<a name="gateway-getting-started-simulate"></a>

You can check what the policy does for a caller who is out of budget, without spending anything, with `SimulateGatewayPolicy`:

```bash
cat > simulate.json <<'EOF'
{
  "policy": { "activePolicy": {} },
  "sampleRequests": [
    {
      "sampleId": "out-of-budget",
      "model": "us.anthropic.claude-haiku-4-5",
      "api": "MESSAGES",
      "caller": { "attributes": {
        "aws:PrincipalArn": "arn:aws:iam::111122223333:role/MyAppRole",
        "aws:userid": "AROAEXAMPLEID:my-session" } },
      "assumedBalances": [ {
        "limitId": "per-session-daily",
        "dimensions": { "identity.session_id": "AROAEXAMPLEID:my-session" },
        "cap": { "kind": "SPEND", "unit": "USD", "period": "day", "refill": "WINDOWED" },
        "remaining": "-0.01" } ]
    }
  ]
}
EOF
curl -sS "${SIGN[@]}" -X POST "$CP/gateways/$GW/simulate-policy" \
  -H 'content-type: application/json' --data-binary @simulate.json | jq '.results[0].decision'
```

```json
{
  "result": "REFUSED",
  "httpStatus": 429,
  "errorCode": "gateway_spending_limit_exceeded",
  "summary": "..."
}
```

## Step 10: Clean up
<a name="gateway-getting-started-cleanup"></a>

Delete the gateway. Deleting a gateway deletes its policy versions and turns off its logs, and requests that name it then fail.

```bash
curl -sS "${SIGN[@]}" -X DELETE "$CP/gateways/$GW"
```

The call returns HTTP 202 with the status `DELETING`. Deletion finishes in the background; until it does, `GetGateway` returns the gateway with the status `DELETING`.

## Next steps
<a name="gateway-getting-started-next"></a>
+ Learn how versions, validation, activation, and simulation work in [How gateway policies work](gateway-policies.md).
+ Give callers aliases and restrict which models they can reach in [Control model access](gateway-model-access.md).
+ Sign callers in with your identity provider in [Authenticate callers to a gateway](gateway-authentication.md).
+ Point Claude Code or Codex at your gateway in [Send requests through a gateway](gateway-send-requests.md).