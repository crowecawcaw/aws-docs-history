

# Event Notifications and Amazon SNS

ElastiCache can publish messages using Amazon Simple Notification Service (SNS) when significant events happen on a cluster. This feature can be used to refresh the server-lists on client machines connected to individual cache node endpoints of a cache cluster.

**Note**  
For more information on Amazon Simple Notification Service (SNS), including information on pricing and links to the Amazon SNS documentation, see the [Amazon SNS product page](https://aws.amazon.com/sns).

Notifications are published to a specified Amazon SNS *topic*. The following are requirements for notifications:
+ Only one topic can be configured for ElastiCache notifications.
+ The AWS account that owns the Amazon SNS topic must be the same account that owns the cluster on which notifications are enabled.
+ The Amazon SNS topic must be unencrypted. ElastiCache cannot publish to a topic that is encrypted with the AWS managed key for Amazon SNS or with a customer managed key.
**Note**  
You can attach an encrypted topic to a cluster, and its status shows as active. When ElastiCache sends the first notification, it sets the topic status to inactive and does not emit an event.
+ The Amazon SNS topic has to be in the same Region as the ElastiCache cluster.
+ The Amazon SNS topic's access policy must allow ElastiCache to publish to the topic. For the required policy configuration, see [Managing ElastiCache Amazon SNS notifications](ECEvents.SNS.md).

## ElastiCache Events
<a name="ElastiCacheSNS.Events"></a>

The following ElastiCache events trigger Amazon SNS notifications. For information on event details, see [Viewing ElastiCache events](ECEvents.Viewing.md).


| Event Name | Message | Description | 
| --- | --- | --- | 
| ElastiCache:AddCacheNodeComplete |  ElastiCache:AddCacheNodeComplete : {{cache-cluster}}  | A cache node has been added to the cluster and is ready for use. | 
| ElastiCache:AddCacheNodeFailed due to insufficient free IP addresses |  ElastiCache:AddCacheNodeFailed : {{cluster-name}}  | A cache node could not be added because there are not enough available IP addresses. | 
| ElastiCache:CacheClusterParametersChanged |  ElastiCache:CacheClusterParametersChanged : {{cluster-name}}  | One or more cluster parameters have been changed. | 
| ElastiCache:CacheClusterProvisioningComplete |  ElastiCache:CacheClusterProvisioningComplete {{cluster-name-0001-005}}  | The provisioning of a cluster is completed, and the cache nodes in the cache cluster are ready to use. | 
| ElastiCache:CacheClusterProvisioningFailed due to incompatible network state |  ElastiCache:CacheClusterProvisioningFailed : {{cluster-name}}  | An attempt was made to launch a new cluster into a nonexistent virtual private cloud (VPC). | 
| ElastiCache:CacheClusterScalingComplete  | `CacheClusterScalingComplete : {{cluster-name}}` | Scaling for cache-cluster completed successfully. | 
| ElastiCache:CacheClusterScalingFailed | ElastiCache:CacheClusterScalingFailed : {{cluster-name}} | Scale-up operation on cache-cluster failed.  | 
| ElastiCache:CacheClusterSecurityGroupModified |  ElastiCache:CacheClusterSecurityGroupModified : {{cluster-name}}  | One of the following events has occurred:<br />+  The list of cache security groups authorized for the cluster has been modified. <br />+  One or more new EC2 security groups have been authorized on any of the cache security groups associated with the cluster. <br />+  One or more EC2 security groups have been revoked from any of the cache security groups associated with the cluster.  | 
| ElastiCache:CacheNodeReplaceStarted |  ElastiCache:CacheNodeReplaceStarted : {{cluster-name}}  | ElastiCache has detected that the host running a cache node is degraded or unreachable and has started replacing the cache node. The DNS entry for the replaced cache node is not changed. <br />In most instances, you do not need to refresh the server-list for your clients when this event occurs. However, some cache client libraries may stop using the cache node even after ElastiCache has replaced the cache node; in this case, the application should refresh the server-list when this event occurs. | 
| ElastiCache:CacheNodeReplaceComplete |  ElastiCache:CacheNodeReplaceComplete : {{cluster-name}}  | ElastiCache has detected that the host running a cache node is degraded or unreachable and has completed replacing the cache node. The DNS entry for the replaced cache node is not changed. <br />In most instances, you do not need to refresh the server-list for your clients when this event occurs. However, some cache client libraries may stop using the cache node even after ElastiCache has replaced the cache node; in this case, the application should refresh the server-list when this event occurs. On distributed KV caching clusters, this event means that the node lost all its objects. For more information, see [Resilience and data persistence](distributed-kv-caching-how-it-works.md#distributed-kv-caching-how-it-works.resilience). <br />Service updates and engine upgrades also remove all stored objects. Apply updates in a maintenance window, and expect the cache to be empty after the update. For more information, see [Requirements and limits for distributed KV caching](distributed-kv-caching-limits.md).  | 
| ElastiCache:CacheNodesRebooted |  ElastiCache:CacheNodesRebooted : {{cluster-name}}  | One or more cache nodes has been rebooted.<br />On distributed KV caching clusters, a rebooted node loses all its objects. For more information, see [Resilience and data persistence](distributed-kv-caching-how-it-works.md#distributed-kv-caching-how-it-works.resilience).<br />Message (Memcached): `"Cache node %s shutdown"` Then a second message: `"Cache node %s restarted"` | 
| ElastiCache:CertificateRenewalComplete (Valkey or Redis OSS only) |  ElastiCache:CertificateRenewalComplete  | The Amazon CA certificate was successfully renewed. | 
| ElastiCache:CreateReplicationGroupComplete |  ElastiCache:CreateReplicationGroupComplete : {{cluster-name}}  | The replication group was successfully created. | 
| ElastiCache:DeleteCacheClusterComplete |  ElastiCache:DeleteCacheClusterComplete : {{cluster-name}}  | The deletion of a cluster and all associated cache nodes has completed. | 
| ElastiCache:FailoverComplete (Valkey or Redis OSS only) | `ElastiCache:FailoverComplete : {{mycluster}}` | Failover over to a replica node was successful. | 
| ElastiCache:ReplicationGroupIncreaseReplicaCountFinished |  ElastiCache:ReplicationGroupIncreaseReplicaCountFinished : {{cluster-name-0001-005}}  | The number of replicas in the cluster has been increased.  | 
| ElastiCache:ReplicationGroupIncreaseReplicaCountStarted |  ElastiCache:ReplicationGroupIncreaseReplicaCountStarted : {{cluster-name-0003-004}}  | The process of adding replicas to your cluster has begun.  | 
| ElastiCache:NodeReplacementCanceled |  ElastiCache:NodeReplacementCanceled : {{cluster-name}}  | A node in your cluster that was scheduled for replacement is no longer scheduled for replacement.  | 
| ElastiCache:NodeReplacementRescheduled |  ElastiCache:NodeReplacementRescheduled : {{cluster-name}}  | A node in your cluster previously scheduled for replacement has been rescheduled for replacement during the new window described in the notification. <br />For information on what actions you can take, see [Replacing nodes (Valkey and Redis OSS)](CacheNodes.NodeReplacement.md). | 
| ElastiCache:NodeReplacementScheduled |  ElastiCache:NodeReplacementScheduled : {{cluster-name}}  | A node in your cluster is scheduled for replacement during the window described in the notification. <br />For information on what actions you can take, see [Replacing nodes (Valkey and Redis OSS)](CacheNodes.NodeReplacement.md). | 
| ElastiCache:RemoveCacheNodeComplete |  ElastiCache:RemoveCacheNodeComplete : {{cluster-name}}  | A cache node has been removed from the cluster. | 
| ElastiCache:ReplicationGroupScalingComplete | `ElastiCache:ReplicationGroupScalingComplete : {{cluster-name}}` | Scale-up operation on replication group completed successfully.  | 
| ElastiCache:ReplicationGroupScalingFailed | `"Failed applying modification to cache node type to %s."` | Scale-up operation on replication group failed.  | 
| ElastiCache:ServiceUpdateAvailableForNode | `"Service update is available for cache node %s."` | A self-service update is available for the node.  | 
| ElastiCache:SnapshotComplete (Valkey or Redis OSS only) |  ElastiCache:SnapshotComplete : {{cluster-name}}  | A cache snapshot has completed successfully. | 
| ElastiCache:SnapshotFailed (Valkey or Redis OSS only) |  SnapshotFailed : {{cluster-name}}  | A cache snapshot has failed. See the cluster’s cache events for more a detailed cause.<br />If you describe the snapshot, see [`DescribeSnapshots`](https://docs.aws.amazon.com/AmazonElastiCache/latest/APIReference/API_DescribeSnapshots.html), the status will be `failed`. | 

## Related topics
<a name="ElastiCacheSNS.SeeAlso"></a>
+ [Viewing ElastiCache events](ECEvents.Viewing.md)