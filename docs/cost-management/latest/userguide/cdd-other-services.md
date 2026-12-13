

# How cost data delivery works with other cost management services

The preference applies to your Cost and Usage Report 2.0, legacy Cost and Usage Report and FOCUS exports, and to Cost Explorer, AWS Cost Anomaly Detection and AWS Budgets, as described below. Your file format, columns and Amazon S3 delivery location do not change for either the legacy Cost and Usage Report or Cost and Usage Report 2.0, you don't need to change how you ingest your exports, and the finalized month-end Cost and Usage Report continues to be the authoritative source of your AWS billed charges. Your delivery cadence also stays the same under either option. AWS updates your legacy Cost and Usage Report at least once a day until your charges are finalized, Data Exports refreshes your Cost and Usage Report 2.0 export each time the source data is updated, at least once a day, and each update includes all of your billing data for the month to date.

## AWS Data Exports and legacy AWS Cost and Usage Reports
<a name="cdd-other-services-exports"></a>

When you opt in to Prioritize timeliness, your exports keep the same delivery cadence, at least once a day, and each update still includes all of your billing data for the month to date. What changes is that 95% of a typical customer's costs arrive within 14 hours of usage. Your tax is estimated on a rolling basis during the month and becomes final in your month-end Cost and Usage Report. If you have split cost allocation enabled, your split cost allocation data arrives, in most cases, within 18 hours of usage. Blended rate, cost allocation tags, account names, and cost categories update, in most cases, within 24 hours. When you opt out, your exports again deliver every field together in each update, starting with your next update.

## Cost Explorer, AWS Cost Anomaly Detection and AWS Budgets
<a name="cdd-other-services-ce"></a>

Under Prioritize timeliness, 95% of a typical customer's costs appear in Cost Explorer, Cost Anomaly Detection and AWS Budgets within 24 hours of usage. Tax and other amounts that follow on their own schedule can appear in these services at a different time than the related usage. Blended rate, cost allocation tags, account names, and cost categories can update after the related cost appears. In most cases they update in these services within a day of the change. Under Prioritize consistency, these services are unchanged, and they refresh, evaluate and alert as they do today.