

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Analyzing AWS Extended Support costs

 Ask the agent to identify and quantify the charges you are paying for **AWS Extended Support** — a paid service option that lets you keep running specific database or software engine versions past their end of standard support or community end-of-life date, while still receiving critical security patches and bug fixes. The agent finds the charges that are explicitly billed as Extended Support, totals them, ranks the largest cost drivers, and tells you where to focus first. 

 This analysis covers the following AWS services: 
+ **Amazon RDS and Aurora**
+ **Amazon EKS**
+ **Amazon ElastiCache**
+ **Amazon OpenSearch Service**

## How the analysis works
<a name="es-how-it-works"></a>

 The agent answers using [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html), which requires no additional enrollment. It totals the Extended Support surcharge for the period, breaks it down by service and account with monthly trend. 

 The agent frames the result as the gross historical surcharge that is potentially avoidable after a successful upgrade — not a guaranteed net saving, since upgrades can carry engineering, testing, downtime, and replacement costs that a billing analysis does not quantify. This is a read-only cost analysis: the agent does not modify resources, schedule or perform upgrades. 

## Sample prompts
<a name="es-sample-prompts"></a>
+ “Am I paying any extra fees because some of our AWS services are on old versions?”
+ “Show our AWS Extended Support charges and break them down by service.”
+ “Is our Extended Support exposure growing? Show the last six months by service.”
+ “Which linked accounts are driving our Extended Support bill, and where should we focus first?”
+ “Are our Extended Support charges higher this month than last month?”