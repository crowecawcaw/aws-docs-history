

# Configuring metering for usage with SaaS subscriptions

For software as a service (SaaS) subscriptions, you meter for all usage, and then customers are billed by AWS based on the metering records that you provide. For SaaS contracts, you only meter for usage beyond a customer’s contract entitlements. The following sections provide information about how to configure metering for usage with SaaS products. 

**Note**  
Don't meter Agentic Commerce products. AWS Marketplace meters each verified payment on the buyer's account, and doesn't accept seller metering records for the `agentic_commerce_default` dimension.

When your application meters usage for a customer, your application is providing AWS with a quantity of usage accrued. Your application meters for the pricing dimensions that you defined when you created your product, such as gigabytes transferred or hosts scanned in a given hour. For example, if you charge based on the amount of data sent into your application, you can measure the amount of data and send a corresponding metering record once an hour. AWS calculates a customer’s bill using the metering data along with the prices that you provided when you created your product.

To report fractional usage, set `QuantityAsDecimal` instead of `Quantity` in each usage record. `QuantityAsDecimal` is a string with up to 10 digits before the decimal point and up to 6 digits after it, for example `17.42`. For more information, see [UsageRecord](https://docs.aws.amazon.com/marketplacemetering/latest/APIReference/API_UsageRecord.html) in the *AWS Marketplace Metering Service API Reference*.

**Note**  
AWS calculates charges from the exact usage quantity that you send, including all decimal places. Some interfaces display fewer decimal places: the [Usage dashboard](usage-dashboard.md) and the [Daily Usage data feed](data-feed-daily-usage.md) show 2 (for example, `17.123456` shows as `17.12`), and the **Bills** page in the AWS Billing and Cost Management console shows up to 3. AWS Cost and Usage Reports store usage amounts as floating-point numbers, which are exact up to 15 significant digits. A quantity with more digits might be rounded in its last decimal place. For example, `9999999999.999999` can show as `9999999999.999998`.

For products that support Concurrent Agreements, metering operates at the license level rather than the product level. Each usage record must include a `LicenseArn` to identify which specific agreement the usage applies to. The `LicenseArn` is obtained from the `ResolveCustomer` API response during SaaS registration. This enables buyers to maintain multiple active agreements for the same product, with usage tracked and billed separately per agreement. For how SSE Connect products obtain the `LicenseArn`, see [Accessing the AWS Marketplace Metering and Entitlement Service APIs](additional-product-types-metering.md).

**Note**  
Optionally, you can split the usage across properties that you track. These properties are exposed to the buyer as tags. These tags allow the buyer to view their costs split into usage by the tag values. For example, if you charge by the user, and users have a `Department` property, you could create a usage allocations with tags that have a key of `Department`, and one allocation per value. This doesn't change the price, dimensions, or the total usage that you report, but allows your customer to view their costs by categories appropriate to your product. For more information, see [Vendor-metered tagging (Optional)](#saas-vendor-metered-tagging).

**Topics**
+ [Meter on an hourly basis](#metering-hourly)
+ [Configure your product to meter usage](#configure-application-for-meter-usage)
+ [Vendor-metered tagging (Optional)](#saas-vendor-metered-tagging)

## Meter on an hourly basis
<a name="metering-hourly"></a>

We recommend that you report usage to AWS on an hourly basis for all your customers in batches of up to 25 at a time. This gives customers as much granular visibility into their usage and costs as possible. If you aggregate usage in time periods greater than an hour (for example, one day), note the following considerations.
+ AWS can only bill customers for usage of your product upon receiving metering records from you. You're responsible for ensuring that your product’s metering records are successfully transmitted and received. You can use AWS CloudTrail to verify the record or records that you send are accurate. You can also use the information to perform audits over time. For more information, see [Logging AWS Marketplace API calls with AWS CloudTrail](cloudtrail-logging.md). 
+ If this is a SaaS with the pricing model "Subscription" (not pricing models "Contract" or "Contract with Consumption"), then the buyer can unsubscribe at any time. When the buyer initiates this unsubscribe action, the seller will receive an `unsubscribe-pending` [notification](saas-notification.md#saas-sns-subscription-message-body) and have 1 hour to send in all unreported usage before the final `unsubscribe-success` notification. Anything after the second notification will not be honored. The other two pricing models have a set duration based on the time of subscription and the buyer cannot unsubscribe during it. They can only turn off autorenewal. The same notification is sent at the end of that duration if not autorenewing.
+ For products with Concurrent Agreements: The unsubscribe notification and 1-hour window applies per individual agreement, not per product. If a buyer cancels one of multiple active agreements, you can continue metering against the remaining active licenses. Only usage for the canceled agreement must be submitted within the 1-hour window after receiving the `unsubscribe-pending` notification for that specific license.
+ If you don't send metering records hourly and there is an application or network outage, your records will be further behind. This may result in unreported usage if the application or network outage is restored after the subscription expires.
+ Even if there is no usage to report, you can continue sending metering records every hour and record a quantity of 0 if there is no usage to report for that hour. Note that after you report a buyer's usage of a dimension, 0 or more, you cannot amend the record. Thus it is best practice to report usage for the previous hour. Usage reported is visible in the buyer's [AWS Billing and Cost Management](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-what-is.html) console throughout the billing cycle. The console shows each dimension of your product in a separate line item with the total number of units consumed and the total cost for that line item consumed for that billing cycle or thus far, even if the dimension price is $0 per unit. If enabled, the [AWS Cost and Usage Report (CUR)](https://docs.aws.amazon.com/cur/latest/userguide/what-is-data-exports.html) shows this detail including the per unit rate. These reports are not updated in real time.
+ During publishing, the AWS Marketplace Operations team will test that the SaaS application sends the metering record successfully before allowing the product to be published. Typically, the team will perform a mock sign up of the SaaS and confirm that a metering record is received.

**Note**  
If your SaaS product is integrated with another AWS managed service that handles metering in a different way (such as Amazon SageMaker Ground Truth, or AWS WAF), then you do not need to integrate with AWS Marketplace metering service. Metering for your product should only happen in one system to avoid double billing your customer. Note that AWS Marketplace isn't publishing new AWS WAF products at this time.

## Configure your product to meter usage
<a name="configure-application-for-meter-usage"></a>

**Tip**  
If you use an AI coding agent, it can follow AWS-authored guidance for this integration through the **aws-marketplace-metering** agent skill. An agent connected to the AWS MCP server (`https://aws-mcp.us-east-1.api.aws/mcp`) discovers the skill with the `search_documentation` tool and loads it with the `retrieve_skill` tool. The skill is also published in the public [aws-marketplace-metering skill](https://github.com/aws/agent-toolkit-for-aws/tree/main/skills/specialized-skills/aws-marketplace-skills/aws-marketplace-metering) in the AWS Agent Toolkit repository on GitHub. For setup instructions, see the [AWS Agent Toolkit User Guide](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/). Review any code the agent generates before you use it in production, because metering errors affect billing.

 You use the `BatchMeterUsage` operation in the AWS Marketplace Metering Service to deliver metering records to AWS. Keep the following in mind: 
+  We require sellers to use batching by using the `BatchMeterUsage` operation. 
+  We deduplicate metering requests on the hour. 
  + For non-Concurrent Agreements products: Requests are deduplicated per product/customer/hour/dimension. For Concurrent Agreements products: Requests are deduplicated per license/customer/hour/dimension.
  + You can always retry any request, but if you meter for a different quantity, the original quantity is billed. Quantities are compared by value: `17`, `17.0`, and `17.00` are the same quantity, whether you send it in `Quantity` or `QuantityAsDecimal`. For Concurrent Agreements products: retrying with the same `LicenseArn` is safe and follows standard deduplication rules. However, switching between `ProductCode` and `LicenseArn` for the same usage window will cause duplicate billing.
  +  If you send multiple requests for the same customer/dimension/hour, the records are not aggregated. 
+ Sellers can send metering records with a timestamp up to 24 hours in the past if the customer is subscribed to your product. If the customer unsubscribes, sellers have to send the metering records within 1 hour of the customer unsubscribing. 

  At the end of each billing cycle, you have a 6-hour grace period to submit usage records for the previous billing month. Submit records before 06:00 UTC on the first day of the next month. After this grace period, we don't accept those records.
+ `BatchMeterUsage` payloads must not exceed 1MB. Choose the number of usage records to send in a `BatchMeterUsage` request so that you don't exceed the size of the payload.
+  The AWS Marketplace Metering Service is available in the AWS Regions listed in [AWS Marketplace endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/aws-marketplace.html) in the *AWS General Reference*. For more information, see [BatchMeterUsage](https://docs.aws.amazon.com/marketplacemetering/latest/APIReference/API_BatchMeterUsage.html). 
+ Concurrent agreements: A single customer may have multiple active agreements for your product. Each agreement has a unique `LicenseArn` and usage is tracked separately per license. Review the new integration for Concurrent Agreements [here](https://catalog.workshops.aws/mpseller/en-US/saas/integration-for-concurrent-agreements). For new implementations, each `UsageRecord` must include a `LicenseArn` field to identify which agreement the usage applies to. The `LicenseArn` is obtained from the `ResolveCustomer` API response.

**Note**  
For existing implementations: When you are migrating from product-based metering to license-based metering, don't send metering records with both `LicenseArn` and `ProductCode` for the same customer within the same hour. This will result in duplicate billing. Do not include `ProductCode` at the request level. The `LicenseArn` in each `UsageRecord` identifies both the product and the specific agreement.

For code examples, see [Code examples for SaaS product integration](saas-code-examples.md).

### Example: Host scanning
<a name="host-scanning-example"></a>

 Your product analyzes computing hardware for known security vulnerabilities. Customers manually initiate or schedule these scans of their Amazon Elastic Compute Cloud (Amazon EC2) instances. As your product performs these scans, it tallies the number of unique hosts scanned every hour. In this example, for **Dimension unit type**, you choose **Host hours**. You can declare multiple dimensions for the types of hosts scanned. For example, you can charge different prices for small, medium, and large hosts. 

### Example: Log analysis
<a name="log-analysis-example"></a>

 Your SaaS product digests logs that are generated by customer products, reporting trends, and anomalies. As customers upload logs to your product, you measure the quantity of data received in megabytes, gigabytes, or terabytes. On the tenth minute of every hour, a cron job reads this usage for each customer for the previous hour. The job builds a batch report and uses the `BatchMeterUsage` operation to send it to AWS. In this example, for **Dimension unit type**, you choose **MB**, **GB**, or **TB**. Your product can also meter for the amount of log data stored for any given hour. In this case, your product can meter along two dimensions: data received in the hour and total data stored in the hour. You can continue to meter for data stored until the customer deletes this data or it expires. 

## Vendor-metered tagging (Optional)
<a name="saas-vendor-metered-tagging"></a>

Vendor-metered tagging helps Independent Software Vendors (ISVs) give the buyer more granular insight into their software usage and can help them perform cost allocation.

There are many ways to tag a buyer's software usage. One way is to first ask your buyers what they want to see in their cost allocation. Then you can split the usage across properties that you track for the buyer’s account. Examples of properties include `Account ID`, `Business Unit`, `Cost Centers`, and other relevant metadata for your product. These properties are exposed to the buyer as tags. Using tags, buyers can view their costs split into usage by the tag values in their AWS Billing Console ([https://console.aws.amazon.com/costmanagement/](https://console.aws.amazon.com/costmanagement/)). Vendor-metered tagging doesn't change the price, dimensions, or the total usage that you report. It allows your customer to view their costs by categories appropriate to your product.

In a common use case, a buyer subscribes to your product with one AWS account. The buyer also has numerous users associated with the same product subscription. You can create usage allocations with tags that have a key of `Account ID`, and then allocate usage to each user. In this case, buyers can activate the `Account ID` tag in their Billing and Cost Management console and analyze individual user usage.

### Seller experience
<a name="saas-vendor-metered-tag-seller"></a>

Sellers can aggregate the metering records for resources with the same set of tags instead of aggregating usage for all resources. For example, sellers can construct the metering record that includes different buckets of `UsageAllocations`. Each bucket represents `UsageQuantity` for a set of tags, such as `AccountId` and `BusinessUnit`. 

In the following diagram, **Resource 1** has a unique set of `AccountId` and `BusinessUnit` tags, and appears in the **Metering Record** as a single entry. 

**Resource 2** and **Resource 3** both have the same `AccountId` tag, `2222`, and the same `BusinessUnit` tag, `Operations`. As a result, they're combined into a single `UsageAllocations` entry in the **Metering Record**.

![Diagram showing how vendor metering tags combine usage data. Three resources (Resource 1, 2, and 3) with different AccountIds and BusinessUnits are consolidated into a single Metering Record with UsageAllocations grouped by AccountId and BusinessUnit before being sent to the AWS Marketplace Metering Service.](https://docs.aws.amazon.com/marketplace/latest/userguide/images/seller-vendor-meter-tag.png)


Sellers can also combine resources without tags into a single `UsageAllocation` and send it as one of the entries in `UsageAllocations`.

Limits include:
+ Number of tags – 5
+ Size of `UsageAllocations` (cardinality) – 2,500
+ Maximum request size – 1 MB 

Validations include:
+ Characters allowed for the tag key and value – a-zA-Z0-9\+ -=.\_:\\/@
+ Maximum tags across `UsageAllocation` list – 5
+ Two `UsageAllocations` can't have the same tags (that is, the same combination of tag keys and values). If that's the case, they must use the same `UsageAllocation`.
+ The sum of the allocated quantities of the `UsageAllocations` must equal the `BatchMeterUsage` usage record's quantity (`Quantity` or `QuantityAsDecimal`), which is the aggregate usage.
+ Each `UsageAllocation` must specify exactly one of `AllocatedUsageQuantity` or `AllocatedUsageQuantityAsDecimal`.
+ Allocations must use the same type of quantity as the `BatchMeterUsage` usage record: `AllocatedUsageQuantity` with `Quantity`, or `AllocatedUsageQuantityAsDecimal` with `QuantityAsDecimal`.
+ The maximum payload size can't be more than 1 MB. This includes input attribute keys (for example, `UsageRecords`, `AllocatedUsageQuantity`, tags).
**Note**  
To make sure that you aren't breaching the payload limit, create a sample request object with a maximum size based on the business requirement, convert the object into a JSON string, and obtain the size in bytes. Make sure that a single API call won't breach the 1 MB limit. For example. if a request with 1 `UsageRecord` has a maximum size of 200 KB, don't send more than 5 `UsageRecords` as part of the request (200KB \* 5 = 1MB).

### Buyer experience
<a name="saas-vendor-metered-tag-buyer"></a>

The following table shows an example of the buyer experience after a buyer activates the `AccountId` and `BusinessUnit` vendor tags. 

In this example, the buyer can see allocated usage in their **Cost Usage Report**. The vendor-metered tags use the prefix `aws:marketplace:isv:` followed by the tag key name. For example, a tag with the key `BusinessUnit` appears as `aws:marketplace:isv:BusinessUnit`. Buyers can activate these tags in the Billing and Cost Management, under **Cost Allocation Tags**, **AWS-generated cost allocation tags**.

The first and last rows of the **Cost Usage Report** are relevant to what the seller sends to the Metering Service (as shown in the [Seller experience](#saas-vendor-metered-tag-seller) example).


**Cost Usage Report (Simplified)**  

| ProductCode  | Buyer | UsageDimension | UsageQuantity | `aws:marketplace:isv:AccountId ` | `aws:marketplace:isv:BusinessUnit` | 
| --- | --- | --- | --- | --- | --- | 
| xyz | 111122223333 | Network: per (GB) inspected  | 70 | 2222 | Operations | 
| xyz | 111122223333 | Network: per (GB) inspected  | 30 | 3333 | Finance | 
| xyz | 111122223333 | Network: per (GB) inspected  | 20 | 4444 | IT | 
| xyz | 111122223333 | Network: per (GB) inspected  | 20 | 5555 | Marketing | 
| xyz | 111122223333 | Network: per (GB) inspected  | 30 | 1111 | Marketing | 

The following screenshot shows an example of the AWS Cost Explorer Service view after a buyer activates vendor-metered tags and groups costs by the `user` tag.

![Screenshot of Cost Explorer showing vendor-metered tag data grouped by user. The seller uses a $0.00 dimension to report credit consumption alongside a paid overage dimension. Cost allocation tags on both dimensions allow the buyer to see which users consumed credits and which users incurred overage charges.](https://docs.aws.amazon.com/marketplace/latest/userguide/images/vendor-metered-tag-cost-explorer.png)

In this example, the seller defines a $0.00 dimension to report credit consumption and a $0.01 dimension for overage charges. Each unit represents $0.01. Cost allocation tags allow the buyer to interactively slice costs by any tag in [AWS Cost Explorer Service](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/), showing that `john` totals 8,500 units ($85.00) and `jane` totals 3,500 units ($35.00) across both dimensions.


**To activate vendor-metered tags in the buyer account**

1. Sign in to the AWS Management Console and open the [AWS Billing console](https://console.aws.amazon.com/billing/). Then choose **Cost allocation tags** from the left navigation pane.

1. Choose the **AWS-generated cost allocation tags** tab.

1. Search for `aws:marketplace:isv:` to find tags for all products that support vendor-metered tagging.

1. Select the check boxes for the tags you want to activate, and then choose **Activate**.

1. (Optional) To backfill tags for metering records that were reported before activation, choose **Backfill tags**. Select the month when the metering records were reported, and then choose **Confirm**.

**Note**  
After activation, vendor-metered tags take up to 24 hours to appear in the Billing and Cost Management console and AWS Cost Explorer Service. If you choose to backfill tags, the backfill process also takes approximately 24 hours to complete.

For a code example, see [`BatchMeterUsage` with usage allocation tagging code example (Optional)](saas-code-examples.md#saas-batchmeterusage-tagging).