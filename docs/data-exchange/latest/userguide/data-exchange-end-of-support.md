

# AWS Data Exchange end of support

**Important**  
End of support notice: On February 28, 2028, AWS will end support for AWS Data Exchange. AWS Data Exchange will not accept new subscribers after January 15, 2027. Existing customers can continue to use AWS Data Exchange until February 28, 2028. After that date, you will no longer be able to access AWS Data Exchange resources. AWS recommends [Data as a Service (DaaS) on AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/userguide/daas-products.html) as an alternative.

## Overview
<a name="eos-overview"></a>

After careful consideration, we decided to end support for AWS Data Exchange, effective February 28, 2028. AWS Data Exchange will no longer accept new subscribers beginning January 15, 2027. If your AWS account published or subscribed to an AWS Data Exchange product before January 15, 2027, you can continue to use AWS Data Exchange features until February 28, 2028. After February 28, 2028, you will no longer be able to use AWS Data Exchange.

We recommend that providers move their data products to Data as a Service (DaaS) on AWS Marketplace. With DaaS, providers choose how data reaches their customers (for example: an API, files, Amazon S3, an Amazon Redshift datashare, or a portal), and AWS Marketplace continues to handle listing, discovery, contracts, private offers, invoicing, and disbursement. Subscribers need to take three steps before February 28, 2028: (1) ask your data providers to move their products to DaaS, (2) subscribe to each provider's new offering on DaaS, and (3) update the systems that read from AWS Data Exchange to use the data delivery method your provider chooses. See [Recommended alternative](#eos-recommended-alternative) for details.

## Service status until February 28, 2028
<a name="eos-service-status"></a>

Until February 28, 2028, existing AWS Data Exchange customers can continue to use the service. During this period, AWS will:

1. Provide security patches and critical bug fixes.

1. Maintain service availability and performance.

1. Continue to offer support through AWS Support channels.

1. Not add new features to the service.

Existing data products, revisions, subscriptions, auto-export jobs, and entitled data continue to work through February 28, 2028.

## Key dates
<a name="eos-key-dates"></a>

The following table lists the milestones for AWS Data Exchange end of support.


| Date | What happens | 
| --- | --- | 
| December 15, 2026 | End of support announced. Data as a Service on AWS Marketplace available. Existing AWS Data Exchange products and subscriptions continue to work. | 
| January 15, 2027 | AWS Data Exchange stops accepting new subscribers. Existing ADX sellers can no longer create new ADX products. Existing ADX customers can continue to accept new agreements with existing ADX seller if the term ends on or before February 28, 2028. | 
| February 28, 2028 | AWS Data Exchange end of support. The console, API, data products, and subscriptions are no longer available. | 

## What happens to your resources after February 28, 2028
<a name="eos-resources"></a>

