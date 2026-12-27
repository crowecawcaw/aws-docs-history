

# Compute node lifecycle events

AWS PCS sends a compute node lifecycle event each time a compute node changes state. A compute node is the AWS PCS representation of a single Amazon EC2 instance in a compute node group. To match compute node events, specify the detail types in the following list. A `Compute Node *` wildcard or a `Compute Node ` prefix also matches compute node group events, which begin with `Compute Node Group `.

**Note**  
The `Compute Node ` detail-type prefix is itself a prefix of the `Compute Node Group ` prefix. Compute node group resource lifecycle events use the `Compute Node Group ` prefix. A `{"prefix": "Compute Node"}` event pattern therefore also matches compute node group events. To match only compute node group events, use the full `Compute Node Group ` prefix, including the trailing space.

## Detail types
<a name="monitoring_eventbridge_compute-node-lifecycle_detail-types"></a>

The `detail-type` field of a compute node lifecycle event is one of the following values:

`Compute Node Launched`  
AWS PCS detected that it successfully created an Amazon EC2 instance for the compute node.

`Compute Node Registered`  
The compute node persisted its initial bootstrap configuration.

`Compute Node Activated`  
The compute daemon started after the compute node's Amazon EC2 instance launched.

`Compute Node Pending Replacement`  
The compute node is marked for replacement. The `reasonCode` identifies why.

`Compute Node Launch Failed`  
AWS PCS attempted to launch an instance but did not obtain one for the compute node.

`Compute Node Terminated`  
AWS PCS terminated the compute node's Amazon EC2 instance. The `reasonCode` identifies why.

`Compute Node Termination Failed`  
AWS PCS attempted to terminate the compute node's Amazon EC2 instance, but the attempt failed.

## Event fields
<a name="monitoring_eventbridge_compute-node-lifecycle_fields"></a>

The `detail.metadata` object identifies the compute node, its compute node group, and its parent cluster. The following table describes its keys.


| Key | Type | Presence | Description | 
| --- | --- | --- | --- | 
| clusterId | String | Always | The cluster id. | 
| clusterName | String | Always | The cluster name. | 
| computeNodeGroupId | String | Always | The compute node group id. | 
| computeNodeGroupName | String | Always | The compute node group name. | 
| schedulerNodeId | String | Always | The scheduler-visible node name, for example compute-1. | 
| instanceId | String | When the compute node has an Amazon EC2 instance | The Amazon EC2 instance id. | 
| instanceType | String | When the compute node has an Amazon EC2 instance | The Amazon EC2 instance type. | 
| subnetId | String | When the compute node has an Amazon EC2 instance | The subnet the instance launched into. | 

The `detail.data` object describes what changed and why. The following table describes its keys.


| Key | Type | Presence | Description | 
| --- | --- | --- | --- | 
| statusCode | String | Always | The node status after the transition. The value depends on the detail type. See the following table. | 
| reasonCode | String | Always | The cause of the transition. This is a stable contract whose valid values depend on the detail type. AWS PCS might add new values, so handle unknown values. | 
| description | String | Always | Human-readable text for the reasonCode. This text is informational and might change. Do not match on it. | 
| ec2ErrorCode | String | Compute Node Launch Failed and Compute Node Termination Failed only | The raw Amazon EC2 error code. It can be absent on either detail type, when the launch or termination failure does not include a raw Amazon EC2 error code. | 

**Note**  
Omitted fields are never set to `null`. When the compute node has an Amazon EC2 instance, the `resources` array also includes the Amazon EC2 instance ARN. All compute node events include the cluster ARN and the compute node group ARN in `resources`. The `metadata` object includes `instanceId`, `instanceType`, and `subnetId` only when the compute node has an Amazon EC2 instance. They are absent on `Compute Node Launch Failed`, and can be absent on other detail types when the node never obtained an instance.

## Status codes and reason codes
<a name="monitoring_eventbridge_compute-node-lifecycle_status-reason"></a>

The following table shows the `data.statusCode` value and the valid `data.reasonCode` values that each detail type carries.


