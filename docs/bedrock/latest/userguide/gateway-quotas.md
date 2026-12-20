

# Quotas for Amazon Bedrock Gateway

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

This page lists the quotas and limits that apply to gateways, policy documents, and gateway requests. Quotas apply per AWS account per Region unless stated otherwise.

## Gateways and policy versions
<a name="gateway-quotas-gateways"></a>


| Resource | Quota | Adjustable | 
| --- | --- | --- | 
| Gateways per account | 10 | No | 
| Policy versions retained per gateway, including FAILED versions | 1,000 | No | 
| Gateway name | 1 to 30 ASCII letters and digits, with single hyphens between them. Names don't have to be unique. | No | 
| Gateway description | Up to 200 characters | No | 
| Policy version description | 1 to 200 characters | No | 
| Log destinations per gateway | 1 | No | 

Creating a gateway past the quota fails with `ServiceQuotaExceededException`, and so does creating a policy version past the version quota. A dry run doesn't count toward the version quota.

## Policy documents
<a name="gateway-quotas-documents"></a>


| Item | Limit | 
| --- | --- | 
| Document size | 256 KiB of text (262,144 characters) | 
| Matching work for one request | 16,384 units | 
| Key length, anywhere in the document | 400 characters | 
| Authorizers | 1 | 
| Identity labels per authorizer | 5 | 
| Resource providers | 8 | 
| Rate cards named across a policy's models | 8 | 
| Target filtering nodes | 128 | 
| Limits | 100 | 
| Entries per limit | 100 | 
| group\_by keys per limit | 8 | 
| Caps across all limits | 100 | 
| Routing rules, all types together | 32 | 
| to entries in a failover or circuit\_breaker rule | 7 | 
| Retries per retry entry | 2 | 
| Findings returned per list (errors, warnings) | 100 | 

Matching work estimates what comparing one request against the policy could cost. Each value in a target filtering selector or a limit's `match` costs its length in UTF-8 bytes, and each filter node, selector, condition, limit, and `group_by` key costs 1. Target filtering is counted twice, so a policy whose selector values all sit in target filtering reaches the bound at roughly 8,000 bytes of values in total. A character outside ASCII costs more than one byte, and a Japanese character costs 3, so the same policy reaches the bound at about 2,700 such characters. The bound applies to the total across the whole policy, so many short values can reach it as well as one long one, and a policy over it is refused when you create or dry-run the version. The message doesn't name the value that caused it.

## Limits and balances
<a name="gateway-quotas-balances"></a>


| Item | Quota | Adjustable | 
| --- | --- | --- | 
| Active limit buckets per account, across all of its gateways | 100,000 | Yes, up to 1,000,000. Contact AWS Support. | 
| Credits per cap and bucket with UpdateGatewayLimitBalance, in a daily period | 3 | No | 
| Credits per cap and bucket with UpdateGatewayLimitBalance, in a weekly or monthly period | 10 | No | 
| Largest single credit (credit: {"full": {}}) | 1,000,000 USD for a spend cap; 1,000,000,000 requests for a rate cap | No | 
| Spend cap amount | Up to 9,007,199.254740991 USD, with at most 9 decimal places | No | 
| Rate cap amount | 1 to 9,007,199,254,740 requests | No | 
| Cap period | 1 minute to 30 days | No | 
| Identity label value | 512 characters | No | 

A bucket is the balance a limit keeps for one combination of its `group_by` values, such as one caller's daily spend. A request that would create a bucket past the account's quota is refused with HTTP 400 and `gateway_bucket_quota_exceeded`. Requests that only use existing buckets aren't affected.

A credit past the per-period count fails with `ServiceQuotaExceededException`.

## Gateway requests
<a name="gateway-quotas-requests"></a>


| Item | Limit | 
| --- | --- | 
| Retries per request that a policy can ask for | 2 | 
| Attempts per request, including retries and a failover hop | 4 | 
| Failover hops per request | 1 | 
| Time window for a request's retries and failover | 30 seconds | 

A gateway can also send fewer retries than the policy allows. For the service's own per-request retry ceiling and the conditions under which a failure is retried at all, see [Improve reliability with retries, failover, and circuit breakers](gateway-reliability.md).

Gateway requests are also subject to Amazon Bedrock's own quotas for the models and inference profiles they use. Amazon Bedrock models are served through cross-Region inference profiles, so gateway traffic counts against your account's cross-Region inference quotas.

## Control plane API
<a name="gateway-quotas-control-plane"></a>


| Item | Limit | 
| --- | --- | 
| ListGateways and ListGatewayPolicyVersions page size (maxResults) | 1 to 1,000, default 100 | 
| SimulateGatewayPolicy sample requests per call | 1 to 10 | 
| Caller attributes per sample | 50 | 
| Values per list attribute | 100 | 
| Assumed balances per sample | 50 | 
| Routing pins per sample | 20 | 
| UpdateGatewayLimitBalance reason | 1 to 256 characters | 
| Dimension values per credit | 20 | 