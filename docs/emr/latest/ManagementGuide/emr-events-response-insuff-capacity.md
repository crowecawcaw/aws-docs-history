

# Responding to Amazon EMR cluster insufficient instance capacity events

## Insufficient instance capacity
<a name="emr-events-response-insuff-capacity-overview"></a>

Amazon EMR clusters return the event code `EC2 provisioning - Insufficient Instance Capacity` when the selected Availability Zone doesn't have enough capacity to fulfill your cluster start or resize request. The event emits periodically with both instance groups and instance fleets if Amazon EMR repeatedly encounters insufficient capacity exceptions and can't fulfill your provisioning request for a cluster start or cluster resize operation.

This page describes how you can best respond to this event type when it occurs for your EMR cluster.

## Recommended response to an insufficient capacity event
<a name="emr-events-response-insuff-capacity-rec"></a>

We recommend that you respond to an insufficient-capacity event in one of the following ways:
+ Wait for capacity to recover. Capacity shifts frequently, so an insufficient capacity exception can recover on its own. Your clusters will start or finish resizing as soon as Amazon EC2 capacity becomes available.
+ Alternatively, you can terminate your cluster, modify your instance type configurations, and create a new cluster with the updated cluster configuration request. For more information, see [Availability Zone flexibility for an Amazon EMR cluster](emr-flexibility.md).

You can also set up rules or automated responses to an insufficient capacity event, as described in the next section.

## Assessing an insufficient capacity event
<a name="emr-events-response-insuff-capacity-ex"></a>

The following Python AWS Lambda function checks an insufficient capacity event for a primary or core instance group. It logs a recommendation to review capacity when the cluster is still in `STARTING` or `BOOTSTRAPPING` at least 20 minutes after creation. This threshold measures time since cluster creation, not how long the capacity error has persisted. Adjust the threshold for your workload.

The function only reads cluster information and writes to its logs. It doesn't terminate a cluster or create a replacement. Capacity can recover while an event is being delivered, so review current capacity and workload status before you take action. For cluster states, see [Understanding the cluster lifecycle](emr-overview.md#emr-overview-cluster-lifecycle).

**To configure the example function**

1. Create a Lambda function with a supported Python runtime in the same account and AWS Region as the cluster. Save the example code as `lambda_function.py` and configure the handler as `lambda_function.lambda_handler`.

1. Set the function's `EMR_CLUSTER_ID` environment variable to the ID of the cluster that you want to monitor.

1. The execution role must have `elasticmapreduce:DescribeCluster` permission for that cluster and permission to send logs to Amazon CloudWatch Logs. For logging permissions, see [Sending Lambda function logs to CloudWatch Logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html).

1. Configure an event rule to invoke the function, as described in [Creating rules for Amazon EMR events with CloudWatch](emr-events-cloudwatch-console.md).

If the cluster lookup fails, the function raises the SDK exception so that Lambda records a failed invocation. It doesn't return a recommendation when cluster information is unavailable.

**Example – Check cluster startup after an insufficient capacity event**  

```python
import json
import os
from datetime import datetime, timedelta, timezone

import boto3

CLIENT = boto3.client("emr")
CLUSTER_ID = os.environ["EMR_CLUSTER_ID"]
STARTUP_REVIEW_AFTER = timedelta(minutes=20)


def lambda_handler(event, context):
    detail = event.get("detail") or {}
    if (
        event.get("source") != "aws.emr"
        or event.get("detail-type") != "EMR Instance Group Provisioning"
        or detail.get("eventCode")
        != "EC2 provisioning - Insufficient Instance Capacity"
        or detail.get("instanceGroupType") not in {"MASTER", "CORE"}
        or detail.get("clusterId") != CLUSTER_ID
    ):
        return {"recommendation": "IGNORE"}

    cluster = CLIENT.describe_cluster(ClusterId=CLUSTER_ID)["Cluster"]
    status = cluster["Status"]
    state = status["State"]
    recommendation = "NO_ACTION"
    if state in {"STARTING", "BOOTSTRAPPING"}:
        created = status["Timeline"]["CreationDateTime"]
        if datetime.now(timezone.utc) - created >= STARTUP_REVIEW_AFTER:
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

The event value `MASTER` identifies the primary instance group. `NO_ACTION` means that this example's startup review conditions aren't met; it doesn't indicate that the cluster or its workloads are healthy. Repeated events can produce repeated log entries, but the function doesn't change cluster resources.

### Before automating cluster replacement
<a name="emr-events-recovery-considerations"></a>

If you extend event handling to replace clusters, use a separate recovery workflow with the following controls:

1. Confirm that the workflow manages the affected cluster. Recheck its current state, capacity, and running steps before making changes. An event might describe a condition that has already recovered. A task fleet resize timeout alone doesn't justify terminating a running cluster.

1. Store recovery progress durably and allow only one recovery operation for the affected cluster at a time. Handle repeated events and concurrent function invocations. Deduplicating by event ID alone doesn't cover separate events for the same capacity problem.

1. Build the replacement request from your saved cluster configuration. Preserve the release, applications, roles, security configuration, network settings, bootstrap actions, logging, and required capacity. Plan how to recover data and resume work, including steps that might have already completed. Change only the capacity settings that you intend to change.

1. If replacement requires terminating the original cluster, respect termination protection and wait for `TERMINATED` or `TERMINATED_WITH_ERRORS` before creating its replacement. Set a time limit for the wait and stop the workflow for review if termination fails or doesn't finish in time.

   Record the replacement cluster ID. If a create request times out or its response is lost, check whether it created a cluster. Resolve that outcome before submitting another request. Pause for review if you can't determine the outcome.

For termination behavior, see [Terminate an Amazon EMR cluster in the starting, running, or waiting states](UsingEMR_TerminateJobFlow.md).