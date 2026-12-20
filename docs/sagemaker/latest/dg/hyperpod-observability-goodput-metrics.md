

# Measuring training Goodput on SageMaker HyperPod

Large training jobs lose time to faults, restarts, checkpointing, and work that has to be redone after a failure. SageMaker HyperPod recovers from many of these failures automatically, but recovery alone doesn't tell you how much training time a failure cost, or which part of the recovery cost the most. Goodput metrics measure that lost time and break it down by cause, so that you can see whether your resiliency settings are working and decide what to change.

*Goodput* is the share of wall-clock time that a training job spends on training steps that count toward the final model, over a rolling 24-hour window. The SageMaker HyperPod observability add-on calculates Goodput and its components from training events. The SageMaker HyperPod training operator emits lifecycle and fault events, such as when a job starts, fails, and recovers. The SageMaker HyperPod Observability SDK emits events from inside your training process, such as training batches, checkpoints, and evaluation passes. The add-on publishes the resulting metrics to Amazon Managed Service for Prometheus or Amazon CloudWatch, and they appear in the **Training** dashboard in Amazon Managed Grafana.

The SDK has the following characteristics:
+ You add it to each training job. Jobs that run under the SageMaker HyperPod training operator but don't use the SDK still get the fault and restart metrics that the training operator provides, but not the full Goodput breakdown.
+ For PyTorch Lightning, it requires no changes to your training code. For other frameworks, you add a few lines to mark training batches and checkpoints.
+ It sends only training event metadata, such as event names, timestamps, step numbers, and the job name. It doesn't collect tensor data or model contents.

## Prerequisites
<a name="hyperpod-observability-goodput-metrics-prerequisites"></a>

Before you turn on Goodput metrics, make sure that you have the following:
+ A SageMaker HyperPod cluster orchestrated by Amazon EKS
+ The SageMaker HyperPod observability add-on, version `v1.2.0-eksbuild.6` or later, with training metrics set to `ADVANCED`
+ Training jobs that run under the SageMaker HyperPod training operator, as `HyperPodPyTorchJob` resources. For more information, see [Using the HyperPod training operator](sagemaker-eks-operator.md). The fault, restart, and recovery metrics depend on events from the training operator.
+ Python 3.11 or later in your training container

## Turn on Goodput metrics for a training job
<a name="hyperpod-observability-goodput-metrics-enable"></a>

The SDK is available on PyPI as `sagemaker-hyperpod-observability-sdk`. Install it in your training container with the `otlp` extra, which is required to send events to the add-on:

```
pip install 'sagemaker-hyperpod-observability-sdk[otlp]'
```

**To turn on Goodput metrics for a training job**

1. Create a file named `sagemaker-hyperpod-observability-sdk.json` that tells the SDK to send events to the observability add-on collector. The SDK reads this file from the working directory of the training process. The following example configuration sends events to the add-on collector over OTLP, and turns on auto-instrumentation for PyTorch Lightning:

   ```json
   {
     "exporters": ["otlp"],
     "frameworks": ["pytorch_lightning"],
     "auto_instrument": true,
     "otlp_config": {
       "endpoint": "hyperpod-otel-collector.hyperpod-observability:4317",
       "timeout": 30,
       "insecure": true
     }
   }
   ```

   If the SDK doesn't find this file, it writes events to standard output instead of sending them to the add-on, and no Goodput metrics appear.

1. Add the configuration file to your training job, for example from a ConfigMap, and start the training process from the directory that contains it.

