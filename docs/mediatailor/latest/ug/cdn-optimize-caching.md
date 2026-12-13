

# Caching optimization for CDN and MediaTailor integrations

MediaTailor integrations send three kinds of requests, and each one goes to a different place. Requests to the MediaTailor playback endpoint (paths that start with `/v1/`) are per session and are mostly not cached. Requests to the ad segment host (`/tm/*`) are the same for every viewer, so you can cache them for a long time. Requests to your content origin are also the same for every viewer and can be cached for a long time.

For a worked configuration, see [Production-ready CloudFront configuration for MediaTailor](cf-comprehensive-configuration.md). Set up your cache behaviors in the order shown in [Set up CDN routing behaviors for MediaTailor](cdn-routing-behaviors.md).

## Server-side ad insertion (SSAI) caching
<a name="ssai-caching-optimization"></a>

For server-side ad insertion (SSAI) workflows, MediaTailor generates a personalized manifest for each viewer. The following table shows how to route and cache each SSAI request type. In this guide, *viewer headers* means the `User-Agent` and `X-Forwarded-For` headers that MediaTailor uses for ad targeting (CloudFront adds `X-Forwarded-For`).


**SSAI CDN caching settings**  

| Request | Path pattern | Route to | TTL | Cache key and forwarding | 
| --- | --- | --- | --- | --- | 
| Session initialization (POST) | /v1/session/\* | Playback endpoint | 0 seconds (caching disabled) | Allow POST; forward the request body, all query parameters, and viewer headers | 
| Multivariant playlist (starts the session) | /v1/master/\* | Playback endpoint | 0 seconds (caching disabled) | Forward all query parameters and viewer headers | 
| Media playlist | /v1/manifest/\* | Playback endpoint | 0 seconds (caching disabled) | Forward all query parameters | 
| DASH MPD | /v1/dash/\* | Playback endpoint | 0 seconds (caching disabled) | Forward all query parameters and viewer headers | 
| Client-side tracking data | /v1/tracking/\* | Playback endpoint | 0 seconds (caching disabled) | Forward all query parameters | 
| Ad segment redirect, HLS (server-side reporting only) | /v1/segment/\* | Playback endpoint | 0 seconds (caching disabled) | Forward all query parameters | 
| Ad segment redirect, DASH (server-side reporting only) | /v1/dashsegment/\* | Playback endpoint | 0 seconds (caching disabled) | Forward all query parameters | 
| Subtitle filler during ad breaks (HLS) | /v1/webvtt/\* | Playback endpoint | 1 hour | URL path only | 
| Ad segments | /tm/\* (or {{prefix-path}}/tm/\* with an ad segment URL prefix) | segments.mediatailor.{{region}}.amazonaws.com | 24 hours | URL path only. For CORS, see the following note. | 
| Content segments | Your origin's segment paths | Your content origin | 24 hours | Only the query parameters your origin uses | 

Rows 1–7 route to the playback endpoint with caching disabled. In CloudFront, one `/v1/*` behavior can serve all of them. In Akamai, Fastly, and other CDNs, create a behavior for each path, as described in [Set up third-party CDNs for MediaTailor ad delivery](cdn-provider-specific.md). `/v1/webvtt/*` is cacheable: add a separate `/v1/webvtt/*` behavior to cache it for 1 hour (in CloudFront, place it before `/v1/*`), or serve it uncached with rows 1–7.

**Note**  
For ad segments, handle CORS as follows. For CloudFront, attach the `Managed-CORS-with-preflight-and-SecurityHeadersPolicy` response headers policy. CloudFront then adds the `Access-Control-Allow-Origin` header to every response, so don't add the `Origin` header to the cache key or forward it. For other CDNs, if your CDN can always add `Access-Control-Allow-Origin` itself, do that. Otherwise, forward the `Origin` header and include it in the cache key, because the ad segment origin returns CORS headers only for requests that include an `Origin` header.

