

# Skip reasons at a glance

The following table summarizes the available skip reasons for the `avail.skippedAds[].skippedReason` field. For more detail on the main groups, see [Transcoding](ad-skipping-transcoding.md), [Variant matching](ad-skipping-variant-matching.md), and [Ad break fit](ad-skipping-ad-break-fit.md).


| Skip reason | What it means | Expected or fault | What to do | 
| --- | --- | --- | --- | 
| NEW\_CREATIVE | MediaTailor hasn't prepared this ad for your content's variants yet. It starts transcoding the ad now. | Expected. Investigate if the rate stays high and doesn't fall. | Usually none. The ad plays on a later request once it's ready. See [Transcoding](ad-skipping-transcoding.md). | 
| TRANSCODE\_IN\_PROGRESS | The ad is still being transcoded and isn't ready yet. | Expected | None. The ad plays once the transcode completes. See [Transcoding](ad-skipping-transcoding.md). | 
| TRANSCODE\_ERROR | The transcode failed for this ad. | Fault | Check the ad's source media file. See [Transcoding](ad-skipping-transcoding.md). | 
| PROFILE\_NOT\_FOUND | MediaTailor couldn't find the transcode profile for this playback configuration, so it couldn't prepare the ad. | Fault | Verify the transcode profile associated with your configuration. Contact AWS Support if the profile should exist. | 
| IMPORT\_IN\_PROGRESS | A preconditioned ad is still being imported. | Expected | None. It resolves on a later request. | 
| IMPORT\_ERROR | MediaTailor couldn't import a preconditioned ad. | Fault | Check the preconditioned ad's manifests against the requirements. See [Transcoding](ad-skipping-transcoding.md). | 
| NO\_VARIANT\_MATCH | Your content has a rendition that doesn't match any variant of the prepared ad. | Expected for a short time after your content renditions change. It can also occur when your origin uses QVBR or VBR encoding. A fault when sustained. | Check the targetVariant field on the skipped ad to see which content rendition had no matching ad variant. If you use a custom transcode profile, update it to cover every current content rendition. With dynamic transcoding, new or changed renditions get new transcodes, so expect NEW\_CREATIVE first. Contact AWS Support if it persists. See [Variant matching](ad-skipping-variant-matching.md). | 
| YIELD\_OPTIMIZATION\_DUPLICATE\_CREATIVE | MediaTailor removed this ad because the same creative was already in the ad break. | Expected | None. This prevents the same creative from playing twice in one ad break. | 
| AVAIL\_DURATION\_EXCEEDED | The ADS returned more ads than fit in the origin ad break duration. This ad didn't fit in the remaining time. | Expected | Often none. See [Ad break fit](ad-skipping-ad-break-fit.md). | 
| LEFTOVER\_AVAIL\_EXCEEDED\_THRESHOLD | The unfilled time in the ad break is more than your personalization threshold. MediaTailor doesn't personalize the ad break, and the underlying content plays. | Expected. Your setting is working as configured. | Adjust the personalization threshold if needed. See [Ad break fit](ad-skipping-ad-break-fit.md). | 
| EARLY\_CUE\_IN | The ad break ended earlier than signaled (an early CUE-IN) before this ad started. | Expected in live streams | None. This reflects the signal from your origin. See [Ad break fit](ad-skipping-ad-break-fit.md). | 
| STANDALONE\_AD\_NOT\_NEEDED | With ad buffet, a standalone ad was eligible but not needed because all sequenced ads were inserted. | Expected | None. MediaTailor doesn't fire an error beacon for these ads. See [Ad break fit](ad-skipping-ad-break-fit.md). | 
| INTERNAL\_ERROR | An internal MediaTailor error occurred while handling the ad. | Fault | Gather the details in [Before opening a support case](ad-skipping-support-case.md) and contact AWS Support. | 

**Note**  
Ads that your MediaTailor Monetization Functions filter out aren't reported as skipped ads. To troubleshoot Functions, use the Functions log events described in [Troubleshooting and monitoring Functions](monetization-functions-troubleshooting.md).

## Related resources
<a name="ad-skipping-reasons-table-related"></a>

For more information, see the following:
+ [Ad transcoding in AWS Elemental MediaTailor](ad-transcoding.md)
+ [Dynamic transcoding](dynamic-transcoding.md)
+ [Using preconditioned ads with AWS Elemental MediaTailor](precondition-ads.md)
+ [How personalization threshold works](slate-management.md#personalization-threshold-scenarios)
+ [MediaTailor ad server integration requirements](vast.md)