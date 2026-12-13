

# Monitoring AWS Elemental Inference on the console

You can monitor a feed using the Elemental Inference console.

1. On the Elemental Inference console, in the navigation pane, choose **Feeds**.

1. The **Feeds** page shows a list of your feeds. Each line in the list provides basic information about the feed, including its status. For information about statuses, see [Lifecycle of an AWS Elemental Inference workflow](monitor-inference-feed-lifecycle.md).

1. To view more details about a feed, choose the name of that feed. The **Feed details** page appears. Information appears, as described in the following sections.

## General details panel and feed association panel
<a name="monitor-console-gen-details"></a>

**Feed ID**

The ID of the Elemental Inference feed. The ID is identical to the last portion of the ARN of the feed. 

**ARN**

The ARN of the feed.

**Status of the feed**

These statuses are listed in lifetime order, from **CREATING** to **ARCHIVED**. Note the following:
+ A newly created feed changes from **CREATING** to **AVAILABLE**. It stays **AVAILABLE** until a resource is associated with it, and then it becomes **ACTIVE**. **ACTIVE** means that the feed is associated with its resource.
+ When the resource is disassociated from the feed, the status of the feed changes to **ARCHIVED**, and the status of each of its outputs changes to **DISABLED**. For example, this happens when you choose **Archive**, or when you delete the MediaLive channel that the feed is associated with. There is no way to change the status of a feed that is **ARCHIVED**.
+ When you delete a feed, Elemental Inference removes it. The feed no longer appears on the **Feeds** page, and you don't see a **DELETING** or **DELETED** status.

## Monitoring tab
<a name="monitor-console-monitoring-tab"></a>

The **Monitoring** tab is the first tab on the feed details page.

While the feed is AVAILABLE, before it has an association, the **Monitoring** tab shows only a message that prompts you to add an association so that you can monitor the feed.

To add an association from the feed details page, choose **Add association**.

When the feed is active or archived, the **Monitoring** tab shows the **Feed dashboard**. The dashboard is a set of Amazon CloudWatch graphs that show live data for the feed:
+ **PutMedia request count**
+ **PutMedia request latency**
+ **GetMetadata request latency**
+ **Feature processing latency** – One graph, with a line for each feature (event clipping, smart cropping, smart subtitling, and contextual metadata)

For more information about the available metrics, see [Monitoring AWS Elemental Inference with Amazon CloudWatch](monitoring-cloudwatch.md).

When the tab shows the dashboard, it also shows a **Recent logs** panel for the application log events of the feed. The panel can show log events only after you set up a log delivery from the feed to CloudWatch Logs. Until then, it shows the message *No CloudWatch Logs destination is configured for this feed. Set up a log delivery to CloudWatch Logs to view logs here.* To set up a log delivery in the console, see [Using the console](vended-logs-enabling.md#vended-logs-console) in [Enabling logs](vended-logs-enabling.md).

## Feed outputs tab
<a name="monitor-console-feed-outputs"></a>

In this tab, one panel appears for each output of the feed, including outputs that are disabled. Each panel includes the following information:
+ The output status. For more information about status, see [Lifecycle of an AWS Elemental Inference workflow](monitor-inference-feed-lifecycle.md).
+ From association: true if the output was specified in an `AssociateFeed` request for the feed, and false otherwise. The value doesn't identify who created the output. In the `GetFeed` response, the `fromAssociation` property appears, with the value `true`, only for an output that was specified in an `AssociateFeed` request. For other outputs, `GetFeed` doesn't return the property.

  If your organization uses AWS Elemental MediaLive to set up Elemental Inference features in a channel, an output that MediaLive specifies when it associates the feed with the channel shows true. An output that MediaLive uses without specifying it, such as a cropping output that you created before you created the channel, shows false.

### Preview metadata
<a name="monitor-console-preview-metadata"></a>

Each output card on the **Feed outputs** tab includes an expandable **Preview metadata** section. This section shows the metadata that the output has recently produced. Preview is available for smart cropping, event clipping, smart subtitling, contextual metadata, and function outputs.

The feed must be active to preview metadata. While the feed is not active, the console shows the message *Feed must be active to preview metadata.*

By default, the preview assumes that the media is stamped with wall-clock time, and reads a window of the most recent metadata, just behind the live edge. To set how far back to read, choose a **Time range**: **Last 10 seconds** (the default), **Last 20 seconds**, or **Last 30 seconds**. If your media isn't stamped with wall-clock time, the default window can return no results even when the output has metadata. In that case, use a fixed start PTS instead.

To read from a specific point on the media timeline instead, turn on **Use a fixed start PTS**. PTS (presentation timestamp) is the media-timeline position that metadata is stamped with. For more information, choose **What is PTS?** in the console. For example, use this option for video-on-demand content that starts near PTS 0. Enter a **Start PTS** value in timescale units. The window length control then changes to **Duration**.

You can also set the following options:
+ **Input** – The feed input to read from (0 or 1).
+ **Timescale** – The number of timescale units (ticks) per second used for PTS values. The default is 90000.

To load the metadata, choose **Apply**. Results appear as a **Table** or as **JSON**. The columns that appear depend on the output type.