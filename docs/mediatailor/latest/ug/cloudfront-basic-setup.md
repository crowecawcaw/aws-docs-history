

# Set up basic CloudFront integration with MediaTailor

AWS Elemental MediaTailor integration with Amazon CloudFront improves content delivery performance for your viewers. This topic guides you through setting up a basic CloudFront distribution for MediaTailor. With this integration, your viewers can access personalized content through the CloudFront network. You'll also learn how to configure proper caching for different content types.

For information about passing query parameters through CloudFront for authorization and routing, see [MediaTailor manifest query parameters](manifest-query-parameters.md). For advanced routing using dynamic variables, see [MediaTailor domain variables for multiple content sources](variables-domains.md).

## Prerequisites
<a name="cf-basic-prerequisites"></a>

Before configuring CloudFront with MediaTailor, ensure you have the following:
+ An active AWS account with permissions to create and manage CloudFront distributions
+ A configured MediaTailor playback configuration (see [Using AWS Elemental MediaTailor to insert ads](configurations.md))
+ Your content origin server properly set up and accessible
+ Basic understanding of video streaming concepts (HLS/DASH)

## Configuring CloudFront distribution
<a name="cf-basic-configuration"></a>

A basic MediaTailor integration uses a single CloudFront distribution with three origins: your content origin, the MediaTailor playback endpoint, and the MediaTailor ad segment host. The default behavior serves your content origin. Separate path-based behaviors send ad segments and personalized manifests to MediaTailor. For more information about the three origins, see [Three-origin architecture](cf-comprehensive-configuration.md#cf-three-origin-architecture).

Follow these steps to create the distribution with your content origin and the default behavior:

**To create a CloudFront distribution for MediaTailor**

1. Sign in to the AWS Management Console and open the CloudFront console at [https://console.aws.amazon.com/cloudfront/v3/home](https://console.aws.amazon.com/cloudfront/v3/home).

1. Choose **Create Distribution**.

1. For **Origin domain**, enter the domain of your content origin (for example, an AWS Elemental MediaPackage V2 or Amazon S3 endpoint).

1. For **Protocol**, select **HTTPS only**.

1. For **Name**, enter `ContentOrigin`.

1. Configure the default cache behavior settings:

   1. For **Path pattern**, use the default value (`*`).

   1. For **Compress objects automatically**, select **Yes**.

   1. For **Viewer protocol policy**, select **Redirect HTTP to HTTPS**.

   1. For **Allowed HTTP methods**, select **GET, HEAD**.

   1. For **Cache policy**, select **CachingOptimized**, because content segments are identical for all viewers.

   1. For **Origin request policy**, select **None**.

   1. For **Response headers policy**, select **CORS-with-preflight-and-SecurityHeadersPolicy** to apply consistent CORS handling to content and ads.
**Note**  
When you attach the CORS response headers policy, CloudFront adds `Access-Control-Allow-Origin: *` at the edge if your origin doesn't return that header. For this reason, this behavior doesn't forward the `Origin` header to your origin or include it in the cache key. If your origin returns its own CORS headers, CloudFront passes them through unchanged.

1. Configure the distribution settings:

   1. For **Price class**, select the option that best matches your audience locations.

   1. For **AWS WAF web ACL**, select an existing web ACL or leave as **Do not enable security protections**.

   1. For **Default root object**, leave empty.

   1. For **Standard logging**, select **On** to enable logging.

1. Choose **Create Distribution**.

Next, add the two MediaTailor origins to the distribution:

**To add the MediaTailor origins**

1. In the CloudFront console, select your distribution.

1. Choose the **Origins** tab, and then choose **Create origin**.

1. For **Origin domain**, enter your playback endpoint host (for example, `a1b2c3d4e5f60718293a4b5c6d7e8f90.mediatailor.us-east-1.amazonaws.com`). This is the host from your playback configuration's manifest endpoint prefix.

1. For **Protocol**, select **HTTPS only**.

1. For **Name**, enter `MediaTailorManifests`, and then choose **Create origin**.

1. Repeat these steps for the ad segment host. Enter `segments.mediatailor.{{region}}.amazonaws.com` as the origin domain, and enter `MediaTailorSegments` as the name.

## Configuring cache behaviors
<a name="cf-cache-behaviors"></a>

After creating your distribution and origins, configure cache behaviors that route each type of request to the right origin. This section covers basic cache behavior setup for CloudFront.

CloudFront evaluates behaviors in order and uses the first matching path pattern. Create these behaviors in this order:

1. `/tm/*` – ad segments and ad playlists

1. `/v1/i-media/*` – SGAI media playlists (SGAI only)

1. `/v1/*` – personalized manifests, sessions, and tracking

Requests that don't match these patterns, such as content segments, go to your content origin through the default behavior.

**Important**  
Use path-based behaviors for MediaTailor requests, not file-extension behaviors (for example, `*.m3u8`, `*.mpd`, `*.mp4`, `*.m4s`, or `*.ts`). A file-extension behavior that comes before the `/v1/*` behavior catches MediaTailor manifests and `/v1/dashsegment` redirects, which end in `.mp4`. Because the `/tm/*` behavior comes first, ad segments always use the correct origin.

For comprehensive caching optimization including advanced TTL settings, cache key configurations, and performance tuning, see [Caching optimization for CDN and MediaTailor integrations](cdn-optimize-caching.md) in the CDN optimization guide.

### Configuring segment cache behavior
<a name="cf-segment-behavior"></a>

#### Configuring ad segment cache behavior
<a name="cf-ad-segment-behavior"></a>

Ad segments and ad playlists use the `/tm/*` path pattern. Ad segments are identical for all viewers, so CloudFront can cache them. They also require CORS handling. Follow these steps:

**To configure ad segment cache behavior**

1. In the CloudFront console, select your distribution.

1. Choose the **Behaviors** tab.

1. Choose **Create behavior**.

1. For **Path pattern**, enter `/tm/*` to match ad segments served by MediaTailor.

1. For **Origin**, select the `MediaTailorSegments` origin.

1. For **Cache policy**, select **CachingOptimized**.

1. For **Origin request policy**, select **None**.

1. For **Response headers policy**, select **CORS-with-preflight-and-SecurityHeadersPolicy** to include CORS headers in responses.

1. Choose **Create**.

#### Content segment cache behavior
<a name="cf-content-segment-behavior"></a>

You don't need to create separate behaviors for content segments. The default behavior that you configured when you created the distribution sends content segment requests to your content origin and caches them with the **CachingOptimized** policy. This works for all segment formats, such as `.ts`, `.mp4`, `.m4s`, `.cmfv`, and `.cmfa`.

### Configuring SGAI media playlist cache behavior
<a name="cf-sgai-basic-behavior"></a>

If you use server-guided ad insertion (SGAI), create a `/v1/i-media/*` behavior before the `/v1/*` behavior. It routes to the `MediaTailorManifests` origin and uses a custom cache policy and the **AllViewerExceptHostHeader** origin request policy. For the cache policy values, see [Precedence 1: Server-guided ad insertion behavior](cf-comprehensive-configuration.md#cf-sgai-behavior).

This applies unless you use guided prefetch in MANIFEST mode (`aws.guidedPrefetchMode=MANIFEST`). In that mode, i-media playlists are per session and must not be cached. For more information, see [Guided prefetch and CDN caching](cdn-optimize-caching.md#sgai-guided-prefetch-caching).

### Configuring manifest cache behavior
<a name="cf-manifest-behavior"></a>

Don't cache manifests because they contain personalized content. The `/v1/*` path pattern covers sessions, multivariant and media playlists, DASH manifests, tracking, ad segment redirects, and subtitle filler. Follow these steps to configure the cache behavior:

**To configure manifest cache behavior**

1. In the CloudFront console, select your distribution.

1. Choose the **Behaviors** tab.

1. Choose **Create behavior**.

1. For **Path pattern**, enter `/v1/*` to match HLS and DASH requests to MediaTailor.

1. For **Origin**, select the `MediaTailorManifests` origin.

1. For **Allowed HTTP methods**, select **GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE**. MediaTailor requires `POST` for `/v1/session`.

1. For **Cache policy**, select **CachingDisabled**.

1. For **Origin request policy**, select **AllViewerExceptHostHeader** so that CloudFront forwards the viewer headers and query strings MediaTailor needs for personalized manifests, without forwarding the viewer `Host` header.

1. For **Response headers policy**, select **CORS-with-preflight-and-SecurityHeadersPolicy**.

1. Choose **Create**.

This configuration ensures that each viewer receives a personalized manifest with their specific ad content. The CDN doesn't cache these manifests, so each request goes directly to MediaTailor.

If this distribution also serves channel assembly, add a `/v1/channel/*` behavior before `/v1/*`. For more information, see [Behavior order for MediaTailor requests](cdn-routing-behaviors.md#manifest-routing).

## Updating MediaTailor configuration
<a name="cf-mediatailor-config"></a>

After setting up your CloudFront distribution, update your MediaTailor configuration to use the CloudFront domain:

**To update your MediaTailor configuration**

1. Open the [MediaTailor console](https://console.aws.amazon.com/mediatailor/home).

1. Select the configuration you want to update.

1. In the **Advanced settings** of the **CDN configuration** section, enter your CloudFront distribution domain name (for example, `d1234abcdef.cloudfront.net`) in the **CDN content segment prefix** field.

1. Enter the same domain name in the **CDN ad segment prefix** field, so that ad segments use the `/tm/*` behavior.

1. Save your changes.

With this configuration, MediaTailor generates manifests with URLs that point to your CloudFront distribution instead of directly to the origin.

## Testing your integration
<a name="cf-basic-testing"></a>

After configuring your CloudFront distribution and updating your MediaTailor configuration, test the integration:

**To test your CloudFront and MediaTailor integration**

1. Request a manifest through your CloudFront distribution (for example, `https://d1234abcdef.cloudfront.net/v1/master/12345/my-config/index.m3u8`).

1. Verify that the manifest contains segment URLs that point to your CloudFront domain.

1. Play the content through a video player and verify that both content and ads play correctly.

1. Check CloudFront logs to ensure requests are being routed correctly.

## Example configuration
<a name="cf-basic-example"></a>

Here's an example of the cache behaviors for a CloudFront distribution with MediaTailor. The origin IDs match the origin names that you created in the previous steps:

**Example CloudFront distribution configuration example**  

```
{
  "DefaultCacheBehavior": {
    "TargetOriginId": "ContentOrigin",
    "ViewerProtocolPolicy": "redirect-to-https",
    "AllowedMethods": {
      "Quantity": 2,
      "Items": ["GET", "HEAD"]
    },
    "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6",
    "ResponseHeadersPolicyId": "eaab4381-ed33-4a86-88ca-d9558dc6cd63",
    "Comment": "Default behavior with CachingOptimized and CORS-with-preflight-and-SecurityHeadersPolicy"
  },
  "CacheBehaviors": [
    {
      "PathPattern": "/tm/*",
      "TargetOriginId": "MediaTailorSegments",
      "ViewerProtocolPolicy": "redirect-to-https",
      "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6",
      "ResponseHeadersPolicyId": "eaab4381-ed33-4a86-88ca-d9558dc6cd63",
      "Comment": "Ad segments with CachingOptimized and CORS-with-preflight-and-SecurityHeadersPolicy"
    },
    {
      "PathPattern": "/v1/*",
      "TargetOriginId": "MediaTailorManifests",
      "ViewerProtocolPolicy": "redirect-to-https",
      "AllowedMethods": {
        "Quantity": 7,
        "Items": ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]
      },
      "CachePolicyId": "4135ea2d-6df8-44a3-9df3-4b5a84be39ad",
      "OriginRequestPolicyId": "b689b0a8-53d0-40ab-baf2-68738e2966ac",
      "ResponseHeadersPolicyId": "eaab4381-ed33-4a86-88ca-d9558dc6cd63",
      "Comment": "Manifests with CachingDisabled and AllViewerExceptHostHeader"
    }
  ]
}
```

This example shows:
+ **Default behavior**: Sends content segment requests to your content origin, using `CachingOptimized`
+ **Ad segment behavior (/tm/\*)**: Sends requests to the MediaTailor segments origin, using `CachingOptimized` because ad segments are identical for all viewers
+ **Manifest behavior (/v1/\*)**: Sends requests to the MediaTailor playback endpoint, using `CachingDisabled` and `AllViewerExceptHostHeader` for dynamic content

## Next steps
<a name="cf-basic-next-steps"></a>

After setting up your basic CloudFront integration with MediaTailor, consider these next steps:
+ Optimize performance with additional CloudFront features (see [Optimizing MediaTailor performance with CloudFront features](cloudfront-performance-optimization.md))
+ Implement multi-Region resilience with MQAR (see [Implement multi-Region resilience for MediaTailor with MQAR](media-quality-resiliency.md))
+ Set up monitoring and troubleshooting (see [Monitor and troubleshoot your CloudFront and MediaTailor integration](monitoring-and-troubleshooting.md))