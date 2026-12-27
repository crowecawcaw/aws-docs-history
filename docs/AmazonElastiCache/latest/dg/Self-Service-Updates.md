

# Service updates in ElastiCache

ElastiCache automatically monitors your fleet of caches, clusters, and nodes to apply service updates as they become available. Service updates for serverless caches are automatically and transparently applied. For node-based clusters, you set up a predefined maintenance window. Critical security updates will automatically be applied in these maintenance windows. All other updates will be available via a self-service update. 

With self-service updates, you control when and which updates are applied to your node-based clusters. You can also monitor the progress of these updates to your selected ElastiCache cluster in real time. 

**Topics**
+ [Managing service updates for node-based clusters](#managing-updates)

## Managing service updates for node-based clusters
<a name="managing-updates"></a>

ElastiCache service updates for node-based clusters are released on a regular basis. If you have one or more qualifying node-based clusters for those service updates, you receive notifications through email, SNS, the Personal Health Dashboard (PHD), and Amazon CloudWatch events when the updates are released. The updates are also displayed on the **Service Updates** page on the ElastiCache console. By using this dashboard, you can view all the service updates and their status for your ElastiCache fleet. Service updates for serverless caches are transparently applied and cannot be managed via **Service Updates**. 

You control when to apply an update before an auto-update starts. There are three types of service updates:
+ **security-update**: Includes the latest security patches. We strongly recommend that you apply security updates as soon as possible to ensure that your ElastiCache clusters are always up-to-date with the latest security patches. Security updates apply to the node platform, not to a specific engine version. ElastiCache releases separate security updates for Intel-based and Arm-based node types.
+ **engine-update**: Includes patches or minor engine version updates related to performance or stability optimizations for your current engine version. Engine updates can also fix security issues in the engine. For more information about the engine CVEs that ElastiCache addresses, see [Common Vulnerabilities and Exposures (CVE): Security vulnerabilities addressed in ElastiCache](cve.md).
+ **engine-major-version-update**: Includes a major version or engine type change, typically due to your current engine version reaching its end of life. We recommend that you carefully review the version compatibility notes from the [Engine versions and upgrading in ElastiCache](engine-versions.md) before applying such updates. These updates are non-cumulative. For more information, see [Applying the service updates](#applying-updates).

**Note**  
On distributed KV caching clusters (`cache.i8ge.48xlarge`), a service update or engine upgrade removes all stored objects. Apply updates in a maintenance window, and expect the cache to be empty after the update. For more information, see [Requirements and limits for distributed KV caching](distributed-kv-caching-limits.md).

The following sections explore these options in detail.

### Applying the service updates
<a name="applying-updates"></a>

You can start applying the service updates to your fleet from the time that the updates have an **available** status. Service updates are cumulative. In other words, any updates that you haven't applied yet are included with your latest update.

The exception is the **engine-major-version-update** type, which is non-cumulative. Later **security-update** or **engine-update** service updates don't include it. Applying those service updates doesn't change your engine major version or engine type. To change them, apply the **engine-major-version-update** service update or upgrade your engine version.

Check the service update description for other exceptions.

If a service update has auto-update enabled, you can choose to take no action when it becomes available. ElastiCache will schedule to apply the update during one of your clusters' upcoming maintenance windows after the **Auto-update start date**. You will receive related notifications for each stage of the update.

If a service update doesn't have auto-update enabled, you choose whether to apply it. To skip an optional update, don't apply it. You can apply the update until the service update end date. After that date, the update status changes to **expired**.

In the AWS CLI and the ElastiCache API, the `AutoUpdateAfterRecommendedApplyByDate` field shows whether auto-update is enabled. The `ServiceUpdateEndDate` field shows the end date.

**Note**  
You can apply only those service updates that have an **available** or **scheduled** status.

For more information about reviewing and applying any service-specific updates to applicable ElastiCache clusters, see [Applying the service updates using the console](#applying-updates-console-APIReferenceconsole).

When a new service update is available for one or more of your ElastiCache clusters, you can use the ElastiCache console, API, or AWS CLI to apply the update. The following sections explain the options that you can use to apply updates.

#### Applying the service updates using the console
<a name="applying-updates-console-APIReferenceconsole"></a>

To view the list of available service updates, along with other information, go to the **Service Updates** page in the console.

1. Sign in to the AWS Management Console and open the Amazon ElastiCache console at [https://console.aws.amazon.com/elasticache/](https://console.aws.amazon.com/elasticache/).

1. On the navigation pane, choose **Service Updates**.

1. Under **Service updates** you can view the following:
   + **Service update name**: The unique name of the service update
   + **Update type**: The type of the service update, which is one of **security-update**, **engine-update** or **engine-major-version-update**
   + **Update severity**: The priority of applying the update:
     + **critical:** We recommend that you apply this update immediately (within 14 days or less).
     + **important:** We recommend that you apply this update as soon as your business flow allows (within 30 days or less).
     + **medium:** We recommend that you apply this update as soon as you can (within 60 days or less).
     + **low:** We recommend that you apply this update as soon as you can (within 90 days or less).
   + **Engine version**: If the update type is engine-update, the engine version that is being updated.
   + ** Release Date**: When the update is released and available to apply on your clusters.
   + ** Recommended Apply By Date**: ElastiCache guidance date to apply the updates by.
   + **Auto-update after due date**: Indicates whether ElastiCache automatically schedules the service update to apply during your cluster's maintenance window after the Recommended Apply By Date passes. ElastiCache sets this value based on the criticality of the patch. You cannot modify this value. If the value is `Yes`, ElastiCache schedules the update automatically. If the value is `No`, ElastiCache does not automatically apply the update after the due date, and you can manually apply it or choose not to apply it.
   + **Status**: The status of the update, which is one of the following:
     + **available:** The update is available for requisite clusters.
     + **complete:** The update has been applied.
     + **cancelled:** The update has been canceled and is no longer necessary.
     + **expired:** The update is no longer available to apply.

1. Choose an individual update (not the button to its left) to view details of the service update.

   In the **Cluster update status** section, you can view a list of clusters where the service update has not been applied or has just been applied recently. For each cluster, you can view the following:
   + **Cluster name**: The name of the cluster
   + **Nodes updated:** The ratio of individual nodes within a specific cluster that were updated or remain available for the specific service update.
   + **Update Type**: The type of the service update, which is one of **security-update** or **engine-update**
   + **Status**: The status of the service update on the cluster, which is one of the following:
     + *available*: The update is available for the requisite cluster.
     + *in-progress*: The update is being applied to this cluster.
     + *scheduled*: The update date has been scheduled.
     + *complete*: The update has been successfully applied. Cluster with a complete status will be displayed for 7 days after its completion.

     If you chose any or all of the clusters with the **available** or **scheduled** status, and then chose **Apply now**, the update will start being applied on those clusters.

#### Applying the service updates using the AWS CLI
<a name="applying-updates-cli"></a>

After you receive notification that service updates are available, you can inspect and apply them using the AWS CLI:
+ To retrieve a description of the service updates that are available, run the following command:

  ```
  aws elasticache describe-service-updates --service-update-status available
  ```

  For more information, see [describe-service-updates](https://docs.aws.amazon.com/cli/latest/reference/elasticache/describe-service-updates.html). 
+ To apply a service update on a list of replication groups, run the following command:

  ```
  aws elasticache batch-apply-update-action \
    --service-update-name {{my-service-update}} \
    --replication-group-ids {{my-replication-group-1 my-replication-group-2}}
  ```

  For a cache cluster, run the following command:

  ```
  aws elasticache batch-apply-update-action \
    --service-update-name {{my-service-update}} \
    --cache-cluster-ids {{my-cache-cluster-1 my-cache-cluster-2}}
  ```

  For more information, see [batch-apply-update-action](https://docs.aws.amazon.com/cli/latest/reference/elasticache/batch-apply-update-action.html). 

### Verifying that service updates are applied
<a name="verifying-self-service-updates"></a>

You can use the ElastiCache console or the AWS CLI to verify which service updates your node-based clusters have.

#### Verifying service updates using the console
<a name="verifying-self-service-updates-console"></a>

You can verify your ElastiCache for Valkey or Redis OSS clusters are running the latest service update by following these steps:

1. Choose an applicable cluster on the **Valkey or Redis OSS caches** page

1. Choose **Service updates** in the navigation pane to see the applicable service updates for that cluster, if any.

If the console displays a list of service updates, you can select the service update and choose **Apply now**.

![Service updates console screenshot 1.](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/images/service-updates-1.png)


If the console displays “No service updates found”, it means the ElastiCache for Valkey or Redis OSS cluster already has the latest service update applied.

![Service updates console screenshot 2.](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/images/service-updates-2.png)


#### Verifying service updates using the AWS CLI
<a name="verifying-self-service-updates-cli"></a>

The `describe-service-updates` command lists service updates, but it doesn't show whether a cluster has an update. To check the status of each update on a cluster, use the `describe-update-actions` command. Each update action pairs one service update with one cluster.
+ To list the update actions for a replication group, run the following AWS CLI command. Replace {{my-replication-group}} with the ID of your replication group.

  ```
  aws elasticache describe-update-actions \
    --replication-group-ids {{my-replication-group}} \
    --query 'UpdateActions[].[ServiceUpdateName,ServiceUpdateType,UpdateActionStatus,NodesUpdated]' \
    --output table
  ```

  For a cache cluster, use `--cache-cluster-ids` instead of `--replication-group-ids`. By default, the command returns update actions for service updates with an `available` status. To include other service updates, use the `--service-update-status` option.

  In the output, `UpdateActionStatus` is `complete` when the update is applied to all nodes in the cluster. `NodesUpdated` shows how many nodes have the update, for example, `6/6`.
+ To find the clusters that don't have a specific service update yet, filter by update action status. You must specify `--service-update-name` when you use `--update-action-status`. Replace {{my-service-update}} with the name of the service update.

  ```
  aws elasticache describe-update-actions \
    --service-update-name {{my-service-update}} \
    --update-action-status not-applied scheduled scheduling waiting-to-start in-progress stopping stopped
  ```

  Valid update action status values are `not-applied`, `waiting-to-start`, `in-progress`, `stopping`, `stopped`, `complete`, `scheduling`, `scheduled`, and `not-applicable`.

  Use either `--service-update-name` or `--service-update-status`, but not both.
+ To view the status of each node, add the `--show-node-level-update-status` option. The output includes the `NodeUpdateStatus` field for each node. For updated nodes, the `NodeUpdateInitiatedBy` field shows whether you or the system started the update. Replace {{my-service-update}} and {{my-replication-group}} with your own values.

  ```
  aws elasticache describe-update-actions \
    --service-update-name {{my-service-update}} \
    --replication-group-ids {{my-replication-group}} \
    --show-node-level-update-status
  ```

For more information about this command, see [describe-update-actions](https://docs.aws.amazon.com/cli/latest/reference/elasticache/describe-update-actions.html) in the AWS CLI Command Reference.

### Stopping the service updates
<a name="stopping-self-service-updates"></a>

You can stop updates to clusters if needed. For example, you might want to stop updates if you have an unexpected surge to your clusters that are undergoing updates. Or you might want to stop updates if they're taking too long and interrupting your business flow at a peak time.

The [Stopping](https://docs.aws.amazon.com/AmazonElastiCache/latest/APIReference/API_BatchStopUpdateAction.html) operation immediately interrupts all updates to those clusters and any nodes that are yet to be updated. It continues to completion any nodes that have an **in progress** status. However, it ceases updates to other nodes in the same cluster that have an **update available** status and reverts them to a **Stopping** status.

When the **Stopping** workflow is complete, the nodes that have a **Stopping** status change to a **Stopped** status. Depending on the workflow of the update, some clusters won't have any nodes updated. Other clusters might include some nodes that are updated and others that still have an **update available** status. 

You can return later to finish the update process as your business flows permit. In this case, choose the applicable clusters that you want to complete updates on, and then choose **Apply Now**. For more information, see [Applying the service updates](#applying-updates). 

#### Using the console
<a name="stopping-updates-console"></a>

You can interrupt a service update using the ElastiCache console. The following demonstrates how to do this:
+ After a service update has progressed on a selected cluster, the ElastiCache console displays the **View/Stop Update** tab at the top of the ElastiCache dashboard.
+ To interrupt the update, choose **Stop Update**.
+ When you stop the update, choose the cluster and examine the status. It reverts to a **Stopping** status and eventually a **Stopped** status.

#### Using the AWS CLI
<a name="stopping-updates-cli"></a>

You can interrupt a service update using the AWS CLI. The following code example shows how to do this.

For a replication group, do the following:

```
aws elasticache batch-stop-update-action \
  --service-update-name {{my-service-update}} \
  --replication-group-ids {{my-replication-group-1 my-replication-group-2}}
```

For a cache cluster, do the following:

```
aws elasticache batch-stop-update-action \
  --service-update-name {{my-service-update}} \
  --cache-cluster-ids {{my-cache-cluster-1 my-cache-cluster-2}}
```

For more information, see [BatchStopUpdateAction](https://docs.aws.amazon.com/AmazonElastiCache/latest/APIReference/API_BatchStopUpdateAction.html). 