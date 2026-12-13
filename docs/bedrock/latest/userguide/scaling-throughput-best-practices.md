

# Capacity best practices

This topic explains how throughput limits work across Amazon Bedrock endpoints and provides best practices for scaling your generative AI applications.

## Amazon Bedrock endpoints
<a name="scaling-endpoints"></a>

Amazon Bedrock supports two endpoints for inference:
+ `bedrock-runtime.{region}.amazonaws.com` (recommended) — Supports the Bedrock-native InvokeModel and Converse APIs, the OpenAI-compatible Chat Completions and Responses APIs, and the Anthropic Messages API.
+ `bedrock-mantle.{region}.api.aws` — Supports the OpenAI-compatible Chat Completions and Responses APIs, and the Anthropic Messages API.

For most new applications, start with `bedrock-runtime`. For a complete comparison, see [Inference endpoints supported by Amazon Bedrock](endpoints.md).

## What are quotas and why are they needed?
<a name="scaling-what-are-quotas"></a>

A quota is the maximum number of tokens per minute (TPM) or requests per minute (RPM) that your account is allowed to use. It is not a reservation, and it does not set capacity aside specifically for your account. Increasing your quota raises the limit, not your available capacity, so it will not stop 503 or 529 errors on its own. Your quota is not a capacity guarantee. When demand spikes, requests can be queued or temporarily rejected, even if you are far below your limit. Design your application to bound concurrency, queue work, and retry transient errors without creating a retry surge. If you need capacity that is reserved rather than permitted, see [Increase model invocation capacity with Provisioned Throughput in Amazon Bedrock](prov-throughput.md).

## How quotas work on each endpoint
<a name="scaling-endpoint-differences"></a>

Both endpoint surfaces use the same underlying inference engine, but their quota accounting and throughput options differ. [`bedrock-runtime`](endpoints.md) uses per-model token quotas and, for some models, RPM quotas. [`bedrock-mantle`](endpoints.md) does not enforce RPM quotas and uses separate input-token and output-token quotas for models that have published quotas. Other models on `bedrock-mantle` might not have per-account quotas exposed in Service Quotas. Those models are still subject to throttling and transient errors, so measure your own token rate rather than assuming that throughput is unbounded.

## `bedrock-mantle` endpoint: throughput and quotas
<a name="scaling-mantle-quotas"></a>

The `bedrock-mantle` endpoint has the following quota behavior:
+ Models with published quotas have separate per-model, per-Region input-token and output-token quotas. In Service Quotas, their names begin with `[bedrock-mantle endpoint] Input tokens per minute` and `[bedrock-mantle endpoint] Output tokens per minute`, followed by the model name. Both are adjustable.
+ The endpoint does not enforce RPM quotas. Two workloads with the same RPM can consume very different numbers of tokens, so plan and rate-limit by tokens and concurrency instead of RPM alone.
+ When a request is admitted, the input-token check includes the input tokens plus the requested `max_tokens` value. After the response completes, the unused part of that reservation is replenished. Set `max_tokens` no higher than your application needs. A `max_tokens` value far above your actual output length can cause throttling while your measured token consumption still looks low.
+ Models without published TPM quotas do not currently have per-account TPM quotas exposed in Service Quotas. This does not mean that throughput is unlimited. Measure your own token rate and ramp gradually, because requests can still be throttled or rejected.
+ Batch inference and Provisioned Throughput are available only through `bedrock-runtime`.
+ Amazon Bedrock service tiers are available on select models. Service-tier and model support varies by model. See [Service tiers for optimizing performance and cost](service-tiers-inference.md) for more information.

You can look up the current value for your account, Region, and model in Service Quotas. These might differ from the default published figure, so the source of truth for the quotas in your account is what Service Quotas shows. For quota evaluation details and the AWS Support process for requesting an increase, see [Quotas for the bedrock-mantle endpoint](quotas-mantle.md). See the applicable [Models at a glance](model-cards.md) for model-specific endpoint, service-tier, and feature support.

