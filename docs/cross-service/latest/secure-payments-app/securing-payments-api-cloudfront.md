

# Optional: Add Amazon CloudFront for global edge presence

If your payment API serves customers worldwide, an Amazon CloudFront distribution in front of API Gateway provides lower latency, AWS Shield Standard DDoS protection, and custom domain support through AWS Certificate Manager (ACM), with no caching (every request passes through to the backend).

The following AWS CDK snippet creates the distribution, with the API Gateway REST API as its origin.

```javascript
const distribution = new cloudfront.Distribution(this, "PaymentsCdn", {
  defaultBehavior: {
    origin: new origins.RestApiOrigin(api),
    viewerProtocolPolicy: cloudfront.ViewerProtocolPolicy.HTTPS_ONLY,
    allowedMethods: cloudfront.AllowedMethods.ALLOW_ALL,
    cachePolicy: cloudfront.CachePolicy.CACHING_DISABLED,
    originRequestPolicy: cloudfront.OriginRequestPolicy.ALL_VIEWER_EXCEPT_HOST_HEADER,
  },
});
```

The `ALL_VIEWER_EXCEPT_HOST_HEADER` origin request policy forwards the viewer's headers, cookies, and query strings to API Gateway, but not the `Host` header. API Gateway rejects requests whose `Host` header doesn't match its own domain.

The `REGIONAL` AWS WAF web ACL from earlier still protects all traffic at the API Gateway stage. If you also want edge-level AWS WAF evaluation, create a second web ACL with scope `CLOUDFRONT` in the US East (N. Virginia) Region and attach it to the distribution.