

# Track gateway usage and costs

To find out how much your team spent invoking Amazon Bedrock models through one gateway, use a Cost and Usage Report (CUR 2.0) that covers the gateway owner's account. Amazon Bedrock bills that account for the inference.

1. In the export, select **Include caller identity (IAM principal) allocation data** and **Include resource IDs**.

1. In Amazon Athena, select the billing period you want to investigate and filter `line_item_resource_id` by the gateway ARN. Group the usage line items by `line_item_iam_principal` to see each caller's unblended usage cost. An assumed role can appear as separate sessions. For the full query, see [Query billed usage and cost in CUR 2.0](gateway-cost-by-principal.md#gateway-cost-by-principal-report).

To explain why a caller reached a gateway spending limit, use gateway request logs. For a dollar limit, `bedrock.request.cost` records the amount counted against the limit for that request. The gateway uses its price list to calculate this amount, so it can differ from the billed cost in CUR. See [Check which requests counted toward a limit](gateway-cost-by-principal.md#gateway-cost-by-principal-logs).