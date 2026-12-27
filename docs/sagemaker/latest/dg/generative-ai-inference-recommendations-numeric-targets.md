

# Set a numeric performance target for a recommendation job

 Use a numeric performance target when you already know the number that your deployment must meet, and you want the lowest-cost configuration that meets it. For example, your chat application has a latency SLA, your batch pipeline needs a minimum throughput, or your team has a cost ceiling for each million tokens. 

 Without a target, a recommendation job ranks the configurations that it measures in one direction (lowest latency, highest throughput, or lowest cost), and you read the results to find one that meets your number. With a target, the job does that for you. It checks every configuration that it measures against your number, and returns the configurations that meet it first, lowest cost first. If none meets it, the job returns the nearest configurations and how far each one missed. Each recommendation reports whether it met your target (`MET` or `NOT_MET`) and the values that the job measured. 

 Examples of a target: 
+  A p90 time to first token (TTFT) of at most 300 milliseconds, with the deployment sized for 32 concurrent requests. 
+  At least 20 requests per second for the whole deployment. 
+  At most $0.50 per million output tokens. 

 If you don't have a hard number yet, or you want to see the trade-offs before you choose one, start with a recommendation job without a target. It measures fewer configurations, so it finishes sooner. For more information, see [Get generative AI inference deployment recommendations](generative-ai-inference-recommendations-get-started.md). 

 A numeric target is the [PerformanceTarget](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_AIRecommendationPerformanceTarget.html) of a recommendation job, with a `Target` value added to its [Constraint](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_AIRecommendationConstraint.html). The rest of the request (model source, output location, workload configuration, and role) doesn't change. Numeric targets apply to recommendations for SageMaker AI managed inference endpoints. 

**Note**  
Numeric targets are available through the API, AWS CLI, and AWS SDKs. Use the AWS SDK for Python (Boto3) and botocore version 1.45.2 or later, the AWS CLI v2 version 2.44.2 or later, or the latest version of another AWS SDK. An earlier version can't send `Target` (the AWS CLI and Boto3 reject it as an unknown parameter) and drops `TargetEvaluations`, `EstimatedCost`, and `RoutingConfig` from the response without an error. Studio and the SageMaker Python SDK don't offer numeric targets. A numeric target applies to a recommendation job, before you deploy. To find the highest concurrency that an existing endpoint serves under an SLA, use a benchmark job with a find-max-concurrency search instead. For more information, see [Find the maximum concurrency an endpoint can serve under an SLA](generative-ai-inference-recommendations-concurrency-search.md).

## How it works
<a name="generative-ai-inference-recommendations-numeric-targets-how-it-works"></a>

 **Example.** Your chat application must return its first token within 300 milliseconds for 9 of every 10 requests (p90), with 32 users sending requests at the same time. You'd deploy on ml.g6.12xlarge, ml.g6e.2xlarge, or ml.g6e.12xlarge. You set a target of `ttft-ms`, `p90`, `300`, and a workload configuration with a concurrency of 32, with `OptimizeModel` set to `false` so that every layout is measured (see [Step 5: Decide whether to optimize the model](#generative-ai-inference-recommendations-numeric-targets-optimize-model)). The job benchmarks each layout of your model that fits on those three instance types at 32 concurrent requests, marks each one `MET` or `NOT_MET` against 300 milliseconds, and returns the lowest-cost configuration that met it first. The same example runs through the rest of this topic. 

 The steps are as follows. 

1.  **You set one target.** In [PerformanceTarget.Constraints](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_AIRecommendationPerformanceTarget.html), set one constraint with a `Metric`, a `Target` and, for a latency metric, a `Stat`. State the load that the deployment must carry as `concurrency` in the workload configuration. 

1.  **You name up to three instance types** in [ComputeSpec.InstanceTypes](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_AIRecommendationComputeSpec.html). Optionally, cap the accelerator devices that a deployment on each instance type uses, with [ComputeSpec.ResourceLimits](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_AIRecommendationResourceLimits.html). 

1.  **The job measures configurations.** A configuration is an instance type plus a tensor-parallel layout: the number of accelerator devices that one copy of the model uses. The job measures each layout that fits your model at the concurrency levels that your workload configuration sets, and judges each measurement against your target. If `OptimizeModel` is `true` (the default) and your target is on a latency metric, the job measures one layout for each instance type instead, and tunes it. A latency target is judged on one model copy; a throughput or cost target on the whole deployment. 

