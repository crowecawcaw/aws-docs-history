

# Solution overview

The following diagram shows the request flow through the architecture.

![Architecture diagram. Buyer requests from users enter the AWS Cloud at Amazon CloudFront, which applies four cache behaviors. Requests for /static/* and /images/* are served from an Amazon S3 bucket through Origin Access Control (OAC). Requests for the default path and /api/products/* travel over HTTP with an X-Origin-Verify header to an Application Load Balancer (ALB) in a public subnet of a VPC. Behind the load balancer, AWS Fargate tasks run in a private subnet and connect on port 6379 to ElastiCache (Valkey) in an isolated subnet.](https://docs.aws.amazon.com/cross-service/latest/multi-tier-cdn-caching/images/cdn-caching-architecture.png)


**Note**  
To keep this tutorial simple, CloudFront connects to the ALB over HTTP, so the X-Origin-Verify header travels unencrypted between CloudFront and the ALB. For production, terminate HTTPS on the ALB with an AWS Certificate Manager certificate and set the origin protocol policy to HTTPS only. Only the `/api/products/*` path is cached at the edge; other `/api/*` paths fall through to the default, uncached behavior.

Buyer requests arrive at CloudFront, which evaluates the URL path against four cache behaviors. Each behavior routes to a different origin with its own TTL policy:

1. Static assets (`/static/*`) – CloudFront serves CSS, JavaScript, and fonts directly from Amazon S3 with year-long TTLs. Origin Access Control (OAC) restricts bucket access to CloudFront only.

1. Product images (`/images/*`) – CloudFront serves images from Amazon S3 with 30-day TTLs. Sellers trigger targeted invalidations when they update a listing photo.

1. Product application programming interface (API) (`/api/products/*`) – CloudFront caches responses from the ALB for 60 seconds. This absorbs catalog browsing spikes while keeping data reasonably fresh.

1. Dynamic pages (default) – CloudFront passes requests through to the ALB without caching. Personalized content, shopping carts, and checkout pages always reach the application.

Behind the ALB, Amazon Elastic Container Service (Amazon ECS) on AWS Fargate runs the storefront application in private subnets. The application checks ElastiCache (Valkey) before querying the database. This second cache layer reduces database load for requests that miss at the edge. A product page not yet cached at the viewer's edge location still benefits from sub-millisecond reads from Valkey instead of a full database round-trip.

This two-layer approach combines edge caching for repeated requests across all users with application caching for first-request latency within a Region. It gives you broad coverage without over-caching personalized content.