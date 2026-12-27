

# Get generative AI inference deployment recommendations

AI recommendation jobs analyze your model and workload characteristics to generate deployment configurations optimized for cost, latency, or throughput. The service evaluates instance types, applies optimizations like speculative decoding, and benchmarks each configuration on real GPU infrastructure.

## Prerequisites
<a name="generative-ai-inference-recommendations-get-started-prereqs"></a>

Before you create a recommendation job, you need the following:
+ Model artifacts stored in Amazon S3 in HuggingFace checkpoint format with SafeTensor weights
+ An Amazon S3 bucket for recommendation output
+ An AWS Identity and Access Management (IAM) execution role that grants SageMaker AI access to your model artifacts and output bucket. The role also needs access to the endpoints that the job benchmarks. For more information, see [Execution role permissions for benchmark endpoints](#generative-ai-inference-recommendations-get-started-endpoint-permissions).

## Execution role permissions for benchmark endpoints
<a name="generative-ai-inference-recommendations-get-started-endpoint-permissions"></a>

A recommendation job benchmarks each candidate configuration on a SageMaker AI endpoint in your account. The job gives each endpoint, endpoint configuration and model that it creates a name that starts with `ai-rec-`. Most inference components that it creates also start with `ai-rec-`. An inference component for an adapter takes its name from the `AdapterId` that you provide. Two parts of the benchmark use your execution role to reach these resources:
+ Before the benchmark starts, it checks each endpoint.
+ The load generator runs as a SageMaker AI training job with your role. It sends the benchmark requests to the endpoint.

This section covers only those endpoint reads and invocations. Your execution role also needs permissions for the rest of the job. For example, the job uses it to create and delete the endpoints. It passes the role to SageMaker AI. It runs the load generator as a training job.

If your execution role uses the `AmazonSageMakerFullAccess` managed policy, you don't need to add anything. A policy that already allows these SageMaker AI actions on all resources in your account also covers them.

Otherwise, add the following JSON policy to your execution role. Replace `{{111122223333}}` with your AWS account ID.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "TheBenchmarkReadsAndCallsTheEndpoints",
            "Effect": "Allow",
            "Action": [
                "sagemaker:DescribeEndpoint",
                "sagemaker:DescribeEndpointConfig",
                "sagemaker:DescribeInferenceComponent",
                "sagemaker:DescribeModel",
                "sagemaker:InvokeEndpoint",
                "sagemaker:InvokeEndpointWithResponseStream"
            ],
            "Resource": [
                "arn:aws:sagemaker:*:{{111122223333}}:model/ai-rec-*",
                "arn:aws:sagemaker:*:{{111122223333}}:endpoint-config/ai-rec-*",
                "arn:aws:sagemaker:*:{{111122223333}}:endpoint/ai-rec-*",
                "arn:aws:sagemaker:*:{{111122223333}}:inference-component/*"
            ]
        }
    ]
}
```

The inference component resource uses `*` because adapter inference components don't start with `ai-rec-`. Each action has one purpose:
+ `sagemaker:DescribeEndpoint` confirms that the endpoint exists and is in service. The benchmark makes this check before it starts. The load generator makes it again before it sends requests.
+ `sagemaker:DescribeEndpointConfig` finds the model of an endpoint that has no inference components.
+ `sagemaker:DescribeInferenceComponent` reads each inference component on the endpoint.
+ `sagemaker:DescribeModel` reads the model's artifact location and container settings.
+ `sagemaker:InvokeEndpoint` sends the benchmark requests.
+ `sagemaker:InvokeEndpointWithResponseStream` sends the streaming benchmark requests.

If the role can't read the endpoint, the benchmark fails before it starts. The job reports the following message, with the name of the endpoint: `Execution role does not have permission to access SageMaker endpoint '{{endpoint-name}}'`

## Step 1: Create a recommendation job
<a name="generative-ai-inference-recommendations-get-started-create"></a>

A recommendation job analyzes your model and generates deployment recommendations. You specify the model location, output location, workload configuration, and a performance target.

**Python (boto3)**

```python
response = client.create_ai_recommendation_job(
    AIRecommendationJobName="my-recommendation-job",
    ModelSource={
        "S3": {
            "S3Uri": "s3://DOC-EXAMPLE-BUCKET/models/my-model/",
        }
    },
    OutputConfig={
        "S3OutputLocation": "s3://DOC-EXAMPLE-BUCKET/recommendations/"
    },
    PerformanceTarget={
        "Constraints": [
            {"Metric": "ttft-ms"}
        ]
    },
    AIWorkloadConfigIdentifier="my-recommendation-workload",
    RoleArn="arn:aws:iam::111122223333:role/ExampleRole",
)
print(response["AIRecommendationJobArn"])
```

**AWS CLI**

```
aws sagemaker create-ai-recommendation-job \
  --ai-recommendation-job-name "my-recommendation-job" \
  --model-source '{"S3": {"S3Uri": "s3://DOC-EXAMPLE-BUCKET/models/my-model/"}}' \
  --output-config '{"S3OutputLocation": "s3://DOC-EXAMPLE-BUCKET/recommendations/"}' \
  --performance-target '{"Constraints": [{"Metric": "ttft-ms"}]}' \
  --ai-workload-config-identifier "my-recommendation-workload" \
  --role-arn "arn:aws:iam::111122223333:role/ExampleRole" \
  --region us-west-2
