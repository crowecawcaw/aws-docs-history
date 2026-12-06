

# Visualizations in manager assist

Manager assist shows results as charts and tables when they help you read the answer. The answer itself, such as the metric value that you asked for, always comes first. The chart or table supports it.

## When manager assist shows a chart or a table
<a name="manager-assist-visualizations-chart-or-table"></a>
+ **Charts** appear when the result has at least three data points that can be plotted, such as a trend over time.
+ **Tables** appear for breakdowns and lists, such as metrics by queue or a list of contacts, and for results that are too small to plot.

To download the data behind a chart or table as a CSV file, choose the download icon in its top-right corner.

## Chart types
<a name="manager-assist-visualization-types"></a>


| Chart type | Use it for | 
| --- | --- | 
| Line chart | Trends over time, such as average handle time by day | 
| Bar chart | Comparisons across queues, agents, or channels. Bars can be grouped or stacked. | 
| Pie chart | Shares of a total, such as contacts by channel | 
| Area chart | Volume over time, such as contact volume | 
| Mixed line and bar chart | A metric compared with a target, such as service level against its goal | 

## Change a visualization
<a name="manager-assist-modify-visualization"></a>

Ask manager assist to show a result another way, for example **Show that as a bar chart** or **Make it a pie chart**. Manager assist shows the same data in the format that you asked for.

![A bar chart of daily contacts handled from November 18 to November 25.](https://docs.aws.amazon.com/connect/latest/adminguide/images/manager-assistant-bar-chart.png)


In tables, a dash (—) means that no value is available.

## Example requests
<a name="manager-assist-visualization-examples"></a>


| Goal | Example request | 
| --- | --- | 
| Change the chart type | **Show that as a bar chart.** | 
| Switch to a table | **Show this as a table.** | 
| Compare with a target | **Show service level against our 80 percent target.** | 
| Stack a breakdown | **Show contact volume by channel as a stacked bar chart.** | 