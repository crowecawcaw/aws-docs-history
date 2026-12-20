

# Govern inference with Amazon Bedrock Gateway

## Concepts
<a name="gateway-concepts"></a>

**Gateway**  
A Regional Amazon Bedrock resource that governs inference. A gateway has an ID such as `gw_EXAMPLE1234567890abcd` and an ARN such as `arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd`. You create and manage gateways with the Amazon Bedrock control plane API (`bedrock.<region>.amazonaws.com`).

**Policy document**  
A JSON document, written in the gateway policy language, that states everything the gateway enforces: authorizers, model providers, the model names callers can send, target filtering, limits, and routing rules. For the structure, see [How gateway policies work](gateway-policies.md). For every field, see [Gateway policy reference](gateway-policy-reference.md).

**Policy version**  
An immutable, numbered copy of a policy document, stored under a gateway. Versions are numbered `"1"`, `"2"`, and so on, and a number is never reused. Creating a version doesn't change what the gateway enforces.

**Active version**  
The one policy version that a gateway enforces. You choose it with `UpdateGateway`. To roll back, you activate an earlier version. A new gateway has no active version and serves no inference until you activate one.

**Gateway path**  
The URL path that sends a request through a gateway: `https://bedrock-runtime.<region>.amazonaws.com/gateway/<gatewayId>/...`. Only a request whose path names a gateway is governed. There is no default gateway, so creating a gateway doesn't affect any of your existing Amazon Bedrock traffic.

**Authorizer**  
The part of the policy that says how callers authenticate to the gateway and which attributes of each caller become *identity labels*. A policy has exactly one authorizer: `AWS_IAM` (SigV4 or Amazon Bedrock API keys) or `CUSTOM_JWT` (tokens from your OpenID Connect identity provider). For details, see [Authenticate callers to a gateway](gateway-authentication.md).

**Identity label**  
A name you give to an attribute of the caller, such as `caller_id` for `aws:PrincipalArn` or `team` for `aws:PrincipalTag/team`. The rest of the policy refers to a label as `identity.<label>`, for example to keep a separate spend limit for each caller.

**Provider**  
Where the gateway sends requests. A `bedrock-runtime` provider serves Amazon Bedrock models through the system inference profile geography it declares, such as `us` or `global`. A custom provider (an *endpoint target*) is a third-party endpoint that you bring. For details, see [Route requests through a gateway](gateway-routing.md).

**Limit**  
A spend or rate cap, such as $100 a day or 1,000 requests an hour, counted in a separate *bucket* for each distinct value of the keys it groups by. When a bucket has no room, the gateway refuses the request. For details, see [Set spend and rate limits](gateway-spend.md).

## How a gateway fits with Amazon Bedrock Runtime
<a name="gateway-and-runtime"></a>

A gateway is part of Amazon Bedrock Runtime. You manage it on the Amazon Bedrock control plane, and you send governed requests to the Amazon Bedrock Runtime endpoint on the gateway path.


| Surface | Endpoint | Used for | 
| --- | --- | --- | 
| Control plane | https://bedrock.<region>.amazonaws.com | Creating gateways, storing and activating policy versions, simulating a policy, adding credit to a limit | 
| Gateway path | https://bedrock-runtime.<region>.amazonaws.com/gateway/<gatewayId>/... | Governed inference and model listings | 

Both surfaces use AWS Signature Version 4 with the service name `bedrock`. A gateway is Regional: send each request to the Region the gateway was created in.

When a request arrives on the gateway path, the gateway does the following:

1. Authenticates the caller with the policy's authorizer and reads the caller's identity labels.

1. Authorizes the caller for `bedrock:InvokeModel` on the gateway's ARN, using the caller's IAM policies and the policy's resource-based policy.

1. Resolves the model name the caller sent (an alias, a system inference profile, or a custom provider's model) to the targets that could serve it.

1. Removes the targets that target filtering drops, and the targets whose limits have no room.

1. Authorizes the caller for every remaining target, orders them with the routing rules, and sends the request.

1. Charges the request to its limits and returns the response with `x-amzn-gateway-*` headers.

## Supported APIs
<a name="gateway-supported-apis"></a>

Applications can send Anthropic Messages, OpenAI Responses, and OpenAI Chat Completions requests through a gateway. They can also list models and retrieve or delete a stored response. For the HTTP methods, paths, and request formats, see [Supported APIs](gateway-send-requests.md#gateway-send-requests-apis).

### Endpoints
<a name="gateway-endpoints"></a>

The gateway path is served on the Regional Amazon Bedrock Runtime endpoint, `bedrock-runtime.<region>.amazonaws.com`. FIPS endpoints aren't supported. For details about AWS PrivateLink access, see [Network access](gateway-iam.md#gateway-iam-network).

## What a gateway governs
<a name="gateway-what-it-governs"></a>
+ **Governed:** every request whose path names the gateway, from any caller that the gateway admits, including callers in other AWS accounts that the policy's resource-based policy allows.
+ **Not governed:** requests to any other Amazon Bedrock Runtime operation or path, such as `InvokeModel`, `Converse`, or the OpenAI-compatible routes without a gateway in the path. Sending an `x-amzn-gateway-arn` header on a request doesn't route it through a gateway; that header is only set on responses.

A gateway governs only requests sent to its path. A caller that can also call a model directly bypasses the gateway's limits. To require that callers go through a gateway, attach the deny policy in [Identity and access management for gateways](gateway-iam.md).

**Limits fail closed.** If the gateway can't check a request's limits, it doesn't run the request. The caller gets HTTP 503 with `admission_unavailable`, which is safe to retry.

A gateway serves Amazon Bedrock models only through system inference profiles. A caller names an alias that the policy defines, or, if the policy allows it, a system inference profile ID such as `us.anthropic.claude-haiku-4-5`. A bare model ID that no alias names, such as `anthropic.claude-haiku-4-5`, is refused with `gateway_model_not_served`.

## Get started
<a name="gateway-get-started"></a>

During preview, manage gateways with signed Amazon Bedrock control plane API requests. The [API tutorial](gateway-getting-started.md) shows the calls to create a gateway and activate its policy. There are no dedicated `aws bedrock` commands or native Terraform resources for these gateway operations.

For an infrastructure template, use the [CloudFormation quickstart](gateway-cloudformation-quickstart.md) or the [Terraform quickstart](gateway-terraform-quickstart.md). The Terraform module deploys the same CloudFormation stack you can deploy with `aws cloudformation deploy`. A Lambda-backed custom resource makes the gateway API calls.