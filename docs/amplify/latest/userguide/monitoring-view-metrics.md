

# View your metrics

You can view metrics in the Amplify console, filter by environment, and choose time windows to analyze your app. When you choose a metric graph, you can view the data in more detail and see related logs. Related logs appear when access logs are turned on for the environment. Access logs are turned on by default in the production environment. For more information about access logs, see [Access logs for your Amplify app](using-access-logs.md).

For a description of each metric, and for information about how to view metrics and create alarms in CloudWatch, see [CloudWatch metrics](monitoring-with-cloudwatch.md). For more information about firewall metrics, see [Firewall metrics](monitoring-with-cloudwatch.md#monitoring-metrics-firewall).

## View your app metrics in the console
<a name="_view_your_app_metrics_in_the_console"></a>

1. Sign in to the Amplify console at https://us-east-2.console.aws.amazon.com/amplifygen3/home.

1. Choose an app.

1. In the left navigation pane, choose **Monitoring**.

1. (Optional) To change the data that the graphs show, use the controls at the top of the **App metrics** page:

   1. To change the environment, choose **Production environment** or **Preview environment**. The default is **Production environment**. The selector displays the environment as **production** or **preview**.

   1. To show metrics for the web part of your app, the backend, or both, choose **Web**, **Backend**, or **Both**. The default is **Both**.

   1. To change the time range, choose a range in the time range selector, and then choose **Apply**.

   1. To change the time zone, choose **Local timezone** or **UTC timezone**.

1. Choose a metric.

   The side navigation opens a new view that shows a larger graph with any related logs.

1. Choose the refresh button to refresh the data.

## Metric graphs in the console
<a name="_metric_graphs_in_the_console"></a>

The **App metrics** page groups graphs into sections. To jump to a section, choose it in the section list on the right of the page. For a description of each metric, see [CloudWatch metrics](monitoring-with-cloudwatch.md).

The following table lists the sections and the graphs in each section. Graphs that cover both the web part of your app and the backend show separate **Web** and **Backend** series.


| Section | Graphs | Notes | 
| --- | --- | --- | 
|  **Requests and errors**  |  **Requests**, **4xx error rate**, **5xx error rate**  | The error rates are percentages. For the web series, the console divides `Web4xxErrors` or `Web5xxErrors` by `WebRequests`. For the backend series, it divides `Backend4xxErrors` or `Backend5xxErrors` by `BackendRequests`. | 
|  **Latency**  |  **Latency (TTFB)**  | The console graphs the p50 and p99 percentiles. | 
|  **Data out and cache**  |  **Bandwidth**, **Cache hit rate**  | The **Bandwidth** graph shows the `WebDataTransferOut` metric, and the `BackendDataTransferOut` metric for an app with a backend. The **Cache hit rate** graph shows the `WebCacheHitRate` metric, for the web part only. | 
|  **Runtime**  |  **Execution duration**, **Memory usage**, **CPU time**, **Invocations**  | Runtime graphs apply only to apps with a server component. The **Invocations** graph shows server-side rendering (SSR) and middleware invocations as separate series. | 
|  **Backend API**  |  **Rows returned**, **Throttled requests**  | These graphs apply only to apps with a backend. For descriptions of the backend metrics, see [Backend metrics](monitoring-with-cloudwatch.md#monitoring-metrics-backend). | 
|  **Auth**  |  **Sign-ins and API credentials**  | These graphs apply only to apps with a backend. | 
|  **Database**  |  **Database connections**, **Database storage**  | These graphs apply only to apps with a backend. | 
|  **Firewall**  |  **Blocked requests**, **Requests inspected**  | For more information about firewall metrics, see [Firewall metrics](monitoring-with-cloudwatch.md#monitoring-metrics-firewall). | 

When a graph has no data for the selected environment and time range, the graph shows **No data available**.

## Time range and time zone options
<a name="_time_range_and_time_zone_options"></a>

The time range selector has **Relative mode** and **Absolute mode**. The following table lists the relative time ranges, the absolute time range, and the time zone options.


| Option | Choices | 
| --- | --- | 
| Relative time range |  **Last 15 minutes**, **Last 1 hour**, **Last 3 hours**, **Last 12 hours**, **Last 1 day** (the default), or **Last 7 days**. To set a custom range in the past, choose **Custom range**. | 
| Absolute time range | Choose an exact start date and time and an exact end date and time. | 
| Time zone |  **Local timezone** (the default) or **UTC timezone**. | 

To apply a time range, choose **Apply**.