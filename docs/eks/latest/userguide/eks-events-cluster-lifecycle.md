

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Cluster lifecycle events

Amazon EKS sends these events when you create or delete a cluster, or start one of the update types listed in the `updateType` field. The detail-type of each event identifies the operation and its outcome.

Some updates complete as soon as you make the API call: `UpgradePolicyUpdate`, `ZonalShiftConfigUpdate`, and `DeletionProtectionUpdate`. For these, Amazon EKS sends only an `EKS Cluster Update Succeeded` event, without an `EKS Cluster Update Started` event. `DescribeUpdate` never shows these updates as `InProgress`.

Version upgrades that Amazon EKS performs on its own at the end of standard or extended support don’t send EKS Cluster Update events, even though they appear in `ListUpdates`. For these upgrades, see [Managed update events](eks-events-managed-update.md).

Events might not arrive in the order that Amazon EKS sent them. To determine the order of events, use the `time` field of each event. For more information, see [AWS service event metadata](https://docs.aws.amazon.com/eventbridge/latest/ref/events-structure.html#event-metadata-ref-time) in the *Amazon EventBridge Events Reference*.

Amazon EKS sends these events to EventBridge with source `aws.eks`:
+  `EKS Cluster Creation Started` 
+  `EKS Cluster Creation Succeeded` 
+  `EKS Cluster Creation Failed` 
+  `EKS Cluster Deletion Started` 
+  `EKS Cluster Deletion Succeeded` 
+  `EKS Cluster Update Started` 
+  `EKS Cluster Update Succeeded` 
+  `EKS Cluster Update Failed` 
+  `EKS Cluster Update Cancelled` 

**Note**  
A cluster that is deleted before EKS starts creating it gets no creation or deletion events. This can happen when you delete a cluster soon after you create it, while its status is still CREATING. In this case, EKS cancels the creation, so the cluster is never built and EKS doesn’t send events for it.  
If EKS has already started creating the cluster, you might instead receive EKS Cluster Creation Started and EKS Cluster Deletion Started, followed by EKS Cluster Deletion Succeeded.

## Event pattern
<a name="_event_pattern"></a>

To match all of these events:

```json
{
  "source": [
    "aws.eks"
  ],
  "detail-type": [
    "EKS Cluster Creation Started",
    "EKS Cluster Creation Succeeded",
    "EKS Cluster Creation Failed",
    "EKS Cluster Deletion Started",
    "EKS Cluster Deletion Succeeded",
    "EKS Cluster Update Started",
    "EKS Cluster Update Succeeded",
    "EKS Cluster Update Failed",
    "EKS Cluster Update Cancelled"
  ]
}
```

## Fields in `detail`
<a name="_fields_in_detail"></a>


| Field | Type | Always present | Description | 
| --- | --- | --- | --- | 
|  `schemaVersion`  | integer | Yes | The version of the schema that defines the fields in this detail object, as a whole number such as 1. | 
|  `eventId`  | string | Yes | A unique identifier for the state change that this event describes. If the same event is delivered more than once, each copy has the same eventId. We recommend that you use this field to identify and discard duplicate events. | 
|  `status`  | string | No | The status after the change that this event reports. For creation and deletion events, this is the cluster status: CREATING, ACTIVE, FAILED, or DELETING. For update events, this is the update status: InProgress, Successful, Failed, or Cancelled. EKS Cluster Deletion Succeeded events don’t include this field. Known values: `CREATING`, `ACTIVE`, `FAILED`, `DELETING`, `InProgress`, `Successful`, `Failed`, `Cancelled`. More values may be added, so ignore values you don’t recognize. | 
|  `message`  | string | No | A one-line, human-readable message. Included in every EKS Cluster Creation Failed and EKS Cluster Update Failed event, even when the event has no error details. | 
|  `updateType`  | string | No | The type of the cluster update that you started, as defined by the update type in the Amazon EKS API. Included in every EKS Cluster Update event. Known values: `VersionUpdate`, `VersionRollback`, `EndpointAccessUpdate`, `LoggingUpdate`, `VpcConfigUpdate`, `AccessConfigUpdate`, `ControlPlaneEgressUpdate`, `RemoteNetworkConfigUpdate`, `AutoModeUpdate`, `ControlPlaneScalingConfigUpdate`, `ControlPlaneComponentConfigUpdate`, `VendedLogsUpdate`, `AssociateIdentityProviderConfig`, `DisassociateIdentityProviderConfig`, `AssociateEncryptionConfig`, `UpgradePolicyUpdate`, `ZonalShiftConfigUpdate`, `DeletionProtectionUpdate`. More values may be added, so ignore values you don’t recognize. | 
|  `updateId`  | string | No | The ID of the update. You can use this ID with the DescribeUpdate API operation to get more details about the update. Included in every EKS Cluster Update event. | 
|  `sourceVersion`  | string | No | The cluster’s Kubernetes minor version before the update, such as 1.33. Included only when updateType is VersionUpdate or VersionRollback. | 
|  `targetVersion`  | string | No | The Kubernetes minor version that the update moves the cluster to, such as 1.34. For a VersionRollback update, this is the version that the cluster rolls back to. Included only when updateType is VersionUpdate or VersionRollback. | 
|  `errors`  | array of object | No | Details about the failure. Each entry has the same format as the ErrorDetail type in the Amazon EKS API. Included in EKS Cluster Update Failed events only when error details are available. | 
|  `errors[].errorCode`  | string | Yes | An error code from the ErrorDetail type in the Amazon EKS API. | 
|  `errors[].errorMessage`  | string | No | A description of the error. | 

## Example events
<a name="_example_events"></a>

### EKS Cluster Creation Started
<a name="eks-event-eks-cluster-creation-started"></a>

```json
{
  "version": "0",
  "id": "12345678-1234-1234-1234-123456789012",
  "detail-type": "EKS Cluster Creation Started",
  "source": "aws.eks",
  "account": "123456789012",
  "time": "2026-01-01T00:00:00Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:eks:us-east-1:123456789012:cluster/my-cluster"
  ],
  "detail": {
    "schemaVersion": 1,
    "eventId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE11111",
    "status": "CREATING"
  }
}
```

### EKS Cluster Creation Succeeded
<a name="eks-event-eks-cluster-creation-succeeded"></a>

```json
{
  "version": "0",
  "id": "12345678-1234-1234-1234-123456789012",
  "detail-type": "EKS Cluster Creation Succeeded",
  "source": "aws.eks",
  "account": "123456789012",
  "time": "2026-01-01T00:00:00Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:eks:us-east-1:123456789012:cluster/my-cluster"
  ],
  "detail": {
    "schemaVersion": 1,
    "eventId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222",
    "status": "ACTIVE"
  }
}
```

### EKS Cluster Creation Failed
<a name="eks-event-eks-cluster-creation-failed"></a>

```json
{
  "version": "0",
  "id": "12345678-1234-1234-1234-123456789012",
  "detail-type": "EKS Cluster Creation Failed",
  "source": "aws.eks",
  "account": "123456789012",
  "time": "2026-01-01T00:00:00Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:eks:us-east-1:123456789012:cluster/my-cluster"
  ],
  "detail": {
    "schemaVersion": 1,
    "eventId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE33333",
    "status": "FAILED",
    "message": "The cluster creation failed. Delete the cluster, then create it again."
  }
}
```

### EKS Cluster Deletion Started
<a name="eks-event-eks-cluster-deletion-started"></a>

```json
{
  "version": "0",
  "id": "12345678-1234-1234-1234-123456789012",
  "detail-type": "EKS Cluster Deletion Started",
  "source": "aws.eks",
  "account": "123456789012",
  "time": "2026-01-01T00:00:00Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:eks:us-east-1:123456789012:cluster/my-cluster"
  ],
  "detail": {
    "schemaVersion": 1,
    "eventId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE44444",
    "status": "DELETING"
  }
}
```

### EKS Cluster Deletion Succeeded
<a name="eks-event-eks-cluster-deletion-succeeded"></a>

```json
{
  "version": "0",
  "id": "12345678-1234-1234-1234-123456789012",
  "detail-type": "EKS Cluster Deletion Succeeded",
  "source": "aws.eks",
  "account": "123456789012",
  "time": "2026-01-01T00:00:00Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:eks:us-east-1:123456789012:cluster/my-cluster"
  ],
  "detail": {
    "schemaVersion": 1,
    "eventId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE55555"
  }
}
```

### EKS Cluster Update Started
<a name="eks-event-eks-cluster-update-started"></a>

```json
{
  "version": "0",
  "id": "12345678-1234-1234-1234-123456789012",
  "detail-type": "EKS Cluster Update Started",
  "source": "aws.eks",
  "account": "123456789012",
  "time": "2026-01-01T00:00:00Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:eks:us-east-1:123456789012:cluster/my-cluster"
  ],
  "detail": {
    "schemaVersion": 1,
    "eventId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE66666",
    "status": "InProgress",
    "updateType": "VersionUpdate",
    "updateId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222",
    "sourceVersion": "1.33",
    "targetVersion": "1.34"
  }
}
```

### EKS Cluster Update Succeeded
<a name="eks-event-eks-cluster-update-succeeded"></a>

```json
{
  "version": "0",
  "id": "12345678-1234-1234-1234-123456789012",
  "detail-type": "EKS Cluster Update Succeeded",
  "source": "aws.eks",
  "account": "123456789012",
  "time": "2026-01-01T00:00:00Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:eks:us-east-1:123456789012:cluster/my-cluster"
  ],
  "detail": {
    "schemaVersion": 1,
    "eventId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE77777",
    "status": "Successful",
    "updateType": "VersionUpdate",
    "updateId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222",
    "sourceVersion": "1.33",
    "targetVersion": "1.34"
  }
}
```

### EKS Cluster Update Failed
<a name="eks-event-eks-cluster-update-failed"></a>

```json
{
  "version": "0",
  "id": "12345678-1234-1234-1234-123456789012",
  "detail-type": "EKS Cluster Update Failed",
  "source": "aws.eks",
  "account": "123456789012",
  "time": "2026-01-01T00:00:00Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:eks:us-east-1:123456789012:cluster/my-cluster"
  ],
  "detail": {
    "schemaVersion": 1,
    "eventId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE88888",
    "status": "Failed",
    "updateType": "VpcConfigUpdate",
    "updateId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222",
    "message": "The cluster update failed. Check the update's errors with DescribeUpdate, then retry.",
    "errors": [
      {
        "errorCode": "SubnetNotFound",
        "errorMessage": "The subnet ID 'subnet-0123456789abcdef0' does not exist."
      }
    ]
  }
}
```

### EKS Cluster Update Cancelled
<a name="eks-event-eks-cluster-update-cancelled"></a>

```json
{
  "version": "0",
  "id": "12345678-1234-1234-1234-123456789012",
  "detail-type": "EKS Cluster Update Cancelled",
  "source": "aws.eks",
  "account": "123456789012",
  "time": "2026-01-01T00:00:00Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:eks:us-east-1:123456789012:cluster/my-cluster"
  ],
  "detail": {
    "schemaVersion": 1,
    "eventId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE99999",
    "status": "Cancelled",
    "updateType": "VersionRollback",
    "updateId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222",
    "sourceVersion": "1.34",
    "targetVersion": "1.33"
  }
}
```