

# Get inference recommendations on a SageMaker HyperPod cluster

By default, inference recommendations benchmarks candidate configurations on capacity that SageMaker AI provisions for the job. If you serve models on a SageMaker HyperPod cluster that uses Amazon Elastic Kubernetes Service (Amazon EKS) as its orchestrator, you can run the job on that cluster instead. The measurements then come from the setup that you serve on. That covers your instances and network. It also covers your Kubernetes configuration. Clusters that use Slurm as their orchestrator aren't supported.

A cluster job uses the same request and returns the same results as any recommendation job, with one exception. Numeric performance targets aren't supported on a cluster. This page covers only what's different on a cluster. For information about how inference recommendations chooses and ranks configurations, see [Optimized generative AI inference recommendations](generative-ai-inference-recommendations.md). For instructions on describing your traffic, see [Set up a workload configuration for generative AI inference recommendations](generative-ai-inference-recommendations-workload-config.md).

## How it works on a cluster
<a name="generative-ai-inference-recommendations-hyperpod-how"></a>

You set up each cluster once with an AWS CloudFormation stack. After that, you name the cluster in `ComputeSpec.ClusterConfig` when you create a job. Each job runs the following steps:

1. SageMaker AI checks the cluster. It assumes your execution role. It confirms that it can reach the cluster and that the setup is in place. If a check fails, the job fails before it adds a node. The failure reason names what's missing.

1. SageMaker AI adds a node used for recommendations benchmarking. The first job on an instance type adds an instance group for it to your cluster. Later jobs reuse that group. SageMaker AI adds one tainted node to the group for each job. It removes the node at the end of the job. It doesn't touch your other nodes. The taint discourages the scheduler from placing your pods on the node but doesn't forbid it. A pod of yours that lands there stops when SageMaker AI removes the node.

1. SageMaker AI measures the candidates. Each candidate configuration runs as a Kubernetes Deployment and Service in the namespace you chose, one at a time. A load generator sends your workload to it. The load generator runs as a SageMaker AI training job in your account on one `ml.m5.4xlarge` instance. It's attached to the cluster's virtual private cloud (VPC).

1. SageMaker AI cleans up. It deletes each candidate after it measures it. When the run ends, it removes the node used for recommendations benchmarking. You don't clean up anything between jobs.

1. SageMaker AI returns the recommendations. The ranked recommendations appear in `DescribeAIRecommendationJob`. For each one, SageMaker AI also writes the Kubernetes manifest that it measured to your output location.

You don't need a new GPU instance group to run a job. While the job runs, the node used for recommendations benchmarking counts against your account's cluster quota for its instance type.

## Set up a cluster
<a name="generative-ai-inference-recommendations-hyperpod-setup"></a>

