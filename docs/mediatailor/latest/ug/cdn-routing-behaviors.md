

# Set up CDN routing behaviors for MediaTailor

This section explains how to set up your content delivery network (CDN) to route different types of requests appropriately for AWS Elemental MediaTailor integration. Proper routing configuration ensures that manifest requests, content segments, and ad segments are handled correctly.

Configuring CDN routing behaviors is a critical step in creating an efficient content delivery pipeline. By setting up specific routing rules for different content types, you can optimize caching, improve delivery performance, and ensure personalized ad insertion works correctly.

For advanced routing scenarios using dynamic variables and configuration aliases, see [MediaTailor dynamic ad variables for ADS requests](variables.md). For information about preserving query parameters across CDN routing, see [MediaTailor manifest query parameters](manifest-query-parameters.md).

**Important**  
Include Cross-Origin Resource Sharing (CORS) headers in both the cached object and the CDN response to viewers. If you don't, playback can fail.

## CDN routing behavior configuration
<a name="cdn-routing-configuration"></a>

Set up your CDN to route different types of requests appropriately.

### Content segment routing
<a name="content-segment-routing"></a>

Content segment routing directs requests for your actual content segments to your origin server. Like ad segment routing, content segment routing also requires proper CORS configuration to ensure smooth playback in web-based players.

