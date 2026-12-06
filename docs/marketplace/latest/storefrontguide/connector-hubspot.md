

# HubSpot connector

Use the HubSpot connector to sync your HubSpot deals, companies, and related details with AWS Marketplace Storefront. You can also create and update **AWS co-sell (ACE) opportunities** from a HubSpot deal. ACE is the AWS Partner Customer Engagement program.

This page walks through the **entire** end-to-end setup, field by field. The following table lists its main sections.


| \# | Section | What you'll do | 
| --- | --- | --- | 
| 1 | [Overview and prerequisites](#connector-hubspot-overview-prerequisites) | Understand the flow; complete every prerequisite | 
| 2 | [Connecting HubSpot](connector-hubspot-connect-hubspot.md) | Run the 4-step connection wizard | 
| 3 | [Mapping HubSpot fields to ACE](connector-hubspot-map-fields-complete-reference.md) | Map every field, list, and stage | 
| 4 | [Preparing the HubSpot deal card](connector-hubspot-prepare-hubspot-deal-card.md) | Add the controls to submit and track | 
| 5 | [Creating records and submitting an opportunity](connector-hubspot-create-records-submit-opportunity.md) | Build company, contacts, deal; submit | 
| 6 | [Keeping opportunities in sync](connector-hubspot-keep-opportunities-sync.md) | Auto-sync, approval, and stage progression | 
| 7 | [Handling errors and lost deals](connector-hubspot-handle-errors-lost-deals.md) | Fix validation errors; close as lost | 
| 8 | [Managing the HubSpot connection](connector-hubspot-manage-connection.md) | Add fields, activity log, disconnect | 

## Overview and prerequisites
<a name="connector-hubspot-overview-prerequisites"></a>

Before you connect HubSpot, read what the connector does and complete every prerequisite.

### What the connector does
<a name="connector-hubspot-connector"></a>
+ **Creates the HubSpot properties it needs** for you during setup.
+ **Submits co-sell (ACE) opportunities to AWS** from a HubSpot deal. You get an opportunity ID from AWS, and the connector writes it back onto the deal.
+ **Keeps records in sync**, amount, close date, stage, next step, comments, and more stay aligned.

Data can flow **both ways** (bidirectional) or **one way** (HubSpot → AWS only) based on your business case.

### Prerequisites: complete all of these first
<a name="connector-hubspot-prerequisites-complete-all-these-first"></a>

1. **Accounts & permissions**
   + HubSpot account with **API access** (Professional or Enterprise tier).
   + **Super Admin** in HubSpot (needed to create/manage deal, company, and contact properties).
   + **Owner or Admin** role at your Storefront organization level.
   + A **Seller Account** configured and linked to your organization. For more information about seller accounts, see [Connecting your AWS Marketplace accounts](connecting-your-account.md).
**Note**  
**Use the right account.** The connector is tied to the email you use during setup. Before you start, sign in with the account that you want to own the integration.

1. **Register at least one Solution in AWS Partner Central**

   The connector reads your solutions from AWS. It offers them in **ACE Solutions** on each deal. If your Partner Central account has no registered solution, the list is empty. You must then map **Other solution description** in the **Project** section of the field mapping instead. It becomes required. To use **ACE Solutions**, create a solution in **AWS Partner Central → Solutions** before you start.

1. **Set up the AWS ACE connector first (recommended)**

   Co-sell submission relies on the ACE connection. Set it up before HubSpot:

   1. In the top-right corner, choose your profile, then choose **Organization Settings**. On the **Connectors** tab, choose **Create Connector → AWS ACE**.

   1. Select the **AWS account** configured for this organization.

   1. Choose **Test Connection**, then **Generate Keys → Save**.

   1. Decide the **sync direction** now. For a brand-new HubSpot account with no custom properties, leave it **Bidirectional** for the first sync.

## Related topics
<a name="connector-hubspot-related-topics"></a>
+ [Connector overview](connectors-overview.md)
+ [AWS ACE connector](connector-aws-ace.md)
+ [Automated offers](concepts-storefront.md#automated-offers)