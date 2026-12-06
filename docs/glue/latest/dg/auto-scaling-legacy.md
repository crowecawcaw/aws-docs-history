

# Using legacy auto scaling for AWS Glue

Legacy auto scaling is available for your AWS Glue ETL, interactive sessions, and streaming jobs with AWS Glue version 3.0 or later.

With legacy auto scaling enabled, you get the following benefits:
+ AWS Glue automatically adds and removes workers from the cluster depending on the parallelism at each stage or microbatch of the job run. 
+ It reduces the need for you to experiment and decide on the number of workers to assign for your AWS Glue ETL jobs.
+ With the given maximum number of workers, AWS Glue will choose the right size resources for the workload.
+ You can see how the size of the cluster changes during the job run by looking at CloudWatch metrics on the job run details page in AWS Glue Studio.

Legacy auto scaling for AWS Glue ETL and streaming jobs enables on-demand scaling-out and scaling-in of the computing resources of your AWS Glue jobs. On-demand scale-up helps you to only allocate the required computing resources initially on job run startup, and also to provision the required resources as per demand during the job. 

Legacy auto scaling also supports dynamic scale-in of the AWS Glue job resources over the course of a job. Over a job run, when more executors are requested by your Spark application, more workers will be added to the cluster. When the executor has been idle without active computation tasks, the executor and the corresponding worker will be removed.

For AWS Glue 6.0 and later Spark ETL jobs, we recommend the managed scaling profile instead of legacy auto scaling. For more information, see [Using the managed scaling profile for AWS Glue](scaling-profile.md). Use legacy auto scaling (`--enable-auto-scaling`) for earlier versions, for streaming and interactive session jobs, or for existing jobs that already use it.

Common scenarios where legacy auto scaling helps with cost and utilization for your Spark applications include: 
+  a Spark driver listing a large number of files in Amazon S3 or performing a load while executors are inactive 
+  Spark stages running with only a few executors due to over-provisioning 
+  data skews or uneven computation demand across Spark stages 

## Requirements
<a name="auto-scaling-requirements"></a>

