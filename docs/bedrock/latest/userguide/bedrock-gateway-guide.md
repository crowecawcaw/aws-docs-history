

# Amazon Bedrock Gateway

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

Amazon Bedrock Gateway lets a central team govern the model requests that applications and users send to Amazon Bedrock. AWS manages the gateway service's infrastructure, scaling, availability, and security. You control who can call your gateway, which models they can use, which providers serve their requests, and what spending limits apply. Point your applications at the gateway's endpoint to apply your policy to their requests.

<a name="gateway-why"></a>**Why use a gateway**

Use a gateway when you want one place to control model usage across many callers. Applications that use the Anthropic Messages, OpenAI Responses, or OpenAI Chat Completions APIs change only their base URL and credentials. Applications that call `InvokeModel` or `Converse` need to move to one of those APIs to go through a gateway.
+ **Spend and rate limits.** Set limits per user, group, IAM role, session, or other attribute you map. Choose a minute, hour, day, week, month, or a custom period. Limits are off by default. When a dollar balance is overdrawn, the gateway refuses new requests covered by that limit before they reach a model. Requests already in progress can take spending over the limit. See [When a request is charged](gateway-spend.md#gateway-spend-charging).
+ **Model access.** Choose which models each caller can use, define aliases such as `claude-latest` that you can repoint without code changes, and hide models that a caller can't use from model listings.
+ **Routing and reliability.** Split traffic across providers, retry requests that a provider refused before doing any work, and send a request to the same model on another provider. For models served by Amazon Bedrock, prompts stay within AWS. When your policy routes a request to an external provider, including during failover, the request leaves AWS and that provider's terms, data retention policies, and pricing apply. See [Third-party endpoints](gateway-routing.md#gateway-routing-third-party).
+ **Visibility.** Use response headers to identify the gateway that served a request and check the remaining balance when a limit applies. To track usage by caller, map a caller identifier in your policy and enable gateway request logging to Amazon S3 or an OpenTelemetry endpoint. To audit inference calls in CloudTrail, enable data events for your gateway. See [Monitor a gateway](gateway-monitoring.md).

<a name="gateway-workload"></a>**Can I use Gateway for my workload?**

How do I keep my existing PII guardrail in the request flow?  
To screen text independently of the model or provider your gateway selects, call `ApplyGuardrail` with your guardrail ID and version before sending input to the gateway and before returning output to the user. Enforce the block decision or use the masked text returned by the guardrail. See [Use the ApplyGuardrail API in your application](guardrails-use-independent-api.md).

Can I use one-hour prompt caching or a one-million-token context window?  
Check the Claude model behind your gateway alias. For models that support one-hour caching, set `"ttl": "1h"` in the Messages request's `cache_control` object. For models where the one-million-token context window is generally available, omit the context beta header. Gateway has no additional context header requirement. See [Supported models, Regions, and explicit caching limits](prompt-caching.md#prompt-caching-models) and [Models at a glance](model-cards.md).

Can callers use AWS PrivateLink or FIPS endpoints?  
Gateway requests are supported through an Amazon Bedrock Runtime interface VPC endpoint. FIPS endpoints are unsupported. See [Network access](gateway-iam.md#gateway-iam-network).

How do I check availability in AWS GovCloud (US)?  
Preview access is specific to the gateway owner's account and Region. Confirm access for the AWS GovCloud (US) Region where you plan to create the gateway with your AWS account team before deploying. See [Getting started with Amazon Bedrock Gateway](gateway-getting-started.md).

Where can I find pricing?  
See the [Amazon Bedrock pricing page](https://aws.amazon.com/bedrock/pricing/) for published rates. The prices used by a gateway to track spending limits are described in [How cost is calculated](gateway-spend.md#gateway-spend-cost). Those limits do not establish Gateway pricing at general availability.

**Topics**
+ [Govern inference with Amazon Bedrock Gateway](gateway.md)
+ [Get started](gateway-start.md)
+ [Connect](gateway-connect.md)
+ [Configure](gateway-configure.md)
+ [Manage spend and usage for a gateway](gateway-manage-usage.md)
+ [Monitor and troubleshoot](gateway-operations.md)
+ [Reference](gateway-reference.md)