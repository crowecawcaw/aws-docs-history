

# Cost data delivery

Cost data delivery is a preference in AWS Billing and Cost Management that controls how quickly you receive your cost and usage data. You set it once on your payer or standalone account, and your member accounts inherit it. The preference has two options. With Prioritize timeliness, 95% of a typical customer's costs arrive in your Cost and Usage Report 2.0, legacy Cost and Usage Report and FOCUS exports within 14 hours of usage. With Prioritize consistency, every field is delivered together, in most cases within 30 hours of usage. Timing depends on when each AWS service reports usage, so it varies by account and by day and is not a service commitment.

The preference also applies to Cost Explorer, AWS Cost Anomaly Detection and AWS Budgets. With Prioritize timeliness, 95% of a typical customer's costs appear in these services within 24 hours of usage, as described in [How cost data delivery works with other cost management services](cdd-other-services.md).

Payer and standalone accounts that existed before Cost data delivery became available start on Prioritize consistency, so your data arrives the same way it does today. New payer and standalone accounts that turn on Cost Explorer for the first time after Cost data delivery became available start on Prioritize timeliness. You can change the option at any time.

**Note**  
After you choose Prioritize timeliness, it can take up to 24 hours to take effect for your account. During the initial rollout in December 2026, it can take a few days for some accounts.

Both options are free, and the charges you already pay continue to apply, such as Amazon S3 storage for your AWS Data Exports deliveries and Cost Explorer API requests.

Cost data delivery is available in all AWS commercial Regions.

**Topics**
+ [Opting in and out of Prioritize timeliness](cdd-opt-in-out.md)
+ [Understanding your default cost data delivery option](cdd-default-option.md)
+ [Understanding field timing with Prioritize timeliness](cdd-field-timing.md)
+ [How cost data delivery works with other cost management services](cdd-other-services.md)