

# API request metrics

## API request latency
<a name="inference-metrics-api-latency"></a>

To monitor the latency of requests to the `PutMedia` and `GetMetadata` operations, use the `PutMediaRequestLatency` and `GetMetadataRequestLatency` metrics. For details, see [PutMedia request latency](inference-metrics-performance.md#inference-metrics-putmedia-latency) and [GetMetadata request latency](inference-metrics-performance.md#inference-metrics-getmetadata-latency).

## API request count
<a name="inference-metrics-api-count"></a>

To count the requests to the `PutMedia` and `GetMetadata` operations, including the requests that Elemental Inference rejects, use the `PutMediaRequestCount` and `GetMetadataRequestCount` metrics. For details, see [PutMedia request count](inference-metrics-performance.md#inference-metrics-putmedia-count) and [GetMetadata request count](inference-metrics-performance.md#inference-metrics-getmetadata-count).

To track calls to the operations that you use to create and manage feeds, such as `CreateFeed`, `GetFeed`, and `DeleteFeed`, use CloudTrail. For more information, see [Logging Elemental Inference API calls with AWS CloudTrail](logging-using-cloudtrail.md).