You need the prerequisites in [Prerequisites](generative-ai-inference-recommendations-get-started.md#generative-ai-inference-recommendations-get-started-prereqs). You don't need the execution role described there, because the stack creates one for the cluster.

A cluster that you create with **Quick setup** in the SageMaker AI console has the settings that follow. To check an existing cluster, run `aws sagemaker describe-cluster`. Confirm that `NodeProvisioningMode` is `Continuous`. The stack and the job both refuse a cluster without continuous provisioning. For more information about creating a cluster in the console, see [Creating a SageMaker HyperPod cluster with Amazon EKS orchestration](sagemaker-hyperpod-eks-operate-console-ui-create-cluster.md).

The cluster must have the following settings:
+ The cluster is in an AWS Region where inference recommendations is available. For the list, see [Supported Regions](generative-ai-inference-recommendations.md#generative-ai-inference-recommendations-regions).
+ The cluster status is `InService`. `NodeProvisioningMode` is `Continuous`.
+ The Amazon EKS cluster has a public API endpoint. If its endpoint is private only, the check fails. Its authentication mode is `API` or `API_AND_CONFIG_MAP`.
+ At least one instance group has a lifecycle configuration. The benchmark instance group uses the same one.

If you use an existing cluster, run [UpdateClusterSoftware](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_UpdateClusterSoftware.html) on it once before your first job.

**Update the cluster software before your first job**  
HyperPod can't delete nodes from a cluster that needs this update. The job then can't remove the node used for recommendations benchmarking. The node keeps running and you keep paying for it.

Before you launch the stack, also check the following:
+ Allow outbound HTTPS (port 443) from the cluster's VPC to Amazon Simple Storage Service (Amazon S3) and to the Hugging Face Hub. The load generator needs this access. You can use a NAT gateway for it. A VPC shared through AWS Resource Access Manager isn't supported. If the VPC's DHCP options set your own DNS servers, allow DNS traffic from the load generator's security group to them.
+ Check your SageMaker AI quotas in the Service Quotas console. You need a quota of at least 1 for `{{instance-type}} for cluster usage`, where {{instance-type}} is the one you benchmark on. You also need at least 1 for `ml.m5.4xlarge for training job usage`, which the load generator runs on. To serve on the same instance type while a job runs, you need one more cluster node of quota.

**To set up a cluster for inference recommendations**

1. Open the CloudFormation console in your cluster's Region. Launch the stack with the following template URL. Replace {{region}} with your cluster's Region.

   ```
   https://aws-sagemaker-hyperpod-cluster-setup-{{region}}-prod.s3.{{region}}.amazonaws.com/resources/ai-recommendation/{{region}}/sagemaker-ai-recommendation-hyperpod-cluster.template.json
   ```

1. Enter the following parameters. You can leave the others at their defaults.  
`ClusterArn`  
The ARN of your HyperPod cluster.  
`EksClusterName`  
The name of the Amazon EKS cluster that orchestrates it. The stack checks that the two match.  
`Namespace`  
The Kubernetes namespace that your jobs benchmark in. Without task governance, the stack creates it if it doesn't exist. On a cluster with task governance, use your team's existing namespace, `hyperpod-ns-{{team}}`. The namespace can't be `default`. It also can't start with `kube-`.  
`ModelS3Uris`  
One to three Amazon S3 prefixes that hold the models your jobs benchmark, separated by commas. The benchmark pods can read only these prefixes. Each bucket must be in your account.  
`OutputS3Uri`  
The Amazon S3 prefix that your jobs write their output at or under. The bucket must be in your account. The prefix can't be a bucket's root. It also can't overlap a model prefix.  
`DatasetS3Uri`  
The Amazon S3 prefix that holds your workload datasets. Leave it empty if your workloads don't read a dataset from Amazon S3. The execution role can't read a dataset outside this prefix. The role can list every key in this prefix's bucket. Use a bucket that holds only datasets.  
`CallerRoleNames`  
The names of the AWS Identity and Access Management (IAM) roles that call `CreateAIRecommendationJob`, separated by commas. The stack attaches the caller policy to each one. If you sign in through IAM Identity Center, leave this empty. Then add the policy named by the `CallerPolicyName` and `CallerPolicyPath` outputs to your permission set as a customer managed policy.  
`TaskGovernance`  
Set to `true` if the cluster uses HyperPod task governance. `Namespace` must then be an existing team's namespace whose compute quota covers the node used for recommendations benchmarking. The stack doesn't create a quota.

1. Acknowledge that the stack creates IAM resources with custom names. Then create the stack.

1. When the stack status is `CREATE_COMPLETE`, copy the `ExecutionRoleArn` output. Your jobs on this cluster use it as their `RoleArn`.

The stack creates the execution role and the caller policy. For the first cluster in a VPC, it also creates the load generator's security group. For a second cluster in the same VPC, you must pass the first stack's `LoadGeneratorSecurityGroupId` output to the new stack. If the cluster has no IAM OIDC provider, the stack creates one.

On the cluster, the stack grants the execution role write access in your namespace. It also grants read access across the cluster to nodes and pods. The same access covers priority classes. It adds one cluster-wide PriorityClass with a value of 0, which the benchmark pods run at. Its preemption policy is `Never`, so benchmark pods never preempt your pods.

## Create a recommendation job on a cluster
<a name="generative-ai-inference-recommendations-hyperpod-create"></a>

Follow [Get generative AI inference deployment recommendations](generative-ai-inference-recommendations-get-started.md). Then add `ComputeSpec.ClusterConfig` and set `RoleArn` to the stack's `ExecutionRoleArn` output. The following Python (boto3) example benchmarks on one `ml.g5.8xlarge` node. Replace the example ARNs and Amazon S3 URIs with your own. Replace the example names too.

```python
import boto3

client = boto3.client("sagemaker")

response = client.create_ai_recommendation_job(
    AIRecommendationJobName="my-cluster-recommendation-job",
    ModelSource={
        "S3": {
            "S3Uri": "s3://amzn-s3-demo-bucket/models/my-model/",
        }
    },
    OutputConfig={
        "S3OutputLocation": "s3://amzn-s3-demo-bucket/recommendations/"
    },
    PerformanceTarget={
        "Constraints": [
            {"Metric": "throughput"}
        ]
    },
    AIWorkloadConfigIdentifier="my-recommendation-workload",
    RoleArn="arn:aws:iam::111122223333:role/ExampleRecommendationExecutionRole",
    OptimizeModel=False,
    ComputeSpec={
        "ClusterConfig": {
            "ClusterArn": "arn:aws:sagemaker:us-west-2:111122223333:cluster/abcdef123456",
            "Namespace": "my-namespace",
            "ComputeAllowance": {
                "NodeLimits": [
                    {
                        "Selector": {"InstanceType": "ml.g5.8xlarge"},
                        "MaxNodes": 1
                    }
                ]
            }
        }
    },
)
```

The `ClusterConfig` object has the following fields:

`ClusterArn` (required)  
The ARN of the HyperPod cluster. The cluster must be in the Region where you create the job.

`Namespace`  
The namespace that candidates run in. Set it to the stack's `Namespace`. The job fails without it.

`QueueName`  
The Kueue LocalQueue that admits candidates. It's required on a cluster with task governance. Use the LocalQueue of your team's namespace. On a cluster without task governance, leave it out. Candidates then schedule without a quota. For more information, see [Task governance for model deployment on HyperPod](sagemaker-hyperpod-model-deployment-task-gov.md).

`PriorityClassName`  
The Kueue WorkloadPriorityClass for candidates. If you omit it, Kueue admits candidates at the candidate pod's own priority, which is 0. The job refuses a class whose value is above 0. On a cluster without task governance, SageMaker AI refuses the request or fails the job if it names a class.

`ComputeAllowance` (required)  
`NodeLimits` holds exactly one entry. Its `Selector.InstanceType` is the instance type that the job benchmarks on. Its `MaxNodes` is the most cluster nodes the job can use at once. A job uses one node. This value is a ceiling inside your quota. It doesn't reserve nodes or raise the quota.

The job writes its output under `S3OutputLocation`. That location must be at or under the stack's `OutputS3Uri`. To check the job's status and read its `FailureReason`, see [Step 2: Monitor job status](generative-ai-inference-recommendations-get-started.md#generative-ai-inference-recommendations-get-started-monitor).

## Serve a recommended configuration
<a name="generative-ai-inference-recommendations-hyperpod-serve"></a>

On a cluster, you deploy a recommendation yourself. SageMaker AI doesn't write into your serving namespace. For each recommendation, the job writes the Deployment and Service that it measured to the following location. Here {{n}} is the recommendation's position in the `Recommendations` list, counted from 1.

```
{{S3OutputLocation}}/{{AIRecommendationJobName}}/recommendations/{{n}}/deployment.yaml
```

Each recommendation in `DescribeAIRecommendationJob` lists the serving image and the instance type. It lists the instance count and the model copies per instance. It also lists the model location and the expected performance. Its `EnvironmentVariables` use the format of a SageMaker AI endpoint. The file holds the rest of what was measured. That includes the serving arguments and the containers that copy your model weights. It also includes the requests for GPU and CPU. The memory requests are in the file too. The response doesn't return these settings or the file's location. To run a recommendation as it was measured, apply its file.

The file's header explains each step to serve the configuration. It covers access to the model for your pods. It covers the instance group to serve on. It also covers the placeholders to fill in. Read the header before you apply anything.

The file has four placeholders. `NAMESPACE` is the namespace to serve in. `SERVICE_ACCOUNT_NAME` is the Kubernetes service account that your pods run as. `WEIGHTS_ROLE_ARN` is the IAM role that reads the model from Amazon S3 for that service account. `INSTANCE_GROUP_NAME` is the instance group to serve on. The following commands download the file for the first recommendation and set all four placeholders. Then they apply the file. The `:` line stops the commands if a placeholder is unset. Without it, `envsubst` fills in an empty value. Replace the example values with your own.

```
aws s3 cp s3://amzn-s3-demo-bucket/recommendations/my-cluster-recommendation-job/recommendations/1/deployment.yaml .
export NAMESPACE=my-namespace SERVICE_ACCOUNT_NAME=my-service-account \
  WEIGHTS_ROLE_ARN=arn:aws:iam::111122223333:role/ExampleModelReadRole INSTANCE_GROUP_NAME=serve
: "${NAMESPACE:?}" "${SERVICE_ACCOUNT_NAME:?}" "${WEIGHTS_ROLE_ARN:?}" "${INSTANCE_GROUP_NAME:?}" && \
envsubst '${NAMESPACE} ${SERVICE_ACCOUNT_NAME} ${WEIGHTS_ROLE_ARN} ${INSTANCE_GROUP_NAME}' \
  < deployment.yaml | kubectl apply -f -
```

The job also writes `inference-endpoint-config.yaml` in the same folder when your cluster runs the HyperPod inference operator as the Amazon EKS add-on at version 1.4.0 or later. It doesn't write the file for an operator that you installed with Helm. SageMaker AI translates this file from the measured Deployment. The operator accepts it only when the add-on's custom service accounts setting is enabled. The measurements belong to `deployment.yaml`, so treat the translated file as a starting point.

## Benchmark a model that you serve on a cluster
<a name="generative-ai-inference-recommendations-hyperpod-benchmark"></a>

You can also benchmark a model that already serves on your cluster, for example a configuration that you applied from a recommendation. The model must serve an OpenAI-compatible API. Put the model's URL in the workload configuration. Then create a benchmark job without `BenchmarkTarget`. For everything else about benchmark jobs, see [Benchmark generative AI inference endpoints](generative-ai-inference-recommendations-benchmark.md).

First, create a workload configuration that names the URL. The following Python (boto3) example creates it.

```python
import json

import boto3

client = boto3.client("sagemaker")

workload_spec = {
    "benchmark": {"type": "aiperf"},
    "parameters": {
        "url": "http://my-model.example.internal:8000/v1",
        "model": "my-model",
        "tokenizer": "meta-llama/Llama-3.2-1B",
        "prompt_input_tokens_mean": 512,
        "output_tokens_mean": 128,
        "concurrency": 8,
        "streaming": True
    },
    "tooling": {"api_standard": "openai"}
}

client.create_ai_workload_config(
    AIWorkloadConfigName="my-cluster-model-config",
    AIWorkloadConfigs={"WorkloadSpec": {"Inline": json.dumps(workload_spec)}}
)
```

Then create the benchmark job. Pass `NetworkConfig` with subnets and a security group in the cluster's VPC, so the load generator can reach the URL. In the following Python (boto3) example, replace the example role ARN and Amazon S3 URI with your own. Replace the example subnet and security group too.

```python
response = client.create_ai_benchmark_job(
    AIBenchmarkJobName="my-cluster-benchmark-job",
    OutputConfig={
        "S3OutputLocation": "s3://amzn-s3-demo-bucket/benchmark-results/"
    },
    AIWorkloadConfigIdentifier="my-cluster-model-config",
    RoleArn="arn:aws:iam::111122223333:role/ExampleRole",
    NetworkConfig={
        "VpcConfig": {
            "Subnets": ["subnet-0123456789abcdef0"],
            "SecurityGroupIds": ["sg-0123456789abcdef0"]
        }
    },
)
```

Set all three of the following workload parameters for a URL target:

`url`  
The base URL of the model's OpenAI-compatible API. You can use `http://` or `https://`. If you leave out the scheme, the benchmark uses `http://`. The benchmark appends `/v1/chat/completions`. It doesn't repeat `/v1` if your URL already ends with it. Use a DNS host name. SageMaker AI rejects a URL that combines a scheme with an IPv4 address. The host name must resolve and be reachable from the subnets in `NetworkConfig`. A Kubernetes ClusterIP Service isn't reachable from outside the cluster, so expose the model through an internal load balancer or an ingress.

`model`  
The model name that the server expects in requests. The server's `/v1/models` response lists it.

`tokenizer`  
The Hugging Face tokenizer for the model.

If the server requires a bearer token, store the token in AWS Secrets Manager. In the workload configuration's `secrets`, set `api_key` to the secret's name or ARN. The role that you pass in `RoleArn` must be able to read it. The benchmark sends the value as a bearer token.

## Considerations
<a name="generative-ai-inference-recommendations-hyperpod-considerations"></a>
+ A cluster job benchmarks one instance type. You can't combine `ClusterConfig` with `InstanceTypes` or `CapacityReservationConfig`.
+ A cluster job supports model optimization. `OptimizeModel` defaults to `true`. Set it to `false` to skip optimization. When it's `true`, kernel tuning and speculative decoding run as SageMaker AI optimization jobs in your account. They run on SageMaker AI capacity, not on your cluster. The candidates that use their output are still measured on your cluster. The stack grants the execution role the permissions that these jobs need. Optimization jobs count against your account's training job quota for their instance type. Kernel tuning needs a quota of at least 2. Without enough quota, the job skips that technique. Speculative decoding can run on a different instance type from the one that you benchmark on. If its first instance type isn't available, it tries others.
+ `CreateAIRecommendationJob` refuses a job that would use the same cluster and instance type as another unfinished job in your account. The error is `ResourceInUse`. It names the job that's in the way. Your account can have at most 4 unfinished cluster jobs at a time. A fifth job gets the same error. The check runs when you create the job. Two jobs created at nearly the same time can both be accepted. The second one then waits for the first and can fail.
+ On a shared cluster, your team's workloads can still take the quota or preempt a candidate. When SageMaker AI sees that a measurement was disturbed, it leaves that measurement out of the ranking.
+ Under task governance, Kueue treats a candidate like any other workload in your team's queue. If another team borrows your team's quota, admitting a candidate can reclaim it. Kueue can then preempt that team's borrowed workloads. To avoid this, run jobs when your team's quota isn't lent, or turn off lending for the team.
+ A recommendation can carry extra entries in `ExpectedPerformance` that qualify its measurement. An entry appears only when there is something to report. `MeasurementValidity` and `MeasurementDegraded` appear only on cluster jobs.
  + `MeasurementValidity` with the value `unvalidated` means that SageMaker AI couldn't run every check on the node.
  + `MeasurementDegraded` with the value `true` means that the checks passed on less evidence than usual.
  + `MeasurementSweepIncomplete` says how much of the concurrency sweep produced a usable measurement.
  + `MeasurementRecoveredFrom` gives the final status of a benchmark job that stopped after its measurement finished. The recommendation still uses that measurement.

**Important**  
You pay for the node used for recommendations benchmarking as a node of your cluster while the job runs. You pay for the load generator as a SageMaker AI training job in your account.

## Stop using inference recommendations on a cluster
<a name="generative-ai-inference-recommendations-hyperpod-cleanup"></a>

Deleting the stack doesn't remove everything that the stack and your jobs set up. The following procedure deletes the stack. Then it deletes what stays behind.

**To stop using inference recommendations on a cluster**

1. Stop the recommendation jobs on the cluster or wait for them to finish. For instructions on stopping a job, see [Manage recommendation resources](generative-ai-inference-recommendations-get-started.md#generative-ai-inference-recommendations-get-started-manage). The stack checks for jobs once, when the delete starts. The delete fails while a job's pod is in the namespace. It also fails while a node used for recommendations benchmarking is on the cluster.

1. If the stack created the load generator's security group, copy the stack's `LoadGeneratorSecurityGroupId` output. You need it after the stack is gone.

1. Delete the stack in the CloudFormation console or with the following command. Replace {{stack-name}} with the name of your stack.

   ```
   aws cloudformation delete-stack --stack-name {{stack-name}}
   ```

1. The stack leaves the following resources in place. Delete each one that nothing else uses:
   + The namespace. The stack never deletes it. On a cluster with task governance, the namespace belongs to your team. Don't delete it. Deleting a namespace deletes everything in it. To delete one that you no longer need, run `kubectl delete namespace {{namespace}}`.
   + The load generator's security group, if the stack created it. The group belongs to the VPC. Another stack in the same VPC might use it. To delete it, run `aws ec2 delete-security-group --group-id {{security-group-id}}`.
   + The cluster's IAM OIDC identity provider. The stack creates one only if the cluster has none. It never deletes one. Other stacks on the cluster might trust it. Your own roles for Kubernetes service accounts might trust it too. Delete it only when nothing uses it. To delete it, run `aws iam delete-open-id-connect-provider --open-id-connect-provider-arn {{provider-arn}}`.
   + One empty benchmark instance group for each instance type that you benchmarked on. Its name starts with `lumen-bench-`. To delete one, run `aws sagemaker update-cluster --cluster-name {{cluster-name}} --instance-groups-to-delete {{instance-group-name}}`. For more information about this operation, see [UpdateCluster](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_UpdateCluster.html).

The stack's cluster-wide Kubernetes objects, such as its PriorityClass, stay while another stack remains on the cluster. Deleting the last stack on the cluster removes them.