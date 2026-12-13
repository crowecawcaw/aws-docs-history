

# Why MediaTailor skips ads during playback

During an ad break, AWS Elemental MediaTailor fills one or more ad avails with ads from your ad decision server (ADS). MediaTailor might not insert every ad that the ADS returns. For each ad it skips, MediaTailor records a skipped ad reason. The reason tells you why the ad was not inserted. It also tells you whether the behavior is expected or something you need to fix.

Some skipped ad reasons are normal and resolve on their own. For example, the first time MediaTailor sees a new ad creative, it skips the ad while it transcodes the creative to match your content. It inserts the ad on a later request. Other reasons point to a content, configuration, or ADS problem. Those prevent insertion until you fix them.

**Note**  
MediaTailor records a skipped ad reason per session and per ad. A healthy configuration can still show a high count of a normal reason, such as `NEW_CREATIVE`, when many viewers request the same new creative at once. The count reflects how many viewers were watching. It does not mean there is a problem. Check whether the rate is steady or rising. A steady rate is usually expected. A rising rate is worth investigating.

**Topics**
+ [Where to find the skip reason](ad-skipping-where-to-find.md)
+ [Skip reasons at a glance](ad-skipping-reasons-table.md)
+ [Transcoding](ad-skipping-transcoding.md)
+ [Variant matching](ad-skipping-variant-matching.md)
+ [Ad break fit](ad-skipping-ad-break-fit.md)
+ [Preventing ad skipping](ad-skipping-preventing.md)
+ [Before opening a support case](ad-skipping-support-case.md)