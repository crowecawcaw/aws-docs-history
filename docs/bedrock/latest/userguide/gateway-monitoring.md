

# Monitor a gateway

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

To check gateway health, compare request volume with gateway refusals in CloudWatch for the same time period. Use the response headers to investigate an individual failure and CloudTrail to check for policy changes. To track usage by caller, enable [gateway request logging](gateway-monitoring-logs.md) and include a caller identifier in your policy's identity labels. To audit inference calls in CloudTrail, enable [data events for your gateway](#gateway-monitoring-cloudtrail). Both options are off by default.

## CloudWatch metrics
<a name="gateway-monitoring-metrics"></a>

Amazon Bedrock publishes gateway metrics to your account in the `AWS/Bedrock` namespace. In the CloudWatch console, they appear under **By GatewayId**. Every metric has the `GatewayId` dimension.

During preview, you create your own usage dashboards and threshold notifications in CloudWatch. For example, to receive a warning at 75%, create an alarm on `GatewayLimitUtilization` for your `GatewayId` and `LimitId`. Choose the `Maximum` statistic, set the threshold to greater than or equal to 75, and configure a notification action. The gateway publishes a sample for the tightest limit on an admitted request. Periods without admitted requests can have missing data. If each caller has a separate balance under the same limit, their samples share the same metric dimensions. For a breakdown by person, use the identity labels in [Set a spending limit and report costs by IAM principal](gateway-cost-by-principal.md).


| Metric | Additional dimensions | Statistic | Description | 
| --- | --- | --- | --- | 
| GatewayRequests | RequestedModel; Api | Sum | Requests that reached the gateway, whatever became of them. | 
| GatewayRefusals | RefusalReason | Sum | Requests your policy refused, by reason. | 
| GatewayLimitRefusals | LimitId | Sum | Requests a limit refused, by limit. | 
| GatewayLimitUtilization | LimitId (published only with LimitId) | Percentiles, Average, Maximum | For each admitted request, the percentage used in the caller's bucket for its tightest limit. | 
| GatewayInvocations | TargetModelId; ProviderId \+ TargetModelId; RequestedModel \+ TargetModelId; Api | Sum | Requests served, by the model and provider that served them. Use RequestedModel \+ TargetModelId to see which model served an alias. | 
| GatewayInvocationAttempts | StatusCode; TargetModelId \+ StatusCode; ProviderId \+ TargetModelId \+ StatusCode | Sum | Every attempt at a target, by the HTTP status it answered. 000 means no response, or a stream that started and then failed. | 
| GatewayInvocationLatency | TargetModelId; ProviderId \+ TargetModelId | Percentiles, Average | Total time to serve a request, in milliseconds, including the model. | 
| GatewayPreProcessingLatency, GatewayPostProcessingLatency | None | Percentiles, Average | Time the gateway spent before the model ran (or before refusing) and after it finished. | 
| GatewayAuthenticationLatency | None | Percentiles, Average | Time to authenticate the caller. | 
| GatewayAuthentications | AuthorizerType; AuthorizerType \+ StatusCode | Sum | Sign-ins by authorizer type (aws\_iam or custom\_jwt) and the status returned. | 
| GatewayInputTokenCount, GatewayOutputTokenCount, GatewayCacheReadInputTokenCount, GatewayCacheWriteInputTokenCount | TargetModelId; ProviderId \+ TargetModelId | Sum | Tokens used. | 
| GatewayRequestBytes, GatewayResponseBytes | TargetModelId; ProviderId \+ TargetModelId | Sum | Bytes received from and sent to callers. | 
| GatewayFailovers, GatewayFailoverLatency | For GatewayFailoverLatency: TargetModelId; ProviderId \+ TargetModelId | Sum; Percentiles | Requests moved to a backup provider, and the time spent at the backup. | 
| GatewayCircuitOpens, GatewayCircuitCloses, GatewayCircuitSkips, GatewayCircuitProbes, GatewayCircuitFailedProbes, GatewayCircuitBlockedOpens | TargetModelId; ProviderId \+ TargetModelId | Sum | What your circuit breaker rules did. | 
| GatewayTargetHealth | TargetModelId; ProviderId \+ TargetModelId | Minimum | 1 while a circuit is closed, 0 while it's open or half-open. | 

`GatewayRefusals` counts only the refusals that your own gateway policy caused. `RefusalReason` values are `gateway_spending_limit_exceeded`, `gateway_policy_denied`, `gateway_identity_claim_missing`, `gateway_unroutable_request`, `gateway_model_not_served`, and `gateway_not_configured`.

A request refused for any other reason publishes no `GatewayRefusals` datapoint at all, not even under another reason:
+ A caller whose own IAM policy denies it the gateway or the model (`403` `access_denied`) is still counted in `GatewayRequests`, and its refusal is recorded in your gateway logs with `bedrock.request.status` `refused` and `bedrock.request.refusal_code` `access_denied`.
+ A bucket quota refusal (`gateway_bucket_quota_exceeded`) is an account service quota rather than your policy. It is recorded in your gateway logs under that refusal code, with no policy record beside it.
+ A credential the authorizer doesn't accept is refused where the gateway authenticates the caller, so it is counted in `GatewayAuthentications` under the status returned rather than as a refusal, and writes no log record at all.
+ A request on a path that serves no API, or one naming a gateway that doesn't exist, is refused before any gateway is resolved, so none of these metrics count it.

