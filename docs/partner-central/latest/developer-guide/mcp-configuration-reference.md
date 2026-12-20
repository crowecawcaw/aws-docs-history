

The AWS Partner Central API Reference was restructured. For more information about the supported API operations, see the [AWS Partner Central API Reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/Welcome.html).

# Configuration Reference

This page provides the complete reference for connecting to and configuring the Partner Central Agent MCP Server.

## Endpoint
<a name="mcp-config-endpoint"></a>


| Property | Value | 
| --- | --- | 
| URL | https://partnercentral-agents-mcp.us-east-1.api.aws/mcp | 
| Region | us-east-1 (N. Virginia) only | 
| Protocol | JSON-RPC 2.0 over HTTPS | 
| Streaming | Server-Sent Events (SSE) | 
| Authentication | AWS Signature Version 4 | 
| SigV4 service name | partnercentral-agents-mcp | 
| TLS requirement | TLS 1.2 or higher | 

## IAM permissions
<a name="mcp-config-iam-permissions"></a>

All IAM actions use the `partnercentral:` prefix unless otherwise noted.

### MCP protocol access
<a name="mcp-config-protocol-access"></a>

As an authenticated AWS identity, you have protocol access to the MCP server by default. You do not need an explicit IAM Allow for protocol access.

For OAuth authentication, the following sign-in permissions are required:


| Action | Description | 
| --- | --- | 
| signin:AuthorizeOAuth2Access | Authorizes the browser-based OAuth flow | 
| signin:CreateOAuth2Token | Issues and refreshes OAuth access tokens | 

To restrict MCP access, apply an explicit Deny on `partnercentral:InvokeMcp`.

### Opportunity management
<a name="mcp-config-opportunity-management"></a>


| Action | Description | 
| --- | --- | 
| partnercentral:List\* | List opportunities, solutions, and other Partner Central resources | 
| partnercentral:Get\* | Retrieve details for individual opportunities and other resources | 
| partnercentral:CreateOpportunity | Create an opportunity | 
| partnercentral:UpdateOpportunity | Modify opportunity fields (stage, close date, revenue, etc.) | 
| partnercentral:SubmitOpportunity | Submit an opportunity for AWS review | 
| partnercentral:AssignOpportunity | Assign an opportunity to a partner representative | 
| partnercentral:AssociateOpportunity | Link an opportunity to another resource (solution, etc.) | 
| partnercentral:DisassociateOpportunity | Remove a link between an opportunity and another resource | 
| partnercentral:StartEngagementFromOpportunityTask | Submit opportunities to start an engagement from an opportunity | 

### Funding programs
<a name="mcp-config-funding-programs"></a>


| Action | Description | 
| --- | --- | 
| partnercentral:ListBenefitAllocations | List available benefit allocations for your account | 
| partnercentral:ListBenefitApplications | List submitted benefit applications | 
| partnercentral:CreateBenefitApplication | Create a new benefit application (MAP, POC, WMP) | 
| partnercentral:GetBenefitApplication | Retrieve details of a specific benefit application | 
| partnercentral:UpdateBenefitApplication | Update a pending benefit application | 
| partnercentral:AssociateBenefitApplicationResource | Link a resource to a benefit application | 
| partnercentral:DisassociateBenefitApplicationResource | Remove a resource link from a benefit application | 

### Marketplace access
<a name="mcp-config-marketplace-access"></a>


| Action | Description | 
| --- | --- | 
| aws-marketplace:DescribeEntity | Retrieve details of a marketplace entity | 
| aws-marketplace:SearchAgreements | Search marketplace agreements | 
| aws-marketplace:ListEntities | List marketplace entities | 

### Onboarding Agent
<a name="mcp-config-onboarding-agent"></a>

**Partner account management (`partnercentral`):**


| Action | Description | 
| --- | --- | 
| partnercentral:ListPartners | List partner registrations for the account | 
| partnercentral:GetPartner | Retrieve partner registration and profile details | 
| partnercentral:GetProfileVisibility | Retrieve current profile visibility (PUBLIC/PRIVATE) | 
| partnercentral:GetAllianceLeadContact | Retrieve alliance lead contact information | 
| partnercentral:GetProfileUpdateTask | Check status of a pending async profile update | 
| partnercentral:StartProfileUpdateTask | Submit a partner profile update (async) | 
| partnercentral:CancelProfileUpdateTask | Cancel a pending profile update task | 
| partnercentral:PutProfileVisibility | Change profile visibility to PUBLIC or PRIVATE | 
| partnercentral:PutAllianceLeadContact | Update alliance lead contact (name, title, email) | 
| partnercentral:SendEmailVerificationCode | Send a verification code for email-based domain/contact changes | 
| partnercentral:AssociateAwsTrainingCertificationEmailDomain | Link an email domain for training certification tracking | 
| partnercentral:DisassociateAwsTrainingCertificationEmailDomain | Remove a linked training certification email domain | 
| partnercentral:GetAccountConnections | List active account connections (e.g., subsidiary links) | 
| partnercentral:GetConnectionInvitations | List pending sent and received connection invitations | 
| partnercentral:CreateConnectionInvitation | Send a connection invitation to another AWS account | 
| partnercentral:CancelConnectionInvitation | Cancel a pending outgoing connection invitation | 
| partnercentral:AcceptConnectionInvitation | Accept an incoming connection invitation | 
| partnercentral:RejectConnectionInvitation | Reject an incoming connection invitation | 
| partnercentral:CancelConnection | Cancel an active account connection | 
| partnercentral:GetConnectionPreferences | Get sharing preferences between connected accounts | 
| partnercentral:UpdateConnectionPreferences | Update sharing preferences between connected accounts | 

