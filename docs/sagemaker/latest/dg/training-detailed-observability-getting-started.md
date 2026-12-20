

# Getting started with detailed observability for training jobs

To collect detailed observability metrics, add `DetailedObservabilityConfig` to your `CreateTrainingJob` request, or choose the metrics when you create the job in the SageMaker AI console or with the SageMaker Python SDK.

## Before you begin
<a name="training-detailed-observability-prerequisites"></a>
+ Create the training job in a supported Region. For the list of Regions, see [Supported AWS Regions](training-detailed-observability.md#training-detailed-observability-regions).
+ You can't use detailed observability for serverless training jobs, Amazon Nova training jobs, built-in algorithms, or algorithms that you subscribe to on AWS Marketplace.
+ To collect NCCL metrics, your training image needs NCCL 2.28 or later and glibc 2.34 or later. Your training code must not load its own NCCL profiler plugin. If NCCL can't load the plugin that SageMaker AI provides, your training job continues to run, but without NCCL metrics.
+ If your execution role's policy limits `cloudwatch:PutMetricData` with a condition on `cloudwatch:namespace`, use `StringEqualsIfExists` instead of `StringEquals`. These metrics have no namespace, so they don't match a `StringEquals` condition.

## Choose metric groups and levels
<a name="training-detailed-observability-levels"></a>

The following table describes the members of `DetailedObservabilityConfig`.


**Members of `DetailedObservabilityConfig`**  

| Member | `MetricLevel` values | Requirement | 
| --- | --- | --- | 
| HostMetrics | DISABLED, BASIC, ADVANCED | Any instance type. | 
| DcgmMetrics | DISABLED, BASIC, ADVANCED | The instance type must have NVIDIA GPUs. | 
| NetworkMetrics | DISABLED, ENABLED | The instance type must support EFA. | 
| NcclMetrics | DISABLED, ENABLED | The instance type must have NVIDIA GPUs. Environment can't set NCCL\_PROFILER\_PLUGIN, NCCL\_INSPECTOR\_ENABLE, NCCL\_INSPECTOR\_PROM\_DUMP, NCCL\_INSPECTOR\_DUMP\_THREAD\_INTERVAL\_MICROSECONDS, or NCCL\_INSPECTOR\_DUMP\_DIR, which SageMaker AI sets for the plugin | 

**Note**  
`BASIC` and `ADVANCED` apply to GPU and host metrics. For GPUs, `BASIC` collects commonly used metrics such as utilization, memory, temperature, power, XID errors, and NVLink traffic. For hosts, it collects CPU, memory, and disk I/O metrics. `ADVANCED` adds more detailed metrics, such as ECC and NVLink error counters and SM activity for GPUs, and load, pressure, and process metrics for hosts. `ADVANCED` sends more data to CloudWatch. For the metrics at each level, see [OTel metrics reference for training jobs](training-detailed-observability-metrics.md). For how many instances the default CloudWatch quotas allow, see [CloudWatch quotas](training-detailed-observability.md#training-detailed-observability-quotas).

## Turn on detailed observability with the AWS CLI
<a name="training-detailed-observability-cli"></a>

To use `--detailed-observability-config`, you need AWS CLI version 2.44.0 or later. To check your version, run `aws --version`. To update the AWS CLI, see [Install or update to the latest version of the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) in the *AWS CLI User Guide*.

The following AWS CLI command creates a training job with all four metric groups turned on.

```bash
aws sagemaker create-training-job \
    --training-job-name {{my-training-job}} \
    --role-arn arn:aws:iam::111122223333:role/{{MySageMakerExecutionRole}} \
    --algorithm-specification TrainingImage={{training-image-uri}},TrainingInputMode=File \
    --resource-config InstanceType=ml.p5.48xlarge,InstanceCount=2,VolumeSizeInGB=100 \
    --output-data-config S3OutputPath=s3://{{amzn-s3-demo-bucket}}/output \
    --stopping-condition MaxRuntimeInSeconds=86400 \
    --detailed-observability-config '{
        "DcgmMetrics": {"MetricLevel": "BASIC"},
        "HostMetrics": {"MetricLevel": "BASIC"},
        "NetworkMetrics": {"MetricLevel": "ENABLED"},
        "NcclMetrics": {"MetricLevel": "ENABLED"}
    }'
```

Replace the following values:
+ {{my-training-job}}: a name for the training job
+ {{MySageMakerExecutionRole}}: your SageMaker AI execution role
+ {{training-image-uri}}: the URI of your training image
+ {{amzn-s3-demo-bucket}}: the S3 bucket for the model artifacts

## Turn on detailed observability with the SageMaker Python SDK
<a name="training-detailed-observability-sdk"></a>

To use `with_detailed_observability_config()`, you need SageMaker Python SDK version 3.33.0 or later. To check your version, run `pip show sagemaker`. To upgrade, run `pip install --upgrade sagemaker`.

Use `with_detailed_observability_config()` on a `ModelTrainer`. The method returns the trainer, so you can chain it after the constructor.

In the following example, replace the source directory, entry script, and base job name with your own values, and choose the framework version, Python version, instance type, and Region that you need. If the request fails, `train()` raises a `ClientError`, such as a `ValidationException` when the instance type doesn't support a metric group.

```python
from botocore.exceptions import ClientError
from sagemaker.core import image_uris
from sagemaker.train.model_trainer import ModelTrainer
from sagemaker.core.training.configs import (
    Compute,
    DcgmMetrics,
    DetailedObservabilityConfig,
    HostMetrics,
    NcclMetrics,
    NetworkMetrics,
    SourceCode,
)

training_image = image_uris.retrieve(
    framework="pytorch",
    region="us-west-2",
    version="2.10.0",
    py_version="py313",
    instance_type="ml.p5.48xlarge",
    image_scope="training",
)

model_trainer = ModelTrainer(
    training_image=training_image,
    source_code=SourceCode(source_dir="./source", entry_script="train.py"),
    compute=Compute(instance_type="ml.p5.48xlarge", instance_count=2),
    base_job_name="my-training-job",
).with_detailed_observability_config(
    DetailedObservabilityConfig(
        dcgm_metrics=DcgmMetrics(metric_level="BASIC"),
        host_metrics=HostMetrics(metric_level="BASIC"),
        nccl_metrics=NcclMetrics(metric_level="ENABLED"),
        network_metrics=NetworkMetrics(metric_level="ENABLED"),
    )
)

try:
    model_trainer.train()
except ClientError as error:
    print(f"{error.response['Error']['Code']}: {error.response['Error']['Message']}")
```

## Turn on detailed observability in the console
<a name="training-detailed-observability-console"></a>

1. Open the SageMaker AI console at [https://console.aws.amazon.com/sagemaker/](https://console.aws.amazon.com/sagemaker/).

1. In the navigation pane, choose **Training jobs**, and then choose **Create training job**.

1. On the **Create training job** page, choose the instance type.

1. In the **Observability** section, turn on **Enable training job observability**.

1. In the **Observability metrics** table, choose the metrics to collect. The table has a row for each metric group: **Host metrics**, **DCGM metrics**, **Network metrics**, and **NCCL metrics**.
   + The **Default metrics** column summarizes the metrics that are collected by default for each group that the instance type supports: CPU per core, memory, and storage for host metrics, and GPU utilization and temperature for DCGM metrics. Network metrics and NCCL metrics show **Advanced only**, because they have no default metrics.
   + (Optional) To collect more, select the check box in the **Advanced metrics** column, or choose **Select all advanced metrics**. The advanced metrics are the full node exporter suite, all NVIDIA GPU DCGM metrics, Elastic Fabric Adapter metrics, and NCCL collectives.

   The console turns off the metric groups that the instance type doesn't support, such as DCGM metrics on an instance type without NVIDIA GPUs.

   For an instance type with NVIDIA GPUs and EFA, the **Observability** section of the **Create training job** page looks like the following screenshot. **Enable training job observability** is turned on, and the **Observability metrics** table lists host, DCGM, network, and NCCL metrics. The default host and DCGM metrics are collected, and no advanced metrics are selected.  
![The Observability section showing Enable training job observability turned on and the default host and DCGM metrics selected.](https://docs.aws.amazon.com/sagemaker/latest/dg/images/training-detailed-observability/training-detailed-observability-create-job.png)

1. Finish creating the job.

After you create the job, the job's **Configuration** tab shows the metric groups under **Observability settings**.

## Check the configuration
<a name="training-detailed-observability-check"></a>

Run the following AWS CLI command, and replace {{my-training-job}} with the name of your job.

```bash
aws sagemaker describe-training-job \
    --training-job-name {{my-training-job}} \
    --query DetailedObservabilityConfig
```

The output is the configuration that you set:

```json
{
    "DcgmMetrics": {"MetricLevel": "BASIC"},
    "HostMetrics": {"MetricLevel": "BASIC"},
    "NcclMetrics": {"MetricLevel": "ENABLED"},
    "NetworkMetrics": {"MetricLevel": "ENABLED"}
}
```