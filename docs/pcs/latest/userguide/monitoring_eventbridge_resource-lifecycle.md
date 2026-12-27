

# Resource lifecycle events

AWS PCS sends a resource lifecycle event each time a cluster, queue, or compute node group changes state. This happens when you create, update, or delete the resource. You can use these events to monitor resource state changes and trigger automated responses, such as alerting or starting downstream work. Each event type exists for all three resource types. The resource name prefixes the detail type: `Cluster`, `Queue`, or `Compute Node Group`. For example, a failed queue update produces a `Queue Update Failed` event.

Consistent naming lets one rule pattern cover a category of events. A `Queue *` pattern matches every queue event, a `* Started` pattern matches every in-progress event, and a `* Failed` pattern matches every failure.

## Detail types
<a name="monitoring_eventbridge_resource-lifecycle_detail-types"></a>

In the following list, `<Resource>` is one of `Cluster`, `Queue`, or `Compute Node Group`.

`<Resource> Creation Started`  
AWS PCS accepted a create request and the resource entered the `CREATING` state.

`<Resource> Created`  
The resource finished creating and is `ACTIVE`.

`<Resource> Creation Failed`  
The resource failed to create. `data.errorInfo` identifies why.

`<Resource> Update Started`  
AWS PCS accepted an update request and the resource entered the `UPDATING` state.

`<Resource> Updated`  
The resource finished updating and is `ACTIVE`.

`<Resource> Update Failed`  
The update failed. `data.errorInfo` identifies why.

`<Resource> Deletion Started`  
AWS PCS accepted a delete request and the resource entered the `DELETING` state.

`<Resource> Deleted`  
The delete finished and the resource no longer exists.

`<Resource> Deletion Failed`  
The delete failed. `data.errorInfo` identifies why.

## Event fields
<a name="monitoring_eventbridge_resource-lifecycle_fields"></a>

The `detail.metadata` object identifies the resource and its parent cluster. The following table describes its keys.


| Key | Type | Presence | Description | 
| --- | --- | --- | --- | 
| clusterId | String | Always | The cluster id. For queue and compute node group events, this is the parent cluster. | 
| clusterName | String | Always | The cluster name. | 
| queueId | String | Queue events | The queue id. | 
| queueName | String | Queue events | The queue name. | 
| computeNodeGroupId | String | Compute node group events | The compute node group id. | 
| computeNodeGroupName | String | Compute node group events | The compute node group name. | 

The `detail.data` object describes what changed and why. The following table describes its keys.


| Key | Type | Presence | Description | 
| --- | --- | --- | --- | 
| status | String | Always | The resource status after the transition. | 
| previousStatus | String | All detail types except <Resource> Creation Started | The resource status before the transition. | 
| errorInfo | Array of {code, message} | <Resource> Creation Failed, <Resource> Update Failed, and <Resource> Deletion Failed only | The same entries that the Get API operation returns for the resource at that point. | 

**Note**  
Omitted fields are never set to `null`. Queue events add `queueId` and `queueName` to `metadata` and the queue ARN to `resources`. Compute node group events add `computeNodeGroupId` and `computeNodeGroupName` to `metadata` and the compute node group ARN to `resources`. Cluster events carry only the cluster ARN in `resources`.

## Status values
<a name="monitoring_eventbridge_resource-lifecycle_status-values"></a>

The following table shows the `data.status` and `data.previousStatus` values that each detail type carries.


| Detail type | `data.status` | `data.previousStatus` | 
| --- | --- | --- | 
| <Resource> Creation Started | CREATING | Omitted | 
| <Resource> Created | ACTIVE | CREATING | 
| <Resource> Creation Failed | CREATE\_FAILED | CREATING | 
| <Resource> Update Started | UPDATING | ACTIVE, UPDATE\_FAILED | 
| <Resource> Updated | ACTIVE | UPDATING | 
| <Resource> Update Failed | UPDATE\_FAILED | UPDATING | 
| <Resource> Deletion Started | DELETING | Any status from which deletion is allowed | 
| <Resource> Deleted | DELETED | DELETING | 
| <Resource> Deletion Failed | DELETE\_FAILED | DELETING | 

