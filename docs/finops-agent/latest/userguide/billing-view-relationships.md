

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Understanding billing relationships over time

Use AWS Ops Agent for FinOps to understand which billing relationships apply to a Primary Billing View during a period. A billing view segment represents an interval in which its cost domain and account relationships remain unchanged. Membership or billing transfer changes can divide a month into multiple segments.

## Before you begin
<a name="billing-view-relationships-access"></a>

The agent needs permission to list billing view segments. Provide a Primary Billing View ARN and a date range, or ask about the Primary Billing View available to the account. This workflow supports Primary Billing Views rather than custom billing views.

When using explicit dates, the start date is inclusive and the end date is exclusive. Specify the following day as the end if you want to include a particular final day.

## Ask the agent
<a name="billing-view-relationships-prompts"></a>
+ "Show the segments of my Primary Billing View for last month. Explain the cost domain and account relationships in each interval."
+ "For Primary Billing View {{<billing-view-arn>}}, identify when billing group or billing transfer relationships changed during {{<date range>}}."
+ "Explain whether the costs in each segment are billable charges or pro forma costs, and identify any gaps in the history available to me."

## Review the results
<a name="billing-view-relationships-results"></a>

The response gives each segment's start and end, cost domain, and available account relationships, such as the management account, billing group primary account, or billing transfer account. Optional relationships can be absent when they do not apply.

A billable domain describes charges owed to AWS. A pro forma domain describes costs shaped by Billing Conductor for the applicable billing group; those costs are not the final charges owed to AWS.

Access restrictions can hide account history and leave gaps between returned segments. Review those gaps before treating the result as a complete account history. The agent reads the relationships without changing account membership, billing transfers, or billing views.