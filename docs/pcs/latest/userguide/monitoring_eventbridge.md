

# Monitoring AWS PCS events with Amazon EventBridge

With AWS Parallel Computing Service (AWS PCS), you receive events in EventBridge when cluster, queue, compute node group, and compute node resources change state. EventBridge delivers these events on a best-effort basis. EventBridge can also deliver an event more than once, and events can arrive out of order. To process each change once, deduplicate on the event `id`. A redelivered event keeps its `id`, and each separate state change has its own. You create rules that match incoming events. EventBridge routes each matched event to targets, such as AWS Lambda functions and Amazon Simple Notification Service topics. For more information about EventBridge, see [Amazon EventBridge User Guide](https://docs.aws.amazon.com/eventbridge/latest/userguide/). For more information about writing the event patterns that rules use to match events, see [Creating event patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html) in the *Amazon EventBridge User Guide*.

**Note**  
The AWS PCS event schema is additive. AWS PCS might add new event types, fields, and values in the future. Applications that deserialize AWS PCS event JSON must tolerate unknown properties and unknown enumeration values so that they keep working as the schema grows.

## Event structure
<a name="monitoring_eventbridge_structure"></a>

All AWS PCS events use the standard EventBridge event envelope. For a description of the common envelope fields, such as `id`, `time`, and `resources`, see [AWS service event metadata](https://docs.aws.amazon.com/eventbridge/latest/ref/events-structure.html) in the *Amazon EventBridge User Guide*. For all AWS PCS events, the `source` field is `aws.pcs`.

The `detail` object of every AWS PCS event has three top-level fields.


| Field | Type | Presence | Description | 
| --- | --- | --- | --- | 
| version | String | Always | The version of the detail payload, in major.minor.patch format. The initial version is 1.0.0. Accept compatible additive changes, and do not require an exact value. | 
| metadata | Object | Always | Identifies the resource and its parent cluster. | 
| data | Object | Always | Describes what changed and why. | 

**Topics**
+ [Event structure](#monitoring_eventbridge_structure)
+ [Resource lifecycle events](monitoring_eventbridge_resource-lifecycle.md)
+ [Compute node lifecycle events](monitoring_eventbridge_compute-node-lifecycle.md)
+ [Example rule patterns](#monitoring_eventbridge_rule-patterns)

## Example rule patterns
<a name="monitoring_eventbridge_rule-patterns"></a>

The following examples show event patterns that you can use in EventBridge rules to match AWS PCS events. Each pattern includes `account`, `region`, and `source` so that it does not over-match in cross-account or cross-Region setups.

In each of the following example patterns, replace `111122223333` with your account ID, `aa-example-1` with your Region, and the example ARNs and resource IDs (such as `pcs_abc123de45`) with your own values.

The following EventBridge event pattern alerts on any failure in a cluster. Replace the placeholder account ID, Region, and resource ARN with your own values:

```json
{
  "account": ["111122223333"],
  "region": ["aa-example-1"],
  "source": ["aws.pcs"],
  "detail-type": [{ "suffix": "Failed" }],
  "resources": ["arn:aws:pcs:aa-example-1:111122223333:cluster/pcs_abc123de45"]
}
```

This pattern matches every `* Failed` event for the cluster, including the `Compute Node Launch Failed` and `Compute Node Termination Failed` events.

The following EventBridge event pattern matches a cluster becoming ready, for example to start downstream setup. Replace the placeholder account ID and Region with your own values:

```json
{
  "account": ["111122223333"],
  "region": ["aa-example-1"],
  "source": ["aws.pcs"],
  "detail-type": ["Cluster Created"]
}
```

The following EventBridge event pattern catches compute node group creation failures. Replace the placeholder account ID and Region with your own values:

```json
{
  "account": ["111122223333"],
  "region": ["aa-example-1"],
  "source": ["aws.pcs"],
  "detail-type": ["Compute Node Group Creation Failed"]
}
```

The following EventBridge event pattern matches resource deletions, for example to clean up external records. Replace the placeholder account ID and Region with your own values:

```json
{
  "account": ["111122223333"],
  "region": ["aa-example-1"],
  "source": ["aws.pcs"],
  "detail-type": [{ "suffix": "Deleted" }]
}
```

The following EventBridge event pattern tracks every update failure across resource types by matching on status. Replace the placeholder account ID and Region with your own values:

```json
{
  "account": ["111122223333"],
  "region": ["aa-example-1"],
  "source": ["aws.pcs"],
  "detail": { "data": { "status": ["UPDATE_FAILED"] } }
}
```

The following EventBridge event pattern alerts on capacity shortfalls for one compute node group. Replace the placeholder account ID, Region, and resource ARN with your own values:

```json
{
  "account": ["111122223333"],
  "region": ["aa-example-1"],
  "source": ["aws.pcs"],
  "detail-type": ["Compute Node Launch Failed"],
  "resources": ["arn:aws:pcs:aa-example-1:111122223333:cluster/pcs_abc123de45/computenodegroup/pcs_abcdef01"],
  "detail": { "data": { "reasonCode": ["INSUFFICIENT_CAPACITY"] } }
}
```

The following EventBridge event pattern alerts on compute node failures in a cluster. Replace the placeholder account ID, Region, and resource ARN with your own values:

```json
{
  "account": ["111122223333"],
  "region": ["aa-example-1"],
  "source": ["aws.pcs"],
  "detail-type": ["Compute Node Launch Failed", "Compute Node Termination Failed"],
  "resources": ["arn:aws:pcs:aa-example-1:111122223333:cluster/pcs_abc123de45"]
}
```

It lists the two compute node failure detail types explicitly. A `Compute Node * Failed` wildcard would also match compute node group failures, such as `Compute Node Group Creation Failed`. Bootstrap failures are delivered as `Compute Node Terminated` with reason code `BOOTSTRAP_FAILED`. The next example captures those.

The following EventBridge event pattern catches nodes that fail bootstrap, such as from a bad AMI or launch template. Replace the placeholder account ID and Region with your own values:

```json
{
  "account": ["111122223333"],
  "region": ["aa-example-1"],
  "source": ["aws.pcs"],
  "detail-type": ["Compute Node Terminated"],
  "detail": { "data": { "reasonCode": ["BOOTSTRAP_FAILED"] } }
}
```

The following EventBridge event pattern matches compute nodes that AWS PCS will replace for Amazon EC2 maintenance, so you can drain their jobs first. Replace the placeholder account ID and Region with your own values:

```json
{
  "account": ["111122223333"],
  "region": ["aa-example-1"],
  "source": ["aws.pcs"],
  "detail-type": ["Compute Node Pending Replacement"],
  "detail": { "data": { "reasonCode": ["EC2_SCHEDULED_EVENT"] } }
}
```

The following EventBridge event pattern matches all compute node group lifecycle events, for example for a dashboard. Use the full `Compute Node Group ` prefix, with the trailing space, so the pattern does not also match compute node events.

Replace the placeholder account ID and Region with your own values:

```json
{
  "account": ["111122223333"],
  "region": ["aa-example-1"],
  "source": ["aws.pcs"],
  "detail-type": [{ "prefix": "Compute Node Group " }]
}
```