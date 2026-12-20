

# Identity and access management for gateways

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

Gateways use AWS Identity and Access Management (IAM) in three places. Identity policies decide who can create and configure gateways (the control plane). Identity policies and the gateway's resource-based policy decide who can send requests through a gateway (the data plane). Service roles that you pass to Amazon Bedrock let the gateway act in your account. This page lists the actions, resources, and condition keys involved, with example policies.

## Resource ARN
<a name="gateway-iam-arn"></a>

A gateway is a Amazon Bedrock resource of type `gateway`:

```
arn:${Partition}:bedrock:${Region}:${Account}:gateway/${GatewayId}
```

A gateway ID is `gw_` followed by 20 characters, for example `arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd`. Policy versions don't have ARNs of their own. They are authorized on their gateway's ARN.

A rate card is a Amazon Bedrock resource of type `rate-card`:

```
arn:${Partition}:bedrock:${Region}:${Account}:rate-card/${RateCardId}
```

A rate card ID is `rc_` followed by 20 characters, for example `arn:aws:bedrock:us-east-1:111122223333:rate-card/rc_examp234567abcdefghi`. Rate card versions don't have ARNs of their own. They are authorized on their card's ARN. See [Manage third-party rate cards](gateway-routing-rate-cards.md).

## Control plane actions
<a name="gateway-iam-control-plane"></a>

Gateway management operations are on the Amazon Bedrock control plane endpoint (`bedrock.<region>.amazonaws.com`). Each is authorized under the `bedrock:` action of the same name:


