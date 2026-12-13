

# Step C: Deliver the source media

To deliver the source media, you send HTTP PUT requests to the data endpoint of the feed. Sign each request with AWS Signature Version 4 for the service `elemental-inference`, for example by using `awscurl` as shown in the example that follows. You can't deliver the media using the Elemental Inference console.

1. Obtain the data endpoint for the feed:
   + Using an AWS API or SDK: Use the `GetFeed` operation of Elemental Inference. The data endpoint is the URL in the `dataEndpoints` list of the response. For information about the operation and parameters, see [https://docs.aws.amazon.com/elemental-inference/latest/APIReference/API_GetFeed](https://docs.aws.amazon.com/elemental-inference/latest/APIReference/API_GetFeed). 
   + Using the Elemental Inference console: In the navigation pane, choose **Feeds**, and then choose the feed. After the feed is associated with a resource, the data endpoint is in the **Integration** field, in the **Feed association** section of the details page.

1. Use the Elemental Inference PutMedia operation to deliver the source media to that data endpoint. Make sure to stay within the following quotas: **Request rate for PutMedia** and **Request rate for PutMedia, in a burst**. These quotas apply separately to each combination of feed, input, and stream in the current AWS Region. To view the current quotas, open the [Service Quotas console](https://console.aws.amazon.com/servicequotas/home). In the navigation pane, choose **AWS services** and select **AWS Elemental Inference**.

## Streaming requirements
<a name="deliver-source-requirements"></a>

You must deliver the source media according to the CMAF Ingest (Interface-1) version 1.2 specification. 

The following table identifies specific requirements for Elemental Inference.


| Characteristic | Requirement | 
| --- | --- | 
| Media segment duration | 0-1.2 seconds | 
| Ingestion order | Elemental Inference will ingest all media segments (audio and video) for a given sequence number before proceeding to the next sequence number | 
| End of Stream indicator (workaround) | Typically, the last media segment of each stream includes `lmsg`, which signals the end of the stream.<br />If you can't signal the end of the stream in this way (for example, you are using FFmpeg), you can send slate after the source media instead:<br />+  Send up to 10 seconds of slate. Make the slate part of the same streams as the source media, so that its segments continue the sequence numbers and timestamps of the source media. For example, append black video and silence to the end of the source media before you format it as described in [Step B: Format the source media](source-format.md). <br />The slate gives Elemental Inference media to process after the end of the source media, which can let it process the end of the source media. However, the slate doesn't signal the end of the stream. Depending on the output, a request for a range at or near the end of the media that the feed received can still return an HTTP 409 error. For more information, see [Step D: Query the metadata](query-metadata-query.md). | 
| Manifest | CMAF Ingest doesn't support manifests. | 

## Example
<a name="deliver-source-example"></a>

The following code sample shows how to use `awscurl` to send the content to the data endpoint of a feed with PUT requests. (The example assumes that you have exported your AWS credentials as environment variables, which is standard practice when using the AWS REST API.) Replace `<{{data-endpoint-host}}>` with the host name in the data endpoint URL of the feed, which is the part of the URL between `https://` and the next `/`.

`awscurl` prints the response body but not the HTTP status code, and it exits with status 0 even when Elemental Inference rejects the request. To have `awscurl` exit with status 22 when a request fails, add the `--fail-with-body` option. The response body, which describes the error, is still printed. To also print the response headers, which include the request ID (`x-amzn-RequestId`), add the `-i` option. For information about when Elemental Inference can reject a `PutMedia` request, see [Lifecycle and status of a feed](monitor-inference-feed-lifecycle.md#monitor-inference-feed-status).

```
# Initialization
$ awscurl --region <{{region}}> --service elemental-inference -X PUT \
  'https://<{{data-endpoint-host}}>/v1/feed/<{{feed-id}}>/input/0/media/Streams(default-audio.cmfa)/InitializationSegment' \
  --data-binary -d '@Streams(default-audio.cmfa)/InitializationSegment'

$ awscurl --region <{{region}}> --service elemental-inference -X PUT \
  'https://<{{data-endpoint-host}}>/v1/feed/<{{feed-id}}>/input/0/media/Streams(default-video.cmfv)/InitializationSegment' \
  --data-binary -d '@Streams(default-video.cmfv)/InitializationSegment'
        
# Media
$ awscurl --region <{{region}}> --service elemental-inference -X PUT \
 'https://<{{data-endpoint-host}}>/v1/feed/<{{feed-id}}>/input/0/media/Streams(default-audio.cmfa)/Segment(<{{sequence}}>)' \
 --data-binary -d '@Streams(default-audio.cmfa)/Segment(<{{sequence}}>)'

$ awscurl --region <{{region}}> --service elemental-inference -X PUT \
  'https://<{{data-endpoint-host}}>/v1/feed/<{{feed-id}}>/input/0/media/Streams(default-video.cmfv)/Segment(<{{sequence}}>)' \
  --data-binary -d '@Streams(default-video.cmfv)/Segment(<{{sequence}}>)'
```