

# Query and visualize detailed observability metrics for training jobs

The metrics are in CloudWatch, in the AWS account and Region of the training job. You can query them yourself with PromQL, or view them in dashboards in the SageMaker AI console, in CloudWatch, or in Grafana.

## Query with PromQL
<a name="training-detailed-observability-promql"></a>

You query OpenTelemetry metrics in CloudWatch with PromQL, the Prometheus query language. For the PromQL syntax, and for how CloudWatch turns OpenTelemetry attributes into labels such as `@resource.host.name`, see [PromQL querying](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-PromQL-Querying.html) in the *Amazon CloudWatch User Guide*.

To query the metrics yourself, use PromQL with these settings:


**PromQL settings**  

| Setting | Value | 
| --- | --- | 
| Endpoint | https://monitoring.{{region}}.amazonaws.com | 
| Authentication | AWS Signature Version 4 (SigV4), service monitoring | 
| Permissions | cloudwatch:GetMetricData and cloudwatch:ListMetrics. See [IAM permissions for PromQL](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-PromQL.html#CloudWatch-PromQL-IAM) in the Amazon CloudWatch User Guide. | 

Label names that contain a dot or `@` must be in double quotes, in label matchers and in `by` clauses:

```promql
DCGM_FI_DEV_GPU_UTIL{"@resource.aws.sagemaker.training_job.name"="{{my-training-job}}"}
```

To find the metrics of one job, host, or GPU, filter or group by these labels:
+ `"@resource.aws.sagemaker.training_job.name"`: the training job name.
+ `"@resource.host.name"`: the host, such as `algo-1`.
+ `gpu`: the GPU on the host, such as `0` in GPU metrics and `GPU0` in NCCL metrics.
+ `gpu_uuid`: the GPU UUID. It's the same in GPU and NCCL metrics, so use it to match them.

For all labels, see [OTel metrics reference for training jobs](training-detailed-observability-metrics.md).

### Example queries
<a name="training-detailed-observability-promql-examples"></a>

Replace {{my-training-job}} with the name of your job.

```promql
# GPU utilization (%) per host and GPU
avg by ("@resource.host.name", gpu) (
  DCGM_FI_DEV_GPU_UTIL{"@resource.aws.sagemaker.training_job.name"="{{my-training-job}}"})

# The three GPUs with the lowest utilization
bottomk(3,
  DCGM_FI_DEV_GPU_UTIL{"@resource.aws.sagemaker.training_job.name"="{{my-training-job}}"})

# GPU memory used (%)
100 * DCGM_FI_DEV_FB_USED{"@resource.aws.sagemaker.training_job.name"="{{my-training-job}}"}
  / (DCGM_FI_DEV_FB_USED{"@resource.aws.sagemaker.training_job.name"="{{my-training-job}}"}
   + DCGM_FI_DEV_FB_FREE{"@resource.aws.sagemaker.training_job.name"="{{my-training-job}}"})

# GPUs that reported an XID error
max by ("@resource.host.name", gpu) (
  DCGM_FI_DEV_XID_ERRORS{"@resource.aws.sagemaker.training_job.name"="{{my-training-job}}"}) > 0

# CPU utilization (%) per host
100 * (1 - avg by ("@resource.host.name") (
  rate(node_cpu_seconds_total{"@resource.aws.sagemaker.training_job.name"="{{my-training-job}}", mode="idle"}[2m])))

# Memory used (%) per host
100 * (1
  - node_memory_MemAvailable_bytes{"@resource.aws.sagemaker.training_job.name"="{{my-training-job}}"}
  / node_memory_MemTotal_bytes{"@resource.aws.sagemaker.training_job.name"="{{my-training-job}}"})

# Out-of-memory kills per host in the last 5 minutes
sum by ("@resource.host.name") (
  increase(node_vmstat_oom_kill{"@resource.aws.sagemaker.training_job.name"="{{my-training-job}}"}[5m]))

# EFA receive throughput (bytes per second) per host
sum by ("@resource.host.name") (
  rate(node_amazonefa_rx_bytes{"@resource.aws.sagemaker.training_job.name"="{{my-training-job}}"}[2m]))

# EFA retransmitted packets per device in the last 5 minutes
sum by ("@resource.host.name", device) (
  increase(node_amazonefa_retrans_pkts{"@resource.aws.sagemaker.training_job.name"="{{my-training-job}}"}[5m]))

# NCCL bus bandwidth (GB/s) per GPU and collective operation
avg by ("@resource.host.name", gpu, collective) (
  nccl_bus_bandwidth_gbs{"@resource.aws.sagemaker.training_job.name"="{{my-training-job}}"})

# Number of hosts where each exporter is running
sum by ("@resource.service.name") (
  up{"@resource.aws.sagemaker.training_job.name"="{{my-training-job}}"})
```

### Create alarms
<a name="training-detailed-observability-promql-alarms"></a>

You can create a CloudWatch alarm on a PromQL query, in the CloudWatch console or from Query Studio. The query must return a single time series. For example, the following PromQL query returns the lowest GPU utilization in the job, so an alarm on it can tell you when a GPU goes idle:

```promql
min(DCGM_FI_DEV_GPU_UTIL{"@resource.aws.sagemaker.training_job.name"="{{my-training-job}}"})
```

Replace {{my-training-job}} with the name of your job. For more example queries, see [Example queries](#training-detailed-observability-promql-examples).

For more information about PromQL alarms, see [Using PromQL in alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-PromQL-Alarms.html) in the *Amazon CloudWatch User Guide*.

## View the metrics in dashboards
<a name="training-detailed-observability-dashboards"></a>

You can view the metrics in three places:


**Dashboards for detailed observability metrics**  

| Dashboard | Where | What it shows | Setup | 
| --- | --- | --- | --- | 
| Observability tab | SageMaker AI console, on the training job's page | Key metrics and errors for the job | None, built in | 
| SageMaker AI Insights | CloudWatch console | More metrics, with a tab for each metric group | None, built in | 
| Grafana | Your Grafana, connected to CloudWatch | Your own dashboards, starting from a template that SageMaker AI provides | You add the CloudWatch data source and import the template | 

### Observability tab in the SageMaker AI console
<a name="training-detailed-observability-console-tab"></a>

Open the training job, and choose the **Observability** tab:
+ The toolbar sets the time range and the hosts to show. **View in SageMaker AI Insights** opens the job in CloudWatch.
+ **Overview** shows the hosts sending data, the average GPU utilization, the average NCCL bus bandwidth, and the number of errors.
+ **Errors** lists the errors that the metrics report, with the time, host, GPU or device, metric group, and error details.
+ **Monitor** has charts of GPU utilization (%), EFA throughput (GB/s), and NCCL bus bandwidth (GB/s).

The following screenshot shows the **Observability** tab of a training job, with the toolbar and the **Overview**, **Errors**, and **Monitor** sections. Use the tab to check that every host sends data, to find errors, and to spot a host or GPU that falls behind.

![The Observability tab of a training job in the SageMaker AI console.](https://docs.aws.amazon.com/sagemaker/latest/dg/images/training-detailed-observability/training-detailed-observability-job-tab.png)


On the **Training jobs** page, the **Observability** menu has **View in SageMaker AI Insights** and **Connect to your observability tool**.

The following screenshot shows the **Observability** menu, with **View in SageMaker AI Insights** and **Connect to your observability tool**.

![The Observability menu on the Training jobs page.](https://docs.aws.amazon.com/sagemaker/latest/dg/images/training-detailed-observability/training-detailed-observability-jobs-list-menu.png)


### SageMaker AI Insights in CloudWatch
<a name="training-detailed-observability-insights"></a>

Choose **View in SageMaker AI Insights** on the job's **Observability** tab or on the **Training jobs** page. The CloudWatch view has an **Overview** tab and a tab for each metric group: **GPU**, **Network**, **Host**, and **NCCL**.

The following screenshot shows the training jobs view of SageMaker AI Insights, with a summary of the job, the **Overview**, **GPU**, **Network**, **Host**, and **NCCL** tabs, and a table of the job's hosts.

![The training jobs view of SageMaker AI Insights in the CloudWatch console.](https://docs.aws.amazon.com/sagemaker/latest/dg/images/training-detailed-observability/training-detailed-observability-insights.png)


### Grafana
<a name="training-detailed-observability-grafana"></a>

In the SageMaker AI console, on the **Training jobs** page, choose **Observability**, and then **Connect to your observability tool**. The page has two tabs:
+ **Connection details**: Add an **Amazon CloudWatch** data source, or use an existing one, and choose the **PromQL** query type in your panels. For the PromQL query type, use version 12.10.0 or later of the CloudWatch data source plugin. In Amazon Managed Grafana, use a workspace with Grafana version 13 or later. The IAM role that Grafana uses needs `cloudwatch:GetMetricData` and `cloudwatch:ListMetrics`. The `AmazonGrafanaCloudWatchAccess` managed policy includes both.
+ **Dashboard template**: Download the dashboard template, import it in Grafana, and change it to fit your jobs.

The following screenshot shows the **Connection details** tab. It tells you to add an Amazon CloudWatch data source with the PromQL query type, to set the authentication provider to **AWS SDK Default** with your default Region, and to attach the `AmazonGrafanaCloudWatchAccess` managed policy to the IAM role that Grafana uses.

![The Connection details tab of the Connect to your observability tool page.](https://docs.aws.amazon.com/sagemaker/latest/dg/images/training-detailed-observability/training-detailed-observability-connect-tool.png)
