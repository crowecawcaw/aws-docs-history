

# Authenticate callers to a gateway

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

Each gateway policy names one *authorizer*. The authorizer decides which credential callers present and which caller attributes become *identity labels*. Identity labels are the values that model access rules and spend limits match on. This page explains how to choose an authorizer, how to map caller attributes to identity labels, and how to configure each authorizer type.

The request examples on this page send the model name `claude-haiku`, an alias that the example policy defines. Through a gateway, callers name Amazon Bedrock models by an alias the policy defines or by a system inference profile ID such as `us.anthropic.claude-haiku-4-5`, never by a bare model ID. See [Control model access](gateway-model-access.md).

## Choosing an authorizer
<a name="gateway-authentication-choosing"></a>

A gateway policy has exactly one authorizer, in `gateway.authorizers`. A policy with no authorizer, or with more than one, is refused when you create the policy version.


| Authorizer `type` | Callers present | Use it when | 
| --- | --- | --- | 
| AWS\_IAM | Requests signed with AWS Signature Version 4 (sigv4), Amazon Bedrock API keys (api\_key), or both | Your applications and users already have AWS credentials, through IAM roles, IAM Identity Center, or Amazon Bedrock API keys. | 
| CUSTOM\_JWT | An OAuth 2.0 access token (JWT) from your own identity provider, such as Microsoft Entra ID, Okta, Ping Identity, or Amazon Cognito | Your users sign in with a corporate identity provider and don't have AWS credentials. | 

`LAMBDA` authorizers are not available. A policy that names one is refused.

Whichever authorizer you choose, callers reach the gateway over the Amazon Bedrock Runtime endpoint (`https://bedrock-runtime.<region>.amazonaws.com`). FIPS endpoints aren't supported. For details about AWS PrivateLink access, see [Network access](gateway-iam.md#gateway-iam-network).

Each request must carry exactly one credential, and it must be a kind the authorizer accepts. Otherwise the gateway refuses the request with HTTP 401, and the error message says what the gateway accepts. For example:

```
This gateway does not take this credential. This gateway takes requests signed with AWS Signature Version 4 for the bedrock service, or a Bedrock API key.
```

### Use Amazon Cognito with Okta
<a name="gateway-authentication-cognito-okta"></a>

When users sign in with Okta through Amazon Cognito, choose the gateway authorizer based on the credential your application sends with each gateway request.
+ **Cognito user pool access token.** The user pool issues and signs the access token after the user signs in with Okta. Configure a `CUSTOM_JWT` authorizer with the user pool's `discovery_url`. Include the Cognito app client ID in `allowed_clients`. Set `allowed_audience` only if the access token contains a matching `aud` claim. Send `Authorization: Bearer <access-token>` and turn off SigV4 signing for that request.
+ **Temporary AWS credentials from a Cognito identity pool.** Configure an `AWS_IAM` authorizer with `sigv4` in `credential_types`. Use the temporary credentials to sign each gateway request for the `bedrock` service in the gateway's Region.

If a request returns HTTP 401, check the scheme in the outgoing `Authorization` header. For the user pool access token, expect `Bearer`. For a request signed with the identity pool credentials, expect `AWS4-HMAC-SHA256`.

## How identity labels work
<a name="gateway-authentication-labels"></a>

Every authorizer declares an `identity` list. Each entry maps a `label` (a name you choose) to a `key`, which says where the gateway reads the label's value for each caller. Elsewhere in the policy you refer to a label as `identity.<label>`. For example, a limit can use `"group_by": ["identity.caller_id"]` and a model access rule can use `{"identity.team": "research"}`.

```json
"identity": [
  { "label": "caller_id", "key": "aws:PrincipalArn" },
  { "label": "team",      "key": "aws:PrincipalTag/team" }
]
```

Rules for labels:
+ A label name starts with a letter and contains only letters, digits, and underscores (`_`).
+ An authorizer declares at most 5 labels, and no label more than once.
+ No label name is reserved. `caller_id` is only a convention. A label exists only if you declare it.
+ The `identity` field is required. To declare no labels, set it to an empty list (`[]`).

**Important**  
If you declare a label, every caller must have a value for it. A caller with no value for a declared label is refused with HTTP 403 and the code `gateway_identity_claim_missing`. This applies whether or not any rule uses the label. It stops callers from escaping a per-label limit by presenting a credential that lacks the attribute. For example, if you map `team` to `aws:PrincipalTag/team`, roles without a `team` tag can't use the gateway. Declare only labels that all of your callers have.