After February 28, 2028:
+ You will no longer be able to access the AWS Data Exchange console.
+ AWS Data Exchange API operations will no longer be available. Any application, script, or pipeline that calls the AWS Data Exchange API or the `aws dataexchange` AWS CLI commands must be updated before this date. See [What this means for you](#eos-what-this-means).
+ Subscriber entitlements end. AWS Data Exchange will no longer export revisions, proxy API calls, provide Amazon S3 data access through AWS Data Exchange access points, or grant access to AWS Data Exchange datashares in Amazon Redshift.
+ Data sets, revisions, and assets that AWS Data Exchange stores on behalf of providers will no longer be retrievable.

Data that a subscriber has already exported to their own Amazon S3 bucket stays in that bucket. Your right to keep and use that data is governed by the data subscription agreement for the product.

## What this means for you
<a name="eos-what-this-means"></a>

The impact of this change depends on whether you are a provider or a subscriber, and how you deliver or consume data.

**If you are a provider.** You must move each data product you want to keep selling to a new delivery path before February 28, 2028, and move your existing subscribers to it. On AWS Data Exchange, the service copies or proxies your data, creates each subscriber's entitlement, and revokes access when a subscription ends. On DaaS, those tasks move to you. For delivery-method steps, see the [AWS Data Exchange to Data as a Service migration guide](data-as-a-service-migration-guide.md).

**If you are a subscriber.** Your current subscriptions keep working until February 28, 2028. Before that date, take three steps for each data product you use: (1) ask your data provider to move the product to DaaS on AWS Marketplace, (2) subscribe to the provider's new offering on DaaS, and (3) update the systems that read from AWS Data Exchange to use the data delivery method your provider chooses (for example, an API credential, an Amazon S3 access point, or an Amazon Redshift datashare).

**If you declare AWS Data Exchange resources in infrastructure as code or call the AWS Data Exchange API from your own tooling.** Templates, modules, and scripts that create data sets, revisions, assets, jobs, or event actions will fail after end of support. Because one failed resource can block an entire stack or plan, remove these resources before February 28, 2028. See the [AWS Data Exchange to Data as a Service migration guide](data-as-a-service-migration-guide.md).

## Recommended alternative
<a name="eos-recommended-alternative"></a>

The recommended alternative to AWS Data Exchange is Data as a Service (DaaS) on AWS Marketplace.

### Data as a Service on AWS Marketplace
<a name="eos-daas"></a>

**Who it is for:** Data providers and data buyers. Providers list commercial data through self-service listing in AWS Partner Central, deliver it through the method that fits their business (their own APIs, portals, Amazon S3 buckets, managed feeds, or another method), set their own pricing and terms, and reach AWS customers who already have billing relationships with AWS. Buyers, including data science, analytics, and AI teams, subscribe to commercial data and use it in analytics workloads, AI models, and AI agents. Buyers pay through their existing AWS account, with no separate vendor onboarding or procurement process.

Data as a Service lets you sell data and content on AWS Marketplace while you host and deliver it yourself. AWS Marketplace tells you who bought what. You decide what that buyer can reach, and you report usage if you price on consumption.

**Key benefits:**

1. **Delivery you choose.** Deliver through an API, files, an Amazon S3 location, a warehouse share, or a portal. AWS Marketplace does not copy, proxy, or store your data.

1. **No AWS-defined API constraints.** Use your own authentication and protocols, including long-running requests, WebSockets, and server-sent events.

1. **Flexible pricing.** Sell on a contract, pay as you go, or a contract with consumption, through public offers or private offers.

1. **Same marketplace as software and services.** List data products alongside SaaS, AMI, container, and professional services products, with the same contracts, invoicing, and disbursement.

**Learn more:**
+ [Seller Guide: Data as a Service on AWS Marketplace documentation](https://docs.aws.amazon.com/marketplace/latest/userguide/daas-products.html)
+ [Buyer Guide: Data as a Service on AWS Marketplace documentation](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-daas-products.html)
+ [AWS Data Exchange to Data as a Service migration guide](data-as-a-service-migration-guide.md)

### Key differences between AWS Data Exchange and DaaS
<a name="eos-key-differences"></a>


| Aspect | AWS Data Exchange | Data as a Service | 
| --- | --- | --- | 
| Delivery | AWS Data Exchange delivers through its own mechanism (Amazon S3 copy, access point, API proxy, datashare) | Sellers deliver, using any mechanism they choose | 
| Subscriber management | AWS Data Exchange creates and revokes entitlements | Sellers map each AWS Marketplace customer to an account in their system and revoke access when the agreement ends | 
| Listing build | Data set, revision, and assets, then the publish wizard | Product, offer, and a registration URL | 
| Pricing | Fixed-duration subscriptions; per-request metered costs on API products | Contract, pay as you go, or contract with consumption | 
| Usage reporting | AWS Data Exchange meters API calls for sellers | Sellers meter and report usage with BatchMeterUsage | 
| API constraints | Public API Gateway REST API, IAM authentication with SigV4, synchronous requests, 29-second timeout | Seller's API, authentication and protocols | 
| Buyer vetting | Optional subscription verification | Sellers run any checks that the DaaS listing requirements and applicable laws require. | 

## Frequently asked questions
<a name="eos-faq"></a>

**Will my existing subscriptions stop working before February 28, 2028?**

No. Existing subscriptions and data products continue to work until February 28, 2028.

**What happens if I do not migrate by February 28, 2028?**

After February 28, 2028, you will no longer be able to access the AWS Data Exchange console or API, subscribers lose access to data delivered through AWS Data Exchange, and AWS Data Exchange resources will fail in infrastructure as code.

**Does AWS Data Exchange migrate my subscribers to DaaS automatically?**

No. Providers create DaaS products and offers and work with their customers to onboard them.

**Will AWS Data Exchange add new features before end of support?**

No. AWS will provide security updates, critical fixes, and availability work only.

**Who do I contact with questions?**

**Subscribers**: open a case in the AWS Support Center with case type Account and billing, service Data Exchange, and category I am a Subscriber and Need Assistance.

**Providers**: open the Support page in the [AWS Partner Central console](https://us-east-1.console.aws.amazon.com/partnercentral/support), choose Get support, and describe your question in the support chat, including any product or offer IDs. If the chat cannot resolve your question, it fills in a support case for the AWS Marketplace Managed Catalog Operations (MCO) team, which you review and submit. If you use an AWS managed policy for AWS Marketplace or AWS Partner Central, you already have the permissions to open a case. If you use a customer managed policy (one your organization created), or cannot open a case, see [Required permissions in Getting support for AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/userguide/getting-support.html). If you work with an AWS account team, you can also contact them.

## Migrate to Data as a Service
<a name="eos-migrate"></a>

For step-by-step guidance on moving each AWS Data Exchange delivery method (files, Amazon S3 data access, APIs, Amazon Redshift, and AWS Lake Formation) to DaaS, moving your existing subscribers, updating infrastructure as code and API integrations, and exporting your data before February 28, 2028, see the [AWS Data Exchange to Data as a Service migration guide](data-as-a-service-migration-guide.md).