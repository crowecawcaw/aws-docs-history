

# Responding to Amazon EMR cluster instance fleet resize timeout events

## Instance fleet resize timeouts
<a name="emr-events-response-timeout-events-overview"></a>

Amazon EMR clusters emit [events](emr-manage-cloudwatch-events.md#emr-cloudwatch-instance-fleet-resize-events) while executing the resize operation for instance fleet clusters. The provisioning timeout events are emitted when Amazon EMR stops provisioning Spot or On-demand capacity for the fleet after the timeout expires. The timeout duration can be configured by the user as part of the [resize specifications](https://docs.aws.amazon.com/emr/latest/APIReference/API_InstanceFleetResizingSpecifications.html) for the instance fleets. In scenarios of consecutive resizes for the same instance fleet, Amazon EMR emits the `Spot provisioning timeout - continuing resize` or `On-Demand provisioning timeout - continuing resize` events when timeout for the current resize operation expires. It then starts provisioning capacity for the fleet's next resize operation.

## Responding to instance fleet resize timeout events
<a name="emr-events-response-timeout-events-rec"></a>

We recommend that you respond to a provisioning timeout event in one of the following ways:
+ Revisit the [resize specifications](https://docs.aws.amazon.com/emr/latest/APIReference/API_InstanceFleetResizingSpecifications.html) and retry the resize operation. As capacity shifts frequently, your clusters will successfully resize as soon as Amazon EC2 capacity becomes available. We recommend that you configure lower values for the timeout duration for jobs that require stricter SLAs.
+ Alternatively, you can either:
  + Launch a new cluster with diversified instance types based on the [best practices for instance and Availability Zone flexibility](emr-flexibility.md#emr-flexibility-types) or
  + Launch a cluster with On-demand capacity
+ For the provisioning timeout - continuing resize event, you can additionally wait for resize operations to be processed. Amazon EMR will continue to sequentially process the resize operations triggered for the fleet, respecting the configured resize specifications.

You can also set up rules or automated responses to this event as described in the next section.

## Assessing a provisioning timeout event
<a name="emr-events-response-timeout-events-ex"></a>

The following Python AWS Lambda function responds to the `Spot Provisioning timeout` event for a task instance fleet. When the cluster is currently `RUNNING` or `WAITING`, it logs a recommendation to review the fleet's capacity and resize specifications. A timeout for additional task capacity doesn't mean that the cluster has failed.

The function only reads cluster information and writes to its logs. It doesn't terminate the cluster, retry a resize, or create a replacement. Review the current fleet capacity and workload requirements before deciding whether to retry the resize. For replacement workflow requirements, see [Before automating cluster replacement](emr-events-response-insuff-capacity.md#emr-events-recovery-considerations).

**To configure the example function**

1. Create a Lambda function with a supported Python runtime in the same account and AWS Region as the cluster. Save the example code as `lambda_function.py` and configure the handler as `lambda_function.lambda_handler`.

1. Set the function's `EMR_CLUSTER_ID` environment variable to the ID of the cluster that you want to monitor.

1. The execution role must have `elasticmapreduce:DescribeCluster` permission for that cluster and permission to send logs to Amazon CloudWatch Logs. For logging permissions, see [Sending Lambda function logs to CloudWatch Logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html).

1. Configure an event rule to invoke the function, as described in [Creating rules for Amazon EMR events with CloudWatch](emr-events-cloudwatch-console.md).

If the cluster lookup fails, the function raises the SDK exception so that Lambda records a failed invocation. It doesn't return a recommendation when cluster information is unavailable.

**Example – Check cluster state after a task fleet provisioning timeout**  

```python
import json
import os

import boto3

CLIENT = boto3.client("emr")
CLUSTER_ID = os.environ["EMR_CLUSTER_ID"]


def lambda_handler(event, context):
    detail = event.get("detail") or {}
    if (
        event.get("source") != "aws.emr"
        or event.get("detail-type") != "EMR Instance Fleet Resize"
        or detail.get("eventCode") != "Spot Provisioning timeout"
        or detail.get("instanceFleetType") != "TASK"
        or detail.get("clusterId") != CLUSTER_ID
    ):
        return {"recommendation": "IGNORE"}

    cluster = CLIENT.describe_cluster(ClusterId=CLUSTER_ID)["Cluster"]
    state = cluster["Status"]["State"]
    recommendation = "NO_ACTION"
    if state in {"RUNNING", "WAITING"}:
        recommendation = "REVIEW_CAPACITY"

    result = {
        "eventId": event.get("id"),
        "eventTime": event.get("time"),
        "clusterId": CLUSTER_ID,
        "clusterState": state,
        "recommendation": recommendation,
    }
    print(json.dumps(result))
    return result
```

`NO_ACTION` means that the cluster isn't in one of the states that this example reviews; it doesn't indicate that the cluster or its workloads are healthy. Repeated or delayed events can produce repeated review recommendations. Check the current fleet information because the event alone doesn't establish whether the capacity problem persists.