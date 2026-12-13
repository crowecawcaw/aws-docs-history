

# What is Well-Architected optimization (integrated with AWS Ops Agent)?

Well-Architected optimization (WA optimization) is an AI-powered cloud optimization service that continuously analyzes your AWS environment and delivers personalized, prioritized recommendations across cost, security, performance, and resilience. The service generates recommendations at three levels (resource, application, and architecture) with ready-to-deploy automation scripts so you can act immediately.

**Important**  
Application-level recommendations are a new recommendation format currently in beta. AWS is actively seeking customer feedback to improve their quality and relevance. As with any AI-generated content, please thoroughly review each recommendation before taking any action based on it.

To set up WA optimization and generate your first recommendations, see [Getting started with Well-Architected optimization](optimization-getting-started.md).

WA optimization is intended for both business leadership and technical teams. By tying recommendations to your stated business goals, it helps leadership and engineering teams align on technical remediation priorities derived from business objectives.

## Key capabilities
<a name="optimization-intro-capabilities"></a>
+ **Automated analysis:** Unlike point-in-time architecture reviews, WA optimization analyzes your environment on an ongoing schedule. Scheduled recommendations are refreshed automatically 2 weeks after the last successful generation, regardless of whether the last generation was scheduled or triggered manually.
+ **Ready-to-deploy remediation:** Recommendations include prescriptive guidance and ready-to-implement fixes like updated IaC code, not only findings.
+ **Goal-aligned prioritization:** Recommendations are ranked against the business goals you define. For more information, see [Goals and optimization pillars](optimization-concepts.md#optimization-concept-goals).
+ **Cross-pillar impacts:** Every recommendation shows how acting on the recommendation provides positive impact on the other pillars, alongside an impact category.
+  **Trade-off analysis:** Each recommendation describes trade-offs that occur from implementing the recommendation, including pillar, risk level, and mitigation strategy. 
+ **Scale:** A single optimization profile can analyze up to 1000 AWS accounts and scan resources in all AWS Regions. For limits, see [Well-Architected optimization quotas and limits](optimization-quotas.md).
+ **Builds on existing AWS optimization services:** WA optimization ingests findings from services such as AWS Trusted Advisor and adds personalization, goal-aligned prioritization, and automation-ready remediation. This reduces manual triage of optimization findings. For more information, see [Related services](optimization-related-services.md).

## How it works
<a name="optimization-intro-how-it-works"></a>

1. Create an optimization profile that defines your accounts, Regions, optimization pillars, and business goals.

1. WA optimization scans the resources in your configured accounts.

1. WA optimization generates prioritized recommendations at the resource, application, and architecture levels.

1. You review recommendations and deploy remediations using the provided guidance.

You can manually refresh recommendations once every 7 days. You can also run architecture reviews of IaC templates on demand. For more information, see [Conducting architecture reviews](optimization-architecture-reviews.md).

WA optimization analyzes your infrastructure across cost optimization, security, resilience, and performance. For more information, see [Well-Architected optimization concepts and terminology](optimization-concepts.md).

## Accessing WA optimization
<a name="optimization-intro-accessing"></a>
+ **AWS Well-Architected console:** WA optimization is available from the AWS Well-Architected console. For a step-by-step walkthrough of setting up your first optimization profile using the console, see [Getting started with Well-Architected optimization](optimization-getting-started.md).
+ **APIs:** Programmatic access is available through the `wellarchitected` service namespace. For a CLI-based setup walkthrough, see [API quickstart](optimization-api-quickstart.md). For available operations, see [API actions](wa-api-actions.md). For complete API documentation, see [AWS Well-Architected API Reference](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/Welcome.html).
+ **AWS MCP Server:** An AI agent configured with the AWS MCP Server can run the WA optimization `wellarchitected` API operations through your IAM credentials, as an alternative to running AWS CLI commands directly. For more detail, see [(Optional) API quickstart using the AWS MCP Server](optimization-api-quickstart.md#optimization-api-mcp). To set up and connect the server, see [AWS MCP Server](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/mcp-server.html).

## Availability
<a name="optimization-intro-availability"></a>

**Support plan eligibility:** WA optimization is available to customers with an AWS Support plan at the Business\+ tier or higher: Business\+, Enterprise On-Ramp, Enterprise Support, or Unified Operations. Customers on Developer or Business tier plans do not have access to WA optimization. For tier-specific entitlements, see [Well-Architected optimization quotas and limits](optimization-quotas.md).

**Note**  
 All eligible support plans receive an initial WA optimization basic profile, which is an automatically generated profile based on your existing AWS account with no configuration steps required. This profile is created when you choose **Get started with Well-Architected optimization** from the dashboard in AWS Well-Architected Tool, AWS Support Console, or AWS Trusted Advisor. For more detail, see [Basic profiles](optimization-basic-profile.md). 

**Region availability:** You can host WA optimization profiles in 16 AWS Regions (for a full list, see [Supported Regions](optimization-quotas.md#optimization-supported-regions)). Profiles scan resources across all AWS Regions. 

**Note**  
 WA optimization uses Amazon Bedrock cross-Region inference to process its AI-powered analysis. Data remains stored only in the AWS Region of your optimization profile.   
 However, inference requests for your profile may be processed in a different Region, including one outside the local geography of your optimization profile Region. All data is encrypted in transit across the Amazon secure network.   
 Customers with data residency or compliance requirements should assess whether global cross-Region inference fits their compliance framework because processing may happen in any commercial AWS Region. 