## `bedrock-runtime` endpoint: throughput and quotas
<a name="scaling-runtime-quotas"></a>

The `bedrock-runtime` endpoint has the following quota behavior:
+ Per-model, per-Region token quotas count input and output tokens together. Output tokens consume quota according to a model-specific burndown rate.
+ Quotas are scoped to how you call the model, not just to the model. On-demand, cross-Region inference profiles, and global cross-Region inference profiles each have their own quota entries in Service Quotas, with names beginning `On-demand model inference`, `Cross-region model inference`, and `Global cross-region model inference`. Latency-optimized inference has its own entries as well. Check the quota for the exact combination you call: a quota increase granted for one does not raise the others.
+ Token-per-minute and request-per-minute quotas are separate entries, and some models have only one of the two. Many small requests can exhaust an RPM quota while token consumption is still low.
+ Not every quota can be raised. On-demand per-model quotas are generally not adjustable, while the cross-Region, global cross-Region, and `bedrock-mantle` quotas generally are. Service Quotas shows whether a given quota is adjustable, so check that before planning around an increase.
+ Some models also have a per-day token quota in addition to the per-minute quotas.
+ Per-minute and per-day token quotas are shared across the inference APIs that call the same model on this endpoint. Allocations for `bedrock-runtime` and `bedrock-mantle` are independent.
+ Custom inference profiles and batch inference have separate quotas and are available only through `bedrock-runtime`.

Look up the current value for your account, Region, and model in Service Quotas rather than relying on a published figure. For quota evaluation details, token-burndown details, and the quota-increase process, see [Quotas for the bedrock-runtime endpoint](quotas-runtime.md). See the applicable [Models at a glance](model-cards.md) for model-specific endpoint, service-tier, and feature support.

## Understanding HTTP error responses
<a name="scaling-http-errors"></a>

HTTP 429  
A 429 error usually means you went over your quota, so the request was rejected. Inspect the API-specific error type rather than relying on the HTTP status alone. A `ThrottlingException` or rate-limit error generally means that the request exceeded an account quota or a service rate limit. Some runtime operations also use HTTP 429 for `ModelNotReadyException`. On `bedrock-mantle`, check input and output TPM usage and the request's `max_tokens` value; the endpoint does not have an RPM quota. On `bedrock-runtime`, check combined token quotas and RPM, if the model has an RPM quota.

