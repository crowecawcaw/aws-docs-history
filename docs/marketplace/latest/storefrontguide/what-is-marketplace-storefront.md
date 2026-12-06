

# What is AWS Marketplace Storefront?

With AWS Marketplace Storefront, you can launch a branded storefront that's connected to AWS Marketplace. You can use it in 2 ways:
+ **To sell** – Software sellers and AWS Partners pick the products to show and automate their deals. They sell through their AWS Marketplace seller account. They can also show products from other sellers next to their own.
+ **To buy** – Companies of every size use it. They range from small and medium-sized businesses (SMBs) to large firms. They give their teams one catalog of the AWS Marketplace products that they can buy. Each purchase follows your own rules for access, approval, and sign-in. The Amazon Business connector adds its products to the same storefront. Buyers can order them without leaving the storefront.

Either way, a Storefront Admin manages each storefront. A Storefront Admin is a team member with the Storefront Admin role for that storefront. The Storefront Admin decides what the storefront shows and who can buy from it. You don't need an AWS Marketplace seller account to use a storefront to buy.

## Key capabilities
<a name="what-is-marketplace-storefront-capabilities"></a>

You can use these features:
+ **Branded storefronts** – Build web storefronts with your own brand, colors, and layout. For more information about storefronts, see [Storefronts](storefronts.md).
+ **Multiple layout types** – Choose a Standalone, Embedded, E-Commerce, or Campaign layout to fit your use case. See [Layout types](storefronts-design-layout.md#layout-types).
+ **Product catalog** – Add products from AWS Marketplace or from your own listings. Sort them with tags, categories, and badges. For more information about the product catalog, see [Product catalog](storefronts-product-catalog.md).
+ **Buy with AWS integration** – Let buyers start a purchase from the storefront and complete it through AWS Marketplace. Sellers can route the requests to their team for offer creation. For more information about Buy with AWS, see [Buy with AWS](storefronts-buy-with-aws.md).
+ **Governance and approval** – Control who can buy and which products each group sees. You also choose which orders need approval. Use buyer groups, policies, and approval chains, or send approvals to ServiceNow. For more information about governance, see [Governance](storefronts-governance.md).
+ **Single sign-on** – Sign buyers in through your identity provider (IdP) with Security Assertion Markup Language 2.0 (SAML 2.0) or OpenID Connect (OIDC). For more information about storefront SSO, see [Setting up SSO for a storefront](sso-storefront.md).
+ **Buyer accounts** – Connect your AWS account as a buyer account. Then review and accept the private offers that sellers send you. Add purchase order numbers when you accept. For more information about buyer accounts, see [To connect a buyer account](connecting-your-account.md#connecting-your-account-connect-buyer-account) and [To accept a private offer](buyer-accounts.md#account-types-and-navigation-accept-private-offer).
+ **Connectors** – Connect your storefront to the tools that you already use. They include HubSpot for customer relationship management (CRM). They also include AWS Partner Customer Engagement (ACE) for co-selling. You can also use ServiceNow for approvals, Amazon Business for supplies, and Slack for alerts. For more information about connectors, see [Connectors and integrations](connectors.md).
+ **Team roles** – Give each person a role in your organization. You can also give them roles for each account or storefront. For more information about roles, see [Organization roles and permissions](managing-team-members.md).
+ **Insights and reporting** – See how buyers use your storefront. Sellers can also track billed revenue, collections, and disbursements. They can also track listing fee invoices and renewals. For more information about Insights, see [Insights and analytics](insights-storefront.md).
+ **Private offer templates and automated offers** – Save a private offer as a template to use again. Automated offers then create private offers for buyers when they order on your storefront. For more information about templates, see [Private offer templates](private-offer-templates.md).
+ **Metering** – Report your customers' usage to AWS Marketplace for billing. For more information about metering, see [Metering](metering.md).
+ **Buyer experience** – Buyers search and filter the catalog and check out with a cart. They can also send requests and view the storefront in their language. For more information about the buyer experience, see [The buyer experience](buyer-experience.md).
+ **Notification Center** – See all of your alerts in one place, such as changes to your listings and offers. For more information about the Notification Center, see [Notification Center](notification-center.md).
+ **API keys and webhooks** – Use API keys to call the AWS Marketplace Storefront API. Check that webhook messages really come from AWS Marketplace Storefront. For more information about API keys and webhooks, see [Managing API keys](api-keys.md) and [Verifying webhook signatures](webhook-signatures.md).
+ **Secure file uploads** – AWS Marketplace Storefront checks each file that you upload. It scans the file for malware before use. Examples are logos, end user license agreements (EULAs), and comma-separated values (CSV) imports. For more information about file checks, see [Secure file uploads](secure-file-uploads.md).

## Who uses AWS Marketplace Storefront
<a name="what-is-marketplace-storefront-who"></a>

The following table shows how businesses use it.


| Customer | Use case | 
| --- | --- | 
| Software sellers (ISVs) | Create a branded catalog of their own products for direct sales through AWS Marketplace | 
| Channel partners and resellers | Build storefronts that show products from many sellers to their buyers | 
| Systems integrators | Create storefronts for one industry, campaign, or group of customers | 
| Enterprises | Give your staff one catalog of approved software, data, and AI products from AWS Marketplace, plus hardware and supplies from Amazon Business. Use single sign-on and approval rules, and send approvals to tools such as ServiceNow. | 
| Small and medium-sized businesses | Give a small team one place to find and ask for approved software. Groups and approval rules take the place of a separate buying system. | 

## How it works
<a name="what-is-marketplace-storefront-how"></a>

The steps depend on whether you use the storefront to sell or to buy.

**To sell through a storefront**

1. **Create an organization** and connect your AWS Marketplace seller account.

1. **Build a storefront** by choosing a layout, importing products, and setting up the design.

1. **Set up procurement** with Buy with AWS, governance policies, and approval workflows.

1. **Deploy** the storefront so that buyers can use it.

1. **Manage** your storefront with connectors, automation, and reports.

For the full path, see [Setting up a storefront to sell](getting-started-journey.md).

**To buy through a storefront**

1. **Create an organization**. You can also connect your AWS account as a buyer account.

1. **Build a storefront** and import the AWS Marketplace products your teams can buy. To add hardware and supplies, connect Amazon Business.

1. **Set up governance** – Add users and groups, and sign them in with single sign-on. Then decide which orders need approval.

1. **Deploy** the storefront and share it with your teams.

1. **Buy** – Your users find products and submit requests. Approvers decide, and purchases complete on AWS Marketplace. You accept the private offers that sellers send you from your buyer account.

For the full path, see [Setting up a storefront for your organization's buyers](getting-started-buyers.md).

## Related services
<a name="what-is-marketplace-storefront-related-services"></a>

AWS Marketplace Storefront works with these services:
+ [AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/userguide/what-is-marketplace.html) – The marketplace that lists products and handles each sale.
+ [AWS Marketplace Private Offers](https://docs.aws.amazon.com/marketplace/latest/userguide/private-offers.html) – Custom prices for one buyer. Buyers ask for them with Buy with AWS in AWS Marketplace Storefront.
+ [AWS Marketplace Buyer Guide](https://docs.aws.amazon.com/marketplace/latest/buyerguide/what-is-marketplace.html) – How buyers subscribe to products and accept private offers in AWS Marketplace.
+ [Amazon Business](https://business.amazon.com/) on the Amazon Business website – The Amazon store for business buyers. Add its products to a storefront with the Amazon Business connector.

## Getting started
<a name="what-is-marketplace-storefront-getting-started"></a>

To get started with AWS Marketplace Storefront, see [Getting started](getting-started-storefront.md). If your organization uses a storefront to buy, see [Setting up a storefront for your organization's buyers](getting-started-buyers.md).