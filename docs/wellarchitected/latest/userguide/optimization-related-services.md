

# Related services

Well-Architected optimization integrates with the following AWS services:


| Service | Relationship | 
| --- | --- | 
| AWS Trusted Advisor | WA optimization ingests Trusted Advisor findings as baseline signals. WA optimization adds personalization, cross-pillar analysis, and automation-ready remediation on top of these findings. | 
| AWS Compute Optimizer | WA optimization uses AWS Compute Optimizer rightsizing signals for Amazon EC2, Lambda, and Amazon RDS. WA optimization contextualizes these within your business goals and application topology. | 
| AWS Security Hub CSPM | WA optimization ingests Security Hub CSPM findings. WA optimization adds goal-aligned prioritization and cross-pillar trade-off analysis. | 
| AWS Resilience Hub | WA optimization uses resilience assessment data. WA optimization incorporates your RTO/RPO targets and provides cross-pillar impact analysis. | 
| AWS Cost Optimization Hub | WA optimization uses cost optimization signals. WA optimization ranks cost recommendations against your stated business goals. | 
| AWS Cost Explorer | WA optimization uses Cost Explorer data for accurate, resource-level cost attribution in cost optimization recommendations. Without Cost Explorer enabled, WA optimization estimates costs from public AWS pricing. For more information about enabling Cost Explorer, see [Getting started with Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-getting-started.html). | 
| AWS Well-Architected Tool | WA optimization launches within the AWS Well-Architected console. AWS WA Tool provides manual review workflows. WA optimization provides automated, AI-powered analysis. Both can be used simultaneously. | 
| AWS Systems Manager | WA optimization delivers remediation through SSM Runbooks for automated execution of recommendations. | 