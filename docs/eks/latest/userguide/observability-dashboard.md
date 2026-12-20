

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Monitor your cluster on the Cluster monitoring page

The Amazon EKS console includes a **Cluster monitoring** page (formerly the observability dashboard) that gives visibility into the health and performance of your cluster. The information it provides helps you to quickly detect, troubleshoot, and remediate issues. To open it, choose **Monitor cluster** on the cluster details page, or choose **Monitor cluster** from the **Actions** menu in the cluster list.

The **Cluster monitoring** page is split into several tabs.

## Summary
<a name="observability-summary"></a>

The **Summary** tab is a board of widgets that brings the most important information about your cluster together on one page. Each widget shows a summary and links to the tab or page with the details.

By default, the board shows the following six widgets:


| Widget | Description | 
| --- | --- | 
| Health issues | Health issues on this cluster, its nodes, and its capabilities. Expand a section to see its issues, or choose **View all** to open the **Cluster health**, **Node health issues**, or **Capabilities** tab. | 
| Operational insights | Insight counts by status for the configuration and certificate authority rotation insights of this cluster, and the insights that need attention. To get the latest status, choose **Refresh insights** in the widget header. For more information, see [Prepare for Kubernetes version upgrades and troubleshoot misconfigurations with cluster insights](cluster-insights.md). | 
| Upgrade and rollback insights | Insight counts by status for the readiness checks for upgrading this cluster to the next Kubernetes version or rolling it back to the previous one, and the insights that need attention. To get the latest status, choose **Refresh insights** in the widget header. For more information, see [Prepare for Kubernetes version upgrades and troubleshoot misconfigurations with cluster insights](cluster-insights.md). | 
| Control plane health | API server requests, errors, throttling, and latency over the last hour. Each value links to its graph in CloudWatch. | 
| CloudWatch Logs Insights | Predefined CloudWatch Logs Insights queries that you can run on the last hour of the cluster’s audit logs. Queries run only when you choose **Run query**, and CloudWatch charges apply each time you run one. If the last hour had HTTP 5XX errors or throttled (429) requests, the matching query moves to the top with a callout. Control plane audit logs must be turned on. | 
| Control plane scaling | The control plane scaling tier of the cluster and how close its utilization is to the tier limits. To change the tier, choose **Manage tier**. Shown only for clusters that use a provisioned control plane. For more information, see [Amazon EKS Provisioned Control Plane](eks-provisioned-control-plane.md). | 

The following image shows the default Summary tab layout, with the six widgets in three rows of two. In the first row, **Health issues** lists the open issues on the cluster, its nodes, and its capabilities, and **Operational insights** shows the status of the configuration and certificate authority rotation insights. In the second row, **Upgrade and rollback insights** shows whether the cluster is ready to upgrade or roll back its Kubernetes version, and **Control plane health** shows API server requests, errors, throttling, and latency for the last hour. In the third row, **CloudWatch Logs Insights** lists audit log queries that you can run, and **Control plane scaling** shows the control plane scaling tier and how close the cluster is to its limits.

