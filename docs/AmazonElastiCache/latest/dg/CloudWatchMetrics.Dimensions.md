

# Metric dimensions for ElastiCache

ElastiCache publishes metrics to the `AWS/ElastiCache` namespace in CloudWatch. Each metric uses one or more dimensions to identify the resource that the metric applies to. Available dimensions depend on your engine type and cluster configuration.

## CacheClusterId and CacheNodeId values
<a name="CloudWatchMetrics.Dimensions.ResourceModel"></a>

When you query CloudWatch metrics, ElastiCache uses the `CacheClusterId` and `CacheNodeId` dimensions to identify the resource that reported the metric. The values of these dimensions depend on the engine type.

### Valkey and Redis OSS
<a name="CloudWatchMetrics.Dimensions.ResourceModel.Valkey"></a>

For Valkey and Redis OSS, every node is its own cache cluster. A replication group is a collection of these single-node cache clusters. Because each cache cluster contains exactly one node, `CacheNodeId` is always `0001`.

The `CacheClusterId` value encodes the replication group, shard, and node:
+ **Cluster mode enabled** – `{{replication-group-id}}-{{shard-number}}-{{node-number}}`
+ **Cluster mode disabled** – `{{replication-group-id}}-{{node-number}}`

For example, a replication group named `my-cluster` with cluster mode enabled, two shards, and one replica per shard produces four cache clusters:
+ `my-cluster-0001-001` is the primary node in shard 1.
+ `my-cluster-0001-002` is the replica node in shard 1.
+ `my-cluster-0002-001` is the primary node in shard 2.
+ `my-cluster-0002-002` is the replica node in shard 2.

Each cache cluster reports `CacheNodeId=0001` because it contains one node.

### Memcached
<a name="CloudWatchMetrics.Dimensions.ResourceModel.Memcached"></a>

For Memcached, a single cache cluster contains multiple nodes. A cluster named `my-memcached` with three nodes has one `CacheClusterId` (`my-memcached`) and three `CacheNodeId` values: `0001`, `0002`, and `0003`.

## Available dimension sets
<a name="CloudWatchMetrics.Dimensions.Table"></a>

The following table lists the dimension sets that ElastiCache publishes in the `AWS/ElastiCache` namespace.


**ElastiCache metric dimensions**  

| Dimension set | Description | Applies to | 
| --- | --- | --- | 
| `CacheClusterId` | Metrics aggregated for a single cache cluster (one node for Valkey and Redis OSS, or the cluster as a whole for Memcached). | All engines | 
| `CacheClusterId`, `CacheNodeId` | Metrics for one specific node within a cache cluster. For Valkey and Redis OSS, `CacheNodeId` is always `0001`. For Memcached, each node has a unique `CacheNodeId`. | All engines | 
| `ReplicationGroupId` | Replication-group-wide aggregate metrics. Available for a subset of metrics: `EngineCPUUtilization`, `DatabaseCapacityUsageCountedForEvictPercentage`, `DatabaseMemoryUsageCountedForEvictPercentage`, and `GlobalDatastoreReplicationLag`. | Valkey and Redis OSS | 
| `NodeGroupId`, `ReplicationGroupId` | Per-shard aggregate metrics. `NodeGroupId` corresponds to the shard number (for example, `0001`, `0002`). Available for: `EngineCPUUtilization`, `DatabaseCapacityUsageCountedForEvictPercentage`, `DatabaseMemoryUsageCountedForEvictPercentage`, and `GlobalDatastoreReplicationLag`. | Valkey and Redis OSS | 
| `Role`, `ReplicationGroupId` | Aggregate metrics split by node role. The `Role` values are `Primary` and `Replica`. Available for: `EngineCPUUtilization`. | Valkey and Redis OSS | 
| `Tier` | Splits `BytesUsedForCache` and `CurrItems` by storage tier for clusters that use [Data tiering in ElastiCache](data-tiering.md). The `Tier` values are `Memory` and `SSD`. | Valkey and Redis OSS | 
| `clusterId` | Metrics for ElastiCache Serverless caches. | ElastiCache Serverless | 

**Note**  
The `clusterId` dimension uses a lowercase *c*, unlike the `CacheClusterId` dimension used by node-based clusters.

## Getting cluster-level metrics
<a name="CloudWatchMetrics.Dimensions.ClusterLevel"></a>

To get a whole-cluster view of metrics for a Valkey or Redis OSS replication group, use one of the following approaches:
+ **Use the `ReplicationGroupId` dimension** – Query metrics that publish at this dimension (`EngineCPUUtilization`, `DatabaseCapacityUsageCountedForEvictPercentage`, `DatabaseMemoryUsageCountedForEvictPercentage`, and `GlobalDatastoreReplicationLag`) directly with your replication group ID.
+ **Use the `NodeGroupId` and `ReplicationGroupId` dimensions** – Query per-shard aggregates for the same subset of metrics.
+ **Aggregate per-node metrics** – For metrics that do not publish at the `ReplicationGroupId` dimension, aggregate the individual `CacheClusterId` metrics across all member cache clusters. You can use CloudWatch metric math expressions or CloudWatch Metrics Insights to build this view.