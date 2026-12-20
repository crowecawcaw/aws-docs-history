

# What is telemetry discovery and enablement?

CloudWatch telemetry configuration gives you two core capabilities:
+ **Discovery and auditing** – Discover AWS resources across your account or organization and audit which resources have telemetry enabled. The experience shows the configuration status at the resource-type level and at more granular telemetry-detail levels.
+ **Enablement rules** – Create rules that automatically configure telemetry collection for AWS resources that match your criteria. Rules help you standardize telemetry collection across your organization or accounts and make sure consistent monitoring coverage.

Telemetry configuration supports the following resource types for **discovery and auditing** (using the `ListResourceTelemetry` and `ListResourceTelemetryForOrganization` APIs):
+ Amazon Amazon EC2 Instance (`AWS::EC2::Instance`) – Detailed Metrics
+ Amazon Amazon VPC (`AWS::EC2::VPC`) – Flow Logs, Route 53 Resolver Query Logs
+ AWS Lambda Function (`AWS::Lambda::Function`) – Active Tracing
+ Amazon EKS Cluster (`AWS::EKS::Cluster`) – Control Plane Logs
+ AWS WAFv2 Web ACL (`AWS::WAFv2::WebACL`) – WAF Logs
+ Elastic Load Balancing Network Load Balancer (`AWS::ElasticLoadBalancingV2::LoadBalancer`) – NLB Access Logs

**Note**  
The `AWS::ElasticLoadBalancingV2::LoadBalancer` resource type for discovery only includes Network Load Balancers (NLBs). Application Load Balancers (ALBs) are not currently supported for discovery.

In addition to the resource types above, telemetry **enablement rules** support the following additional data sources at both the account level (using the `CreateTelemetryRule` API) and the organization level (using the `CreateTelemetryRuleForOrganization` API):
+ AWS CloudTrail Data Events and Management Events
+ AWS Security Hub
+ Amazon CloudFront Distribution
+ Amazon S3 Server Access Logs
+ Amazon MSK Cluster Metrics
+ OpenTelemetry Enrichment Metrics
+ Elastic Load Balancing Application Load Balancer Logs
+ AWS X-Ray Transaction Search
+ Amazon EKS Container Insights
+ AWS Network Firewall Logs
+ AWS Config Configuration Item Logs
+ CloudWatch Omni Events

The following data sources support only account-level enablement rules (using the `CreateTelemetryRule` API). You can't create organization-level or organizational unit (OU)-level rules for these data sources. To enable telemetry for them in multiple accounts, create an account-level rule in each account.
+ Amazon Bedrock AgentCore Logs and Traces
+ Amazon Bedrock AgentCore Gateway
+ Amazon Bedrock AgentCore Memory
+ Amazon Bedrock AgentCore Workload Identity
+ Amazon Bedrock AgentCore Payment Manager
+ Amazon Bedrock Knowledge Base Logs and Traces

When you enable telemetry configuration, CloudWatch creates AWS Config service-linked configuration recorders that discover resources and their associated telemetry configuration metadata. For more information, see [Configuration Recorder](https://docs.aws.amazon.com/config/latest/developerguide/config-concepts.html#config-recorder) in the AWS Config Developer Guide.

**Note**  
AWS Config periodically takes inventory of, or discovers, all the resources in your account as an anti-entropy behavior, regardless of the resource types in scope for your configuration recorders. The inventory includes deleted resources and resources that AWS Config is not currently recording. This behavior helps maintain data consistency.  
This means that although the service-linked configuration recorder for the CloudWatch telemetry configuration feature is configured to record specific resource types, you might see describe calls from `ConfigResourceCompositionSession` and `AWSConfig-Describe` in AWS CloudTrail. For more information, see [Non-recorded Resources](https://docs.aws.amazon.com/config/latest/developerguide/select-resources.html#select-resources-non-recorded) in the AWS Config Developer Guide.

Amazon CloudWatch uses AWS Config Internal service linked recorder. You are not charged for CIs that CloudWatch uses as part of the Internal Service Linked Recorders.

You can manage telemetry configuration across multiple AWS Regions from a single Region. When you enable multi-Region support, the current Region becomes your home Region and telemetry configuration is replicated to the Regions you select. For more information, see [Setting up telemetry configuration](telemetry-config-turn-on.md).