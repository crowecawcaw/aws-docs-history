

# Choosing between ElastiCache serverless and node-based clusters

Amazon ElastiCache has two deployment options: serverless and node-based clusters. The right choice depends on how predictable your traffic is, how full a cluster would run, and how much control you need. In general, we recommend serverless for most ElastiCache workloads.

For the list of commands supported by each option, see [Supported and restricted Valkey, Memcached, and Redis OSS commands](SupportedCommands.md).

## Serverless
<a name="WhatIs.deployment.serverless"></a>

ElastiCache Serverless creates a highly available cache in under a minute and scales automatically. With Valkey 8.0 and later, a serverless cache scales from zero to 5 million requests per second in under 13 minutes, doubling its throughput every 2–3 minutes, and up to 15 million requests per second when you read from replicas. For more information, see [Scaling ElastiCache Serverless clusters](Scaling-serverless.md). Data is stored redundantly across three Availability Zones, backed by a 99.99% availability SLA. You pay only for data stored (GB-hours) and requests (ECPUs), with a low monthly minimum below the price of the smallest on-demand node. You can connect to a serverless cache over the internet without a VPC.

## Node-based clusters
<a name="WhatIs.deployment.nodebased"></a>

Node-based clusters give you control over node type, node count, and placement across Availability Zones. You pay per node-hour, whether or not the capacity is used. ElastiCache still manages provisioning, replacements, monitoring, and patching. Node-based clusters can be designed for up to 99.99% availability and are the only option for durability (Multi-AZ transactional log, Valkey 9.0 or later), Global Datastore, data tiering, and distributed KV caching.

## When to use serverless
<a name="WhatIs.deployment.when-serverless"></a>

Choose serverless if any of the following apply:
+ You have a new ElastiCache workload.
+ Traffic is spiky or hard to forecast.
+ You want the most cost optimized setup.
+ You do not want to manage operations.
+ You want the fastest path to a cache, with no capacity planning.
+ You need to connect from a laptop, serverless function, or CI/CD pipeline without a VPC.
+ You run many small caches, such as one per tenant or one per AI agent.
+ If you sized a node-based cluster for the workload, its average memory utilization would sit below about 55% on r8g nodes, or 80% on m8g and t4g nodes, with two replicas across three Availability Zones.

## When to use a node-based cluster
<a name="WhatIs.deployment.when-nodebased"></a>

Choose node-based if any of the following apply:
+ Traffic is predictable, and you can forecast capacity.
+ Average memory utilization would stay above about 55% on r8g nodes, or 80% on m8g and t4g nodes, in a 3-AZ configuration. This is where node-based costs less at on-demand prices.
+ You need durability, Global Datastore, data tiering, or distributed KV caching.
+ You need fine-grained control through parameter groups or specific node placement.
+ Your node count is stable enough to use reserved nodes (up to 55% off), which can cost less than serverless.

## Cost comparison
<a name="WhatIs.deployment.costs"></a>

Serverless charges for data stored (GB-hours) and requests (ECPUs). Node-based clusters charge per node-hour. A common question is at what point serverless costs less than a node-based cluster.

The breakeven point is driven by **average memory utilization**, which Amazon CloudWatch reports as `DatabaseMemoryUsagePercentage`. It is the share of usable memory your data fills over time, where usable memory is the node's memory minus the 25% that ElastiCache reserves by default.

At on-demand prices, for a 3-AZ deployment that matches serverless:
+ **r8g nodes:** Serverless costs less if the average memory utilization of your node-based cluster is below 55%.
+ **m8g and t4g nodes:** Serverless costs less if the average memory utilization of your node-based cluster is below 80%.

