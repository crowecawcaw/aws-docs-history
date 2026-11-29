

# Sign-In with OAuth 2.0

## OAuth overview
<a name="oauth-sign-in-overview-intro"></a>

With AWS Sign-In industry-standard OAuth 2.0 support, agents and applications can access supported AWS services using OAuth authorization.

OAuth integrates with your existing AWS identities and authorization model. Applications obtain short-lived OAuth tokens through AWS Sign-In. OAuth tokens work with your existing IAM identities, policies, service control policies (SCPs), resource control policies (RCPs), and other AWS authorization controls. OAuth introduces a standards-based authorization model without changing how access to AWS resources is governed.

With AWS Sign-In, you can authorize applications interactively, programmatically, or through enterprise-managed authorization controlled by your organization's existing identity provider policies. For more information, see [Authorization models](#oauth-sign-in-authorization-models).

## Supported capabilities
<a name="oauth-sign-in-capabilities"></a>

AWS Sign-In provides the following OAuth capabilities.


| Capability | Description | 
| --- | --- | 
| [Interactive authorization](#oauth-sign-in-interactive) | Browser-based OAuth authorization for users. | 
| [Non-interactive authorization](#oauth-sign-in-non-interactive) | OAuth authorization for agents and applications using existing AWS credentials without requiring a browser. | 
| [Token management](aws-mcp-server.md#aws-mcp-server-token-management) | Issue and introspect access and refresh tokens, and revoke refresh tokens. | 
| [Dynamic client registration](https://docs.aws.amazon.com/signin/latest/APIReference/API_dataplane-signin_CreateOAuth2PublicClient.html) | Register approved OAuth-compatible applications with AWS Sign-In. | 
| [IAM integration](https://docs.aws.amazon.com/service-authorization/latest/reference/list_signin.html) | Govern OAuth authorization using IAM permissions, resources, and condition keys. | 
| [CloudTrail integration](aws-mcp-server.md#aws-mcp-server-monitoring) | Audit OAuth authorization and token lifecycle events using AWS CloudTrail. | 

## How OAuth works
<a name="oauth-sign-in-how-it-works"></a>

OAuth authorization in AWS Sign-In follows the OAuth 2.0 standard.

1. An agent or application requests authorization to access a supported AWS service.

1. AWS Sign-In authenticates the user.

1. AWS Sign-In issues OAuth tokens that authorize the application to access the requested AWS service on behalf of the user.

1. The AWS service evaluates every request using the existing AWS authorization model, including IAM policies, service control policies (SCPs), resource control policies (RCPs), permission boundaries, and other applicable controls.

OAuth tokens authorize an application to access a supported AWS service. They do not grant additional AWS permissions. Applications can perform only the actions already permitted by the authenticated IAM identity.

## Authorization models
<a name="oauth-sign-in-authorization-models"></a>

AWS Sign-In supports two OAuth authorization models.

### Interactive authorization
<a name="oauth-sign-in-interactive"></a>

Interactive authorization is intended for developers using browser-based authentication.

AWS Sign-In enforces the OAuth 2.1 Authorization Code Grant with Proof Key for Code Exchange (PKCE). When an application requires authorization, it redirects the user to AWS Sign-In, where the user authenticates, reviews the authorization request, and grants consent.

After successful authorization, AWS Sign-In issues:
+ **Access tokens** – Short-lived OAuth tokens (up to one hour) that authorize applications to access supported AWS services.
+ **Refresh tokens** – Used to obtain new access tokens without requiring the user to authenticate again. AWS Sign-In automatically manages token refresh for authorized applications.

Interactive authorization supports:
+ IAM users
+ AWS account root users
+ IAM Identity Center users
+ SAML and Custom Identity broker users

For a walkthrough of connecting an agent using interactive authorization, see [AWS MCP Server](aws-mcp-server.md).

### Non-interactive authorization
<a name="oauth-sign-in-non-interactive"></a>

Non-interactive authorization is intended for agents and applications that either possess AWS credentials or identity provider issued JSON Web Tokens (JWTs) and cannot perform browser-based authentication.

#### Possessing AWS credentials
<a name="oauth-sign-in-non-interactive-aws-credentials"></a>

AWS Sign-In implements the OAuth 2.0 Client Credentials Grant using AWS Signature Version 4 (SigV4) credentials instead of a static OAuth client secret. Applications authenticate to the AWS Sign-In token endpoint using existing AWS credentials and receive a short-lived OAuth access token that can be used to access supported AWS services.

The client credentials grant issues only access tokens (no refresh tokens). Request a new access token when the current token expires.

For a walkthrough of connecting an application using non-interactive authorization, see [AWS MCP Server](aws-mcp-server.md).

#### Possessing identity provider issued JWTs
<a name="oauth-sign-in-non-interactive-jwt"></a>

AWS Sign-In implements the OAuth 2.0 Token Exchange Grant ([RFC 8693](https://datatracker.ietf.org/doc/html/rfc8693)). Applications present an end user's JSON Web Token (JWT) to the AWS Sign-In token endpoint and receive a short-lived OAuth access token that can be used to access supported AWS services.

The token exchange grant issues only access tokens (no refresh tokens). Request a new access token when the current token expires.

For a walkthrough of connecting an external integration partner using token exchange, see [Configure OAuth access to AWS Glue Iceberg REST Catalog](configure-oauth-glue-iceberg-rest.md).

#### Enterprise-managed authorization
<a name="oauth-sign-in-non-interactive-ema"></a>

With enterprise-managed authorization (EMA), organizations can authorize AI agents and applications through their existing enterprise identity providers, such as Okta, without requiring additional interactive authorization. EMA uses the Identity Assertion JSON Web Token (JWT) Authorization Grant (ID-JAG) so enterprise identity providers can evaluate access policies and issue short-lived, signed assertions for approved applications and resources.

Applications exchange these assertions at the AWS Sign-In OAuth token endpoint for short-lived OAuth access tokens associated with IAM roles. Enterprise identity provider policies control which applications can request access, while IAM permissions govern the AWS operations those applications can perform.

For setup steps for the identity provider and for each agent, see [Enterprise-managed authorization](enterprise-managed-authorization.md).

## Sign-in session management
<a name="oauth-sign-in-session-mgmt-intro"></a>

A sign-in session represents how long a principal remains authenticated through AWS Sign-In before needing to authenticate again. You can configure its duration on an IAM role or IAM user, up to 90 days.

During a sign-in session, AWS Sign-In issues short-lived OAuth access tokens (up to one hour) and automatically refreshes them using a rotating refresh token. Configuring a longer sign-in session does not create long-lived AWS credentials.

Sign-in session duration is supported for the AWS CLI, the AWS Model Context Protocol (MCP) Server, and other OAuth-enabled applications. It does not apply to AWS Management Console sessions, which continue to follow their existing session duration limits.

For more information, see [Sign-in session management](oauth-sign-in-session-management.md).

## Security model
<a name="oauth-sign-in-security-model"></a>

OAuth authorization integrates with the existing AWS security model. AWS Sign-In extends this authorization model with OAuth-specific capabilities, including:
+ IAM actions for OAuth authorization and token management. See [Actions, resources, and condition keys for AWS Sign-In](https://docs.aws.amazon.com/service-authorization/latest/reference/list_signin.html).
+ OAuth authorization grant resources. See [Actions, resources, and condition keys for AWS Sign-In](https://docs.aws.amazon.com/service-authorization/latest/reference/list_signin.html).
+ OAuth-specific IAM condition keys. See [OAuth condition keys](reference-signin-condition-keys.md#reference-signin-condition-keys-oauth).
+ Token [introspection](https://docs.aws.amazon.com/signin/latest/APIReference/API_dataplane-signin_IntrospectOAuth2TokenWithIAM.html) and [revocation](https://docs.aws.amazon.com/signin/latest/APIReference/API_dataplane-signin_RevokeOAuth2TokenWithIAM.html) APIs.
+ AWS CloudTrail auditing for OAuth authorization and token lifecycle events. See [Monitoring OAuth activity](aws-mcp-server.md#aws-mcp-server-monitoring).
+ Required PKCE (Proof Key for Code Exchange) with OAuth 2.1 for interactive authorization flows.
+ Single-use authorization codes and rotating single-use refresh tokens to prevent replay attacks.
+ VPCE support for OAuth APIs. See [AWS PrivateLink](oauth-privatelink.md).
+ Support trusted redirect URIs in DCR.
+ Support for external JWT identities through RFC 8693 token exchange, validated by AWS Sign-In against a customer-registered IAM identity provider and role trust policy.

These capabilities allow administrators to govern OAuth authorization using the same IAM authorization model they already use across AWS.

## OAuth endpoints
<a name="oauth-sign-in-endpoints"></a>

AWS Sign-In provides the following OAuth endpoints.


| Endpoint | Path | Description | 
| --- | --- | --- | 
| Authorization | /v1/authorize | Initiates the interactive authorization flow. | 
| Token | /v1/token | Exchanges authorization codes, refresh tokens, client credentials, or JWTs for OAuth tokens. | 
| Introspection | /v1/introspect | Returns metadata about an OAuth token. | 
| Revocation | /v1/revoke | Revokes a refresh token. | 
| Dynamic Client Registration | /v1/register | Registers approved OAuth clients with AWS Sign-In. Only allowlisted redirect URIs are accepted. | 

Use this regional endpoint for the OAuth flow at `https://{region}.oauth.signin.aws`. For a list of possible region values, see the Region column in [AWS Sign-In endpoints](https://docs.aws.amazon.com/general/latest/gr/signin-service.html).

## Related topics
<a name="oauth-sign-in-related"></a>
+ [AWS MCP Server](aws-mcp-server.md)
+ [Enterprise-managed authorization](enterprise-managed-authorization.md)
+ [OAuth condition keys](reference-signin-condition-keys.md#reference-signin-condition-keys-oauth)
+ [AWS Sign-In API Reference](https://docs.aws.amazon.com/signin/latest/APIReference/API_Operations.html)
+ [Actions, resources, and condition keys for AWS Sign-In](https://docs.aws.amazon.com/service-authorization/latest/reference/list_signin.html)