| Action | Resource | Notes | 
| --- | --- | --- | 
| bedrock:CreateGateway | \* |  | 
| bedrock:ListGateways | \* |  | 
| bedrock:GetGateway | gateway |  | 
| bedrock:UpdateGateway | gateway | Activating a policy version, or setting loggingConfig, also requires iam:PassRole on each role involved. See [Roles you pass to a gateway](#gateway-iam-roles). | 
| bedrock:DeleteGateway | gateway |  | 
| bedrock:CreateGatewayPolicyVersion | gateway | Storing a version also requires bedrock:DeleteResourcePolicy on the gateway. See the note below. | 
| bedrock:GetGatewayPolicyVersion | gateway |  | 
| bedrock:ListGatewayPolicyVersions | gateway |  | 
| bedrock:DeleteGatewayPolicyVersion | gateway |  | 
| bedrock:SimulateGatewayPolicy | gateway | Charges nothing and calls no model. | 
| bedrock:UpdateGatewayLimitBalance | gateway | Adds balance to a spend or rate limit for one caller. See [Set spend and rate limits](gateway-spend.md). | 
| bedrock:TagResource, bedrock:UntagResource, bedrock:ListTagsForResource | gateway | For tagging gateways, where tagging is available. | 
| bedrock:CreateRateCard, bedrock:ListRateCards | rate-card/\* | Creating a rate card and listing the account's cards. These are authorized on rate-card/\*, not on a single card. | 
| bedrock:GetRateCard, bedrock:UpdateRateCard, bedrock:DeleteRateCard, bedrock:CreateRateCardVersion, bedrock:ListRateCardVersions | rate card | Reading, renaming, deleting a card, and publishing or listing its versions. | 
| bedrock:GetGatewayRateCardStatement | gateway | Reads the card names and versions a gateway prices with, without rate card permissions. | 

**Note**  
`CreateGatewayPolicyVersion` also checks `bedrock:DeleteResourcePolicy` on the gateway, because a version replaces the gateway's resource-based policy. A principal without it gets a 403 that names `bedrock:DeleteResourcePolicy` when it saves a policy. Include it in any role that authors policy versions.

## Data plane actions
<a name="gateway-iam-data-plane"></a>

Requests through a gateway go to `https://bedrock-runtime.<region>.amazonaws.com/gateway/<gateway-id>/...`.


| Action | Resource | Required for | 
| --- | --- | --- | 
| bedrock:InvokeModel | The gateway and each model the request can run on (foundation model and inference profile ARNs) | Every inference request: Anthropic Messages, OpenAI Chat Completions, and OpenAI Responses. | 
| bedrock:InvokeModelWithResponseStream | Each model | Streaming requests. | 
| bedrock:ListGatewayModels | The gateway | GET .../v1/models on either route. This is separate from Amazon Bedrock's ListFoundationModels, so you can grant listing on its own. | 
| bedrock:GetInvoke, bedrock:DeleteInvoke | The gateway and the caller's default project | Retrieving or deleting a stored Responses API response through the gateway. | 
| bedrock:CallWithBearerToken | \* | Callers that present a bearer credential: a Amazon Bedrock API key, or a token caller's access token. For a token caller, grant it to the role named in gateway.authorizers[0].role\_arn, not to the caller, and scope it with bedrock:BearerTokenType. This check is made on its own tuple, which carries none of the target keys below, so a statement for it can't be conditioned on bedrock:UserModel, bedrock:ModelArn, or bedrock:ServiceTier. Without it, inference is refused HTTP 403 access\_denied even though model listing still succeeds. | 

The gateway checks the caller's use of the gateway first, then authorizes every model the request could run on, all at once. If any model is denied, the request fails with HTTP 403 `access_denied`. The error doesn't name the denied principal or resource. See [Control model access](gateway-model-access.md).

## Condition keys
<a name="gateway-iam-condition-keys"></a>

You can use these keys in the gateway's resource-based policy and in identity policies, on `bedrock:InvokeModel` against the gateway:


| Condition key | Type | Value | 
| --- | --- | --- | 
| bedrock:GatewayArn | ARN | The gateway the request goes through. | 
| bedrock:UserModel | String | The model name the caller sent, exactly as sent, for example an alias. Callers can spell one model several ways (an alias, an inference profile ID, or an ARN). Allow-list exact spellings, or match with StringLike, rather than relying on a StringEquals deny. To restrict the model that actually runs, use the model's ARN as the resource in an identity policy. | 
| bedrock:ServiceTier | String | The service tier of the request, where the request names one, and always on the Responses API. | 
| bedrock:BearerTokenType | String | CUSTOM\_JWT for a token caller. | 
| aws:InboundJwtClaim/<claim> | String | Each verified claim of a token caller's JWT. A list claim yields each of its values. Use ForAnyValue: operators for list claims. | 

IAM global condition keys such as `aws:PrincipalArn`, `aws:PrincipalAccount`, `aws:PrincipalOrgID`, and `aws:PrincipalTag/<key>` also apply. The token claim keys exist only on the gateway's own check, so a statement that tests them names the gateway's ARN as its `Resource`.

For `aws:SourceVpce` in the gateway's resource-based policy, see [Network access](#gateway-iam-network).

## Example identity policies
<a name="gateway-iam-examples"></a>

### Gateway administrator
<a name="gateway-iam-admin"></a>

Can create, configure, and delete gateways, and activate policies that pass the roles listed.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageGateways",
      "Effect": "Allow",
      "Action": [
        "bedrock:CreateGateway",
        "bedrock:ListGateways",
        "bedrock:GetGateway",
        "bedrock:UpdateGateway",
        "bedrock:DeleteGateway",
        "bedrock:CreateGatewayPolicyVersion",
        "bedrock:GetGatewayPolicyVersion",
        "bedrock:ListGatewayPolicyVersions",
        "bedrock:DeleteGatewayPolicyVersion",
        "bedrock:SimulateGatewayPolicy",
        "bedrock:UpdateGatewayLimitBalance",
        "bedrock:DeleteResourcePolicy",
        "bedrock:TagResource",
        "bedrock:UntagResource",
        "bedrock:ListTagsForResource"
      ],
      "Resource": "*"
    },
    {
      "Sid": "PassGatewayRoles",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": [
        "arn:aws:iam::111122223333:role/GatewayTokenCallers",
        "arn:aws:iam::111122223333:role/GatewayLogDelivery"
      ],
      "Condition": { "StringEquals": { "iam:PassedToService": "bedrock.amazonaws.com" } }
    }
  ]
}
```

### Rate card administrator
<a name="gateway-iam-rate-card-admin"></a>

Can create, read, rename and delete the account's rate cards, publish versions, and see what each gateway prices with. See [Manage third-party rate cards](gateway-routing-rate-cards.md).

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageRateCards",
      "Effect": "Allow",
      "Action": [
        "bedrock:CreateRateCard",
        "bedrock:ListRateCards",
        "bedrock:GetRateCard",
        "bedrock:UpdateRateCard",
        "bedrock:DeleteRateCard",
        "bedrock:CreateRateCardVersion",
        "bedrock:ListRateCardVersions"
      ],
      "Resource": "arn:aws:bedrock:us-east-1:111122223333:rate-card/*"
    },
    {
      "Sid": "ReadGatewayPricing",
      "Effect": "Allow",
      "Action": "bedrock:GetGatewayRateCardStatement",
      "Resource": "arn:aws:bedrock:us-east-1:111122223333:gateway/*"
    }
  ]
}
```

