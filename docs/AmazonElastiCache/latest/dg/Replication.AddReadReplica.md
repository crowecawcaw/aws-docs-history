

# Adding a read replica for Valkey or Redis OSS (Cluster Mode Disabled)

Information in the following topic applies to Valkey or Redis OSS (cluster mode disabled) replication groups only.

As your read traffic increases, you might want to spread those reads across more nodes and reduce the read pressure on any one node. In this topic, you can find how to add a read replica to a Valkey or Redis OSS (cluster mode disabled) cluster. 

A Valkey or Redis OSS (cluster mode disabled) replication group can have a maximum of five read replicas. If you attempt to add a read replica to a replication group that already has five read replicas, the operation fails.

For information about adding replicas to a Valkey or Redis OSS (cluster mode enabled) replication group, see the following:
+ [Scaling Valkey or Redis OSS (Cluster Mode Enabled) clusters](scaling-redis-cluster-mode-enabled.md)
+ [Increasing the number of replicas in a shard](increase-replica-count.md)

You can add a read replica to a Valkey or Redis OSS (cluster mode disabled) cluster using the ElastiCache Console, the AWS CLI, or the ElastiCache API.

**Related topics**
+ [Adding nodes to an ElastiCache cluster](Clusters.AddNode.md)
+ [Adding a read replica to a replication group (AWS CLI)](#Replication.AddReadReplica.CLI)
+ [Adding a read replica to a replication group using the API](#Replication.AddReadReplica.API)

## Adding a read replica to a replication group (AWS CLI)
<a name="Replication.AddReadReplica.CLI"></a>

To add read replicas to a Valkey or Redis OSS (cluster mode disabled) replication group, use the AWS CLI `increase-replica-count` command. Set `--new-replica-count` to the total number of read replicas that you want in the replication group. This command works for both Valkey and Redis OSS replication groups.

The new read replicas use the same node type, parameter group, security groups, and other settings as the other nodes in the replication group.

The following AWS CLI command increases the number of read replicas in the replication group `my-replication-group` to two. Replace {{my-replication-group}} with your replication group ID, and replace {{2}} with the number of read replicas that you want:

For Linux, macOS, or Unix:

```
aws elasticache increase-replica-count \
      --replication-group-id {{my-replication-group}} \
      --new-replica-count {{2}} \
      --apply-immediately
```

For Windows:

```
aws elasticache increase-replica-count ^
      --replication-group-id {{my-replication-group}} ^
      --new-replica-count {{2}} ^
      --apply-immediately
```

For more information, see [Increasing the number of replicas in a shard](increase-replica-count.md). For all command options, see `increase-replica-count` in the [Amazon ElastiCache Command Line Reference](https://docs.aws.amazon.com/cli/latest/reference/elasticache/increase-replica-count.html).

**Note**  
For Redis OSS replication groups, you can also add one read replica with a name that you specify. Use the `create-cache-cluster` command with the `--replication-group-id` parameter. You can't use `create-cache-cluster` to add read replicas to Valkey replication groups.  

```
aws elasticache create-cache-cluster \
      --cache-cluster-id {{my-read-replica}} \
      --replication-group-id {{my-replication-group}}
```

## Adding a read replica to a replication group using the API
<a name="Replication.AddReadReplica.API"></a>

To add read replicas to a Valkey or Redis OSS (cluster mode disabled) replication group, use the ElastiCache `IncreaseReplicaCount` operation. Set `NewReplicaCount` to the total number of read replicas that you want in the replication group. This operation works for both Valkey and Redis OSS replication groups.

The new read replicas use the same node type, parameter group, security groups, and other settings as the other nodes in the replication group.

The following example increases the number of read replicas in the replication group `myReplicationGroup` to two:

```
https://elasticache.us-west-2.amazonaws.com/
      ?Action=IncreaseReplicaCount
      &ApplyImmediately=True
      &NewReplicaCount=2
      &ReplicationGroupId=myReplicationGroup
      &Version=2015-02-02
      &SignatureVersion=4
      &SignatureMethod=HmacSHA256
      &Timestamp=20150202T192317Z
      &X-Amz-Credential=<credential>
```

For more information about all request parameters, see `IncreaseReplicaCount` in the [Amazon ElastiCache API Reference](https://docs.aws.amazon.com/AmazonElastiCache/latest/APIReference/API_IncreaseReplicaCount.html).

**Note**  
For Redis OSS replication groups, you can also add one read replica with a name that you specify. Use the `CreateCacheCluster` operation with the `ReplicationGroupId` parameter. You can't use `CreateCacheCluster` to add read replicas to Valkey replication groups.