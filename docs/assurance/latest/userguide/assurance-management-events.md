

# AWS Assurance management events in CloudTrail

Management events provide information about management operations performed on resources in your AWS account. These are also known as control plane operations. AWS Assurance logs management events to CloudTrail by default, and you can view them in CloudTrail **Event history**.

AWS Assurance records management events for the following categories of control plane operations:
+ Environments
+ Projects
+ Frameworks
+ Controls
+ Control groups
+ Control workflows
+ Roles and service-linked roles
+ Permission sets
+ Resource tagging
+ Resource discovery (for example, `DiscoverResources`)
+ Operator sessions (for example, `CreateOperatorSession`)

For example, the `CreateEnvironment` operation is recorded as a management event.

For more information, see [Logging management events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-management-events-with-cloudtrail.html) in the *AWS CloudTrail User Guide*.