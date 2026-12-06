

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Analyzing Windows and SQL Server licensing costs

 Ask the agent to check your Windows and SQL Server licensing for waste. On Amazon EC2, Windows and SQL Server can be billed either **License Included** (the license fee is folded into the instance price) or **BYOL** (Bring Your Own License, which requires a Dedicated Host). Mixing the two causes double billing. For example, if you already own SQL Server licenses through an Enterprise Agreement but also pay for License Included on Amazon EC2, you are billed for the license twice. SQL Server licensing is also priced per vCPU, so an oversized instance carries an oversized license bill on top of the compute cost. The agent finds these misconfigurations, sizes the savings, and tells you which instances to fix first. 

 This analysis covers: 
+ **Windows Server** – License Included compared to BYOL spend by platform.
+ **SQL Server** (Standard, Enterprise) – License Included compared to BYOL split, per-vCPU license sizing, and double-billing candidates.

## How the analysis works
<a name="lc-how-it-works"></a>

 The agent answers using [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html), which requires no additional enrollment. It queries cost and usage grouped by the *PLATFORM* dimension (Windows, Windows with SQL Standard, Windows with SQL Enterprise) and by usage type. This totals your license-related spend and splits it by license model—License Included compared to BYOL. It also groups by instance type and platform together, so it can flag SQL Server instances where the vCPU count—and the per-vCPU license fee that comes with it—look larger than the workload needs. 

 Each finding comes with an estimated monthly waste figure and a concrete remediation direction (for example, moving to BYOL where you already hold the license, or resizing to a smaller vCPU tier). This is a read-only cost analysis: the agent does not change licenses, resize instances, or migrate workloads on your behalf. 

## Sample prompts
<a name="lc-sample-prompts"></a>
+ "Am I double-paying for Windows or SQL Server licenses anywhere?"
+ "Which EC2 instances are running License Included SQL Server that could use BYOL instead?"
+ "Show me my Windows and SQL Server spend broken down by license model."
+ "How much am I spending on SQL Server vCPUs I'm not fully utilizing?"
+ "Are there EC2 instances where I'm paying for both a Windows license and a SQL Server license when I already own licenses?"
+ "Check for licensing misconfigurations."