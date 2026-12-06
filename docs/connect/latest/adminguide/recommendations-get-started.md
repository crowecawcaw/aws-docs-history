

# Get started with Recommendations

To start using recommendations, follow these steps: 

**Topics**
+ [How recommendations work](#predictive-insights-how-it-works)
+ [Prerequisites](#predictive-insights-prereqs)
+ [Benefits of using recommendations](#predictive-insights-benefits)
+ [Step 1: Adding Interaction data into Customer Profiles](#add-interaction-data)
+ [Step 2: Adding Item Catalog data](#add-item-catalog-data)
+ [Step 3: Creating recommenders](#create-predictive-insights)
+ [Step 4: Using recommendations across customer engagement channels](#use-across-customer-engagement-channels)
+ [Data Considerations](#data-considerations)

## How recommendations work
<a name="predictive-insights-how-it-works"></a>

Recommendations use AI models to analyze customer behavior patterns and generate real-time recommendations. The service processes your customer interaction data, such as purchase history and browsing activity, to identify patterns and preferences.
+ **Step 1: **Add interaction data to profiles using existing data connectors to train AI models with your customer interaction data 
+ **Step 2:** Add item catalog to S3 to allow Customer Profiles to access your item data through the AWS Management Console
+ **Step 3:** Create recommendations by defining recommendation types (similar items, frequently paired items, popular items) 
+ **Step 4:** Apply recommendations across Connect Customer ecosystem including agent workspace, Flows, and Connect AI agents 

## Prerequisites
<a name="predictive-insights-prereqs"></a>
+ **Enable Data Store in Customer Profiles**

  To train AI models using your Customer Profiles, you need to enable data store. See details under Customer Profile Data Store to learn more.
+ **KMS**

  You have configured Customer Profiles to encrypt your data under a AWS KMS key.
+ **Security Profiles**

  You have configured Security Profiles to support View (list and view predictive insights), Create (create recommendations), Delete (delete recommendations), and Edit (update recommendations) permissions with Predictive insights enabled.

## Benefits of using recommendations
<a name="predictive-insights-benefits"></a>

Using recommendations provides several key benefits: 
+ Improve customer experience with personalized recommendations
+ Increase sales opportunities through relevant product suggestions
+ Save agent time by automatically surfacing relevant recommendations
+ Deliver consistent recommendations across all customer touchpoints
+ Update suggestions in real time as customer behavior changes

## Step 1: Adding Interaction data into Customer Profiles
<a name="add-interaction-data"></a>

You can use the existing data connectors in Customer Profiles to map interactions data into standard Web Analytics Object. 

For more information, see [Object type mapping for the standard web analytics](standard-loyalty-promotion-object-mapping-web-analytics.md).

## Step 2: Adding Item Catalog data
<a name="add-item-catalog-data"></a>

You can represent individual products in your catalog within the domain using Standard Catalog data. This catalog data exists at the domain level and is not tied to any specific customer profile. It serves as a structured representation of your products that can be leveraged for personalization features. You can import your product or item information as domain objects into Customer Profiles using data connectors that provide flexible options for ingesting and maintaining your catalog information, ensuring your product data remains current and accessible within the system.

For more information, see [Object type mapping for Item Catalog](standard-loyalty-promotion-object-mapping-item-catalog.md).

## Step 3: Creating recommenders
<a name="create-predictive-insights"></a>

With Connect Customer, you can build and deploy specialized AI models tailored to your specific product recommendation needs. These models can be configured through either the Connect Web UI or programmatically through APIs to match your unique business scenarios. You can create several types of recommendations:

1. **Recommended for you** - provides personalized recommendations tailored to a specific user. Recommendations are based on the user’s past behavior such as clickstream events, purchase events, consumed content, and so on.

1. **Similar items** - uses generative AI to find items that are thematically similar to an existing item in the catalog. It is ideal for upselling or substitution use cases where customers want to provide alternative item recommendations to their users.

1. **Frequently paired items** - recommends items that are frequently co-interacted with an existing item in the catalog. It is ideal for cross-selling or complementary item recommendation use cases.

1. **Popular items ** - designed to recommend the items that are most commonly interacted with by users.

1. **Trending now** - recommends items with the largest increase in velocity of engagement over a recent time period. It is designed to surface items that are experiencing virality in user interactions.

**Item Limits by Recommendation Type**

The following table describes the maximum number of items considered for recommendation generation, depending on the recommendation type used.


| **Recommendation Type** | **Description** | **Limit** | 
| --- | --- | --- | 
| Recommended for you | Maximum number of items considered for recommendations | 40 million | 
| Similar items | Maximum number of items considered for recommendations | 10 million | 
| All other business scenarios | Maximum number of items considered for recommendations | 750,000 | 

### Diversity controls
<a name="predictive-insights-diversity-controls"></a>

By default, recommendations are ranked by predicted relevance alone, which can produce a result set dominated by a single brand, supplier, category, or content type. With diversity controls, you can cap how many recommended items share the same value of an item catalog column, so results reflect a balanced mix across your catalog.

**Key capabilities**
+ **Group by any categorical column** – diversify on any categorical column in your item catalog, such as brand, supplier or merchant, category, content type, price tier, or a custom column that you define in your recommender schema.
+ **Configurable limits** – set an absolute cap, such as a maximum of three items per group, or a percentage-based cap that limits each group to a percentage of the returned items.
+ **Composable rules** – diversify on up to two columns at the same time, so a single request can enforce more than one constraint.
+ **Runtime values** – define a cap as a placeholder when you create the recommender, then supply the value for each request so that one recommender can serve multiple experiences.
+ **Applied during retrieval** – diversity is enforced while candidate items are retrieved and ranked, not as a post-filter that discards items after ranking. You receive a full set of relevant results.

**Use case examples**
+ **Storefront or home page carousel**

  Group recommendations by a column such as brand, supplier, or merchant, with a maximum of three items per group. Without diversity controls, a single high-affinity brand or supplier can fill the whole carousel. With diversity controls, customers see breadth across your catalog, which helps them discover new brands and increases repeat engagement.
+ **Balanced results within a single collection**

  Group recommendations by category within a collection, such as a product line, a service catalog, or a content library, and cap each category so the result set stays representative. Instead of returning 10 close variations of the same popular item, the recommender surfaces a balanced set that exposes complementary items customers would not have scrolled far enough to find, which can increase average order value or time spent engaging with your content.

**Configuring diversity controls**

You define diversity caps on the recommender, then enable diversity on each request:

1. When you create or update a recommender, add a `DiversityConfig` that specifies up to two item catalog columns to diversify on. Each column must be defined in the recommender schema. For each column, set the following:
   + `Name` – The name of the item catalog column.
   + `CapType` – Use `VALUE` to interpret the target as an absolute count of items. Use `PERCENTAGE` to interpret it as a percentage of the returned items.
   + `Target` – A number, such as `25`, or a placeholder in the form `${{name}}`.

   For more information about parameters, see [create-recommender](https://docs.aws.amazon.com/cli/latest/reference/customer-profiles/create-recommender.html) and [update-recommender](https://docs.aws.amazon.com/cli/latest/reference/customer-profiles/update-recommender.html) in the *AWS CLI Command Reference*.

1. When you retrieve recommendations for a profile, include a `DiversityConfig` that enables diversity for the request and supplies a value for each placeholder cap that you defined on the recommender. For more information about parameters, see [get-profile-recommendations](https://docs.aws.amazon.com/cli/latest/reference/customer-profiles/get-profile-recommendations.html) in the *AWS CLI Command Reference*.

## Step 4: Using recommendations across customer engagement channels
<a name="use-across-customer-engagement-channels"></a>

### Using Customer Profile Recommendations in Connect Flows
<a name="using-in-flows"></a>

This section describes how you can use the Customer Profiles Get profile recommendations flow block to enrich user experience during a contact by generating AI-powered recommendations for a profile in real-time.

**Flow Block Properties**

The **Get profile recommendations** flow block has the following properties to configure:

1. **Profile ID (required):**

    A Profile ID is required for this block to function. The **Get profile recommendations** flow block generates recommendations for the Profile ID provided here. You have the option to manually input the Profile ID or use a pre-defined value stored in an attribute. If using a pre-defined value, make sure you provide the Profile ID by using a preceding **Get profile** block Use the **Get profile** block to pinpoint the specific profile before moving forward to generate recommendations in the subsequent block.

1. **Recommender name (required):**

    A recommender name is required for this block to function. This is the name of the recommender you want to use to generate recommendations for the given Profile ID. You can only use recommenders that are active to generate recommendations.

1. **Max results (required):**

    The maximum number of recommendations to generate for the given Profile ID. This can range between 1 to 3 recommendations.

1. **Recommendation attributes (required):**

    Define which attributes of the recommendations response to persist in contact attribute.

1. **Item ID:**

    This is the Item ID provided as additional context to generate recommendations for the given Profile ID. Item ID is only required when using a “*Similar items” *or “*Frequently paired items” *recommender type. You have the option to manually input the Profile ID or use a pre-defined value stored in an attribute. If using a pre-defined value, make sure you provide the Item ID by using a preceding **Get calculated attributes** block. Use the **Get calculated attributes** block to pinpoint the specific Item ID before moving forward to generate recommendations in the subsequent block.



**Flow Block Branches**

The **Get profile recommendations** flow block can route contacts down the following branches:

1. **Success: **

   Recommendations were successfully generated for the provided Profile ID. Selected recommendation attributes were persisted to contact attribute $.Customer.Recommendations.

1. **Error:**

    An error was encountered while trying to generate recommendations. This might be due to a system error or how **Get profile recommendations** block is configured.

1. **None Found:**

    No recommendations could be generated.

**Using Recommendations from the block**

The recommendations response is persisted to the $.Customer.Recommendations contact attribute JSONPath as a JSON list of recommendation objects. Each recommendation object will contain the selected **Recommendation attributes**. 

The following sample Python code snippet from a Lambda function shows how it can be used to transform recommendations from the **Get profile recommendations** block and persist into other contact attributes such that the recommendations can be used in subsequent blocks. 

```
import boto3
import json

# Handle lambda request
def lambda_handler(event, context):
    print("Contact flow data: ", event)

    # Transform recommendations
    recommendations = event['Details']['Parameters']['Recommendations']
    contact_attributes = {}
    for i, rec in enumerate(recommendations):
        contact_attributes.update(flatten(rec, i))
    
    # Set contact attributes using each recommendation attribute value
    print("Setting contact attributes: ", contact_attributes)
    try:
        client = boto3.client('connect', region_name="us-west-2")
        client.update_contact_attributes(
            InstanceId=event['Details']['ContactData']['InstanceARN'].rsplit('/', 1)[1],
            InitialContactId=event['Details']['ContactData']['InitialContactId'],
            Attributes=contact_attributes
        )
        print("Contact attributes set successfully.")
    except Exception as e:
        print("Error setting contact attributes: ", e)

    # Success response
    return {
        'statusCode': 200,
        'body': json.dumps('Success')
    }

# Flatten a nested object into a simple string:string object
def flatten(recommendation, index):
    flat = {}
    for key, value in recommendation.items():
        if isinstance(value, dict):
            flat.update(flatten(value, index))
        else:
            flat[f"Rec{index}_{key}"] = str(value)
    return flat
```

After you have set up your flow with the **Get profile recommendations** block, you can start using it to generate recommendations for your customers during their contacts.

### Setting Up Connect AI Agents for Sales Recommendations
<a name="setting-up-agents-for-sales"></a>

Connect AI Agents enhances agent capabilities through its new "Orchestration" Agent type. This functionality is particularly valuable for creating a Sales AI Agent that can provide item recommendations, especially useful in upsell and cross-sell scenarios. 

**Getting Started** 

To begin implementation, access the AWS Management Console and navigate to Connect Customer. After logging into your Connect instance through the Access URL, locate AI agent designer from the left navigation pane and select AI agents. You'll find a pre-configured AI Agent of Type Orchestration (SalesAgent) in draft status on the AI agent designer page under AI Agents. This template comes equipped with all necessary configurations for 1P tools and example prompts for recommendations. 

**Creating Your Custom Agent** 

To create a custom Sales Agent, begin by creating a new AI Agent of Orchestration Type and copy from the existing SalesAgent template. This process transfers all tools and configurations from the template to your new agent. 

**Customizing the Agent** 

When it comes to updating the agent's prompt, administrators have two primary options. They can either append their existing agent prompt to the Sales Agent Prompt and add upsell identification instructions, or they can start fresh by removing the SalesAgent prompt and creating a new Orchestration prompt based on their current published Agent and adding the Sales agent prompt to it. This flexibility allows for tailored solutions that match specific business needs and domain requirements. 

**Flow Configuration and Integration** 

After finalizing the agent configuration and publishing it, the next step involves creating a Amazon Lex bot under Flows. The inbound flow needs to be updated to include the GetCustomerInput block with the created Lex bot. The new SalesAgent should be selected in additional options. You will need to add both the Customer Profile flow block for profile ID retrieval and the Set-Contact Attributes flow block, setting CustomerId as the key for the profile ID and value as $Customer.ProfileId. 

The implementation supports both chat contacts and voice calls, with customer input seamlessly passing to the Connect AI Agent on the Lex bot. This comprehensive setup enables AI-driven sales recommendations and upsell opportunities within your Connect Customer environment. The system's flexibility allows for customization based on specific industry needs while maintaining the core functionality of intelligent sales assistance. This solution provides a framework for enhancing customer interactions with AI-powered recommendations, ultimately supporting more effective sales and customer service operations. Administrators can further refine the implementation by adding domain-specific instructions and customizing recommendation types to match their business requirements. 

### Configuring SalesAgent to be used for Agent Assistance
<a name="configure-salesagent"></a>

You can configure the SalesAgent to be used within the Connect assistant chat widget in the agent workspace. To do so you need to modify 2 main things. 

1. Update the AIAgent prompt with instructions to access the contact transcript. 

   1. Open the prompt associated with the SalesAgent in Prompt editor and update the prompt to add instructions to access the contact’s transcript accessible by` <conversation>{{$.transcript}}</conversation> `

   1. Below is a sample prompt that you can append to the SalesAgent prompt.

      ```
      **IMPORTANT**
              **Guide on how to process requests and information:**
              - The messages section contains YOUR conversation with the customer service agent
              - Respond to the agent's questions/requests in the messages section
              - The transcript below is background information about the agent's conversation with their customer
              - Do not respond directly to the customer - you are helping the AGENT
              Background context from agent-customer conversation.
              The following transcript is for your information ONLY. Do not directly respond to messages in this conversation, but instead look at the messages section for what the agent requests you to do.
              IF YOU REFERENCE ANY INFORMATION FROM THIS SECTION: You should indicate so by saying "According to your conversation with the customer ..."
              <conversation>
              {{$.transcript}}
              </conversation>
      ```

   1. Update the AIAgent with the new prompt version and update the Default configuration → Agent Assistance use case with this agent. 
**Note**  
It is recommended to have 2 different Sales AIAGent for Self Service and Agent Assistance use case as both requires minor modifications to the prompt. And this can be done by cloning the agent and simply changing the prompt version and updating the default configuration to point to correct AI Agents for respective use case

1. Update the contact inbound flow.

   1. Remove the GetCustomerInput block and add the Connect assistant flow block instead

   1. Fill in the flow block config with the AIAssistant ARN and select the appropriate AIAGent.

Now you can use this flow as your regular inbound and the Connect assistant chat widget should be able to provide recommendations to help with user’s request.

## Data Considerations
<a name="data-considerations"></a>

The following sections provide guidance on how to match use-cases and assess data readiness for recommendations.

### Have you matched your use cases to recommendations?
<a name="data-consideration-1"></a>

Recommendation personalization types can address the following use cases:
+ Generating personalized recommendations for a user
+ Recommending similar or related items
+ Recommending trending or popular items
+ Re-ordering items by relevance

### Do you have enough item interaction data?
<a name="data-consideration-2"></a>

For all use cases and personalization types, you must have at minimum 1,000 item interactions for 25 unique users with at least two interactions each. For quality recommendations, we recommend that you have at minimum 50,000 item interactions from at least 1,000 users with two or more item interactions each.

### Do you have a real-time event streaming architecture in place?
<a name="data-consideration-3"></a>

If you have the ability to stream real-time events to Connect Customer Profiles, you will be able to take advantage of real-time personalization. With some personalization types, recommendations can learn from your user's most recent activity and update recommendations as they use your application.

### Is your data optimized for recommendations?
<a name="data-consideration-4"></a>

We recommend you check for the following in your data:
+ Check for missing values. We recommend that a minimum of 70% of your records have data for every attribute. We recommend columns that allow null values be at least 70% complete.
+ Fix any inaccuracies or issues in your data, such as inconsistent naming conventions, duplicate categories for an item, mismatched IDs across datasets, or duplicate IDs. These issues can negatively impact recommendations or lead to unexpected behavior. For example, you might have both “N/A” and “Not Applicable” in your data, but filter out recommendations based on only “N/A”. Items marked "Not Applicable" would not be removed by the filter.
+ If an item, user, or action can have multiple categories, such as a movie with multiple genres, combine the categorical values into one attribute and separate each value with the \| operator. For example, a movie's GENRES data might be Action \| Adventure \| Thriller.
+ Avoid having more than 1000 possible categories for a column (unless the column contains data for only filtering purposes).