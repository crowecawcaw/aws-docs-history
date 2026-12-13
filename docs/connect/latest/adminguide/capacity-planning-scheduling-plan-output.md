

# Review Scheduling plan output in Connect Customer

To review a Scheduling plan, choose the name of the plan on the **Capacity Plans** tab. The top of the page shows the inputs you used to generate the plan. If the forecast group has demand groups, it also shows the scenario for each set of demand groups.

Below the inputs, the results are in a filter and three sections. The results appear in 15-minute or 30-minute intervals. The interval size matches your short-term forecast settings. A Scheduling plan covers a short period, so the page shows up to 7 days at a time.

## Filter displayed data
<a name="capacity-planning-scheduling-plan-date-range"></a>

Use the **Filter displayed data** section to choose which results the page shows. The filter applies to all three sections, which also show the selection.

The following image shows the Filter displayed data section of a Scheduling plan, with the Date range and Grouping or demand group filters.

![Filters of the Scheduling plan output.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-scheduling-filter.png)

+ **Date range**: The days to show. The maximum range is 7 days. By default, the page shows 7 days from the start date of the plan. You can choose dates only from the start date to the end date of the plan, and only an absolute date range. You can't choose a relative range, such as the last 7 days.
+ **Grouping or demand group**: If the forecast group has demand groups, choose one demand group, one of your groupings, or all demand groups. Choose the settings icon next to it to manage your groupings. For more information about viewing output by demand group, see [View capacity plan output by demand group in Connect Customer](capacity-planning-demand-group-output.md).

Each section opens and closes when you choose its title.

## Headcount requirements graph
<a name="capacity-planning-scheduling-plan-headcount-graph"></a>

The **Headcount requirements** graph shows how many agents you need and have at each interval. The x-axis shows time, in the time zone of the plan. The y-axis shows headcount.

The following image shows the Headcount requirements graph, with a dot for each interval and series.

![Required and available headcount at each interval.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-scheduling-headcount-graph.png)


The graph plots the following series. To show or hide a series, use the **Filter data** control.
+ **Required headcount**: The agents you need to meet your targets, without shrinkage.
+ **Available headcount**: The agents that you have. This comes from the headcount that you import. For more information about importing data for Scheduling plans, see [Import and download headcount and shrinkage for Scheduling plans](upload-scheduling-headcount-shrinkage.md).
+ **Net staffing**: Available headcount minus required headcount. A negative value is a shortage.
+ **Required headcount with shrinkage**: The agents you need after you add shrinkage.
+ **Net staffing with shrinkage**: Available headcount minus required headcount with shrinkage.

Point to a data point to see the values of an interval.

## Optimization target performance graph
<a name="capacity-planning-scheduling-plan-optimization-target-graph"></a>

The **Optimization target performance** graph shows how each interval performs against the target of a channel. It shows one channel at a time. To change the channel, use the **Channel** selector. You can choose Voice, Chat, Email, or Tasks.

The following image shows the Optimization target performance graph for the Voice channel, with the goal and the projected values.

![Voice service level at each interval, compared with the goal.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-scheduling-optimization-target-graph.png)


The graph plots three series for the selected channel. Use **Filter data** to show or hide them:
+ The goal, which is the target that you set in the scenario.
+ The projected value for each interval.
+ The projected value with shrinkage.

The y-axis changes with the type of target of the channel:
+ **Service level** – Percentage
+ **Average Speed of Answer (ASA)** – Average Speed of Answer
+ **Average Time to Complete (ATC)** – Average Time to Complete

**Note**  
Connect Customer needs your available headcount to calculate these projections. If you didn't import available headcount for the dates that you chose, the graph shows *Please upload available headcount data to view service level projections or choose a time range with available headcount*. Import your headcount, or choose another date range. If you view several demand groups together, the graph shows a message instead, because these metrics depend on how the contacts of each demand group are routed. Choose one demand group to see the graph.

## Scheduling plan data
<a name="capacity-planning-scheduling-plan-data-table"></a>

The **Scheduling plan data** table shows one row for each interval. If the table has more than one page, use the page controls above it.

The following table shows two example rows of the **Scheduling plan data** table, for the first columns.


**Example rows of the Scheduling plan data table**  

| Date | Time | Contact volume | Average handle time | Required headcount | Available headcount | Net staffing | Total shrinkage | 
| --- | --- | --- | --- | --- | --- | --- | --- | 
| Mon Jan 4, 2027 | 9:00 AM | 60 | 6m 00s | 14 | 13 | -1 | 0.2% | 
| Mon Jan 4, 2027 | 9:30 AM | 64 | 6m 00s | 15 | 14 | -1 | 0.2% | 

The table has the following columns:
+ Date and Time
+ Contact volume and Average handle time
+ Required headcount, Available headcount, and Net staffing
+ Total shrinkage
+ Required headcount with shrinkage and Net staffing with shrinkage
+ Forecasted occupancy

For each channel, the table also has the goal, the projected value, and the projected value with shrinkage of the target of the channel. For example, **Voice – service level goal**, **Voice – service level projected**, and **Voice – service level projected with shrinkage**. For channels with an average time to complete target, it also shows the projected backlog.

To change the number of rows on a page (20, 50, or 100), or to show and hide columns, choose **Preferences**. When you view several demand groups together, the table is blank for the metrics that can't be added together, and the page lists them.