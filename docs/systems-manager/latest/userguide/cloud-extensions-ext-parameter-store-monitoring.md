

# Monitoring the Parameter Store extension in AWS Systems Manager Cloud Extensions

The extension sends its metrics to CloudWatch. For how to query the metrics and alarm on them, see [CloudWatch metrics](cloud-extensions-monitoring.md#cloud-extensions-monitoring-cloudwatch-metrics). After you add the extension to a profile, check the logs of the extension in CloudWatch Logs after your next invocation.

**Topics**
+ [Cache metrics](#cloud-extensions-ext-parameter-store-monitoring-cache-metrics)

## Cache metrics
<a name="cloud-extensions-ext-parameter-store-monitoring-cache-metrics"></a>

The extension sends the following metrics about its cache. The metrics have the scope `cloudwatch.aws/parameterstore/cloudextensions` and the attributes `extension.name` and `extension.version`:


| Metric | Type | Unit | Description | 
| --- | --- | --- | --- | 
| `cache.hits` | Sum | `{hit}` | Parameter reads that the extension served from its cache, without a call to Parameter Store. A read that a stored error answered counts as a hit. | 
| `cache.misses` | Sum | `{miss}` | Parameter reads that called Parameter Store because the parameter wasn't cached or was stale. A read that the extension answered with a stale value after a transient failure counts as a miss. | 
| `cache.entry.count` | Histogram | `{entry}` | The number of entries in the cache, values and stored errors, after each read. The bucket bounds are 1, 10, 50, 100, 250, 500, 1,000, 2,000, 3,000, and 4,000. | 

Each read counts once, as a hit or as a miss. GetParameters counts each name in the request. When the cache answers the request, every name is a hit. When the request goes to Parameter Store, every name is a miss. To get the hit ratio, compute `cache.hits / (cache.hits + cache.misses)`. The metrics don't include parameter names or values.