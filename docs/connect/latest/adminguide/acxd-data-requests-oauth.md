

# OAuth implementation

Use an *OAuth* implementation when a data request must obtain an OAuth 2.0 access token before it calls a protected API. An OAuth data request uses the client credentials grant to exchange a client ID and client secret for an access token at a token endpoint. You then associate the OAuth data request with an External or MCP data request, which sends the token as its credential.

When you configure an OAuth implementation, provide details such as:
+ **Grant type** — Locked to **Client credentials**. You cannot change the grant type.
+ **Token endpoint URL** — The HTTPS URL of the authorization server's token endpoint.
+ **Client ID** — The client identifier issued by the authorization server.
+ **Client secret** — The client secret, entered as a secret reference. Choose **Enter secret reference** and select the secret. You never enter the secret value directly.
+ **Scopes (optional)** — A space-separated list of scopes to request, for example `read:orders write:orders`. You can insert dynamic `{placeholder}` values. Placeholders are restricted to context variables and secrets.
+ **Client authentication method** — How the client credentials are presented to the token endpoint. Choose **Basic authentication header** or **Request body**.

For an *OAuth* data request, the response model is read-only. The response schema for OAuth 2.0 data requests follows the OAuth 2.0 token response format and cannot be edited. You cannot change these fields in agentic CX designer. The only setting you can edit is each field's sensitivity. For more information about sensitive fields, see [Sensitive fields](acxd-data-requests.md#acxd-data-requests-sensitive).

The response comes from the OAuth 2.0 token endpoint. It contains the access token and its expiry, cached and reused across calls to this data request. The response contains the following fields.


| Field | Description | 
| --- | --- | 
| `access_token` (sensitive) | The credential used to call the protected API. Sent automatically as Authorization: Bearer <access\_token> on each data request. Treat as a secret; may be an opaque string or a JWT. | 
| `token_type` | How the access token must be presented to the API. Almost always Bearer. Case-insensitive. | 
| `expires_in` | Number of seconds until the access token stops working, counted from when it was issued. Used to decide whether the cached token can be reused or a new one must be requested. | 
| `scope` | Space-separated list of permissions the authorization server actually granted. May be narrower than the scopes requested. Absent when it matches the request exactly. | 

You can reference the OAuth response fields in later nodes through the `{` picker, like any other data-request field.

To send an OAuth 2.0 access token with an External or MCP data request, associate it with an OAuth data request. In the External or MCP data request, turn on the **Authentication token** option, then select an OAuth data request. The picker lists only **OAuth data request** entries. When you associate an OAuth data request, Connect Customer attaches its access token automatically as the request's **Authorization** (Bearer) credential. If you also set an Authorization header manually, the managed token overrides it.

The **Authentication token** option shows the help text "Authenticates this data request with OAuth 2.0. The access token comes from a linked OAuth 2.0 data request and is sent as a Bearer header. If a valid token is already available, it is reused; otherwise the linked request runs first to obtain one."

The OAuth data request picker shows the help text "Select the OAuth data request that provides the access token for this request. If a valid token was already obtained earlier in the conversation, it is reused; otherwise a new one is requested automatically."

The following limits apply to an *OAuth* data request.


| Field | Constraint | 
| --- | --- | 
| **Token endpoint URL** | 1 to 2048 characters. Must be an HTTPS URL. | 
| **Client ID** | 1 to 2048 characters. | 
| **Client secret** | 1 to 4096 characters. Must be a secret reference. | 
| **Scopes** | 0 to 2048 characters. | 

**Note**  
The client secret is stored as a secret reference and is never entered or stored in plaintext. The client secret is never returned to the browser. The access token is treated as a secret and is redacted in logs.