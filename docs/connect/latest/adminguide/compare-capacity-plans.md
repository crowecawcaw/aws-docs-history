

# Compare two capacity plans in Connect Customer

Use a comparison to see how two capacity plans differ. For example, you can generate a second plan with a different scenario and compare it with your current plan. One plan is the baseline (**Plan A**). The page shows the other plan (**Plan B**) next to it, and a **Difference** that is Plan B minus Plan A. The comparison covers only the dates that both plans cover.

**To compare two plans**

1. Go to the **Capacity Plans** tab.

1. Select exactly two plans. Then, in the **Actions** menu, choose **Compare plans**.

1. To use the other plan as the baseline, choose **Swap baseline**.

   The following image shows the Compare capacity plans page. It has the Plan A and Plan B pickers, the filters, and sections with graphs and a table of the differences.  
![Two Hiring plans compared by FTEs, staffing rates, and metrics.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-compare-plans.png)

## Which plans you can compare
<a name="compare-capacity-plans-requirements"></a>

The **Compare plans** option is available only when the two plans you selected match in the following ways. If it isn't available, the page tells you the reason.
+ Both plans have the same plan type, Hiring plan or Scheduling plan.
+ Both plans use the same forecast group.
+ Both plans have finished generating and have data.
+ The plans cover at least one date in common.
+ Scheduling plans use the same interval length. Hiring plans were generated in the same time zone.
+ Both plans use demand groups, or neither plan does. If both have demand groups, they share at least one demand group.

## Compare Hiring plans
<a name="compare-capacity-plans-hiring"></a>

For Hiring plans, use **Aggregation** to choose **Daily**, **Weekly**, or **Monthly** periods. The page has the following sections. Each one opens and closes when you choose its title.
+ **Scenario Inputs**: The scenario inputs that each plan was generated with, side by side.
+ **FTE requirements**: A graph of the required and available FTEs of both plans, and the gap between them.
+ **Staffing rates**: A graph of the forecasted occupancy, and the overtime and voluntary time off (VTO) that close each gap.
+ **Hiring plan data**: A table with one row for each plan and a **Difference** row. Use the **Metric** dropdown to choose the metric.

To compare other plans, change **Plan A** or **Plan B** at the top of the page.
+ If the plans cover different days in a week or month, the page shows no difference for that period, and it tells you which periods are affected.
+ If the plans start on different days of the week, their weeks don't line up. Each plan then shows its own weeks, and the page shows no difference.

## Compare Scheduling plans
<a name="compare-capacity-plans-scheduling"></a>

For Scheduling plans, use **Date range** to choose the days to compare. The maximum range is 7 days. The page has the following sections. Each one opens and closes when you choose its title.
+ **Scenario Inputs**: The scenario inputs that each plan was generated with, side by side.
+ **Headcount requirements**: A graph that overlays the headcount of both plans. Plan A is a solid line, and Plan B is a dashed line. Use **Filter data** to choose the series.
+ **Optimization target performance**: A graph of how both plans perform against the targets of a channel.
+ **Interval data**: A table with one column for each interval, a row for each plan, and a row for the difference.

If a channel is set up differently in the two plans, the page names the channel and doesn't compare its metrics.

The following image shows the Compare capacity plans page for two Scheduling plans, with the date range filter and the headcount graph.

![Two Scheduling plans compared by headcount, target performance, and interval data.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-compare-plans-scheduling.png)


## Compare plans that use demand groups
<a name="compare-capacity-plans-demand-groups"></a>

When both plans were generated with demand groups, you can choose which demand groups the comparison shows. Use the **Grouping or demand group** filter to pick one demand group, one of your groupings, or all demand groups. For more information about groupings, see [Combine demand groups into a grouping](capacity-planning-demand-group-output.md#capacity-planning-groupings).
+ The comparison includes only the demand groups that both plans have. If a demand group is in only one plan, the page names it and doesn't compare it.
+ If you rename a demand group after you generate a plan, the page shows the name that you used when you generated the plan.
+ When you view several demand groups, or all of them, their results are added together. Some numbers can't be added together. For Hiring plans, **Scenario Inputs** and **Staffing rates** are not shown, and **Hiring plan data** is blank for forecasted average handling time, gap percentage, required overtime, required VTO, and forecasted occupancy. For Scheduling plans, these metrics show **Not available for more than one demand group**. To see them, choose one demand group.
+ With one demand group chosen, the page shows the scenario inputs that each plan used for that demand group, because each demand group can use its own scenario.