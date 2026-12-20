

# Manage spend and usage for a gateway

Use Amazon Bedrock Gateway to set spending and request-rate limits for traffic through your gateway. To see which requests counted toward a limit, use gateway request logs. To report what AWS billed for Amazon Bedrock model inference, use a Cost and Usage Report (CUR 2.0) that covers the gateway owner's account.


**Choose by goal**  

| If you want to… | Start here | 
| --- | --- | 
| Give each user or team a daily or monthly budget | Map a caller attribute to a gateway identity label and group a spending limit by that label. See [Set spend and rate limits](gateway-spend.md). | 
| Limit how many requests a caller can send per minute | Set a rate limit and choose which callers share it. See [Examples](gateway-spend.md#gateway-spend-examples). | 
| Find which requests counted toward a spending limit | Enable gateway request logging. Group request records by caller and sum bedrock.request.cost for requests charged against a dollar limit. See [Check which requests counted toward a limit](gateway-cost-by-principal.md#gateway-cost-by-principal-logs). | 
| Report billed Amazon Bedrock inference cost by IAM caller | In the gateway owner's CUR 2.0 export, include resource IDs and caller identity. Filter by gateway ARN and group by line\_item\_iam\_principal. See [Query billed usage and cost in CUR 2.0](gateway-cost-by-principal.md#gateway-cost-by-principal-report). | 


**Compare caller attribution**  

| Capability | IAM callers | OAuth 2.0 callers | 
| --- | --- | --- | 
| Choose who shares a limit | ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) Map an IAM attribute to a label. Use aws:PrincipalArn for a shared role budget. | ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) Map a verified token claim such as $.jwt.sub to a label for a per-user budget. | 
| Report token usage by caller | ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) Group gateway request logs by the label mapped to the IAM attribute. | ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) Group gateway request logs by the label mapped to the token claim. | 
| Report billed cost by caller in CUR 2.0 | ![supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-yes.png) Enable caller identity and resource IDs. An assumed role can appear as separate sessions. | ![not-supported](https://docs.aws.amazon.com/bedrock/latest/userguide/images/icons/icon-no.png) CUR 2.0 does not attribute billed cost to individual OAuth claims. Use gateway logs for usage by user. | 

**Give each developer a $10 daily budget**  
Suppose two developers assume the same IAM role. If you group a $10 daily limit by a label mapped to `aws:PrincipalArn`, they share $10. To give each developer $10 across sign-ins, have your identity provider set a stable session tag that callers can't override. Map `aws:PrincipalTag/UserId` to `caller_id`. For OAuth callers, map a stable claim such as `$.jwt.sub` to `caller_id`. In either policy, group the limit by `identity.caller_id`. See [How identity labels work](gateway-authentication.md#gateway-authentication-labels) and [Examples](gateway-spend.md#gateway-spend-examples).

The gateway checks the balance when it admits a request and applies the dollar charge after usage is known. An admitted request can take the balance over $10. If a caller is overdrawn, wait for the daily refill at midnight UTC or [credit the caller's balance](gateway-spend.md#gateway-spend-credit).

The gateway uses its price list for Amazon Bedrock models and your rate card for third-party models to count spend against the limit. That amount can differ from the bill. Third-party providers bill you directly. See [How cost is calculated](gateway-spend.md#gateway-spend-cost).

**Topics**
+ [Set spend and rate limits](gateway-spend.md)
+ [Set a spending limit and report costs by IAM principal](gateway-cost-by-principal.md)