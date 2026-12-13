

# Variant matching

After MediaTailor transcodes an ad, it matches the ad's variants to your content's renditions. If your content has a rendition that doesn't match any variant of the prepared ad, MediaTailor skips the ad with `NO_VARIANT_MATCH`. How MediaTailor creates the ad's variants depends on your transcoding approach. For an overview, see [Ad transcoding in AWS Elemental MediaTailor](ad-transcoding.md).

## Dynamic transcoding (default)
<a name="ad-skipping-dynamic-transcoding"></a>

MediaTailor inspects your origin manifest and derives the transcode settings at runtime. You don't configure anything.
+ It matches the codec profile of your origin. Codec level matching isn't guaranteed.
+ It transcodes ads into 2-second segments by default. AWS Support can enable automatic segment length calculation.
+ For HLS, it detects whether your origin uses CMAF (fMP4) or TS segments and matches it. HEVC streams must use fMP4 segments.
+ Precise bitrate matching isn't guaranteed by default. AWS Support can enable bitrate rounding of up to 5% to better match your origin bitrates.
+ When your renditions change, MediaTailor creates new transcodes for the new variant set. Expect `NEW_CREATIVE` first.

For details, see [Dynamic transcoding](dynamic-transcoding.md).

## Custom transcode profiles
<a name="ad-skipping-custom-profiles"></a>

A custom transcode profile defines the exact outputs that MediaTailor creates for every ad. It replaces dynamic transcoding.
+ A profile is designed for a specific origin configuration. If your content has renditions that the profile's outputs don't cover, ads are skipped with `NO_VARIANT_MATCH`. This applies to live and VOD.
+ VOD libraries with content from different sources or encoding profiles need a profile that covers every combination. A superset profile is limited to 36 video variants.
+ Keep the profile in sync whenever you change encoder settings or add new content sources. Updating an existing profile applies only to newly transcoded ads. Creating a new profile and associating it with your configuration retranscodes all ads. As a best practice, create a new profile.

For details, see [Custom transcode profiles](custom-transcode-profiles.md).

## Preconditioned ads
<a name="ad-skipping-variant-preconditioned"></a>

With preconditioned ads, MediaTailor doesn't transcode the ad. The ad must already have variants that conform to the bitrate variants of your content. You are responsible for that match. See [Using preconditioned ads with AWS Elemental MediaTailor](precondition-ads.md).

## Find which rendition didn't match
<a name="ad-skipping-find-rendition"></a>

When an ad is skipped with `NO_VARIANT_MATCH`, the skipped ad entry in the `FILLED_AVAIL` event includes a `targetVariant` object. It describes the content rendition that couldn't be matched. It includes `mediaProtocol`, `mediaType`, `bitrate`, `mediaResolution`, and `codecs`. Compare it with your origin manifest to find the rendition that changed or isn't covered. See [AWS Elemental MediaTailor ADS logs description and event types](ads-log-format.md).

## Related resources
<a name="ad-skipping-variant-matching-related"></a>

For more information, see the following:
+ [Ad transcoding in AWS Elemental MediaTailor](ad-transcoding.md)
+ [Dynamic transcoding](dynamic-transcoding.md)
+ [Custom transcode profiles](custom-transcode-profiles.md)
+ [Using preconditioned ads with AWS Elemental MediaTailor](precondition-ads.md)
+ [AWS Elemental MediaTailor ADS logs description and event types](ads-log-format.md)