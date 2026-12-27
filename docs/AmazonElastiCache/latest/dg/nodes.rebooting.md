

# Rebooting nodes

Some changes require that a Valkey, Memcached, or Redis OSS cluster reboot for the changes to be applied. For example, for some parameters, changing the parameter value in a parameter group is only applied after a reboot.

**Topics**
+ [Rebooting Valkey or Redis OSS nodes (cluster mode disabled only)](#nodes.rebooting.redis)
+ [Rebooting a cluster for Memcached](#Clusters.Rebooting)

## Rebooting Valkey or Redis OSS nodes (cluster mode disabled only)
<a name="nodes.rebooting.redis"></a>

For Valkey or Redis OSS (cluster mode disabled) clusters, you can set the following parameters only when you create the cluster. After you associate a parameter group with a cluster, ElastiCache locks these parameters. To change them, you must create a new cluster with a parameter group that has the desired values:
+ activerehashing
+ databases

You can reboot the nodes of a Valkey or Redis OSS (cluster mode disabled) cluster by using the ElastiCache console, the AWS CLI, or the ElastiCache API.

You can't reboot a Valkey or Redis OSS (cluster mode enabled) cluster or any of its nodes. This restriction applies even when you haven't changed any parameters. If you call `RebootCacheCluster` for a node in a Valkey or Redis OSS (cluster mode enabled) cluster, ElastiCache returns an `InvalidParameterCombination` error.

For clusters without durability enabled, rebooting a Valkey or Redis OSS node restarts its engine and clears the node's data. What happens next depends on the node's role:
+ A rebooted read replica syncs its data again from the primary node.
+ A rebooted primary node comes back online with no data. Its read replicas then sync with the empty primary and also lose their data.

A reboot that you start doesn't trigger automatic failover. For more information about durability, see [Durability in ElastiCache](durability.md).

**Valkey or Redis OSS (Cluster Mode Enabled) parameter changes**  
If you make changes to the following parameters on a Valkey or Redis OSS (cluster mode enabled) cluster, follow the ensuing steps.  
activerehashing
databases
Create a manual backup of your cluster. See [Taking manual backups](backups-manual.md).
Delete the Valkey or Redis OSS (cluster mode enabled) cluster. See [Deleting a cluster in ElastiCache](Clusters.Delete.md).
Restore the cluster using the altered parameter group and backup to seed the new cluster. See [Restoring from a backup into a new cache](backups-restoring.md).
Changes to other parameters do not require this.

### Using the AWS Management Console
<a name="nodes.rebooting.con"></a>

You can reboot a node using the ElastiCache console.

**To reboot a node (console)**

1. Sign in to the AWS Management Console and open the ElastiCache console at [ https://console.aws.amazon.com/elasticache/](https://console.aws.amazon.com/elasticache/).

1. From the list in the upper-right corner, choose the AWS Region that applies.

1. In the left navigation pane, choose **Valkey or Redis OSS**.

   A list of clusters running Valkey or Redis OSS appears.

1. Choose the cluster under **Cluster Name**.

1. Under **Node name**, choose the radio button next to the node you want to reboot.

1. 
**Rebooting a primary node clears data**  
On clusters without durability enabled, rebooting a primary node clears its data and the data on its read replicas. To keep a copy of your data, create a manual backup first. For more information, see [Taking manual backups](backups-manual.md).

   Choose **Actions**, and then choose **Reboot node**.

To reboot multiple nodes, repeat steps 2 through 5 for each node that you want to reboot. You do not need to wait for one node to finish rebooting to reboot another.

## Rebooting a cluster for Memcached
<a name="Clusters.Rebooting"></a>

When you reboot a Memcached cluster, the cluster flushes all its data and restarts its engine. During this process you cannot access the cluster. Because the cluster flushed all its data, when the cluster is available again, you are starting with an empty cluster.

You are able to reboot a cluster using the ElastiCache console, the AWS CLI, or the ElastiCache API. Whether you use the ElastiCache console, the AWS CLI or the ElastiCache API, you can only initiate rebooting a single cluster. To reboot multiple clusters you must iterate on the process or operation.

### Using the AWS Management Console
<a name="Clusters.Rebooting.CON"></a>

You can reboot a cluster using the ElastiCache console.

**To reboot a cluster (console)**

1. Sign in to the AWS Management Console and open the ElastiCache console at [ https://console.aws.amazon.com/elasticache/](https://console.aws.amazon.com/elasticache/).

1. From the list in the upper-right corner, choose the AWS Region you are interested in.

1. In the navigation pane, choose the engine running on the cluster that you want to reboot.

   A list of clusters running the chosen engine appears.

1. Choose the cluster to reboot by choosing on the box to the left of the cluster's name.

   The **Reboot** button becomes active.

   If you choose more than one cluster, the **Reboot** button isn't active.

1. Choose **Reboot**.

   The reboot cluster confirmation screen appears.

1. To reboot the cluster, choose **Reboot**. The status of the cluster changes to *rebooting cluster nodes*.

   To not reboot the cluster, choose **Cancel**.

To reboot multiple clusters, repeat steps 2 through 5 for each cluster that you want to reboot. You do not need to wait for one cluster to finish rebooting to reboot another.

To reboot a specific node, select the node and then choose **Reboot**.

### Using the AWS CLI
<a name="Clusters.Rebooting.CLI"></a>

To reboot a cluster (AWS CLI), use the `reboot-cache-cluster` CLI operation.

To reboot specific nodes in the cluster, use the `--cache-node-ids-to-reboot` to list the specific clusters to reboot. The following command reboots the nodes 0001, 0002, and 0004 of *my-cluster*.

For Linux, macOS, or Unix:

```
aws elasticache reboot-cache-cluster \
    --cache-cluster-id {{my-cluster}} \
    --cache-node-ids-to-reboot {{0001 0002 0004}}
```

For Windows:

```
aws elasticache reboot-cache-cluster ^
    --cache-cluster-id {{my-cluster}} ^
    --cache-node-ids-to-reboot {{0001 0002 0004}}
```

To reboot all the nodes in the cluster, use the `--cache-node-ids-to-reboot` parameter and list all the cluster's node ids. For more information, see [reboot-cache-cluster](https://docs.aws.amazon.com/cli/latest/reference/elasticache/reboot-cache-cluster.html).

### Using the ElastiCache API
<a name="Clusters.Rebooting.API"></a>

To reboot a cluster using the ElastiCache API, use the `RebootCacheCluster` action.

To reboot specific nodes in the cluster, use the `CacheNodeIdsToReboot` to list the specific clusters to reboot. The following command reboots the nodes 0001, 0002, and 0004 of *my-cluster*.

```
https://elasticache.us-west-2.amazonaws.com/
   ?Action=RebootCacheCluster
   &CacheClusterId=my-cluster
   &CacheNodeIdsToReboot.member.1=0001
   &CacheNodeIdsToReboot.member.2=0002
   &CacheNodeIdsToReboot.member.3=0004
   &Version=2015-02-02
   &SignatureVersion=4
   &SignatureMethod=HmacSHA256
   &Timestamp=20150202T192317Z
   &X-Amz-Credential=<credential>
```

To reboot all the nodes in the cluster, use the `CacheNodeIdsToReboot` parameter and list all the cluster's node ids. For more information, see [RebootCacheCluster](https://docs.aws.amazon.com/AmazonElastiCache/latest/APIReference/API_RebootCacheCluster.html).