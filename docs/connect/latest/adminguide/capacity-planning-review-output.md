

# Review Hiring plan output in Connect Customer

To review a Hiring plan, choose the name of the plan on the **Capacity Plans** tab. The top of the page shows the inputs you used to generate the plan. If the forecast group has demand groups, it also shows the scenario for each set of demand groups. Below the inputs, the results are in a filter and three sections.

## Filter displayed data
<a name="capacity-planning-hiring-plan-filter"></a>

Use the **Filter displayed data** section to choose how the results are shown. The filter applies to all three sections.

The following image shows the Filter displayed data section of a Hiring plan, with the Aggregation and Grouping or demand group filters.

![Filters of the Hiring plan output.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-hiring-filter.png)

+ **Aggregation**: Choose **Daily**, **Weekly**, or **Monthly** to set the length of each period.
+ **Grouping or demand group**: If the forecast group has demand groups, choose one demand group, one of your groupings, or all demand groups. Choose the settings icon next to it to manage your groupings. For more information about viewing output by demand group, see [View capacity plan output by demand group in Connect Customer](capacity-planning-demand-group-output.md).

Each section opens and closes when you choose its title.

## FTE requirements graph
<a name="capacity-planning-hiring-plan-fte-graph"></a>

The **FTE requirements** graph shows, for each period, the number of full-time equivalent (FTE) agents that you need and that you have. The values are an average over the working days of the period. The x-axis shows the period, and the y-axis shows FTEs.

The following image shows the FTE requirements graph, with a line for each series that you choose in the Filter data control.

![Required and available FTEs by period.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-hiring-fte-graph.png)


The graph plots the following series. To show or hide a series, use the **Filter data** control.
+ Required FTEs (without Shrinkage)
+ Required FTEs (with Shrinkage)
+ Available FTEs
+ Gap between available FTEs and required FTEs

Point to the graph to see the values of a period.

## Staffing rates graph
<a name="capacity-planning-hiring-plan-staffing-rates"></a>

The **Staffing rates** graph shows the forecasted occupancy, and the overtime (OT) or voluntary time off (VTO) that closes the gap between available and required FTEs in each period. The y-axis shows percentages. Use the **Filter data** control to show or hide the series **Forecasted Occupancy %**, **Required OT %**, and **Required VTO %**.

The following image shows the Staffing rates graph, with a line each for forecasted occupancy, required overtime, and required voluntary time off.

![Forecasted occupancy, overtime, and voluntary time off percentages by period.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-hiring-staffing-rates.png)


**Note**  
These rates can't be added together across demand groups. When you view several demand groups, the section shows a message instead of a graph. To see the graph, choose one demand group.

## Hiring plan data
<a name="capacity-planning-hiring-plan-data-table"></a>

The **Hiring plan data** table lists every metric for each period. If the table has more than one page, use the page controls above it. To change the page size or to show and hide columns, choose the settings icon.

The following table shows two example rows of the **Hiring plan data** table, for the first metrics.


| Period | Forecasted Contact Volume | Forecasted Average Handling Time (AHT), seconds | Required FTEs (without Shrinkage) | Required FTEs (with Shrinkage) | 
| --- | --- | --- | --- | --- | 
| Jan 3 - Jan 9, 2027 | 4234 | 360 | 20 | 24 | 
| Jan 10 - Jan 16, 2027 | 4234 | 360 | 21 | 25 | 

The table has a **Period** column and one column for each of the following metrics:
+ **Forecasting Inputs**
  + **Forecasted Contact Volume**: The total forecasted contact volume across the channels in your selected scenario's optimization targets.
  + **Forecasted Average Handling Time (AHT), seconds**: The forecasted average handling time across the channels in your selected scenario's optimization targets.
  + The forecasted contact volume and AHT in the plan output table reflects only the values from the selected forecast group. After there are newly published forecasts, consider re-running the capacity plan to reflect the latest published contact volume and AHT.
+ **Outputs**
  + **Required FTEs (without Shrinkage)**: How many full-time equivalent agents need to be hired to meet the defined business goals (such as service level target), without considering shrinkage. 
  + **Forecasted Occupancy %**: How much occupancy is for the agents.
+ **Outputs with additional input**
  + **Required FTEs (with Shrinkage)**: How many full-time equivalent agents needed to be hired to meet the defined business goals (such as service level target), with considering shrinkage.
  + **Available FTEs**: How many agents are available for working that day. It can be uploaded in the **Import data** section.
+ **Metrics calculated from available FTE input**
  + **Gap between available FTEs and required FTEs**: The difference between available FTEs and required FTEs. 
  + **Gap %**: The percentage of the gap.
  + **Required OT %**: if there is a supply deficit (required FTEs higher than available FTEs), required OT% indicates how much overtime would be needed to cover the deficit. 
  + **Required VTO %**: If there is a supply surplus (the number of required FTEs is lower than the available FTEs), required VTO % indicates how much voluntary time off could be used to lower the amount of agent idle time and thus lower costs.

The forecasted contact volume and average handling time in the table are the values from the forecast group that the plan used. After new forecasts are published, re-run the plan to use the latest values. For more information about re-running a plan, see [Re-run a capacity plan](rerun-capacity-plan.md).

When you view several demand groups together, the table is blank for the metrics that can't be added together: forecasted average handling time, gap percentage, required overtime, required VTO, and forecasted occupancy.