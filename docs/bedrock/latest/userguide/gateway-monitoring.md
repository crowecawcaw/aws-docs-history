

# Monitor a gateway

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

Amazon Bedrock Gateway gives you four ways to see what your gateway is doing: per-request logs delivered to your own Amazon S3 bucket or OpenTelemetry endpoint, CloudWatch metrics, AWS CloudTrail events, and response headers on every request. Use them to attribute cost to users and teams, audit who called which model, and see why requests were refused.

## Gateway logs
<a name="gateway-monitoring-logs"></a>

For every request a gateway governs, Amazon Bedrock can write a record of who called, which model they asked for and which model served them, the tokens used, the cost in US dollars, and what the request did to each limit it was charged against. Records are OpenTelemetry (OTLP) log records. You choose where they go by setting the gateway's `loggingConfig`.

Logging is a setting of the gateway, not of its policy. Activating a new policy version doesn't change it, and a policy document that contains `observability` is refused.

### Destinations
<a name="gateway-monitoring-destinations"></a>

A gateway has one destination, which is one of:


| Destination | Fields | 
| --- | --- | 
| s3 | s3Config (bucketName, keyPrefix), roleArn, and optionally kmsKeyArn. | 
| otlp | endpointUri (the HTTPS URL of an OTLP/HTTP receiver), credentialProviderArn (an AWS Secrets Manager secret holding the headers the receiver needs, such as an API key), and roleArn (a role that can read the secret). | 

Each destination also takes these optional fields:
+ `format`: `OTEL_LOGS` (default) delivers OpenTelemetry log records. `OTEL_TRACES` delivers the same information as OpenTelemetry spans, for observability tools that accept only traces.
+ `invocationDataDelivery`: include request and response bodies in the records. Without it, records carry no prompt or completion content. It takes `textData`, `imageData`, `embeddingData`, `videoData`, and `audioData`, each `ENABLED` or `DISABLED`. `invocationDataDelivery` controls only gateway log records. Your model invocation logging settings control what model invocation logs keep.

### To send gateway logs to Amazon S3
<a name="gateway-monitoring-s3-setup"></a>

1. **Create the gateway** and note its ARN. The role's trust policy names the gateway's ARN, so you need it first.

1. **Create or choose an Amazon S3 general purpose bucket** in the gateway's Region and in the account that will own the role. A bucket policy isn't required. If you have one, make sure it doesn't deny `s3:PutObject` to the role.

1. **Create an IAM role** that Amazon Bedrock assumes to write the records. Its trust policy allows the Amazon Bedrock service principal for this gateway only:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Effect": "Allow",
       "Principal": { "Service": "bedrock.amazonaws.com" },
       "Action": "sts:AssumeRole",
       "Condition": {
         "StringEquals": {
           "sts:ExternalId": "arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd",
           "aws:SourceAccount": "111122223333",
           "aws:SourceArn": "arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd"
         }
       }
     }]
   }
   ```

   Use `StringEquals`, not `ArnEquals`, for `aws:SourceArn`.

   Its permissions policy allows writing under the gateway's prefixes. Include the second statement only if you use a KMS key:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": "s3:PutObject",
         "Resource": [
           "arn:aws:s3:::amzn-s3-demo-bucket/gateway-logs/gateway/gw_EXAMPLE1234567890abcd/*",
           "arn:aws:s3:::amzn-s3-demo-bucket/gateway-logs/gateway-traces/gw_EXAMPLE1234567890abcd/*"
         ]
       },
       {
         "Effect": "Allow",
         "Action": "kms:GenerateDataKey",
         "Resource": "arn:aws:kms:us-east-1:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab",
         "Condition": { "StringEquals": { "kms:ViaService": "s3.us-east-1.amazonaws.com" } }
       }
     ]
   }
   ```

   Whatever the role allows, Amazon Bedrock uses a session limited to writing this gateway's objects.

1. **(Optional) Allow the role to use your KMS key.** Use a symmetric key in the gateway's Region, named by its key ARN, not an alias. Add a key policy statement that allows the role `kms:GenerateDataKey` with `kms:ViaService` set to `s3.<region>.amazonaws.com`.

1. **Set the destination on the gateway.** You need `iam:PassRole` on the role.

   ```http
   PATCH /gateways/gw_EXAMPLE1234567890abcd
   Host: bedrock.us-east-1.amazonaws.com
   
   {
     "loggingConfig": {
       "destinations": [{
         "s3": {
           "s3Config": { "bucketName": "amzn-s3-demo-bucket", "keyPrefix": "gateway-logs" },
           "roleArn": "arn:aws:iam::111122223333:role/BedrockGatewayLogs",
           "kmsKeyArn": "arn:aws:kms:us-east-1:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab"
         }
       }]
     },
     "clientToken": "0c5b7a3e-1b8f-4c55-9f2e-7d3a8e2b4c61"
   }
   ```

   Before saving an Amazon S3 destination, `UpdateGateway` tests it by assuming the role and writing one empty object to `{keyPrefix}/gateway/{gatewayId}/amazon-bedrock-gateway-logs-permission-check/`. If the write fails, nothing is saved and the call returns a `ValidationException` that names the field to fix (`roleArn`, `bucketName`, or `kmsKeyArn`). These empty objects are left in place.

