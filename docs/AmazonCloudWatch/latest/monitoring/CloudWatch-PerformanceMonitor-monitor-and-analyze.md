

# Monitor and analyze with Performance Monitor

The monitor details page provides the following views:
+ **Overview** tab – Aggregated impact level for the monitor, the top network paths table, and summary metrics.
+ **Monitor details** tab – General configuration information, and the list of VPCs included in the monitor with their associated tags and accounts.
+ **Flows** tab – The network flow volume for the monitor and for each VPC in the monitor, measured in million flows per hour.

From the overview, you can do the following:
+ Sort paths by impact, latency, or traffic volume.
+ Expand paths to see subnet-level flows.
+ Open the split panel to see latency graphs with baseline comparison.
+ Filter by path type, impact level, or VPC.

## View flow volume on the Flows tab
<a name="CloudWatch-PerformanceMonitor-flows-tab"></a>

Performance Monitor bills each monitor on the number of network flows, in million flows per hour, across all of the VPCs in the account. Use the **Flows** tab to see how many flows your monitor observes, which VPCs contribute the most flows, and how flow volume changes over time. This helps you understand and estimate your Performance Monitor charges. For more information, see [Pricing for Performance Monitor](CloudWatch-PerformanceMonitor.pricing.md).

The **Flows** tab includes the following sections:
+ **Flow volume** – Summary values for the selected time range: total flows, average flows per hour, the peak hour, and the number of VPCs in the monitor that are reporting flows.
+ **Flows over time** – A graph of flow volume, in million flows per hour, for the top five VPCs by volume. Choose **View in metrics** to open the graph in CloudWatch metrics.
+ **Flows by VPC** – A table of each VPC in the monitor, with its source Region, owner account ID, account name, average flows per hour, and share of the monitor's total flows. A dash means that the VPC hasn't reported flows yet.

To change the data that the tab shows, choose an aggregation period (**Hourly**, **Daily**, **Weekly**, or **Monthly**), a time range, and a time zone.