

# Amazon SageMaker AI detailed observability for training jobs

Detailed observability collects fine-grained metrics from the instances of your SageMaker AI training jobs. Built on OpenTelemetry (OTel), it collects GPU (DCGM), host, network, and NCCL metrics, and publishes them to Amazon CloudWatch in your account with labels such as the training job name, host name, instance type, and instance group.

## Key capabilities
<a name="training-detailed-observability-capabilities"></a>
+ **OpenTelemetry-native collection**. An OTel Collector on each instance collects the metrics and sends them to CloudWatch over OTLP.
+ **Per-host and per-GPU labels**. Every metric identifies the job and the host, and GPU and NCCL metrics also identify the GPU, so you can find the host or GPU that slows down a distributed training job.
+ **Choose what to collect**. You turn on each metric group separately. GPU and host metrics have two levels, `BASIC` and `ADVANCED`.
+ **PromQL query support**. Query the metrics with PromQL in CloudWatch Query Studio or Grafana. You can also view them in SageMaker AI Insights in the CloudWatch console and on the training job's **Observability** tab in the SageMaker AI console.

**Note**  
These are OpenTelemetry metrics, not classic CloudWatch metrics. They have no namespace or dimensions, and you query them with PromQL. They don't replace the training job metrics in the `/aws/sagemaker/TrainingJobs` namespace.

## What's included
<a name="training-detailed-observability-whats-included"></a>


**Detailed observability metric groups**  

| Category | Metrics | Scope | 
| --- | --- | --- | 
| GPU (DcgmMetrics) | Utilization, memory, temperature, power, throttling, XID errors, NVLink and PCIe traffic | Per host and GPU | 
| Host (HostMetrics) | CPU, memory, out-of-memory kills, disk I/O | Per host | 
| Network (NetworkMetrics) | Elastic Fabric Adapter (EFA) traffic, RDMA errors, retransmissions | Per host and EFA device | 
| NCCL (NcclMetrics) | Bus bandwidth and duration of collective and point-to-point operations | Per host and GPU | 

GPU and NCCL metrics need an instance type with NVIDIA GPUs, and network metrics need one that supports EFA. For the complete list, see [OTel metrics reference for training jobs](training-detailed-observability-metrics.md).

## Architecture and data flow
<a name="training-detailed-observability-architecture"></a>

When you create a training job with detailed observability, SageMaker AI runs exporters and an OTel Collector next to your training container on each instance:
+ The NVIDIA DCGM exporter, the node exporter, and the NCCL exporter expose the GPU, host, EFA, and NCCL metrics on the instance.
+ The OTel Collector scrapes the exporters and adds labels such as the training job name, host name, and instance type.
+ The collector exports the metrics over OTLP to Amazon CloudWatch in your account, using the job's execution role.
+ Metrics are queryable via PromQL in Amazon CloudWatch at `https://monitoring.{{region}}.amazonaws.com`.

The following diagram shows this data flow. You create the training job through the SageMaker AI control plane, which runs it on the training instances. On each instance, the NCCL exporter, the NVIDIA DCGM exporter, and the node exporter expose metrics, and the OTel Collector scrapes them and exports them over OTLP to Amazon CloudWatch. From CloudWatch, you query the metrics with PromQL in Query Studio or Grafana, and view them in the SageMaker AI console and SageMaker AI Insights.

![The detailed observability data flow for training jobs.](https://docs.aws.amazon.com/sagemaker/latest/dg/images/training-detailed-observability/training-detailed-observability-architecture.png)


**Note**  
With detailed observability on, your training container has about 1.5 GiB less memory on each instance, which the exporters and the OTel Collector use. This matters most on instances with 16 GiB of memory, such as `ml.g4dn.xlarge`.

## Pricing
<a name="training-detailed-observability-pricing"></a>

There's no additional SageMaker AI charge for detailed observability. The job publishes the metrics to CloudWatch in your account, so CloudWatch charges your account for ingesting them and for PromQL queries. For more information about pricing, see [Amazon CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/).

## CloudWatch quotas
<a name="training-detailed-observability-quotas"></a>

The metrics count against the OTLP quotas of CloudWatch in your account. With the default quotas, a training job with many instances can exceed them. CloudWatch then throttles some of the metrics, which leaves gaps in them. The throttling doesn't affect your training.

The quota that a large job reaches first is the rate of new series. A series is one metric with one set of labels, such as one host, GPU, or CPU core, and a job creates its series when its instances start. By default, CloudWatch creates up to 1,000,000 new series in 10 minutes in one account and Region. With every metric group at its highest level, an `ml.p4d.24xlarge` instance creates about 3,200 series and an `ml.p5.48xlarge` instance about 6,000. So you can start about 300 `ml.p4d.24xlarge` or 150 `ml.p5.48xlarge` instances in the same 10 minutes, in one job or across jobs. Host metrics are about 80% of the series. To start more instances at once, set `HostMetrics` to `BASIC` or `DISABLED`. For the quotas, see [Endpoint limits and restrictions](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTLPEndpoint.html#CloudWatch-LimitsandRestrictions) in the *Amazon CloudWatch User Guide*.

## Supported AWS Regions
<a name="training-detailed-observability-regions"></a>

Detailed observability for training jobs is available in the following AWS Regions:
+ US East (N. Virginia) Region
+ US East (Ohio) Region
+ US West (N. California) Region
+ US West (Oregon) Region
+ Africa (Cape Town) Region
+ Asia Pacific (Hong Kong) Region
+ Asia Pacific (Hyderabad) Region
+ Asia Pacific (Jakarta) Region
+ Asia Pacific (Malaysia) Region
+ Asia Pacific (Melbourne) Region
+ Asia Pacific (Mumbai) Region
+ Asia Pacific (New Zealand) Region
+ Asia Pacific (Osaka) Region
+ Asia Pacific (Seoul) Region
+ Asia Pacific (Singapore) Region
+ Asia Pacific (Sydney) Region
+ Asia Pacific (Taipei) Region
+ Asia Pacific (Thailand) Region
+ Asia Pacific (Tokyo) Region
+ Canada (Central) Region
+ Canada West (Calgary) Region
+ Europe (Frankfurt) Region
+ Europe (Ireland) Region
+ Europe (London) Region
+ Europe (Milan) Region
+ Europe (Paris) Region
+ Europe (Spain) Region
+ Europe (Stockholm) Region
+ Europe (Zurich) Region
+ Mexico (Central) Region
+ South America (São Paulo) Region

In other Regions, `CreateTrainingJob` returns a `ValidationException` if the request includes `DetailedObservabilityConfig`.