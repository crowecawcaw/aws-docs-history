

# AWS Well-Architected glossary

The following defines common terms used in AWS Well-Architected Tool, Well-Architected optimization, and the AWS Well-Architected Framework.

## Well-Architected optimization terms
<a name="definitions-optimization"></a>

**Profile**  
The primary entity that defines the scope, goals, and cross-account configuration for recommendation generation. A profile specifies which AWS accounts to analyze, which AWS Regions to scan, which optimization pillars to focus on, and what business goals to prioritize. Each profile is scoped to a single AWS account and AWS Region.

**Recommendation**  
The output of the Well-Architected optimization analysis system. Each recommendation contains a title, description, impact assessment, trade-offs, guided actions, and remediation steps. A recommendation has a lifecycle with three states: active, completed, and suppressed.

**Recommendation type**  
The scope level of a recommendation. Well-Architected optimization generates three types: Resource (targets a specific AWS resource), Application (spans multiple related resources within a discovered application), and Architecture (generated from IaC template analysis).

**Pillar**  
An optimization dimension that Well-Architected optimization analyzes. The available pillars are: Cost optimization, Security, Resilience, and Performance.

**Goal**  
A natural language business objective associated with a pillar. Goals drive recommendation prioritization and ranking. Each goal consists of a goal statement and a target pillar. For best results, goals should be specific, measurable, and time-bound.

**Execution role**  
An AWS Identity and Access Management role in the profile account that Well-Architected optimization assumes to orchestrate resource discovery across your configured accounts. The execution role must trust the `wellarchitected.amazonaws.com` service principal and have permission to assume access roles in target accounts.

**Access role**  
An IAM role deployed in each target AWS account that you want Well-Architected optimization to analyze. The access role grants Well-Architected optimization read-only permissions to discover and analyze resources in that account.

**Generation**  
The process of producing recommendations. Generation can be proactive (running automatically on a recurring schedule) or on-demand (triggered by you, such as for architecture reviews).

**View**  
A saved filter configuration that controls which recommendations appear when listing. Views filter by pillar, service, goal, account, and region. Views are sharable across users in the same AWS account and do not affect which recommendations are generated.

**Context**  
Additional customer-provided data that informs recommendation generation. Context can include IaC templates, custom best practices (uploaded as CSV), and other supplemental information.

**Remediation**  
Actionable steps to implement a recommendation. Remediation can be SSM Runbook automation (for recommendations derived from AWS Trusted Advisor checks) or guided actions (AI-generated step-by-step instructions for console, AWS CLI, SDK, or IaC implementation).

## AWS Well-Architected Tool terms
<a name="definitions-tool"></a>

**Profile**  
A collection of business-context questions and answers that you attach to workloads. Profiles prioritize the review questions and improvement plan risks that are most relevant to your business. AWS WA Tool profiles are unrelated to WA optimization profiles.

**Workload**  
A set of components that deliver business value. The workload is usually the level of detail that business and technology leaders communicate about. Examples include marketing websites, ecommerce websites, the backend for a mobile app, and analytic platforms. Workloads vary in architectural complexity from a static website to microservices architectures with multiple data stores.

**Milestone**  
A marker for key changes in your architecture as it evolves throughout the product lifecycle: design, testing, go live, and production.

**Lens**  
A way for you to consistently measure your architectures against best practices and identify areas for improvement. In addition to the lenses provided by AWS, you can create and use your own lenses, or use lenses that have been shared with you.

**High risk issue (HRI)**  
An architectural or operational choice that AWS has found might result in significant negative impact to a business. HRIs might affect organizational operations, assets, and individuals.

**Medium risk issue (MRI)**  
An architectural or operational choice that AWS has found might negatively impact business, but to a lesser extent than HRIs.  
For additional information, see [High Risk Issues (HRIs) and Medium Risk Issues (MRIs)](workloads.md#wat-hri-mri).