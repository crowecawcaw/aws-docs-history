

# Common request headers

The following table describes request headers that are common to most RTB Fabric requests.


| Header | Description | 
| --- | --- | 
| x-forwarded-proto | Request header which identifies the protocol (HTTP or HTTPS) that the client used to connect to the gateway. This is available only for external inbound links.<br />Type: String | 
| x-forwarded-port | Request header which identifies the port that the client used to connect to the gateway. This is available only for external inbound links.<br />Type: String | 
| x-forwarded-host | Request header which identifies the original host requested by the client in the Host HTTP request header. This is available only for external inbound links.<br />Type: String | 
| x-amz-rtb-link-id | Request header which identifies the RTB Fabric link that the request was forwarded through. RTB Fabric adds this header to the requests that it forwards to your bidders, so you can identify requests that arrived through RTB Fabric and attribute them to a link.<br />Type: String | 