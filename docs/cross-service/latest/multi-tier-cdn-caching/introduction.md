

# How do I cache a marketplace storefront on AWS?

*Contributors: Gopal Surapaneni*

Build a two-layer cache, with a different caching policy for each type of content:
+ **Edge layer:** Amazon CloudFront caches static assets, product images, and catalog API responses at edge locations close to buyers.
+ **Application layer:** Amazon ElastiCache (Valkey) caches catalog data in front of the database.
+ **Origins:** Amazon Simple Storage Service (Amazon S3) for assets and images, and an Application Load Balancer (ALB) for the application.

This solution deploys the whole architecture with the AWS Cloud Development Kit (AWS CDK) in TypeScript.

The complete AWS CDK source for this guide is available in the following GitHub repository: [Full CDK sample repository on the GitHub website](https://github.com/aws-samples/aws-cdk-examples/tree/main/typescript/marketplace-cdn-cache).

## The problem this solves
<a name="the-problem-this-solves"></a>

A marketplace storefront without a caching strategy has these problems:
+ **Product images** are served from a single-Region Amazon S3 bucket, so latency rises for buyers far from that Region.
+ **Catalog API calls** query the database on every request.
+ **Personalized storefront pages** bypass caching entirely, because the whole response varies by user.

As a result, the origin handles traffic that edge locations can serve, international buyers see higher latency, and infrastructure costs grow in step with traffic.

## Caching policy by content type
<a name="caching-policy-by-content-type"></a>

A single cache setting can't serve all of these. Each content type needs its own policy:


| Content type | Where it's cached | Cache duration (time to live, or TTL) | How it stays current | 
| --- | --- | --- | --- | 
| Static assets (CSS, JavaScript, fonts) | CloudFront edge | Long | Versioned file names | 
| Product images | CloudFront edge | Moderate | Invalidation when a seller updates an image | 
| Catalog API responses | CloudFront edge, and ElastiCache (Valkey) in front of the database | Short | Expiry; short TTLs still absorb traffic spikes | 
| Personalized pages | Not cached at the edge | None | Served from the ALB origin on every request | 

## When this architecture fits (and when it doesn't)
<a name="when-this-architecture-fits"></a>

This two-layer pattern pays off when a large share of traffic is cacheable and shared across buyers: product catalogs, images, and static assets that many users request and that tolerate brief staleness. It is a weaker fit in three cases:
+ **Highly personalized catalogs.** If most responses vary by user (per-buyer pricing, personalized rankings, account-specific availability), each variation becomes its own cache key, so the edge layer rarely registers a hit and mostly forwards to the origin. When personalization dominates the catalog, invest in origin and database scaling first, and cache only the assets and responses that are genuinely shared.
+ **Low or bursty traffic.** The caches earn their keep through repeated requests for the same object before the entry expires. On a low-traffic storefront, many entries expire between requests, so hit rates stay low while you still pay for the ElastiCache cluster, the ALB, and the NAT gateway. Below a certain request volume, a simpler single-origin setup is more cost-effective.
+ **Strict freshness requirements.** Any cached value can be served up to its TTL out of date. For data that must be exact at read time (live inventory counts, real-time pricing, or anything needing read-after-write consistency), caching risks showing a stale number. Keep those paths uncached, or on a very short TTL you have explicitly accepted, and reserve the two-layer pattern for content that tolerates eventual consistency.