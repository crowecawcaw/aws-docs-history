

# Capacity planning in Connect Customer

A capacity plan helps you determine how many agents your contact center needs. It uses your forecasts and the assumptions that you choose, such as how busy agents can be, to set staffing targets for a period of time. You can use the results to decide how many people to hire, and how many people to schedule.

When you create a capacity plan, you choose one of two plan types:
+ A *Hiring plan* estimates your long-term FTE (full-time equivalent) needs up to 64 weeks in the future, by day, week, or month. You can share these estimates with Human Resources, Finance, and Training. They help when your business launches a new product or enters a new Region and needs to hire staff.
+ A *Scheduling plan* estimates how many agents you need in each 15-minute or 30-minute interval of the dates that you choose within your short-term forecast. The plan page shows up to 7 days at a time. Use it to find staffing gaps and to match staffing to your demand patterns. The interval size matches your short-term forecast settings.

If your forecast group has demand groups, Connect Customer plans each demand group with its own scenario, and shows the results for one demand group, for a grouping that you create, or for all demand groups together. For more information about demand groups in capacity planning, see [Demand groups in capacity planning](capacity-planning-demand-groups.md).

Hiring plans use both long-term and short-term forecasts as inputs, along with the scenarios that you create. We recommend an overlap of at least 4 weeks between the two forecasts. At a minimum, the two forecasts must overlap by at least 1 day. Scheduling plans need only a published short-term forecast, and your plan dates must fall within its date range. For more information about forecast requirements, see [Forecast requirements by plan type](capacity-planning-plan-types.md#capacity-planning-plan-types-forecast-requirements) and [Date range requirements](capacity-planning-plan-types.md#capacity-planning-plan-types-date-range).

The following diagram shows how published forecasts feed the inputs of a capacity plan, which produce Hiring plan and Scheduling plan results that you review, compare, re-run, download, and publish. Arrows lead from each column to the next.

![Four columns of boxes: published forecasts, plan inputs, plan results for Hiring and Scheduling plans, and review, compare, re-run, download, and publish actions, joined by arrows.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-diagram.png)


The diagram has four columns:

1. **Forecasting**: Your published long-term and short-term forecasts are the starting point.

1. **Capacity planning: inputs**: You create scenarios, optionally import data, and generate a plan.

1. **Capacity planning: results**: The plan produces Hiring plan results, Scheduling plan results, and a view for each demand group.

1. **What you do next**: You review and compare the results, re-run the plan, download it, and publish it.

## Getting started
<a name="getting-started-capacity-planning"></a>

To create and share a capacity plan, complete the following steps. Some steps differ depending on whether you create a Hiring plan or a Scheduling plan.

1. [Create capacity planning scenarios](capacity-planning-create-scenarios.md): Set the assumptions of the plan, such as maximum occupancy and the service level target of each channel. If your forecast group has demand groups, you can create a different scenario for each set of demand groups.

1. (Optional) Import your estimated future staffing, as described in [Staffing and backlog data](capacity-planning-import-data.md). This step can improve the accuracy of your plan. For Hiring plans, see [Import and download available FTEs and shrinkage for Hiring plans](upload-estimated-future-shrinkage.md). For Scheduling plans, see [Import and download headcount and shrinkage for Scheduling plans](upload-scheduling-headcount-shrinkage.md).

1. (Optional) [Manage starting backlog projections](capacity-planning-backlog-projections.md): If you use an average time to complete target for the Task or Email channels, Connect Customer automatically generates starting backlog projections for capacity planning to use. You can review or override these projections.

1. [Create capacity plans using forecasts and scenarios](capacity-planning-use-forecast.md): Choose the plan type, the forecast group, the dates, and a scenario for each demand group.

1. Review the results, as described in [Review capacity plan output](capacity-planning-output.md): [Review Hiring plan output](capacity-planning-review-output.md) or [Review Scheduling plan output](capacity-planning-scheduling-plan-output.md). If your forecast group has demand groups, see [View capacity plan output by demand group](capacity-planning-demand-group-output.md).

1. Update and share the plan. See [Re-run a capacity plan](rerun-capacity-plan.md), [Compare two capacity plans](compare-capacity-plans.md), and [Download a capacity plan](download-capacity-plan.md).

1. [Publish a capacity plan](publish-capacity-plan.md): Mark the plan as final.