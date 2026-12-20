

# Track usage and costs in Amazon Bedrock

Amazon Bedrock provides multiple ways to attribute model inference usage and costs to specific users, teams, applications, environments, or experiments. You can use a single mechanism or combine several. For example, use IAM principal attribution for per-user visibility alongside projects for per-application tagging, and request metadata for per-call experiment tracking.

**Tip**  
If you're not sure which mechanism fits your use case, start with the [Frequently asked questions](cost-mgmt-faq.md) at the end of this chapter. It answers common decision questions like "I want per-user, per-prompt attribution — what are my choices?" and "What's the difference between classic CUR and CUR 2.0?".

## Choosing an approach
<a name="cost-management-choosing-approach"></a>

The cost attribution method you choose depends on which dimension you want to track, which Amazon Bedrock APIs you use, and what level of granularity you need. The following two tables present complementary views. Use the first to look up mechanisms by your goal, and the second to compare mechanisms side by side.

**Choose by goal**  
If you know what you want out of cost tracking, start here.


| If your goal is… | Use | 
| --- | --- | 
| Per-user or per-team dollars on your bill | [IAM principal attribution](cost-mgmt-iam-principal-tracking.md) | 
| Billed inference cost by caller for one Amazon Bedrock gateway | [Track gateway usage and costs](cost-mgmt-gateway.md) | 
| Per-application or per-workload dollars | [Application inference profiles](cost-mgmt-application-inference-profiles.md) (bedrock-runtime), or [Projects](cost-mgmt-projects.md) and [Workspaces](cost-mgmt-workspaces.md) (bedrock-mantle) | 
| Per-prompt token usage and cost, sliced by any dimension | [Per-request metadata tagging](cost-mgmt-request-metadata.md), with [model invocation logs](model-invocation-logging.md) | 
| Per-user and per-prompt detail | [Model invocation logs](model-invocation-logging.md), with the user taken from the identity ARN or a [request-metadata](cost-mgmt-request-metadata.md) tag | 
| Both invoice-accurate dollars and per-prompt detail | Combine a native method (for example, [IAM principal attribution](cost-mgmt-iam-principal-tracking.md)) with [Per-request metadata tagging](cost-mgmt-request-metadata.md) | 

**Compare mechanisms**  
The following table compares the available mechanisms by what they let you attribute by, what they output, the granularity of that output, where the data is delivered, and which endpoints they support.


| Mechanism | Attribute by | Output | Granularity | Data destination | Supported APIs | Direct `bedrock-runtime` | Direct `bedrock-mantle` | Amazon Bedrock Gateway | 
| --- | --- | --- | --- | --- | --- | --- | --- | --- | 
| [IAM principal attribution](cost-mgmt-iam-principal-tracking.md) | IAM user or role session | Billed dollars | Per caller, usage type, and day | AWS Cost Explorer or CUR 2.0. Use CUR 2.0 to filter by gateway ARN. | Direct calls: InvokeModel, Converse, Chat Completions, Responses<br />Gateway calls: Messages, Chat Completions, Responses | ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) | ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) | ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) | 
| [OAuth 2.0 identity claims](gateway-authentication.md#gateway-authentication-jwt-claims) | Verified token claim mapped to a user or team label | Token usage and, when a dollar limit applies, spend counted against that limit | Per request | [Gateway request logs](gateway-monitoring-logs.md) in Amazon S3 or an OpenTelemetry destination | Messages, Chat Completions, Responses | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) | ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) | 
| [Application inference profiles](cost-mgmt-application-inference-profiles.md) | Profile resource tags | Billed dollars | Aggregated, per usage type per day | AWS Cost Explorer / CUR 2.0 | InvokeModel, Converse, Chat Completions | ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) | 
| [Projects](cost-mgmt-projects.md) | Project resource tags | Billed dollars | Aggregated, per usage type per day | AWS Cost Explorer / CUR 2.0 | Responses, Chat Completions | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) | ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) | 
| [Workspaces](cost-mgmt-workspaces.md) | Project resource tags through workspace header | Billed dollars | Aggregated, per usage type per day | AWS Cost Explorer / CUR 2.0 | Anthropic Messages | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) | ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) | 
| [Per-request metadata tagging](cost-mgmt-request-metadata.md) | Per-request key-value tags | Token counts (you convert to cost) | Per request | Invocation logs only | InvokeModel, InvokeModelWithResponseStream, Converse, ConverseStream | ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) | 

**Note**  
The native methods ([IAM principal attribution](cost-mgmt-iam-principal-tracking.md), [Application inference profiles](cost-mgmt-application-inference-profiles.md), [Projects](cost-mgmt-projects.md), and [Workspaces](cost-mgmt-workspaces.md)) deliver aggregated billed dollars to AWS Cost Explorer and CUR 2.0. The finest grain is per usage type per day, attributed by identity or tag; they do not produce a per-request row. For per-request token counts, use model invocation logs for supported direct calls (see [Monitor model invocation using CloudWatch Logs and Amazon S3](model-invocation-logging.md)) or gateway request logs for calls through a gateway.  
For OAuth callers, enable gateway request logging and map a verified claim such as `sub` to an identity label. Group the logs by that label to report usage by user. Amazon Bedrock bills the gateway owner for Amazon Bedrock model inference. The amount counted against a gateway spending limit can differ from the billed cost. To set a limit per user or team, see [Gateway spend and rate limits](gateway-spend.md).

## Attribution behind a self-managed LLM proxy
<a name="cost-management-llm-gateway"></a>

When a proxy you manage calls Amazon Bedrock on behalf of many users with a shared IAM role, Amazon Bedrock records that role as the caller's identity. To preserve user-level attribution, choose based on the output you need. If your applications use Amazon Bedrock Gateway, see [Track gateway usage and costs](cost-mgmt-gateway.md).
+ For per-user dollars in your billing tools, have the gateway assume its Amazon Bedrock role per user or tenant, using a per-user `RoleSessionName` or session tags. Cache the resulting credentials for the session lifetime to avoid an AWS STS call on every request. For more information, see [IAM principal attribution](cost-mgmt-iam-principal-tracking.md).
+ For per-prompt detail, set the user in [request metadata](cost-mgmt-request-metadata.md) on each call. Request metadata varies per request without additional AWS STS calls, which session tags cannot do on a shared session.