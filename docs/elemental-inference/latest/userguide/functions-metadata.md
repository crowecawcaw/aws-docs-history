

# Reading function results

A function writes its result to the feed's metadata timeline under the name of the function output. You read it with the same `GetMetadata` operation that you use for the native features, on the feed's data endpoint. You can find the data endpoint in the `dataEndpoints` field of `GetFeed`.

The following are specific to functions:
+ `parameters` must contain the `function` object. It has no fields, so send `{}`. A request that names a function output with a different `parameters` type is rejected.
+ `GetMetadata` returns the result in `metadata.function.value`, serialized as JSON. Elemental Inference does not impose a schema on it – the content is whatever your response expression produced. Parse it in your application.
+ For a function with a model target, `metadata.function.bedrockRequestId` is the request ID that Amazon Bedrock assigned to the model invocation. Use it to match the result to an entry in your model invocation logs, or include it in a support case about the model's response. A passthrough function invokes no model, so its items have no `bedrockRequestId`.

The following `awscurl` command reads one 10-second window from a function output named `play-description` that runs every 10 seconds. Replace `{{region}}` with the AWS Region of your feed, `{{data-endpoint}}` with the host name of the feed's data endpoint (the URL in `dataEndpoints` without `https://` and the final `/`), and `{{feed-id}}` with the ID of your feed. Use the name of your own function output, and the start and end PTS of a window in your media.

```
# Query one window of function metadata
$ awscurl --service "elemental-inference" --region {{region}} \
  -X POST 'https://{{data-endpoint}}/v1/feed/{{feed-id}}/input/0/metadata' \
  -H "Content-Type: application/json" \
  -d '{
    "outputName": "play-description",
    "timeSpecification": { "ptsBased": { "startPts": 168295430000000, "endPts": 168295430900000, "timescale": 90000 } },
    "parameters": { "function": {} }
  }'
```

The response contains one item for each successful run that the request selects. In each item, `metadata.function.startPts` is the start of the window that the function analyzed, and `pts` is the end of that window.

```
{
  "items": [
    {
      "pts": 168295430900000,
      "metadata": {
        "function": {
          "startPts": 168295430000000,
          "value": "{\"result\":\"A striker breaks past two defenders and shoots from the edge of the box.\"}",
          "bedrockRequestId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE11111"
        }
      }
    }
  ]
}
```

Note the following about the request and the response.
+ `input/0` is the pipeline index. Use `0` for a single-pipeline source. For a standard-class AWS Elemental MediaLive channel, the second pipeline is `input/1`.
+ `timescale` is the number of PTS units in one second, such as `90000`. Give `startPts` and `endPts` on the timeline of the media that the feed received. Depending on the source, that timeline can start at 0 or carry wall-clock time. Keep each request to at most 30 seconds. A longer range can return `RequestEntityTooLargeException`. For how to choose the range, see [Step D: Query the metadata](query-metadata-query.md).
+ A run's item is selected by the last part of its window, not by its start, so query whole windows. For example, with 1-second media segments and a 10-second interval, a query from 0 to 10 seconds or from 5 to 15 seconds returns the window from 0 to 10 seconds, and a query from 0 to 9 seconds returns no item for it. Use `startPts` and `pts` to see which window each item covers.
+ A run stores no result if its model invocation times out. On a live feed, a run that falls behind the processing limit for live feeds can also be abandoned without storing a result. For both limits, see [Function and expression limits](functions-quotas.md#functions-quotas-limits).
+ While the feed is `ACTIVE`, if it has received the media for the requested range but the function hasn't finished processing it, `GetMetadata` can wait for the function, for up to 55 seconds from when it receives the request. It can return earlier, when the results are ready. If the function still hasn't processed the media when the wait ends, `GetMetadata` returns `MetadataUnavailableException`. For a range at or near the end of the media that the feed received, the wait can instead end with `ConflictException`. For how to avoid this error, see [Step D: Query the metadata](query-metadata-query.md). Querying an earlier range that the function has already processed can reduce waiting.
+ A run that fails stores no result. When the feed has no metadata for the requested range, such as a range for which the feed received no media, `GetMetadata` returns `ResourceNotFoundException` with a message that no metadata was found. `GetMetadata` also returns `ResourceNotFoundException` when it can't find the output that `outputName` names, such as a misspelled name. The message then reports that the output can't be found. A range that the feed has processed but that selects no run returns an empty `items` array. A `perClip` window with no clips returns no item. For more information, see [Troubleshooting functions](functions-troubleshooting.md).
+ If the function has no response expression, `value` holds the entire result of the target – for a model target, the raw model response body.

Elemental Inference retains function metadata for 7 days, as it does for every other output. After you disable the function output, runs for new windows can continue until the change takes effect, and they can store results. A disabled output's stored results, including results from those runs, stay readable while the output remains on the feed, subject to normal retention. After you remove the output from the feed, `GetMetadata` can still return the output's stored results at first. Later requests for that name can return `ResourceNotFoundException`, with a message that the output can't be found. For more information, see [Lifecycle of metadata](monitor-inference-feed-lifecycle.md#monitor-inference-metadata-lifecycle).

**Tip**  
Use `$parse()` in your response expression to store the model's JSON reply as data rather than as text. If parsing fails, the window stores no result. For more information, see [Response expressions](functions-expressions-response.md).