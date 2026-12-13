

# Download a capacity plan in Connect Customer

You can download the results of a capacity plan to share them or to analyze them in Excel. The file depends on the plan type: a Hiring plan downloads as a workbook (.xlsx) with several tabs, and a Scheduling plan downloads as a .csv file with one row for each interval.

## How to download a plan
<a name="how-to-download-capacity-plan"></a>

The steps are the same for both plan types. You can download a plan from the **Capacity Plans** tab, or from inside the plan.

**To download a plan from the Capacity Plans tab**

1. On the **Capacity Plans** tab, choose the plan.

1. In the **Actions** menu, choose **Download plan data**. The following image shows the Capacity Plans tab with a plan selected and the Actions menu open. The Download plan data option is highlighted.  
![Actions menu with Download plan data highlighted.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-download-plan-menu.png)

**To download a plan from inside the plan**

1. On the **Capacity Plans** tab, choose the name of the plan.

1. Choose **Actions**, **Download last computed plan**.

   The following image shows the plan page with the Actions menu open. The Download last computed plan option is highlighted.  
![Plan page Actions menu with Download last computed plan highlighted.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-download-plan-page-menu.png)

A message shows when the download is in progress and when it is complete. If the file is too large, the message asks you to try again with a shorter date range or fewer forecast groups or demand groups. You can't download a plan while a headcount and shrinkage upload is in progress, so that the file doesn't contain old data.

If the forecast group of the plan has demand groups, the file has a **Demand Group** column, and each demand group has its own rows. The file doesn't include a row that adds the demand groups together.

## Hiring plan output breakdown
<a name="howto-download-capacity-plan"></a>

The Hiring plan workbook has the following tabs:
+ **Daily Metrics**, **Weekly Metrics**, and **Monthly Metrics**: The plan results for each day, week, and month. The **Daily Metrics** tab is in the file only if the plan has daily results.
+ **Capacity Plan**: The plan name, description, start and end dates, time zone, forecast group, and plan status.
+ **Scenario**: The scenario inputs of the plan. For a plan with demand groups, there is one row for each demand group.
+ **Generation Details**: When the plan was created, last computed, and last published, and who published it.

Each metrics tab has the following columns. The first column, **Demand Group**, is in the file only for plans with demand groups. For more information about each metric, see [Review Hiring plan output](capacity-planning-review-output.md).


| Demand Group | Date | Forecasted Contact Volume | Forecasted Average Handling Time (AHT) | Required FTEs (without shrinkage) | Required FTEs (with shrinkage) | Available FTEs | 
| --- | --- | --- | --- | --- | --- | --- | 
| Billing | Jan 4 - Jan 10, 2027 | 3,360 | 360 | 112 | 134 | 121 | 
| Cards | Jan 4 - Jan 10, 2027 | 3,360 | 360 | 104 | 125 | 117 | 


| Gap between available FTEs and required FTEs | Gap % | Forecasted Occupancy % | Required OT% (VTO% if negative) | 
| --- | --- | --- | --- | 
| -13 | -10% | 80% | 2% | 
| -8 | -6% | 80% | 1% | 

The example above is split into two tables to fit on the page. In the file, all the columns are in one row, in the order of the metrics list. A value that Connect Customer can't calculate shows as N/A. Percentages are whole numbers.

## Scheduling plan output breakdown
<a name="download-scheduling-capacity-plan"></a>

The Scheduling plan file is a .csv file that covers the whole date range of the plan, with one row for each 15-minute or 30-minute interval. It has the following columns:
+ **Date** and **Time**.
+ **Demand Group**: Only for plans with demand groups. Rows are sorted by demand group name, and then by time.
+ **Contact volume**, **Average handle time**, **Required headcount**, **Available headcount**, **Net staffing**, **Total shrinkage**, **Required headcount with shrinkage**, and **Net staffing with shrinkage**.
+ For each channel (Voice, Chat, Tasks, and Email), the goal, the projected value, and the projected value with shrinkage of the optimization target of the channel. The column names show the channel and the target, for example **Voice - service level goal**. For an average time to complete target, the file also has **backlog projected** columns.
+ **Forecasted occupancy**.

If demand groups use different types of optimization targets, a channel has the columns of every type. A row has values only for the target type of its own demand group, and the other columns are empty.

The following example shows the first columns of two rows:


| Date | Time | Demand Group | Contact volume | Average handle time | Required headcount | Available headcount | Net staffing | 
| --- | --- | --- | --- | --- | --- | --- | --- | 
| Jan 4, 2027 | Mon 9:00 AM | Billing | 60 | 6m 00s | 14 | 13 | -1 | 
| Jan 4, 2027 | Mon 9:30 AM | Billing | 64 | 6m 00s | 15 | 14 | -1 | 


| Total shrinkage | Required headcount with shrinkage | Net staffing with shrinkage | Voice - service level goal | Voice - service level projected | Voice - service level projected with shrinkage | Forecasted occupancy | 
| --- | --- | --- | --- | --- | --- | --- | 
| 20% | 17 | -4 | 80% | 78.00% | 74.00% | 75% | 
| 20% | 18 | -4 | 80% | 79.00% | 75.00% | 78% | 