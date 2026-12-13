

# Ad break fit

MediaTailor doesn't shorten ads to make them fit. An ad that doesn't fit the remaining ad break time is skipped with `AVAIL_DURATION_EXCEEDED`. In live streams, an ad that is already playing can be cut short when the ad break ends early (an early CUE-IN). Ads that hadn't started are logged as `EARLY_CUE_IN`. For details, see [Understanding AWS Elemental MediaTailor ad insertion behavior](ad-behavior.md).

## AVAIL\_DURATION\_EXCEEDED
<a name="ad-skipping-avail-duration-exceeded"></a>

The ADS returned more ads than fit in the time allotted by the origin ad break (avail) duration. MediaTailor inserts the ads that fit and skips the rest.

Often you don't need to take any action. Ad servers sometimes return extra ads to fill the time when there is room. If you want the ADS response to fit the ad break, pass `[session.avail_duration_secs]` in your ADS URL so the ADS can size its response. See [MediaTailor session variables for ADS requests](variables-session.md). If your workflow allows it and your ADS has enough ads, you can also lengthen the origin ad break duration.

## LEFTOVER\_AVAIL\_EXCEEDED\_THRESHOLD
<a name="ad-skipping-leftover-avail"></a>

The unfilled time in the ad break was more than your personalization threshold. When this happens, MediaTailor abandons personalization of the ad break. The underlying content plays. No ads or slate are inserted. Adjust the personalization threshold to match how much unfilled time you'll accept. The setting is **Personalization threshold** in the console and `PersonalizationThresholdSeconds` in the API. See [How personalization threshold works](slate-management.md#personalization-threshold-scenarios).

## EARLY\_CUE\_IN
<a name="ad-skipping-early-cue-in"></a>

The ad break ended before this ad started, because the origin signaled an early CUE-IN. This is expected in live streams. It reflects the signal from your origin.

## STANDALONE\_AD\_NOT\_NEEDED
<a name="ad-skipping-standalone-not-needed"></a>

This reason appears when you use ad buffet. A standalone ad was eligible but not needed, because all sequenced ads were inserted. This isn't an error, and MediaTailor doesn't fire an error beacon for it. See [Ad buffet](ad-buffet.md).

## Ad breaks with mixed results
<a name="ad-skipping-mixed-results"></a>

MediaTailor evaluates each ad on its own. One ad break can include inserted ads and skipped ads with different reasons. For example, if an ad break gets three ads and one is a new creative, the other two play. If you configure a slate, the slate fills the remaining time when the unfilled time is under your personalization threshold. If no slate is configured, the underlying content plays for the remaining time.

## Related resources
<a name="ad-skipping-ad-break-fit-related"></a>

For more information, see the following:
+ [MediaTailor slate ad insertion](slate-management.md)
+ [How personalization threshold works](slate-management.md#personalization-threshold-scenarios)
+ [MediaTailor session variables for ADS requests](variables-session.md)
+ [Understanding AWS Elemental MediaTailor ad insertion behavior](ad-behavior.md)