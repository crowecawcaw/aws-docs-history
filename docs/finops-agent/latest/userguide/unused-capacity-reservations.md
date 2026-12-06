

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Analyzing unused On-Demand Capacity Reservations

Ask AWS Ops Agent for FinOps to analyze unused EC2 On-Demand Capacity Reservation hours. The agent can group billed unused capacity by instance type and Region, show daily trends, and use hourly or resource-level data when available. This workflow analyzes capacity reservations; it does not assess Reserved Instance or Savings Plans utilization.

## Before you begin
<a name="unused-capacity-reservations-access"></a>

The agent needs access to AWS Cost Explorer cost and usage data. Specify an analysis period or use the default of the last seven days.

Hourly analysis requires hourly Cost Explorer data. Mapping usage to individual reservation IDs requires resource-level data. These data options have limited historical windows, so a longer analysis might contain daily aggregates without hourly or reservation-level details.

## Ask the agent
<a name="unused-capacity-reservations-prompts"></a>
+ "Analyze unused On-Demand Capacity Reservation hours over the last seven days by instance type and Region."
+ "Use available hourly data to distinguish persistent unused capacity from a buffer that varies with demand."
+ "Map unused reservation usage to reservation IDs and owning accounts where resource-level data is available. Identify any coverage gaps."

## Review the results
<a name="unused-capacity-reservations-results"></a>

The results include unused instance-hours and daily trends. An average unused instance count derived from those hours is an estimate, rather than a reservation inventory or a count of continuously unused instances. Hourly observations provide additional evidence about persistent and variable capacity.

No billed unused hours can mean that capacity was used; it does not prove that no reservations exist. Missing resource-level data prevents reservation identification. Potential dollar savings also depend on applicable rates and commitment coverage.

Before changing a reservation, review planned demand, seasonal usage, availability requirements, and disaster recovery needs with its owner. Unused capacity can serve those purposes. The agent does not cancel or resize reservations, and replacement capacity might be unavailable after a reservation is released.