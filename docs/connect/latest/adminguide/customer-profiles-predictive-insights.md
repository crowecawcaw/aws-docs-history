

# Predictive Insights in Customer Profiles

Predictive Insights is an AI-powered capability of Customer Profiles. It helps you understand what each customer is interested in and what they need right now, so you can personalize interactions across self-service, agent-assisted, and outbound channels.

Predictive Insights provides two capabilities. You can enable each capability independently or use them together:
+ **Predictive Intents** – Predict what a customer needs right now from their recent web activity, including clickstream events and page content through [Web Data Tracker](customer-profiles-web-tracker-and-notification.md). Predictive Intents require no item catalog and no model training.
+ **Product recommendations** – Generate personalized product and content recommendations from customer interaction data and your item catalog.

## How Predictive Insights works
<a name="predictive-insights-overview-how-it-works"></a>

The following table provides an overview of Predictive Insights capabilities.


| Capability | Predictive Intents | Product recommendations | 
| --- | --- | --- | 
| **Question it answers** | "What does this customer need right now?" | "What should I show this customer?" | 
| **Input data** | Web clickstream events and page content (`WebAnalytics-Clickstream` object) | Item interaction data (`WebAnalytics` object) and an item catalog | 
| **Setup** | Turn on the Intent Types that you need and set up Web Data Tracker | Create a recommender and choose a recommendation type | 
| **Model training** | None. Uses a managed, pre-trained AI model | Customer Profiles trains and manages the model on your data | 
| **Output** | The latest intent predictions for a profile | A ranked list of items for a profile | 
| **Where you can use it** | Agent workspace, flows, outbound campaigns, Connect Customer AI agents, and APIs | Agent workspace, flows, outbound campaigns, Connect Customer AI agents, and APIs | 
| **Get started** | [Get started with Predictive Intents](predictive-intents-get-started.md) | [Get started with Recommendations](recommendations-get-started.md) | 

**Predictive Intents example** – A customer compares prices and opens several discount pages on your website. Predictive Intents predict high price sensitivity, and your outbound campaign sends that customer a targeted offer.

**Product recommendations example** – A customer who browsed hiking gear on your website calls your contact center. In the agent workspace, the agent sees recommended related products, such as trail boots and a matching backpack.

## Predictive Intents
<a name="predictive-insights-overview-predictive-intents"></a>

Predictive Intents use a managed, pre-trained AI model to interpret a customer's recent web activity. The Intent Model reasons over clickstream events, the content of the pages that the customer viewed, and the customer's profile, and then generates intent predictions in natural language. Because the Intent Model is pre-trained, you don't need an item catalog, historical training data, or a training step. Predictions are available as soon as Customer Profiles receives clickstream data (at least three) for a profile.

### Intent Types
<a name="predictive-insights-overview-intent-types"></a>

You can turn on any combination of the following Intent Types.


| Intent Type | What it predicts | When to use it | 
| --- | --- | --- | 
| **Web session summary** | A natural language summary of what the customer did during their recent web sessions, such as pages viewed, products compared, and actions taken | Give human and AI agents immediate context at the start of a contact, so the customer doesn't need to repeat themselves | 
| **Last search intent** | The product, service, or topic that the customer was most recently looking for | Route contacts, start a self-service conversation with the right topic, or follow up on an unfinished search | 
| **Price sensitivity** | How sensitive the customer is to price, based on signals such as discount page visits, price comparisons, and sorting by price | Decide whether to present a discount or promotion, and target price-sensitive customers with offers | 
| **Upgrade or upsell propensity** | How likely the customer is to be open to an upgrade, a premium tier, or an additional product | Prioritize upsell and upgrade outreach, and help agents recognize when to present an upgrade | 

### How to set up Predictive Intents
<a name="predictive-insights-overview-set-up-intents"></a>

1. **Capture web activity.** Use the Connect Customer web tracker to send clickstream events and page content to Customer Profiles. Customer Profiles stores this activity in the `WebAnalytics-Clickstream` object. For more information, see [Web data tracker and web notification](customer-profiles-web-tracker-and-notification.md).

1. **Turn on Intent Types.** Choose the Intent Types that you want Customer Profiles to generate.

1. **Use intent predictions.** Retrieve the latest predictions for a profile in outbound campaigns and Connect Customer AI agents, or by using the Customer Profiles APIs.

### Context hydration for Connect Customer AI agents
<a name="predictive-insights-overview-context-hydration"></a>

With context hydration, Customer Profiles automatically provides a customer's latest intent predictions to Connect Customer AI agents when a conversation starts out of the box with a simple configuration change. The AI agent knows what the customer was just doing, without needing to request the data during the conversation. You turn on context hydration with a single setting.

