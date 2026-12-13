

# Preventing ad skipping

Use the following best practices to reduce ad skipping before it occurs:
+ **Use ad prefetching or preconditioned ads.** Prefetching (for live streams) prepares ads before the ad break. Preconditioned ads skip transcoding. Both reduce `NEW_CREATIVE` and `TRANSCODE_IN_PROGRESS` skips on first play. See [Prefetching ads](prefetching-ads.md) and [Using preconditioned ads with AWS Elemental MediaTailor](precondition-ads.md).
+ **Use a unique creative ID for each creative.** Return the same ID every time your ADS serves that creative. Don't reuse an ID for a different creative. If you reuse an ID, MediaTailor plays the older stored ad.
+ **Contact AWS Support if your ad server can't return stable creative IDs.** Support can enable creative ID indexing for your configurations. This includes creative IDs from VAST extensions provided by SpringServe, Publica, and FreeWheel. Include your Region, AWS account ID, and playback configuration names. See [MediaTailor ad server integration requirements](vast.md).
+ **Keep a custom transcode profile in sync with your content.** After an encoder change or a new content source, make sure the profile covers every current content rendition.
+ **Fit the ADS response to the ad break.** If you want ads to fit, pass `[session.avail_duration_secs]` so the ADS can size its response. Extra ads that don't fit are often harmless.
+ **Format cue-out durations correctly.** Use an integer or decimal number of seconds in `EXT-X-CUE-OUT`, for example `30` or `30.000`. Don't use ISO 8601 format such as `PT30S`.
+ **Configure a slate and set the personalization threshold.** A slate fills leftover ad break time when ads are skipped, so viewers don't see an abrupt return to content. The slate fills leftover time only when the unfilled time is under your personalization threshold. Above the threshold, the underlying content plays. See [MediaTailor slate ad insertion](slate-management.md).
+ **Monitor proactively.** Set CloudWatch alarms on the `SkippedReason.*` metrics for reasons that indicate a fault. Watch for rising rates rather than absolute counts.

## Related resources
<a name="ad-skipping-preventing-related"></a>

For more information, see the following:
+ [Using preconditioned ads with AWS Elemental MediaTailor](precondition-ads.md)
+ [Prefetching ads](prefetching-ads.md)
+ [MediaTailor slate ad insertion](slate-management.md)
+ [Ad transcoding in AWS Elemental MediaTailor](ad-transcoding.md)
+ [Custom transcode profiles](custom-transcode-profiles.md)
+ [MediaTailor ad server integration requirements](vast.md)
+ [Monitoring AWS Elemental MediaTailor with Amazon CloudWatch metrics](monitoring-cloudwatch-metrics.md)