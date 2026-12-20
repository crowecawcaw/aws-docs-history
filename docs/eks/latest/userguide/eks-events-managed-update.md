

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Managed update events

Amazon EKS sends these events when an update that Amazon EKS initiates on your cluster starts, succeeds, or fails. These updates include Amazon EKS platform version updates and forced Kubernetes version upgrades.

Events might not arrive in the order that Amazon EKS sent them. To determine the order of events, use the `time` field of each event. For more information, see [AWS service event metadata](https://docs.aws.amazon.com/eventbridge/latest/ref/events-structure.html#event-metadata-ref-time) in the *Amazon EventBridge Events Reference*.

Amazon EKS sends these events to EventBridge with source `aws.eks`:
+  `EKS Managed Update Started` 
+  `EKS Managed Update Succeeded` 
+  `EKS Managed Update Failed` 

## Event pattern
<a name="_event_pattern"></a>

To match all of these events:

```json
{
  "source": [
    "aws.eks"
  ],
  "detail-type": [
    "EKS Managed Update Started",
    "EKS Managed Update Succeeded",
    "EKS Managed Update Failed"
  ]
}
```

## Fields in `detail`
<a name="_fields_in_detail"></a>


| Field | Type | Always present | Description | 
| --- | --- | --- | --- | 
|  `schemaVersion`  | integer | Yes | The version of the schema that defines the fields in this detail object, as a whole number such as 1. | 
|  `eventId`  | string | Yes | A unique identifier for the state change that this event describes. If the same event is delivered more than once, each copy has the same eventId. We recommend that you use this field to identify and discard duplicate events. | 
|  `message`  | string | No | A one-line, human-readable message. Included in every EKS Managed Update Failed event. If a resource or setting in your account caused the failure, this is the error message for that cause, and you need to fix it before AWS retries the update. Otherwise, the message is "This update didn’t complete. AWS will retry automatically." To see every error for the update, call DescribeUpdate with the updateId. | 
|  `updateType`  | string | Yes | The type of update. It names the one object in this event that contains the details of the update. For example, when updateType is PlatformVersion, the details are in the platformVersion object. Known values, each with its own object: `PlatformVersion` (`platformVersion`), `VersionUpdate` (`versionUpdate`). More values may be added, so ignore values you don’t recognize. | 
|  `platformVersion`  | object | No | Details of an Amazon EKS platform version update on your cluster. Present when `updateType` is `PlatformVersion`. | 
|  `platformVersion.updateId`  | string | Yes | The ID of the update. You can use this ID with the DescribeUpdate API operation to get more details about the update. All events for the same update have the same updateId. If an update fails and AWS retries it, the retry is a new update with a new updateId and its own EKS Managed Update Started event. No field links the retry to the failed update. To follow an update across retries, match on the cluster ARN in resources, updateType, and targetVersion. | 
|  `platformVersion.sourceVersion`  | string | Yes | The cluster’s platform version before the update, such as eks.14. | 
|  `platformVersion.targetVersion`  | string | Yes | The platform version that the update moves the cluster to, such as eks.15. | 
|  `platformVersion.status`  | string | No | The status of the update that this event reports: InProgress for EKS Managed Update Started events, Successful for EKS Managed Update Succeeded events, and Failed for EKS Managed Update Failed events. More values may be added, so ignore values you don’t recognize. | 
|  `versionUpdate`  | object | No | Details of a forced Kubernetes minor version upgrade that Amazon EKS performs at the end of standard or extended support. Present when `updateType` is `VersionUpdate`. | 
|  `versionUpdate.updateId`  | string | Yes | The ID of the update. You can use this ID with the DescribeUpdate API operation to get more details about the update. All events for the same update have the same updateId. If an update fails and AWS retries it, the retry is a new update with a new updateId and its own EKS Managed Update Started event. No field links the retry to the failed update. To follow an update across retries, match on the cluster ARN in resources, updateType, and targetVersion. | 
|  `versionUpdate.sourceVersion`  | string | Yes | The cluster’s Kubernetes minor version before the upgrade, such as 1.31. | 
|  `versionUpdate.targetVersion`  | string | Yes | The Kubernetes minor version that the upgrade moves the cluster to, such as 1.32. | 
|  `versionUpdate.status`  | string | No | The status of the update that this event reports: InProgress for EKS Managed Update Started events, Successful for EKS Managed Update Succeeded events, and Failed for EKS Managed Update Failed events. More values may be added, so ignore values you don’t recognize. | 

## Example events
<a name="_example_events"></a>

### EKS Managed Update Started
<a name="eks-event-eks-managed-update-started"></a>

```json
{
  "version": "0",
  "id": "12345678-1234-1234-1234-123456789012",
  "detail-type": "EKS Managed Update Started",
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
    "updateType": "PlatformVersion",
    "platformVersion": {
      "updateId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222",
      "sourceVersion": "eks.14",
      "targetVersion": "eks.15",
      "status": "InProgress"
    }
  }
}
```

### EKS Managed Update Succeeded
<a name="eks-event-eks-managed-update-succeeded"></a>

```json
{
  "version": "0",
  "id": "12345678-1234-1234-1234-123456789012",
  "detail-type": "EKS Managed Update Succeeded",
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
    "updateType": "PlatformVersion",
    "platformVersion": {
      "updateId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222",
      "sourceVersion": "eks.14",
      "targetVersion": "eks.15",
      "status": "Successful"
    }
  }
}
```

### EKS Managed Update Failed
<a name="eks-event-eks-managed-update-failed"></a>

```json
{
  "version": "0",
  "id": "12345678-1234-1234-1234-123456789012",
  "detail-type": "EKS Managed Update Failed",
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
    "updateType": "PlatformVersion",
    "platformVersion": {
      "updateId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222",
      "sourceVersion": "eks.14",
      "targetVersion": "eks.15",
      "status": "Failed"
    },
    "message": "This update didn't complete. AWS will retry automatically."
  }
}
```

```json
{
  "version": "0",
  "id": "12345678-1234-1234-1234-123456789012",
  "detail-type": "EKS Managed Update Failed",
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
    "updateType": "PlatformVersion",
    "platformVersion": {
      "updateId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE55555",
      "sourceVersion": "eks.14",
      "targetVersion": "eks.15",
      "status": "Failed"
    },
    "message": "The subnet ID 'subnet-0123456789abcdef0' does not exist"
  }
}
```