1.  **The job ranks the results.** Configurations that meet the target come first, lowest cost first. If none meets it, the nearest configuration comes first, followed by the other configurations that the job could evaluate (see [The frontier: when no configuration meets the target](#generative-ai-inference-recommendations-numeric-targets-the-frontier-when-no-configuration-meets-the-target)). 

## Prerequisites
<a name="generative-ai-inference-recommendations-numeric-targets-prerequisites"></a>

 In addition to the prerequisites for a recommendation job ([Prerequisites](generative-ai-inference-recommendations-get-started.md#generative-ai-inference-recommendations-get-started-prereqs)), you need the following: 
+  A workload configuration that describes your traffic: prompt and output lengths and, optionally, the load that the deployment must carry. For more information, see [Set up a workload configuration for generative AI inference recommendations](generative-ai-inference-recommendations-workload-config.md). 
+  Up to three instance types to compare, or none to let the job choose (see [Step 3: Name the instance types](#generative-ai-inference-recommendations-numeric-targets-instance-types)). If you use capacity reservations, their instance types count toward the three. 

 A numeric target doesn't need any IAM permissions beyond the ones that a recommendation job already needs. 

## Requirements and restrictions
<a name="generative-ai-inference-recommendations-numeric-targets-requirements-and-restrictions"></a>

 A numeric target answers one question: which configuration is the cheapest one that meets this number, at this load? The following rules keep that answer clear and keep the job's run time and cost bounded. Where a rule isn't self-explanatory, it says why. 
+  **One target for each job.** `PerformanceTarget.Constraints` takes exactly one constraint, with a `Target`. For now, a job takes one target. To compare several targets, run one job for each. 
+  **Availability for your account.** On an account where numeric targets aren't available yet, a job with a single `ttft-ms`, `throughput`, or `cost` constraint that has a `Target` and a `Stat` runs as before: the target is ignored and the job returns no `TargetEvaluations`. Other numeric requests are refused with the error in [Errors for numeric targets](#generative-ai-inference-recommendations-numeric-targets-errors). 
+  **Which metrics take a target.** `ttft-ms`, `request-latency-ms`, `requests-per-second`, and `cost-per-million-tokens` take a `Target`, and the last three require one. `throughput` and `cost` don't take a `Target`: for a throughput floor use `requests-per-second`, and for a cost ceiling use `cost-per-million-tokens`. 
+  **The load isn't a constraint.** The `concurrency` value isn't a constraint metric. State the load in the workload configuration instead (see [Step 1: Describe your traffic and the load to carry](#generative-ai-inference-recommendations-numeric-targets-describe-traffic)). 
+  **Statistics.** Latency targets take `p50` (the default) or `p90`. `p99` isn't supported for numeric targets, because judging a p99 reliably takes many more requests than a benchmark runs. The other metrics take no statistic. 
+  **Target value.** `Target` must be a positive number, at most 1,000,000,000. 
+  **Up to three instance types, including reservations.** Every recommendation job takes up to three instance types, each named once (see [Name the instance types to compare](generative-ai-inference-recommendations-limits.md#generative-ai-inference-recommendations-limits-instance-types)). With a numeric target, the limit of three also covers the instance types of the capacity reservations that the job uses, because every one of them is benchmarked in full. 
+  **Where numeric targets apply.** Numeric targets apply to recommendations for SageMaker AI managed inference endpoints, for a base model. They aren't supported for a job that recommends an adapter (`AdapterSource`), or for a job that doesn't run on SageMaker AI-managed capacity (jobs that use capacity reservations do run on SageMaker AI-managed capacity). In such a job, a single constraint with a `Target` on `ttft-ms`, `throughput`, or `cost` is accepted, but the job ignores the `Target` and ranks recommendations as it would without one. In such a job, `Stat` is required whenever you set `Target`. A `Target` on `request-latency-ms`, `requests-per-second`, or `cost-per-million-tokens` is rejected when you create the job. 
+  **Requests-per-second targets with model optimization.** If you set a `requests-per-second` target and leave `OptimizeModel` set to `true`, create the workload configuration with a `DatasetConfig`. Otherwise, set `OptimizeModel` to `false`. 
+  **Request count.** If you set `request_count` in the workload configuration, it must be at least 20 for a `p50` target and at least 100 for a `p90` target, as well as meeting the load rules that apply to every recommendation job (see [Set the load for a recommendation job](generative-ai-inference-recommendations-workload-config.md#generative-ai-inference-recommendations-workload-config-load)). Below these counts, the measured statistic isn't stable enough to judge against your number. 
+  **Pricing.** Cost targets and the ranking use the public On-Demand SageMaker AI real-time hosting price from the AWS Price List when the job runs, so that every configuration is compared at the same public price. [EstimatedCost](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_AIRecommendationEstimatedCost.html) is an estimate, not a bill. For current prices, see [Amazon SageMaker AI pricing on the AWS website](https://aws.amazon.com/sagemaker/pricing/). If an instance type that you name has no public hosting price in your Region, a cost target is rejected (see [Errors for numeric targets](#generative-ai-inference-recommendations-numeric-targets-errors)); with any other target, that instance type is still measured, and its recommendations have no `EstimatedCost`. 
+  **Rounding.** `TargetEvaluations` shows `Value` to four decimal places. Whether the target is met is decided on the unrounded value, so a `Value` that reads the same as the `Target` can be `NOT_MET`. 
+  **Run time.** A job that measures every layout on up to three instance types runs more benchmarks than a job without a target, so it takes longer. The benchmark endpoints run in your account, so they're billed to you and count against your SageMaker AI endpoint quotas. 

## Set a numeric target
<a name="generative-ai-inference-recommendations-numeric-targets-set-a-numeric-target"></a>

### Supported metrics
<a name="generative-ai-inference-recommendations-numeric-targets-supported-metrics"></a>


|  Metric  |  What it measures  |  Unit  |  The target is  |  Statistic  | 
| --- | --- | --- | --- | --- | 
|  ttft-ms  |  Time to first token, on one model copy  |  Milliseconds  |  A ceiling (at most)  |  p50 (default) or p90  | 
|  request-latency-ms  |  End-to-end request latency, from sending a request to receiving its last output token, on one model copy  |  Milliseconds  |  A ceiling (at most)  |  p50 (default) or p90  | 
|  requests-per-second  |  Requests completed per second by the whole deployment  |  Requests per second  |  A floor (at least)  |  None  | 
|  cost-per-million-tokens  |  Cost of one million output tokens for the whole deployment, at public on-demand prices  |  USD  |  A ceiling (at most)  |  None  | 

 A `request-latency-ms` target depends on how many tokens each request generates, so set the workload's output length to what you see in production. 

### Step 1: Describe your traffic and the load to carry
<a name="generative-ai-inference-recommendations-numeric-targets-describe-traffic"></a>

 The workload configuration tells the job what a request looks like (how many tokens in, how many out) and, if you know it, how many requests the deployment must handle at the same time. That number is `concurrency`. When you state it, every recommendation that meets your target is a deployment sized to carry it, and those recommendations are ranked by what the deployment costs per hour. 

 The load parameters (`concurrency`, `concurrency_min`, `concurrency_max`, and `request_count`) apply to every recommendation job. For what each one means, see [Set the load for a recommendation job](generative-ai-inference-recommendations-workload-config.md#generative-ai-inference-recommendations-workload-config-load). With a numeric target, stating the load also sets how recommendations are ranked: by price per hour when you state it, and by cost per million output tokens when you don't. A target also raises the minimum `request_count` (see [Requirements and restrictions](#generative-ai-inference-recommendations-numeric-targets-requirements-and-restrictions)). 

 **Example.** Chat traffic of about 512 input tokens and 256 output tokens, which must be served at 32 concurrent requests. 

 The following Python (boto3) example creates the workload configuration: 

```python
import json
import boto3

client = boto3.client("sagemaker", region_name="us-west-2")

client.create_ai_workload_config(
    AIWorkloadConfigName="chat-512-256-c32",
    AIWorkloadConfigs={
        "WorkloadSpec": {
            "Inline": json.dumps({
                "benchmark": {"type": "aiperf"},
                "parameters": {
                    "prompt_input_tokens_mean": 512,
                    "prompt_input_tokens_stddev": 50,
                    "output_tokens_mean": 256,
                    "output_tokens_stddev": 30,
                    "concurrency": 32,
                },
            })
        }
    },
)
```

 The following AWS CLI command creates the same workload configuration: 

```bash
aws sagemaker create-ai-workload-config \
  --ai-workload-config-name "chat-512-256-c32" \
  --ai-workload-configs '{"WorkloadSpec": {"Inline": "{\"benchmark\": {\"type\": \"aiperf\"}, \"parameters\": {\"prompt_input_tokens_mean\": 512, \"prompt_input_tokens_stddev\": 50, \"output_tokens_mean\": 256, \"output_tokens_stddev\": 30, \"concurrency\": 32}}"}}' \
  --region us-west-2
```

### Step 2: Choose the target
<a name="generative-ai-inference-recommendations-numeric-targets-choose-target"></a>

 Pick the one metric you care most about and the value it must not cross. Everything else is ranked by cost. 

The following table shows the constraint for some common goals.


|  Goal  |  Constraint  | 
| --- | --- | 
|  A p90 time to first token of at most 300 ms  |  {"Metric": "ttft-ms", "Stat": "p90", "Target": 300}  | 
|  A median end-to-end latency of at most 5 seconds  |  {"Metric": "request-latency-ms", "Stat": "p50", "Target": 5000}  | 
|  At least 20 requests per second for the whole deployment  |  {"Metric": "requests-per-second", "Target": 20}  | 
|  At most $0.50 per million output tokens  |  {"Metric": "cost-per-million-tokens", "Target": 0.5}  | 

 **Why latency is judged on one copy:** a recommendation can be several model copies. Each copy keeps the latency that the job measured only when requests are spread evenly across copies. So the recommendation includes the routing to use, `DeploymentConfiguration.RoutingConfig`. For how to apply it when you deploy, see [Deploy a generative AI inference recommendation](generative-ai-inference-recommendations-deploy.md). 

 A `requests-per-second` or `cost-per-million-tokens` target is judged on the whole deployment: at the load that you stated or, if you didn't state one or the deployment carries less than it, at the deployment's full capacity. 

### Step 3: Name the instance types
<a name="generative-ai-inference-recommendations-numeric-targets-instance-types"></a>

 List up to three instance types you'd be willing to deploy on, each once. The job measures every layout that fits on each, except with a latency target and `OptimizeModel` set to `true` (the default), where it measures one layout on each (see [Step 5: Decide whether to optimize the model](#generative-ai-inference-recommendations-numeric-targets-optimize-model)). 


|  How you choose  |  What the job does  | 
| --- | --- | 
|  Name one to three instance types in ComputeSpec.InstanceTypes (recommended)  |  Measures configurations on each instance type that you name. Name each instance type once; a repeated instance type is rejected.  | 
|  Use capacity reservations in ComputeSpec.CapacityReservationConfig  |  Treats the instance types of the reservations as named. If the reservations resolve to more than three instance types, the job fails when it starts, before it uses any capacity. To avoid this, name up to three of them in InstanceTypes.  | 
|  Name no instance types  |  Chooses one instance type for you: the lowest-cost instance type that can serve your model and has a public on-demand price in your Region (when you state a load, the lowest cost of a deployment that carries it). The job measures one layout on it. If no instance type that the job can choose has a public price in your Region, the job fails when it starts; name the instance types instead.  | 

 On a job that names its instance types, the first recommendation's `RecommendationDescription` also says what happened to each named instance type that has no recommendation: for example, it was measured and its best values were further from the target, no capacity was available, or the model doesn't fit on it. 

### Step 4: Limit the accelerators a deployment can use (optional)
<a name="generative-ai-inference-recommendations-numeric-targets-accelerator-limits"></a>

 To limit the accelerator devices that a deployment on an instance type can use, set [ComputeSpec.ResourceLimits.AcceleratorLimits](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_AIRecommendationResourceLimits.html). This option works for every recommendation job, with or without a target. For how the cap works, an example, and its rules, see [Limit the accelerators a deployment can use](generative-ai-inference-recommendations-limits.md#generative-ai-inference-recommendations-limits-accelerators). 

 If you state a `concurrency`, a limit can leave out an instance type that can't carry your load within it; see [Limit the accelerators a deployment can use](generative-ai-inference-recommendations-limits.md#generative-ai-inference-recommendations-limits-accelerators). 

### Step 5: Decide whether to optimize the model
<a name="generative-ai-inference-recommendations-numeric-targets-optimize-model"></a>

 `OptimizeModel` is `true` by default. It decides which layouts the job measures, as the following table shows. 


|  Target  |  `OptimizeModel` `true` (default)  |  `OptimizeModel` `false`  | 
| --- | --- | --- | 
|  Latency (ttft-ms, request-latency-ms)  |  One layout for each instance type, with kernel tuning where the layout and instance type support it  |  Every layout that fits  | 
|  requests-per-second  |  Every layout that fits. The workload configuration needs a DatasetConfig.  |  Every layout that fits  | 
|  cost-per-million-tokens  |  Every layout that fits  |  Every layout that fits  | 

 With a latency target, setting `OptimizeModel` to `false` measures every layout, which can find a lower-cost configuration. Leaving it `true` can find a faster one on the single layout it tunes. 

### Step 6: Create the job
<a name="generative-ai-inference-recommendations-numeric-targets-create-job"></a>

 **Example.** A p90 TTFT of at most 300 ms at 32 concurrent requests, compared across three instance types, measuring every layout. Replace the bucket, role ARN, and instance types with your own. 

 The following Python (boto3) example creates the recommendation job: 

```python
import boto3
from botocore.exceptions import ClientError

client = boto3.client("sagemaker", region_name="us-west-2")

try:
    response = client.create_ai_recommendation_job(
        AIRecommendationJobName="my-numeric-target-job",
        ModelSource={"S3": {"S3Uri": "s3://amzn-s3-demo-bucket/models/my-model/"}},
        OutputConfig={"S3OutputLocation": "s3://amzn-s3-demo-bucket/recommendations/"},
        PerformanceTarget={
            "Constraints": [{"Metric": "ttft-ms", "Stat": "p90", "Target": 300}]
        },
        ComputeSpec={
            "InstanceTypes": ["ml.g6.12xlarge", "ml.g6e.2xlarge", "ml.g6e.12xlarge"]
        },
        OptimizeModel=False,
        AIWorkloadConfigIdentifier="chat-512-256-c32",
        RoleArn="arn:aws:iam::111122223333:role/ExampleRole",
    )
    print(response["AIRecommendationJobArn"])
except client.exceptions.ResourceInUse as error:
    # To try a different target, use a new job name. Otherwise the next steps read the old job.
    print(f"A job with this name already exists: {error}")
except ClientError as error:
    print(f"Error creating recommendation job: {error}")
    raise
```

 The following AWS CLI command creates the same job: 

```bash
aws sagemaker create-ai-recommendation-job \
  --ai-recommendation-job-name "my-numeric-target-job" \
  --model-source '{"S3": {"S3Uri": "s3://amzn-s3-demo-bucket/models/my-model/"}}' \
  --output-config '{"S3OutputLocation": "s3://amzn-s3-demo-bucket/recommendations/"}' \
  --performance-target '{"Constraints": [{"Metric": "ttft-ms", "Stat": "p90", "Target": 300}]}' \
  --compute-spec '{"InstanceTypes": ["ml.g6.12xlarge", "ml.g6e.2xlarge", "ml.g6e.12xlarge"]}' \
  --no-optimize-model \
  --ai-workload-config-identifier "chat-512-256-c32" \
  --role-arn "arn:aws:iam::111122223333:role/ExampleRole" \
  --region us-west-2
```

 To check progress, call `DescribeAIRecommendationJob`, as described in [Step 2: Monitor job status](generative-ai-inference-recommendations-get-started.md#generative-ai-inference-recommendations-get-started-monitor). 

## Read the results
<a name="generative-ai-inference-recommendations-numeric-targets-read-the-results"></a>

### Did the job meet my target?
<a name="generative-ai-inference-recommendations-numeric-targets-did-the-job-meet-my-target"></a>

 Look at the first recommendation. If every entry in its [TargetEvaluations](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_AIRecommendationTargetEvaluation.html) says `MET`, the job found a configuration that meets your target, and that first recommendation is the cheapest one it found. If any entry says `NOT_MET`, nothing the job measured met your target, and the list shows the closest ones instead. 

**Important**  
A status of `Completed` doesn't mean that the target was met. A job whose recommendations all fall short of the target still completes, with no `FailureReason`.

 The three cases: 
+  **Every entry of the first recommendation's `TargetEvaluations` is `MET`.** The job met the target. 
+  **Any entry is `NOT_MET`.** No configuration that the job measured met the target. See [The frontier: when no configuration meets the target](#generative-ai-inference-recommendations-numeric-targets-the-frontier-when-no-configuration-meets-the-target), later in this topic. 
+  **There are no `TargetEvaluations`.** The job didn't apply your target and ranked recommendations without it. See [Requirements and restrictions](#generative-ai-inference-recommendations-numeric-targets-requirements-and-restrictions) for when this happens. 

 The following AWS CLI command returns the target evaluations of the first recommendation: 

```bash
aws sagemaker describe-ai-recommendation-job \
  --ai-recommendation-job-name "my-numeric-target-job" \
  --query 'Recommendations[0].TargetEvaluations' \
  --region us-west-2
```

 The following Python (boto3) example checks whether the first recommendation met your target: 

```python
job = client.describe_ai_recommendation_job(AIRecommendationJobName="my-numeric-target-job")
status = job["AIRecommendationJobStatus"]
recs = job.get("Recommendations", [])
first = recs[0].get("TargetEvaluations", []) if recs else []
if status != "Completed":
    print(f"The job is {status}.", job.get("FailureReason", ""))
elif not recs:
    print("The job returned no recommendations.")
elif not first:
    print("The target wasn't applied.")
elif all(e["Result"] == "MET" for e in first):
    print("Target met. Cheapest configuration:", recs[0]["DeploymentConfiguration"])
else:
    print("Target not met. Closest configuration:", recs[0]["DeploymentConfiguration"])
```

### Read each recommendation's standing
<a name="generative-ai-inference-recommendations-numeric-targets-read-each-recommendations-standing"></a>

 Every recommendation carries its own `MET` or `NOT_MET`. The `Recommendations` list is in this order: 

1.  **The configurations that meet the target**, lowest cost first. Lowest cost means the deployment's price per hour when the workload configuration states a `concurrency` (or a `concurrency_min` above 1, without a `search_recipe`), and otherwise the cost per million output tokens. At an equal price, deployments that use fewer accelerator devices for each model copy come first, then deployments with fewer instances. Configurations without a public price come after the ones that have one. 

1.  **Then, only when the workload configuration states a load, up to five configurations that can't carry it.** A configuration's latency can meet your target while the deployment the job sized for it still can't carry your `concurrency`, such as when an accelerator limit holds it to fewer copies. These come after the ones that meet the target. Their `concurrency` entry is `NOT_MET`, even when the entry for your target reads `MET`. Don't deploy one of these expecting it to carry your load. 

 So check every `Result` on the recommendation you pick, not only on the first recommendation. A recommendation meets your target only when every entry in its `TargetEvaluations` is `MET`. 

 Each recommendation is one configuration (an instance type, a number of accelerator devices for each copy, and a number of copies), reported at the lowest-cost load at which it was measured to meet the target. 

 The job also creates a model package. It holds the recommendations that meet the target or, when none does, the trade-off points (see the next section), up to 15. A recommendation that isn't in the model package has no `ModelDetails.ModelPackageArn`. When more than 15 recommendations qualify, the ones left out say so in `RecommendationDescription`. 

### The frontier: when no configuration meets the target
<a name="generative-ai-inference-recommendations-numeric-targets-the-frontier-when-no-configuration-meets-the-target"></a>

 When nothing meets your target, the list starts with the **trade-off point**: the configuration that came closest to your target among the ones that can carry your load. With one target, there's usually one trade-off point; there can be more when several configurations tie. Every other configuration the job measured within the 1% failed-request limit (see [Optimized generative AI inference recommendations](generative-ai-inference-recommendations.md)) follows, once each, at the point where it came closest: first the ones that can carry your load, closest first, then the ones that can't. A configuration is an instance type and a layout, so an instance type measured at three layouts can appear three times. 

 **Example.** You asked for a p90 TTFT of at most 300 ms at 32 concurrent requests on two instance types, with `OptimizeModel` set to `false` so that every layout is measured. The list comes back as: 


|  \#  |  Configuration  |  TTFT p90 `Value`  |  `Result`  |  What it means  | 
| --- | --- | --- | --- | --- | 
|  1  |  ml.g6e.12xlarge, 2 GPUs per copy  |  341.2  |  NOT\_MET  |  The trade-off point: closest to 300 ms  | 
|  2  |  ml.g6e.12xlarge, 4 GPUs per copy  |  356.9  |  NOT\_MET  |  The same instance type, another layout  | 
|  3  |  ml.g6e.12xlarge, 1 GPU per copy  |  402.3  |  NOT\_MET  |  The same instance type, another layout  | 
|  4  |  ml.g6.12xlarge, 4 GPUs per copy  |  418.7  |  NOT\_MET  |  The best that this instance type did  | 
|  5  |  ml.g6.12xlarge, 2 GPUs per copy  |  466.0  |  NOT\_MET  |  The same instance type, another layout  | 

 The closest you can get with these instance types is about 341 ms. Either relax the target to 345 ms, which the trade-off point (341.2 ms) meets, or add a faster instance type. 

 To meet the target, make one of the following changes: 
+  **Relax the target** to a value that the trade-off point reaches, if that's acceptable. 
+  **Add or change an instance type**, for example one with more accelerator memory or newer accelerators. 
+  **Raise or remove an accelerator limit.** If a recommendation's `RecommendationDescription` says that an instance type "needs at least {{N}} accelerator devices to carry…; MaxAcceleratorDevices is {{M}}", the limit kept that instance type from carrying the load, and its `concurrency` entry is `NOT_MET`. 
+  **Measure lower loads.** If the model package's description (`ModelPackageDescription` in `DescribeModelPackage`) says that a latency target "was already missed at the lowest level benchmarked", a lower load for each copy might meet it. The description names what to change. Usually: 
  +  If the workload configuration sets neither `concurrency` nor `concurrency_min`, set a lower `concurrency_max`. 
  +  If it sets `concurrency`, set `concurrency_min` to the lower load for each copy, and `concurrency_max` to `concurrency`. Recommendations are still judged at `concurrency`. 
  +  If it sets only `concurrency_min`, set `concurrency` to the load that the deployment must carry, `concurrency_min` to the load for each copy to measure, and `concurrency_max` to `concurrency`. 
  +  If an accelerator limit also applies, a lower load for each copy needs more copies than the limit allows. The description then says so, and tells you to raise `MaxAcceleratorDevices` together with the setting above, or to lower the load (`concurrency`, or `concurrency_min` when only it is set). 

 If no configuration can carry your `concurrency` (every recommendation has a `NOT_MET` `concurrency` entry), the job completes, returns the closest configurations, and creates no model package. Lower `concurrency`, raise the accelerator limit, or add an instance type. 

### Fields that a numeric target adds
<a name="generative-ai-inference-recommendations-numeric-targets-fields-that-a-numeric-target-adds"></a>

 Every recommendation carries `ExpectedPerformance` and `RecommendationDescription`. With a target, read them this way: `ExpectedPerformance` is what one model copy measured at its `ClientSideConcurrency` (multiply the rates by `InstanceCount` × `CopyCountPerInstance` for the whole deployment; that's a projection at full capacity, not a measurement, and latency doesn't change with the number of copies when the deployment uses the recommended routing), and `RecommendationDescription` says what limited the result and what to change. A numeric target adds the following fields. 


|  Field  |  Description  | 
| --- | --- | 
|  TargetEvaluations  |  One entry for your target, with Metric, Stat (latency targets only), Target (as you set it), Value (as measured, shown to four decimal places), and Result (MET or NOT\_MET; MET includes a value equal to the target, decided on the unrounded value). When the workload configuration states a concurrency (or a concurrency\_min above 1, without a search\_recipe), there's a second entry with Metric set to concurrency: its Target is the load that the deployment must carry, and its Value is the load that the deployment carries (InstanceCount × CopyCountPerInstance × the load on each copy). It's MET when Value is at least Target.  | 
|  EstimatedCost  |  HourlyPrice (the instance price × InstanceCount), CostPerMillionTokens (at the load the recommendation was judged at), Currency (USD), and PriceSource: the AWS Price List query (ServiceCode and Filters) that returns the price used. Absent when the AWS Price List has no price for the instance type in the Region. An estimate, not a bill.  | 

 **Example response.** The following example shows the first recommendation of the job in [Step 6: Create the job](#generative-ai-inference-recommendations-numeric-targets-create-job), trimmed. Your values depend on your model and workload: 

```json
{
    "TargetEvaluations": [
        {"Metric": "ttft-ms", "Stat": "p90", "Target": 300.0, "Value": 212.4071, "Result": "MET"},
        {"Metric": "concurrency", "Target": 32.0, "Value": 32.0, "Result": "MET"}
    ],
    "DeploymentConfiguration": {
        "InstanceType": "ml.g6e.2xlarge",
        "InstanceCount": 1,
        "CopyCountPerInstance": 1,
        "RoutingConfig": {"RoutingStrategy": "LEAST_OUTSTANDING_REQUESTS"}
    },
    "ExpectedPerformance": [
        {"Metric": "TimeToFirstToken", "Stat": "p90", "Value": "212.41", "Unit": "Milliseconds"},
        {"Metric": "ClientSideConcurrency", "Value": "32", "Unit": "Count"}
    ],
    "EstimatedCost": {
        "HourlyPrice": 2.8026,
        "CostPerMillionTokens": 0.7077,
        "Currency": "USD",
        "PriceSource": {
            "ServiceCode": "AmazonSageMaker",
            "Filters": [
                {"Field": "regionCode", "Value": "us-west-2"},
                {"Field": "productFamily", "Value": "ML Instance"},
                {"Field": "component", "Value": "Hosting"},
                {"Field": "instanceName", "Value": "ml.g6e.2xlarge"}
            ]
        }
    }
}
```

 **Reading it:** one copy on one ml.g6e.2xlarge instance carries the 32 concurrent requests you asked for (`concurrency` `Value` 32 = 1 instance × 1 copy × 32), with a p90 TTFT of about 212 ms, under the 300 ms target. It costs about $2.80 per hour. At that load it generates about 1,100 output tokens per second, so a million output tokens cost about $0.71 (2.8026 ÷ (1,100 × 3,600) × 1,000,000). 

## Errors for numeric targets
<a name="generative-ai-inference-recommendations-numeric-targets-errors"></a>

 `CreateAIRecommendationJob` returns the following errors as a `ValidationException`, except the ones marked *At start*. Those are checked when the job starts: the job fails before it uses any capacity, and the message is its `FailureReason`. A check that the service can't complete when you create the job, such as when prices or the workload configuration couldn't be read in time, runs again when the job starts. In that case, the same message arrives as the job's `FailureReason` instead of as an error from `CreateAIRecommendationJob`. Long messages are shortened here; the service returns the full text, which also names the remedy. 

 For errors that any recommendation job can return, see [Errors for instance types and accelerator limits](generative-ai-inference-recommendations-limits.md#generative-ai-inference-recommendations-limits-errors) (instance types and accelerator limits) and [Errors for the load](generative-ai-inference-recommendations-workload-config.md#generative-ai-inference-recommendations-workload-config-load-errors) (request counts and the load). 

The following table lists each error with its cause and solution.


|  Message (excerpt)  |  Cause  |  Solution  | 
| --- | --- | --- | 
|  Only one numeric performance target is supported for now. Give PerformanceTarget a single constraint with a Target.  |  PerformanceTarget has more than one constraint.  |  Keep one constraint.  | 
|  Numeric performance targets are not available for this account.  |  Numeric targets aren't available to your account in this Region yet.  |  Use a single constraint on ttft-ms, throughput, or cost without a Target to rank recommendations as before, or try again later.  | 
|  The p99 statistic isn't supported for numeric performance targets yet. Use p50 or p90.  |  Stat is p99.  |  Use p50 or p90.  | 
|  Use 'requests-per-second' to set a throughput floor.  |  A Target on throughput.  |  Use requests-per-second.  | 
|  Use 'cost-per-million-tokens' to set a cost threshold.  |  A Target on cost, without InstanceTypes.  |  Use cost-per-million-tokens.  | 
|  When PerformanceTarget.Constraints Metric is set to 'cost', ComputeSpec.InstanceTypes cannot be specified. …  |  Metric set to cost with InstanceTypes.  |  For a cost target, use cost-per-million-tokens.  | 
|  Stat '{{stat}}' is not supported for metric '{{metric}}'.  |  A Stat on a metric that takes none (such as requests-per-second), or a latency Stat other than p50, p90, or p99 (p99 has its own message).  |  Remove Stat.  | 
|  Constraint Target for '{{metric}}' must be a positive number.  |  Target is 0, or is missing on request-latency-ms, requests-per-second, or cost-per-million-tokens.  |  Set a positive Target.  | 
|  Value '{{value}}' at '{{path}}.target' failed to satisfy constraint: Member must have value less than or equal to {{maximum}}  |  Target is above 1,000,000,000. A negative Target gets the same kind of message, for the minimum of 0. The request is refused before the job is created, with the standard validation message.  |  Use a smaller value.  | 
|  Numeric performance targets can't be combined with LoRA adapters yet. Remove AdapterSource to use these targets.  |  AdapterSource with a target on request-latency-ms, requests-per-second, or cost-per-million-tokens.  |  Remove AdapterSource.  | 
|  Instance type {{type}} has no public on-demand price in {{Region}}, so a cost-per-million-tokens target can't be evaluated on it. Remove the instance type or the cost target. (For several instance types: "Instance types {{type1}} and {{type2}} have no public on-demand price in {{Region}}, …")  |  A cost target on instance types that have no public hosting price in the Region. Usually at create; at start if prices couldn't be read at create.  |  Remove those instance types, or use another target.  | 
|  The AIWorkloadConfig's parameter 'request\_count' ({{n}}) is below the {{floor}} requests each concurrency level must complete to judge a {{stat}} target on {{metric}}. …  |  request\_count is below 20 (p50) or 100 (p90).  |  Raise request\_count, or remove it.  | 
|  PerformanceTarget.Constraints Metric 'requests-per-second' with OptimizeModel true (the default) needs a DatasetConfig in the AIWorkloadConfig: …  |  A requests-per-second target with OptimizeModel true and no dataset.  |  Set OptimizeModel to false, or use a workload configuration with a DatasetConfig.  | 
|  At start: Numeric performance targets support up to 3 instance types. The capacity reservations resolve to {{n}}. …  |  The capacity reservations resolve to more than three instance types.  |  Name up to three of them in InstanceTypes, or reserve fewer instance types.  | 
|  At start: Numeric performance targets need a public on-demand price for each recommendation, and none of the instance types SageMaker AI can choose for this job has one in {{Region}}. Name the instance types to evaluate in ComputeSpec.InstanceTypes.  |  You named no instance types, and none of the instance types that the job can choose from has a public price in the Region.  |  Name the instance types in InstanceTypes.  | 
|  At start: The capacity reservation's instance type {{type}} has no public on-demand price in {{Region}}, so a cost-per-million-tokens target can't be evaluated on it. …  |  A cost target on a job whose capacity reservation is for an instance type with no public hosting price.  |  Use a reservation for an instance type with a public price, or use another target.  | 

 A job with a numeric target can also fail after it runs, with one of the following `FailureReason` values: 


|  `FailureReason` begins with  |  Cause  |  Solution  | 
| --- | --- | --- | 
|  No benchmarked configuration could be evaluated against the numeric performance targets  |  The job couldn't judge any measurement: too few requests completed at each level for the statistic, or the benchmark didn't measure the statistic, or (for a cost target) the AWS Price List has no price for the instance types. The reason follows the colon.  |  For too few requests, raise request\_count or use p50. For a latency statistic the benchmark didn't measure, use p50. For other metrics, check the benchmark job's results for errors and run the job again. For a cost target with no price, name instance types that have a public price in the Region.  | 
|  The AWS Price List couldn't be read to price the benchmarked configurations  |  A temporary error reading prices. The job retried for up to 6 hours first, and stayed InProgress meanwhile.  |  Run the job again.  | 
|  Failed to publish ModelPackage for job '{{name}}': the serving image a recommendation pins has been withdrawn or could not be verified …  |  Every recommendation that the job would return uses a serving image that is no longer offered, or the image couldn't be checked. Recommendations on a withdrawn image are left out of the results and the model package.  |  Run the job again. If it recurs, contact AWS Support.  | 

## Related topics
<a name="generative-ai-inference-recommendations-numeric-targets-related-topics"></a>
+  [Get generative AI inference deployment recommendations](generative-ai-inference-recommendations-get-started.md) 
+  [Set up a workload configuration for generative AI inference recommendations](generative-ai-inference-recommendations-workload-config.md) 
+  [Deploy a generative AI inference recommendation](generative-ai-inference-recommendations-deploy.md) 
+  [CreateAIRecommendationJob](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_CreateAIRecommendationJob.html) and [DescribeAIRecommendationJob](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_DescribeAIRecommendationJob.html) in the *Amazon SageMaker AI API Reference* 
+  [GetProducts](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_pricing_GetProducts.html) in the *AWS Price List API Reference* 