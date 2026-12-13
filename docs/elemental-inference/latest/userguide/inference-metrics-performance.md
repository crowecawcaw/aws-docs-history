

# Elemental Inference performance metrics

## GetMetadata request count
<a name="inference-metrics-getmetadata-count"></a>

The number of GetMetadata API requests made to retrieve metadata. 

**Details**
+ Name: GetMetadataRequestCount
+ Supported dimension sets:
  + Feed
  + Feed, StatusCode: to monitor requests by the class of their HTTP status code, such as `2xx` or `4xx`. Requests that Elemental Inference rejects are counted in the class of their status code.
  + No dimensions: requests to all the feeds in the account
  + StatusCode: requests to all the feeds in the account, by the class of their HTTP status code
+ Recommended statistic: Sum
+ Units: Count
+ Meaning of zero: This metric will never emit zero.
+ Meaning of no datapoints: There were no GetMetadata API calls on the specified feed.

## GetMetadata request latency
<a name="inference-metrics-getmetadata-latency"></a>

The latency of the GetMetadata API requests made to retrieve metadata. Each request, including a request that Elemental Inference rejects, adds one sample to this metric.

**Details**
+ Name: GetMetadataRequestLatency
+ Supported dimension sets:
  + Feed
  + No dimensions: requests to all the feeds in the account
+ Recommended statistics: p50, p95, p99, Average
+ Units: Milliseconds
+ Meaning of no datapoints: There were no GetMetadata API calls on the specified feed.

## Processing fault count
<a name="inference-metrics-processing-fault"></a>

The total number of processing failures.

**Details**
+ Name: ProcessingFaultCount
+ Supported dimension sets: Feed
+ Recommended statistic: Sum
+ Units: Count
+ Meaning of zero: All video segments submitted to the feed were processed successfully without any failures.
+ Meaning of no datapoints: No datapoints doesn't show whether video segments were submitted. A feed can receive and process media and still have no datapoints for this metric. To find out whether `PutMedia` was called, use the `PutMediaRequestCount` metric.

## Processing latency
<a name="inference-metrics-processing-latency"></a>

The end-to-end time from when a video segment is submitted using PutMedia until the metadata is available to be retrieved using GetMetadata.

**Details**

Name: ProcessingLatency

Supported dimension sets:
+ Feed
+ Feed, Feature: the latency for one feature of the feed
+ Feed, Feature, OutputName: the latency for one output of the feed. The value of `OutputName` is the name of the output.
+ No dimensions: all the feeds in the account
+ Feature: one feature, for all the feeds in the account

For `Feature`, use `SmartCropping` for smart cropping, `EventClipping` for event clipping, `Subtitling` for smart subtitling, or `ContextualMetadata` for contextual metadata.

Recommended statistics: p50, p95, p99, Average

Units: Milliseconds

Meaning of zero: There is probably an issue with the source media. For example, if the timestamp is wrong, it’s possible that the latency will seem to be 0. 

Meaning of no datapoints: No datapoints doesn't mean that `PutMedia` wasn't called. For example, there are no datapoints when Elemental Inference rejects the `PutMedia` requests.

## PutMedia request count
<a name="inference-metrics-putmedia-count"></a>

The number of PutMedia API requests made to submit video segments for processing.

**Details**
+ Name: PutMediaRequestCount
+ Supported dimension sets:
  + Feed
  + Feed, StatusCode: to monitor requests by the class of their HTTP status code, such as `2xx` or `4xx`. Requests that Elemental Inference rejects are counted in the class of their status code.
  + No dimensions: requests to all the feeds in the account
  + StatusCode: requests to all the feeds in the account, by the class of their HTTP status code

  Recommended statistic: Sum
+ Units: Count
+ Meaning of zero: This metric will never emit zero.
+ Meaning of no datapoints: There were no PutMedia API calls on the specified feed.

## PutMedia request latency
<a name="inference-metrics-putmedia-latency"></a>

The latency of the PutMedia API requests made to submit video segments for processing. Each request, including a request that Elemental Inference rejects, adds one sample to this metric.

**Details**
+ Name: PutMediaRequestLatency
+ Supported dimension sets:
  + Feed
  + No dimensions: requests to all the feeds in the account
+ Recommended statistics: p50, p95, p99, Average
+ Units: Milliseconds
+ Meaning of no datapoints: There were no PutMedia API calls on the specified feed.