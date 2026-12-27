

# Manual scaling for Memcached clusters

Manually horizontally scaling a Memcached cluster in or out is as easy as adding or removing nodes from the cluster. Memcached clusters are composed of 1 to 60 nodes. 

Because you can partition your data across all the nodes in a Memcached cluster, scaling up to a node type with greater memory is seldom required. However, because the Memcached engine does not persist data, if you do scale to a different node type then your new cluster starts out empty unless your application populates it.

If your cluster runs Memcached engine version 1.5 or later, you can change its node type without creating a new cluster. For more information, see [Setting up on-demand vertical scaling for node-based Memcached clusters](Scaling-self-designed.mem-heading.md#Scaling.Memcached.automatically.setup.cli). For earlier engine versions, you must create a new cluster to scale vertically.


**Manually scaling Memcached clusters**  

| Action | Topic | 
| --- | --- | 
| Scaling out | [Adding nodes to a cluster](Clusters.html#AddNode) | 
| Scaling in | [Deleting nodes from a cluster](Clusters.html#DeleteNode) | 
| Changing node types | [Manually scaling node-based Memcached clusters vertically](#Scaling.Memcached.Vertically) | 

**Topics**
+ [Manually scaling a node-based Memcached cluster horizontally](#Scaling.Memcached.Horizontally)
+ [Manually scaling node-based Memcached clusters vertically](#Scaling.Memcached.Vertically)

## Manually scaling a node-based Memcached cluster horizontally
<a name="Scaling.Memcached.Horizontally"></a>

The Memcached engine supports partitioning your data across multiple nodes. Because of this, Memcached clusters scale horizontally easily. To horizontally scale your Memcached cluster, merely add or remove nodes.

The following topics detail how to scale your Memcached cluster out or in by adding or removing nodes.
+ [Adding nodes to a cluster](Clusters.html#AddNode)
+ [Deleting nodes from your cluster](Clusters.html#AddNode)

Each time you change the number of nodes in your Memcached cluster, you must re-map at least some of your keyspace so it maps to the correct node. For more detailed information on load balancing your Memcached cluster, see [Configuring your ElastiCache client for efficient load balancing (Memcached)](BestPractices.LoadBalancing.md).

If you use auto discovery on your Memcached cluster, you do not need to change the endpoints in your application as you add or remove nodes. For more information on auto discovery, see [Automatically identify nodes in your cluster (Memcached)](AutoDiscovery.md) If you do not use auto discovery, each time you change the number of nodes in your Memcached cluster you must update the endpoints in your application.

## Manually scaling node-based Memcached clusters vertically
<a name="Scaling.Memcached.Vertically"></a>

You can vertically scale a node-based Memcached cluster in place, either up or down. To change the node type, use the `modify-cache-cluster` command with the `scale-config` parameter. You do not need a new cluster, and the cluster keeps the same endpoints.

**Tip**  
To minimize downtime during vertical scaling, use an ElastiCache cluster client with Auto Discovery support so that your application automatically tracks nodes as the cluster changes.

**Important**  
In-place node type modification requires Memcached engine version 1.5 or later.  
Because Memcached stores data only in memory, changing the node type clears the cached data. Your application then repopulates the cache.

If your cluster runs a Memcached engine version earlier than 1.5, you cannot modify the node type in place. Instead, scale vertically by creating a new cluster with the new node type. For the full setup details, see [Setting up on-demand vertical scaling for node-based Memcached clusters](Scaling-self-designed.mem-heading.md#Scaling.Memcached.automatically.setup.cli).

**Important**  
If you are scaling down to a smaller node type, make sure that the smaller node type is adequate for your data and overhead. For more information, see [Choosing your node size](CacheNodes.SelectSize.md).

**Topics**
+ [Scaling a node-based Memcached cluster vertically (Console)](#Scaling.Memcached.Vertically.CON)
+ [Scaling a node-based Memcached cluster vertically (AWS CLI)](#Scaling.Memcached.Vertically.CLI)
+ [Scaling a node-based Memcached cluster vertically (ElastiCache API)](#Scaling.Memcached.Vertically.API)

### Scaling a node-based Memcached cluster vertically (Console)
<a name="Scaling.Memcached.Vertically.CON"></a>

The following procedure shows you how to scale a node-based Memcached cluster vertically in place using the AWS Management Console.

**In-place node type modification (engine version 1.5 or later)**

1. Sign in to the AWS Management Console and open the ElastiCache console at [https://console.aws.amazon.com/elasticache/](https://console.aws.amazon.com/elasticache/).

1. Choose the Memcached cluster that you want to modify.

1. Choose the **Modify** tab.

1. In the **Cache settings** section, choose the **Node type** that you want.

1. Choose **Preview changes** and review your changes.

1. Choose **Modify**.

For more information, see [Setting up on-demand vertical scaling for node-based Memcached clusters](Scaling-self-designed.mem-heading.md#Scaling.Memcached.automatically.setup.cli).

**Creating a new cluster (engine versions earlier than 1.5)**

If your cluster runs a Memcached engine version earlier than 1.5, create a new cluster with the new node type. Then move your application to the new cluster, and delete the old cluster.

1. Create a new cluster with the new node type. For more information, see [Creating a Memcached cluster (console)](Clusters.Create-mc.md#Clusters.Create.CON.Memcached).

1. In your application, update the endpoints to the new cluster's endpoints. For more information, see [Finding a Cluster's Endpoints (Console) (Memcached)](Endpoints.md#Endpoints.Find.Memcached).

1. Delete the old cluster. For more information, see [Deleting a new node in Memcached](Clusters.html#Delete.CON.Memcached).

### Scaling a node-based Memcached cluster vertically (AWS CLI)
<a name="Scaling.Memcached.Vertically.CLI"></a>

**In-place node type modification (engine version 1.5 or later)**

To scale a node-based Memcached cluster vertically in place, use the `modify-cache-cluster` command. Set the `--cache-node-type` parameter to the new node type. Then include the `--scale-config` parameter (which takes `ScalePercentage` and `ScaleIntervalMinutes`), and the `--apply-immediately` parameter.

```
aws elasticache modify-cache-cluster \
    --cache-cluster-id <your-cluster-id> \
    --cache-node-type <new-node-type> \
    --scale-config '{
            "ScalePercentage": 30,
            "ScaleIntervalMinutes": 2
          }'
    --apply-immediately
```

For parameter details and the `list-allowed-node-type-modifications` command, see [Setting up on-demand vertical scaling for node-based Memcached clusters](Scaling-self-designed.mem-heading.md#Scaling.Memcached.automatically.setup.cli).

**Creating a new cluster (engine versions earlier than 1.5)**

If your cluster runs a Memcached engine version earlier than 1.5, create a new cluster with the new node type. Then move your application to the new cluster, and delete the old cluster.

1. Create a new cluster with the new node type. For more information, see [Creating a cluster (AWS CLI)](Clusters.Create.md#Clusters.Create.CLI).

1. In your application, update the endpoints to the new cluster's endpoints. For more information, see [Finding Endpoints (AWS CLI)](Endpoints.md#Endpoints.Find.CLI).

1. Delete the old cluster. For more information, see [Using the AWS CLI to delete an ElastiCache cluster](Clusters.Delete.md#Clusters.Delete.CLI).

### Scaling a node-based Memcached cluster vertically (ElastiCache API)
<a name="Scaling.Memcached.Vertically.API"></a>

**In-place node type modification (engine version 1.5 or later)**

To scale a node-based Memcached cluster vertically in place, use the `ModifyCacheCluster` API with the `ScaleConfig` parameter, which takes `ScalePercentage` and `ScaleIntervalMinutes`.

For the full request and response example and the `ListAllowedNodeTypeModifications` action, see [Setting up on-demand vertical scaling for node-based Memcached clusters](Scaling-self-designed.mem-heading.md#Scaling.Memcached.automatically.setup.cli).

**Creating a new cluster (engine versions earlier than 1.5)**

If your cluster runs a Memcached engine version earlier than 1.5, create a new cluster with the new node type. Then move your application to the new cluster, and delete the old cluster.

1. Create a new cluster with the new node type. For more information, see [Creating a cluster for Memcached (ElastiCache API)](Clusters.Create-mc.md#Clusters.Create.API.mem-heading).

1. In your application, update the endpoints to the new cluster's endpoints. For more information, see [Finding Endpoints (ElastiCache API)](Endpoints.md#Endpoints.Find.API).

1. Delete the old cluster. For more information, see [Using the ElastiCache API](Clusters.Delete.md#Clusters.Delete.API).