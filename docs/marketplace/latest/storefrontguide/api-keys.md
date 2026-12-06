

# Managing API keys

With API keys, your automations can call the AWS Marketplace Storefront API with access that you choose. Each key has a Client ID and a client secret that your integration exchanges for access tokens. Organization Owners and Admins manage API keys.

Legacy API keys no longer work. If an integration still uses one, create an API key and update the integration.

## To create an API key
<a name="api-keys-create-api-key"></a>

1. In the top-right corner, choose your profile avatar, choose **Organization Settings**, and then choose the **API keys** tab.

1. Choose **Create API key**.

1. Enter a **Key name**, for example *Production reporting*. Use letters, numbers, spaces, and common punctuation.

1. For **Expires**, choose **In 30 days**, **In 90 days** (the default), **In 180 days**, or **In 365 days**.

1. Choose what the key can use. For each resource type, choose **Read** or **Read and write**, and then choose the scope. The scope is all resources of that type in the organization, or only the resources that you select. Read and write includes Read. Each type is separate. Access to an account doesn't include its listings, private offers, or agreements.

1. Choose **Review**, and then create the key.

1. Save the **Client ID**, client secret, token endpoint, and audience. The page doesn't show the secret, the token endpoint, or the audience again.

## Resource types
<a name="api-keys-resource-types"></a>


| Resource type | What the key can do | 
| --- | --- | 
| Accounts | Read, or read and change, account settings such as goals. | 
| Storefronts | Read, or read and change, storefront settings and content. Storefront listing uploads need access to all listings. | 
| Listings | Read, or read, change, and delete listings. | 
| Private offers | Read, or read, change, and delete private offers. | 
| Agreements | Read agreements. Read and write also changes their metadata. | 
| Connectors | Read, or read and change, connectors of supported applications: ServiceNow, HubSpot, AWS Partner Customer Engagement (ACE), Coupa, Ariba, and Jaggaer. | 

Access to selected resources reaches only those resources by ID. It can't list the organization or an account. Permission changes can take up to 2 minutes to apply.

## To rotate, revoke, or delete a key
<a name="api-keys-rotate-revoke-delete-key"></a>

Choose a key on the **Active and expiring** tab, and then choose an action:
+ **Rotate** gives the key a new client secret, shown once. The Client ID and access stay the same. The expiry restarts today for the same number of days. The old secret stops working within seconds, so update your integration right away. Access tokens already issued keep working until they expire.
+ **Edit** changes the key's access.
+ **Revoke** stops the key right away. Revoking is permanent. The key moves to **All keys and history**, with its activity.
+ **Delete** removes the key from the list and its activity. You can't undo it.

An expired or revoked key no longer works. Create a new key to restore access.

## Related topics
<a name="api-keys-related"></a>
+ [Organizations](organizations-storefront.md)
+ [Verifying webhook signatures](webhook-signatures.md)