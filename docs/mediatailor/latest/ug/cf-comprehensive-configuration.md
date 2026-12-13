

# Production-ready CloudFront configuration for MediaTailor

This CloudFront distribution configuration provides everything you need to deliver MediaTailor content with server-side ad insertion at scale. Copy this configuration and customize it with your specific origins and requirements.

**What this configuration accomplishes**  
This configuration creates a production-ready CloudFront distribution that handles all MediaTailor request types with optimal caching and performance. It includes three origins (your content, MediaTailor segments, and MediaTailor manifests) and four path cache behaviors (Precedence 0 through 3, where Precedence 3 is optional) plus the default behavior, which together route requests correctly and cache content appropriately.

**When to use this configuration**  
This setup is ideal for live streaming, video-on-demand, and hybrid workflows that require server-side ad insertion.

## Three-origin architecture
<a name="cf-three-origin-architecture"></a>

MediaTailor uses a three-origin architecture pattern to optimize content delivery and ad insertion performance. Each origin serves a specific purpose in the ad insertion workflow:

Your content origin  
This is your true content origin that feeds MediaTailor. For example, this could be AWS Elemental MediaPackage V2 or another content delivery service. This origin serves your original content before ad insertion. Common examples include:  
+ MediaPackage V2 packaging configurations
+ Third-party content delivery networks
+ On-premises streaming servers
+ Amazon S3 buckets with static content

MediaTailor segments origin  
This origin uses the hostname `segments.mediatailor.{{region}}.amazonaws.com` and serves transcoded ad segments and ad playlists (`/tm/*`), including ad segment requests redirected from `/v1/segment/*` and `/v1/dashsegment/*`. This origin handles:  
+ Transcoded ad segments in the same format as your content
+ Ad playlists under the `/tm/*` path
+ Ad segment requests redirected from `/v1/segment/*` and `/v1/dashsegment/*`

MediaTailor manifests origin  
This origin uses the hostname from your playback configuration's manifest endpoint prefix (for example, `a1b2c3d4e5f60718293a4b5c6d7e8f90.mediatailor.us-east-1.amazonaws.com`). MediaTailor selects the playback configuration from the request path, not from the hostname. This origin provides:  
+ Personalized HLS and DASH manifests with viewer-specific ad insertion
+ Server-guided ad insertion (SGAI) manifests for cacheable content
+ Ad tracking and beacon handling for server-side reporting

Because MediaTailor selects the playback configuration from the request path, multiple playback configurations can share the same CloudFront distribution and origin when you include the playback configuration name in the request path. For example:
+ `https://your-distribution.cloudfront.net/v1/master/{{hashed-account-id}}/sports-live/{{asset}}.m3u8`
+ `https://your-distribution.cloudfront.net/v1/master/{{hashed-account-id}}/news-vod/{{asset}}.m3u8`

Select origin request policies based on content type to prevent cache poisoning while ensuring proper functionality. The key distinction is between cacheable and non-cacheable content:
+ **Manifests (non-cacheable)**: Use `AllViewerExceptHostHeader` to forward the viewer headers and query strings MediaTailor needs for dynamic content, without forwarding the viewer `Host` header. Because manifests aren't cached, there's no cache poisoning risk.
+ **Segments (cacheable)**: Use `None` for optimal performance.
+ **Content origins (Amazon S3, MediaPackage V2, or custom)**: Use `None` with the CORS response headers policy. Use `CORS-S3Origin` only if your origin needs the `Origin` header, for example when you rely on your Amazon S3 bucket's own CORS rules.

The following table lists the three origins, with their domain name and purpose.


**CloudFront origins for MediaTailor**  

| Origin name | Domain name | Purpose | 
| --- | --- | --- | 
| ContentOrigin | Your content origin domain (for example, an MediaPackage V2 or Amazon S3 endpoint) | Serves your original content before ad insertion | 
| MediaTailorSegments | segments.mediatailor.{{region}}.amazonaws.com | Serves transcoded ad segments and ad playlists (/tm/\*) | 
| MediaTailorManifests | Your playback endpoint host, from your playback configuration's manifest endpoint prefix | Serves personalized HLS and DASH manifests and handles ad tracking | 

