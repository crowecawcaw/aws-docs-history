

# Comparison with DAX

DynamoDB caching and Amazon DynamoDB Accelerator (DAX) both provide write-through caching for DynamoDB. They differ in how capacity is managed, what you pay for, and scaling limits. This section helps you choose between them.

**Topics**
+ [Summary of differences](#ddb-caching-comparison-dax-summary)
+ [How they differ](#ddb-caching-comparison-dax-differences)
+ [Which should you choose?](#ddb-caching-comparison-dax-choose)
+ [Comparing costs](#ddb-caching-comparison-dax-costs)

## Summary of differences
<a name="ddb-caching-comparison-dax-summary"></a>

The following table summarizes the differences between DAX and DynamoDB caching.


**Differences between DAX and DynamoDB caching**  

|  | DAX | DynamoDB caching (ElastiCache Serverless) | 
| --- | --- | --- | 
| Capacity model | Provisioned. You choose a node type and node count. | Serverless. Scales automatically with your workload. | 
| Billing | Node-hours for every node in the cluster. | ElastiCache Processing Units (ECPUs) processed and GB-hours of cached data. No additional charge for DynamoDB caching. | 
| Scaling limits | 40,000 writes per second, millions of reads per second. 768 GB of cached data. | 5 million requests per second and 5 TB of data for each cache. | 
| Application changes | Use the DAX client in place of the DynamoDB client. | Install the ElastiCache integration client at application startup. Calls to DynamoDB through the AWS SDK are unchanged. | 
| DynamoDB access control | The cluster calls DynamoDB with its service role. | The cache calls DynamoDB with the credentials of the calling principal. | 
| Network access | VPC only. | Connect through a VPC endpoint or a public endpoint. | 
| Encryption in transit | Optionally enabled when you create the cluster. | Always enabled. | 
| Billing discounts | Database Savings Plans do not apply. | Database Savings Plans apply. | 

## How they differ
<a name="ddb-caching-comparison-dax-differences"></a>

DAX and DynamoDB caching differ in capacity and scaling, pricing, application integration, and caching behavior.

### Capacity and scaling
<a name="ddb-caching-comparison-dax-capacity"></a>

A DAX cluster consists of nodes you size and scale for peak load. One node is the primary and handles all writes, with optional read replicas for read scaling, up to 11 nodes in total. Every DAX node holds a full copy of the cached data, so adding nodes increases read throughput but not cache capacity. To cache more data than your selected node type can hold, you create a new cluster with a larger node type.

DynamoDB caching runs on ElastiCache Serverless for Valkey. You create a serverless cache with DynamoDB caching enabled, and the cache automatically scales up and down with your workload with no manual management required.

### Pricing
<a name="ddb-caching-comparison-dax-pricing"></a>

DAX bills a fixed price for each node-hour consumed by the cluster. How much data the cluster holds or how many requests it serves does not affect the bill.

DynamoDB caching is available at no additional cost. You pay for ElastiCache Serverless usage for data processing in ECPUs and data stored per GB-hour.

For both DAX and DynamoDB caching, you pay DynamoDB separately for reads and writes to your tables.

### Application integration
<a name="ddb-caching-comparison-dax-integration"></a>

With DAX, you replace the DynamoDB client in your application with the DAX client.

With DynamoDB caching, you install the ElastiCache integration client ([elasticache-integration-client](https://github.com/awslabs/elasticache-integration-client) on GitHub) at application startup, configuring it with your serverless cache endpoint. Your application continues to call the same DynamoDB APIs, which are automatically routed through the cache.

### Caching behavior
<a name="ddb-caching-comparison-dax-behavior"></a>

Both DAX and DynamoDB caching support caching item, query, and scan results, negative caching, and Time to Live (TTL) expiration. They differ in the following ways.


**Caching behavior of DAX and DynamoDB caching**  

| Behavior | DAX | DynamoDB caching | 
| --- | --- | --- | 
| Cached reads | GetItem, BatchGetItem, Query, and Scan. TransactGetItems is passed to DynamoDB and not cached. | GetItem, BatchGetItem, Query, Scan, and TransactGetItems. Transaction results are cached as individual item entries, without transactional consistency guarantees. | 
| Strongly consistent reads | Passed to DynamoDB. The result is not cached. | Passed to DynamoDB. The result is updated in the cache, so you can use strongly consistent reads to refresh cached data. | 
| Writes | A written item is added to the item cache. | By default, a write updates the projections already cached for the item and does not add new entries. You can instead invalidate cached projections on write, or cache the complete item. | 
| Item entries | Items are stored by primary key. | One entry for each item, with a separate cached projection for each distinct projection expression. | 
| TTL | Item and query TTLs, set for the whole cluster in a parameter group. | Item, query, and scan TTLs, set globally or for each table. | 
| Negative caching | Negative entries expire with the item or query TTL. | A separate negative TTL configuration. | 
| Cached queries and scans after item updates | Not refreshed until the TTL expires. | Not refreshed. Run the query or scan with ConsistentRead set to true to refresh it. | 

For both DAX and DynamoDB caching, the cache is not updated when someone writes to the table directly, bypassing the cache.

## Which should you choose?
<a name="ddb-caching-comparison-dax-choose"></a>

We recommend new workloads use DynamoDB caching over DAX as its automatic scaling addresses DAX's top friction point and the serverless usage-based pricing lowers overall caching costs. However, workloads with very high memory utilization may be more cost effective on DAX.

Choose DAX when:
+ Your traffic patterns are very steady and highly predictable.
+ Your DAX cluster stays highly utilized, with the cached data using a large portion of each node's memory.

Choose DynamoDB caching when:
+ Your traffic patterns vary over time.
+ You want a serverless experience, with no management required when workload traffic changes.
+ You need more throughput or memory than a DAX cluster supports.

Choosing a write-through cache for DynamoDB is similar to choosing between provisioned and on-demand capacity for a DynamoDB table. The more predictable and fully used your capacity is, the better a provisioned model fits. The less predictable it is, the better a serverless model fits.

## Comparing costs
<a name="ddb-caching-comparison-dax-costs"></a>

DAX bills for cluster node memory regardless of utilization. As a result, DAX clusters that are scaled to handle peak throughput often have low memory utilization. Memory utilization is the amount of memory used for caching data compared to the memory available on the selected node type.

DynamoDB caching costs less than DAX for caches with low memory utilization. DynamoDB caching scales automatically with the workload, so you pay only for what you use. As a guideline, if a DAX cluster has less than 60–70% memory utilization, DynamoDB caching is probably the lower-cost option. You can check the `CacheMemoryUtilization` metric in CloudWatch for an existing DAX cluster to determine the memory utilization.