By default, players request DASH server-side reporting redirects directly from MediaTailor (see [Requests that go directly to MediaTailor](cdn-routing-behaviors.md#cdn-routing-direct-requests) on the routing page). If they pass through your CDN, don't cache them.

Why these requests aren't cached:
+ Manifests and tracking are per session. MediaTailor sends `max-age=1` (manifests) or `max-age=5` (tracking), so override it with a TTL of 0 rather than honoring the origin header.
+ Requests to `/v1/master/*` or `/v1/dash/*` without a session ID create a session. The DASH 302 that adds `aws.sessionId` has no `Cache-Control` header; if the CDN caches it, viewers share a session.
+ MediaTailor sends server-side ad tracking beacons when it receives `/v1/segment/*` and `/v1/dashsegment/*` requests. If the CDN caches the 301 (which has no `Cache-Control` header), MediaTailor never sees the request, and the beacons aren't sent.
+ Forward ad targeting query parameters and viewer headers to MediaTailor on session start (`/v1/session`, `/v1/master`, `/v1/dash`). Don't add them to a cache key; these requests aren't cached.
+ Implement request collapsing at the CDN level for segments to handle concurrent requests efficiently.

### Recommended TTL configuration settings
<a name="ssai-ttl-configuration"></a>

For optimal SSAI performance, configure your CDN cache policies with these TTL settings:


**SSAI TTL configuration settings**  

| Content type | TTL setting | Recommended value | 
| --- | --- | --- | 
| Manifests, tracking, and redirects (the non-cacheable /v1 paths in the SSAI table, which excludes /v1/webvtt/\*) | Min / Default / Max | 0 / 0 / 0 (CloudFront: Managed-CachingDisabled) | 
| Ad segments | Min / Default / Max | 1 second / 24 hours / 24 hours | 
| Content segments | Min / Default / Max | 1 second / 24 hours / 24 hours | 

These settings work as follows:

Min TTL  
The lowest TTL the CDN uses, even if the origin sends a shorter `max-age`.

Default TTL  
Applies when the origin sends no `Cache-Control` header.

Max TTL  
Caps how long an object stays cached.

## Server-guided ad insertion (SGAI) caching
<a name="sgai-caching-optimization"></a>

You can use server-guided ad insertion (SGAI) with HLS only. SGAI media playlists are shared across viewers and can be cached, which improves CDN performance. This section covers the CDN configuration for SGAI.

This applies unless you use guided prefetch in MANIFEST mode (`aws.guidedPrefetchMode=MANIFEST`). In that mode, i-media playlists are per session and must not be cached. For more information, see [Guided prefetch and CDN caching](#sgai-guided-prefetch-caching).

### CDN caching configuration for SGAI
<a name="sgai-caching-configuration"></a>

The following table shows how to route and cache each SGAI request type.


**SGAI CDN caching settings**  

| Request | Path pattern | Route to | TTL | Cache key and forwarding | 
| --- | --- | --- | --- | --- | 
| Multivariant playlist (starts the session) | /v1/master/\* | Playback endpoint | 0 seconds (caching disabled) | Forward all query parameters and viewer headers (MediaTailor captures ad targeting parameters here) | 
| SGAI media playlist | /v1/i-media/\* | Playback endpoint | Live: half the segment length. Live LL-HLS: half the part length; LL-HLS blocking playlist responses use MediaTailor's Cache-Control value (up to 30 seconds). VOD: 5–15 minutes. | URL path \+ all query parameters, including LL-HLS delivery directives | 
| Ad playlists and ad segments | /tm/\* (or {{prefix-path}}/tm/\*) | segments.mediatailor.{{region}}.amazonaws.com | 24 hours | URL path only. For CORS, see the following note. | 

**Note**  
Ad segment CORS handling is the same as for SSAI. For details, see the CORS note in [Server-side ad insertion (SSAI) caching](#ssai-caching-optimization).

By default, players send these SGAI requests directly to MediaTailor, not through your CDN, so you don't need cache behaviors for them:
+ Asset lists (`/v1/interstitials/*`), on `interstitials.mediatailor.{{region}}.amazonaws.com`. These are per session, with `max-age=0` and `no-store`.
+ Server-side beacons (`/v1/segment/*`) on the playback endpoint.

MediaTailor sends `Cache-Control: max-age=1` on `/v1/i-media` media playlists for regular responses. For live LL-HLS blocking playlist responses (requests that include the LL-HLS delivery directive query parameters for a specific media sequence number or part), MediaTailor instead sends a `max-age` of six times the target duration, up to 30 seconds, and only when the response contains the requested segment or part. For VOD, set a minimum TTL of at least 300 seconds, so the CDN doesn't use the origin value. Use the low end of the VOD range: if personalization fails, MediaTailor returns the origin playlist without ads, and a long TTL keeps serving it.

### Cache behavior configuration
<a name="sgai-cache-behavior-setup"></a>

Set up these cache behaviors for SGAI content:
+ `/v1/i-media/*` behavior – Use the TTL in the preceding table, and include all query parameters in the cache key. This applies unless you use guided prefetch in MANIFEST mode (`aws.guidedPrefetchMode=MANIFEST`). In that mode, i-media playlists are per session and must not be cached. For more information, see [Guided prefetch and CDN caching](#sgai-guided-prefetch-caching).
+ Playback endpoint behaviors for the other `/v1` paths, such as `/v1/master/*` – Disable caching. In CloudFront, one `/v1/*` behavior covers them. In other CDNs, create a behavior for each path.
+ Viewer headers and targeting parameters are forwarded on `/v1/master` (session start), not on the media playlist or asset list.

For CloudFront, create a custom cache policy for the `/v1/i-media/*` behavior rather than using a managed policy. Configure it to include all query strings in the cache key, include no headers and no cookies, and enable compression. Use the `AllViewerExceptHostHeader` origin request policy for this behavior. Set the TTL values by content type.
+ Live: set the minimum TTL and default TTL to half the segment length (half the part length for LL-HLS), and set the maximum TTL to 30 seconds.
+ VOD: minimum 300 seconds, default 300 seconds, maximum 900 seconds.

CloudFront raises MediaTailor's `max-age=1` to your minimum TTL for regular responses, and honors MediaTailor's longer `max-age` for LL-HLS blocking responses. A maximum TTL below 30 seconds cuts blocking responses short. CloudFront TTLs are whole seconds; if half the part length is under 1 second, set the minimum TTL to 0 so CloudFront uses MediaTailor's `Cache-Control` value.

### Guided prefetch and CDN caching
<a name="sgai-guided-prefetch-caching"></a>

Prefetch schedules, described in [Prefetching ads](prefetching-ads.md), don't change your CDN configuration.

If you use guided prefetch for live SGAI (with `aws.guidedPrefetchMode=MANIFEST`), MediaTailor adds the session ID to each `/v1/i-media` URL and uses the player's i-media refreshes to trigger prefetching. Configure the `/v1/i-media/*` behavior so that it doesn't cache and forwards all query strings, so that every refresh reaches MediaTailor. In CloudFront, use the managed `CachingDisabled` cache policy with the `AllViewerExceptHostHeader` origin request policy, the same settings as the `/v1/*` behavior in [Production-ready CloudFront configuration for MediaTailor](cf-comprehensive-configuration.md).

This means that i-media playlists are no longer shared across viewers or offloaded by the CDN for those sessions.

Without MANIFEST mode, MediaTailor doesn't add a session ID to i-media URLs, so you can cache `/v1/i-media/*` as described earlier in this section.

To learn how to turn on guided prefetch, see [Guided prefetch with manifest heartbeating](sgai-guided-prefetch.md).

## Channel assembly caching
<a name="channel-assembly-caching-optimization"></a>

For channel assembly workflows, you can cache manifests for short periods and cache segments for a long time. The following table shows how to route and cache each request type.


**Channel assembly CDN caching settings**  

| Request | Path pattern | Route to | TTL | Cache key and forwarding | 
| --- | --- | --- | --- | --- | 
| HLS multivariant playlist | /v1/channel/\* | Channel assembly endpoint | 60 seconds | URL path \+ all query parameters | 
| HLS media playlist | /v1/channel/\* | Channel assembly endpoint | Half the segment length | URL path \+ all query parameters | 
| DASH MPD | /v1/channel/\* | Channel assembly endpoint | Half the segment length | URL path \+ all query parameters | 
| Content and slate segments | Your source location's segment paths | Your source location | 24 hours | URL path only (plus X-MediaTailor-SegmentDeliveryConfigurationName if you use segment delivery configurations) | 
+ Keep the time-shift and audience query parameters in the cache key: `aws.mediatailor.channel.timeDelay`, `aws.mediatailor.channel.startTime`, `aws.mediatailor.channel.startProgram`, and `aws.mediatailor.channel.audienceId`.
+ For DASH, `aws.mediatailor.channel.startTime` and `aws.mediatailor.channel.startProgram` return a 302 to a URL that uses `aws.mediatailor.channel.timeDelay`.
+ Channel assembly doesn't insert ads; ad breaks use slate from the source location. For personalized ads, add a playback configuration and follow the SSAI or SGAI section.

## Using channel assembly with SSAI or SGAI
<a name="combined-workflow-caching"></a>

When you use channel assembly together with SSAI or SGAI, the following table compares the TTL for each request type.


| Request | Channel assembly | SSAI | SGAI | 
| --- | --- | --- | --- | 
| Multivariant playlist | 60 seconds | 0 seconds (caching disabled) | 0 seconds (caching disabled) | 
| Media playlist | Half the segment length | 0 seconds (caching disabled) | Live: half the segment (or LL-HLS part) length; VOD: 5–15 minutes | 
| DASH MPD | Half the segment length | 0 seconds (caching disabled) | Not applicable (SGAI is HLS only) | 
| Content segments | 24 hours | 24 hours | 24 hours | 
| Ad segments (/tm/\*) | Not applicable (no ad insertion) | 24 hours | 24 hours | 

Channel assembly manifests are on the channel assembly host and need their own behavior. If one CloudFront distribution serves both, put `/v1/channel/*` before `/v1/*`.