

# AWS Elemental Inference function quotas

The following quotas and limits apply to functions. To request an increase to a quota that you can change, see [Quotas for AWS Elemental Inference](quotas.md).

**Important**  
The quotas that most often limit a function in practice are not Elemental Inference quotas at all. They are your account's Amazon Bedrock quotas for the model you chose — requests per minute and tokens per minute — because the invocation runs in your account. A function on a short interval is a continuous workload against those quotas. For more information, see [Costs and throughput](functions-costs.md).

## Output quotas
<a name="functions-quotas-outputs"></a>

The following table lists the quotas for the outputs of a feed.


| Quota or limit | Default | Adjustable | 
| --- | --- | --- | 
| Enabled function outputs per feed | 2 | Yes | 
| Enabled outputs per feed, of all types | 5 | No | 
| Total outputs per feed, enabled and disabled | 30 | No | 

Every enabled output on a feed counts against the per-feed output quotas, whichever service created it, and a function output counts against both the function-output quota and the all-types quota. A feed that AWS Elemental MediaLive set up for event clipping and smart subtitles is already using two of its five enabled outputs.

The quota for enabled function outputs per feed isn't listed in Service Quotas. To request an increase to it, follow the instructions in [Quotas for AWS Elemental Inference](quotas.md) for a quota that isn't available in Service Quotas.

## Function and expression limits
<a name="functions-quotas-limits"></a>

The following table lists the limits for a function and for each of its runs.


| Quota or limit | Default | Adjustable | 
| --- | --- | --- | 
| Interval of a fixed-interval trigger | 1–60 seconds (4–60 seconds for a function whose eventBridgeDelivery is ENABLED) | No | 
| Frames per run | 1–64 | No | 
| Size of a resized frame | Width up to 1,280 pixels, height up to 720 pixels | No | 
| Length of each expression | 5,120 characters | No | 
| Length of a function description | 1,024 characters | No | 
| Length of a model ID or ARN | 2,048 characters | No | 
| Size of the request after media substitution | 25 MB | No | 
| Model invocation timeout | 25 seconds. On a live feed, an invocation can be given less time when its run has less time left. | No | 
| Processing limit for live feeds | The limit is based on how far a run is behind the media that the feed has received: about 55 seconds of media past the end of the run's window. For a clip trigger, it also allows for the clipping output's buffering. An overdue run can be abandoned without storing a result. The limit isn't a guaranteed time to a result. | No | 