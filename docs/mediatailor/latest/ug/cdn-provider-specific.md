

# Set up third-party CDNs for MediaTailor ad delivery

Third-party content delivery networks (CDNs) like Akamai and Fastly can significantly improve the performance and scalability of your AWS Elemental MediaTailor (MediaTailor) ad delivery while reducing bandwidth costs. However, CDN configuration for personalized advertising requires specific settings that differ from standard video delivery.

For information about passing query parameters through third-party CDNs, see [MediaTailor manifest query parameters](manifest-query-parameters.md). For advanced routing configurations using dynamic variables, see [MediaTailor dynamic ad variables for ADS requests](variables.md).

This guide walks you through the complete process of setting up your third-party CDN to work optimally with MediaTailor. You'll learn how to configure four path-based behaviors:
+ **Ad segments (`/tm/*`)** – Cached, because they are identical for all viewers
+ **SGAI media playlists (`/v1/i-media/*`)** – Cached with a short TTL, because they are shared across viewers. This applies unless you use guided prefetch in MANIFEST mode. For more information about guided prefetch and caching, see [Guided prefetch and CDN caching](cdn-optimize-caching.md#sgai-guided-prefetch-caching).
+ **Manifests, sessions, and tracking (`/v1/session/*`, `/v1/master/*`, and the other `/v1` paths listed later)** – Not cached, so each viewer receives personalized ad insertions
+ **Default content origin (`/*`)** – Cached, honoring the origin cache control

Once complete, you'll have a CDN configuration that delivers personalized ads efficiently while maintaining optimal viewer experience.

**Note**  
This guide focuses on Akamai and Fastly configurations. For CloudFront setup instructions, see [CloudFront integration](cloudfront-specific-recommendations.md).

## Prerequisites
<a name="cdn-3p-prerequisites"></a>

Before setting up your third-party CDN with MediaTailor, make sure you have:
+ An active MediaTailor configuration that includes your content origin and ad decision server
+ Access to your CDN's configuration interface
+ A list of file extensions used in your content (.m3u8, .mpd, .ts, and so on)
+ Your CDN provider's documentation for reference

For CloudFront setup instructions instead of third-party CDNs, see [CloudFront integration](cloudfront-specific-recommendations.md).

**Terminology**  
To understand CDN configuration requirements, you need to know these manifest types:
+ **HLS manifests**:
  + *Multivariant playlist*: The top-level manifest that contains links to media playlists
  + *Media playlist*: The second-level manifest with links to content segments
+ **DASH manifests**:
  + *MPD (Media Presentation Description)*: The standard term for DASH manifests

This guide refers to all manifest files (multivariant playlists, media playlists, and MPDs) collectively as *manifests* when discussing common configuration requirements.

For general CDN configuration principles that apply to all providers, see [Set up CDN integration with MediaTailor](cdn-configuration.md).

For CDN optimization guidance, see [Performance optimization guide for CDN and MediaTailor integrations](cdn-optimization.md).

## Configure CDN caching rules
<a name="3p-cdn-config"></a>

CDN caching configuration is critical for MediaTailor ad delivery because it determines how your content reaches viewers. Proper configuration ensures that manifests remain personalized for each viewer while segments are efficiently cached to reduce origin load and improve performance.

This configuration typically takes 15–30 minutes per CDN provider. Route requests by path:
+ **Ad segments (`/tm/*`)** – Cached, because they are identical for all viewers
+ **SGAI media playlists (`/v1/i-media/*`)** – Cached with a short TTL, because they are shared across viewers. This applies unless you use guided prefetch in MANIFEST mode. For more information about guided prefetch and caching, see [Guided prefetch and CDN caching](cdn-optimize-caching.md#sgai-guided-prefetch-caching).
+ **Manifests, sessions, and tracking (`/v1/session/*`, `/v1/master/*`, and the other `/v1` paths listed later)** – Not cached, so each viewer receives personalized ad insertions
+ **Default content origin (`/*`)** – Cached, honoring the origin cache control

Follow these steps to configure your CDN's caching rules for optimal ad delivery.

Choose your CDN provider from the following tabs for specific instructions:

------
#### [ Akamai ]

Configure these behaviors in your Akamai property. Each behavior matches its own path pattern, so you can create them in any order. The default behavior handles all other requests.

**Important**  
Use path-based rules for MediaTailor requests, not file-extension rules (for example, `*.m3u8`, `*.mpd`, `*.mp4`, `*.m4s`, `*.ts`, or `*.vtt`). A `*.mp4` rule catches `/v1/dashsegment` redirects, and `/v1/session`, `/v1/tracking`, and `/v1/segment` have no file extension.

**Configure ad segment delivery**  
Route `/tm/*` requests to `segments.mediatailor.{{region}}.amazonaws.com` and cache them, because ad segments are identical for all viewers. Configure this behavior as follows:

1. Create a behavior that matches the `/tm/*` path.

1. Set **Honor Origin Cache Control** to **Yes**, with a default time-to-live (TTL) of 86400 seconds (24 hours) for when origin headers are missing.

1. Set the cache key to the URL path only.

1. Add the `Access-Control-Allow-Origin` header at your CDN if it can do so. Otherwise, forward the `Origin` header and include it in the cache key.

**Configure SGAI media playlist delivery**  
Route `/v1/i-media/*` requests to your MediaTailor playback endpoint. These server-guided ad insertion (SGAI) media playlists are shared across viewers, so you can cache them. This applies unless you use guided prefetch in MANIFEST mode (`aws.guidedPrefetchMode=MANIFEST`). In that mode, i-media playlists are per session and must not be cached. For more information, see [Guided prefetch and CDN caching](cdn-optimize-caching.md#sgai-guided-prefetch-caching). Configure this behavior as follows:

1. Create a behavior that matches the `/v1/i-media/*` path.

1. Set the cache key to the URL path and all query parameters, including the LL-HLS delivery directives.

1. Honor the origin `Cache-Control` header. MediaTailor sends a short `Cache-Control` value on these playlists, at least 1 second. It sends a longer value, up to 30 seconds, on LL-HLS blocking playlist responses.

1. If you want to cache longer than the MediaTailor default, set a fixed TTL by content type. For live, use half the segment length (half the part length for LL-HLS). For VOD, use 5 to 15 minutes.

**Configure manifest and session delivery**  
Route requests for these paths to your MediaTailor playback endpoint without caching, so that each viewer receives personalized ad insertions: `/v1/session/*`, `/v1/master/*`, `/v1/manifest/*`, `/v1/dash/*`, `/v1/tracking/*`, `/v1/segment/*`, and `/v1/dashsegment/*`. These paths cover session initialization, multivariant and media manifests, tracking, and ad segment redirects.

Manifest files contain the personalized ad insertion points that MediaTailor generates for each viewer. Caching these files would result in all viewers seeing identical ads, defeating the purpose of personalized advertising. Configure this behavior as follows:

1. Create a behavior for each of the preceding paths, with the settings in the following steps.

1. Set **Caching Option** to **No Store**.

1. Forward all query parameters and the viewer headers `User-Agent` and `X-Forwarded-For`.

1. Allow the `POST` method, which `/v1/session` requires.

1. Don't forward the viewer `Host` header to MediaTailor; send the playback endpoint hostname as `Host`.

Route `/v1/webvtt/*` requests to the same playback endpoint. MediaTailor serves a fixed placeholder subtitle file there for HLS ad breaks. You can cache it for 1 hour, or serve it with the same behavior as the preceding paths. By default, players request `/v1/interstitials/*` directly from MediaTailor, so you don't need a behavior for it.

**Configure default content delivery**  
Route all other requests to your content origin. Content segments are identical for all viewers and can be cached. Configure this behavior as follows:

1. Set the default behavior to point to your content origin.

1. Set **Honor Origin Cache Control** to **Yes**, with a default time-to-live (TTL) of 86400 seconds (24 hours).

**Note**  
After configuring these behaviors, activate your property changes in Akamai Control Center.  
The changes take effect after activation.

------
#### [ Fastly ]

Create these cache behaviors in your Fastly service. Each behavior matches its own path pattern, so you can create them in any order. The default behavior handles all other requests.

**Important**  
Use path-based rules for MediaTailor requests, not file-extension rules (for example, `*.m3u8`, `*.mpd`, `*.mp4`, `*.m4s`, `*.ts`, or `*.vtt`). A `*.mp4` rule catches `/v1/dashsegment` redirects, and `/v1/session`, `/v1/tracking`, and `/v1/segment` have no file extension.

**Configure ad segment delivery**  
Route `/tm/*` requests to `segments.mediatailor.{{region}}.amazonaws.com` and cache them, because ad segments are identical for all viewers. Configure this behavior as follows:

1. Create a request condition that matches the `/tm/*` path.

1. Set **Cache Settings** to **Honor origin cache headers**, with a default time-to-live (TTL) of 86400 seconds (24 hours) for when origin headers are missing.

1. Set the cache key to the URL path only.

1. Add the `Access-Control-Allow-Origin` header at your CDN if it can do so. Otherwise, forward the `Origin` header and include it in the cache key.

**Configure SGAI media playlist delivery**  
Route `/v1/i-media/*` requests to your MediaTailor playback endpoint. These server-guided ad insertion (SGAI) media playlists are shared across viewers, so you can cache them. This applies unless you use guided prefetch in MANIFEST mode (`aws.guidedPrefetchMode=MANIFEST`). In that mode, i-media playlists are per session and must not be cached. For more information, see [Guided prefetch and CDN caching](cdn-optimize-caching.md#sgai-guided-prefetch-caching). Configure this behavior as follows:

1. Create a request condition that matches the `/v1/i-media/*` path.

1. Set the cache key to the URL path and all query parameters, including the LL-HLS delivery directives.

1. Honor the origin `Cache-Control` header. MediaTailor sends a short `Cache-Control` value on these playlists, at least 1 second. It sends a longer value, up to 30 seconds, on LL-HLS blocking playlist responses.

1. If you want to cache longer than the MediaTailor default, set a fixed TTL by content type. For live, use half the segment length (half the part length for LL-HLS). For VOD, use 5 to 15 minutes.

**Configure manifest and session delivery**  
Route requests for these paths to your MediaTailor playback endpoint without caching, so that each viewer receives personalized ad content: `/v1/session/*`, `/v1/master/*`, `/v1/manifest/*`, `/v1/dash/*`, `/v1/tracking/*`, `/v1/segment/*`, and `/v1/dashsegment/*`. These paths cover session initialization, multivariant and media manifests, tracking, and ad segment redirects.

Manifest files must reach MediaTailor for each request to ensure proper ad personalization. Bypassing the cache for these files ensures that each viewer's unique targeting parameters are processed correctly. Configure this behavior as follows:

1. Create a request condition for each of the preceding paths, with the settings in the following steps.

1. Set **Cache Settings** to **Do not cache** for these requests.

1. Forward all query parameters and the viewer headers `User-Agent` and `X-Forwarded-For`.

1. Allow the `POST` method, which `/v1/session` requires.

1. Don't forward the viewer `Host` header to MediaTailor; send the playback endpoint hostname as `Host`.

Route `/v1/webvtt/*` requests to the same playback endpoint. MediaTailor serves a fixed placeholder subtitle file there for HLS ad breaks. You can cache it for 1 hour, or serve it with the same behavior as the preceding paths. By default, players request `/v1/interstitials/*` directly from MediaTailor, so you don't need a behavior for it.

**Configure default content delivery**  
Route all other requests to your content origin. Content segments are identical for all viewers and can be cached. Configure this behavior as follows:

1. Set the default behavior to point to your content origin.

1. Set **Cache Settings** to **Honor origin cache headers**, with a default time-to-live (TTL) of 86400 seconds (24 hours).

**Note**  
After making these changes, activate a new version of your Fastly service.  
The configuration takes effect after activation.

------

## Verify your CDN configuration
<a name="cdn-3p-verify"></a>

Verification ensures that your CDN configuration works correctly before you direct production traffic through it. These tests confirm that ad personalization functions properly and that caching provides the expected performance benefits.

Complete verification typically takes 10-15 minutes and should be performed from multiple geographic locations if possible.

After setting up your CDN, perform these checks to verify it's working correctly:

1. Test manifest personalization:

   1. Request the same content URL with different ad parameters

   1. Verify that each request returns different ad insertions

1. Test segment caching:

   1. Check CDN metrics for segment cache hit ratio (should be greater than 90%)

   1. Monitor origin traffic to confirm it's lower than direct delivery

1. Test playback performance:

   1. Play content through your CDN from different locations

   1. Verify smooth playback with no buffering issues

For comprehensive testing methodologies and advanced validation procedures, see [Testing and validation for CDN and MediaTailor integrations](cdn-integration-testing.md).

## Optimize CDN performance
<a name="cdn-3p-optimize"></a>

After verifying your basic configuration, implement these optimizations to maximize performance and minimize costs:

### Monitor key performance metrics
<a name="cdn-3p-optimize-monitoring"></a>

Track these metrics to ensure optimal performance:

Cache hit ratio  
**Target:** Greater than 90% for video segments  
**Impact:** Higher ratios reduce origin load and improve viewer experience  
**Monitor:** Check your CDN provider's analytics dashboard daily

Origin response time  
**Target:** Less than 200ms for manifest requests  
**Impact:** Faster manifest delivery reduces startup time for viewers  
**Monitor:** Set up alerts for response times exceeding 500ms

Error rates  
**Target:** Less than 0.1% for all requests  
**Impact:** High error rates indicate configuration issues or origin problems  
**Monitor:** Set up alerts for error rates exceeding 1%

### Fine-tune caching behavior
<a name="cdn-3p-optimize-tuning"></a>

Adjust these settings based on your content characteristics and viewer patterns:

Segment TTL optimization  
**Live content:** Use shorter TTL (1-4 hours) to ensure timely updates  
**VOD content:** Use longer TTL (24-48 hours) to maximize cache efficiency  
**Ad segments:** Consider shorter TTL (30 minutes to 2 hours) for frequently updated ad content  
For comprehensive TTL recommendations and caching strategies across all MediaTailor workflows, see [Caching optimization for CDN and MediaTailor integrations](cdn-optimize-caching.md).

Geographic optimization  
**Multi-region origins:** Configure origin selection based on viewer location  
**Edge locations:** Enable additional edge locations in regions with high viewer concentration  
**Failover:** Configure backup origins for high availability

### Optimize costs
<a name="cdn-3p-optimize-cost"></a>

Implement these strategies to reduce CDN costs while maintaining performance:
+ **Compression:** Enable gzip compression for manifest files to reduce bandwidth usage
+ **Purging strategy:** Implement selective cache purging instead of full cache clears
+ **Traffic analysis:** Review traffic patterns monthly to identify optimization opportunities
+ **Tier selection:** Use appropriate CDN service tiers based on your performance requirements

## Troubleshoot third-party CDN issues
<a name="cdn-3p-troubleshooting"></a>

CDN configuration issues typically manifest as either ad personalization problems or performance degradation. Use this systematic approach to identify and resolve the most common issues that affect MediaTailor ad delivery.

Most troubleshooting can be completed within 15-30 minutes by checking the specific symptoms and applying the corresponding solutions.

If viewers experience problems with ad delivery or playback quality, use this guide to identify and resolve common CDN configuration issues:

Akamai: Cached manifests  
**Symptom:** Viewers see identical ads even when you configure different targeting parameters.  
**Solution:** Verify that you applied the **No Store** caching option to manifest paths.  
Also verify that you included query parameters in the cache key.

Fastly: Incorrect cache keys  
**Symptom:** Viewers experience inconsistent ad personalization.  
Viewers might also see ads intended for other viewers.  
**Solution:** Verify that you configured the **Forward** settings to include all query parameters in the cache key.

General: High origin traffic  
**Symptom:** Your origin servers experience unexpectedly high traffic  
**Solution:** Verify segment caching settings and time-to-live (TTL) values.  
Check cache hit ratios in your CDN metrics.

General: Playback errors  
**Symptom:** Viewers experience buffering or playback failures  
**Solution:** Check CDN routing rules and origin health.  
Verify that all required headers are being forwarded correctly.

**Note**  
If these solutions don't resolve your issue, check your CDN provider's documentation. You can also contact their support team for additional troubleshooting steps.

For general CDN troubleshooting guidance, see [Troubleshoot issues with MediaTailor and CDN integration](cdn-troubleshooting.md).