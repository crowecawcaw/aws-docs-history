

# Before opening a support case

Gather the following before you contact AWS Support:
+ The playback configuration name and Region
+ The `sessionId` of a failing session and the time it occurred
+ The full `GetPlaybackConfiguration` output
+ The origin manifest fetched directly, and the personalized manifest for the same asset
+ The ADS interaction log records for that session, and the transcode log records for the `creativeUniqueId`
+ The raw ADS response for the failing avail, if the problem is in the VAST

## Related resources
<a name="ad-skipping-support-case-related"></a>

For more information, see the following:
+ [AWS Elemental MediaTailor ADS logs description and event types](ads-log-format.md)
+ [Querying the ADS logs](querying-the-ads-logs.md)