1. Instrument your training code. Choose the option that matches your framework, as described in [Instrument your training code](#hyperpod-observability-goodput-metrics-instrument).

1. Set the following environment variables in the training container.


<table>
<thead>
  <tr><th>Variable</th><th>Required</th><th>Value</th></tr>
</thead>
<tbody>
  <tr><td><code>HYPERPOD_OBSERVABILITY_AUTO_INSTRUMENT</code></td><td>For auto-instrumentation</td><td><code>true</code></td></tr>
  <tr><td><code>JOB_NAME</code></td><td>Set by the SageMaker HyperPod training operator</td><td>The training operator sets this variable to the name of the <code>HyperPodPyTorchJob</code>, and you can't override it. The SDK uses it as the <code>job_name</code> dimension, so that SDK events and training operator events belong to the same job.</td></tr>
  <tr><td><code>NODE_NAME</code>, <code>POD_NAME</code>, <code>POD_NAMESPACE</code>, <code>POD_UID</code></td><td>Recommended</td><td>Values from the Kubernetes downward API (<code>spec.nodeName</code>, <code>metadata.name</code>, <code>metadata.namespace</code>, <code>metadata.uid</code>). The SDK adds them to each event as resource attributes.</td></tr>
</tbody>
</table>


The following example shows a two-node `HyperPodPyTorchJob` that uses PyTorch Lightning with auto-instrumentation. The training script and the SDK configuration file come from a ConfigMap named `training-files`. Replace `{{training-image}}` with your training container image.

```yaml
apiVersion: sagemaker.amazonaws.com/v1
kind: HyperPodPyTorchJob
metadata:
  name: llm-pretrain
spec:
  nprocPerNode: "8"
  replicaSpecs:
    - name: workers
      replicas: 2
      template:
        spec:
          volumes:
            - name: training-files
              configMap:
                name: training-files
          containers:
            - name: pytorch
              image: {{training-image}}
              command: ["/bin/bash", "-c"]
              args:
                - |
                  pip install 'sagemaker-hyperpod-observability-sdk[otlp]'
                  cd /app
                  hyperpodrun --nnodes=2 --nproc-per-node=8 /app/train.py
              resources:
                limits:
                  nvidia.com/gpu: 8
              volumeMounts:
                - name: training-files
                  mountPath: /app
              env:
                - name: HYPERPOD_OBSERVABILITY_AUTO_INSTRUMENT
                  value: "true"
                - name: NODE_NAME
                  valueFrom:
                    fieldRef:
                      fieldPath: spec.nodeName
                - name: POD_NAME
                  valueFrom:
                    fieldRef:
                      fieldPath: metadata.name
                - name: POD_NAMESPACE
                  valueFrom:
                    fieldRef:
                      fieldPath: metadata.namespace
                - name: POD_UID
                  valueFrom:
                    fieldRef:
                      fieldPath: metadata.uid
```

If you build your own training image, you can install the SDK and copy the configuration file into the image instead of installing it at startup.

**Note**  
The SDK sends events to the add-on collector through the cluster DNS name `hyperpod-otel-collector.hyperpod-observability`. If your training pods use `hostNetwork: true`, also set `dnsPolicy: ClusterFirstWithHostNet`. Otherwise, the name doesn't resolve, and no events arrive.

## Instrument your training code
<a name="hyperpod-observability-goodput-metrics-instrument"></a>

The SDK supports three ways to instrument a training job. The following table shows which events each option emits.


| Event | Description | PyTorch Lightning | Keras | Manual | 
| --- | --- | --- | --- | --- | 
| TRAINING\_START, TRAINING\_END | Training session lifecycle | Yes | Yes | Yes | 
| BATCH\_START, BATCH\_END | Training batch boundaries | Yes | Yes | Yes | 
| VALIDATION\_START, VALIDATION\_END | Evaluation phase boundaries | Yes | Yes | Yes | 
| CHECKPOINT\_SAVED | A checkpoint was saved | Yes | No | Yes | 
| CHECKPOINT\_START, CHECKPOINT\_SYNC\_END, CHECKPOINT\_ASYNC\_END | Synchronous and asynchronous checkpoint phases | No | No | Yes | 
| EXCEPTION\_DETECTED | Application-level exception | Yes | No | Yes | 

**Auto-instrumentation (PyTorch Lightning)** – Set `HYPERPOD_OBSERVABILITY_AUTO_INSTRUMENT` to `true` and include `pytorch_lightning` in `frameworks` in the configuration file. The SDK registers a Lightning callback automatically. You don't change your training code.

**Programmatic instrumentation (PyTorch Lightning and Keras)** – Create the instrumentor explicitly in your training script, as in the following Python example:

```python
from sagemaker_hyperpod_observability_sdk import AutoInstrumentor, Config
from sagemaker_hyperpod_observability_sdk.common.types import ExporterType

config = Config(exporters=[ExporterType.OTLP], auto_instrument=True)
instrumentor = AutoInstrumentor.create(config)
instrumentor.start()
```

**Manual instrumentation (PyTorch, XGBoost, JAX, and custom training loops)** – Emit events directly with the `ManualInstrumentor`. Pair each start event with its end event by passing the same `span_id`. The following Python example marks each training batch:

```python
import os

from sagemaker_hyperpod_observability_sdk.config.config_manager import ConfigManager
from sagemaker_hyperpod_observability_sdk.instrumentors.manual_instrumentor import ManualInstrumentor
from sagemaker_hyperpod_observability_sdk.utils.id_utils import generate_span_id

is_rank_zero = int(os.environ.get("RANK", "0")) == 0
instrumentor = ManualInstrumentor.create(config=ConfigManager.create()) if is_rank_zero else None

for step, batch in enumerate(loader):
    span_id = generate_span_id()
    if instrumentor:
        instrumentor.emit_event("BATCH_START", global_step=step, span_id=span_id)
    train_step(batch)
    if instrumentor:
        instrumentor.emit_event("BATCH_END", global_step=step, span_id=span_id)
```

Emit events only from the global rank 0 process, as in this example. Every rank runs the same steps, so events from other ranks would be counted more than once.

## Instrument checkpoints
<a name="hyperpod-observability-goodput-metrics-checkpoints"></a>

Checkpoint time is one of the Goodput components, and the SDK measures it only from the `CHECKPOINT_START`, `CHECKPOINT_SYNC_END`, and `CHECKPOINT_ASYNC_END` events. Lightning auto-instrumentation emits only `CHECKPOINT_SAVED`, which counts checkpoints but doesn't time them. To measure checkpoint time, emit the checkpoint events manually around your checkpoint code, with the same `span_id` for all three events, as in the following Python example:

```python
span_id = generate_span_id()
instrumentor.emit_event("CHECKPOINT_START", global_step=step, span_id=span_id)
state = snapshot_state_to_cpu(model, optimizer)      # synchronous phase
instrumentor.emit_event("CHECKPOINT_SYNC_END", global_step=step, span_id=span_id)
write_checkpoint_async(state, path)                  # asynchronous phase, for example in a thread
instrumentor.emit_event("CHECKPOINT_ASYNC_END", global_step=step, span_id=span_id)
```

Emit these events from the global rank 0 process only. If your checkpoints are fully synchronous, emit `CHECKPOINT_SYNC_END` when the checkpoint is written, and omit `CHECKPOINT_ASYNC_END`.

## Verify Goodput metrics
<a name="hyperpod-observability-goodput-metrics-verify"></a>

**To verify that Goodput metrics arrive**

1. Check that the training pods are running. Run `kubectl get pods`, and confirm that the status is `Running`.

1. Check the training container log. If you see training events printed as JSON objects (for example, `"event_name": "BATCH_START"`), the SDK is writing to standard output instead of sending to the add-on. Confirm that `sagemaker-hyperpod-observability-sdk.json` is in the working directory of the training process and that `exporters` includes `otlp`.

1. About 10 minutes after training starts, run a PromQL query for `training_batch_count` with your job name, for example `training_batch_count{job_name="llm-pretrain"}`. For metrics in CloudWatch, use Query Studio in the CloudWatch console. For metrics in Amazon Managed Service for Prometheus, use the **Explore** view of your Amazon Managed Grafana workspace.

If no metrics appear, check the following:
+ The job runs as a `HyperPodPyTorchJob`, so that the training operator emits lifecycle events for it.
+ The add-on's training metrics level is `ADVANCED`.
+ A `hyperpod-observability-node-collector` pod is running on the same node as the training pod, and its logs don't show export or permission errors.
+ The `hyperpod-observability-training-metrics-agent` pod is running, and its logs don't show access denied errors for `logs:StartQuery`. The key performance indicator (KPI) agent in the add-on reads training events from the cluster's CloudWatch Logs log group, so its role needs permission to query that log group.

## Goodput metrics reference
<a name="hyperpod-observability-goodput-metrics-reference"></a>

The KPI agent publishes the following metrics every 5 minutes for each training job. Each value covers the rolling 24-hour window that ends at the time of the data point. Time values are in milliseconds.


| Metric | Description | Requires the SDK | 
| --- | --- | --- | 
| training\_uptime\_percentage | The percentage of the window spent in training. | No | 
| training\_time\_ms | The total time spent in training. | No | 
| training\_fault\_count | The number of faults. | No | 
| training\_fault\_type\_count | The number of faults of each type. | No | 
| training\_fault\_recovery\_time\_ms | The time spent recovering from faults of each type. | No | 
| training\_auto\_restart\_count | The number of automatic restarts. | No | 
| training\_auto\_restart\_downtime\_ms | The time the job was down during automatic fault recovery. Shown as Fault Infra Recovery. | No | 
| training\_manual\_restart\_count | The number of manual restarts. | No | 
| training\_manual\_downtime\_ms | The time the job was down because of manual restarts. | No | 
| training\_manual\_downtime\_overhead\_ms | Manual downtime plus the training time of the steps lost to manual restarts. | No | 
| training\_batch\_count, training\_batch\_time\_ms | The number of completed training batches, and the time spent in them. | Yes | 
| training\_checkpoint\_count | The number of checkpoints. The source dimension is manual for timed checkpoints and auto for CHECKPOINT\_SAVED events. | Yes | 
| training\_checkpoint\_time\_ms | The total time spent in checkpoints, including synchronous and asynchronous phases. | Yes | 
| training\_checkpoint\_sync\_time\_ms, training\_checkpoint\_async\_time\_ms | The time spent in the synchronous and asynchronous checkpoint phases. Synchronous time is shown as Checkpoint Writing. | Yes | 
| training\_evaluation\_passes, training\_evaluation\_time\_ms | The number of evaluation passes, and the time spent in them. | Yes | 
| training\_lost\_step\_count | The number of training steps lost to faults. | Yes | 
| training\_reprocessing\_time\_ms | The training time of the steps that were lost to faults and had to be redone. Shown as Lost Steps (Faults). | Yes | 
| training\_fault\_detection\_time\_ms | The time between the last completed batch and the detection of a fault. | Yes | 
| training\_system\_restart\_time\_ms | The time to restart the training framework after a fault. Shown as Fault Framework Recovery. | Yes | 
| training\_manual\_lost\_steps\_time\_ms | The training time of the steps lost to manual restarts. | Yes | 

Each data point has the following dimensions.


| Dimension | Description | 
| --- | --- | 
| job\_name | The training job, from the JOB\_NAME variable that the training operator sets. | 
| window\_size | The length of the window, for example 24h. | 
| fault\_type | The fault type, for example WorkerCrash. Only on per-fault-type metrics. | 
| source | manual or auto. Only on training\_checkpoint\_count. | 

The **Goodput** panel in the **Training** dashboard calculates Goodput from these metrics as follows:

```
Goodput = (window − checkpoint writing − fault infra recovery − fault framework recovery − lost steps − manual downtime overhead)
          / (window − manual downtime overhead)
```

The following PromQL query returns the time that a job lost to steps that had to be redone after faults, in minutes. Replace `{{my-job}}` with the name of your `HyperPodPyTorchJob`.

```
training_reprocessing_time_ms{job_name="{{my-job}}", window_size="24h"} / 60000
```

Use the Goodput components to decide what to change:
+ **Lost Steps (Faults) is the largest component** – Each fault rolls the job back to its last checkpoint. Checkpoint more often, or use a recovery method that doesn't roll back, such as checkpointless training.
+ **Fault Infra Recovery is the largest component** – Replacing or rebooting faulty nodes takes most of the time. Check the **Node Health History** section of the **Cluster** dashboard for the nodes, Xid errors, and actions involved.
+ **Fault Framework Recovery is the largest component** – Restarting the job takes most of the time, for example because of container image pulls, data loader warm-up, or NCCL initialization.
+ **Manual Downtime is significant** – The team restarts jobs by hand. Check whether automatic recovery is turned on for the faults involved.

Goodput measures lost time, not slow steps. If a slow GPU or node slows every training step without causing a fault, Goodput doesn't change. To find a slow node or GPU, see [Monitoring NCCL communication in training jobs on SageMaker HyperPod clusters](hyperpod-observability-nccl-metrics.md).

## View Goodput metrics in Amazon Managed Grafana
<a name="hyperpod-observability-goodput-metrics-dashboard"></a>

When you set up the observability add-on in the SageMaker HyperPod console with an Amazon Managed Grafana workspace, the console installs the **Training** dashboard in the workspace. Choose your job in the **Task Name** dropdown at the top of the dashboard, and then expand the **Overall Training Health Metrics** row. All panels in this row cover the rolling 24-hour window.


| Panel | What it shows | 
| --- | --- | 
| Goodput | The percentage of the window that the job spent on productive training, after subtracting checkpoint writing, fault recovery, lost steps, and manual downtime. | 
| Goodput Trend | Goodput over time. Each sharp drop is a fault or restart, and each gradual rise is the window moving past it. Use it to track whether efficiency is improving or degrading. | 
| Checkpoint Writing | The time the job spent in the synchronous phase of checkpoints, when training is paused. | 
| Fault Infra Recovery | The time the job was down while the infrastructure recovered from faults, for example while a faulty node was rebooted or replaced. | 
| Fault Framework Recovery | The time the training framework took to restart after faults, for example to relaunch processes, initialize NCCL, and load the checkpoint. | 
| Lost Steps (Faults) | The training time of the steps that were completed after the last checkpoint, lost when a fault occurred, and then redone. | 
| Manual Downtime Overhead | The time lost to manual restarts: the downtime itself plus the training time of the steps that the restarts threw away. | 
| Goodput Components Trend | Each of the components above over time, so that you can see when each one grew and which one dominates. | 
| Fault Count | The number of faults in the window. | 
| Fault Count Trend | The number of faults over time. Each step up lines up with a drop in Goodput Trend. | 
| Manual Downtime | The time the job was down because it was restarted manually. | 
| Manual Lost Steps Time | The training time of the steps that were lost because of manual restarts. | 

## Turn off Goodput metrics
<a name="hyperpod-observability-goodput-metrics-disable"></a>

To stop the SDK from sending events for a job, remove `otlp` from `exporters`. This works for every instrumentation option. Make the change where the job gets its SDK configuration: in the configuration file, or in the `Config` object if your training script creates one, as in programmatic instrumentation. For PyTorch Lightning auto-instrumentation, you can instead set `HYPERPOD_OBSERVABILITY_AUTO_INSTRUMENT` to `false`. This setting doesn't stop events from programmatic or manual instrumentation. The training operator continues to emit lifecycle and fault events, so the metrics that don't require the SDK continue to appear.

## Considerations
<a name="hyperpod-observability-goodput-metrics-considerations"></a>
+ **Job name** – Metrics are grouped by job name. If you resubmit a job with the same name, the KPI agent treats the new run as a manual restart of the previous one within the 24-hour window. Use a new name for an unrelated run.
+ **Window** – Goodput covers a rolling 24-hour window. A fault stays visible in the metrics for 24 hours after it occurs, and then ages out.
+ **Multiple ranks** – When you instrument your code manually, emit events only from the global rank 0 process (for example, `if int(os.environ.get("RANK", "0")) == 0:`). Every rank runs the same steps, so events from rank 0 describe the whole job, and events from other ranks would be counted more than once.
+ **Training operator** – Fault, restart, and recovery metrics require jobs to run under the SageMaker HyperPod training operator.