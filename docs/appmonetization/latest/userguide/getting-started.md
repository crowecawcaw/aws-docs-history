

# Getting started with AWS App Monetization

To monetize an app with AWS App Monetization, you define the metrics, plans, and prices that set how customers pay for your app, and you add the business profile and payout details that let you collect payment through Stripe. Then you publish, and connect your app to the published configuration. For the terms used in this chapter, see [Key concepts and terminology](what-is-appmonetization.md#appmonetization-concepts).

You can set up and manage your app in the console, with the AWS App Monetization skill, or through the REST API or the AWS SDKs. This chapter describes the end-to-end setup flow so that you can choose the path that fits your workflow.

**Topics**
+ [Choose how to set up billing](#getting-started-setup-options)
+ [Set up and publish your app](#getting-started-flow)
+ [Before you publish](#getting-started-before-you-publish)
+ [Manage apps](#manage-apps)

## Choose how to set up billing
<a name="getting-started-setup-options"></a>

You can set up billing for your app in two ways.
+ **AI-assisted with the AWS App Monetization skill** – The skill analyzes your code, helps recommend a pricing model based on your inputs, and adds the pricing page, entitlement checks, and metering to your app. The skill works with Claude Code, Kiro, and Codex.

  To get the skill, install it through the AWS Agent Toolkit or AWS Startup Advisor. For the AWS Agent Toolkit, see [Quick start](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/quick-start.html) in the *AWS Agent Toolkit User Guide*. Then run `/aws-app-monetization` in your coding agent from your app's root directory.
**Note**  
The AWS App Monetization skill adds code to your application. You are responsible for reviewing the changes it makes and evaluating them for accuracy and appropriateness for your use case.
+ **Manual** – You create the metrics, plans, and payouts yourself in the console or through the API, and then connect your app. Use this path when you want to configure each part of your monetization directly. For how to connect your app, see [Integrating your application](setting-up.md#setting-up-connect).

Both paths produce the same result: a draft configuration that you review and then publish. The rest of this chapter describes that flow.

## Set up and publish your app
<a name="getting-started-flow"></a>

The following steps describe the flow from registering an app to publishing it. You can complete each step in the console, with the AWS App Monetization skill, or through the REST API or the AWS SDKs.

1. **Register your app.** Give your app a unique name. For the account setup you complete before you register an app, see [Setting up AWS App Monetization](setting-up.md).

1. **Define your metrics.** A metric measures one kind of billable usage. Define a metric for each kind of usage you charge for. For more information, see [Metering usage](metering-usage.md).

1. **Set up your pricing.** Add at least one plan. You can also add one-time prices for charges that aren't part of a recurring plan. For more information, see [Creating and managing plans](defining-pricing.md#pricing-plans) and [One-time pricing](defining-pricing.md#pricing-one-time).

1. **Add your business profile.** Provide the business information that AWS App Monetization uses to bill customers on your behalf. For more information, see [Set up your business profile](seller-profile.md).

1. **Set up payouts.** Complete payout registration with Stripe so that you can receive payment. Payout registration is required before you publish a paid plan or a one-time price. A configuration with only free plans and no one-time prices can publish without payouts. For more information, see [Payments and payouts](seller-profile.md#seller-payments-payouts).

1. **Publish.** Publishing promotes your draft configuration to live in one operation. After you publish, you connect your app to the published plans and deploy it.
**Important**  
A newly published metric takes about a minute to reach metering. Wait about a minute after you publish before you send usage events for a new metric. AWS App Monetization accepts events that arrive sooner, or that have a timestamp earlier than the publish, but doesn't count or bill them.

## Before you publish
<a name="getting-started-before-you-publish"></a>

Before you publish, make sure that your configuration meets the following requirements:
+ Each metric is included in a plan or a one-time price.
+ Plan names are unique.
+ Your published plans stay within the Published plans per app quota, which is 5 by default. Archived plans don't count toward this quota. For more information, see [Quotas and Regions for AWS App Monetization](quotas-and-regions.md).
+ Payout registration is complete if any plan is paid or you offer one-time prices.

Publishing is how your configuration becomes live. After you publish a plan, it is locked. To change it, create a new plan. For more information, see [Changing or archiving a published plan](defining-pricing.md#pricing-changing-plans).

## Manage apps
<a name="manage-apps"></a>

The App catalog lists your apps. For each app, the catalog shows the number of draft (Sandbox) plans, the number of published (Live) plans, the subscriber count, and when the app was last updated.

You can work with apps in the console, with the AWS App Monetization skill, or through the REST API or the AWS SDKs.

From the App catalog, you can do the following:
+ Register an app and give it a unique name.
+ Publish an app to promote its configuration from Sandbox to Live.
+ Delete an app. If the app's published configuration still has plans or metrics, archive them and publish before you delete the app.