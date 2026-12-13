

# Understanding field timing with Prioritize timeliness

When you choose Prioritize timeliness, 95% of a typical customer's costs arrive in your Cost and Usage Report 2.0, legacy Cost and Usage Report and FOCUS exports within 14 hours of usage. In Cost Explorer, AWS Cost Anomaly Detection and AWS Budgets, 95% of a typical customer's costs appear within 24 hours of usage. Some AWS services report usage more slowly than others, so the share for your organization depends on which services you use. With Prioritize timeliness, three data elements follow on their own schedule, as described below.

## Tax
<a name="cdd-field-timing-tax"></a>

Tax in your data exports is an estimate during the month. Each delivery updates your estimated tax for the month to date, and it becomes final only in your month-end Cost and Usage Report. This is the same under both options. Under Prioritize timeliness, your tax is estimated on a rolling basis, so your cost and usage can include more recent usage than your tax estimate does. Your finalized month-end report remains the authoritative source of your AWS billed charges, including tax.

**Note**  
If your ingestion validates tax against your cost and usage throughout the month, choose Prioritize consistency, which delivers tax together with your cost and usage in every update.

## Split cost allocation for Amazon ECS and Amazon EKS container costs
<a name="cdd-field-timing-split"></a>

Under Prioritize timeliness, your cost and usage data with split cost allocation data is delivered, in most cases, within 18 hours of when the usage happened. This applies only if you have split cost allocation enabled and included in your Cost and Usage Report, through Cost and Usage Report 2.0 in AWS Data Exports or the legacy Cost and Usage Report.

## Blended rate, cost allocation tags, account names, and cost categories
<a name="cdd-field-timing-other"></a>

Under Prioritize timeliness, these fields update in your data exports, Cost Explorer, AWS Cost Anomaly Detection and AWS Budgets, in most cases, within 24 hours. For example, a change to a tag value or an account name appears within 24 hours.

**Note**  
If your daily reporting needs these fields to match your cost and usage in every update, choose Prioritize consistency.