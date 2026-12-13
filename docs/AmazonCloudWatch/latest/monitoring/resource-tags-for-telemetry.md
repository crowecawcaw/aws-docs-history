

# Resource tags for telemetry

Use Amazon CloudWatch to enrich your AWS infrastructure metrics and CloudWatch Logs with AWS resource tags. You can set up comprehensive monitoring with CloudWatch metrics and alarms using tags. This helps monitor cloud infrastructure at scale by adapting alarms and metrics analysis as resources change.

To begin discovering and visualizing your telemetry by tags, you must first enable the resource tags for telemetry feature for your AWS account. When you enable this feature, Resource Explorer creates an AWS index and managed view that indexes and discovers resources and tags in your account. For more information, see [Index](https://docs.aws.amazon.com/resource-explorer/latest/apireference/API_Index.html) in the Resource Explorer API reference guide and [AWS managed views](https://docs.aws.amazon.com/resource-explorer/latest/userguide/aws-managed-views.html) in the Resource Explorer user guide. CloudWatch uses this information to enrich your AWS infrastructure metrics and log events with related AWS resource tags. You can enable **resource tags for telemetry** at no additional cost.

You can also enrich telemetry from other cloud providers with the resource tags from that provider. For more information, see [Resource tags for telemetry from other cloud providers](ResourceTagsForThirdPartyTelemetry.md).

**Topics**
+ [Enable resource tags on telemetry](EnableResourceTagsOnTelemetry.md)
+ [Resource tags for telemetry from other cloud providers](ResourceTagsForThirdPartyTelemetry.md)
+ [Using resource tags for telemetry](UsingResourceTagsForTelemetry.md)
+ [Disable resource tags on telemetry](DisableResourceTagsOnTelemetry.md)
+ [Troubleshooting](ResourceTagsTelemetryTroubleshooting.md)