**Note**  
On a `<Resource> Deleted` event, `data.status` is `DELETED` for every resource type. AWS PCS reports `DELETED` only in this event. It is not a status that the `GetCluster`, `GetQueue`, or `GetComputeNodeGroup` API operation returns, because AWS PCS removes the resource after it is deleted.

## Example events
<a name="monitoring_eventbridge_resource-lifecycle_examples"></a>

The following JSON example shows a `Cluster Created` event. For a cluster event, `resources` contains only the cluster ARN.

```json
{
  "version": "0",
  "id": "a1b2c3d4-5678-90ab-cdef-EXAMPLE11111",
  "source": "aws.pcs",
  "detail-type": "Cluster Created",
  "account": "111122223333",
  "time": "2026-10-06T12:14:03Z",
  "region": "aa-example-1",
  "resources": ["arn:aws:pcs:aa-example-1:111122223333:cluster/pcs_abc123de45"],
  "detail": {
    "version": "1.0.0",
    "metadata": { "clusterId": "pcs_abc123de45", "clusterName": "hpc-cluster" },
    "data": { "previousStatus": "CREATING", "status": "ACTIVE" }
  }
}
```

The following JSON example shows a `Queue Update Failed` event. For a queue event, `resources` contains the cluster ARN followed by the queue ARN.

```json
{
  "version": "0",
  "id": "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222",
  "source": "aws.pcs",
  "detail-type": "Queue Update Failed",
  "account": "111122223333",
  "time": "2026-10-06T12:20:11Z",
  "region": "aa-example-1",
  "resources": [
    "arn:aws:pcs:aa-example-1:111122223333:cluster/pcs_abc123de45",
    "arn:aws:pcs:aa-example-1:111122223333:cluster/pcs_abc123de45/queue/pcs_q789xyz012"
  ],
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "clusterId": "pcs_abc123de45",
      "clusterName": "hpc-cluster",
      "queueId": "pcs_q789xyz012",
      "queueName": "gpu-queue"
    },
    "data": {
      "previousStatus": "UPDATING",
      "status": "UPDATE_FAILED",
      "errorInfo": [
        { "code": "ERROR_CODE", "message": "Error message returned by GetQueue." }
      ]
    }
  }
}
```

The following JSON example shows a `Compute Node Group Creation Failed` event. For a compute node group event, `resources` contains the cluster ARN followed by the compute node group ARN.

```json
{
  "version": "0",
  "id": "a1b2c3d4-5678-90ab-cdef-EXAMPLE33333",
  "source": "aws.pcs",
  "detail-type": "Compute Node Group Creation Failed",
  "account": "111122223333",
  "time": "2026-10-06T12:25:47Z",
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
      "computeNodeGroupName": "ng-compute"
    },
    "data": {
      "previousStatus": "CREATING",
      "status": "CREATE_FAILED",
      "errorInfo": [
        { "code": "ERROR_CODE", "message": "Error message returned by GetComputeNodeGroup." }
      ]
    }
  }
}
```

The following JSON example shows a `Cluster Deleted` event.

```json
{
  "version": "0",
  "id": "a1b2c3d4-5678-90ab-cdef-EXAMPLE44444",
  "source": "aws.pcs",
  "detail-type": "Cluster Deleted",
  "account": "111122223333",
  "time": "2026-10-06T12:30:05Z",
  "region": "aa-example-1",
  "resources": ["arn:aws:pcs:aa-example-1:111122223333:cluster/pcs_abc123de45"],
  "detail": {
    "version": "1.0.0",
    "metadata": { "clusterId": "pcs_abc123de45", "clusterName": "hpc-cluster" },
    "data": { "previousStatus": "DELETING", "status": "DELETED" }
  }
}
```

In the preceding failure examples, the `code` and `message` values are placeholders. Events carry the same codes and messages that the corresponding `Get` operation returns.