For more information, see [Use Predictive Insights for proactive self-service and agent assistance](predictive-insights-connect-ai-agents.md).

## Product recommendations
<a name="predictive-insights-overview-product-recommendations"></a>

Product recommendations use machine learning models that Customer Profiles trains on your customers' item interactions, such as purchases, views, and clicks, together with your item catalog. Customer Profiles manages training for you. As customers interact with your business, recommendations update to reflect their most recent activity.

A *recommender* is the resource that you create in Customer Profiles to generate recommendations. Each recommender uses one recommendation type, which determines the model that Customer Profiles trains and the kind of items that the recommender returns. You can create multiple recommenders in a domain, for example, one for **Recommended for you** on your home page and another for **Frequently paired items** at checkout.

### Recommendation types
<a name="predictive-insights-overview-recommendation-types"></a>

When you create a recommender, you choose one of the following recommendation types. Each type uses a model that's optimized for a specific personalization goal.


| Recommendation type | What it recommends | When to use it | 
| --- | --- | --- | 
| **Recommended for you** | Items personalized to an individual customer, based on that customer's past interactions | Personalized home pages, "Picked for you" sections, and agent suggestions during a contact | 
| **Similar items** | Items that are thematically similar to a given item. Uses generative AI to understand item attributes and themes, not only interaction patterns | Upsell to a premium alternative, or suggest a substitute when an item is out of stock | 
| **Frequently paired items** | Items that customers often interact with together with a given item | Cross-sell, such as "Frequently bought together" and add-on offers at checkout | 
| **Popular items** | The items that customers interact with most often | New or anonymous customers who have little interaction history, and "Best sellers" lists | 
| **Trending now** | Items whose engagement is increasing fastest | Highlight items that are gaining momentum, such as seasonal or newly launched products | 

### How to set up product recommendations
<a name="predictive-insights-overview-set-up-recommendations"></a>

1. **Add interaction data to profiles.** Ingest item interaction data into Customer Profiles by using your own clickstream data connector or the Connect Customer web tracker. Customer Profiles uses this data to train your models. For more information, see [Web data tracker and web notification](customer-profiles-web-tracker-and-notification.md).

1. **Add your item catalog.** Upload your item catalog to Amazon S3 so that Customer Profiles can access your item data.

1. **Create a recommender.** Choose a recommendation type. Customer Profiles trains the model and makes recommendations available for your profiles.

1. **Use recommendations.** Retrieve recommendations in the agent workspace, flows, outbound campaigns, and Connect Customer AI agents, or by using the Customer Profiles APIs.

### Data requirements
<a name="predictive-insights-overview-data-requirements"></a>

Recommendation quality depends on the volume and quality of your interaction data.
+ **Minimum** – At least 1,000 item interactions from at least 25 unique customers, with at least two interactions for each customer.
+ **Recommended** – At least 50,000 item interactions from at least 1,000 customers, with at least two interactions for each customer.

For guidance on preparing your data, see [Data Considerations](recommendations-get-started.md#data-considerations).

For more information, see [Get started with Recommendations](recommendations-get-started.md).

## Use cases
<a name="predictive-insights-overview-use-cases"></a>
+ **Personalize your own applications** – Retrieve intent predictions and recommendations by using APIs, and use them in your websites and mobile apps.
+ **Upsell and cross-sell** – Identify the customers who are most open to an upgrade, and find relevant products for each customer.
+ **Personalize self-service** – Give your AI agents the customer's recent web context and relevant recommendations, so that they can resolve requests faster.
+ **Assist agents** – Show agents what the customer was just doing and which products are relevant to them.
+ **Target outbound engagement** – Send event-triggered messages only when a customer's current intent matches your campaign.

## Prerequisites
<a name="predictive-insights-overview-prerequisites"></a>

Before you use Predictive Insights, complete the following:
+ **Turn on the Customer Profiles data store.** Predictive Insights uses the data in your Customer Profiles domain. For more information, see [Data store](enable-customer-profiles.md#enable-customer-profiles-data-store).
+ **Configure encryption.** Configure Customer Profiles to encrypt your data with an AWS KMS key.
+ **Configure security profile permissions.** Grant the Predictive Insights permissions that your users need: **View** (list and view Predictive Insights), **Create** (create recommenders), **Edit** (enable or disable Predictive Intents, update recommenders), and **Delete** (delete recommenders).
+ **Capture web activity (Predictive Intents only).** Set up the [Connect Customer web tracker](customer-profiles-web-tracker-and-notification.md) to send clickstream events to Customer Profiles.