

# Limit the instance types and accelerators for a recommendation job

 These options apply to every recommendation job, with or without a numeric performance target. You set them in [ComputeSpec](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_AIRecommendationComputeSpec.html) when you create the job. 

**Note**  
To set `ResourceLimits`, use the AWS SDK for Python (Boto3) and botocore version 1.45.2 or later, the AWS CLI v2 version 2.44.2 or later, or the latest version of another AWS SDK. An earlier version rejects it as an unknown parameter.

## Name the instance types to compare
<a name="generative-ai-inference-recommendations-limits-instance-types"></a>

 `ComputeSpec.InstanceTypes` takes up to three instance types, and each instance type can appear in it only once. Every instance type that you add is benchmarked in full, so this limit keeps the job's run time and cost predictable. If you don't name any, the job chooses the instance types to evaluate. 

## Limit the accelerators a deployment can use
<a name="generative-ai-inference-recommendations-limits-accelerators"></a>

 To keep a recommendation within a GPU budget, set [ComputeSpec.ResourceLimits.AcceleratorLimits](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_AIRecommendationResourceLimits.html) when you create the job. The job then measures and recommends only configurations that fit the budget. 

 `MaxAcceleratorDevices` is a GPU budget for the whole deployment on one instance type, counted across all its instances and model copies. **It isn't a limit for each copy.** The job chooses how many GPUs each copy uses within the budget. 

 **Example.** A limit of 4 on ml.g6e.48xlarge (8 GPUs for each instance) allows up to four copies that use one GPU each, two copies that use two GPUs each, or one copy that uses four GPUs. The job doesn't measure a layout that uses eight GPUs for one copy. 

```json
"ComputeSpec": {
  "InstanceTypes": ["ml.g6e.12xlarge", "ml.g6e.48xlarge"],
  "ResourceLimits": {
    "AcceleratorLimits": [
      {"Selector": {"InstanceType": "ml.g6e.48xlarge"}, "MaxAcceleratorDevices": 4}
    ]
  }
}
```

 **Why it matters for the load:** if you state a `concurrency`, the deployment may need more copies than the budget allows. The job leaves out an instance type when it can tell up front that its limit is too low to carry your load, or that the load needs more than 1,000 instances. If no instance type is left, the job fails when it starts, before it uses any capacity, and its `FailureReason` says how many devices each instance type needs. 

 The following rules apply. 
+  Each instance type can appear once in `AcceleratorLimits`, and when you set `InstanceTypes` it must be one of them. 
+  An instance type without an entry has no limit. 
+  `AcceleratorLimits` takes up to three entries, one for each instance type. `MaxAcceleratorDevices` must be a whole number from 1 to 8,000. 

## Errors for instance types and accelerator limits
<a name="generative-ai-inference-recommendations-limits-errors"></a>

 `CreateAIRecommendationJob` returns the following errors as a `ValidationException`, except the one marked *At start*. That one is checked when the job starts: the job fails before it uses any capacity, and the message is its `FailureReason`. 


|  Message (excerpt)  |  Cause  |  Solution  | 
| --- | --- | --- | 
|  Each instance type may appear at most once in ComputeSpec.InstanceTypes.  |  The same instance type appears twice in InstanceTypes.  |  Name each instance type once.  | 
|  ComputeSpec.ResourceLimits.AcceleratorLimits names instance type '{{type}}', which is not in ComputeSpec.InstanceTypes.  |  A limit on an instance type that you didn't name.  |  Add the instance type to InstanceTypes, or remove the limit.  | 
|  Each instance type may appear at most once in ComputeSpec.ResourceLimits.AcceleratorLimits.  |  The same instance type appears twice in AcceleratorLimits.  |  Keep one entry for each instance type.  | 
|  MaxAcceleratorDevices must be a whole number of at least 1.  |  MaxAcceleratorDevices isn't a whole number of at least 1. The AWS SDKs and the AWS CLI usually catch this before the request is sent.  |  Use a whole number from 1 to 8,000.  | 
|  MaxAcceleratorDevices must be at most 8,000.  |  MaxAcceleratorDevices is above 8,000. The wording of this error can differ.  |  Use a smaller value, or remove the limit.  | 
|  At start: Unable to make a recommendation within ComputeSpec.ResourceLimits. {{type}} needs at least {{N}} accelerator devices …; MaxAcceleratorDevices is {{M}}.  |  No instance type can hold one copy, or carry the load, within its limit. When the load also can't be carried at all, the message begins with that error instead (see [Errors for the load](generative-ai-inference-recommendations-workload-config.md#generative-ai-inference-recommendations-workload-config-load-errors)), followed by the same sentence for each limited instance type.  |  Raise MaxAcceleratorDevices to at least {{N}}, or, when the message says that the devices are needed to carry the load, lower concurrency (or concurrency\_min).  | 