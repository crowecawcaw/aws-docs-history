

The AWS Partner Central API Reference was restructured. For more information about the supported API operations, see the [AWS Partner Central API Reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/Welcome.html).

# Connecting social accounts

Connect a social account so that the service can publish your campaign's social posts on your behalf. The service holds no social access tokens: you authorize an account on the platform, and the service keeps a connection that records that authorization. You can hold several connections on one platform, one per account, and on Facebook one per Page.

## Authorizing a social account
<a name="authorizing-a-social-account"></a>

Authorize an account to create or renew a connection. Use the `CreateSocialConnectionAuthorizationUrl` API action with the `Catalog` and a `Platform` of `FACEBOOK`, `LINKEDIN`, or `X`. The response returns a single-use `AuthorizationUrl`.

Open the URL and consent on the platform, then poll `ListSocialConnections` for the result. Consenting with an account that is already connected re-authorizes that connection and keeps its ID; consenting with another account adds a connection. On Facebook, select a Page, because Facebook posts go to a Page. The operation takes no idempotency token, because each call mints a fresh single-use URL.

The following JSON request body starts authorization for LinkedIn:

```json
{
    "Catalog": "AWS",
    "Platform": "LINKEDIN"
}
```

## Listing social connections
<a name="listing-social-connections"></a>

List your social connections to see what you have connected and whether each one works. Use the `ListSocialConnections` API action. Set `Platform` to restrict the results to one platform.

Each summary carries the connection's `Id`, `Platform`, `PageName`, `AccountName`, and its `Status`:
+ **`AUTHORIZED`** — the connection can publish.
+ **`EXPIRED`** — the authorization no longer works. Re-authorize the same account to keep the connection and its ID.
+ **`PAGE_REQUIRED`** — a Facebook connection has no Page selected. Reconnect Facebook and select a Page.

The following JSON shows the response for one authorized LinkedIn connection:

```json
{
    "Items": [
        {
            "Id": "sc-1a2b3c4d5e",
            "Platform": "LINKEDIN",
            "Status": "AUTHORIZED",
            "AccountName": "Example Partner",
            "ConnectedAt": 1764547200
        }
    ]
}
```

## Deleting a social connection
<a name="deleting-a-social-connection"></a>

Delete a connection to revoke the service's access to one social account. Use the `DeleteSocialConnection` API action with the connection's identifier. It removes only that connection and leaves other connections on the same platform untouched. The operation is idempotent: deleting an unknown or already-deleted connection succeeds.