HTTP 503  
Unlike a 429, a 503 error is not about your quota: the service is temporarily unable to handle the request because of high demand or a capacity constraint in that model and Region at that moment. It does not indicate a problem with your account, and it does not mean that you exceeded a quota. Retry transient responses with exponential backoff and jitter. If the response persists, stop increasing traffic, reduce concurrency, and consider a different Region or cross-Region inference when supported. Capacity errors are most likely when a burst of traffic arrives faster than the ramp rate described in [Ramping up throughput](#scaling-ramp-up).

HTTP 529 (`overloaded_error`)  
Some model APIs return 529 when the model is temporarily unable to process the request because of high demand or insufficient serving capacity. Treat it as a transient capacity error. If the response includes a `Retry-After` header, wait for at least that duration before retrying, and add jitter so that clients do not retry simultaneously.

For API-specific causes and resolution steps, see [Troubleshooting Amazon Bedrock API Error Codes](troubleshooting-api-error-codes.md).

### Diagnosing throttling
<a name="scaling-diagnosing-throttling"></a>

A 429 generally indicates a quota or rate problem, while a capacity problem normally appears as a 503 or 529. To tell whether a 429 reflects your own quota, compare your [Amazon Bedrock runtime metrics](monitoring-runtime-metrics.md#runtime-cloudwatch-metrics) against the quota values that apply to the model and inference profile you call. The relevant metrics are `Invocations`, `InvocationThrottles`, `InputTokenCount`, and `OutputTokenCount`.
+ Throttled at or near your quota: smooth your traffic, bound concurrency, or request an increase if the quota is adjustable.
+ Throttled well below your quota: you are probably hitting a different limit than the one you are watching. Check whether the request rate is exhausting an RPM quota while token consumption stays low, whether a `max_tokens` value far above your actual output length is inflating the admission check, and whether a per-day token quota applies.
+ Throttled below a quota that was recently increased: confirm in Service Quotas that the new value is applied for the exact account, Region, model, and quota type, and that you are calling the same model and inference profile the increase was granted for. On-demand and cross-Region profile quotas are separate, as are token and request quotas.

## Recommended error handling
<a name="scaling-error-handling"></a>

### Transient errors
<a name="scaling-transient-errors"></a>

Retry only errors that are safe to retry, such as transient throttling and capacity errors. If the service returns a `Retry-After` header, honor it. Otherwise, implement exponential backoff with random jitter:
+ Start with a short delay (for example, 1 second).
+ Increase the delay after each retry and cap the maximum delay to fit your application's latency budget.
+ Add random jitter and avoid synchronized retries across workers.
+ Use a bounded retry budget that fits your application's latency objective. For example, limit the operation to six total attempts: the initial request and up to five retries.

Most AWS SDKs and popular HTTP libraries provide built-in support for this pattern. Retry-setting names differ: botocore's `total_max_attempts` includes the initial request, while the OpenAI and Anthropic SDKs' `max_retries` counts only retries. The following examples therefore use different numeric values to provide the same example six-attempt budget.

**Example Retry configuration for `bedrock-runtime` (AWS SDK / boto3)**  

```python
import boto3
from botocore.config import Config

config = Config(retries={"total_max_attempts": 6, "mode": "standard"})
client = boto3.client("bedrock-runtime", config=config)
```

**Example Retry configuration for `bedrock-mantle` (OpenAI SDK)**  

```python
from openai import OpenAI

client = OpenAI(
    api_key=api_key,
    base_url=f"https://bedrock-mantle.{region}.api.aws/v1",
    max_retries=5,
)
```

**Example Retry configuration for `bedrock-mantle` (Anthropic SDK)**  

```python
import anthropic

client = anthropic.Anthropic(
    api_key=api_key,
    base_url=f"https://bedrock-mantle.{region}.api.aws/anthropic",
    max_retries=5,
)
```

Configure connection and read timeouts separately from retries, based on the model and operation's documented maximum inference duration. A timeout that is shorter than a valid long-running inference request can cause avoidable retries and duplicate work.

### Sustained capacity errors
<a name="scaling-sustained-errors"></a>

If you receive persistent 503 or 529 errors, retries alone can amplify load. The service might be temporarily constrained, or the workload might exceed the throughput currently available for the model and Region. Take the following steps:
+ Stop the ramp and return to the last stable request rate and concurrency level.
+ Use bounded client-side concurrency, rate limiting, and request queues.
+ Defer or shed lower-priority requests until throughput recovers.
+ For `bedrock-runtime`, use cross-Region inference when the model supports it. You can also fail over to a geography-scoped or global inference profile, or, if your application can tolerate the difference in output, to another model that you have already tested. See [Have a tested fallback](#scaling-tested-fallback). For predictable, sustained workloads, evaluate [Provisioned Throughput](prov-throughput.md).
+ If the problem continues, check the AWS Health Dashboard and contact AWS Support with request IDs and UTC timestamps.

## Ramping up throughput
<a name="scaling-ramp-up"></a>

Available on-demand throughput can vary by model, Region, and time. Not all requests within a quota are guaranteed to succeed during periods of high demand, so ramp gradually when launching a workload, changing models or Regions, or making a large traffic increase. This is especially important for `bedrock-mantle` models that do not have a published per-account quota.

### Recommended ramp-up procedure
<a name="scaling-ramp-procedure"></a>

Increase traffic by no more than about 50 percent every 15 minutes. The following procedure applies that rate. Treat the specific values as a starting point that works for most workloads, not as a schedule the service guarantees or a throughput commitment.

1. Estimate the target token rate and concurrency for each endpoint, model, and Region. For `bedrock-mantle`, track input and output tokens separately and include the requested `max_tokens` value in the input-token admission estimate.

1. Begin at a known stable baseline below the target. If you do not have a baseline, start with a small representative load instead of sending the full target volume.

1. Hold each level for at least 15 minutes and confirm that it is steady. Watch request success, 429, 503, and 529 error rates, latency percentiles, token consumption, concurrency, and queue depth.

1. Increase by no more than about 50 percent, then hold for another 15 minutes. Change only one major load dimension at a time so that you can identify the cause of a regression.

1. If throttling, capacity errors, or latency rise beyond your threshold, pause the ramp, honor any `Retry-After` header, and return to the last level that was steady. Resume from there with a smaller step.

1. Repeat until you reach the target, and run the same validation for every model and Region that will receive production traffic.

**Example Ramping toward a 2,000 RPM target**  
Suppose your target is 2,000 RPM and sending that volume directly returns 503 responses. Reduce to 1,000 RPM. If errors persist, reduce again to 500 RPM. Once requests succeed consistently at 500 RPM, hold for 15 minutes, then step up to 750, hold again, then 1,125, and continue until you reach your target. If a step produces sustained errors, return to the last steady level and resume with a smaller increment.

Adjust the step size and hold time to your workload. A longer hold suits traffic with high variance, and a smaller step suits a model you have not yet run at volume. Do not use RPM as the only control signal: request token sizes and response lengths change token consumption substantially even when RPM stays constant, so apply the same discipline to your token rate.

**Note**  
Ramping gradually makes capacity errors less likely but cannot eliminate them, and the ramp rate itself is not adjustable through Service Quotas or AWS Support. For workloads that cannot tolerate these errors, see [Increase model invocation capacity with Provisioned Throughput in Amazon Bedrock](prov-throughput.md).

For `bedrock-mantle` quota increases, follow [Requesting a quota increase](quotas-mantle.md#quotas-mantle-increase). For `bedrock-runtime`, follow [Requesting a quota increase](quotas-runtime.md#quotas-runtime-increase).

## Additional best practices
<a name="scaling-additional-best-practices"></a>
+ Spread large workloads across multiple minutes and consider time-of-day patterns to avoid peak usage periods.
+ Test with representative distributions of input size, output size, latency, and concurrency. Avoid sending a sudden burst of test requests.
+ Use token-aware client-side rate limiting, bounded concurrency, and bounded queues. An RPM-only limiter does not protect against changes in request size.
+ For asynchronous, high-volume offline jobs, use [batch inference](batch-inference.md) on `bedrock-runtime`.
+ For supported models and non-time-sensitive requests that can tolerate variable latency, consider the [Flex service tier](service-tiers-inference.md).

### Keep prompt caching working
<a name="scaling-prompt-caching"></a>
+ Keep a stable prompt prefix and warm the cache before a peak. For supported models and cache checkpoints, see [prompt caching](prompt-caching.md).
+ Watch your cache hit rate. A cold cache is a common reason a load test needs more throughput than production does.
+ Moving traffic to another Region or model loses the cache until it builds again, which raises latency and adds cache-write cost.

### Have a tested fallback
<a name="scaling-tested-fallback"></a>
+ Choose a fallback model with similar capability, and test it before you need it. Tool support, context limits, and behavior can differ.
+ Request quota increases ahead of time for every model and inference profile you might shift traffic to. An increase granted for one does not raise the others.
+ Use feature flags to gradually transition traffic between models rather than switching all traffic at once.
+ If you run your own proxy or client-side router, keep it thin: a circuit breaker, a shared retry budget, a short ordered fallback list, and metrics for errors, latency, and cache hit rate. If you use Amazon Bedrock Gateway, see [Improve reliability with retries, failover, and circuit breakers](gateway-reliability.md).

## Regional availability and cross-Region inference
<a name="scaling-regional-availability"></a>

This section answers common questions about Regional throughput and cross-Region inference.

**Q: Why does the same request succeed in one Region but fail in another?**

A: On-demand throughput is allocated per Region and can vary across Regions. A workload that targets a single Region can encounter capacity errors during periods of high demand. With [`bedrock-runtime`](endpoints.md), use [Global cross-Region inference](global-cross-region-inference.md) when the model and your data-residency requirements support it.

**Q: Does a cross-Region inference profile guarantee that my request succeeds?**

A: No. It improves the likelihood, but routing is limited to the Regions the profile covers, and when demand for a model is high it is often high in all of those Regions at once. That is most common shortly after a model launches. Routing is also not an unlimited retry, so a request can still return a 503 or 529 when every destination is busy.

**Q: I use a geography-scoped profile. Should I switch to a global profile?**

A: If your data-residency requirements allow it, yes. A global profile gives the router more destinations to choose from.

**Q: Do I still need backoff, retries, and a gradual ramp with a cross-Region profile?**

A: Yes. Apply backoff, retries, and the ramp rate in [Ramping up throughput](#scaling-ramp-up) even when you use a cross-Region profile.

**Q: Can I check which Region has throughput available right now and send traffic there?**

A: No. Amazon Bedrock does not publish live per-Region throughput availability, and it changes too quickly to select a Region by hand: a Region that has headroom now can be constrained an hour later. Prefer a cross-Region or global profile, which performs this selection automatically, over switching Regions yourself.

**Q: Should I implement my own Regional failover?**

A: Prefer a cross-Region or global profile. If you do implement your own, verify model availability in every target Region and apply bounded retries so that failover does not create a traffic surge. If you need predictable throughput in one specific Region, use [Increase model invocation capacity with Provisioned Throughput in Amazon Bedrock](prov-throughput.md) rather than Regional failover.

## Getting help
<a name="scaling-getting-help"></a>
+ **Throughput planning** — Estimate peak input and output tokens, response latency, concurrency, and queueing tolerance for each model and Region. Include workload-specific headroom, and contact your AWS account team for large or business-critical launches.
+ **Performance optimization** — Monitor prompt size, generated tokens, `max_tokens`, latency percentiles, and cache usage when supported. Optimize prompts and output limits to avoid reserving or consuming unnecessary tokens.
+ **Support escalation** — When opening an AWS Support case, include the endpoint, Region, model or inference profile ID with its version, HTTP status and API error type, request IDs, UTC timestamps, observed error rate, token rate, request rate, concurrency, and your scaling timeline. If you are reporting 503 or 529 responses, state whether the traffic that produced them followed the ramp rate in [Ramping up throughput](#scaling-ramp-up).

## Summary of recommendations
<a name="scaling-summary"></a>


| Scenario | Recommendation | 
| --- | --- | 
| General workloads | Start with bedrock-runtime. Use bedrock-mantle for capabilities or models that require it. See [Inference endpoints supported by Amazon Bedrock](endpoints.md). | 
| Transient 429, 503, or 529 errors | Inspect the API error type. For retryable errors, honor Retry-After and retry with exponential backoff and jitter within a bounded retry budget. | 
| Sustained capacity errors | Stop ramping, return to the last stable level, bound concurrency and queues, defer lower-priority work, and use cross-Region inference where supported. | 
| Quota planning | Use separate input and output TPM for bedrock-mantle. Use combined token quotas, token burndown, and RPM where applicable for bedrock-runtime. Look up current values in [Service Quotas](https://console.aws.amazon.com/servicequotas/home) for the exact model and inference profile you call. | 
| Launching or increasing traffic | Ramp by no more than about 50 percent every 15 minutes, holding each level until it is steady. See [Ramping up throughput](#scaling-ramp-up). | 
| Need predictable capacity | A quota is a permission, not a reservation, so an increase will not prevent capacity errors. Use [Provisioned Throughput](prov-throughput.md) for the exact model version you call. | 
| Large offline processing | Use [batch inference](batch-inference.md) for asynchronous jobs. Use the [Flex service tier](service-tiers-inference.md) for supported, non-time-sensitive requests that can tolerate variable latency. | 