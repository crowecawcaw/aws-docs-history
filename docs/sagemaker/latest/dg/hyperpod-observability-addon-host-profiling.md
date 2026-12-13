

# Host profiling with the SageMaker HyperPod observability add-on

With host profiling, the observability add-on samples the CPU stack traces of the processes on the nodes of your cluster and sends the profiles to Amazon CloudWatch. Even when you send metrics to Amazon Managed Service for Prometheus, the add-on sends profiles to Amazon CloudWatch. Use the profiles to find which functions use the most CPU time in your jobs. For example, you can find a data loader that slows down training. You don't need to change your code or restart your jobs.

**Note**  
The add-on stores the profiles in Amazon CloudWatch Profiles, which is in preview and might change.

## Requirements
<a name="hyperpod-observability-addon-host-profiling-requirements"></a>

Host profiling has the following requirements:
+ **Add-on version** – Host profiling is available in add-on version `v1.4.0-eksbuild.1` and later.
+ **Permissions** – The add-on role needs the `cloudwatch:PutProfileRecords` action. For more information, see [Permissions for the observability add-on role](hyperpod-observability-addon-setup.md#hyperpod-observability-addon-setup-permissions).

## How host profiling works
<a name="hyperpod-observability-addon-host-profiling-how-it-works"></a>

When you turn on host profiling, the add-on runs an extended Berkeley Packet Filter (eBPF) profiler in the node collector pod on each node. The profiler samples every process on its node 20 times each second and sends the profiles to Amazon CloudWatch every 60 seconds.

Host profiling has the following characteristics:
+ Host profiling samples only code that runs on the CPU. It doesn't profile code that runs on the GPU.
+ Host profiling is a cluster-wide setting. The add-on doesn't profile the nodes in restricted instance groups.
+ On each node, the profiler typically uses a few hundredths of a CPU core.

The following table shows how the add-on changes the node collector pod when you turn on host profiling.


| Setting | Change | 
| --- | --- | 
| Host access | The pod uses the host process ID namespace (hostPID) and has read-only access to /sys on the host. | 
| Linux capabilities | The add-on adds the Linux capabilities BPF, PERFMON, SYS\_PTRACE, SYSLOG, DAC\_READ\_SEARCH, CHECKPOINT\_RESTORE, and SYS\_RESOURCE to the pod. The pod runs as the root user, but it isn't a privileged pod, and it can't escalate privileges. | 
| Memory limit | The add-on adds 512 MiB to the memory limit. With the default configuration values, the limit goes from 1 GiB to 1.5 GiB. If you set a memory limit in collectorResources.nodeCollector, the add-on uses your value unchanged. It doesn't add the extra 512 MiB, so increase your value by about 512 MiB. | 

## Profile attributes
<a name="hyperpod-observability-addon-host-profiling-attributes"></a>

Each profile has the following attributes. Use them to find the profiles of a job or a node.


| Attribute | Description | 
| --- | --- | 
| service.name | The name of the job that the process belongs to. The add-on checks the following pod labels. If a pod has more than one of these labels, the add-on uses the label that appears last in this list:<br />1.  `batch.kubernetes.io/job-name` <br />2.  `jobset.sigs.k8s.io/jobset-name` <br />3.  `training.kubeflow.org/job-name` <br />4.  `HPJob` <br />For a process that doesn't belong to a job, the value is `host-system`. | 
| host.name | The name of the node. | 

## Turn host profiling on or off
<a name="hyperpod-observability-addon-host-profiling-turn-on"></a>

Host profiling is off by default. To turn it on when you install the add-on, select **Enable host profiling** on the SageMaker AI console, or set `profilesProvider.hostProfiling.enabled` to `true` in the add-on configuration values. For more information, see [Setting up the SageMaker HyperPod observability add-on](hyperpod-observability-addon-setup.md).

For an installed add-on, use one of the following procedures.

**To turn host profiling on or off on the SageMaker AI console**

1. Open the Amazon SageMaker AI console at [https://console.aws.amazon.com/sagemaker/](https://console.aws.amazon.com/sagemaker/).

1. In the navigation pane, choose **HyperPod clusters**, and then choose the name of your cluster.

1. On the cluster details page, choose the **Add-ons** tab.

1. On the **Amazon SageMaker HyperPod observability** card, choose **Actions**, and then choose **Edit**.

1. Under **Host profiling**, select **Enable host profiling** to turn on host profiling, or clear it to turn off host profiling.

1. Choose **Save changes**.

The `aws eks update-addon` command replaces the whole configuration of the add-on, so keep all the other keys of your current configuration values.

**To turn host profiling on or off with the AWS CLI**

1. Save the current configuration values of the add-on in a file. Replace {{my-eks-cluster}} with the name of your Amazon EKS cluster.

   ```
   aws eks describe-addon \
       --cluster-name {{my-eks-cluster}} \
       --addon-name amazon-sagemaker-hyperpod-observability \
       --query addon.configurationValues \
       --output text > config.json
   ```

   If the file contains `None`, replace its content with `{}`.

1. In `config.json`, add or change the `profilesProvider` key as in the following example. Set `enabled` to `true` to turn on host profiling, or to `false` to turn it off. Keep the other keys of the file. If your configuration values are in YAML, add the same key in YAML.

   ```json
   {
       "profilesProvider": {
           "hostProfiling": {
               "enabled": true
           }
       }
   }
   ```

1. Update the add-on with the file.

   ```
   aws eks update-addon \
       --cluster-name {{my-eks-cluster}} \
       --addon-name amazon-sagemaker-hyperpod-observability \
       --configuration-values file://config.json
   ```

   The add-on applies the change in about a minute.

You can also turn on host profiling from SageMaker HyperPod Insights on the Amazon CloudWatch console. Your IAM identity needs permission to perform the `eks:DescribeAddon`, `eks:DescribeAddonConfiguration`, `eks:UpdateAddon`, and `eks:DescribeUpdate` actions.

**Important**  
When you start profiling from SageMaker HyperPod Insights, you turn on host profiling for the whole cluster, not only for that job. Host profiling stays on after the profiling run ends, and you might keep incurring CloudWatch charges until you turn it off. You can't turn it off from SageMaker HyperPod Insights. To turn it off, use the SageMaker AI console or the AWS CLI.  
For more information about the charges for the profiles that the add-on sends, see [Costs, quotas, and availability](#hyperpod-observability-addon-host-profiling-costs).

**Note**  
The **Workload** tab lists only Kubeflow training jobs, such as `PyTorchJob`, and jobs that you run with the SageMaker HyperPod training operator. To profile another workload, such as a Kubernetes `Job`, turn on host profiling on the SageMaker AI console, and view the profiles in CloudWatch Profiles.

**To turn on host profiling from SageMaker HyperPod Insights**

1. On the CloudWatch console, in the navigation pane, choose **Infrastructure Monitoring**, and then choose **SageMaker Insights**.

1. Choose **Show filters**. For **Dashboard view**, choose **HyperPod insights**. For **HyperPod cluster name**, choose your cluster.

1. On the **Workload** tab, select a job. A new job can take a few minutes to appear in the list. Then choose **Profile CPU (eBPF)**.

1. Choose **Start profiling**.

When the run starts, SageMaker HyperPod Insights opens the **Profiling** tab, which lists the run with the status **Running**.

## View host profiles
<a name="hyperpod-observability-addon-host-profiling-view"></a>

**To view the flame graph of a job**

1. Open the [Profiles page of the CloudWatch console](https://console.aws.amazon.com/cloudwatch/home#profiling).

1. In the navigation bar at the top, choose the AWS Region of your cluster.

1. For **Service**, choose the name of your job. To see the processes that don't belong to a job, choose `host-system`.

1. For **Profile type**, choose `process_cpu`.

1. At the top of the page, choose a time range when the job ran.

1. Choose **Run**.

The page shows a chart of the CPU cores that the job used over time and the flame graph of the job. The following image shows the flame graph of a ResNet-50 training job named `resnet-train`. The graph has the following structure, from the top down. The percentages are approximate shares of the job's CPU time.
+ The top bar, `total`, is 100%. Below it, the Python interpreter start-up functions lead to `main`, the training script, at about 90%. The narrow bars next to `main` use little CPU time.
+ Below `main`, on the left, the training step (`GradScaler.step`) is about 25%. Almost all of it is `cudaStreamSynchronize`, where the training loop waits for the GPU.
+ Below `main`, on the right, the data loader workers (`_worker_loop`) are about 65%. Within them, the image transforms (`Compose.__call__`) are about 45%, and the JPEG decoding (`ImagingJpegDecode`) is about 10%.

In this example, the data loader workers use more than twice as much CPU time as the training step, and the image transforms use the most CPU time.

![Flame graph of the resnet-train job: the training step waits on the GPU while data loader workers decode JPEG images.](https://docs.aws.amazon.com/sagemaker/latest/dg/images/hyperpod-host-profiling-resnet-train-flamegraph.png)


To read the flame graph, use the following guidelines:
+ Each bar is a function. The width of a bar shows the share of CPU time that the function and the functions that it called used. The bars below a bar are the functions that it called, so the top bar, `total`, contains all the samples.
+ Self time is the CPU time that a function itself used, not counting the functions that it called. The color of a bar shows the self time of its function, and the legend below the flame graph lists the self time that each color represents. The legend labels four self-time ranges: 10% or more, 3% or more, 0.5% or more, and less than 0.5%. To see the exact self time of each function, choose the **Top Functions** tab. A wide bar with a high self time is usually a good place to start.
+ To find a function, enter its name in **Search frames**.
+ A native function from a library without symbols shows as the name of the library and an offset, such as `libpython3.12.so.1.0+0x1a2b3c`. The names of Python functions aren't affected.
+ To see the samples of one node, in the **Label** row, choose `host.name` for **Label name** and the node for **Label value**, and then choose **Run**.

For more information about filtering profiles by labels, or about comparing two time ranges or two sets of labels, see [Query profile data in the CloudWatch console](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Profiles-query.html#CloudWatch-Profiles-query-console) in the *Amazon CloudWatch User Guide*. For more information about how profiles, samples, and profile types work, see [Profiles overview](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Profiles-overview.html).

## Costs, quotas, and availability
<a name="hyperpod-observability-addon-host-profiling-costs"></a>

Consider the following costs, quotas, and Regional availability when you use host profiling.

Costs  
You might incur CloudWatch charges for the host profiles that the add-on sends. For more information, see [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/).

Quotas  
Each node sends its profiles to Amazon CloudWatch every 60 seconds, so your CloudWatch quotas limit how many nodes you can profile in each AWS account and AWS Region. For more information, see [CloudWatch service quotas](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_limits.html) in the *Amazon CloudWatch User Guide*.

AWS Regions  
Host profiling is available in the AWS Regions where both the observability add-on and CloudWatch Profiles are available.