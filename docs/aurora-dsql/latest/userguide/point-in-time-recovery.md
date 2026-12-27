

# Point-in-time recovery for Amazon Aurora DSQL

With point-in-time recovery (PITR), you can protect your Amazon Aurora DSQL data from accidental write or delete operations, such as a bad deployment, an accidental `DROP TABLE`, or an accidental cluster deletion. When you turn it on, Aurora DSQL backs up every change to your cluster. You can then restore the cluster's data, as it was at any point in time within the recovery period, to a new cluster. The source cluster doesn't change.

Point-in-time recovery is separate from AWS Backup. AWS Backup creates full backups on a schedule that you can keep for long periods and copy to other AWS Regions and accounts. Point-in-time recovery keeps a history of every change for up to 35 days so that you can restore to a precise moment, such as just before a bad deployment.

You can use both. For more information about AWS Backup, see [Using AWS Backup with Amazon Aurora DSQL](aws-backup.md).

Point-in-time recovery is off by default.

**Topics**
+ [Point-in-time recovery concepts](#pitr-how-it-works)
+ [Considerations for point-in-time recovery](#pitr-considerations)
+ [Turning on and configuring point-in-time recovery](#pitr-configure)
+ [Restoring a cluster to a point in time](#pitr-restore)
+ [Point-in-time recovery for multi-Region clusters](#pitr-multi-region)
+ [Troubleshooting point-in-time restore failures](#pitr-restore-failures)
+ [Restoring a deleted cluster to a point in time](#pitr-deleted-clusters)
+ [IAM permissions for point-in-time recovery](#pitr-permissions)

## Point-in-time recovery concepts
<a name="pitr-how-it-works"></a>

The following terms describe point-in-time recovery in Aurora DSQL.

Recovery period  
The number of days that you can restore back to, from 1 to 35. To turn point-in-time recovery off, set it to **0**. The API calls this value `recoveryPeriodInDays`.

Recovery window  
The range of times that you can restore to right now. It runs from the earliest recoverable time to the current time. For a deleted cluster, it ends at the deletion time.

Earliest recoverable time  
The oldest point in time that you can restore to. The API reports this value as `recoveryDetails.earliestRecoverableTime`. It's absent while point-in-time recovery is off and while Aurora DSQL is still creating the cluster.

Deletion time  
The last point in time that Aurora DSQL keeps data for the cluster. It's close to the time when you deleted the cluster. The recovery window of a deleted cluster ends at this time. The API reports this value as `deletionTime`. Only clusters in the `DELETING` or `DELETED` status have it.

Recoverable until  
The time until which you can restore a deleted cluster. It's the deletion time plus the recovery period. After this time, you can no longer restore the cluster. The API reports this value as `recoveryDetails.recoverableUntil`. Only clusters in the `DELETING` or `DELETED` status that you can still restore have it.

### How the recovery window changes
<a name="pitr-recovery-window"></a>

The recovery window changes in the following ways:
+ When you turn on point-in-time recovery, the recovery window starts at that time and grows until it reaches the recovery period. For a new cluster, the window starts when the cluster becomes active.
+ When you raise the recovery period, the earliest recoverable time stays where it is. The window grows over time until it reaches the new recovery period.
+ When you lower the recovery period, the earliest recoverable time moves forward right away. You can no longer restore to points in time before it. Raising the recovery period again doesn't bring those points back.
+ When you turn off point-in-time recovery, you can no longer restore the cluster. If you turn it back on later, a new recovery window starts from that time.
+ When a cluster is in the `DELETING` or `DELETED` status, you can lower the recovery period but you can't raise it.

### What a restore copies from the source cluster
<a name="pitr-what-is-restored"></a>

A restore always creates a new cluster with a new ID and endpoint. The new cluster has the source cluster's data as it was at the point in time that you choose.

**Note**  
This section describes point-in-time restores. When you restore a cluster from an AWS Backup backup, the new cluster gets the default values for these settings, not the source cluster's values. To turn on point-in-time recovery for a cluster that you restored from AWS Backup, set its recovery period with `update-cluster`.

If you don't specify the following settings in the restore request, the new cluster gets the source cluster's current values, not the values at the restore time:
+ Advanced monitoring metric groups
+ Deletion protection
+ Encryption key
+ Recovery period
+ Resource-based policy
+ Tags

**Important**  
If you restore to an ephemeral cluster, Aurora DSQL doesn't copy the recovery period. Point-in-time recovery is off for ephemeral clusters, so you can't restore the new cluster to an earlier point in time. For more information about ephemeral clusters, see [Early-access features and ephemeral clusters in Aurora DSQL](ephemeral-clusters.md).

Aurora DSQL copies the source cluster's user-defined tags but not AWS system tags, such as `aws:cloudformation:stack-name`. If you specify tags in the request, Aurora DSQL adds them to the copied tags. When a key appears in both, your value replaces the copied value.

For information about how the restore handles the resource-based policy, see [Resource-based policies on restored clusters](#pitr-resource-based-policy).

A restore copies only the data and the settings in the preceding list. It doesn't copy anything else from the source cluster. If the new cluster needs other settings or resources, set them up on the new cluster yourself.

**Important**  
Confirm that the new cluster has the security settings that you expect. Aurora DSQL copies the source cluster's settings, but some settings might not protect the new cluster the same way. Review the new cluster's tags, resource-based policy, and encryption key after each restore.

### Resource-based policies on restored clusters
<a name="pitr-resource-based-policy"></a>

If you don't specify a resource-based policy in the restore request, the new cluster gets the source cluster's policy.

If a policy copied from the source cluster names the source cluster's Amazon Resource Name (ARN) in a `Resource` element, the policy doesn't work. That ARN doesn't match the new cluster. To prevent a policy that silently does nothing, Aurora DSQL rejects the restore when the copied policy has a `Resource` value that names a specific cluster. To restore, use one of the following options:
+ Write the source cluster's policy with `"Resource": "*"` or `arn:aws:dsql:{{region}}:{{account-id}}:cluster/*`.
+ Specify a policy for the new cluster in the restore request.

For more information about resource-based policies, see [Resource-based policies for Aurora DSQL](resource-based-policies.md).

## Considerations for point-in-time recovery
<a name="pitr-considerations"></a>

Consider the following when you use point-in-time recovery:
+ You can restore from a cluster with a status of `ACTIVE`, `IDLE`, `INACTIVE`, `PENDING_DELETE`, `DELETING`, or `DELETED`.
+ You can't connect to the new cluster until the restore finishes and its status is `ACTIVE`. Restore time depends on the size of the data.
+ The new cluster's own recovery window starts when it becomes active. You can't use the new cluster to restore to a point before that time.
+ Turning off point-in-time recovery or lowering the recovery period doesn't cancel a restore that is already in progress. However, the restore can fail if the point in time is no longer within the source cluster's recovery window.
+ A restore uses the cluster quota for the AWS Region, like any other cluster creation. Deleted clusters that are still within their recovery period also count toward this quota. For more information about cluster quotas, see [Cluster quotas and database limits in Amazon Aurora DSQL](CHAP_quotas.md).
+ A restored cluster shares data encryption keys with its source cluster. This affects how you revoke access to a customer managed AWS KMS key. For more information, see [Revoking customer managed keys for clusters restored with point-in-time recovery](data-encryption.md#pitr-cmk-revocation).
+ The restore point is precise to the nanosecond when you use the `timespec` target, and to the millisecond when you use the `timestamp` target.
+ A restore can fail after it starts, for example if you lose access to an encryption key or the point in time leaves the recovery window. A failed cluster remains until you delete it. For more information, see [Troubleshooting point-in-time restore failures](#pitr-restore-failures).
+ Each peer of a multi-Region cluster has its own recovery period and recovery window. For more information, see [Point-in-time recovery for multi-Region clusters](#pitr-multi-region).
+ By default, a restore chain can include up to 25 successive restores. Restoring a cluster that wasn't itself restored is the first restore, and restoring that new cluster is the second. The count continues even if you delete the earlier clusters in the chain. If a restore would pass the limit, Aurora DSQL rejects the request. To request a higher limit, contact AWS Support. For more information, see [Cluster quotas and database limits in Amazon Aurora DSQL](CHAP_quotas.md).

**Important**  
Point-in-time recovery incurs charges for the backup storage that it uses and for each restore. For more information about pricing, see [Aurora DSQL pricing](https://aws.amazon.com/rds/aurora/dsql/pricing/) on the AWS website.

## Turning on and configuring point-in-time recovery
<a name="pitr-configure"></a>

You can turn on point-in-time recovery when you create a cluster, or later on an existing cluster, by setting the recovery period. For the valid values, see [Point-in-time recovery concepts](#pitr-how-it-works).

For a multi-Region cluster, set the recovery period on each peer cluster. Each Region has its own recovery period and recovery window.

### Console
<a name="pitr-configure-console"></a>

Use the following procedure to turn on point-in-time recovery for an existing cluster, change its recovery period, or turn it off.

**To turn on or change point-in-time recovery for a cluster (console)**

1. Open the Aurora DSQL console at [https://console.aws.amazon.com/dsql/](https://console.aws.amazon.com/dsql/).

1. Choose **Clusters** in the navigation pane, and then choose the cluster.

1. On the **Settings** tab, in the **Point-in-time recovery** section, choose **Edit**.

1. For **Point-in-time recovery**, choose to turn it on or off.

1. If you turned it on, for **Recovery period**, enter a number of days from 1 to 35. For more information, see [Point-in-time recovery concepts](#pitr-how-it-works).

1. Choose **Save changes**.

To turn on point-in-time recovery for a new cluster, set the recovery period in the **Point-in-time recovery** section when you create the cluster.

### AWS CLI
<a name="pitr-configure-cli"></a>

Use the following AWS CLI command to create a cluster with a seven-day recovery period.

```bash,sh,zsh
aws dsql create-cluster --recovery-period-in-days 7
```

Use the following AWS CLI command to change the recovery period of an existing cluster. Replace {{cluster-id}} with the ID of your cluster.

```bash,sh,zsh
aws dsql update-cluster \
    --identifier {{cluster-id}} \
    --recovery-period-in-days 14
```

To turn off point-in-time recovery, set the recovery period to **0** with the following AWS CLI command:

```bash,sh,zsh
aws dsql update-cluster \
    --identifier {{cluster-id}} \
    --recovery-period-in-days 0
```

To view the recovery settings and the earliest recoverable time, use the following AWS CLI command:

```bash,sh,zsh
aws dsql get-cluster \
    --identifier {{cluster-id}} \
    --query recoveryDetails
```

The following is an example response:

```json
{
    "earliestRecoverableTime": "2026-11-05T17:42:10.512000+00:00",
    "recoveryPeriodInDays": 14
}
```

## Restoring a cluster to a point in time
<a name="pitr-restore"></a>

To restore, you create a new cluster and specify the source cluster and a point in time within the source cluster's recovery window. The new cluster's status is `CREATING` until the restore finishes, and then `ACTIVE`.

### Console
<a name="pitr-restore-console"></a>

Use the following procedure to restore a cluster to a point in time. The restore creates a new cluster and doesn't change the source cluster.

**To restore a cluster to a point in time (console)**

1. Open the Aurora DSQL console at [https://console.aws.amazon.com/dsql/](https://console.aws.amazon.com/dsql/).

1. Choose **Clusters** in the navigation pane, and then choose the source cluster.

1. For **Actions**, choose **Restore to a point in time**.

1. Under **Point-in-time recovery**, choose one of the following:
   + **Latest** to restore the most recent recoverable data. For a live cluster, this is the current time. For a deleted cluster, this is the deletion time.
   + **Specify date and time** to restore the data as it was at a time within the recovery window. To undo an unwanted change, choose a time just before the change.

   The console shows times in your browser's local time zone, along with the offset from Coordinated Universal Time.

1. (Optional) Change the settings for the new cluster, such as tags, deletion protection, the AWS KMS key, or the recovery period.

1. Choose **Restore**.

   The new cluster's status is `CREATING` until the restore finishes. This can take several minutes or longer, depending on the size of the data.

   If the status changes to `FAILED`, for more information about the cause, see [Troubleshooting point-in-time restore failures](#pitr-restore-failures). If the console rejects the restore because of the source cluster's resource-based policy, for more information, see [Resource-based policies on restored clusters](#pitr-resource-based-policy).

### AWS CLI
<a name="pitr-restore-cli"></a>

Use the `create-cluster` command with the `--source` parameter. In `pointInTime`, set `sourceClusterIdentifier` to the source cluster's ID or ARN, and set `target` to the point in time.

Specify the target in one of the following forms:

`timestamp`  
An ISO 8601 timestamp, precise to the millisecond.

`timespec`  
Whole `seconds` since the Unix epoch plus `nanoseconds`, from 0 to 999,999,999. Use this form when you need nanosecond precision.

The following AWS CLI command restores a cluster to 10:30 Coordinated Universal Time on November 5, 2026. Replace {{source-cluster-id}} with the ID or ARN of your source cluster.

```bash,sh,zsh
aws dsql create-cluster \
    --source '{
        "pointInTime": {
            "sourceClusterIdentifier": "{{source-cluster-id}}",
            "target": { "timestamp": "2026-11-05T10:30:00.000Z" }
        }
    }'
```

In the `pointInTime` object, use the following fields:
+ `sourceClusterIdentifier` – The ID or ARN of the cluster to restore from.
+ `target` – The point in time to restore to, as a `timestamp` or a `timespec`.

The following AWS CLI command uses a nanosecond-precision target. Replace {{source-cluster-id}} with the ID or ARN of your source cluster.

```bash,sh,zsh
aws dsql create-cluster \
    --source '{
        "pointInTime": {
            "sourceClusterIdentifier": "{{source-cluster-id}}",
            "target": { "timespec": { "seconds": 1793961000, "nanoseconds": 123456789 } }
        }
    }'
```

In the `timespec` target, use the following fields:
+ `seconds` – Whole seconds since the Unix epoch (1970-01-01T00:00:00Z).
+ `nanoseconds` – Nanoseconds after `seconds`, from 0 to 999,999,999. The default is 0.

To override settings that the restore would otherwise copy from the source cluster, add the usual `create-cluster` parameters, such as `--tags`, `--kms-encryption-key`, `--recovery-period-in-days`, `--metric-groups`, or `--deletion-protection-enabled`.

### Monitoring a restore
<a name="pitr-restore-monitor"></a>

During the restore, `get-cluster` returns `creationProgressPercent`, from 0 to 100. The field is absent after the cluster becomes active. To check progress, use the following AWS CLI command. Replace {{new-cluster-id}} with the ID of the new cluster.

```bash,sh,zsh
aws dsql get-cluster \
    --identifier {{new-cluster-id}} \
    --query '{status: status, progress: creationProgressPercent, source: source}'
```

The following is an example response:

```json
{
    "status": "CREATING",
    "progress": 40,
    "source": {
        "pointInTime": {
            "sourceClusterArn": "arn:aws:dsql:aa-example-1:111122223333:cluster/{{source-cluster-id}}"
        }
    }
}
```

A restored cluster keeps the `source` field for its lifetime. A cluster that you didn't restore doesn't have this field. The field shows the source cluster ARN but not the restore time. To find the restore time, check the `CreateCluster` event in AWS CloudTrail. For more information, see [Aurora DSQL management events in CloudTrail](logging-using-cloudtrail.md#cloudtrail-management-events).

To wait until the restore finishes, use the following AWS CLI command:

```bash,sh,zsh
aws dsql wait cluster-active --identifier {{new-cluster-id}}
```

## Point-in-time recovery for multi-Region clusters
<a name="pitr-multi-region"></a>

Each peer in a multi-Region cluster has its own recovery period and recovery window. You can restore a multi-Region cluster in the following ways:

Restore to a single-Region cluster  
Restore one peer as a new single-Region cluster in that peer's Region. You can use that peer's full recovery window. Use this option to restore from further back than the other peers allow. To restore, follow the steps in [Restoring a cluster to a point in time](#pitr-restore).

Restore to a two-peer-Region cluster  
Restore two peers to the same point in time, and then peer the new clusters. Specify the same witness Region for both new clusters. The witness Region can be any other Region that supports multi-Region clusters. If the source is a three-Region cluster, you can restore any two of its peers.

Restore to a three-Region cluster  
Restore all three peers of a three-Region cluster to the same point in time, and then peer the new clusters.

For a multi-Region restore, the point in time must be within the recovery window of every peer that you restore. The effective earliest recoverable time is the latest of those peers' earliest recoverable times.

The following rules apply to multi-Region restores:
+ Point-in-time recovery must be on in every Region that you restore.
+ All restore requests must specify the same point in time. If they don't, the restore fails with `REMOTE_SOURCE_TIME_MISMATCH`.
+ A restored cluster can peer only with other clusters restored from the same multi-Region source. You can't add a restored cluster to an existing multi-Region cluster.
+ A restore restores data only. It doesn't bring back past changes to the multi-Region configuration, such as a peer that you removed.

When you delete one peer of a multi-Region cluster, it stays in the `PENDING_DELETE` status until you delete every other peer. You can restore from a cluster in the `PENDING_DELETE` status to any point in time within its recovery window, up to the current time. The restore includes writes made through every peer cluster. For more information about the `PENDING_DELETE` status, see [Aurora DSQL cluster lifecycle](cluster-lifecycle.md).

**To restore a multi-Region cluster to a two-peer-Region cluster with the AWS CLI**

1. Find the point in time to restore to. Run `get-cluster` on each peer and choose a time after the later of the two `earliestRecoverableTime` values.

1. In the first Region, create a cluster from the first peer. Specify the witness Region. In the following AWS CLI command, replace {{source-peer-1-id}} with the ID of the first source peer.

   ```bash,sh,zsh
   aws dsql create-cluster \
       --region aa-example-1 \
       --multi-region-properties '{"witnessRegion":"aa-example-2"}' \
       --source '{
           "pointInTime": {
               "sourceClusterIdentifier": "{{source-peer-1-id}}",
               "target": { "timestamp": "2026-11-05T10:30:00.000Z" }
           }
       }'
   ```

   Note the ID of the new cluster, which you use as {{new-cluster-1-id}} in the next steps. Its status is `PENDING_SETUP` until you peer it, and then `CREATING` until the restore finishes, which can take some time.

1. In the second Region, create a cluster from the second peer with the same point in time. In the `clusters` list, specify the cluster that you created in the previous step. In the following AWS CLI command, replace {{source-peer-2-id}} and {{new-cluster-1-id}} with your values.

   ```bash,sh,zsh
   aws dsql create-cluster \
       --region aa-example-3 \
       --multi-region-properties '{"witnessRegion":"aa-example-2","clusters":["arn:aws:dsql:aa-example-1:111122223333:cluster/{{new-cluster-1-id}}"]}' \
       --source '{
           "pointInTime": {
               "sourceClusterIdentifier": "{{source-peer-2-id}}",
               "target": { "timestamp": "2026-11-05T10:30:00.000Z" }
           }
       }'
   ```

   Note the ID of the new cluster, which you use as {{new-cluster-2-id}} in the next step.

1. Peer the first cluster with the second by using the following AWS CLI command. Replace {{new-cluster-1-id}} and {{new-cluster-2-id}} with the IDs that you noted in the previous steps.

   ```bash,sh,zsh
   aws dsql update-cluster \
       --region aa-example-1 \
       --identifier {{new-cluster-1-id}} \
       --multi-region-properties '{"witnessRegion":"aa-example-2","clusters":["arn:aws:dsql:aa-example-3:111122223333:cluster/{{new-cluster-2-id}}"]}'
   ```

   The restore runs in both Regions after peering. This can take several minutes or longer, depending on the size of the data. Both clusters become `ACTIVE` when it finishes.

**To restore a three-Region cluster to a three-Region cluster with the AWS CLI**

1. Find the point in time to restore to. Run `get-cluster` on each peer and choose a time after the latest of the three `earliestRecoverableTime` values.

1. In each Region, create a cluster from the source peer in that Region. Specify the same point in time in every command, and set `multiRegionEnabled` to `true`. Don't specify a witness Region or any peers. In the following AWS CLI commands, replace {{source-peer-1-id}}, {{source-peer-2-id}}, and {{source-peer-3-id}} with the IDs of the source peers.

   ```bash,sh,zsh
   aws dsql create-cluster \
       --region aa-example-1 \
       --multi-region-properties '{"multiRegionEnabled":true}' \
       --source '{
           "pointInTime": {
               "sourceClusterIdentifier": "{{source-peer-1-id}}",
               "target": { "timestamp": "2026-11-05T10:30:00.000Z" }
           }
       }'
   
   aws dsql create-cluster \
       --region aa-example-2 \
       --multi-region-properties '{"multiRegionEnabled":true}' \
       --source '{
           "pointInTime": {
               "sourceClusterIdentifier": "{{source-peer-2-id}}",
               "target": { "timestamp": "2026-11-05T10:30:00.000Z" }
           }
       }'
   
   aws dsql create-cluster \
       --region aa-example-3 \
       --multi-region-properties '{"multiRegionEnabled":true}' \
       --source '{
           "pointInTime": {
               "sourceClusterIdentifier": "{{source-peer-3-id}}",
               "target": { "timestamp": "2026-11-05T10:30:00.000Z" }
           }
       }'
   ```

   Note the IDs of the new clusters, which you use as {{new-cluster-1-id}}, {{new-cluster-2-id}}, and {{new-cluster-3-id}} in the next step. The status of each cluster is `PENDING_SETUP` until you peer all three.
**Important**  
If you omit `--multi-region-properties`, Aurora DSQL restores to a single-Region cluster, which you can't peer.

1. Peer the new clusters. Run `update-cluster` in each Region. In every command, specify the same list of all three new cluster ARNs. In the following AWS CLI commands, replace the new cluster IDs with the IDs that you noted in the previous step.

   ```bash,sh,zsh
   aws dsql update-cluster \
       --region aa-example-1 \
       --identifier {{new-cluster-1-id}} \
       --multi-region-properties '{"clusters":["arn:aws:dsql:aa-example-1:111122223333:cluster/{{new-cluster-1-id}}","arn:aws:dsql:aa-example-2:111122223333:cluster/{{new-cluster-2-id}}","arn:aws:dsql:aa-example-3:111122223333:cluster/{{new-cluster-3-id}}"]}'
   
   aws dsql update-cluster \
       --region aa-example-2 \
       --identifier {{new-cluster-2-id}} \
       --multi-region-properties '{"clusters":["arn:aws:dsql:aa-example-1:111122223333:cluster/{{new-cluster-1-id}}","arn:aws:dsql:aa-example-2:111122223333:cluster/{{new-cluster-2-id}}","arn:aws:dsql:aa-example-3:111122223333:cluster/{{new-cluster-3-id}}"]}'
   
   aws dsql update-cluster \
       --region aa-example-3 \
       --identifier {{new-cluster-3-id}} \
       --multi-region-properties '{"clusters":["arn:aws:dsql:aa-example-1:111122223333:cluster/{{new-cluster-1-id}}","arn:aws:dsql:aa-example-2:111122223333:cluster/{{new-cluster-2-id}}","arn:aws:dsql:aa-example-3:111122223333:cluster/{{new-cluster-3-id}}"]}'
   ```

   The restore runs in all three Regions after you update all three clusters. This can take several minutes or longer, depending on the size of the data. All three clusters become `ACTIVE` when it finishes.

For more information about creating multi-Region clusters, see [Configuring multi-Region clusters](configuring-multi-region-clusters.md).

## Troubleshooting point-in-time restore failures
<a name="pitr-restore-failures"></a>

If Aurora DSQL can't complete a restore, the new cluster's status changes to `FAILED`, and `get-cluster` returns the cause in `statusReason.error`. A failed cluster remains and counts toward your cluster quota until you delete it. Aurora DSQL charges a restore fee only when the restore becomes active.

The following table describes the reason codes. For more information about the `get-cluster` response, see [GetCluster](https://docs.aws.amazon.com/aurora-dsql/latest/APIReference/API_GetCluster.html) in the *Amazon Aurora DSQL API Reference*.


| Reason code | Description | 
| --- | --- | 
| SOURCE\_CMK\_INACCESSIBLE | Aurora DSQL can't use the source cluster's customer managed AWS KMS key. | 
| CLUSTER\_CMK\_INACCESSIBLE | Aurora DSQL can't use the customer managed key that you specified for the new cluster. | 
| SOURCE\_TIME\_OUT\_OF\_RANGE | The point in time isn't within the source cluster's recovery window. | 
| REMOTE\_CLUSTER\_SOURCE\_CMK\_INACCESSIBLE | Multi-Region restore only. Aurora DSQL can't use the source cluster's customer managed key in a peer Region. | 
| REMOTE\_CLUSTER\_CMK\_INACCESSIBLE | Multi-Region restore only. Aurora DSQL can't use the new cluster's customer managed key in a peer Region. | 
| REMOTE\_CLUSTER\_SOURCE\_TIME\_OUT\_OF\_RANGE | Multi-Region restore only. The point in time isn't within the recovery window of the source cluster in a peer Region. | 
| REMOTE\_SOURCE\_CLUSTER\_ID\_MISMATCH | Multi-Region restore only. The source clusters aren't all peers of the same multi-Region cluster. | 
| REMOTE\_SOURCE\_TIME\_MISMATCH | Multi-Region restore only. The restore requests specify different points in time. | 
| REMOTE\_SOURCE\_PRESENCE\_MISMATCH | Multi-Region restore only. You created at least one cluster as a restore and at least one of its peers as a new, empty cluster. | 
| INTERNAL\_ERROR | Aurora DSQL couldn't complete the restore because of an internal error. Contact AWS Support. | 

## Restoring a deleted cluster to a point in time
<a name="pitr-deleted-clusters"></a>

When you delete a cluster that has point-in-time recovery turned on, Aurora DSQL keeps it in the `DELETED` status until its recoverable-until time, which is the deletion time plus the recovery period. Until then, you can restore it to a new cluster. The earliest recoverable time keeps moving forward, so each day you can restore to fewer points in time before the deletion time. After the recoverable-until time, Aurora DSQL permanently deletes the cluster and its point-in-time recovery backups, and you can no longer restore it. To permanently delete a deleted cluster sooner, turn off point-in-time recovery for it. If point-in-time recovery is off when you delete a cluster, Aurora DSQL permanently deletes the cluster right away.

A deleted cluster has the following behavior:
+ You can't connect to a deleted cluster.
+ When you delete a cluster, Aurora DSQL deletes all change data capture (CDC) streams attached to it. For more information, see [Change data capture streams](cdc-streams.md).
+ You can restore a deleted cluster up to its deletion time by using point-in-time recovery.
+ You can lower the recovery period of a deleted cluster or turn point-in-time recovery off, which shortens how long Aurora DSQL keeps it. You can't raise the recovery period.
+ You can add and remove tags on a deleted cluster, and view and change its resource-based policy. IAM policies that use tags to control access continue to apply.
+ A deleted cluster counts toward your cluster quota until its recoverable-until time.
+ If a cluster's customer managed AWS KMS key isn't accessible when you delete it, the cluster stays in the `DELETING` status until Aurora DSQL can use the key again, and you can't restore the cluster while it waits. The recovery period counts from the deletion time. If Aurora DSQL still can't use the key at the recoverable-until time, Aurora DSQL permanently deletes the cluster.
+ If you remove a cluster from an AWS CloudFormation template, Aurora DSQL moves the cluster to `DELETED` and CloudFormation stops managing it. Use the AWS CLI or API to restore it.

**Important**  
For a deleted cluster, you pay for point-in-time recovery storage only. You don't pay for cluster storage or compute. To stop the charges, turn off point-in-time recovery. For more information about pricing, see [Aurora DSQL pricing](https://aws.amazon.com/rds/aurora/dsql/pricing/) on the AWS website.

### Finding deleted clusters
<a name="pitr-deleted-find"></a>

By default, `get-cluster` and `list-clusters` exclude deleted clusters. To include them, add `--include-deleted`.

Use the following AWS CLI command to list clusters, including deleted clusters.

```bash,sh,zsh
aws dsql list-clusters --include-deleted
```

Use the following AWS CLI command to view a deleted cluster. Replace {{cluster-id}} with the ID of your cluster.

```bash,sh,zsh
aws dsql get-cluster --identifier {{cluster-id}} --include-deleted
```

For a cluster in the `DELETING` or `DELETED` status, the response includes `deletionTime`. While you can still restore the cluster, it also includes `recoveryDetails.recoverableUntil`. The `recoverableUntil` value is the deletion time plus the recovery period. You can restore the cluster until that time.

The following JSON shows an example response for a deleted cluster:

```json
{
    "identifier": "{{cluster-id}}",
    "status": "DELETED",
    "creationTime": "2026-10-27T00:00:00.000000+00:00",
    "deletionTime": "2026-11-05T00:00:00.000000+00:00",
    "recoveryDetails": {
        "earliestRecoverableTime": "2026-10-29T00:00:00.000000+00:00",
        "recoveryPeriodInDays": 7,
        "recoverableUntil": "2026-11-12T00:00:00.000000+00:00"
    },
    ...
}
```

In the console, the clusters list shows deleted clusters with a status of **Deleted**.

To restore a deleted cluster, follow the steps in [Restoring a cluster to a point in time](#pitr-restore) and use the deleted cluster as the source.

### Deleted multi-Region clusters
<a name="pitr-deleted-multi-region"></a>

Each peer of a deleted multi-Region cluster records its own deletion time. It also keeps its own recovery period. If the peers have different recovery periods, the peer with the shortest period reaches its recoverable-until time first. After that time, that peer is no longer available: its ARN returns a not-found error and you can't restore it. You can only restore the remaining peers. If only one peer remains, you can only restore it as a single-Region cluster. Aurora DSQL permanently deletes the peers after the last peer's recoverable-until time. The remaining peers still show their `multiRegionProperties` as they were when you deleted them.

## IAM permissions for point-in-time recovery
<a name="pitr-permissions"></a>

The following table lists the IAM actions that point-in-time recovery uses.


| Action | Resource | When it's required | 
| --- | --- | --- | 
| dsql:CreateCluster | New cluster | Every restore. | 
| dsql:CreateClusterFromSource | Source cluster | Every restore. With this permission, you don't need dsql:GetCluster or other read permissions on the source cluster, because Aurora DSQL reads the source cluster's data and settings for the restore. | 
| dsql:TagResource | New cluster | When the restore copies tags from the source cluster or you specify tags. | 
| dsql:PutClusterPolicy | New cluster | When the restore copies a resource-based policy from the source cluster or you specify one. | 
| dsql:PutMultiRegionProperties, dsql:AddPeerCluster | New clusters | Multi-Region restores. These are the same permissions that you need to create a multi-Region cluster. For more information, see [Configuring multi-Region clusters](configuring-multi-region-clusters.md). | 
| dsql:UpdateClusterRecoveryConfiguration | Cluster | When you set the recovery period in a CreateCluster or UpdateCluster request. | 

If the source or new cluster uses a customer managed AWS KMS key, you also need permission to use that key. For more information, see [Authorizing use of your AWS KMS key for Aurora DSQL](data-encryption.md#authorizing-kms-key-use).

To control which clusters you can restore from, allow or deny `dsql:CreateClusterFromSource` on specific cluster ARNs, or use the `aws:ResourceTag` condition key. To control who can change recovery settings, allow or deny `dsql:UpdateClusterRecoveryConfiguration`.

For example, the following resource-based policy denies every principal permission to change the recovery settings of the cluster that it's attached to. While the policy is attached, no one can turn off point-in-time recovery or change the recovery period for the cluster. To make changes again, remove the statement from the cluster's resource-based policy.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DenyChangesToRecoveryConfiguration",
            "Effect": "Deny",
            "Principal": "*",
            "Action": "dsql:UpdateClusterRecoveryConfiguration",
            "Resource": "*"
        }
    ]
}
```

For more information about attaching a resource-based policy, see [Resource-based policies for Aurora DSQL](resource-based-policies.md).