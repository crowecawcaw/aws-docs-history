

# Configuring cache behaviors by content type

A single CloudFront distribution serves the entire marketplace domain. You define separate cache behaviors for each URL path pattern, each with its own origin and TTL policy. This avoids the common mistake of applying one caching rule to all content, which either over-caches dynamic pages (serving stale data) or under-caches static assets (wasting edge capacity).

The origin-verification secret shared with the ALB is read from AWS Secrets Manager rather than hardcoded (the next section shows how it's created):

```typescript
// originVerifySecret is created in "Securing origins with OAC and custom headers".
const originVerifyHeaderValue = originVerifySecret
  .secretValueFromJson('headerValue')
  .unsafeUnwrap(); // Resolved by CloudFormation at deploy time. The value is still visible in the synthesized template and in the CloudFront and ALB configuration.
```

**Note**  
CloudFormation substitutes the secret value into the CloudFront distribution configuration and the ALB listener rule, where anyone with `cloudfront:GetDistributionConfig` or `elbv2:DescribeRules` permission can read it. Rotating the secret requires a redeploy, and the CloudFront origin header and the ALB listener rule must change together.

The following AWS CDK code defines the CloudFront distribution and its cache behaviors:

```typescript
const distribution = new cloudfront.Distribution(this, 'MarketplaceCDN', {
  defaultBehavior: {
    origin: new origins.LoadBalancerV2Origin(appService.loadBalancer, {
      protocolPolicy: cloudfront.OriginProtocolPolicy.HTTP_ONLY,
      customHeaders: { 'X-Origin-Verify': originVerifyHeaderValue },
    }),
    viewerProtocolPolicy: cloudfront.ViewerProtocolPolicy.REDIRECT_TO_HTTPS,
    cachePolicy: cloudfront.CachePolicy.CACHING_DISABLED,
    originRequestPolicy: cloudfront.OriginRequestPolicy.ALL_VIEWER,
  },
  additionalBehaviors: {
    '/static/*': {
      origin: origins.S3BucketOrigin.withOriginAccessControl(assetsBucket),
      viewerProtocolPolicy: cloudfront.ViewerProtocolPolicy.REDIRECT_TO_HTTPS,
      cachePolicy: cloudfront.CachePolicy.CACHING_OPTIMIZED,
    },
    '/images/*': {
      origin: origins.S3BucketOrigin.withOriginAccessControl(assetsBucket),
      viewerProtocolPolicy: cloudfront.ViewerProtocolPolicy.REDIRECT_TO_HTTPS,
      cachePolicy: new cloudfront.CachePolicy(this, 'ImagesCachePolicy', {
        defaultTtl: cdk.Duration.days(30),
        maxTtl: cdk.Duration.days(365),
        minTtl: cdk.Duration.days(1),
      }),
    },
    '/api/products/*': {
      origin: new origins.LoadBalancerV2Origin(appService.loadBalancer, {
        protocolPolicy: cloudfront.OriginProtocolPolicy.HTTP_ONLY,
        customHeaders: { 'X-Origin-Verify': originVerifyHeaderValue },
      }),
      viewerProtocolPolicy: cloudfront.ViewerProtocolPolicy.REDIRECT_TO_HTTPS,
      cachePolicy: new cloudfront.CachePolicy(this, 'ProductApiCachePolicy', {
        defaultTtl: cdk.Duration.seconds(60),
        maxTtl: cdk.Duration.seconds(300),
        minTtl: cdk.Duration.seconds(1),
        queryStringBehavior: cloudfront.CacheQueryStringBehavior.all(),
      }),
    },
  },
  enableLogging: true,
});
```

The CACHING\_DISABLED policy on the default behavior means checkout, cart, and personalized pages always reach your application. The CACHING\_OPTIMIZED policy on /static/\* uses CloudFront's maximum default TTL, appropriate for versioned assets with cache-busting filenames. The product API behavior forwards query strings so that /api/products?category=electronics and /api/products?category=books cache separately.