With Database Savings Plans, serverless gets a larger discount (\~30% compared with \~20%). Rates vary by usage type and Region, and can change. For current rates, see [Database Savings Plans pricing](https://aws.amazon.com/savingsplans/database-pricing/).

### Example comparisons
<a name="WhatIs.deployment.costs.examples"></a>

The following examples use US East (N. Virginia) on-demand prices in US dollars (USD) at the time of writing. For current rates, see [Amazon ElastiCache pricing](https://aws.amazon.com/elasticache/pricing/). ElastiCache pricing uses binary units: 1 GB is 1,024 MB, and 1 KB is 1,024 bytes.

#### Example 1: Small cache
<a name="WhatIs.deployment.costs.small"></a>

A Valkey cache stores 100 MB and serves 100 requests per second with 1 KB items over a 730-hour month.


| Cost | ElastiCache Serverless for Valkey | 1 `cache.t4g.micro` node | 3 `cache.t4g.micro` nodes (3-AZ) | 
| --- | --- | --- | --- | 
| Data storage | 100 MB minimum, 71.29 GB-hours: $5.99 | Included in node price | Included in node price | 
| ECPUs | 262.8 million ECPUs: $0.60 | N/A | N/A | 
| Nodes | N/A | 1 node: $9.34 | 3 nodes: $28.03 | 
| Availability | Data across three Availability Zones, 99.99% SLA | Single node, no replica | Primary and two replicas across three Availability Zones | 
| **Total** | **$6.59/month** | **$9.34/month** | **$28.03/month** | 

Three `cache.t4g.micro` nodes across three Availability Zones cost $28.03/month, against $6.59/month for serverless. A single `cache.t4g.micro` node costs $9.34/month and has no replica to fail over to. Node-based clusters also pay cross-AZ data transfer when clients and nodes are in different Availability Zones. At this traffic it adds less than $2/month, so the table doesn't show it. Serverless caches with a VPC endpoint have no in-Region data transfer charge. Serverless caches for Redis OSS and Memcached meter a 1 GB minimum, at least $91.25/month, more than a micro node.

#### Example 2: Daily peaks
<a name="WhatIs.deployment.costs.peaks"></a>

A Valkey cache stores 10 GB and serves 100,000 requests per second for most of the day with 500-byte items. For 2 hours a day, it grows to 100 GB and 1 million requests per second. A node-based cluster must be sized for the peak. The cluster uses Graviton4 `cache.r8g.xlarge` nodes (4 vCPU, 29.68 GB). The r8g family has the lowest memory price per GB among memory-optimized nodes. ElastiCache reserves 25% of each node's memory by default, leaving 22.26 GB for data. Six shards hold 133.6 GB, enough for the peak plus a 20% buffer, and spread peak traffic across six primary nodes. The tables compare two availability options: 2-AZ (a primary and one replica per shard, 12 nodes) and 3-AZ (a primary and two replicas per shard, 18 nodes).


| Cost | ElastiCache Serverless for Valkey | 12 `cache.r8g.xlarge` nodes (2-AZ) | 18 `cache.r8g.xlarge` nodes (3-AZ) | 
| --- | --- | --- | --- | 
| Data storage | 12,775 GB-hours: $1,073.10 | Included in node price | Included in node price | 
| ECPUs | 459.9 billion ECPUs: $1,057.77 | Included in node price | Included in node price | 
| Nodes | None to manage | $3,075.64 | $4,613.45 | 
| Cross-AZ data transfer (billed to your application) | None with a VPC endpoint | $1,070.79 | $1,427.72 | 
| **Total** | **$2,130.87/month** | **$4,146.42/month** | **$6,041.17/month** | 

Cross-AZ data transfer assumes clients are spread evenly across Availability Zones. Clients that read from a replica in their own Availability Zone, such as Valkey GLIDE with AZ affinity, reduce this cost, but writes to the primary still cross Availability Zones.

Serverless costs about half as much as the 2-AZ cluster and about a third as much as the 3-AZ cluster, because you don't pay for peak capacity at baseline. With Database Savings Plans, serverless is cheaper still, because serverless gets a larger discount than node-based (\~30% compared with \~20%). Database Savings Plans don't apply to data transfer.


| Cost | Serverless with Database Savings Plans (\~30% off) | 12 nodes (2-AZ) with Database Savings Plans (\~20% off) | 18 nodes (3-AZ) with Database Savings Plans (\~20% off) | 
| --- | --- | --- | --- | 
| Data storage | $751.17 | Included in node price | Included in node price | 
| ECPUs | $740.44 | Included in node price | Included in node price | 
| Nodes | None to manage | $2,460.51 | $3,690.76 | 
| Cross-AZ data transfer | None with a VPC endpoint | $1,070.79 | $1,427.72 | 
| **Total** | **$1,491.61/month** | **$3,531.30/month** | **$5,118.48/month** | 

#### Example 3: Large, steady workload
<a name="WhatIs.deployment.costs.steady"></a>

This example has steady traffic of 200,000 requests per second with 1 KB items, all day, with no peaks. Session caches for global applications, product and content catalogs, and user profile stores often look like this. Traffic stays the same, and stored data varies from 10% to 90% of usable memory to show how dataset size affects which option costs less.

The node-based cluster uses Graviton4 `cache.r8g.8xlarge` nodes (32 vCPU, 251.27 GB). All r8g sizes cost about the same per GB of memory, so the node size mainly sets how many shards you need. Ten shards give 2,512.7 GB of node memory, and the 25% reserve leaves 1,884.53 GB usable for data. With traffic spread evenly, each shard serves about 20,000 requests per second. The tables compare two availability options: 2-AZ (20 nodes) and 3-AZ (30 nodes).


| Average memory utilization (% of usable memory) | Data stored | ElastiCache Serverless for Valkey | 20 nodes (2-AZ) | 30 nodes (3-AZ) | 
| --- | --- | --- | --- | --- | 
| 10% | 188.45 GB | $12,764.79 | $43,514.74 | $64,854.39 | 
| 20% | 376.91 GB | $24,320.69 | $43,514.74 | $64,854.39 | 
| 30% | 565.36 GB | $35,876.60 | $43,514.74 | $64,854.39 | 
| 40% | 753.81 GB | $47,432.51 | $43,514.74 | $64,854.39 | 
| 50% | 942.26 GB | $58,988.42 | $43,514.74 | $64,854.39 | 
| 60% | 1,130.72 GB | $70,544.32 | $43,514.74 | $64,854.39 | 
| 70% | 1,319.17 GB | $82,100.23 | $43,514.74 | $64,854.39 | 
| 80% | 1,507.62 GB | $93,656.14 | $43,514.74 | $64,854.39 | 
| 90% | 1,696.07 GB | $105,212.05 | $43,514.74 | $64,854.39 | 

The serverless column includes data storage plus 525.6 billion ECPUs ($1,208.88). The node-based columns are the same at every utilization level because you pay for the full cluster: node hours ($41,008.48/month for 2-AZ, $61,512.72/month for 3-AZ) and cross-AZ data transfer ($2,506.26/month for 2-AZ, $3,341.67/month for 3-AZ, assuming clients are spread evenly across Availability Zones).

At on-demand prices, serverless costs less when average memory utilization is below \~37% with 2-AZ, or below \~55% with 3-AZ. The breakeven point changes with node type, replicas, reserved memory, request rate, item size, Region, and discounts. To check your own cluster, take the average of `DatabaseMemoryUsagePercentage` and follow the steps in [Estimating your own cost](#WhatIs.deployment.estimating).

The following table applies Database Savings Plans to both sides of the same workload: \~30% off serverless and \~20% off node-based rates, with a 1-year term and no upfront payment.


| Average memory utilization (% of usable memory) | Data stored | Serverless with Database Savings Plans (\~30% off) | 20 nodes (2-AZ) with Database Savings Plans (\~20% off) | 30 nodes (3-AZ) with Database Savings Plans (\~20% off) | 
| --- | --- | --- | --- | --- | 
| 10% | 188.45 GB | $8,935.35 | $35,313.04 | $52,551.85 | 
| 20% | 376.91 GB | $17,024.49 | $35,313.04 | $52,551.85 | 
| 30% | 565.36 GB | $25,113.62 | $35,313.04 | $52,551.85 | 
| 40% | 753.81 GB | $33,202.76 | $35,313.04 | $52,551.85 | 
| 50% | 942.26 GB | $41,291.89 | $35,313.04 | $52,551.85 | 
| 60% | 1,130.72 GB | $49,381.03 | $35,313.04 | $52,551.85 | 
| 70% | 1,319.17 GB | $57,470.16 | $35,313.04 | $52,551.85 | 
| 80% | 1,507.62 GB | $65,559.30 | $35,313.04 | $52,551.85 | 
| 90% | 1,696.07 GB | $73,648.43 | $35,313.04 | $52,551.85 | 

Because serverless gets the larger discount, the breakeven point rises to \~43% for 2-AZ and \~64% for 3-AZ. The node-based columns apply the 20% discount to node hours only ($41,008.48 × 0.80 = $32,806.78 for 2-AZ, $61,512.72 × 0.80 = $49,210.18 for 3-AZ), plus the same cross-AZ data transfer. Reserved nodes offer up to 55% off node pricing and, for a workload with a stable node count, can cost less than Database Savings Plans on the node side.

### What to check when you compare
<a name="WhatIs.deployment.costs.check"></a>
+ **Use the same discount level on both sides.** Compare reserved nodes with serverless under Database Savings Plans, not with on-demand serverless.
+ **Use the same engine and Region.** Valkey is priced lower than Redis OSS and Memcached on both deployment types.
+ **Include cross-AZ data transfer.** Node-based clusters pay standard AWS data transfer rates when clients and nodes are in different Availability Zones. Serverless caches with a VPC endpoint have no in-Region data transfer charge, as long as the cache has a subnet in each Availability Zone where your clients run.
+ **Size node-based clusters for the peak.** Node-based clusters must hold peak data and traffic, with 25% reserved memory on top. Serverless scales with actual usage.
+ **Count engineering time.** Capacity planning, resizing, and maintenance windows are real costs. Serverless removes them.

## Estimating your own cost
<a name="WhatIs.deployment.estimating"></a>

**Option 1: ElastiCache skill in the Agent Toolkit for AWS (quickest).** The quickest way to estimate your serverless cost, for a new workload or for the node-based clusters you run today, is the ElastiCache skill in the Agent Toolkit for AWS, which works with your AI coding assistant. For more information, see [Work with Amazon ElastiCache using agent skills](agent-tools-skills.md). To install it, see [Getting started](agent-tools-skills-getting-started.md). Then ask in plain language, for example: "Estimate the monthly cost of ElastiCache Serverless for Valkey in us-east-1 for 20 GB of data, 50,000 requests per second, and 1 KB items." For existing node-based clusters, provide the node type, node count, average memory used, and daily command count, or point the skill at a cache endpoint to sample live traffic.

**Option 2: Manually, using Amazon CloudWatch.**
+ **Data stored.** Take the **Average** of `BytesUsedForCache` on each shard's primary node over 1-hour periods, then add up the shards. To convert bytes to GB, divide by 1,073,741,824. Don't count replicas. If your application writes the same item to more than one cache, count it once. The serverless minimum is 100 MB for Valkey and 1 GB for Redis OSS and Memcached.
+ **ECPUs.** Simple reads and writes use 1 ECPU per KB of data transferred, with a minimum of 1 ECPU per request, and commands that do more work, such as operations on sorted sets or hashes, use more. Add the **Sum** of `GetTypeCmds` across all nodes and `SetTypeCmds` across primary nodes over 1-hour periods, then multiply by the larger of 1 and your average item size in KB. For complex commands, the most accurate estimate comes from running a sample workload on serverless and reading `ElastiCacheProcessingUnits`.

## Feature comparison
<a name="WhatIs.deployment.comparing"></a>


| Feature | Serverless | Node-based clusters | 
| --- | --- | --- | 
| Cache setup | Create a cache with just a name in under a minute | Choose node type, count, and Availability Zone placement | 
| Supported versions | Valkey 7.2 and later, Redis OSS 7.1, Memcached 1.6.22 and later | Valkey 7.2 and later, Redis OSS 4.0 to 7.1, Memcached 1.4 and later | 
| Cluster mode (Valkey and Redis OSS) | Cluster mode enabled only. Clients must support cluster mode enabled. | Cluster mode enabled or disabled | 
| Scaling | Automatic, vertical and horizontal | Manual (vertical and horizontal), with optional Auto Scaling | 
| Client connection | Single endpoint. Topology changes are transparent to clients. | Clients connect to each node and rediscover the topology when a node is replaced | 
| Public endpoints | Supported on Valkey 9.0 and later | Not supported | 
| Search | Supported | Supported on Valkey 8.2 and later | 
| Multi-AZ | Always on, with data across three Availability Zones | Single-AZ or Multi-AZ | 
| Encryption at rest | Always on, with an AWS managed key or a customer managed key in AWS KMS | Optional, with an AWS managed key or a customer managed key in AWS KMS | 
| Encryption in transit | Always on (TLS required) | Optional | 
| Backups | Automatic and manual, with no performance impact | Automatic and manual, with some performance impact depending on reserved memory | 
| Monitoring | Cache-level metrics and Amazon EventBridge events | Node-level metrics and Amazon SNS notifications | 
| Availability SLA | 99.99% | Up to 99.99%, depending on configuration | 
| Software upgrades | Automatic for minor and patch versions, customer-initiated for major versions | Managed updates applied in your maintenance window. Minor, patch, and major upgrades on demand. | 
| Global Datastore | Not supported | Supported | 
| Data tiering | Not supported | Supported on r6gd, r7gd, and r8gd nodes | 
| Durability | Not supported | Supported on Valkey 9.0 and later | 
| Distributed KV caching | Not supported | Supported on `cache.i8ge.48xlarge` with Valkey 9.1 and later | 
| Pricing model | Pay-per-use (GB-hours and ECPUs) | Pay-per-hour by node | 

Related topics:
+ [Amazon ElastiCache pricing](https://aws.amazon.com/elasticache/pricing/)
+ [Work with Amazon ElastiCache using agent skills](agent-tools-skills.md)
+ [Creating and managing a node-based ElastiCache cluster](designing-elasticache-cluster.md)
+ [Managing reserved memory for Valkey and Redis OSS](redis-memory-management.md)
+ [Reserved nodes](CacheNodes.Reserved.md)
+ [Database Savings Plans](https://aws.amazon.com/savingsplans/database-pricing/)