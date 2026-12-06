

# What is AWS App Monetization?

AWS App Monetization is an integrated monetization service for developers who build and run applications on AWS. You can use it to set a price for your application, meter customer usage, enforce plan limits, and bill your customers, without building a custom billing system.

AWS App Monetization helps you do the following:
+ **Determine what to charge** – Guided Pricing Strategy analyzes your application architecture and infrastructure costs, then recommends a pricing model based on your costs and inputs. You model revenue and margin scenarios, and you approve every recommendation before AWS App Monetization creates anything.
+ **Turn it on without writing billing code** – The AWS App Monetization skill adds metering calls and entitlement checks to your application. You define which usage to bill and the entitlement rules for each plan. When your application checks a customer's entitlement, AWS App Monetization applies those limits: access is gated or the usage is billed as overage.
+ **Run your business with costs in view** – A real-time dashboard shows revenue against costs, active customers, profit margins, and usage trends.
+ **Keep pricing current as costs and usage change** – As your costs and usage change, you create new plans with the pricing you want, and you track the effect on revenue and margin from the dashboard.

**Topics**
+ [How AWS App Monetization works](#appmonetization-how-it-works)
+ [Personas and roles](#appmonetization-personas)
+ [Ways to use AWS App Monetization](#appmonetization-surfaces)
+ [Key concepts and terminology](#appmonetization-concepts)

## How AWS App Monetization works
<a name="appmonetization-how-it-works"></a>

You connect your application to AWS App Monetization with the AWS App Monetization skill (`/aws-app-monetization`) in your coding agent, in the AWS Management Console, or through the API. The skill identifies the actions in your application that you can bill for, and estimates the infrastructure cost of each action.

Next, you define your pricing. Guided Pricing Strategy recommends a pricing model and plans based on your costs, and you review and approve the configuration. AWS App Monetization then helps you create your plans, add metering hooks, and set up entitlement checks.

When one of your customers subscribes, AWS App Monetization meters their usage, enforces their plan limits, and issues an invoice on your behalf. Your customers check out through hosted pages, where payment is handled by a third-party provider, and manage their subscriptions in a self-service portal. You monitor revenue and costs from the dashboard.

## Personas and roles
<a name="appmonetization-personas"></a>

AWS App Monetization serves two groups of users.
+ **Sellers** are the builders who monetize an application. You set up pricing, connect your application, and manage plans. This is the primary persona for most of this guide.
+ **Buyers** are your customers. They subscribe to your plans through hosted pages and manage their subscriptions, usage, and invoices in a self-service portal.

## Ways to use AWS App Monetization
<a name="appmonetization-surfaces"></a>

You get the AWS App Monetization skill through the AWS Agent Toolkit, and use it in Kiro, Claude Code, and other coding agents. You can also set up and manage your apps in the AWS Management Console, and work with AWS App Monetization programmatically through the REST API and the AWS SDKs.

For more information, see [Setting up AWS App Monetization](setting-up.md).

## Key concepts and terminology
<a name="appmonetization-concepts"></a>

The following concepts help you understand how AWS App Monetization works.

App  
An application that you monetize with AWS App Monetization. An app holds your metrics, plans, one-time prices, and subscriptions.

Plan  
A pricing configuration that defines what a customer pays and what they can use. A plan includes a pricing model, entitlements, and quota limits.

Pricing model  
The method you use to charge customers. AWS App Monetization supports Free, Subscription, and Pay as you go pricing models, and you can add one-time pricing.

Metric  
A unit of customer activity that you measure and bill for, such as API requests, processed records, or active users.

One-time price  
A block of units of a single metric that a buyer purchases once, without a subscription, to add to their balance.

Metering hook  
Code that reports usage of a metric to AWS App Monetization. The AWS App Monetization skill can add metering hooks for you, or you can add them by calling the service API.

Entitlement  
A rule that defines what a customer on a given plan can access, and the quota limits that apply to them.

Quota enforcement  
The runtime behavior that applies a customer's entitlements. Your application checks a customer's entitlement before a metered action. When a customer reaches a limit, AWS App Monetization gates access or bills the usage as overage, based on the rules you define.

Subscription  
A customer's active enrollment in one of your plans, with a billing period anchored to their individual start date.

Draft and publish  
You create and change your app's configuration as a draft. Publishing promotes the draft to Live. After you publish a plan, it is locked. To change it, you create a new plan.

Sandbox (test mode)  
An isolated test environment for your app that runs its draft configuration. You validate your pricing, metering, and checkout in Sandbox without processing real payments.

Live  
The environment that runs your app's published configuration and bills real customers.

Business profile  
Your legal details, tax registrations, and the support contact and logo that appear on your buyers' invoices. You need a business profile to offer paid plans.

Buyer portal  
A hosted, self-service portal where buyers view their usage, change or cancel their plan, download invoices, and update their payment method.

Seller of record  
The business legally responsible for selling to the buyer. With AWS App Monetization, you are the seller of record.