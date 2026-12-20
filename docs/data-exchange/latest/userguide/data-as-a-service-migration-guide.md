

# AWS Data Exchange to Data as a Service migration guide

**Important**  
End of support notice: On February 28, 2028, AWS will end support for AWS Data Exchange. AWS Data Exchange will not accept new subscribers after January 15, 2027. Existing customers can continue to use AWS Data Exchange until February 28, 2028. After that date, you will no longer be able to access AWS Data Exchange resources. AWS recommends [Data as a Service (DaaS) on AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/userguide/daas-products.html) as an alternative. For more information, see [AWS Data Exchange end of support](https://docs.aws.amazon.com/data-exchange/latest/userguide/data-exchange-end-of-support.html).

The purpose of this guide is to provide current AWS Data Exchange (ADX) sellers guidance to migrate their workloads from ADX to Data as a Service (DaaS) on AWS Marketplace. In this guide we introduce DaaS, describe the key differences between ADX and DaaS, and provide guidance for each ADX delivery method.

**Who this is for.** Sellers who publish ADX data products today and want to keep serving their subscribers on AWS Marketplace. Where a step matters to subscribers, we say so.

## What is Data as a Service?
<a name="deos-what-is-daas"></a>

Data as a Service (DaaS) is a way to sell data and content on AWS Marketplace while you host and deliver it yourself.
+ **Commercial rails.** AWS Marketplace handles listing, discovery, contracts, private offers, invoicing, and disbursement. Pricing options are contract, pay as you go, and contract with consumption. Marketplace applies data tax treatment to DaaS products.
+ **Seller-defined and managed delivery.** You decide how data reaches the buyer: an API, files, an S3 location, a warehouse share, or a portal. Marketplace does not copy, proxy, or store your data.
+ **A seller-managed registration portal or mechanism.** DaaS presumes you have a place that ties an AWS customer's Marketplace entitlement to an account in your own environment.

### How a DaaS subscription works
<a name="deos-how-subscription-works"></a>

![Sequence diagram: Buyer, AWS Marketplace, your registration page, and data service exchange token, entitlements, and access](https://docs.aws.amazon.com/data-exchange/latest/userguide/images/daas-subscription.png)


The diagram shows the order of events. The buyer subscribes on AWS Marketplace. Marketplace redirects the buyer to your registration page with a one-time token. Your page calls `ResolveCustomer` and `GetEntitlements` to confirm the customer and what they bought. Your page then creates or updates the buyer's access in your data service. The buyer reads data from your service. For usage-priced products, your service sends `BatchMeterUsage` to Marketplace. Marketplace sends entitlement change events for renewals, upgrades, and cancellations.

Marketplace tells you who bought what. You decide what that buyer can reach, and you report usage if you price on consumption.

## What are the key differences between ADX and DaaS?
<a name="deos-key-differences"></a>

On ADX, AWS Data Exchange sits between you and the subscriber. It copies or proxies the data, creates the entitlement, and revokes access when a subscription ends. In return, you repackage your data to fit ADX: data sets, revisions, and delivery-specific setup such as S3 bucket policies or an API Gateway with IAM auth. DaaS removes that repackaging. You deliver through your existing API, files, or warehouse shares, and you own entitlement and access instead.


| Aspect | ADX | DaaS | 
| --- | --- | --- | 
| Delivery | ADX delivers through its own mechanism (S3 copy, access point, API proxy, datashare) | You deliver, using any mechanism you choose | 
| Who manages subscribers | ADX creates and revokes entitlements | You map each Marketplace customer to an account in your system and revoke when the agreement ends | 
| Listing build | Data set, revision, assets, then the publish wizard | Product, offer, and a registration URL in Partner Central | 
| Pricing | Fixed-duration subscriptions; per-request metered costs on API products | Contract, pay as you go, or contract with consumption | 
| Usage reporting | ADX meters API calls for you | You meter and report usage with BatchMeterUsage | 
| API constraints | Public API Gateway REST API, IAM authentication with SigV4, synchronous requests, 29-second timeout | Your API, your authentication, your protocols (including streaming) | 
| Terms | ADX data subscription agreement, custom terms | Your license terms, or Marketplace standard contract terms | 
| Buyer vetting | Optional subscription verification | Sellers follow the DaaS publishing requirements and all applicable laws | 
| Fees | 3% on public and self-service offers. Private offers: 3% under $1M, 2% from $1M to $10M, 1.5% above $10M | Same as ADX | 

## Before you start: four things to decide for any delivery method
<a name="deos-before-you-start"></a>

1. **User management.** DaaS gives you the buyer's AWS account ID and a customer identifier. You decide how those become users, API keys, or access grants in your system. If you already run a customer portal, most sellers extend it in one of two ways. The first adds a Marketplace sign-up path: your registration URL receives the `x-amzn-marketplace-token`, calls `ResolveCustomer`, and creates a new account tied to the buyer's AWS account ID and customer identifier. The second links to an existing account: the buyer signs in to your portal, and you attach the Marketplace customer identifier to their existing record, which fits buyers who already have a direct contract with you. In both cases, map the entitlement dimension the buyer purchased to a plan or tier your provisioning system already understands, then issue API keys or grants as you do today. If you do not run a portal, a small registration page that does the first of these is enough to start.

1. **Lifecycle management.** ADX ended access automatically. You now have to act on renewals, upgrades, and cancellations by listening to Marketplace entitlement events and updating access. Skipping this means buyers keep access after they stop paying.

1. **Pricing model.** The model you choose decides which Marketplace APIs you integrate with. Contract pricing needs `ResolveCustomer`, `GetEntitlements`, and entitlement events. Pay as you go and contract with consumption also need `BatchMeterUsage`.

1. **Existing customers.** Your ADX subscribers already have access. Plan how you move them (see [Moving your existing subscribers](#deos-moving-subscribers)) so none lose service.

## How to migrate from ADX delivery methods to DaaS?
<a name="deos-how-to-migrate"></a>

Find your ADX delivery method below. Each section follows the same pattern: what you do on ADX today, what changes, a reference architecture, and the steps to migrate.


| If you publish on ADX as | Go to | 
| --- | --- | 
| Files (S3 objects) | [S3 files](#deos-s3-files) | 
| Amazon S3 data access | [S3 data access](#deos-s3-data-access) | 
| Amazon API Gateway API | [API Gateway](#deos-api-gateway) | 
| Amazon Redshift datashare | [Amazon Redshift](#deos-amazon-redshift) | 
| AWS Lake Formation (preview) | [AWS Lake Formation](#deos-lake-formation) | 

### S3 files
<a name="deos-s3-files"></a>

Flat files that subscribers can export into their own Amazon S3 buckets or download locally.

**On ADX today.** You create a data set, add a revision, import files, and finalize. ADX stores a copy of the revision. Subscribers export revisions to their own buckets or download them, and can automate export of new revisions.

**What changes.** There is no ADX-held copy and no export job. You choose how subscribers get files, and you tell them when new files arrive.

**Choose a delivery pattern**


| Pattern | How it works | Best when | 
| --- | --- | --- | 
| Signed URL from your portal | The buyer signs in to your user management portal, which issues short-lived signed Amazon S3 URLs for the files they are entitled to | You want the simplest path, or buyers download manually | 
| Cross-account read access | You grant the buyer's AWS account read access to a prefix (bucket policy or an S3 access point), and they copy files into their own bucket | Buyers automate ingestion and already work in AWS | 
| Push to the buyer's bucket | Your pipeline writes to a bucket the buyer owns | You need delivery on your schedule. The buyer must grant you write access, which IAM temporary delegation can set up (see [IAM temporary delegation](#deos-iam-temporary-delegation)) | 

**Reference architecture: signed URLs**

![Flow diagram: Buyer subscribes through AWS Marketplace and a registration page, then downloads signed Amazon S3 URLs](https://docs.aws.amazon.com/data-exchange/latest/userguide/images/signed-url.png)


**Steps**

1. Build or extend a registration page that accepts the Marketplace token and calls `ResolveCustomer` and `GetEntitlements`.

1. Store the customer identifier, AWS account ID, and entitlement in a customer table. Add the buyer to your user management system.

1. Generate signed URLs only for entitled files, with short expiry. The expiry limit depends on the credentials that sign the URL.

1. Subscribe to entitlement change events. On cancellation or lapse, remove the buyer's access.

1. Tell buyers when you publish new files (email, webhook, or an SNS topic they can subscribe to). ADX did this through revisions. You now own it.

### S3 data access
<a name="deos-s3-data-access"></a>

In-place access to data stored directly in the provider's Amazon S3 buckets without copying the files.

**On ADX today.** You configure your bucket (ACLs disabled, a bucket policy that trusts ADX access points, and KMS grants if you use customer managed keys) and choose up to five locations. When a customer subscribes, ADX creates an access point for them and removes it when the subscription ends. Requester Pays is recommended.

**What changes.** ADX no longer creates or removes access points. You grant and revoke each buyer's access.

**Reference architecture**

![Flow diagram: AWS Marketplace events drive your registration service to grant buyer Amazon S3 access point and AWS KMS key](https://docs.aws.amazon.com/data-exchange/latest/userguide/images/s3-data-access.png)


**Steps**

1. Keep your bucket layout. Consider one access point per buyer, so you can revoke without touching other buyers.

1. In your registration service, take the buyer's AWS account ID from `ResolveCustomer` and grant that account `s3:GetObject` and `s3:ListBucket` on the access point.

1. If you encrypt with KMS customer managed keys, grant the buyer's account decrypt access through the key policy or a grant. This replaces the grants ADX created for you.

1. Keep Requester Pays on so request and transfer costs stay with the buyer.

1. Give the buyer the access point alias to use in place of a bucket name.

1. On cancellation or lapse, remove the buyer from the access point policy.

**Helping buyers cut over.** Your subscribers have been reading through ADX access points. They need to repoint their systems to your access point. [IAM temporary delegation](#deos-iam-temporary-delegation) can let you configure the buyer's side with their approval (see below).

### API Gateway
<a name="deos-api-gateway"></a>

Data accessed in real time via managed API endpoints proxied through Amazon API Gateway.

**On ADX today.** You publish a public API Gateway REST API that trusts the ADX service principal with SigV4 and IAM authorization. ADX proxies subscriber calls to it and can meter per-request costs. Private APIs, Cognito, no-auth, and Lambda authorizers are not supported. Requests are synchronous, with API Gateway's 29-second limit.

**What changes**
+ Buyers call your endpoint directly. ADX is no longer in the path.
+ You choose authentication. Use API keys, OAuth 2.0 client credentials, or JWTs issued at registration. You can keep API Gateway or move to any gateway or load balancer.
+ No more protocol limits. Long-running requests, WebSockets, and server-sent events are possible.
+ You meter. ADX counted calls for you. Now you count them per buyer and send usage to Marketplace.

**Reference architecture**

![Flow diagram: registration page issues buyer credentials; buyer calls your API gateway, which validates and meters usage](https://docs.aws.amazon.com/data-exchange/latest/userguide/images/api-gateway.png)


**Steps**

1. Choose a credential model and build the registration page. Return credentials to the buyer once, after `ResolveCustomer` succeeds.

1. Map each entitlement to what the buyer can do: which endpoints, what rate limits, which tier.

1. Count billable requests per customer and dimension. Aggregate to the hour and send them with `BatchMeterUsage`. Marketplace accepts one record per customer, dimension, and hour, up to 25 records per call. Submit within 24 hours of usage and ideally hourly. Design the aggregator to retry safely, because identical requests are idempotent.

1. Align your dimensions to your offer. ADX metered costs become usage dimensions (pay as you go), or a contract with consumption if you want a committed amount.

1. Keep your current API Gateway if you like, but replace the ADX resource policy and SigV4 requirement with your own authorizer.

1. Run your existing ADX endpoint and the new credentialed endpoint in parallel while buyers cut over.

### Amazon Redshift
<a name="deos-amazon-redshift"></a>

Datashares that grant read-only access to provider tables, views, and schemas directly inside Amazon Redshift.

**On ADX today.** You maintain a datashare. ADX grants access based on subscription state, and you cannot add or remove consumers yourself. Provider and consumer clusters must be RA3 or RG node types and both must be encrypted. The datashare cannot be dropped without breaching the product terms.

**What changes.** You deliver the datashare yourself, using native Amazon Redshift data sharing. You authorize the buyer's AWS account, and the buyer associates the share with their cluster or workgroup. You can add and remove consumers when you choose.

**What stays the same.** Cross-account data sharing still requires an RA3 or RG provisioned cluster, or a Redshift Serverless workgroup, and both producer and consumer must be encrypted. If your buyers could not consume your ADX datashare for these reasons, they will hit the same limits in DaaS.

**Reference architecture**

![Flow diagram: registration page authorizes your Amazon Redshift datashare to a buyer account, then buyer creates a database](https://docs.aws.amazon.com/data-exchange/latest/userguide/images/redshift-datashare.png)


**Steps**

1. Keep the data in your producer cluster or workgroup. Make sure it is encrypted, and on RA3, RG, or Serverless.

1. Create or keep a datashare containing the schemas, tables, and views the buyer should see.

1. In your registration service, take the buyer's AWS account ID from `ResolveCustomer` and authorize the datashare to that account. Ask the buyer for their region if it differs from yours. Cross-Region sharing is supported, and the consumer pays cross-Region transfer.

1. Instruct the buyer to associate the datashare with their cluster or workgroup and create a database from it.

1. Use separate datashares or views if you sell tiers of data.

1. On cancellation or lapse, deauthorize the buyer's account.

1. If you need a warehouse-neutral option, you can also serve the same data through your API or an S3 access point pattern.

### AWS Lake Formation
<a name="deos-lake-formation"></a>

Granular data permissions managed through AWS Lake Formation.

The AWS Lake Formation delivery method was in preview and never reached general availability. We are closing the preview. If you have a Lake Formation preview product, consider the [S3 data access](#deos-s3-data-access) and [Amazon Redshift](#deos-amazon-redshift) patterns above, which are the closest replacements.

## Moving your existing subscribers
<a name="deos-moving-subscribers"></a>

**Recommended order**

1. **Build and test the integration first.** Create your DaaS product, registration page, and delivery mechanism. Test with an internal account.

1. **Move customers technically before commercially.** Give each existing customer access through the new delivery path while their ADX subscription is still active. Both paths can run in parallel. Customers who run your data in their own applications need a working path before any contract changes.

1. **Move the contract.** Create a private offer on the DaaS product for each customer, matching or replacing their ADX terms. A $0 private offer can unblock a customer who already has technical access while the commercial terms are finalized.

1. **Retire the ADX path** for each customer after cutover.

## IAM temporary delegation
<a name="deos-iam-temporary-delegation"></a>

Some migrations need you to change something inside the buyer's AWS account, such as creating a role or policy so their systems can read from your S3 location instead of an ADX access point. IAM temporary delegation lets you request time-limited, scoped access to the buyer's account. The buyer reviews and approves the request in the AWS console. Access is short-lived and logged.

To request temporary IAM delegation, open the [Support page in the AWS Partner Central console](https://us-east-1.console.aws.amazon.com/partnercentral/support), choose Get support, and describe your request (e.g., “I am an ADX seller who is helping customers migrate to my Data as a Service offering and need IAM temporary delegation to support their transition”). Include relevant product IDs, if possible. If the chat cannot resolve your question, it fills in a support case for the AWS Marketplace Managed Catalog Operations (MCO) team, which you review and submit. If you use an AWS managed policy for AWS Marketplace or AWS Partner Central, you already have the permissions to open a case. If you use a customer managed policy (one your organization created), or cannot open a case, see [Required permissions in Getting support for AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/userguide/getting-support.html). If you work with an AWS account team, you can also contact them.

## Frequently asked questions
<a name="deos-faq"></a>

**Do I need to build an integration before I can list?**

To serve customers on their own, yes: a registration URL that handles the Marketplace token. Effort ranges from a few days to a few weeks, depending on your user-management systems. If you onboard a small number of customers by hand, the registration page can be as simple as a form that records the token and notifies your team.

**What happens to my ADX subscribers automatically?**

Nothing moves automatically. You create the DaaS product and offers, and onboard each customer.

**What do I pay?**

3% on public and self-service offers. Private offers: 3% under $1M, 2% from $1M to $10M, and 1.5% above $10M.

**Can I sell on a contract, pay as you go, and contract with consumption?**

Yes. These are the pricing models DaaS supports. Your choice decides which Marketplace APIs you integrate with.

**Can I keep using S3, Redshift, and API Gateway?**

Yes. Use them to deliver data if you wish. They are your delivery mechanisms now, not ADX's.

**I used ADX subscription verification to vet buyers. What replaces it?**

DaaS does not include a buyer verification step. As the seller, you are responsible for following the DaaS product listing requirements and for complying with all applicable laws, including any checks you need to perform on buyers. For the full requirements, see [DaaS publishing requirements](https://docs.aws.amazon.com/marketplace/latest/userguide/daas-publishing-requirements.html).

**Does DaaS support listings that are not transactable?**

Yes. You can create a free DaaS product. You can also create a listing can be used to pass leads to you, and can still support private offers. However, you must be an APN Customer Engagements (ACE) eligible partner to set up leads-only listings that do not display a public price. To learn about ACE eligibility requirements and how to enroll, see the [APN Customer Engagements (ACE) Program](https://aws.amazon.com/partners/programs/ace/) page.

**Who do I contact?**

Open the [Support page in the AWS Partner Central console](https://us-east-1.console.aws.amazon.com/partnercentral/support), choose Get support, and describe your question in the support chat, including any product or offer IDs. If the chat cannot resolve your question, it fills in a support case for the AWS Marketplace Managed Catalog Operations (MCO) team, which you review and submit. If you use an AWS managed policy for AWS Marketplace or AWS Partner Central, you already have the permissions to open a case. If you use a customer managed policy (one your organization created), or cannot open a case, see [Required permissions in Getting support for AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/userguide/getting-support.html). If you work with an AWS account team, you can also contact them.