**Marketplace seller setup (`aws-marketplace`):**


| Action | Description | 
| --- | --- | 
| aws-marketplace:ListEntities | List Marketplace entities (e.g., seller entities) | 
| aws-marketplace:DescribeEntity | Retrieve full details of a Marketplace entity | 
| aws-marketplace:DescribeChangeSet | Check status of a submitted change set | 
| aws-marketplace:StartChangeSet | Submit a Marketplace change set (e.g., seller profile update) | 

**IAM — service-linked role (`iam`):**


| Action | Description | 
| --- | --- | 
| iam:GetRole | Check whether the Marketplace Resale Authorization service-linked role exists | 
| iam:CreateServiceLinkedRole | Create the AWSServiceRoleForMarketplaceResaleAuthorization role | 

## Catalog environments
<a name="mcp-config-catalog-environments"></a>


| Catalog | Description | 
| --- | --- | 
| "AWS" | Production environment. All operations affect live partner data. | 
| "Sandbox" | Isolated testing environment. No impact on production data. Use for development and validation. | 

## Session management
<a name="mcp-config-session-management"></a>


| Property | Value | 
| --- | --- | 
| Session ID format | UUID v4 with session- prefix (e.g., session-550e8400-e29b-41d4-a716-446655440000) | 
| Session creation | Automatic on first sendMessage call without a sessionId | 
| Session expiry | 48 hours from session creation (absolute expiry, not inactivity-based) | 

## File upload
<a name="mcp-config-file-upload"></a>


| Property | Value | 
| --- | --- | 
| Max files per message | 3 | 
| Image size limit | 3.75 MB | 
| Document size limit | 4.5 MB | 
| Allowed extensions | doc, docx, pdf, png, jpeg, xlsx, csv, txt | 
| S3 bucket (production) | aws-partner-central-marketplace-ephemeral-writeonly-files | 
| Upload path | s3://{bucket}/{aws-account-id}/ | 
| S3 URI requirement | Must include versionId query parameter | 

### Upload workflow
<a name="mcp-config-upload-workflow"></a>

1. Upload your file to the appropriate S3 bucket under your AWS account ID prefix.

1. Note the S3 URI including the `versionId` returned by the upload.

1. Include the file as a `document` content block in your `sendMessage` call.

Example S3 URI format:

```
s3://aws-partner-central-marketplace-ephemeral-writeonly-files/123456789012/my-document.pdf?versionId=abc123
```

## Error codes
<a name="mcp-config-error-codes"></a>


| Code | Name | Description | 
| --- | --- | --- | 
| -32001 | AUTHENTICATION\_FAILURE | SigV4 signature is invalid or credentials have expired | 
| -31004 | TOOL\_PERMISSION\_DENIED | IAM identity lacks the required partnercentral: action for this operation | 
| -32002 | ACCESS\_DENIED | General access denied (account not enrolled, region mismatch, etc.) | 
| -32004 | LIMIT\_EXCEEDED | Rate limit or quota exceeded. Retry with exponential backoff. | 
| -30001 | RESOURCE\_NOT\_FOUND | Requested resource (session, opportunity, etc.) does not exist | 
| -32600 | INVALID\_REQUEST | Malformed JSON-RPC request or invalid parameters | 
| -32603 | INTERNAL\_ERROR | Server-side error. Retry the request. | 

## Rate limits
<a name="mcp-config-rate-limits"></a>

The server enforces per-account rate limits:


| Operation | Sustained rate | Burst | 
| --- | --- | --- | 
| sendMessage | 2 requests per minute | 10 | 
| All other operations | 10 requests per minute | 20 | 

If you exceed these limits, the server returns error code `-32004` (LIMIT\_EXCEEDED). Implement exponential backoff with jitter in your client to handle rate limiting gracefully.

## Streaming events
<a name="mcp-config-sse-events"></a>

Streaming lets you show incremental progress to users while the agent is still processing a request, instead of waiting for the final response. The server streams responses over the Model Context Protocol (MCP) Streamable HTTP transport, which uses Server-Sent Events (SSE). For more information about the Streamable HTTP transport, see [Streamable HTTP](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports) on the Model Context Protocol website. Follow the protocol version negotiated during initialization.

Every SSE frame is an `event: message` frame that carries one JSON-RPC message. The server delivers streaming content as `notifications/progress` notifications, which it sends only when the request supplies a progress token at `params._meta.progressToken`. Without a token, the stream carries only the final JSON-RPC response. Partner Central event metadata appears under `params._meta`: `eventType`, `sessionId`, `timestamp`, and `contentBlock`.

The following table lists the `_meta.eventType` values that the server emits.


| `_meta.eventType` | Description | 
| --- | --- | 
| stream\_start | Stream connection established | 
| assistant-response.start | Agent has begun generating a response | 
| assistant-response.delta | Incremental text chunk of the agent's response | 
| assistant-response.completed | Agent has finished generating the response | 
| server-tool-use | Agent is invoking an internal tool (read operation) | 
| server-tool-response | Result of an internal tool invocation | 
| tool\_approval\_request | Agent is requesting human approval for a write operation | 
| stream\_end | Carried in the final response's result.\_meta rather than a progress notification. Marks the end of the stream. | 

## Next steps
<a name="mcp-config-next-steps"></a>
+ [**Tools Reference**](https://docs.aws.amazon.com/partner-central/latest/APIReference/mcp-tools-reference.html) — Detailed documentation for `sendMessage` and `getSession` tools