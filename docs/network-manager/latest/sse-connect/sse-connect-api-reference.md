

# API operations for Amazon VPC SSE connect

SSE connect uses Network Manager operations to manage the SSE connect and its attachments. The transit gateway owner uses Amazon EC2 operations to accept or reject a transit gateway SSE connect attachment. The generated API references provide the authoritative request and response syntax.

## SSE connect operations
<a name="sse-connect-api-reference-lifecycle"></a>


| Operation | Purpose | 
| --- | --- | 
| CreateSseConnect | Creates an SSE connect. | 
| GetSseConnect | Returns information about an SSE connect, including its state, link status, Regions, and peer health. | 
| ListSseConnects | Lists the SSE connects in your account. | 
| UpdateSseConnect | Updates the description or the Regions of an SSE connect. | 
| DeleteSseConnect | Deletes an SSE connect. | 
| ListSSERegions | Lists the Regions where an SSE provider is available. | 
| GetSseConnectRoutes | Lists the routes of an SSE connect in a Region. This is a read-only operation. | 

## Transit gateway attachment operations
<a name="sse-connect-api-reference-tgw-attachment"></a>


| Operation | Purpose | 
| --- | --- | 
| CreateSseConnectTransitGatewayAttachment | Creates an attachment to a transit gateway. | 
| GetSseConnectTransitGatewayAttachment | Returns information about a transit gateway attachment, including the ID of the underlying transit gateway attachment. | 
| ListSseConnectTransitGatewayAttachments | Lists the transit gateway attachments in your account. | 
| DeleteSseConnectTransitGatewayAttachment | Deletes a transit gateway attachment. | 
| AcceptTransitGatewaySseConnectAttachment | Accepts a cross-account attachment as the transit gateway owner. This is an Amazon EC2 operation. | 
| RejectTransitGatewaySseConnectAttachment | Rejects a cross-account attachment as the transit gateway owner. This is an Amazon EC2 operation. | 

## Cloud WAN attachment operations
<a name="sse-connect-api-reference-cloudwan-attachment"></a>


| Operation | Purpose | 
| --- | --- | 
| CreateSseConnectAttachment | Creates one global attachment between an SSE connect and a Cloud WAN core network. | 
| GetSseConnectAttachment | Returns information about a Cloud WAN attachment. | 
| ListAttachments | Lists Network Manager attachments. | 
| DeleteAttachment | Deletes a Network Manager attachment. | 