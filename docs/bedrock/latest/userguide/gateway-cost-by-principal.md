

# Set a spending limit and report costs by IAM principal

**Note**  
Amazon Bedrock Gateway is in preview release and is subject to change. To request access, complete the [Amazon Bedrock Gateway preview access form](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html).

This example gives each IAM user or role a $10 daily spending limit for Amazon Bedrock model requests sent through one gateway in the same account. The gateway counts requests from the time you activate the limit. Direct calls to Amazon Bedrock stay outside the limit. If you only need a billing report, CUR 2.0 can attribute supported direct inference calls to their IAM callers without changing how applications send requests. See [IAM principal attribution](cost-mgmt-iam-principal-tracking.md).

## Set a daily limit per principal
<a name="gateway-cost-by-principal-limit"></a>

In your gateway policy's `AWS_IAM` authorizer, map the label `caller_id` to `aws:PrincipalArn` in the `identity` array. The policy in [Step 2: Write a policy](gateway-getting-started.md#gateway-getting-started-write-policy) already includes the following entry.

```json
{ "label": "caller_id", "key": "aws:PrincipalArn" }
```

In `models.limits`, replace the tutorial's `per-session-daily` limit with the following entry. Grouping by `identity.caller_id` gives each IAM user or role its own balance.

```json
{
  "id": "per-principal-daily",
  "group_by": ["identity.caller_id"],
  "entries": [
    { "spend": [{ "amount": "10", "unit": "USD", "period": "day" }] }
  ]
}
```

Validate and activate the new policy version as described in [Getting started with Amazon Bedrock Gateway](gateway-getting-started.md). Changing the grouping starts new balances. Each balance resets at midnight UTC. A request admitted before the balance runs out can take spend over $10, including when several requests run concurrently. See [Set spend and rate limits](gateway-spend.md).

If several people assume the same role, `aws:PrincipalArn` gives them one shared balance. For a separate balance per person, use a role session for each person and have your identity provider set a stable session tag such as `UserId` that callers can't choose or override. Map `caller_id` to `aws:PrincipalTag/UserId` and keep the same `group_by`. Every caller must have a value for a declared identity label. See [IAM keys you can map to labels](gateway-authentication.md#gateway-authentication-iam-keys).

## Query billed usage and cost in CUR 2.0
<a name="gateway-cost-by-principal-report"></a>

Amazon Bedrock bills the gateway owner for Amazon Bedrock model inference through the gateway. Create a CUR 2.0 export that covers the owner's account. Select **Include caller identity (IAM principal) allocation data** and **Include resource IDs**, and include the columns used in the query below. The caller identity option supplies the caller ARN without requiring any tags. The resource ID lets you select just this gateway. See [Creating a standard export](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-create-standard.html) and [Processing data exports](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-processing.html) for Athena setup.

To check your setup, send a model request through the gateway as each of two IAM users in the gateway owner's account. After the export refreshes, run the following query in Amazon Athena and look for both user ARNs. Billing data can take up to 24 hours to appear. Replace the database and table names, gateway ARN, and UTC date range with your own. The query sums usage and unblended cost for `Usage` line items, keeping input and output usage in their respective pricing units.

```sql
SELECT
    line_item_iam_principal AS caller,
    line_item_usage_type,
    pricing_unit,
    line_item_currency_code,
    SUM(line_item_usage_amount) AS usage_quantity,
    SUM(line_item_unblended_cost) AS unblended_usage_cost
FROM {{cur_database}}.{{cur_table}}
WHERE line_item_resource_id = '{{arn:aws:bedrock:us-east-1:111122223333:gateway/gw_abcdefghij0123456789}}'
  AND line_item_usage_start_date >= TIMESTAMP '{{2026-12-01 00:00:00}}'
  AND line_item_usage_start_date < TIMESTAMP '{{2027-01-01 00:00:00}}'
  AND line_item_line_item_type = 'Usage'
GROUP BY line_item_iam_principal, line_item_usage_type, pricing_unit, line_item_currency_code
ORDER BY caller, line_item_usage_type
```

For an assumed role, the export can identify the session, so several caller ARNs can contribute to one role's gateway balance. If you used the `UserId` session tag for a per-person limit, activate `iamPrincipal/UserId` as a cost allocation tag in Billing and include the `tags` column in your export. To total usage across each person's sessions, replace `line_item_iam_principal` in both `SELECT` and `GROUP BY` with `element_at(tags, 'iamPrincipal/UserId')`. Caller identity and IAM principal tag fields require CUR 2.0. See [IAM principal attribution](cost-mgmt-iam-principal-tracking.md).

## Check which requests counted toward a limit
<a name="gateway-cost-by-principal-logs"></a>

Enable gateway request logging with `loggingConfig`. In `bedrock.gateway.request` records, group by `bedrock.identity.caller_id` and sum `gen_ai.usage.input_tokens` and `gen_ai.usage.output_tokens` separately. For log delivery options, see [Configure gateway request logging](gateway-monitoring-logs.md).

To total the dollars counted against the limit, sum `bedrock.request.cost` on those same records. This field is present when a dollar limit counted the request. The gateway uses its model price list for this calculation, so the total can differ from billed cost. See [How cost is calculated](gateway-spend.md#gateway-spend-cost).