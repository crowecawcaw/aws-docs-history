

# View your imported staffing data in Connect Customer

After you import your estimated future staffing, you can check what Connect Customer has. The **Visualize data** page shows your available full-time equivalents (FTEs, for Hiring plans) or available headcount (for Scheduling plans), and your shrinkage, in graphs and a table. Use it to find gaps or mistakes before you generate a plan.

**To view your imported data**

1. On the **Import Data** tab, find the **Visualize your imported capacity data** section below the list of uploaded files, and then choose the **Visualize data** button.

1. On the **Visualize data** page, choose the **Scheduling** tab for interval-level headcount, or the **Hiring** tab for daily FTEs.

1. Use the filters to choose what to show.

   The following image shows the Visualize your imported capacity data section, with its description and the Visualize data button, below the list of uploaded files.  
![Visualize data section of the Import Data tab.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-visualize-entry.png)

## Filters
<a name="capacity-planning-visualize-filters"></a>

The following image shows the filters of the Visualize data page: the date range, the forecast group, and the demand group.

![Filters of the Visualize data page.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-visualize-filters.png)

+ **Date range**: The days to show. You can choose a relative range, for example the next 7 days, or an absolute range. The Scheduling tab opens on the next 7 days and allows up to 4 weeks. The Hiring tab opens on the next 4 weeks and allows up to 1 year.
+ **Forecast group**: The forecast group whose data to show.
+ **Demand group**: If the forecast group has demand groups, choose the demand group to show. The page shows data only after you choose one. Each demand group has its own data, because you import it in rows for each demand group. For more information about demand groups in capacity planning, see [Demand groups in capacity planning](capacity-planning-demand-groups.md).

The page shows the time zone of your instance above the filters, and the date of your latest upload. Times use that time zone.

## Graphs
<a name="capacity-planning-visualize-charts"></a>

The page has two graphs. Each opens and closes when you choose its title.
+ **Available headcount over time** (Scheduling) or **Available FTE over time** (Hiring): The number of agents that you said you have, over time.
+ **Shrinkage over time**: Your in-office shrinkage, your out-of-office shrinkage, and the total of the two. Use **Filter data** to show or hide each line.

The following image shows a line chart of the available headcount of one demand group. The x-axis shows the date and time, and the y-axis shows the headcount.

![Available headcount of one demand group over time.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-visualize-hc-chart.png)


The following image shows the graph of the Hiring tab, with the available FTEs of one demand group for each day.

![Available FTEs over time.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-visualize-fte-chart.png)


The following image shows a line chart with one line each for in-office, out-of-office, and total shrinkage. The y-axis shows the shrinkage percentage.

![In-office, out-of-office, and total shrinkage over time.](https://docs.aws.amazon.com/connect/latest/adminguide/images/wfm-capacity-planning-visualize-shrinkage-chart.png)


**Note**  
Connect Customer shows total shrinkage for an interval or day only when it has both the in-office and out-of-office values. A missing value is treated as not available, not as 0%.

## Details table
<a name="capacity-planning-visualize-table"></a>

The **Interval details** table (Scheduling) or **Daily details** table (Hiring) lists every row that Connect Customer has for your filters, with the number of rows in the title. The columns are the interval or date, the demand group, the available headcount or FTE, the in-office and out-of-office shrinkage, and the time of the upload.

The following table shows two example rows of the **Interval details** table.


| Interval | Demand group | Available headcount | In-office shrinkage | Out-of-office shrinkage | Upload time | 
| --- | --- | --- | --- | --- | --- | 
| Jan 4, 2027, 11:30 AM | Billing | 22 | 6% | 12% | Dec 1, 2026, 11:00 AM | 
| Jan 4, 2027, 12:00 PM | Billing | 22 | 6% | 10% | Dec 1, 2026, 11:00 AM | 

The following table shows two example rows of the **Daily details** table.


| Date | Demand group | Available FTE | In-office shrinkage | Out-of-office shrinkage | Upload time | 
| --- | --- | --- | --- | --- | --- | 
| Jan 4, 2027 | Billing | 70 | 6% | 10% | Dec 1, 2026, 11:00 AM | 
| Jan 5, 2027 | Billing | 71 | 6% | 10% | Dec 1, 2026, 11:00 AM | 

To change the number of rows on a page (20, 50, or 100), or to show and hide columns, choose **Preferences**. Your choices are saved for each tab.

## Messages you might see
<a name="capacity-planning-visualize-notices"></a>
+ *No data available*: Connect Customer has no uploaded data for the date range. Import data that covers the dates, or choose another range.
+ *Data coverage gap*: Your data ends before the end of the planning period, so the graphs don't show the full period.
+ *Data unavailable for some forecast groups*: Some forecast groups have no data, so the graphs and table leave them out.