The gateway also refuses a request with HTTP 400 `validation_error` when a label's value can't be used as a limit key. This happens when a value is longer than 512 characters, contains a control character, or begins or ends with a space. The error names the label but never its value.

A label holds one value. A token claim mapped to a label that contains a list with exactly one value gives the label that value, which is what makes a per-group tier work when each user belongs to one group. A list with more than one value (for example, a `groups` claim for a user in several groups) is refused with HTTP 400 `validation_error`, and a list with no values counts as no value, so the caller is refused with HTTP 403 `gateway_identity_claim_missing`. To admit callers by group membership when users can belong to several groups, use `custom_claims` in the authorizer or a condition in the gateway's resource-based policy instead. See [Admit token callers by group](#gateway-authentication-groups).

An Okta `groups` claim usually lists more than one value, because Okta adds every user to the Everyone group. To set limits or model access per team, have your identity provider send a single-valued claim, such as `department` or `cost_center`, and map that claim to a label.

## Authenticate with IAM (`AWS_IAM`)
<a name="gateway-authentication-iam"></a>

An `AWS_IAM` authorizer accepts the credential types listed in `credential_types`:
+ `sigv4` lets callers sign requests with AWS Signature Version 4, using the service name `bedrock`.
+ `api_key` lets callers send a Amazon Bedrock API key, either short-term or long-term, as `Authorization: Bearer <key>` or in the `x-api-key` header.

List at least one of them. `jwt` and `custom_jwt` are not accepted in an `AWS_IAM` authorizer.

```json
"gateway": {
  "authorizers": [
    {
      "type": "AWS_IAM",
      "credential_types": ["sigv4", "api_key"],
      "identity": [
        { "label": "caller_id",  "key": "aws:PrincipalArn" },
        { "label": "session_id", "key": "aws:userid" },
        { "label": "team",       "key": "aws:PrincipalTag/team" }
      ]
    }
  ]
}
```

### IAM keys you can map to labels
<a name="gateway-authentication-iam-keys"></a>

An `AWS_IAM` authorizer reads these keys from the caller's IAM request context. Spell them exactly as shown. Any other key is refused.


| Key | Value for the caller | 
| --- | --- | 
| aws:PrincipalArn | The ARN of the principal. For a role session, this is the role's ARN, including its path, for example arn:aws:iam::111122223333:role/MyAppRole. It is not the assumed-role session ARN, so every session of the role shares one value. For an IAM user, it's the user's ARN. | 
| aws:userid | The principal's unique ID. For a role session this is <role-id>:<session-name>, for example AROAEXAMPLEID:alice, so each session gets its own value. | 
| aws:PrincipalAccount | The caller's AWS account ID. | 
| aws:PrincipalOrgID | The ID of the caller's organization in AWS Organizations. Callers whose account isn't in an organization have no value. | 
| aws:PrincipalTag/<key> | The value of tag <key> on the calling IAM role or user. | 
| aws:SourceIdentity | The source identity set when the role session was assumed. Sessions without one have no value. | 

Which key to use for per-user limits depends on how your users sign in:
+ If each user or application has its own role, use `aws:PrincipalArn`.
+ If many users share one role, for example through IAM Identity Center permission sets, use `aws:userid`. It includes the session name. Alternatively, use `aws:SourceIdentity` if your identity provider sets it.
+ To group callers by cost center or team, tag the roles and use `aws:PrincipalTag/<key>`.

### Sign a request with SigV4
<a name="gateway-authentication-sigv4"></a>

Sign gateway requests with the service name `bedrock` and the Region of the endpoint.

```bash
curl "https://bedrock-runtime.us-east-1.amazonaws.com/gateway/gw_EXAMPLE1234567890abcd/anthropic/v1/messages" \
  --aws-sigv4 "aws:amz:us-east-1:bedrock" \
  --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
  -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
  -H "content-type: application/json" \
  -H "anthropic-version: 2023-06-01" \
  -d '{"model":"claude-haiku","max_tokens":64,"messages":[{"role":"user","content":"Hello"}]}'
```

### Use a Amazon Bedrock API key
<a name="gateway-authentication-api-key"></a>

