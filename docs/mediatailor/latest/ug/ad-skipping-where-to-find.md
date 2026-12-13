

# Where to find the skip reason

MediaTailor reports skipped ads in two places. CloudWatch metrics tell you which reasons are occurring and how often. The ADS interaction logs tell you which sessions and which ads were affected.

## Start with CloudWatch metrics
<a name="ad-skipping-metrics"></a>

Start with CloudWatch metrics. MediaTailor publishes a metric for each skip reason in the `AWS/MediaTailor` namespace. Each metric is available per playback configuration (the `ConfigurationName` dimension) and at the account level. The metrics are:
+ `SkippedReason.DurationExceeded`
+ `SkippedReason.EarlyCueIn`
+ `SkippedReason.ImportError`
+ `SkippedReason.ImportInProgress`
+ `SkippedReason.InternalError`
+ `SkippedReason.NewCreative`
+ `SkippedReason.NoVariantMatch`
+ `SkippedReason.PersonalizationThresholdExceeded`
+ `SkippedReason.ProfileNotFound`
+ `SkippedReason.TranscodeError`
+ `SkippedReason.TranscodeInProgress`
+ `SkippedReason.YieldOptimizationDuplicateCreative`

Two metric names differ from the reason names in the logs. The log reason `AVAIL_DURATION_EXCEEDED` is reported as the metric `SkippedReason.DurationExceeded`. The log reason `LEFTOVER_AVAIL_EXCEEDED_THRESHOLD` is reported as the metric `SkippedReason.PersonalizationThresholdExceeded`. If you use ad buffet, MediaTailor also publishes `SkippedReason.StandaloneAdNotNeeded`.

Review these metrics alongside `Avail.FillRate` and `Avail.FilledDuration`. Set alarms on the skip reasons that indicate a fault. Watch for rising rates rather than absolute counts. For the full list, see [Monitoring AWS Elemental MediaTailor with Amazon CloudWatch metrics](monitoring-cloudwatch-metrics.md).

## Use the ADS logs for per-session and per-ad detail
<a name="ad-skipping-ads-logs"></a>

Metrics tell you which reasons are occurring. The ADS interaction logs tell you which sessions and which ads were affected. MediaTailor logs skipped ads in the `FILLED_AVAIL` event in the `MediaTailor/AdDecisionServerInteractions` log group. The reason is in the `avail.skippedAds[].skippedReason` field. One avail can contain more than one skipped ad, so the following queries use `unnest` to read every entry in the `skippedAds` list.

Count skipped ads by reason for one playback configuration:

```
fields @timestamp, jsonParse(@message) as msg
| filter eventType = "FILLED_AVAIL" and originId = "YOUR-CONFIG-NAME"
| unnest msg.avail.skippedAds into skipped
| filter ispresent(skipped.skippedReason)
| stats count() as skippedAds by skipped.skippedReason
| sort skippedAds desc
```

See which creatives cause the skips:

```
fields @timestamp, jsonParse(@message) as msg
| filter eventType = "FILLED_AVAIL" and originId = "YOUR-CONFIG-NAME"
| unnest msg.avail.skippedAds into skipped
| filter ispresent(skipped.skippedReason)
| stats count() as skips by skipped.skippedReason, skipped.creativeUniqueId
| sort skips desc
| limit 50
```

List recent skipped ads with their sessions:

```
fields @timestamp, sessionId, jsonParse(@message) as msg
| filter eventType = "FILLED_AVAIL" and originId = "YOUR-CONFIG-NAME"
| unnest msg.avail.skippedAds into skipped
| filter ispresent(skipped.skippedReason)
| display @timestamp, sessionId, skipped.skippedReason, skipped.creativeUniqueId
| sort @timestamp desc
| limit 100
```

Keep the following in mind when you run these queries:
+ `originId` is the playback configuration name. `sessionId` lets you trace one viewer session across log groups.
+ Start with a short time range, such as one hour. `FILLED_AVAIL` events are large, and each query scans every event in the range you select.
+ Logs Insights returns at most 10,000 rows. The two preceding summary queries stay well under that limit. If the detail query needs more rows, narrow the time range.
+ `creativeUniqueId` is the identifier MediaTailor uses for the creative. It might not exactly match the creative ID in your VAST response.

**Note**  
If `unnest` isn't available to you, query each position in the list separately. Run the query with `avail.skippedAds.0.skippedReason`, then `avail.skippedAds.1.skippedReason`, `avail.skippedAds.2.skippedReason`, and so on, until a position returns no rows. Add the counts together.

MediaTailor records per-session detail only when you enable session logging. To capture one session that you can reproduce, use debug log mode instead of raising the logging percentage for all sessions. For server-side reporting, append `?aws.logMode=DEBUG` to the playback request. For client-side reporting, send `"logMode": "DEBUG"` in the session initialization request body. For details, see [Generating AWS Elemental MediaTailor debug logs](debug-log-mode.md).

For more example queries, see [Querying the ADS logs](querying-the-ads-logs.md). For every field in the log, see [AWS Elemental MediaTailor ADS logs description and event types](ads-log-format.md).

## Related resources
<a name="ad-skipping-where-to-find-related"></a>

For more information, see the following:
+ [Monitoring AWS Elemental MediaTailor with Amazon CloudWatch metrics](monitoring-cloudwatch-metrics.md)
+ [AWS Elemental MediaTailor ADS logs description and event types](ads-log-format.md)
+ [Querying the ADS logs](querying-the-ads-logs.md)
+ [Generating AWS Elemental MediaTailor debug logs](debug-log-mode.md)