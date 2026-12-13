

# Demand groups in capacity planning in Connect Customer

A demand group is a set of queues and channels inside a forecast group that you forecast and plan separately. For example, a forecast group for customer support can have one demand group for billing and another for fraud. For more information about how to create demand groups, see [Multi skill forecasting](multiskill-forecasting.md).

If your forecast group has demand groups, capacity planning plans each demand group with its own scenario, and shows the results for one demand group, for a group of demand groups that you choose, or for all of them together. This applies to both Hiring plans and Scheduling plans. If your forecast group has no demand groups, you use one scenario for the whole forecast group, and nothing in this topic applies.

## What is different when you use demand groups
<a name="capacity-planning-demand-groups-tasks"></a>


| Task | What you do | Where to learn more | 
| --- | --- | --- | 
| Create a plan | Choose a scenario for each set of demand groups. Every demand group must be in one row. | [Create capacity plans using forecasts and scenarios](capacity-planning-use-forecast.md) | 
| Import your staffing | Add a DEMAND\_GROUP column to your file, with one row for each demand group. | [Import and download available FTEs and shrinkage for Hiring plans](upload-estimated-future-shrinkage.md) and [Import and download headcount and shrinkage for Scheduling plans](upload-scheduling-headcount-shrinkage.md) | 
| Check what you imported | Choose one demand group to see its data. | [View your imported staffing data](capacity-planning-visualize-data.md) | 
| Review a plan | Choose one demand group, a grouping, or all demand groups. | [View capacity plan output by demand group](capacity-planning-demand-group-output.md) | 
| Combine demand groups | Create groupings, for example a grouping for each line of business. | [Combine demand groups into a grouping](capacity-planning-demand-group-output.md#capacity-planning-groupings) | 
| Update a plan | Update the scenario of each demand group after your demand groups change, and then re-run the plan. | [Re-run a capacity plan](rerun-capacity-plan.md) | 
| Compare plans | Compare the demand groups that both plans have. | [Compare plans that use demand groups](compare-capacity-plans.md#compare-capacity-plans-demand-groups) | 
| Download a plan | The file has a Demand Group column and rows for each demand group. | [Download a capacity plan](download-capacity-plan.md) | 

## Things to know
<a name="capacity-planning-demand-groups-know"></a>
+ A forecast group can have up to 25 demand groups. For more information about quotas, see [Forecasting, capacity planning, and scheduling feature specifications](feature-limits.md#forecasting-cap-planning-scheduling-specs).
+ When you view several demand groups together, Connect Customer adds their results together. Some numbers can't be added, for example occupancy, so the page leaves them out. Choose one demand group to see them.
+ Groupings are saved in your browser only. They are not shared with other users and are not part of the plan. For more information about groupings, see [Combine demand groups into a grouping](capacity-planning-demand-group-output.md#capacity-planning-groupings).
+ If you add, remove, or rename a demand group after you generate a plan, the plan page tells you. For more information about changes to your demand groups, see [When your demand groups change](capacity-planning-demand-group-output.md#capacity-planning-demand-groups-change).
+ The headcount and shrinkage values that you import are saved for each demand group. Each upload changes only the demand groups and the days or intervals that the file lists.