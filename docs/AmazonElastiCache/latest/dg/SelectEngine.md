

# Comparing node-based Valkey, Memcached, and Redis OSS clusters

Amazon ElastiCache supports the Valkey, Memcached, and Redis OSS cache engines. Each engine provides some advantages. Use the information in this topic to help you choose the engine and version that best meets your requirements.

**Important**  
After you create a cache, node-based cluster or replication group, you can upgrade to a newer engine version, but you cannot downgrade to an older engine version. If you want to use an older engine version, you must delete the existing cache, node-based cluster or replication group and create it again with the earlier engine version.

On the surface, the engines look similar. Each of them is an in-memory key-value store. However, in practice there are significant differences. 

**Choose Memcached if the following apply for you:**
+ You need the simplest model possible.
+ You need to run large nodes with multiple cores or threads.
+ You need the ability to scale out and in, adding and removing nodes as demand on your system increases and decreases.
+ You need to cache objects.

**Choose Valkey or Redis OSS with ElastiCache if the following apply for you:**
+ **ElastiCache version 9.2 for Valkey**

  You want prefix lookups with the Path Hash data type, server-side hot key detection with `HOTKEYS`, or hybrid search with `FT.HYBRID`. For more information, see [Finding hot keys](hot-keys.md), [Valkey 9.2](engine-versions.md#valkey-version-9.2.main), and [Path Hashes](https://valkey.io/topics/path-hashes/) on the Valkey.io website.
+ **ElastiCache version 9.1 for Valkey**

  You want a shared key-value (KV) cache for self-hosted LLM inference on the `cache.i8ge.48xlarge` node type. This node type requires Valkey 9.1 or later. For more information, see [Distributed KV caching](distributed-kv-caching.md) and [Valkey 9.1](engine-versions.md#valkey-version-9.1.main).
+ **ElastiCache version 9.0 for Valkey**

  You want built-in [full-text search, aggregations, and hybrid search](https://github.com/valkey-io/valkey-search) capabilities that extend the vector search introduced in Valkey 8.2, [hash field expiration](https://github.com/valkey-io/valkey/pull/2089) for per-field TTLs, [multi-database support in cluster mode](https://github.com/valkey-io/valkey/pull/1671), [polygon-based geospatial queries](https://github.com/valkey-io/valkey/pull/1809), up to [40% higher throughput with pipelining](https://github.com/valkey-io/valkey/pull/2092), or [atomic slot migration](https://github.com/valkey-io/valkey/pull/1949) for safer cluster scaling, or *durability* via a Multi-AZ transactional log for zero data loss during failures. For more information, see [Valkey 9.0](engine-versions.md#valkey-version-9.0.main).
+ **ElastiCache version 8.2 for Valkey**

  You want native [vector search](search.md) with microsecond latency and 95%\+ recall rate. For more information, see [Valkey 8.2](engine-versions.md#valkey-version-8.2.main).
+ **ElastiCache version 8.1 for Valkey**

  You want a [new memory-efficient hash table](https://valkey.io/blog/new-hash-table/) that reduces memory overhead by up to 20%, native [Bloom filter](https://valkey.io/topics/bloomfilters/) support, the [COMMANDLOG](https://valkey.io/commands/commandlog-get/) command, and up to 514% higher throughput for BITCOUNT. For more information, see [Valkey 8.1](engine-versions.md#valkey-version-8.1.main).
+ **ElastiCache version 8.0 for Valkey**

  You want up to 20% better memory efficiency through [embedded keys](https://github.com/valkey-io/valkey/pull/541), [per-slot metrics](https://github.com/valkey-io/valkey/pull/20), [dual-channel replication](https://github.com/valkey-io/valkey/pull/60), and [async I/O threading](https://github.com/valkey-io/valkey/pull/763). For more information, see [Valkey 8.0](engine-versions.md#valkey-version-8.main).
+ **ElastiCache version 7.2 for Valkey or version 7.0 (Enhanced) for Redis OSS**

  You want to use [Functions](https://valkey.io/topics/functions-intro/), [Sharded Pub/Sub](https://valkey.io/topics/pubsub/), or [ACL improvements](https://valkey.io/topics/acl/). For more information, see [Redis OSS Version 7.0 (Enhanced)](engine-versions.md#redis-version-7.0). 
+ **ElastiCache version 6.2 (Enhanced) for Redis OSS**

  You want the ability to tier data between memory and SSD using the r6gd node type. For more information, see [Data tiering](data-tiering.md).
+ **ElastiCache version 6.0 (Enhanced) for Redis OSS**

  You want to authenticate users with role-based access control.

  For more information, see [Redis OSS Version 6.0 (Enhanced)](engine-versions.md#redis-version-6.0).


**Comparison summary of Memcached, Valkey or Redis OSS (cluster mode disabled), and Valkey or Redis OSS (cluster mode enabled)**  

<table>
<thead>
  <tr><th></th><th> Memcached </th><th> Valkey or Redis OSS (cluster mode disabled) </th><th> Valkey or Redis OSS (cluster mode enabled) </th></tr>
</thead>
<tbody>
  <tr><td>Engine versions+</td><td>1.4.5 and later</td><td>4.0.10 and later</td><td>4.0.10 and later</td></tr>
  <tr><td rowspan="2">Data types</td><td rowspan="2">Simple </td><td>2.8.x - Complex *</td><td rowspan="2">3.2.x and later - Complex </td></tr>
  <tr><td>Complex </td></tr>
  <tr><td>Data partitioning</td><td>Yes</td><td>No</td><td>Yes</td></tr>
  <tr><td>Cluster is modifiable</td><td>Yes</td><td>Yes</td><td>Yes - Limited</td></tr>
  <tr><td>Online resharding</td><td>No</td><td>No</td><td>Yes</td></tr>
  <tr><td>Encryption</td><td>in-transit 1.6.12 and later</td><td>4.0.10 and later</td><td>4.0.10 and later</td></tr>
  <tr><td>Data tiering</td><td>No</td><td>6.2 and later</td><td>6.2 and later</td></tr>
  <tr><td>Memory efficiencies</td><td>No</td><td>Valkey 8.0 and later</td><td>Valkey 8.0 and later</td></tr>
  <tr><td>Bloom filters</td><td>No</td><td>Valkey 8.1 and later</td><td>Valkey 8.1 and later</td></tr>
  <tr><td>Vector search</td><td>No</td><td>Valkey 8.2 and later</td><td>Valkey 8.2 and later</td></tr>
  <tr><td>Full-text search</td><td>No</td><td>Valkey 9.0 and later</td><td>Valkey 9.0 and later</td></tr>
  <tr><td>Hybrid search (text + vector)</td><td>No</td><td>Valkey 9.0 and later</td><td>Valkey 9.0 and later</td></tr>
  <tr><td>Aggregation pipelines</td><td>No</td><td>Valkey 9.0 and later</td><td>Valkey 9.0 and later</td></tr>
  <tr><td>Hash field expiration</td><td>No</td><td>Valkey 9.0 and later</td><td>Valkey 9.0 and later</td></tr>
  <tr><td>Numbered databases in cluster mode</td><td>No</td><td>N/A</td><td>Valkey 9.0 and later</td></tr>
  <tr><td>Durability</td><td>No</td><td>No</td><td>Valkey 9.0 and later (sync/async)</td></tr>
  <tr><td>Large objects (distributed KV caching)</td><td>No</td><td>No</td><td>Valkey 9.1 and later (<code>cache.i8ge.48xlarge</code> only)</td></tr>
  <tr><th colspan="4">Compliance certifications</th></tr>
  <tr><td>Compliance Certification     FedRAMP<br />    HIPAA<br />    PCI DSS</td><td>  Yes - 1.6.12 and later<br />Yes - 1.6.12 and later<br />Yes</td><td>  4.0.10 and later<br />4.0.10 and later<br />4.0.10 and later</td><td>  4.0.10 and later<br />4.0.10 and later<br />4.0.10 and later</td></tr>
  <tr><td>Multi-threaded</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>Node type upgrade</td><td>Yes (engine version 1.5+)</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>Engine upgrading</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>High availability (replication)</td><td>No</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>Automatic failover</td><td>No</td><td>Optional</td><td>Required</td></tr>
  <tr><td>Pub/Sub capabilities</td><td>No</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>Sorted sets</td><td>No</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>Backup and restore</td><td>For serverless caches only, not applicable to node-based clusters</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>Geospatial indexing</td><td>No</td><td>4.0.10 and later</td><td>Yes</td></tr>
  <tr><td colspan="4"><b>Notes:</b></td></tr>
  <tr><td colspan="4"> string, objects (like databases)</td></tr>
  <tr><td colspan="4">* string, sets, sorted sets, lists, hashes, bitmaps, hyperloglog</td></tr>
  <tr><td colspan="4"> string, sets, sorted sets, lists, hashes, bitmaps, hyperloglog, geospatial indexes</td></tr>
  <tr><td colspan="4">+ Excludes versions which are deprecated, have reached or soon to reach end of life.</td></tr>
</tbody>
</table>


After you choose the engine for your cluster, we recommend that you use the most recent version of that engine. For more information, see [Supported node types](CacheNodes.SupportedTypes.md).