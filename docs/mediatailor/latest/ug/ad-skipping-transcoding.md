

# Transcoding

Before MediaTailor can insert an ad, it transcodes the creative to match your content's renditions. The reasons `NEW_CREATIVE`, `TRANSCODE_IN_PROGRESS`, `TRANSCODE_ERROR`, `PROFILE_NOT_FOUND`, `IMPORT_IN_PROGRESS`, and `IMPORT_ERROR` relate to this process.

## Which media file MediaTailor uses
<a name="ad-skipping-transcode-source"></a>

**Transcoded ads**  
For each creative, MediaTailor uses the highest bitrate progressive media file in the VAST response as the transcode source. Make that file a high-quality MP4.

**Unsupported sources**  
The transcode fails if the source isn't valid. ProRes isn't a supported source format. Unusual rendition sizes also fail, for example 855x481. Both of those dimensions are odd numbers. Use even pixel dimensions for width and height.

**Preconditioned ads**  
To insert an ad without transcoding, the media file must be reachable on the public internet. It must use `delivery="streaming"` in the VAST response. It must be an `.m3u8` (HLS) or `.mpd` (DASH) file. Set **Streaming media file conditioning** to **None** on the playback configuration. Child manifests must use relative URLs and be in the same directory as the parent manifest. If an import fails with `IMPORT_ERROR`, check these requirements. For details, see [Using preconditioned ads with AWS Elemental MediaTailor](precondition-ads.md).

## How MediaTailor reuses transcoded ads
<a name="ad-skipping-transcode-reuse"></a>

Transcoded ads are registered to your AWS account and Region. MediaTailor reuses a transcoded ad for any playback configuration or stream in that account and Region when the transcode key matches. The transcode key is made of these parts:
+ The creative ID. If the creative has no ID, MediaTailor uses the media file URL.
+ Your AWS account.
+ Your content's variant set. This includes resolution, bitrate, codec, frame rate, audio settings, and segment settings.

If any part of the key changes, MediaTailor transcodes the ad again. The first request for the new transcode is skipped with `NEW_CREATIVE`.

Bitrates are grouped in 8,000 bps steps, rounded down. Small bitrate variations within the same step reuse the existing transcode. A change that crosses a step boundary, or a larger change, triggers a new transcode.

## Why you might see NEW\_CREATIVE often
<a name="ad-skipping-new-creative-often"></a>

`NEW_CREATIVE` recurs when something changes the transcode key. The most common causes are:

**Bitrate changes**  
If a content bitrate moves to a different 8,000 bps step, the ad is treated as new. This typically happens when your origin uses QVBR or VBR encoding. It also happens when your multivariant playlist changes, or when new sessions get different renditions than existing sessions.

**Other rendition changes**  
Adding or changing a resolution, codec, frame rate, or segment length creates a new variant set.

**Creative IDs that change**  
MediaTailor indexes creatives by the `<Creative id>` attribute. If there is no ID, it uses the media file URL. If the ID changes on every response, every request looks like a new creative. The same thing happens when there is no ID and a cache-busting query string makes the media file URL unique on every request. Examples of cache-busting query strings:
+ A random or timestamp value: `https://ads.example.com/creatives/ad123_1080p.mp4?cb=1730163845123`
+ An ad server correlator or impression ID: `https://cdn.example.com/media/ad123.mp4?correlator=8f3e2a9c71d44b0e&imp=5d1c`
+ A per-request signed content delivery network (CDN) token: `https://cdn.example.com/media/ad123.mp4?Expires=1730167445&Signature=Xy7&Key-Pair-Id=K2ABC`

**Normal behavior or a problem**  
If `NEW_CREATIVE` counts are above zero but falling, MediaTailor is transcoding creatives for the first time. You don't need to take any action. If counts stay high and don't fall, look for creative IDs or media file URLs that change on every response, or renditions that change between sessions.

## Related resources
<a name="ad-skipping-transcoding-related"></a>

For more information, see the following:
+ [Ad transcoding in AWS Elemental MediaTailor](ad-transcoding.md)
+ [Using preconditioned ads with AWS Elemental MediaTailor](precondition-ads.md)
+ [MediaTailor ad server integration requirements](vast.md)