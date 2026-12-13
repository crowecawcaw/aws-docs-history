

This documentation references AWS ParallelCluster. For running HPC and AI workloads, we recommend [AWS Parallel Computing Service (AWS PCS)](https://aws.amazon.com/pcs/), our managed Slurm service that lets you focus on running your workloads rather than managing infrastructure.

# Amazon CloudWatch dashboard

An Amazon CloudWatch dashboard is created when a cluster is created. This makes it easier to monitor the nodes in your cluster, and to view the logs stored in Amazon CloudWatch Logs. The name of the dashboard is `{{ClusterName}}-{{Region}}`. {{ClusterName}} is the name of your cluster and {{Region}} is the AWS Region the cluster is in. You can access the dashboard in the console, or by opening `https://console.aws.amazon.com/cloudwatch/home?region={{Region}}#dashboards:name={{ClusterName}}-{{Region}}`.

The following image shows an example CloudWatch dashboard for a cluster.

 ![Dashboard graphs of the status of cluster resources.](https://docs.aws.amazon.com/parallelcluster/latest/ug/images/CW-dashboard.png) 

**Head Node Instance Metrics**

The first section of the dashboard displays graphs of the head node Amazon EC2 metrics.

If your cluster has shared storage, the next section shows shared storage metrics.

**Cluster Health Metrics**

If your cluster uses Slurm for scheduling, the cluster health metric graphs show real-time cluster compute node errors. For more information, see [Troubleshooting cluster health metrics](troubleshooting-v3-cluster-health-metrics.md). Cluster health metrics are added to the dashboard starting with AWS ParallelCluster version 3.6.0.

**Head Node Logs**

The final section lists head node logs grouped by AWS ParallelCluster's logs, Scheduler's logs, Amazon DCV integration logs, and System's logs.

For more information about Amazon CloudWatch dashboards, see [Using Amazon CloudWatch dashboards](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html) in the *Amazon CloudWatch User Guide*.

If you don’t want to create the Amazon CloudWatch dashboard, you can turn it off by setting [`Monitoring`](Monitoring-v3.md) / [`Dashboards`](Monitoring-v3.md#yaml-Monitoring-Dashboards) / [`CloudWatch`](Monitoring-v3.md#yaml-Monitoring-Dashboard-CloudWatch) / [`Enabled`](Monitoring-v3.md#yaml-Monitoring-Dashboard-CloudWatch-Enabled) to `false`.

**Note**  
If you disable the creation of the Amazon CloudWatch dashboard, you also disable the Amazon CloudWatch `disk_used_percent` and `memory_used_percent` alarms for your cluster. For more information, see [Amazon CloudWatch alarms for cluster metrics](cloudwatch-alarms-v3.md).  
The `disk_used_percent` and `memory_used_percent` alarms are added starting with AWS ParallelCluster version 3.6.

## Cluster health metrics published to Amazon CloudWatch
<a name="cloudwatch-dashboard-v3-cluster-health-metrics"></a>

The cluster health metrics shown in the dashboard are Amazon CloudWatch metrics that you can query, graph, and use in your own alarms. AWS ParallelCluster creates them with Amazon CloudWatch Logs metric filters on the cluster log group, starting with AWS ParallelCluster version 3.6.0.

AWS ParallelCluster creates the metrics when all the following conditions are met:
+ The cluster uses the Slurm scheduler.
+ [Monitoring](Monitoring-v3.md) / [Dashboards](Monitoring-v3.md#yaml-Monitoring-Dashboards) / [CloudWatch](Monitoring-v3.md#yaml-Monitoring-Dashboard-CloudWatch) / [Enabled](Monitoring-v3.md#yaml-Monitoring-Dashboard-CloudWatch-Enabled) is `true`.
+ [Monitoring](Monitoring-v3.md) / `Logs` / [CloudWatch](Monitoring-v3.md#yaml-Monitoring-Logs-CloudWatch) / [Enabled](Monitoring-v3.md#yaml-Monitoring-Logs-CloudWatch-Enabled) is `true`.

AWS ParallelCluster publishes all metrics in the `ParallelCluster` namespace with the `ClusterName` dimension, set to the name of your cluster. AWS ParallelCluster publishes a data point only when the corresponding event occurs, so a metric has no data while the cluster is healthy.

The following table lists the metrics in the Instance Provisioning Errors graph.


| Metric | Description | 
| --- | --- | 
| `IamPolicyErrors` | Number of compute instances that failed to launch because of missing IAM permissions. For more information, see [Seeing `IAMPolicyErrors`](troubleshooting-v3-cluster-health-metrics.md#troubleshooting-v3-cluster-health-metrics-iam-policy). | 
| `VcpuLimitErrors` | Number of compute instances that failed to launch because the account reached its vCPU limit. For more information, see [Seeing `VcpuLimitErrors`](troubleshooting-v3-cluster-health-metrics.md#troubleshooting-v3-cluster-health-metrics-vcpu-limit). | 
| `VolumeLimitErrors` | Number of compute instances that failed to launch because the account reached its Amazon EBS volume limit. For more information, see [Seeing `VolumeLimitErrors`](troubleshooting-v3-cluster-health-metrics.md#troubleshooting-v3-cluster-health-metrics-volume-limit). | 
| `InsufficientCapacityErrors` | Number of compute instances that failed to launch because of insufficient Amazon EC2 capacity. For more information, see [Seeing `InsufficientCapacityErrors`](troubleshooting-v3-cluster-health-metrics.md#troubleshooting-v3-cluster-health-metrics-ice). | 
| `OtherInstanceLaunchFailures` | Number of compute instances that failed to launch for any other reason. For more information, see [`OtherInstanceLaunchFailures`](troubleshooting-v3-cluster-health-metrics.md#troubleshooting-v3-cluster-health-metrics-other-launch-failures). | 

The following table lists the metrics in the Unhealthy Instance Errors graph.


| Metric | Description | 
| --- | --- | 
| `InstanceBootstrapTimeoutErrors` | Number of compute nodes that didn't join the cluster within the resume timeout (dynamic nodes) or the node replacement timeout (static nodes). For more information, see [`InstanceBootstrapTimeoutErrors`](troubleshooting-v3-cluster-health-metrics.md#troubleshooting-v3-cluster-health-metrics-bootstrap-timeout). | 
| `EC2HealthCheckErrors` | Number of compute nodes that failed Amazon EC2 health checks. For more information, see [Seeing `EC2HealthCheckErrors`](troubleshooting-v3-cluster-health-metrics.md#troubleshooting-v3-cluster-health-metrics-ec2-check). | 
| `ScheduledEventHealthCheckErrors` | Number of compute nodes that failed health checks because of an Amazon EC2 scheduled event. For more information, see [Seeing `ScheduledEventHealthCheckErrors`](troubleshooting-v3-cluster-health-metrics.md#troubleshooting-v3-cluster-health-metrics-ec2-scheduled-event). | 
| `NoCorrespondingInstanceErrors` | Number of Slurm nodes without a backing Amazon EC2 instance. For more information, see [Seeing `NoCorrespondingInstanceErrors`](troubleshooting-v3-cluster-health-metrics.md#troubleshooting-v3-cluster-health-metrics-missing-instances). | 
| `SlurmNodeNotRespondingErrors` | Number of compute nodes that Slurm set to `DOWN` because they stopped responding. | 
| `GpuHealthCheckFailures` | Number of failed GPU health checks. AWS ParallelCluster creates this metric only when you enable [HealthChecks / Gpu](Scheduling-v3.md#yaml-Scheduling-SlurmQueues-HealthChecks-Gpu) in at least one queue. | 

The following table lists the metrics in the Custom Action Errors graph.


| Metric | Description | 
| --- | --- | 
| `OnNodeStartDownloadErrors` | Number of failures to download the [OnNodeStart](Scheduling-v3.md#yaml-Scheduling-SlurmQueues-CustomActions-OnNodeStart) script on compute nodes. AWS ParallelCluster creates this metric only when at least one queue has custom actions. | 
| `OnNodeStartRunErrors` | Number of failures to run the `OnNodeStart` script on compute nodes. AWS ParallelCluster creates this metric only when at least one queue has custom actions. | 
| `OnNodeConfiguredDownloadErrors` | Number of failures to download the [OnNodeConfigured](Scheduling-v3.md#yaml-Scheduling-SlurmQueues-CustomActions-OnNodeConfigured) script on compute nodes. AWS ParallelCluster creates this metric only when at least one queue has custom actions. | 
| `OnNodeConfiguredRunErrors` | Number of failures to run the `OnNodeConfigured` script on compute nodes. AWS ParallelCluster creates this metric only when at least one queue has custom actions. | 

The following table lists the metric in the Compute Fleet Idle Time graph.


| Metric | Description | 
| --- | --- | 
| `MaxDynamicNodeIdleTime` | Longest time, in seconds, that a dynamic node has been idle. For more information, see [Seeing the **Compute Fleet Idle Time** graph](troubleshooting-v3-cluster-health-metrics.md#troubleshooting-v3-cluster-health-metrics-idle-time-errors). | 

AWS ParallelCluster doesn't create alarms on these metrics. To be notified about cluster health issues, create your own Amazon CloudWatch alarms.

For information about the alarms that AWS ParallelCluster creates, see [Amazon CloudWatch alarms for cluster metrics](cloudwatch-alarms-v3.md).