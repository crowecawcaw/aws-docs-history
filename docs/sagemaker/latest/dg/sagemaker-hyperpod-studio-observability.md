

# Viewing workload metrics

Each training job and model deployment has a detail page with a **Metrics** tab and an **Activity** tab. The **Metrics** tab shows embedded graphs for a running workload. These are the same metrics available in Grafana, shown inline in Studio so you don't have to open a separate tool. The **Activity** tab shows the workload's Kubernetes conditions and events, and its CloudWatch Logs.

To open them, choose a training job or deployment name on the **Workloads** tab, then choose the **Metrics** or **Activity** tab. The same tabs are available per pod: on the **Pods** tab, select a pod, and then choose its **Metrics** or **Activity** tab.

To populate the **Metrics** and **Activity** tabs, enable observability on the cluster and grant the viewer the required permissions.

## Prerequisites
<a name="sagemaker-hyperpod-studio-observability-prereqs"></a>

Before the **Metrics** and **Activity** tabs show data, make sure the following are in place on your cluster:
+ Amazon SageMaker HyperPod observability is enabled, with:
  + All advanced metrics turned on.
  + Logging turned on.
  + The metric store set to Amazon Managed Service for Prometheus. A CloudWatch metric store is not yet supported; if the metric store is set to CloudWatch, the **Metrics** tab does not populate.
+ The Amazon CloudWatch Observability Amazon EKS add-on is enabled on the cluster.

For the general observability setup, see [Observability for Amazon SageMaker HyperPod cluster orchestrated by Amazon EKS](sagemaker-hyperpod-eks-cluster-observability.md).

## Permissions
<a name="sagemaker-hyperpod-studio-observability-permissions"></a>

Studio acts on the cluster as the domain (or user-profile) execution role. Viewing workload metrics and activity needs the following actions on that role, in addition to the permissions required to access the cluster and its workloads.


| Action | Purpose | 
| --- | --- | 
| aps:QueryMetrics, aps:GetLabels, aps:GetSeries, aps:GetMetricMetadata | Query the Amazon Managed Service for Prometheus workspace for the Metrics tab graphs | 
| cloudwatch:GetMetricData | Read CloudWatch metrics | 
| logs:StartQuery, logs:GetLogEvents, logs:FilterLogEvents, logs:DescribeLogStreams | Read the workload's CloudWatch Logs on the Activity tab | 
| logs:GetQueryResults, logs:StopQuery, logs:DescribeLogGroups | Run and manage CloudWatch Logs Insights queries | 

## Verify
<a name="sagemaker-hyperpod-studio-observability-verify"></a>

Open a running workload's detail page and choose the **Metrics** tab to confirm the graphs show data, and the **Activity** tab to confirm its Kubernetes events and CloudWatch Logs appear. The same **Metrics** and **Activity** tabs are available for each pod on the **Pods** tab.

If the **Metrics** tab is empty, confirm that Amazon SageMaker HyperPod observability has the metric store set to Amazon Managed Service for Prometheus, that all advanced metrics and logging are turned on, and that the Amazon CloudWatch Observability Amazon EKS add-on is enabled.