## Cache behavior precedence and configuration
<a name="cf-behavior-precedence"></a>

MediaTailor requires specific cache behavior configurations to handle different types of requests properly. The precedence of cache behaviors is critical because CDNs process them in order (smallest to largest) and use the behavior for the first matching path pattern. Understanding this precedence is essential for troubleshooting:
+ **Precedence 0**: Most specific patterns (like `/tm/*`) are evaluated first
+ **Higher precedence numbers**: Less specific patterns are evaluated in order
+ **Default behavior**: Catches all requests that don't match other patterns

If requests aren't behaving as expected, check that your path patterns don't overlap in unintended ways.

The following table lists the cache behaviors in precedence order, with the target origin and policies for each one.


**CloudFront cache behaviors for MediaTailor**  

| Precedence | Path pattern | Origin | Cache policy | Origin request policy | 
| --- | --- | --- | --- | --- | 
| 0 | /tm/\* | MediaTailorSegments | Managed-CachingOptimized | None | 
| 1 | /v1/i-media/\* | MediaTailorManifests | A custom cache policy | AllViewerExceptHostHeader | 
| 2 | /v1/\* | MediaTailorManifests | Managed-CachingDisabled | AllViewerExceptHostHeader | 
| 3 (Optional) | /v1/segment/\* | MediaTailorManifests | Managed-CachingDisabled | AllViewerExceptHostHeader | 
| Default | (\*) | ContentOrigin | Managed-CachingOptimized | None | 

All five behaviors use the `Managed-CORS-with-preflight-and-SecurityHeadersPolicy` response headers policy.

### Precedence 0: Ad segments path behavior
<a name="cf-transcode-manage-behavior"></a>

This behavior serves MediaTailor ad segments and ad playlists. Players request them either directly from manifest URLs or after a `/v1/segment` or `/v1/dashsegment` redirect. CloudFront applies the following behaviors to all requests with a `/tm/*` path pattern. It comes first so that file-extension or `/v1/*` patterns don't catch ad playlists and segments.
+ **Path pattern:** `/tm/*`

  Example URLs that match this pattern:
  + `https://your-distribution.cloudfront.net/tm/{{hashed-account-id}}/{{creative-id}}/ad-segment-001.ts`
  + `https://your-distribution.cloudfront.net/tm/{{hashed-account-id}}/{{creative-id}}/transcoded-ad.mp4`
