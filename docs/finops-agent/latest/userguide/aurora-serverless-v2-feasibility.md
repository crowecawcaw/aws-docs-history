

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Assessing Aurora Serverless v2 feasibility

Ask AWS Ops Agent for FinOps whether a provisioned Aurora MySQL or Aurora PostgreSQL cluster is a cost candidate for Aurora Serverless v2. The agent combines cluster configuration, utilization metrics, and current regional pricing to estimate compute costs and an Aurora capacity unit (ACU) range.

## Before you begin
<a name="aurora-serverless-v2-feasibility-access"></a>

Provide a cluster identifier or endpoint, account, and Region. The agent needs access to RDS cluster and instance configuration, CloudWatch metrics, and pricing data. If you have multiple candidate clusters, identify the cluster to assess.

The default analysis uses 30 days of metrics. You can specify another period and provide business hours and a timezone to compare business-hours and off-hours demand. Gaps or a short metric history reduce the evidence available for sizing.

## Ask the agent
<a name="aurora-serverless-v2-feasibility-prompts"></a>
+ "Assess whether provisioned Aurora cluster {{<cluster-id>}} in {{<Region>}} would cost less with Aurora Serverless v2. Use the last 30 days of utilization."
+ "Show the estimated ACU range, peak demand, and compute-cost comparison for this cluster. Explain the assumptions behind the estimate."
+ "Separate business-hours and off-hours demand. Our business hours are {{<hours and days>}} in {{<timezone>}}."

## Review the results
<a name="aurora-serverless-v2-feasibility-results"></a>

The assessment includes the cluster topology, utilization distribution, estimated capacity range, and a cost-based feasibility conclusion when enough metrics and pricing are available. Review flags for missing history, bursts, capacity limits, and reader behavior before using the result.

The comparison estimates compute costs using On-Demand pricing. It excludes storage, I/O, and backup costs. ACU estimates model observed provisioned utilization; they do not reproduce serverless scaling or guarantee application performance.

The agent does not migrate the cluster or change its capacity settings. Review engine compatibility, workload behavior, and migration requirements with your database team before making a change. A cluster already using Aurora Serverless v2 has no provisioned baseline for this comparison; a mixed cluster assessment covers its provisioned members.