```

You can also specify the following optional parameters:

`ComputeSpec`  
Restrict the instance types to evaluate (maximum three, each named once; see [Limit the instance types and accelerators for a recommendation job](generative-ai-inference-recommendations-limits.md)). For example: `{"InstanceTypes": ["ml.g5.12xlarge", "ml.p4d.24xlarge"]}`  
With `ResourceLimits`, you can also limit the accelerators a deployment can use (with the AWS SDK for Python (Boto3) and botocore version 1.45.2 or later, the AWS CLI v2 version 2.44.2 or later, or the latest version of another AWS SDK). See [Limit the accelerators a deployment can use](generative-ai-inference-recommendations-limits.md#generative-ai-inference-recommendations-limits-accelerators).

`OptimizeModel`  
Set to `true` to allow model optimizations such as speculative decoding.

`InferenceSpecification`  
Specify the inference framework. Valid values: `LMI`, `VLLM`.

To track the recommendation results with fully managed MLflow on SageMaker AI, add an `MlflowConfig` object to `OutputConfig`. For more information, see [Track inference recommendation and benchmark results with MLflow](generative-ai-inference-recommendations-mlflow.md).

## Step 2: Monitor job status
<a name="generative-ai-inference-recommendations-get-started-monitor"></a>

Poll the job status until it reaches a terminal state.

**Python (boto3)**

```python
import time

while True:
    response = client.describe_ai_recommendation_job(
        AIRecommendationJobName="my-recommendation-job"
    )
    status = response["AIRecommendationJobStatus"]
    print(f"Status: {status}")
    if status in ("Completed", "Failed", "Stopped"):
        break
    time.sleep(30)
```

**AWS CLI**

```
aws sagemaker describe-ai-recommendation-job \
  --ai-recommendation-job-name "my-recommendation-job" \
  --region us-west-2
```

## Step 3: Review recommendations
<a name="generative-ai-inference-recommendations-get-started-results"></a>

When the job completes, the describe response includes a `Recommendations` array. Each recommendation contains a deployment-ready configuration with the following information:

`DeploymentConfiguration`  
Container image URI, instance type, instance count, and environment variables. You can use this configuration to deploy directly to a SageMaker AI endpoint.

`ExpectedPerformance`  
Validated performance metrics including Time to First Token (TTFT), request latency at P90 and P99, throughput in tokens per second, and request throughput.

`OptimizationDetails`  
Applied optimization techniques such as speculative decoding or kernel tuning, with their configuration parameters.

The following optimization techniques may be applied:

Speculative decoding  
Speculative decoding speeds up text generation by processing multiple tokens in parallel rather than one token at a time. A lightweight speculator proposes several candidate tokens in a single step, and the primary model then verifies them together in one forward pass, keeping the candidates that agree with its own distribution and discarding the rest. The speculator is trained to align with the primary model's data distribution so that more of its proposals are accepted, which directly translates into more useful tokens produced per forward pass. The output distribution of the primary model is preserved, so response quality is unchanged. The result is higher output tokens per second and lower inter-token latency (ITL), thereby improving your throughput metrics.

Kernel tuning  
Kernel tuning starts with parsing the model execution graph to identify performance-critical kernels that are good candidates for tuning, such as attention and fused operator kernels. Their launch and tiling parameters are then tuned so the implementation is better matched to the target GPU hardware and the expected traffic pattern, such as concurrency. These parameters affect memory reuse, cache locality, and parallelism, improving execution efficiency. The number of pipeline stages used for loading data and computing is also tuned, helping overlap memory movement with computation. By tuning these parameters for the specific combination of model, hardware, and serving workload, kernel tuning improves throughput and latency by ensuring the GPU is fully utilized.

The following performance target metrics are available:

`ttft-ms`  
Time to first token in milliseconds.

`throughput`  
Tokens per second.

`cost`  
Cost per hour of the deployment configuration.

Each metric in the `ExpectedPerformance` response includes a `Stat` field indicating the statistical measure, a `Value`, and an optional `Unit`. Common statistics include: `average`, `p50`, `p90`, `p95`, `p99`, `max`, and `min`.

## Manage recommendation resources
<a name="generative-ai-inference-recommendations-get-started-manage"></a>

Use the following operations to manage your recommendation jobs and workload configurations.

```python
# List recommendation jobs
response = client.list_ai_recommendation_jobs(MaxResults=10)
for job in response["AIRecommendationJobs"]:
    print(f"{job['AIRecommendationJobName']} - {job['AIRecommendationJobStatus']}")

# Stop a running job
client.stop_ai_recommendation_job(
    AIRecommendationJobName="my-recommendation-job"
)

# Delete a job (must be in a terminal state)
client.delete_ai_recommendation_job(
    AIRecommendationJobName="my-recommendation-job"
)

# List workload configurations
response = client.list_ai_workload_configs(MaxResults=10)
for config in response["AIWorkloadConfigs"]:
    print(f"{config['AIWorkloadConfigName']} - {config['AIWorkloadConfigArn']}")

# Delete a workload configuration
client.delete_ai_workload_config(
    AIWorkloadConfigName="my-recommendation-workload"
)
```