+ **Origin:** The origin that you created with the `segments.mediatailor.{{region}}.amazonaws.com` domain. 

  This is the **MediaTailorSegments** origin from [Three-origin architecture](#cf-three-origin-architecture). 
+ **Cache policy:** `Managed-CachingOptimized`

  For details about what's included in the CloudFront managed cache policy, see [CachingOptimized](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html#managed-cache-caching-optimized) in the CloudFront user guide. You can also use these same settings from the managed policy in your third-party CDN.
+ **Origin request policy:** `None`
+ **Response headers policy:** `Managed-CORS-with-preflight-and-SecurityHeadersPolicy`

  For details about what's included in the response headers policy, see [CORS-with-preflight-and-SecurityHeadersPolicy](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-response-headers-policies.html#managed-response-headers-policies-cors-preflight-security) in the CloudFront user guide. 

#### Adapting these settings to other CDNs
<a name="adapting-to-other-cdns"></a>

If you're using a CDN other than CloudFront, look for equivalent settings that accomplish the following.

**Path pattern matching**  
Configure a specific behavior for the `/tm/*` path pattern to handle MediaTailor ad segments

**CORS handling**  
If your CDN can always add the `Access-Control-Allow-Origin` header itself, do that. Otherwise, forward the `Origin` header and include it in the cache key, because the ad segment origin returns CORS headers only for requests that include an `Origin` header

The specific terminology and configuration options will vary by CDN provider, but the underlying principles remain the same.

### Precedence 1: Server-guided ad insertion behavior
<a name="cf-sgai-behavior"></a>

This behavior handles [MediaTailor server-guided ad insertion overview and implementation](server-guided.md) (SGAI) requests when customers configure guided mode, which provides cacheable manifests. CloudFront applies the following behaviors to all requests with a `/v1/i-media/*` path pattern. SGAI allows for better caching performance because the manifests are not viewer-specific. This applies unless you use guided prefetch in MANIFEST mode (`aws.guidedPrefetchMode=MANIFEST`). In that mode, i-media playlists are per session and must not be cached. For more information, see [Guided prefetch and CDN caching](cdn-optimize-caching.md#sgai-guided-prefetch-caching).
+ **Path pattern:** `/v1/i-media/*` (iMedia path for SGAI)

  SGAI is supported for HLS only. Example URL that matches this pattern:
  + `https://your-distribution.cloudfront.net/v1/i-media/{{hashed-account-id}}/{{playback-config-name}}/{{session-data}}/0.m3u8`
+ **Origin:** The origin that you created with the playback endpoint host (for example, `a1b2c3d4e5f60718293a4b5c6d7e8f90.mediatailor.us-east-1.amazonaws.com`). 

  This is the **MediaTailorManifests** origin from [Three-origin architecture](#cf-three-origin-architecture). 
+ **Cache policy:** A custom cache policy

  Create a custom cache policy for this behavior rather than using `Managed-CachingOptimized`.

  MediaTailor sends `Cache-Control: max-age=1` on `/v1/i-media` media playlists for regular responses.

  Blocking responses are requests that include the LL-HLS delivery directive query parameters for a specific media sequence number or part. For live LL-HLS blocking playlist responses, MediaTailor instead sends a `max-age` of six times the target duration, up to 30 seconds. MediaTailor sends this longer value only when the response contains the requested segment or part.

  Configure the custom policy to include all query strings in the cache key. Include no headers and no cookies, and enable compression.

  Set the TTL values by content type:
  + Live: set the minimum TTL and default TTL to half the segment length (half the part length for LL-HLS). Set the maximum TTL to 30 seconds.
  + VOD: set a minimum of 300 seconds, a default of 300 seconds, and a maximum of 900 seconds.

  CloudFront raises MediaTailor's `max-age=1` to your minimum TTL for regular responses. For LL-HLS blocking responses, CloudFront honors MediaTailor's longer `max-age`. A maximum TTL below 30 seconds cuts blocking responses short.

  CloudFront TTLs are whole seconds. If half the part length is under 1 second, set the minimum TTL to 0 so CloudFront uses MediaTailor's `Cache-Control` value.
+ **Origin request policy:** `AllViewerExceptHostHeader`

  Use `AllViewerExceptHostHeader` so that CloudFront forwards viewer headers and query strings to MediaTailor but doesn't forward the viewer `Host` header.
+ **Response headers policy:** `Managed-CORS-with-preflight-and-SecurityHeadersPolicy`

  For details about what's included in the response headers policy, see [CORS-with-preflight-and-SecurityHeadersPolicy](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-response-headers-policies.html#managed-response-headers-policies-cors-preflight-security) in the CloudFront user guide. 

### Precedence 2: Personalized manifest behavior
<a name="cf-personalized-manifest-behavior"></a>

This behavior handles personalized manifest requests. CloudFront applies the following behaviors to all requests with a `/v1/*` path pattern, and doesn't cache personalized manifests because they contain viewer-specific ad content URLs. This is the core MediaTailor functionality, where each viewer receives a unique manifest with personalized ad insertion. This behavior covers `/v1/session` (POST), `/v1/master`, `/v1/manifest`, `/v1/dash`, `/v1/tracking`, `/v1/segment`, `/v1/dashsegment`, and `/v1/webvtt`.
+ **Path pattern:** `/v1/*` (standard V1 MediaTailor requests)

  Example URLs that match this pattern:
  + `https://your-distribution.cloudfront.net/v1/master/{{hashed-account-id}}/{{playback-config-name}}/{{asset}}.m3u8`
  + `https://your-distribution.cloudfront.net/v1/dash/{{hashed-account-id}}/{{playback-config-name}}/{{asset}}.mpd`
+ **Allowed methods:** GET, HEAD, OPTIONS, PUT, POST, PATCH, and DELETE

  POST is required for `/v1/session`.
+ **Origin:** The origin that you created with the playback endpoint host (for example, `a1b2c3d4e5f60718293a4b5c6d7e8f90.mediatailor.us-east-1.amazonaws.com`). 

  This is the **MediaTailorManifests** origin from [Three-origin architecture](#cf-three-origin-architecture). 
+ **Cache policy:** `Managed-CachingDisabled`

  For details about what's included in the cache policy, see [CachingDisabled](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html#managed-cache-policy-caching-disabled) in the CloudFront user guide. 
+ **Origin request policy:** `AllViewerExceptHostHeader`

  Use `AllViewerExceptHostHeader` so that CloudFront forwards the viewer headers and query strings MediaTailor needs for personalized manifests, without forwarding the viewer `Host` header.
**Note**  
With the `Host` header not forwarded, MediaTailor's absolute DASH URLs (the MPD `Location` element and the server-side reporting ad `BaseURL`) point to the MediaTailor endpoint. To keep MPD refreshes on your CDN, set the DASH configuration's `MpdLocation` to `DISABLED`.
+ **Response headers policy:** `Managed-CORS-with-preflight-and-SecurityHeadersPolicy`

  For details about what's included in the response headers policy, see [CORS-with-preflight-and-SecurityHeadersPolicy](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-response-headers-policies.html#managed-response-headers-policies-cors-preflight-security) in the CloudFront user guide. 

**Accept-Encoding header**  
MediaTailor compresses personalized manifests when the request includes `Accept-Encoding: gzip`. With the `CachingDisabled` cache policy, CloudFront forwards `Accept-Encoding` only if your origin request policy includes it. `AllViewerExceptHostHeader` does. `Managed-Elemental-MediaTailor-PersonalizedManifests` doesn't. If a player doesn't send `Accept-Encoding`, it gets uncompressed manifests.

### (Optional) Precedence 3: Server-side beacon path behavior
<a name="cf-segment-path-behavior"></a>

This behavior handles requests to MediaTailor that result in redirects for [Server-side tracking](ad-reporting-server-side.md). These requests are essential for tracking beacons, so every request must be processed by MediaTailor. CloudFront applies the following behaviors to all requests with a `/v1/segment/*` path pattern. The Precedence 2 `/v1/*` behavior already covers these requests with the same policies, so this separate behavior is optional.
+ **Path pattern:** `/v1/segment/*`

  For DASH server-side reporting, the path is `/v1/dashsegment/*`.

  Example URLs that match this pattern:
  + `https://your-distribution.cloudfront.net/v1/segment/a1bc06b59e9a570b3b6b886a763d15814a86f0bb/Demo/c240ea66-9b07-4770-8ef9-7d16d916b407/0/102`
  + `https://your-distribution.cloudfront.net/v1/dashsegment/{{hashed-account-id}}/{{playback-config-name}}/{{session-id}}/{{avail-period-id}}/{{ad-period-id}}/{{asset-name}}.mp4`
+ **Origin:** The origin that you created with the playback endpoint host (for example, `a1b2c3d4e5f60718293a4b5c6d7e8f90.mediatailor.us-east-1.amazonaws.com`). 

  This is the **MediaTailorManifests** origin from [Three-origin architecture](#cf-three-origin-architecture). 
+ **Cache policy:** `Managed-CachingDisabled`

  For details about what's included in the cache policy, see [CachingDisabled](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html#managed-cache-policy-caching-disabled) in the CloudFront user guide. 
+ **Origin request policy:** `AllViewerExceptHostHeader`

  For server-side beacon requests, use `AllViewerExceptHostHeader` to forward the viewer headers MediaTailor needs for tracking, without forwarding the viewer `Host` header. Because these requests aren't cached, there's no cache poisoning risk.
+ **Response headers policy:** `Managed-CORS-with-preflight-and-SecurityHeadersPolicy`

  For details about what's included in the response headers policy, see [CORS-with-preflight-and-SecurityHeadersPolicy](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-response-headers-policies.html#managed-response-headers-policies-cors-preflight-security) in the CloudFront user guide. 

When MediaTailor processes these requests, it returns a 301 redirect response with a path that points to the actual segment location. For example, a request to `/v1/segment/...` might redirect to `/tm/encoded-ad-segment.ts` on the segments host.

By default, DASH players request `/v1/dashsegment` redirects directly from MediaTailor, because MediaTailor writes them as absolute URLs on its own host.

### Default: Content origin path behavior
<a name="cf-default-behavior"></a>

If the request path doesn't match any of the other patterns, CloudFront applies the default behavior. This behavior sends requests directly to the content origin, with no processing from MediaTailor. This allows direct access to your content origin (such as MediaPackage V2) when needed. CloudFront applies the following behaviors to all requests that don't include any of the prior path patterns.
+ **Path pattern:** `(*)` 
+ **Origin:** The origin that you created with the domain for your content origin. 

  This is the **ContentOrigin** origin from [Three-origin architecture](#cf-three-origin-architecture). 
+ **Cache policy:** `Managed-CachingOptimized`

  For details about what's included in the CloudFront managed cache policy, see [CachingOptimized](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html#managed-cache-caching-optimized) in the CloudFront user guide. You can also use these same settings from the managed policy in your third-party CDN.
**Note**  
For low latency HLS implementations, consider using a custom caching policy with Low Latency HLS (LLH) directives instead of the standard `CachingOptimized` policy.
+ **Origin request policy:** `None`
**Note**  
When you attach the CORS response headers policy, CloudFront adds `Access-Control-Allow-Origin: *` at the edge if your origin doesn't return that header. For this reason, this behavior doesn't forward the `Origin` header to your origin or include it in the cache key. If your origin returns its own CORS headers, CloudFront passes them through unchanged. For example, when a request doesn't include the `Origin` header, MediaPackage V2 responds with `access-control-allow-origin: *`. If you use a different CDN, forward the `Origin` header and include it in the cache key if your origin varies its response on it.
+ **Response headers policy:** `Managed-CORS-with-preflight-and-SecurityHeadersPolicy`

  Although the default content origin behavior doesn't typically face the same CORS cache poisoning risks as the ad segment behavior, we still recommend the `Managed-CORS-with-preflight-and-SecurityHeadersPolicy` response headers policy. This helps provide consistent CORS handling across all content types and helps prevent potential playback issues in web-based players.

  For content segments, the `Managed-CachingOptimized` cache policy provides good performance while the `Managed-CORS-with-preflight-and-SecurityHeadersPolicy` response headers policy ensures proper CORS handling. This combination allows for efficient caching while maintaining compatibility with web-based players that require CORS headers.

  Applying consistent CORS handling across both ad segments and content segments creates a more reliable playback experience and simplifies troubleshooting. Without proper CORS configuration, players might experience inconsistent behavior when transitioning between content and ads.

  For details about what's included in the response headers policy, see [CORS-with-preflight-and-SecurityHeadersPolicy](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-response-headers-policies.html#managed-response-headers-policies-cors-preflight-security) in the CloudFront user guide. 

MediaTailor rewrites content segment URLs to your CDN only when your playback configuration has a content segment URL prefix. Otherwise, players request content segments from the URLs in your origin manifests.