Add `api_key` to `credential_types`, then send the key as a bearer token:

```bash
curl "https://bedrock-runtime.us-east-1.amazonaws.com/gateway/gw_EXAMPLE1234567890abcd/anthropic/v1/messages" \
  -H "Authorization: Bearer $AWS_BEARER_TOKEN_BEDROCK" \
  -H "content-type: application/json" \
  -H "anthropic-version: 2023-06-01" \
  -d '{"model":"claude-haiku","max_tokens":64,"messages":[{"role":"user","content":"Hello"}]}'
```

A request that carries both an `Authorization` header and an `x-api-key` header counts as two credentials and is refused. The one exception is when both headers carry the same value, which is how Claude Code's `apiKeyHelper` sends a key. In that case the gateway accepts the request and ignores `x-api-key`.

The principal behind an API key must be allowed `bedrock:CallWithBearerToken`. If a service control policy (SCP) or identity policy denies bearer tokens, API key callers are refused. See [Identity and access management for gateways](gateway-iam.md).

## Authenticate with your identity provider (`CUSTOM_JWT`)
<a name="gateway-authentication-jwt"></a>

A `CUSTOM_JWT` authorizer verifies OAuth 2.0 access tokens issued by your identity provider (IdP). Callers send the token as `Authorization: Bearer <token>`. Tokens are accepted only on the gateway path (`/gateway/<gateway-id>/...`).

Token callers don't have AWS identities of their own. After the gateway verifies the token, the caller acts as a session of an IAM role in your account, the one you name in `role_arn`. That role's permissions decide which Amazon Bedrock models token callers can run, and the gateway owner's account is billed for their usage.

`CUSTOM_JWT` authorizers are available only in Regions where Amazon Bedrock AgentCore Identity is available. In other Regions, the policy version is refused with `CUSTOM_JWT authorizers are not available in this Region`.

**To set up a `CUSTOM_JWT` authorizer**

1. In your IdP, register an application (or API) for the gateway and note its discovery URL, audience, and client ID. Configure the IdP to put any value you want as a label into a **top-level** claim of the access token. See [Claim rules](#gateway-authentication-claim-rules).

1. Create an IAM role in the gateway's account for token callers to act as. Give it a trust policy that lets Amazon Bedrock assume it for this gateway only:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": { "Service": "bedrock.amazonaws.com" },
         "Action": "sts:AssumeRole",
         "Condition": {
           "StringEquals": { "aws:SourceAccount": "111122223333" },
           "ArnLike": { "aws:SourceArn": "arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd" }
         }
       }
     ]
   }
   ```

   Then attach an identity policy that allows the models token callers may use and the bearer credential itself. A token is a bearer credential, so a role that allows its models but not `bedrock:CallWithBearerToken` is refused:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
         "Resource": [
           "arn:aws:bedrock:us-east-1:111122223333:inference-profile/us.anthropic.claude-haiku-4-5",
           "arn:aws:bedrock:*::foundation-model/anthropic.claude-haiku-4-5"
         ]
       },
       {
         "Effect": "Allow",
         "Action": "bedrock:CallWithBearerToken",
         "Resource": "*",
         "Condition": { "StringEquals": { "bedrock:BearerTokenType": "CUSTOM_JWT" } }
       }
     ]
   }
   ```

   Without the second statement, inference is refused with HTTP 403 `access_denied` and the message "Model access is not permitted for this gateway.", while model listing still succeeds. The message is the same one a denied model produces, so check AWS CloudTrail to see which action was denied. See [Identity and access management for gateways](gateway-iam.md).