To let someone publish prices for one card only, without creating or deleting cards:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "bedrock:GetRateCard",
        "bedrock:ListRateCardVersions",
        "bedrock:CreateRateCardVersion"
      ],
      "Resource": "arn:aws:bedrock:us-east-1:111122223333:rate-card/rc_examp234567abcdefghi"
    }
  ]
}
```

### Read-only auditor
<a name="gateway-iam-auditor"></a>

Can view gateways and policy versions and simulate policies, but can't change anything.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "bedrock:ListGateways",
        "bedrock:GetGateway",
        "bedrock:GetGatewayPolicyVersion",
        "bedrock:ListGatewayPolicyVersions",
        "bedrock:SimulateGatewayPolicy",
        "bedrock:GetRateCard",
        "bedrock:ListRateCards",
        "bedrock:ListRateCardVersions",
        "bedrock:GetGatewayRateCardStatement",
        "bedrock:ListTagsForResource"
      ],
      "Resource": "*"
    }
  ]
}
```

### Limit operator
<a name="gateway-iam-limit-operator"></a>

Can add balance for users who have run out, without changing policies.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["bedrock:GetGateway", "bedrock:SimulateGatewayPolicy", "bedrock:UpdateGatewayLimitBalance"],
      "Resource": "arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd"
    }
  ]
}
```

### Application or developer (invoker)
<a name="gateway-iam-invoker"></a>

Can call models through one gateway only, list its models, and stream. The second statement scopes which models can run. Use the foundation model ARNs and the inference profile ARNs of the geos your policy's providers declare.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UseTheGateway",
      "Effect": "Allow",
      "Action": ["bedrock:InvokeModel", "bedrock:ListGatewayModels"],
      "Resource": "arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd"
    },
    {
      "Sid": "RunApprovedModels",
      "Effect": "Allow",
      "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
      "Resource": [
        "arn:aws:bedrock:*::foundation-model/anthropic.claude-haiku-4-5*",
        "arn:aws:bedrock:us-east-1:111122223333:inference-profile/us.anthropic.claude-haiku-4-5*"
      ]
    }
  ]
}
```

An `AWS_IAM` gateway that lists `api_key` in `credential_types` accepts both short-term and long-term Amazon Bedrock API keys. Grant `bedrock:CallWithBearerToken` on `*` to callers that use either type for inference. Models that require short-lived credentials reject long-term keys.

