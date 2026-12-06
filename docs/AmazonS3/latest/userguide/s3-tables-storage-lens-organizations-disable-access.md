

# Disabling trusted access for Amazon S3 Storage Lens for Tables

Removing an account as a delegated administrator or disabling trusted access limits the account owner's Amazon S3 Storage Lens for Tables dashboard metrics to work only on an account level. Each account holder can then see only the benefits of Amazon S3 Storage Lens for Tables through the limited scope of their account, and not their entire organization.

When you disable trusted access in Amazon S3 Storage Lens for Tables, any dashboards requiring trusted access are no longer updated. Any organizational dashboards that are created are also no longer updated. Instead, you're only able to query [historic data for the Amazon S3 Storage Lens for Tables dashboard](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage_lens_basics_metrics_recommendations.html#storage_lens_basics_data_queries), while the data is still available.

**Note**  
Disabling trusted access for Amazon S3 Storage Lens for Tables also automatically stops all organization-level dashboards from collecting and aggregating storage metrics. This is because Amazon S3 Storage Lens for Tables no longer has trusted access to the organization accounts.
Your management and delegated administrator accounts can still view existing metrics for any disabled dashboards until the metrics age out: 14 days for free tier metrics and 15 months for advanced tier metrics. 