1. Write the authorizer and a `resource_based_policy` that admits token callers. A `CUSTOM_JWT` policy must include a resource-based policy. Without one, no token caller is admitted.

   ```json
   {
     "schema_version": 1,
     "gateway": {
       "resource_based_policy": {
         "Version": "2012-10-17",
         "Statement": [
           {
             "Effect": "Allow",
             "Principal": "*",
             "Action": ["bedrock:InvokeModel", "bedrock:ListGatewayModels"],
             "Resource": "arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd"
           }
         ]
       },
       "authorizers": [
         {
           "type": "CUSTOM_JWT",
           "custom_jwt_authorizer": {
             "discovery_url": "https://example.okta.com/oauth2/default/.well-known/openid-configuration",
             "allowed_audience": ["api://bedrock-gateway"],
             "allowed_scopes": ["bedrock.invoke"]
           },
           "identity": [
             { "label": "caller_id", "key": "$.jwt.uid" }
           ],
           "role_arn": "arn:aws:iam::111122223333:role/GatewayTokenCallers"
         }
       ]
     },
     "models": {
       "resource_providers": [
         { "provider_id": "bedrock-us", "type": "connector", "connector_id": "bedrock-runtime", "geo": "us", "allow_provider_model_passthrough": true }
       ],
       "user_models": {
         "model_groups": [
           { "type": "alias", "name": "claude-haiku", "model": "anthropic.claude-haiku-4-5" }
         ]
       },
       "limits": [
         {
           "id": "per-user-daily",
           "group_by": ["identity.caller_id"],
           "entries": [ { "spend": [ { "amount": "20", "unit": "USD", "period": "day" } ] } ]
         }
       ]
     }
   }
   ```

1. Create the policy version and make it active. The principal that activates the version needs `iam:PassRole` on the `role_arn` role. See [How gateway policies work](gateway-policies.md).

1. Have callers send their access token:

   ```bash
   curl "https://bedrock-runtime.us-east-1.amazonaws.com/gateway/gw_EXAMPLE1234567890abcd/anthropic/v1/messages" \
     -H "Authorization: Bearer $ACCESS_TOKEN" \
     -H "content-type: application/json" \
     -H "anthropic-version: 2023-06-01" \
     -d '{"model":"claude-haiku","max_tokens":64,"messages":[{"role":"user","content":"Hello"}]}'
   ```

### `custom_jwt_authorizer` fields
<a name="gateway-authentication-jwt-fields"></a>