Legacy auto scaling is only available for AWS Glue version 3.0 or later. To use legacy auto scaling, you can follow the [migration guide](https://docs.aws.amazon.com/glue/latest/dg/migrating-version-30.html) to migrate your existing jobs to AWS Glue version 3.0 or later or create new jobs with AWS Glue version 3.0 or later.

Legacy auto scaling is available for AWS Glue Spark (batch) jobs with the `G.1X`, `G.2X`, `G.4X`, `G.8X`, `G.12X`, `G.16X`, `R.1X`, `R.2X`, `R.4X`, and `R.8X` worker types. For streaming jobs, legacy auto scaling is available with the `G.1X`, `G.2X`, and `G.025X` worker types. Standard DPUs are not supported for legacy auto scaling.

On AWS Glue version 6.0 or later, legacy auto scaling is also available when these worker types run on the arm64 architecture using AWS Graviton workers. For AWS Glue Spark (batch) jobs, legacy auto scaling supports the `G.1X` through `G.16X` and `R.1X` through `R.8X` worker types on Graviton (for example, `G.1X.GRAVITON` and `R.1X.GRAVITON`). For streaming jobs, legacy auto scaling supports the `G.1X.GRAVITON` and `G.2X.GRAVITON` worker types. For more information, see [AWS Graviton (arm64) workers](worker-types.md#graviton-worker-types).

## Enabling legacy auto scaling in AWS Glue Studio
<a name="auto-scaling-enabling"></a>

On the **Job details** tab in AWS Glue Studio, choose the type as **Spark** or **Spark Streaming**, and **Glue version** as **Glue 3.0** or later. Then, a check box will appear below **Worker type**.
+ Select the **Automatically scale the number of workers** option.
+ Set the **Maximum number of workers** to define the maximum number of workers that can be vended to the job run.

![Enabling and configuring legacy auto scaling in AWS Glue Studio.](https://docs.aws.amazon.com/glue/latest/dg/images/auto-scaling-enable-studio.png)


## Enabling legacy auto scaling with the AWS CLI or SDK
<a name="auto-scaling-enabling-cli-sdk"></a>

To enable legacy auto scaling from the AWS CLI for your job run, run `start-job-run` with the following configuration:

```json
{
    "JobName": "<your job name>",
    "Arguments": {
        "--enable-auto-scaling": "true"
    },
    "WorkerType": "G.2X", // G.1X, G.2X, G.4X, G.8X, G.12X, G.16X, R.1X, R.2X, R.4X, and R.8X are supported for Auto Scaling Jobs
    "NumberOfWorkers": 20, // represents Maximum number of workers
    ...other job run configurations...
}
```

Once at ETL job run is finished, you can also call `get-job-run` to check the actual resource usage of the job run in DPU-seconds. Note: the new field **DPUSeconds** will only show up for your batch jobs on AWS Glue 4.0 or later enabled with legacy auto scaling. This field is not supported for streaming jobs.

```json
$ aws glue get-job-run --job-name your-job-name --run-id jr_xx --endpoint https://glue.us-east-1.amazonaws.com --region us-east-1
{
    "JobRun": {
        ...
        "GlueVersion": "3.0",
        "DPUSeconds": 386.0
    }
}
```

You can also configure job runs with legacy auto scaling using the [AWS Glue SDK](https://docs.aws.amazon.com/glue/latest/webapi/API_StartJobRun.html) with the same configuration.

## Enabling legacy auto scaling with Interactive sessions
<a name="auto-scaling-enabling-interactive-sessions"></a>

 To enable legacy auto scaling when building AWS Glue jobs with interactive sessions, see [Configuring AWS Glue interactive sessions](https://docs.aws.amazon.com/glue/latest/dg/interactive-sessions-magics.html). 

## Tips and considerations
<a name="auto-scaling-tips-and-considerations"></a>

 Tips and the considerations for fine-tuning AWS Glue legacy auto scaling: 
+  In case you do not have any idea on the initial value of the maximum number of the workers, you can start from the rough calculation explained in [ Estimate AWS Glue DPU ](https://docs.aws.amazon.com/whitepapers/latest/aws-glue-best-practices-build-performant-data-pipeline/building-a-cost-effective-data-pipeline.html) . You should not configure extremely large value in the maximum number of workers for very low volume data. 
+  AWS Glue legacy auto scaling configures `spark.sql.shuffle.partitions` and `spark.default.parallelism` based on the maximum number of DPU (calculated with the maximum number of workers and the worker type) configured on the job. In case you prefer the fixed value on those configurations, you can overwrite these parameters with the following job parameters: 
  +  **Key**: `--conf` 
  +  **Value**: `spark.sql.shuffle.partitions=200 --conf spark.default.parallelism=200` 
+  For streaming jobs, by default, AWS Glue does not auto scale within micro batches and it requires several micro batches to initiate auto scaling. In case you want to enable auto scaling within micro batches, provide `--auto-scale-within-microbatch`. For more information, see [ Job parameter reference ](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-glue-arguments.html#job-parameter-reference) . 

## Limitations
<a name="auto-scaling-limitations"></a>

AWS Glue streaming legacy auto scaling currently doesn't support a streaming DataFrame join with a static DataFrame created outside of `ForEachBatch`. A static DataFrame created inside the `ForEachBatch` will work as expected.

## Metrics and observability
<a name="auto-scaling-legacy-observability"></a>

You can monitor the executors that legacy auto scaling adds and removes, and check the resources that a run used. Use Amazon CloudWatch metrics, Amazon CloudWatch Logs, the Spark UI, and the job run DPU usage view. For more information, see [Monitoring and billing for auto scaling](auto-scaling-observability.md).