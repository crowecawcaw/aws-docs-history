

# Lifecycle of an AWS Elemental Inference workflow

When you use Elemental Inference, you create a feed, include one or more outputs, and associate a resource. Each output represents one Elemental Inference feature, such as smart crop. Each resource represents the source media that works with the feed.

## Lifecycle and status of a feed
<a name="monitor-inference-feed-status"></a>

The typical lifecycle of a feed is as follows:

CREATING -> AVAILABLE -> ACTIVE -> ARCHIVED -> DELETING -> DELETED

All of these statuses are one-way. Most importantly, you can't unarchive a feed. Typically the status changes as follows:
+ CREATING to AVAILABLE. This is always the initial transtion. 

  AVAILABLE means that the feed doesn't have a resource associated with it.
+ AVAILABLE to ACTIVE. After you associate the resource, the feed becomes ACTIVE. 

  ACTIVE means that the feed is associated with its resource. You stream media to an ACTIVE feed using `PutMedia`.

  ACTIVE doesn't guarantee that Elemental Inference accepts the media that you send. `PutMedia` can reject a request, for example with HTTP status code 409, even though `GetFeed` reports that the feed is ACTIVE. This can happen right after you associate the feed. Check that each `PutMedia` request succeeds. If your HTTP client shows the HTTP status code of each response, check that code. For information about how to detect a rejected request when you use `awscurl`, see [Example](deliver-source.md#deliver-source-example) in [Step C: Deliver the source media](deliver-source.md).

  ACTIVE also doesn't mean that you've called `PutMedia` or that the feed is processing media. The feed status doesn't change when you start or stop streaming. To monitor the `PutMedia` requests that a feed receives, including the requests that Elemental Inference rejects, use the `PutMediaRequestCount` metric. For more information, see [PutMedia request count](inference-metrics-performance.md#inference-metrics-putmedia-count).
+ ACTIVE to ARCHIVED. When you no longer need the feed, you can archive it in one of these ways:
  + On the console, display the feed details and choose **Archive**. 
  + On the CLI, use the `DisassociateFeed` operation, which indirectly sets the status to ARCHIVED. Specify the feed ID and the name of the resource that the feed is associated with. To find the name, run `get-feed`: the name is the value of `associatedResourceName` in the `association` object of the response. For example:

    ```
    aws elementalinference disassociate-feed \
      --id "<{{feed-id}}>" \
      --associated-resource-name "<{{resource-name}}>"
    ```

    If you omit `--associated-resource-name`, the request fails with a `ValidationException` and the feed stays ACTIVE.

  When the feed is ARCHIVED, you can't use it any more. Your quota for feeds decreases by 1.

  When the feed becomes ARCHIVED, the status of each of its outputs changes to DISABLED. The outputs keep their names and configuration.
+ When you are ready, delete the feed. The feed will disappear from the array of lists, so you won't actually see it with a DELETED status.

## Status of a resource
<a name="monitor-inference-status-resource"></a>

A resource doesn't have a status. Keep in mind that the resource is really just a way of identifying that the feed is intended for a specific source media.

## Status of an output
<a name="monitor-inference-status-output"></a>

Related to the feed status, the output also has a status:
+ ENABLED means that Elemental Inference will generate metadata for the output when it is processing the source media. 
+ DISABLED means that the output is set not to generate new metadata. If you change a function output to DISABLED, runs can still produce results while the change takes effect. For details, see [Stopping and deleting a function](functions-managing-detach.md).

If you create an output using the console, its initial status is ENABLED. If you create it using the CLI, you choose the initial status.

You can change the output status when a feed is any of the statuses before ARCHIVED. You can change the status at any time, including when the source media is being streamed to the feed (in other words, you've called PutMedia).

You can't change the status of the output after the feed is ARCHIVED. There is never any need to do this.

## Lifecycle of metadata
<a name="monitor-inference-metadata-lifecycle"></a>

Elemental Inference produces metadata for a feature type (for example, smart crop) when media is being streamed to the feed and the output for that feature is ENABLED.

Elemental Inference retains metadata for 7 days, for both ENABLED and DISABLED outputs.

It continually discards data that is older than 7 days, for both ENABLED and DISABLED outputs.