For detailed configuration guidance, see the CloudFront example at [Default: Content origin path behavior](cf-comprehensive-configuration.md#cf-default-behavior). This example provides specific settings that you should follow for CloudFront or adapt for other CDNs.

Key configuration requirements for content segment routing include:
+ Use the default behavior to route requests to your content origin (such as an Amazon S3 bucket or MediaPackage endpoint).
+ Your content origin receives content segment requests only if your playback configuration has a content segment URL prefix that points at this CDN.
+ For optimal cache-hit ratio, include only the query parameters that your origin uses in the cache key and in the origin request.
+ Apply an appropriate cache policy with greater than 24-hour TTL values.
+ Include CORS response headers to your viewers.

### Ad segment routing
<a name="ad-segment-routing"></a>

Ad segment routing is critical for delivering personalized advertisements to viewers. When configuring ad segment routing, you must implement proper CORS handling to prevent issues that can cause playback failures in web-based players.

For detailed configuration guidance, see the CloudFront example at [Precedence 0: Ad segments path behavior](cf-comprehensive-configuration.md#cf-transcode-manage-behavior). This example provides specific settings that you should follow for CloudFront or adapt for other CDNs.

Key configuration requirements for ad segment routing include:
+ Use the path pattern `/tm/*` for MediaTailor ad segments and ad playlists
+ Route requests to `segments.mediatailor.{{region}}.amazonaws.com`
+ For optimal cache-hit ratio, do not include any viewer request headers, cookies, or query string parameters in the cache key or in the origin request, except the `Origin` header when your CDN can't add CORS headers itself (see the CORS item that follows).
+ Apply an appropriate cache policy with greater than 24-hour TTL values
+ Include CORS response headers to your viewers
+ For CORS, if your CDN can always add the `Access-Control-Allow-Origin` header itself, do that. Otherwise, forward the `Origin` header and include it in the cache key, because the ad segment origin returns CORS headers only for requests that include an `Origin` header

### Behavior order for MediaTailor requests
<a name="manifest-routing"></a>

For CloudFront, create the following cache behaviors in this order. CloudFront evaluates behaviors in order and uses the first match, so put the most specific path patterns first. For CloudFront configuration, see [Production-ready CloudFront configuration for MediaTailor](cf-comprehensive-configuration.md). For Akamai and Fastly, see [Set up third-party CDNs for MediaTailor ad delivery](cdn-provider-specific.md), where each `/v1` path has its own behavior, so the order doesn't matter.

1. `/tm/*` (or `{{prefix-path}}/tm/*` if you set an ad segment URL prefix) routes to `segments.mediatailor.{{region}}.amazonaws.com`. This serves ad segments and ad playlists. Cache it for 24 hours, use the path only, and include CORS response headers.

1. `/v1/i-media/*` routes to the playback endpoint and is for server-guided ad insertion (SGAI) only. This content is cacheable. For more information, see [Caching optimization for CDN and MediaTailor integrations](cdn-optimize-caching.md). This applies unless you use guided prefetch in MANIFEST mode (`aws.guidedPrefetchMode=MANIFEST`). In that mode, i-media playlists are per session and must not be cached. For more information, see [Guided prefetch and CDN caching](cdn-optimize-caching.md#sgai-guided-prefetch-caching).

1. `/v1/channel/*` routes to the channel assembly endpoint.

1. `/v1/*` routes to the playback endpoint (the host from your playback configuration's manifest endpoint prefix). Disable caching. Allow the methods GET, HEAD, OPTIONS, PUT, POST, PATCH, and DELETE (POST is required for `/v1/session`). Use the `AllViewerExceptHostHeader` origin request policy: forward all query parameters and the viewer headers MediaTailor uses for ads (`User-Agent`; CloudFront adds `X-Forwarded-For`), but don't forward the viewer `Host` header.

1. `/*` (default) routes to your content origin.

**Note**  
Include the `/v1/channel/*` behavior only if this distribution also serves channel assembly. Your content origin receives content segment requests only when your playback configuration has a content segment URL prefix that points at this CDN.

**Important**  
Don't place file-extension behaviors (`*.m3u8`, `*.mpd`, `*.mp4`, `*.m4s`, `*.ts`, `*.vtt`) before `/v1/*` in the order of evaluation. They would catch MediaTailor manifests, `/v1/dashsegment` redirects (which end in `.mp4`), and `/v1/webvtt`. If you need extension patterns for content, scope them to your content path or put them after `/v1/*`.

------
#### [ HLS multivariant playlist ]

HLS multivariant playlist requests follow this format:

```
https://<{{playback-endpoint}}>/v1/master/<{{hashed-account-id}}>/<{{origin-id}}>/<{{asset-name}}>.m3u8
```

Example:

```
https://a1b2c3d4e5f60718293a4b5c6d7e8f90.mediatailor.us-east-1.amazonaws.com/v1/master/a1bc06b59e9a570b3b6b886a763d15814a86f0bb/Demo/assetId.m3u8
```

------
#### [ HLS media playlist ]

HLS media playlist requests follow this format:

```
https://<{{playback-endpoint}}>/v1/manifest/<{{hashed-account-id}}>/<{{origin-id}}>/<{{session-id}}>/<{{n}}>.m3u8
```

The multivariant playlist references the media playlist with a relative URL.

Example:

```
https://a1b2c3d4e5f60718293a4b5c6d7e8f90.mediatailor.us-east-1.amazonaws.com/v1/manifest/a1bc06b59e9a570b3b6b886a763d15814a86f0bb/Demo/c240ea66-9b07-4770-8ef9-7d16d916b407/0.m3u8
```

------
#### [ DASH MPD ]

DASH Media Presentation Description (MPD) requests follow this format:

```
https://<{{playback-endpoint}}>/v1/dash/<{{hashed-account-id}}>/<{{origin-id}}>/<{{asset-name}}>.mpd
```

Example:

```
https://a1b2c3d4e5f60718293a4b5c6d7e8f90.mediatailor.us-east-1.amazonaws.com/v1/dash/a1bc06b59e9a570b3b6b886a763d15814a86f0bb/Demo/0.mpd
```

------
#### [ SGAI media playlist ]

SGAI media playlist requests follow this format. SGAI is supported for HLS only, and the multivariant playlist references the media playlist.

```
https://<{{playback-endpoint}}>/v1/i-media/<{{hashed-account-id}}>/<{{origin-id}}>/<{{session-data}}>/<{{n}}>.m3u8
```

Example:

```
https://a1b2c3d4e5f60718293a4b5c6d7e8f90.mediatailor.us-east-1.amazonaws.com/v1/i-media/a1bc06b59e9a570b3b6b886a763d15814a86f0bb/Demo/<{{session-data}}>/0.m3u8
```

------

## Requests that go directly to MediaTailor
<a name="cdn-routing-direct-requests"></a>

Some requests use absolute URLs that point at MediaTailor by default, so they normally don't pass through your CDN. You don't need cache behaviors for them.
+ SGAI asset lists, on `interstitials.mediatailor.{{region}}.amazonaws.com`.
+ SGAI server-side beacons, on the playback endpoint host.
+ For DASH, the server-side reporting `BaseURL` (`/v1/dashsegment`) and the MPD `Location` element, which MediaTailor builds from the `Host` header of the received request. You can turn off the `Location` element with the DASH configuration setting `MpdLocation = DISABLED`.

## CDN routing best practices
<a name="cdn-routing-best-practices"></a>

When configuring CDN routing behaviors, follow these best practices to ensure optimal performance and reliability:

**Use specific path patterns**  
Create specific path patterns that accurately match your content structure to ensure proper routing.

**Prioritize behavior order**  
In CloudFront, behaviors are evaluated in order. Create them in the order shown in [Behavior order for MediaTailor requests](#manifest-routing): `/tm/*`, then `/v1/i-media/*`, then `/v1/channel/*`, then `/v1/*`, then the default content origin behavior.

**Test behavior patterns**  
Verify that your path patterns correctly match the expected requests before deploying to production.

**Document your configuration**  
Maintain documentation of your CDN routing behaviors to facilitate troubleshooting and future updates.

## Next steps
<a name="cdn-routing-next-steps"></a>

After configuring your CDN routing behaviors, the next step is to configure CDN mapping in MediaTailor. See [Set up CDN mapping in MediaTailor](cdn-mapping-mediatailor.md) for instructions.