1. **Confirm** with `GetGateway`, which returns the `loggingConfig`. Records begin within about 5 minutes.

To turn logging off, call `UpdateGateway` with `"loggingConfig": {}`. Records stop within about 5 minutes.

### Where records land
<a name="gateway-monitoring-where"></a>

Amazon S3 objects are written under:

```
{keyPrefix}/gateway/{gatewayId}/year=YYYY/month=MM/day=DD/hour=HH/{objectId}.json.zst
```

For the `OTEL_TRACES` format, `gateway` is replaced by `gateway-traces`. Each object is OTLP JSON Lines, compressed with zstd, one line per request. The `year=` and `hour=` folders are Hive-style partitions in UTC, so Amazon Athena can prune by time. A record's event time can fall in the hour before its object's folder, so widen time filters by an hour.
+ A request's records are delivered within about a minute of the request ending.
+ Each record is delivered at most once and is never rewritten or deleted. Your bucket's lifecycle rules decide retention.
+ Order isn't guaranteed across objects.
+ If your destination stops working (for example, the role's trust policy changes), records are dropped while it's broken, with retries backing off from about 1 minute up to 15 minutes. Saving the destination again restores delivery within about 5 minutes.

### What a record contains
<a name="gateway-monitoring-record-contents"></a>

Each request produces one `bedrock.gateway.request` record and one `bedrock.gateway.policy` record for each limit the request was charged against. The resource attributes name the gateway (`bedrock.gateway.arn`, `bedrock.gateway.id`), your account, and the Region.

Commonly used `bedrock.gateway.request` attributes:


| Attribute | Description | 
| --- | --- | 
| bedrock.request.key | Unique key shared by all of a request's records. Count requests by this. | 
| bedrock.request.id | The request ID, for joining to your own client logs. Not guaranteed unique. | 
| bedrock.request.status | settled (admitted and ran), refused, or failed. | 
| bedrock.request.api | messages, chat\_completions, or responses. | 
| bedrock.request.start\_time, bedrock.request.end\_time | When the request was admitted and when it ended. | 
| gen\_ai.request.model | The model ID or alias the caller asked for. | 
| bedrock.model.served | The model that served the request, for example the model an alias points to. | 
| gen\_ai.usage.input\_tokens, gen\_ai.usage.output\_tokens | Token usage. Input tokens include cache reads and writes. | 
| gen\_ai.usage.cache\_read.input\_tokens, gen\_ai.usage.cache\_creation.input\_tokens | Parts of the input read from and written to a prompt cache. | 
| bedrock.request.cost | What the request was charged, in US dollars. 0 for a refusal. | 
| bedrock.service\_tier | The service tier the request was priced in. | 
| bedrock.identity.<label> | The value of each identity label in your policy, such as the caller's role ARN or a token claim. Use these to attribute cost. | 
| bedrock.request.refusal\_code | For a refusal, the gateway's reason, such as gateway\_spending\_limit\_exceeded. The same on every API, so group and alarm on it. | 
| bedrock.request.error\_code | The error code the caller saw, in the called API's vocabulary. | 
| http.response.status\_code | The HTTP status returned to the caller. | 
| bedrock.request.retries, bedrock.request.failover | Retries the gateway made, and whether this was a failover attempt. See [Improve reliability with retries, failover, and circuit breakers](gateway-reliability.md). | 
| bedrock.request.circuit.\* | What a circuit breaker rule did with the request. | 
| bedrock.request.rate\_card, bedrock.request.rate\_card\_version | For a third-party endpoint model, the rate card it was priced with. | 

Commonly used `bedrock.gateway.policy` attributes:


| Attribute | Description | 
| --- | --- | 
| bedrock.record.parent\_id | The bedrock.record.id of its request record. | 
| bedrock.limit.name | The limit's id in your policy. | 
| bedrock.limit.definition\_id | A stable ID for the limit. Group by this when summing, since a name can change. | 
| bedrock.limit.bucket | A digest that identifies the bucket charged (one per user for a per-user limit) without revealing whose it is. | 
| bedrock.limit.unit | usd or requests. | 
| bedrock.limit.capacity | The cap's amount. | 
| bedrock.limit.request\_charge | What this request charged the limit. | 
| bedrock.limit.used\_after\_request | The limit's usage including this request. | 
| bedrock.limit.window\_start, bedrock.limit.window\_end, bedrock.limit.resets\_at | The window the charge fell in and when it resets. | 

**Which requests have a record.** Every settled request has a record, including requests that no limit charged. A refused request has a record when it was refused after the gateway read the model name it asked for, for example a limit refusal. Requests refused earlier, such as a caller who failed authentication or a request with a malformed body, have no record.

When `invocationDataDelivery` is set, a `bedrock.gateway.invocation` record carries the request body, the response body, and the status. In the `OTEL_TRACES` format, each request is a `bedrock.gateway.request` span with a child `bedrock.gateway.policy` span for each limit, and bodies appear as `gen_ai.prompt` and `gen_ai.completion` attributes.

## CloudWatch metrics
<a name="gateway-monitoring-metrics"></a>

Amazon Bedrock publishes gateway metrics to your account in the `AWS/Bedrock` namespace. In the CloudWatch console, they appear under **By GatewayId**. Every metric has the `GatewayId` dimension.


| Metric | Additional dimensions | Statistic | Description | 
| --- | --- | --- | --- | 
| GatewayRequests | RequestedModel; Api | Sum | Requests that reached the gateway. | 
| GatewayRefusals | RefusalReason | Sum | Requests your policy refused, by reason. | 
| GatewayLimitRefusals | LimitId | Sum | Requests a limit refused, by limit. | 
| GatewayLimitUtilization | LimitId (published only with LimitId) | Percentiles, Average, Maximum | For each admitted request, how full the caller's bucket of its tightest limit was, in percent. | 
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

`RefusalReason` values are `gateway_spending_limit_exceeded`, `gateway_policy_denied`, `gateway_identity_claim_missing`, `gateway_unroutable_request`, `gateway_model_not_served`, and `gateway_not_configured`. Bucket quota refusals (`gateway_bucket_quota_exceeded`) aren't counted in `GatewayRefusals`, but do appear in gateway logs.

Dimension values are always your gateway ID, names and limit IDs from your policy, model IDs, or fixed values. No value a caller supplies becomes a dimension. To break cost down by user or team, use gateway logs.

Requests from callers in other accounts that your gateway admits are counted in the gateway owner's metrics.

## CloudTrail
<a name="gateway-monitoring-cloudtrail"></a>
+ **Management events.** Control plane operations such as `CreateGateway`, `UpdateGateway`, `CreateGatewayPolicyVersion`, `UpdateGatewayLimitBalance`, and `SimulateGatewayPolicy` are recorded as AWS CloudTrail management events. Use them to audit who changed a gateway's policy, logging, or a user's balance.
+ **Data events.** Inference through a gateway (`Messages`, `ChatCompletions`, `Responses`) is recorded as CloudTrail data events on the resource type `AWS::Bedrock::Gateway`. Data events aren't logged by default. To record them, add an advanced event selector for `AWS::Bedrock::Gateway` to your trail or event data store.

For token callers (`CUSTOM_JWT`), CloudTrail records `userIdentity` as anonymous. The caller's `sub` claim is in `additionalEventData.jwt.claims.sub`. To find one person's requests, query that field, or use the `bedrock.identity.<label>` attributes in gateway logs.

## Response headers
<a name="gateway-monitoring-headers"></a>

Every response from a gateway carries headers that describe what the gateway did. Clients can read them without any extra call.


| Header | When present | Description | 
| --- | --- | --- | 
| x-amzn-gateway-arn | Every governed response | The gateway that governed the request. | 
| x-amzn-gateway-refusal | Refusals | The refusal code, such as gateway\_spending\_limit\_exceeded. Read this to tell a gateway refusal from a model throttle; the response body uses the called API's own error shape. | 
| x-amzn-gateway-limit-name, x-amzn-gateway-limit, x-amzn-gateway-limit-unit, x-amzn-gateway-limit-remaining, x-amzn-gateway-limit-used-percent, x-amzn-gateway-limit-refill, x-amzn-gateway-limit-reset-at | When a limit applied | The limit closest to running out, and its balance. See [Limit headers](gateway-spend.md#gateway-spend-limit-headers). | 
| x-amzn-gateway-provider | When the policy has retry, failover, or circuit breaker rules | The provider\_id of the provider that answered the request. | 
| x-amzn-gateway-retries, x-amzn-gateway-retries-effective, x-amzn-gateway-retry-reason | When the provider has a retry list | Retries the gateway sent, how many it was allowed, and why it retried fewer times than configured. | 
| x-amzn-gateway-circuit | When a circuit breaker rule acted | open or probe. | 
| x-amzn-gateway-provider-request-id | Third-party endpoint targets | The request ID the third-party provider returned. | 
| retry-after, x-should-retry | Refusals and retryable errors | How long to wait, and whether SDKs should resend automatically. | 
| anthropic-ratelimit-unified-\* | Anthropic Messages path, when a limit applied | Limit status in the form Claude Code reads. | 
| x-codex-primary-used-percent, x-codex-primary-window-minutes, x-codex-primary-reset-at | Codex callers, when a limit applied | Limit status in the form Codex reads. | 

Callers from accounts other than the gateway owner's see limit details only for limits grouped by an identity label. See [Limit headers](gateway-spend.md#gateway-spend-limit-headers).