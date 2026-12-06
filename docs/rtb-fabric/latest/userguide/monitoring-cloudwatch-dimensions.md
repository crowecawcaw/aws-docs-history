

# RTB Fabric dimensions

The following dimensions are supported for RTB Fabric metrics.


|  Dimension  |  Description  | 
| --- | --- | 
|  Link  | The unique identifier for the link between RTB gateways. Available for all request, response, latency, and filter metrics. | 
|  HttpStatusCode  | The HTTP status code returned by the service, with its reason phrase (for example, `200 OK`, `408 Request Timeout`, or `503 Service Unavailable`). Available for the `request-status-count` metric. | 
|  Statistic  | The statistical measure for latency metrics (P90, P95, P99). Available for latency metrics only. | 
|  ModuleId  | The identifier of the module that filtered the transaction. Available for the `filter-transaction` metric. | 
|  Reason  | The reason a transaction was filtered. Available for the `filter-transaction` metric. | 
|  GatewayId  | The unique identifier for the RTB gateway. Available for the infrastructure metrics and for the bid, no-bid, and excess payload metrics. | 