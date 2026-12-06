

# Resilience in AWS App Monetization

The AWS global infrastructure is built around AWS Regions and Availability Zones. AWS Regions provide multiple physically separated and isolated Availability Zones, which are connected with low-latency, high-throughput, and highly redundant networking. With Availability Zones, you can design and operate applications and databases that automatically fail over between zones without interruption. Availability Zones are more highly available, fault tolerant, and scalable than traditional single or multiple data center infrastructures. 

For more information about AWS Regions and Availability Zones, see [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/).

In addition to the AWS global infrastructure, AWS App Monetization runs across multiple Availability Zones in each Region and stores your apps, plans, metrics, subscriptions, usage, and invoices redundantly across Availability Zones.

For the quotas that apply to your account, see [Quotas and Regions for AWS App Monetization](quotas-and-regions.md).

AWS App Monetization doesn't provide a backup or export API for this data. Your app, plan, and metric definitions are configuration that you can re-create with the `CreateApp`, `CreatePlan`, and `CreateMetric` operations.