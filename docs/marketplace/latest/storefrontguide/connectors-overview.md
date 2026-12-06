

# Connector overview

Connectors link AWS Marketplace Storefront to the other systems that your teams use. Connectors come in 4 kinds: customer relationship management (CRM), procurement catalog, notifications and collaboration, and IT service management.

The **Connectors** tab lists the connectors that you set up. Its table has the columns **Application**, **Account**, **Status**, **Inbound**, **Outbound**, and **Action**. To manage a connector, choose the action menu in its row. To add a new connector, choose **\+ Add Connector**.

## Available connectors
<a name="connector-overview-available-connectors"></a>

You can use the connectors in the following table.


| Category | Connector | Purpose | Data flow | 
| --- | --- | --- | --- | 
| CRM | AWS Partner Customer Engagement (ACE) | Co-selling opportunity sync with AWS | Bidirectional | 
| Procurement catalog | Amazon Business | Imports Amazon Business products and prices into one storefront and adds a Buy button that sends buyers to Amazon Business | Inbound | 
| CRM | HubSpot | CRM integration for deal and contact sync | Bidirectional | 
| Notifications and collaboration | Slack | Sends storefront and deal notifications to a Slack workspace | Outbound | 
| IT service management | ServiceNow | Opens a ServiceNow ticket for each storefront purchase request, lets procurement approve it in ServiceNow, and tells the seller to send the private offer | Bidirectional | 

## How connectors work
<a name="connector-overview-how-connectors-work"></a>

Connectors work in the following stages:

1. **Connect** – Sign in to the external system with credentials.

1. **Configure** – Map fields between AWS Marketplace Storefront and the external system.

1. **Activate** – Turn on data sync.

After you activate a connector, it runs on its own, based on its triggers. A trigger is a real-time event or a scheduled sync.

The Amazon Business connector doesn't use field mapping. You enter API credentials, test the connection, and bind the connector to one storefront. For more information about the Amazon Business connector, see [Amazon Business connector](connector-amazon-business.md).

## To manage connectors
<a name="connector-overview-to-manage-connectors"></a>

1. Choose your profile avatar in the top-right corner.

1. Choose **Organization Settings**.

1. Choose the **Connectors** tab.

1. The page shows each connector with its current status:
   + **Connected** – Active and syncing.
   + **Disconnected** – Configured but not active.
   + **Not configured** – Available but not set up.

1. To configure or manage a connector, choose it.

## Common connector actions
<a name="connector-overview-common-connector-actions"></a>

You can take the following actions on a connector:
+ **Connect** – Enter credentials and make the connection.
+ **Test Connection** – Check that the connection works.
+ **Configure** – Set up field mappings and sync rules.
+ **Disconnect** – Remove the connection. This doesn't delete synced data.
+ **View Logs** – See sync history and errors.

## Notes
<a name="connector-overview-notes"></a>

Keep the following in mind when you work with connectors:
+ You configure each connector at the organization level, and it applies to all accounts and storefronts in the organization. The exception is the Amazon Business connector, which you bind to one storefront. Its imported products and prices appear only in that storefront.
+ AWS Marketplace Storefront encrypts connector credentials and stores them safely.
+ If a connector hits errors, it tries again on its own. If the errors continue, you get notifications.

## Related topics
<a name="connector-overview-related-topics"></a>
+ [Amazon Business connector](connector-amazon-business.md)
+ [Notification Center](notification-center.md)