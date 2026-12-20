

**Introducing a new console experience for AWS WAF**

You can now use the updated experience to access AWS WAF functionality anywhere in the console. For more details, see [Working with the console](https://docs.aws.amazon.com/waf/latest/developerguide/working-with-console.html). 

# Rate limiting requests by IP category

The following rate-based rule uses the IP category label namespace as a custom aggregation key. It allows up to 100 requests in a five-minute window for a category label, rather than maintaining a separate 100-request limit for every client IP address that has the label. Because AWS WAF adds the IP category labels before rule evaluation, the rate-based rule can use them without a preceding rule.

```
{
  "Name": "RateLimitRequestsByIpCategory",
  "Priority": 7,
  "Action": {
    "Block": {}
  },
  "VisibilityConfig": {
    "SampledRequestsEnabled": true,
    "CloudWatchMetricsEnabled": true,
    "MetricName": "RateLimitRequestsByIpCategory"
  },
  "Statement": {
    "RateBasedStatement": {
      "Limit": 100,
      "AggregateKeyType": "CUSTOM_KEYS",
      "EvaluationWindowSec": 300,
      "CustomKeys": [
        {
          "LabelNamespace": {
            "Namespace": "awswaf:clientip:network:category:"
          }
        }
      ]
    }
  }
}
```

Adjust the rate limit, evaluation window, and action for your application. To aggregate by the proxy or VPN service instead, use the namespace `awswaf:clientip:network:provider:`. For more information about label namespace aggregation keys, see [Rate limit the requests for labels that have a specified label namespace](waf-rate-based-example-limit-label-aggregation.md).