| Field | Required | Description | 
| --- | --- | --- | 
| discovery\_url | Yes | Your IdP's discovery document URL. It must use https:// and its path must contain /.well-known/openid-configuration or /.well-known/oauth-authorization-server. The IdP must be reachable over the internet. Private IdP endpoints (private\_endpoint, private\_endpoint\_overrides) are not supported. | 
| allowed\_audience | One of these two | A token passes if its aud claim contains a listed value. | 
| allowed\_clients | One of these two | A token passes if its client\_id claim contains a listed value. | 
| allowed\_scopes | No | A token passes if it carries a listed scope. | 
| custom\_claims | No | Claim rules that every token must satisfy. See [Claim rules](#gateway-authentication-claim-rules). | 
| advertised\_scope\_mapping | No | For each scope in allowed\_scopes, the scope that a refusal advertises in its WWW-Authenticate header. | 

You must set `allowed_audience`, `allowed_clients`, or both, so that the authorizer accepts only tokens issued to your application. When you list both, a token must pass both. Values can't contain `"`, `\`, or control characters.

Provider-specific notes. The gateway also returns these as warnings when you create the version:
+ **Okta and Microsoft Entra ID** access tokens don't carry a `client_id` claim, so `allowed_clients` refuses them. Use `allowed_audience`. To accept only one app, add a `custom_claims` rule on `cid` (Okta) or on `azp` or `appid` (Entra ID).
+ **Amazon Cognito** access tokens carry `aud` only when the app requests a resource binding. Otherwise use `allowed_clients` with the app client ID.

### Claim rules
<a name="gateway-authentication-claim-rules"></a>

Each `custom_claims` entry checks one claim of the token. A token must satisfy every rule.

```json
"custom_claims": [
  {
    "inbound_token_claim_name": "groups",
    "inbound_token_claim_value_type": "STRING_ARRAY",
    "authorizing_claim_match_value": {
      "claim_match_operator": "CONTAINS_ANY",
      "claim_match_value": { "match_value_string_list": ["bedrock-users", "bedrock-admins"] }
    }
  }
]
```
+ `inbound_token_claim_value_type` is `STRING` or `STRING_ARRAY`.
+ `claim_match_operator` is `EQUALS`, `CONTAINS`, or `CONTAINS_ANY`.
+ `claim_match_value` holds exactly one of `match_value_string` or `match_value_string_list`.
+ A claim name is 1 to 255 letters, digits, `_`, `.`, `/`, or `:`. Each claim can appear in only one rule.

### JWT claims you can map to labels
<a name="gateway-authentication-jwt-claims"></a>

A `CUSTOM_JWT` authorizer maps labels with keys of the form `$.jwt.<claim>`. The key reads one **top-level** claim of the verified token, matched by exact name. A dot in the name is part of the claim name and is not a path, so `$.jwt.address.country` reads a claim literally named `address.country`. If the value you need is nested, configure your IdP to copy it into a top-level claim.

A claim whose value is not a string or a list, such as an object, a number, or a boolean, becomes its compact JSON text. A label mapped to a claim holding `{"code":"JP"}` holds the text `{"code":"JP"}`, not `JP`.

The claim that identifies a user differs by provider. For example, Entra ID's stable user ID is `oid` and Okta's is `uid`. You can also use `sub`.

Some claims are refused or produce warnings:
+ **Refused:** claims that carry credentials or key material: `_claim_sources`, `_claim_names`, `cnf`, `sub_jwk`, `at_hash`, `c_hash`, `s_hash`, `access_token`, `refresh_token`, `id_token`, `client_secret`, `password`, `code`, `aio`, and `rh`.
+ **Warning, new value for every token:** `jti`, `uti`, `origin_jti`, `event_id`, `nonce`, `iat`, `nbf`, `exp`, and `auth_time`. A limit keyed on one of these gives every request its own bucket.
+ **Warning, same value for everyone:** `iss`. A limit keyed on it puts all callers in one bucket.
+ **Warning, personal data:** `email`, `email_verified`, `name`, `given_name`, `family_name`, `middle_name`, `nickname`, `preferred_username`, `upn`, `unique_name`, `phone_number`, `address`, `birthdate`, and `ipaddr`. Label values can appear in your gateway's logs. Use an opaque identifier where you don't want personal data logged.

Token callers have no AWS account of their own, so they all count against the gateway owner's quotas. If no limit in a `CUSTOM_JWT` policy is grouped by an `identity.<label>` key, the version is accepted with a warning that all token callers share the same limits.

### Admit token callers by group
<a name="gateway-authentication-groups"></a>

A label can't hold a list, so you can't key model access rules or limits on a multi-valued `groups` claim. You can still decide who may use the gateway by group, in either of two ways:
+ Add a `custom_claims` rule with `CONTAINS_ANY` on the groups claim, as in the [Claim rules](#gateway-authentication-claim-rules) example. Tokens without a listed group are refused with HTTP 403 `insufficient_scope`.
+ Add a condition on `aws:InboundJwtClaim/<claim>` to the gateway's resource-based policy:

  ```json
  {
    "Effect": "Allow",
    "Principal": "*",
    "Action": ["bedrock:InvokeModel", "bedrock:ListGatewayModels"],
    "Resource": "arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd",
    "Condition": { "ForAnyValue:StringEquals": { "aws:InboundJwtClaim/groups": "bedrock-users" } }
  }
  ```

### Token errors
<a name="gateway-authentication-token-errors"></a>


| Status | Refusal code | Meaning | 
| --- | --- | --- | 
| 401 | invalid\_token | The token isn't a signed JWT, is malformed, expired, or not yet valid, has the wrong issuer, audience, or client, or its signature didn't verify. The response carries WWW-Authenticate: Bearer. | 
| 401 | (none) | "The request carries no bearer token." The request carried no token, or carried a SigV4 signature or API key, to a CUSTOM\_JWT gateway. The response omits the x-amzn-gateway-refusal header. On OpenAI routes, the response body sets error.code to invalid\_api\_key. | 
| 403 | insufficient\_scope | The token is genuine but doesn't carry an allowed scope or doesn't satisfy a claim rule. | 
| 403 | access\_denied | The resource-based policy doesn't admit the caller, or Amazon Bedrock couldn't assume the role\_arn role. | 
| 403 | gateway\_identity\_claim\_missing | The token lacks a claim that a declared label reads. The error names the label. | 

## Test an authorizer before you activate it
<a name="gateway-authentication-test"></a>

Use `SimulateGatewayPolicy` to see the labels a policy resolves for a sample caller, without sending traffic. Set the sample's `caller.credentialType` to `SIGV4`, `API_KEY`, or `JWT`, and supply the attributes or claims the caller would present. The simulation echoes the attributes you supply. It doesn't check what a real credential produces, so for IAM callers remember that `aws:PrincipalArn` is the role ARN, not the session ARN. See [How gateway policies work](gateway-policies.md).