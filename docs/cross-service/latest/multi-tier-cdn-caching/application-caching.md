

# Adding application-level caching with Amazon ElastiCache

CloudFront handles repeated requests for the same URL from any buyer. But the first request for a given product page, or a request after the 60-second API cache TTL expires, still reaches your application. Without an application-level cache, every cache miss triggers a database query.

Amazon ElastiCache Serverless with the Valkey engine provides an in-memory cache layer between your application and database. The Fargate tasks check Valkey first. A cache hit returns product data in sub-millisecond time. A cache miss falls through to the database, and the application writes the result back to Valkey for subsequent requests.

The following AWS CDK code creates the cache security group and the serverless cache cluster:

```typescript
const cacheSecurityGroup = new ec2.SecurityGroup(this, 'CacheSG', {
  vpc,
  description: 'Allow Valkey access from application only',
  allowAllOutbound: false,
});
const cacheCluster = new elasticache.CfnServerlessCache(this, 'MarketplaceCache', {
  engine: 'valkey',
  serverlessCacheName: 'marketplace-product-cache',
  securityGroupIds: [cacheSecurityGroup.securityGroupId],
  subnetIds: vpc.selectSubnets({
    subnetType: ec2.SubnetType.PRIVATE_ISOLATED,
  }).subnetIds,
});
// Only the application security group can reach the cache
cacheSecurityGroup.addIngressRule(
  appService.service.connections.securityGroups[0],
  ec2.Port.tcp(6379),
  'Allow app to access Valkey cache');
```

**Note**  
ElastiCache Serverless requires in-transit encryption (TLS). Your application client must connect with TLS enabled; see the tls: {} option in the following application code example. The default Serverless endpoint uses port 6379 for the Valkey API, but negotiates TLS at connection time. If you use a self-managed ElastiCache cluster with TLS explicitly configured on port 6380, update the security group rule accordingly.

The cache cluster deploys in isolated subnets, with no internet route. The security group allows inbound traffic on port 6379 only from the application's security group. This restricts cache access to your Fargate tasks exclusively.

The Fargate service receives the cache endpoint as an environment variable:

```typescript
environment: {
  CACHE_ENDPOINT: cacheCluster.attrEndpointAddress,
  CACHE_PORT: cacheCluster.attrEndpointPort,
},
```

Your application implements the cache-aside pattern: check Valkey first, fall through to the database on a miss, and write the result back to Valkey for subsequent requests. The following Express.js handler shows the pattern using the iovalkey client:

```typescript
import Valkey from 'iovalkey';
const cache = new Valkey({
  host: process.env.CACHE_ENDPOINT,
  port: parseInt(process.env.CACHE_PORT || '6379', 10),
  tls: {},                    // ElastiCache Serverless requires TLS
  lazyConnect: true,
  retryStrategy: (times) => Math.min(times * 50, 2000),  // bounded backoff on reconnect
  commandTimeout: 1000,       // fail fast to the database if the cache is slow
});
app.get('/api/products/:id', async (req, res) => {
  const cacheKey = `product:${req.params.id}`;
  // 1. Check Valkey
  try {
    const cached = await cache.get(cacheKey);
    if (cached) return res.json(JSON.parse(cached));
  } catch {
    // Cache unavailable—fall through to database (fail open)
  }
  // 2. Cache miss: query the database.
  let product;
  try {
    product = await db.products.findById(req.params.id);
  } catch {
    return res.status(500).json({ error: 'Internal server error' });
  }
  if (!product) return res.status(404).json({ error: 'Not found' });
  // 3. Write back to Valkey (TTL ≤ CloudFront API TTL to avoid layer disagreement)
  try {
    await cache.set(cacheKey, JSON.stringify(product), 'EX', 60);
  } catch {
    // Write failure is non-fatal—next request will query the database again
  }
  return res.json(product);
});
```

Each try/catch block treats Valkey as an optimization, not a dependency: if the cache is unreachable, the request still succeeds from the database. This matches the 'fail open' principle: a cache outage degrades latency, not availability. Set the EX 60 write-back TTL at or below the CloudFront API cache TTL (60 seconds). This keeps the two layers from disagreeing for longer than one TTL cycle.