

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Analyzing Graviton migration opportunities

 Ask the agent to find out how much of your fleet is already running on **AWS Graviton** (ARM64) and where the biggest remaining opportunities are. Graviton processors typically deliver 20–40% better price-performance than comparable x86 instances. The agent finds the resources still running on x86, sizes the savings per resource, and ranks them so you know where to focus first. 

 This analysis covers: 
+ **Amazon EC2** — x86 instances with a Graviton-equivalent instance family.
+ **Amazon RDS** — x86 database instances eligible for a Graviton-based instance class.
+ **AWS Lambda** — functions still configured for the x86\_64 architecture.
+ **Amazon ElastiCache** — cache nodes on x86-based node types.
+ **Amazon EKS** — node groups running on x86-based instance types.

## How the analysis works
<a name="gm-how-it-works"></a>

 Recommendations are based on [AWS Cost Optimization Hub](https://docs.aws.amazon.com/cost-management/latest/userguide/cost-optimization-hub.html), [AWS Compute Optimizer](https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html), and [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) data. The agent combines existing Graviton recommendations with an analysis of your cost and usage data to identify x86 resources that have a Graviton equivalent. AWS Cost Optimization Hub and AWS Compute Optimizer must be enabled for their recommendations to be included. 

 For each candidate, the agent reports the current monthly cost, the estimated post-migration cost, the dollar savings, and an estimated migration complexity — low for Lambda and ElastiCache, medium for EC2 and RDS, higher for EKS — along with any compatibility flags (for example, Windows workloads or .NET Framework are not Graviton-compatible). This is a read-only cost analysis: the agent does not change instance types, rebuild AMIs, or migrate workloads on your behalf. 

## Sample prompts
<a name="gm-sample-prompts"></a>
+ “How can I optimize my compute cost?”
+ “What are the migration candidates across EC2, RDS, Lambda, ElastiCache, and EKS?”
+ “What is our Graviton adoption?”
+ “Show me which RDS instances are still running on Intel and could move to Graviton.”
+ “What percentage of my Lambda functions are already running on ARM64?”