![The default Cluster monitoring Summary board: six widgets in three rows of two, from health issues and insights at the top to control plane logs and scaling at the bottom.](https://docs.aws.amazon.com/eks/latest/userguide/images/cluster-monitoring-summary.png)


You can also add the following widgets with **Add widgets**:
+  **Workload traffic** – The workloads with the most network traffic in the last hour, and which of their connections had retransmissions or timeouts. Requires container network observability. For more information, see [Monitor Kubernetes workload traffic with Container Network Observability](network-observability.md).
+  **Cross-AZ traffic** – How much of the cluster’s pod traffic in the last hour crossed Availability Zones, and which workloads sent it. Requires container network observability.
+  **Argo CD applications** – The sync status and health of the Argo CD applications on this cluster. Requires the Argo CD capability. For more information, see [Working with capability resources](working-with-capabilities.md).

### Customize the board
<a name="observability-summary-customize"></a>

You can change which widgets the board shows, and how they’re arranged:
+ To add widgets, choose **Add widgets** and drag a widget onto the board.
+ To move, resize, or remove a widget, use the widget’s drag handle, resize handle, or actions menu ( ⋮ ).
+ To go back to the default widgets and layout, choose **Reset to default layout**.
+ To choose which metrics the **Control plane health** widget shows, or which queries the **CloudWatch Logs Insights** widget shows, and in which order, choose the widget settings icon in the widget header. You must keep at least one metric or query turned on. The **CloudWatch Logs Insights** widget settings also include a link to **Manage logging**.

Your board layout and widget settings are saved for your user and apply to every cluster.

To reload the data on the board, choose the refresh button ( ↻ ) in the page header. CloudWatch Logs Insights queries that you already ran aren’t run again. The time next to the button shows when the oldest data on the board was loaded. The **How each tab works** panel above the board describes each tab, and is collapsed by default.

## Cluster health
<a name="observability-cluster-health"></a>

 **Cluster health** provides important notifications to be aware of, some of which you may need to take action on as soon as possible. With this list, you can see descriptions and the affected resources. To refresh the status of **Health issues**, choose the refresh button ( ↻ ).

For more information about **Health issues**, see [Cluster health FAQs and error codes with resolution paths](troubleshooting.md#cluster-health-status). Configuration insights are on the **Cluster insights** tab. For more information, see [Cluster insights](#observability-cluster-insights).

## Control plane monitoring
<a name="observability-control-plane"></a>

The **Control plane monitoring** tab is divided into three sections, each of which help you to monitor and troubleshoot your cluster’s control plane.

### Metrics
<a name="observability-metrics"></a>

For clusters that are Kubernetes version `1.28` and above, the **Metrics** section shows graphs of several metrics gathered for various control plane components.

You can set the time period used by the X-axis of every graph by making selections at the top of the section. You can refresh data with the refresh button ( ↻ ). For each separate graph, the vertical ellipses button ( ⋮ ) opens a menu with options from CloudWatch.

These metrics and more are automatically available as basic monitoring metrics in CloudWatch under the `AWS/EKS` namespace. For more information, see [Basic monitoring and detailed monitoring](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-metrics-basic-detailed.html) in the *Amazon CloudWatch User Guide*. To get more detailed metrics, visualization, and insights, see [Container Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ContainerInsights.html) in the *Amazon CloudWatch User Guide*. Or if you prefer Prometheus based monitoring, see [Monitor your cluster metrics with Prometheus](prometheus.md).

The following table describes available metrics.


| Metric | Description | 
| --- | --- | 
| APIServer Requests | The requests per minute made to the API server. | 
| APIServer Total Requests 4XX | The count of API server requests per minute that had HTTP 4XX response codes (client-side errors). | 
| APIServer Total Requests 5XX | The count of API server requests per minute that had HTTP 5XX response codes (server-side errors). | 
| APIServer Total Requests 429 | The count of API server requests per minute that had HTTP 429 response codes (too many requests). | 
| Storage size | The storage database (`etcd`) size. | 
| Scheduler attempts | The number of attempts to schedule pods by results "unschedulable", "error", and "scheduled". | 
| Pending pods | The number of pending pods by queue type of "active", "backoff", "unschedulable", and "gated". | 
| API server request latency | The latency for API server requests. | 
| API server current inflight requests | The current in-flight requests for the API server. | 
| Webhook requests | The webhook requests per minute. | 
| Webhook request rejections | The count of webhook requests that were rejected. | 
| Webhook request latency P99 | The 99th percentile latency of external, third-party webhook requests. | 

### CloudWatch Log Insights
<a name="observability-log-insights"></a>

The **CloudWatch Log Insights** section shows various lists based on the control plane audit logs. The Amazon EKS control plane logs need to be turned on to use this feature, which you can do from the **View control plane logs in CloudWatch** section.

When enough time has passed to collect data, you can **Run all queries** or choose **Run query** for a single list at a time. Additional charges will be incurred from CloudWatch whenever you run queries. Choose the time period of results you want to view at the top of the section. If you want more advanced control for any query, you can choose **View in CloudWatch**. This will allow you to update a query in CloudWatch to fit your needs.

For more information, see [Analyzing log data with CloudWatch Logs Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html) in the Amazon CloudWatch Logs User Guide.

### View control plane logs in CloudWatch
<a name="observability-cp-logs"></a>

Choose **Manage logging** to update the log types that are available. It takes several minutes for the logs to appear in CloudWatch Logs after you enable logging. When enough time has passed, choose any of the **View** links in this section to navigate to the applicable log.

For more information, see [Send control plane logs to CloudWatch Logs](control-plane-logs.md).

## Cluster insights
<a name="observability-cluster-insights"></a>

The **Cluster insights** tab lists every insight check that Amazon EKS performs against this cluster in one table, grouped by category: **Certificate authority rotation insights**, **Configuration insights**, **Upgrade insights**, and **Rollback readiness insights**. Each category row shows the number of insights in the category and a description of the category. Categories with `Error`, `Warning`, or `Unknown` insights are listed first.
+ To see the resources that a non-passing insight affects, expand the insight.
+ To find insights, filter by name, category, Kubernetes version, or status.
+ To refresh the insights, choose the refresh button ( ↻ ).

Amazon EKS maintains and periodically refreshes the list of insight checks to be performed based on evaluations of changes in the Kubernetes project as well as Amazon EKS service changes tied to new versions. The Amazon EKS console automatically refreshes the status of each insight, which can be seen in the last refresh time column.

The **Cluster insights** tab replaces the **Upgrade insights** and **CA rotation insight** tabs and the **Configuration insights** table on the **Cluster health** tab. Links to the old tabs open the **Cluster insights** tab filtered to the matching category.

For more information, see [Prepare for Kubernetes version upgrades and troubleshoot misconfigurations with cluster insights](cluster-insights.md).

## Node health issues
<a name="observability-node-health-issues"></a>

The Amazon EKS node monitoring agent automatically reads node logs to detect health issues. Regardless of the auto repair setting, all node health issues are reported so that you can investigate as needed. If an issue type is listed without a description, you can read the description in its popover element.

When you refresh the page, any resolved issues will disappear from the list. If auto repair is enabled, you could temporarily see some health issues that will be resolved without action from you. Issues that are not supported by auto repair may require manual action from you depending on the type.

For node health issues to be reported, your cluster must use Amazon EKS Auto Mode or have the node monitoring agent add-on. For more information, see [Detect node health issues and enable automatic node repair](node-health.md).

## EKS Capabilities
<a name="observability-capabilities"></a>

The **Capabilities** section shows the status and health of your EKS Capability resources in the cluster. Health and status notifications for both capabilities and their managed Kubernetes resources in your cluster can be monitored here. When you refresh the page, any resolved issues will disappear from the list.

For more information, see [Working with capability resources](working-with-capabilities.md).