To block inference with long-term keys, add an explicit deny for `bedrock:CallWithBearerToken` on `*` to the caller's IAM identity policy or an applicable service control policy (SCP). Use `StringEquals` with `bedrock:BearerTokenType` set to `LONG_TERM`. This deny also applies to the caller's direct Amazon Bedrock Runtime inference requests. For an example identity policy, see [Explicitly prevent an identity from using long-term API keys](api-keys-permissions.md#api-keys-permissions-examples-deny-use-long-term-explicitly).

To require that a team's Amazon Bedrock usage goes through a gateway, attach both of these deny statements. Test them with your clients first, because the first one also blocks direct Amazon Bedrock Runtime calls such as `Converse` and `InvokeModel`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "RequireGatewayOnBedrockRuntime",
      "Effect": "Deny",
      "Action": "bedrock:InvokeModel",
      "Resource": "*",
      "Condition": { "Null": { "bedrock:GatewayArn": "true" } }
    },
    {
      "Sid": "DenyTheDirectMantleEndpoint",
      "Effect": "Deny",
      "Action": "bedrock-mantle:*",
      "Resource": "*"
    }
  ]
}
```

Each statement covers one endpoint. The first covers `bedrock-runtime.{region}.amazonaws.com`, where a request through a gateway carries `bedrock:GatewayArn` and a direct request doesn't, so the deny can be scoped to direct requests. The second covers `bedrock-mantle.{region}.api.aws`, which no gateway serves. Requests to that endpoint are authorized by `bedrock-mantle` actions such as `bedrock-mantle:CreateInference` and `bedrock-mantle:ListModels`, and they carry no `bedrock:GatewayArn` condition key, so the first statement never applies to them and the second can't be conditioned on skipping a gateway. Gateway requests are unaffected, because a gateway authorizes `bedrock:InvokeModel` on the gateway and on each model.

## The gateway's resource-based policy
<a name="gateway-iam-rbp"></a>

A gateway policy version can carry an IAM resource-based policy in `gateway.resource_based_policy`, written in IAM's own policy language. It is evaluated on the caller's use of the gateway (`bedrock:InvokeModel`, `bedrock:ListGatewayModels`, `bedrock:GetInvoke`, and `bedrock:DeleteInvoke` on the gateway's ARN):
+ A caller in the gateway's own account is admitted by **either** its identity policy **or** the resource-based policy.
+ A caller in **another account** is admitted only by **both**.
+ A **token caller** (`CUSTOM_JWT`) has no identity policy, so it is admitted only by the resource-based policy. A `CUSTOM_JWT` policy must include one.

When you store the version, the gateway converts each principal in the policy to its unique ID, as IAM does for resource policies. If you delete and recreate a principal after you write the version, the recreated principal isn't admitted until you store a new version. A policy that names a principal that doesn't exist, or that is longer than 20,480 characters, is refused when you create the version. `GetGatewayPolicyVersion` shows the policy with principals as ARNs. A principal deleted since then appears as its bare unique ID.

Actions in the resource-based policy other than the four above, such as `bedrock:UpdateGateway`, are stored but never evaluated.

### Share a gateway with another account
<a name="gateway-iam-cross-account"></a>

You can host one gateway in an enrolled member account and share it across your organization. Only the owner account needs preview access. The accounts that use the gateway share its model access rules and spend limits, and the gateway owner's account is billed for the usage.

1. In the owner account, add a statement to the gateway policy's `resource_based_policy`:

   ```json
   {
     "Effect": "Allow",
     "Principal": { "AWS": "arn:aws:iam::444455556666:root" },
     "Action": "bedrock:InvokeModel",
     "Resource": "arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd"
   }
   ```

   To share with every account in your organization, use `"Principal": "*"` with a `StringEquals` condition that sets `aws:PrincipalOrgID` to your organization ID.

1. Store and activate the version.

1. In each calling account, grant the callers an identity policy like the one in [Application or developer (invoker)](#gateway-iam-invoker), naming the owner's gateway ARN. Amazon Bedrock models are authorized under the **calling** principal's identity policies, so the caller also needs `bedrock:InvokeModel` on the models.

1. To give each account its own limits, declare a label on `aws:PrincipalAccount` and group a limit by it. See [Set spend and rate limits](gateway-spend.md).

A caller from another account may not be able to list the gateway's models (`GET .../v1/models`), even though it can call them.

If a cross-account caller uses an AWS Marketplace model that the owner account isn't subscribed to, the request is refused with HTTP 403 `gateway_owner_not_subscribed`. To let the gateway subscribe the owner automatically, name a role of the owner account in `gateway.owner_role_arn`. See [Roles you pass to a gateway](#gateway-iam-roles).

Sharing through AWS RAM or AWS Organizations grants is not available.

## Roles you pass to a gateway
<a name="gateway-iam-roles"></a>

Some features have the gateway act in your account through an IAM role that you own. Activating a policy version checks that the caller of `UpdateGateway` may pass every role the version names (`iam:PassRole` with `iam:PassedToService` set to `bedrock.amazonaws.com`). Setting a log destination checks the same for its role. Creating a version doesn't check this, so a version can be stored by someone who can't activate it. A role must be in the gateway's own account and partition.


| Role | Named in | Trusted principal | What it needs | 
| --- | --- | --- | --- | 
| Token caller role | gateway.authorizers[0].role\_arn (CUSTOM\_JWT) | bedrock.amazonaws.com | bedrock:InvokeModel and bedrock:InvokeModelWithResponseStream on the models token callers may use, and bedrock:CallWithBearerToken on \*, scoped with bedrock:BearerTokenType set to CUSTOM\_JWT. Token callers act as sessions of this role. | 
| Log delivery role | loggingConfig destination roleArn on CreateGateway or UpdateGateway | Amazon Bedrock's gateway service principal | Write access to the destination, such as s3:PutObject on the bucket prefix. See [Configure gateway request logging](gateway-monitoring-logs.md). | 
| Provider key role | credential\_provider.api\_key\_credential\_provider.role\_arn of a third-party provider | Amazon Bedrock's gateway service principal | secretsmanager:GetSecretValue on the provider's secret. See [Route requests through a gateway](gateway-routing.md). | 
| Marketplace subscription role | gateway.owner\_role\_arn | Amazon Bedrock's gateway service principal | AWS Marketplace subscribe permissions. Restrict which products can be bought with aws-marketplace:ProductId. | 

Scope each trust policy to the gateway with `aws:SourceAccount` and `aws:SourceArn`, as in the token caller role example in [Authenticate with your identity provider (`CUSTOM_JWT`)](gateway-authentication.md#gateway-authentication-jwt). For the provider key role and the Marketplace role, the gateway also sends the gateway's ARN as `sts:ExternalId` and uses a session name that starts with `BedrockGatewayEndpoint-` or `BedrockGatewayOwner-` respectively, so you can condition on `sts:ExternalId` and `sts:RoleSessionName`.

## Logging gateway activity in AWS CloudTrail
<a name="gateway-iam-cloudtrail"></a>
+ Control plane operations are recorded as CloudTrail management events.
+ Requests through a gateway, including model listings (`ListGatewayModels`), are recorded as data events. Their resources include the gateway, with resource type `AWS::Bedrock::Gateway`, and the model (`AWS::Bedrock::Model`). To capture them, configure a trail or event data store with data events for these resource types.
+ IAM denials of a gateway or a model are recorded. A target that target filtering removes isn't an IAM denial and isn't recorded in CloudTrail.
+ Rate card operations are recorded as management events. Their resources include the rate card, with resource type `AWS::Bedrock::RateCard`, except `ListRateCards`, which names none. `GetGatewayRateCardStatement` names the gateway. The rate card document and the card's description aren't recorded.

## Network access
<a name="gateway-iam-network"></a>

Gateway requests are supported through an Amazon Bedrock Runtime interface VPC endpoint. FIPS endpoints are unsupported.

When a request uses a VPC endpoint, `aws:SourceVpce` contains the endpoint ID. In the gateway's resource-based policy, a `Deny` statement that compares `aws:SourceVpce` to your endpoint ID with `StringNotEquals` blocks the actions in that statement when a request uses a different endpoint or no VPC endpoint.