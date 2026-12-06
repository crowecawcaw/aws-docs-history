

# Infrastructure security in AWS Marketplace Storefront

You use AWS Marketplace Storefront in a web browser and through its API. Allow HTTPS on port 443 to the console, and to `*.storefront.marketplace.aws.com`, the domain that serves storefronts. For more information about ports and domains, see [Getting started](getting-started-storefront.md).

A live storefront is a website at its own web address. Storefront Admins decide what guests can see and do, and which actions need sign-in. They also decide how to approve access requests. For more information about permissions and groups, see [Buyer permissions reference](buyer-permissions-reference.md) and [Storefront groups and auto-approval](storefronts-governance.md#groups-and-auto-approval).

If you run a webhook endpoint, it gets calls from AWS Marketplace Storefront. Check the signature of each call before you trust it. For more information about webhook signatures, see [Verifying webhook signatures](webhook-signatures.md).