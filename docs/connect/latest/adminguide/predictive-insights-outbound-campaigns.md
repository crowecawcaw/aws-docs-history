

# Use Predictive Insights with Outbound Campaigns

## Overview
<a name="predictive-insights-outbound-overview"></a>

Predictive Insights lets you reach out to customers at the right moment, with the right message, based on what they've already done. You can use it in two ways with outbound campaigns:
+ **Intent-based triggering:** Start a campaign when a customer's Predictive Intents show they're likely to need something or are ready to buy. You can do this on email, SMS, and other digital channels.
+ **Personalized message content:** Add Predictive Insights recommendations to your message templates so that each customer gets suggestions picked for them.

## Using Predictive Intents to trigger campaigns across digital channels
<a name="predictive-insights-outbound-trigger-campaigns"></a>

You can use a customer's Predictive Intents to decide who to contact, when, and on which channel:
+ **Event-triggered campaigns:** Set up a campaign that starts when a customer event occurs and the customer's Predictive Intents match an intent filter. For example, it can start when upgrade propensity is high or when the last search intent shows a likely service issue.
+ **Journey branching:** In the visual journey builder, branch on Predictive Intents. This way each customer gets the right next step. For example, a customer with a likely service issue gets a help message and is not sent an offer.

Not every outreach needs a recommendation. When the intent points to a service need, you can send a proactive help message instead, such as a status update, a troubleshooting link, or an offer to connect with an agent. This resolves the issue before the customer contacts you.

## Example use cases
<a name="predictive-insights-outbound-example-use-cases"></a>

**Browse abandonment:** A customer looks at a premium plan but doesn't buy. The campaign sends an email with **Similar items** recommendations based on the plan they viewed.

**Proactive service outreach:** A customer's last search intent shows a likely billing issue. Instead of a promotion, the campaign sends an SMS that explains the charge and links to self-service. If the customer replies, the conversation goes to an AI agent built with AI agent designer.

**Post-purchase cross-sell:** After a purchase, the campaign sends an email with **Frequently paired items** recommendations. Customers with an open case are held back until the case is resolved.

## Setup and configuration
<a name="predictive-insights-outbound-setup"></a>

### Using Predictive Insights - Recommendations in Outbound Campaigns
<a name="predictive-insights-outbound-recommendations"></a>

You can integrate Predictive Insights with Connect Customer outbound campaigns to deliver personalized recommendations through email and SMS channels. When you create an event-triggered campaign, you can configure the Recommendations section to automatically generate AI-powered recommendations for customer profiles associated with the campaign.

This integration uses Web Analytics object mapping as the event category to capture customer interaction data, which enables the recommendation engine to provide relevant and targeted suggestions based on customer behavior.

For step-by-step instructions on configuring recommendations or Predictive Intents in event-triggered campaigns, see [Create an outbound campaign using event triggers](how-to-create-campaigns-using-event-triggers.md).

### Use Predictive Intents with Outbound Campaigns
<a name="predictive-insights-outbound-intents"></a>

Use **intent filters** to send an event-triggered outbound campaign only when the customer's predicted intent also matches. For example: *when a customer adds an item to their cart and doesn't check out, **and** their price sensitivity is High, send a discount offer.*

#### How intent filters work
<a name="predictive-insights-outbound-how-filters-work"></a>

1. **Event conditions** – the trigger's object-attribute conditions, segment filter, and event expiration are evaluated when the profile object is ingested. See [Create an outbound campaign using event triggers](how-to-create-campaigns-using-event-triggers.md).

1. **Intent filter** – if the event conditions match, Customer Profiles gets the profile's current predictions and evaluates the filter. The campaign is sent only if it matches.

The Intent Model is called only for events that already match the event conditions, so every intent filter needs at least one event condition. Event triggers without an intent filter work exactly as before.

#### Before you begin
<a name="predictive-insights-outbound-before-you-begin"></a>

1. A domain that ingests clickstream data with the `WebAnalytics-Clickstream` template.

