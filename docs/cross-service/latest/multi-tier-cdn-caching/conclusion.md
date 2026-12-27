

# Conclusion

You now have a marketplace storefront with two complementary cache layers. At the edge, Amazon CloudFront serves static assets and cacheable API responses. In-Region, Amazon ElastiCache (Valkey) absorbs database load for cache misses. Each content type has its own TTL policy, configured through CloudFront cache behaviors and deployed as a single AWS CDK stack. This applies to immutable static files, seller-managed images, cacheable API responses, and dynamic pages.

The core idea is to stop treating caching as one switch. Match a caching decision to each content type, and layer an in-Region cache behind the edge. This approach flattens cost against traffic instead of scaling it linearly, and it never serves a stale checkout page.

For marketplace operators who procure infrastructure through AWS Marketplace, this architecture uses only standard AWS services available in every AWS Region. It requires no third-party CDN or caching vendor. Deploying through a single AWS CDK stack means your procurement and compliance teams see one CloudFormation deployment with auditable resource definitions. You can tear it down and redeploy as your storefront evolves.

To learn more, see the following resources:
+ [CloudFront cache behaviors and policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/understanding-the-cache-key.html)
+ [ElastiCache Serverless (Valkey)](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/serverless.html)
+ [Origin Access Control for Amazon S3 origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)