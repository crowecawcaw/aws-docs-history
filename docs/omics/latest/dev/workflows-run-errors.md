

# Run failure reasons

If a run fails, use the [GetRun](https://docs.aws.amazon.com/omics/latest/api/API_GetRun.html) API operation to retrieve the failure reason. 

For the order in which to read the run record, the failed task records, and the logs, see [Debugging a HealthOmics workflow run](workflows-run-debug.md).

Review the failure reason to help you troubleshoot why the run failed. The following table lists each failure reason along with a description of the error.


| Failure reason | Error description | 
| --- | --- | 
| `ALL_PROFILES_INSTANCE_RESERVATION_FAILED` | There isn't enough instance capacity for any of the accelerators you specified in the `omicsResourceFallbackOrder` directive. Consider increasing the resource wait time, or specify alternate accelerators or a CPU option in your fallback order. To learn more about resource fallback, see [Advanced resource configuration](advanced-resource-configuration.md). | 
| `ASSUME_ROLE_FAILED` | HealthOmics doesn't have permission to assume the role. Specify the HealthOmics principal in the trust relationship for the role. | 
| `CANNOT_START_CONTAINER_ERROR` | Unable to start workflow task: {{name}}, id: {{ID}} container using image: {{image name}}. Make sure that the image is valid and try again. | 
| `CANNOT_START_CONTAINER_SIZE_ERROR` | Unable to start workflow task: {{name}}, id: {{ID}} container using image: {{image name}}. Make sure that the image size is less than 45 GiB (95 GiB for a GPU instance) and try again. | 
| `ECR_IMAGE_NOT_FOUND` | Image not found at URI: {{uri}}. Make sure that the image tag or digest exists in the Amazon ECR repository, and try again. | 
| ECR\_PERMISSION\_ERROR | HealthOmics doesn't have permission to access the image URI. Confirm that the Amazon ECR private repository exists and has granted access to the HealthOmics service principal. | 
| `ECR_REPOSITORY_NOT_FOUND` | Amazon ECR repository not found for image URI: {{uri}}. Make sure that the repository exists and that the URI is correct, and try again. | 
| `EXPORT_FAILED` | The export failed. Check that the output bucket exists and the run role has write permission to the bucket. | 
| `FILE_SYSTEM_OUT_OF_SPACE` | The file system doesn't have enough space. Increase the file system size and run again. | 
| `IMAGE_VERIFICATION_FAILURE` | Unable to verify image {{image name}}. To correct the issue, try pulling the image and then push it to your ECR repository again. | 
| `IMPORT_FAILED` | The import failed. Check that the input file exists and the run role can access input. | 
| INACTIVE\_OMICS\_STORAGE\_RESOURCE  | The HealthOmics storage URI isn't in ACTIVE state. Activate the read set and try again. To learn more about activating read sets, see [Activating read sets in HealthOmics](activating-read-sets.md). | 
| INPUT\_URI\_NOT\_FOUND | The provided URI does not exist: {{uri}}. Check that the URI path exists and confirm that the role can access the object. | 
| `INSTANCE_RESERVATION_FAILED` | There isn't enough instance capacity to complete the workflow run. Wait and try the workflow run again. To learn more about instance reservation failed error mitigations, see [Mitigating INSTANCE\_RESERVATION\_FAILED errors](#workflows-mitigate-instance-reservation-failed). | 
| INVALID\_ECR\_IMAGE\_URI | The Amazon ECR image URI structure isn't valid. Provide a valid URI and try again. | 
| `INVALID_RUN_PARAMETERS` | For a run that you started with `parametersUri`, HealthOmics found a problem with the parameters file after **StartRun** returned. Check the `statusMessage` field of the run, fix the file, and start a new run. For more information, see [Troubleshoot parameters file errors](workflows-run-inputs.md#run-parameters-uri-errors). | 
| `INVALID_TASK_RESOURCE_VALUE` | The requested GPU, CPU, or memory is either too high for available compute capacity, or is less than the minimum value of 1 for task {{ID}}. | 
| `INVALID_URI_INPUT` | The URI structure isn't a valid {{uri}}. Check the URI structure and try again. | 
|  MODIFIED\_INPUT\_RESOURCE  | The provided URI {{uri}} was modified after the run started. Retry the run. | 
| `OUT_OF_MEMORY_ERROR` | The workflow task {{ID}} ran out of memory. Increase the memory value in the workflow definition and try the run again.  | 
| `RUN_TASK_FAILED` | The run failed because the task failed. To debug the task failure, use the **GetRunTask** API operation and the Amazon CloudWatch Logs stream. | 
| `RUN_TIMED_OUT` | Run timeout after {{number}} minutes. | 
|  SERVICE\_ERROR  | There was a transient error in the service. Try the workflow run again. | 
| TASK\_TIMED\_OUT | Task {{id}} timed out after {{number}} seconds. | 
| `UNSUPPORTED_INPUT_SIZE` | The total input size is too high. Decrease the input size and try again. | 
| `WORKFLOW_RUN_FAILED` | Workflow run failed. Review the CloudWatch Logs engine log stream: {{ID}} to debug the failure. | 
| `WORKFLOW_VER_VALIDATION_FAILED` | HealthOmics doesn't support requested Nextflow version: {{version}} --. The latest supported version is {{version}}. Modify your Nextflow version to a supported version and try again. | 
| `UNSUPPORTED_GPU_INSTANCE_TYPE` | The requested instance type is not supported in {{Region}}. Retry the run with a GPU instance type supported in this Region. Available instance types are {{GPU instance types}}. | 

## Mitigating INSTANCE\_RESERVATION\_FAILED errors
<a name="workflows-mitigate-instance-reservation-failed"></a>

GPU instances are on-demand resources that may not always be immediately available in your preferred Availability Zone or Region.

**What HealthOmics does automatically**

HealthOmics performs several optimizations on your behalf to maximize GPU acquisition success:
+ **Multi-AZ search**: HealthOmics checks multiple Availability Zones for GPU capacity, not just a single AZ.
+ **Automatic retries**: When a GPU is not immediately available, HealthOmics retries multiple times to acquire capacity as it becomes available.
+ **GPU retention across tasks**: When your workflow has sequential tasks that require a GPU, HealthOmics retains the GPU you already have for subsequent tasks rather than releasing it and re-requesting, ensuring successful completion of multi-step GPU workflows.

The following additional best practices can further improve your success rate when running GPU-accelerated workflows on HealthOmics:

1. **Use accelerator bundles to maximize flexibility**

   Instead of requesting a specific GPU instance type, use accelerator bundles that allow HealthOmics to select from multiple compatible GPU generations (for example, g4dn, g5, g6). The more GPU types your workflow can accept, the higher the probability of finding available capacity.

   To learn more, see [Task accelerators in a HealthOmics workflow definition](task-accelerators.md). For example:
   + `nvidia-t4-a10g-l4` draws from G4, G5, and G6 instance families
   + `nvidia-l4-a10g` draws from G5 and G6 instance families

1. **Use flexible accelerator selection**

   To choose the accelerator types yourself, list several accelerator types in `acceleratorType`, separated by commas, and set a vCPU and memory range with `omicsMaxCpu` and `omicsMaxMemory`. HealthOmics searches every matching instance type at the same time. To learn more, see [Flexible accelerator selection](flexible-accelerator-selection.md).

1. **Consider running your workflow in another AWS Region**

   GPU availability varies across AWS Regions. If your data residency requirements allow it, consider running GPU-intensive workflows in a different Region where capacity may be more readily available. To learn more about supported Regions, see [Service quotas and endpoints for AWS HealthOmics](https://docs.aws.amazon.com/general/latest/gr/healthomics-quotas.html).

1. **Configure resource fallback**

   For WDL and Nextflow workflows, you can use the `omicsResourceFallbackOrder` directive to define an ordered list of resource profiles (GPU or CPU) per task. If your preferred accelerator type is unavailable, HealthOmics automatically tries the next accelerator type or CPU instead of failing. You can also specify how long HealthOmics should search for a GPU. Use cases include:
   + **GPU to GPU fallback** — try your preferred accelerator first, then fall back to an alternative (for example, try `nvidia-l40s` first, then `nvidia-l4`).
   + **GPU to CPU fallback** — add a final CPU-only profile so the task completes even when no GPU capacity is available.

   If none of the profiles in your fallback order has capacity within its wait time, the run fails with `ALL_PROFILES_INSTANCE_RESERVATION_FAILED`. For WDL workflows, HealthOmics doesn't retry the task for this error. For Nextflow workflows, `errorStrategy` and `maxRetries` determine whether the task is retried, and a retry starts again from the first profile. Consider increasing the resource wait time, or specify alternate accelerators or a CPU option in your fallback order.

   To learn more, see [Advanced resource configuration](advanced-resource-configuration.md).

## Guidance for unresponsive runs
<a name="workflows-guidance-unresponsive-runs"></a>

When developing new workflows, runs or specific tasks could become "stuck" or "hang" if there are issues with your code, and tasks fail to exit processes properly. This can be challenging to troubleshoot and catch, as it is normal for tasks to run for extended periods. To prevent and identify unresponsive runs, follow the suggested best practices in the following sections.

**Best practices for preventing unresponsive runs**
+ Ensure you are closing all the files opened in your task code. Opening too many files can ocassionally lead to threading issues within the workflow engines.
+ Background processes created by a workflow task should exit when the task exits. However, if a background process does not exit cleanly, you must explicitly shut down that process in your task code.
+ Ensure your processes do not loop without exiting. This can cause an unresponsive run, and requires a change to your workflow definition code to resolve.
+ Provide appropriate memory and CPU allocation to your tasks. Analyze the [CloudWatch logs](https://docs.aws.amazon.com/omics/latest/dev/monitoring-cloudwatch-logs.html) or use the [Run Analyzer](workflows-run-optimize.md#workflows-run-analyzer) on successfully completed runs of your workflow to verify you have optimal compute allocation. Use the Run Analyzer `headroom` parameter to include additional headroom, ensuring processes have sufficient resources to complete. Include at least 5% headroom in allocated memory and CPU, to account for background operating system processes.
  + Additionally, increase the instance bandwidth size if the instance requires a higher throughput. Amazon EC2 instances with fewer than 16 vCPUs (size 4xl and smaller) can experience throughput bursting. For more information on Amazon EC2 instance throughput, see [Amazon EC2 available instance bandwidth](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-network-bandwidth.html#available-instance-bandwidth).
+ Ensure you are using the correct file system size for your runs. For unresponsive runs that are using static run storage, consider increasing the static run storage allocation to enable higher IO throughput and storage capacity on the file system. Analyze the run manifest to see the maximum file system storage, use the Run Analyzer to determine if the file system allocation needs to be increased.

**Best practices for catching unresponsive runs**
+ When developing new workflows, use a run group with the max run time limit set to catch runaway code. For instance, if a run should take 1 hour to complete, place it in a run group that times out after 2 or 3 hours (or a different time period based on your use case) to catch run-away jobs. Also, apply a buffer to account for variance in processing times.
+ Set up a series of run groups with different maximum runtime limits. For instance, you could assign short runs to a run group that terminates the runs after a few hours, and a long runs group that terminates runs after a few days, based on your expected workflow duration.
+ HealthOmics has a default maximum run duration service limit of 604,800 Seconds, or 7 days, which is adjustable through a request in the quotas tool. Only request a service limit increase of this quota if you have runs that approach a week in duration. If you have a mix of short and long runs and are not using run groups, consider putting the long-running runs in a separate account with a higher maximum run duration service limit.
+ Inspect the [CloudWatch logs](https://docs.aws.amazon.com/omics/latest/dev/monitoring-cloudwatch-logs.html) for tasks that you suspect could be unresponsive. If a task normally outputs regular log statements and has not done so for an extended period, the task is likely stuck or frozen.

**What to do if you encounter an unresponsive run**
+ Cancel the run to avoid incurring additional costs.
+ Inspect the [task logs](https://docs.aws.amazon.com/omics/latest/dev/monitoring-cloudwatch-logs.html#cloudwatch-logs) to check if any processes failed to exit correctly.
+ Inspect the [engine logs](https://docs.aws.amazon.com/omics/latest/dev/monitoring-cloudwatch-logs.html#cloudwatch-logs) to identify any abnormal engine behaviors.
+ Compare the task and engine logs from the unresponsive run to those of identical, successfully completed runs. This can help identify any differences that may have caused the unresponsive behavior.
+ If you are unable to determine the root cause, raise a [support case](https://docs.aws.amazon.com/awssupport/latest/user/case-management.html#creating-a-support-case) and include the following:
  + ARN of the stuck run and ARN of an identical run that completed successfully.
  + Engine logs (available once the run has been cancelled or fails)
  + Task logs for the unresponsive task. We don't require task logs for all tasks in the workflow to troubleshoot.