1. The intents you want to filter on, enabled on the domain. A trigger can reference only enabled intents.

1. An Outbound Campaigns campaign whose source is **Customer event**. Intent filters apply only to campaign destinations.

1. Permissions: **Campaigns** (View, Create, Edit) and **Customer Profiles – View**.

#### Supported intents and operators
<a name="predictive-insights-outbound-supported-intents"></a>


| Intent Type | Values | Operators | 
| --- | --- | --- | 
| `PRICE_SENSITIVITY` | `HIGH`, `LOW` | `EQUAL`, `GREATER_THAN`, `GREATER_THAN_OR_EQUAL`, `LESS_THAN`, `LESS_THAN_OR_EQUAL`, `INCLUSIVE`, `EXCLUSIVE` – exactly 1 value | 
| `UPGRADE_UPSELL_PROPENSITY` | `HIGH`, `LOW` | Same as above | 
| `LAST_SEARCH_INTENT` | Free text, up to 255 characters | `CONTAINS`, up to 10 values, case-insensitive | 
| `WEB_SESSION_SUMMARY` | – | Not supported | 

Ordinal operators treat `LOW` as less than `HIGH`.

#### Filter structure
<a name="predictive-insights-outbound-filter-structure"></a>
+ `IntentFilterDefinition` – a `LogicalOperator` (`ALL`, `ANY`, or `NONE`) and one group.
+ **Group** – its own `LogicalOperator` and up to 5 conditions. Each Intent Type appears at most once per group.
+ **Condition** – `Intent` (`IntentDomain`: `DEFAULT`, `Type`), `ComparisonOperator`, `Values`.

#### Example use cases
<a name="predictive-insights-outbound-intent-examples"></a>


| Scenario | Event condition | Intent filter | Message | 
| --- | --- | --- | --- | 
| Cart recovery for price-sensitive shoppers | Added to cart, no checkout | `PRICE_SENSITIVITY` = `HIGH` | Discount offer | 
| Avoid over-discounting | Added to cart, no checkout | `PRICE_SENSITIVITY` = `LOW` | Reminder, no discount | 
| Plan upgrade | Viewed pricing page | `UPGRADE_UPSELL_PROPENSITY` = `HIGH` | Upgrade comparison | 
| Product follow-up | Searched 3\+ times | `LAST_SEARCH_INTENT` contains "headphones" | Matching items | 

#### Configure intent filters with AWS CloudFormation
<a name="predictive-insights-outbound-cloudformation"></a>

Use the `IntentFilterDefinition` property of `AWS::CustomerProfiles::EventTrigger`.

#### Behavior and limits
<a name="predictive-insights-outbound-behavior-limits"></a>
+ **No match or no prediction** – the campaign isn't sent. This isn't an error, and the event doesn't go to the dead-letter queue.
+ **Freshness** – the filter uses the latest prediction, which might not yet include the event that fired the trigger.
+ **Latency** – evaluating intent adds a few seconds to delivery. Web notifications can arrive later than usual.
+ **Limits** – `EventTriggerLimits` and event expiration apply as for any event trigger.

#### Monitoring and troubleshooting
<a name="predictive-insights-outbound-monitoring"></a>
+ **Metric** – sends count toward `EventTriggerInvocation` (CloudWatch namespace `AWS/CustomerProfiles`).
+ **Dead-letter queue** – undeliverable events go to the domain's dead-letter queue with one of these reasons: expired before sending; the service-linked role couldn't be assumed; Outbound Campaigns rejected the request; the Intent Model request rate for the account was exceeded; or there wasn't enough profile data to evaluate the filter.

**If a campaign you expected wasn't sent**

1. Confirm that the customer event was ingested on the profile.

1. Confirm that the event conditions match.

1. Confirm that the intent in the filter is enabled.

1. Check whether a prediction exists for the profile, and its value.

1. Review the filter's operator and values.

1. Check the dead-letter queue and the `EventTriggerInvocation` metric.

1. Check what the account level TPS limits are set for `BatchGetIntentForProfile`.