So `GatewayRequests` is more than `GatewayInvocations` plus `GatewayRefusals`, and an alarm on `GatewayRefusals` won't fire for a caller whose IAM permissions are wrong. To alarm on those, use your gateway logs.

Dimension values are always your gateway ID, names and limit IDs from your policy, model IDs, or fixed values. No value a caller supplies becomes a dimension. To break cost down by user or team, use gateway logs.

Requests from callers in other accounts that your gateway admits are counted in the gateway owner's metrics.

## CloudTrail
<a name="gateway-monitoring-cloudtrail"></a>
+ **Management events.** Control plane operations such as `CreateGateway`, `UpdateGateway`, `CreateGatewayPolicyVersion`, `UpdateGatewayLimitBalance`, and `SimulateGatewayPolicy` are recorded as AWS CloudTrail management events. Use them to audit who changed a gateway's policy, logging, or a user's balance.
+ **Data events.** Inference through a gateway (`Messages`, `ChatCompletions`, `Responses`) is recorded as CloudTrail data events on the resource type `AWS::Bedrock::Gateway`. Data events aren't logged by default. To record them, add an advanced event selector for `AWS::Bedrock::Gateway` to your trail or event data store.
+ **Processing Region.** An event records the Region whose gateway path served the request, not the Region that ran the model. A Amazon Bedrock model served through a gateway always runs through a cross-Region inference profile, and Amazon Bedrock chooses a Region within that profile's geography for each model call a request makes, so CloudTrail doesn't identify where a request was processed. What bounds where it can run is the geography the Amazon Bedrock provider declares. See [Amazon Bedrock providers](gateway-routing.md#gateway-routing-bedrock-providers).

For token callers (`CUSTOM_JWT`), CloudTrail records `userIdentity` as anonymous. The caller's `sub` claim is in `additionalEventData.jwt.claims.sub`. To find one person's requests, query that field, or use the `bedrock.identity.<label>` attributes in gateway logs.

### Match ListGateways calls with Amazon EventBridge
<a name="gateway-monitoring-eventbridge"></a>

To send an event to a target such as an Amazon SQS queue when a caller lists your gateways, configure a CloudTrail trail to record read-only management events in the Region where the call is made. In that Region, create a rule on the default EventBridge event bus and select your target. Set the rule state to `ENABLED_WITH_ALL_CLOUDTRAIL_MANAGEMENT_EVENTS` so it matches read-only calls.

Use the following event pattern to match `ListGateways` calls:

```json
{
  "source": ["aws.bedrock"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventSource": ["bedrock.amazonaws.com"],
    "eventName": ["ListGateways"]
  }
}
```

## Response headers
<a name="gateway-monitoring-headers"></a>

Every response from a gateway carries headers that describe what the gateway did. Clients can read them without any extra call.


| Header | When present | Description | 
| --- | --- | --- | 
| x-amzn-gateway-arn | Every governed response | The gateway that governed the request. | 
| x-amzn-gateway-refusal | Policy refusals | The refusal code, such as gateway\_spending\_limit\_exceeded. Read this to tell a gateway refusal from a model throttle; the response body uses the called API's own error shape. | 
| x-amzn-gateway-limit-name, x-amzn-gateway-limit, x-amzn-gateway-limit-unit, x-amzn-gateway-limit-remaining, x-amzn-gateway-limit-used-percent, x-amzn-gateway-limit-refill, x-amzn-gateway-limit-reset-at | When a limit applied | The limit closest to running out, and its balance. See [Limit headers](gateway-spend.md#gateway-spend-limit-headers). | 
| x-amzn-gateway-provider | For callers in the gateway owner's account, when a circuit breaker redirects or probes the request, a stay rule redirects it, or a failover backup serves it. | The provider\_id of the provider that answered. For a Amazon Bedrock provider, look up its geo in the active policy to find the inference profile's geography. Amazon Bedrock chooses the processing Region within that geography. See [Amazon Bedrock providers](gateway-routing.md#gateway-routing-bedrock-providers). | 
| x-amzn-gateway-retries, x-amzn-gateway-retries-effective, x-amzn-gateway-retry-reason | When the provider has a retry list | Retries the gateway sent, how many it was allowed, and why it retried fewer times than configured. | 
| x-amzn-gateway-circuit | When a circuit breaker rule acted | open or probe. | 
| x-amzn-gateway-provider-request-id | Third-party endpoint targets | The request ID the third-party provider returned. | 
| retry-after, x-should-retry | Refusals and retryable errors | How long to wait, and whether SDKs should resend automatically. | 
| anthropic-ratelimit-unified-\* | Anthropic Messages path, when a limit applied | Limit status for clients using the Anthropic Messages API. | 
| x-codex-primary-used-percent, x-codex-primary-window-minutes, x-codex-primary-reset-at | Codex callers, when a limit applied | Limit status in the form Codex reads. | 

Callers from accounts other than the gateway owner's see limit details only for limits grouped by an identity label. See [Limit headers](gateway-spend.md#gateway-spend-limit-headers).