| Detail type | `data.statusCode` | Valid `data.reasonCode` values | 
| --- | --- | --- | 
| Compute Node Launched | LAUNCHED | SCHEDULER\_REQUESTED, MAINTAIN\_MIN\_CAPACITY | 
| Compute Node Registered | REGISTERED | REGISTER\_SUCCESS | 
| Compute Node Activated | ACTIVE | BOOTSTRAP\_SUCCESS | 
| Compute Node Pending Replacement | PENDING\_REPLACEMENT | NODE\_GROUP\_UPDATE, EC2\_HEALTH\_CHECK\_FAILED, EC2\_SCHEDULED\_EVENT | 
| Compute Node Launch Failed | LAUNCH\_FAILED | INSUFFICIENT\_CAPACITY, LIMIT\_EXCEEDED, LAUNCH\_ERROR | 
| Compute Node Terminated | TERMINATED | SCHEDULER\_REQUESTED, UNHEALTHY\_NODE, BOOTSTRAP\_FAILED, EXTERNALLY\_TERMINATED, REPLACEMENT\_REQUESTED, NODE\_GROUP\_DELETION, NODE\_GROUP\_UPDATE | 
| Compute Node Termination Failed | TERMINATE\_FAILED | EC2\_OPERATION\_NOT\_PERMITTED, EC2\_UNAUTHORIZED\_OPERATION, EC2\_ERROR | 

**Note**  
The `statusCode` value can differ in spelling from the detail type. For example, the `Compute Node Termination Failed` event carries the `TERMINATE_FAILED` status code.

**Note**  
When `data.reasonCode` is `EC2_UNAUTHORIZED_OPERATION`, AWS PCS was not authorized to terminate the instance. Check that the `AWSPCSManaged` tag has not been removed from the instance.

## Example events
<a name="monitoring_eventbridge_compute-node-lifecycle_examples"></a>

The following example shows a `Compute Node Launched` event. The `resources` array includes the Amazon EC2 instance ARN.

```json
{
  "version": "0",
  "id": "a1b2c3d4-5678-90ab-cdef-EXAMPLE11111",
  "source": "aws.pcs",
  "detail-type": "Compute Node Launched",
  "account": "111122223333",
  "time": "2026-09-04T06:58:12Z",
  "region": "aa-example-1",
  "resources": [
    "arn:aws:pcs:aa-example-1:111122223333:cluster/pcs_abc123de45",
    "arn:aws:pcs:aa-example-1:111122223333:cluster/pcs_abc123de45/computenodegroup/pcs_abcdef01",
    "arn:aws:ec2:aa-example-1:111122223333:instance/i-1234567890abcdef0"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "clusterId": "pcs_abc123de45",
      "clusterName": "hpc-cluster",
      "computeNodeGroupId": "pcs_abcdef01",
      "computeNodeGroupName": "ng-compute",
      "schedulerNodeId": "compute-1",
      "instanceId": "i-1234567890abcdef0",
      "instanceType": "c6i.xlarge",
      "subnetId": "subnet-0123456789abcdef0"
    },
    "data": {
      "statusCode": "LAUNCHED",
      "reasonCode": "SCHEDULER_REQUESTED",
      "description": "Instance launched to satisfy a scheduler scale-up request."
    }
  }
}
```

The following example shows a `Compute Node Launch Failed` event. Because no instance was obtained, `resources` does not include an instance ARN, and `metadata` does not include `instanceId`, `instanceType`, or `subnetId`.

```json
{
  "version": "0",
  "id": "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222",
  "source": "aws.pcs",
  "detail-type": "Compute Node Launch Failed",
  "account": "111122223333",
  "time": "2026-09-04T06:58:12Z",
  "region": "aa-example-1",
  "resources": [
    "arn:aws:pcs:aa-example-1:111122223333:cluster/pcs_abc123de45",
    "arn:aws:pcs:aa-example-1:111122223333:cluster/pcs_abc123de45/computenodegroup/pcs_abcdef01"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "clusterId": "pcs_abc123de45",
      "clusterName": "hpc-cluster",
      "computeNodeGroupId": "pcs_abcdef01",
      "computeNodeGroupName": "ng-compute",
      "schedulerNodeId": "compute-2"
    },
    "data": {
      "statusCode": "LAUNCH_FAILED",
      "reasonCode": "INSUFFICIENT_CAPACITY",
      "description": "Node did not get an instance because there was not enough capacity available.",
      "ec2ErrorCode": "InsufficientInstanceCapacity"
    }
  }
}
```