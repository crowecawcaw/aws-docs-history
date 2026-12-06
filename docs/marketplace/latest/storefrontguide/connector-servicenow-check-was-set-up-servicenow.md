

# Checking the setup in ServiceNow

**Who:** ServiceNow admin

When the connector finishes setup (the audit log shows **ServiceNow Setup Completed**, see [Viewing logs and notifications](connector-servicenow-logs-notifications.md)), it has created 3 things in **your own** ServiceNow instance:


| What | Name in ServiceNow | What it's for | 
| --- | --- | --- | 
| System property | x\_feenix.approval\_endpoint | The endpoint ServiceNow calls when a request is approved | 
| System property | x\_feenix.api\_key | The connector's API key, one of the 2 headers AWS Marketplace Storefront checks on that call | 
| System property | x\_feenix.uuid\_key | The connector's universally unique identifier (UUID), the other header Storefront checks on that call | 
| Business rule | Feenix – approval callback | When an approver ticks the approval box, posts the order ID and ticket number back to Storefront | 

This chapter shows you where to find each one, how to add the properties by hand if the connector couldn't, and the catalog item and variables the connector writes into.

## Step 1: Find the 3 system properties
<a name="connector-servicenow-step-1-find-three-system"></a>

1. In ServiceNow, choose **All** in the top navigation bar.

1. In the filter box at the top of the menu, type *Properties*. The menu narrows to matching modules under **ALL RESULTS**.

1. Open **All Properties** under **System Properties**.
**Note**  
**Pick the right Properties module.** Several applications ship a **Properties** module (for example, under **Activity Subscriptions → Administration**, **App Engine → Configuration**, and **Certificate Based Authentication**), so the group name matters.

1. On the **System Properties** list, filter by **Name** so the list shows *Name starts with x\_feenix*.

1. Confirm that you see the following 3 rows. Each shows **Type** *string*, **Application** *Global*, and **Updated by** *admin*.


<table>
<thead>
  <tr><th>Name</th><th>Value</th></tr>
</thead>
<tbody>
  <tr><td><b>x_feenix.api_key</b></td><td>The connector's API key</td></tr>
  <tr><td><b>x_feenix.approval_endpoint</b></td><td>An HTTPS endpoint URL that contains <code>execute-api</code></td></tr>
  <tr><td><b>x_feenix.uuid_key</b></td><td>The connector's UUID</td></tr>
</tbody>
</table>


## Adding the properties by hand when the connector lacks admin rights
<a name="connector-servicenow-connector-s-account-has-no"></a>

If the ServiceNow account you connected (see [Connecting ServiceNow](connector-servicenow-connect-servicenow.md)) doesn't have admin rights, the connector can't write these properties. The connector tells you so on the connector page instead. Nothing else breaks, tickets keep being created, but a ServiceNow administrator must add the 3 properties by hand:

1. Choose **All**, type *Properties*, and open **System Properties → All Properties** (as in Step 1).

1. On the **System Properties** list, choose **New** (top-right corner).

1. On the **System Property, New record** form, fill in one property:


<table>
<thead>
  <tr><th>Field</th><th>What to enter</th></tr>
</thead>
<tbody>
  <tr><td><b>Name</b> *</td><td>The property name, for example <i>x_feenix.api_key</i></td></tr>
  <tr><td><b>Value</b></td><td>The value copied from the connector</td></tr>
  <tr><td><b>Type</b></td><td>For <b>x_feenix.api_key</b> and <b>x_feenix.uuid_key</b>, change it from <i>string</i> to <b>password2</b>, so only an administrator can read the value back. For <b>x_feenix.approval_endpoint</b>, leave it as <i>string</i>.</td></tr>
</tbody>
</table>


   The form also shows **Description**, **Choices**, **Ignore cache** (ticked), **Private**, **Read roles**, and **Write roles**; this example fills in only **Name**, **Value**, and **Type**. **Application** shows *Global*.

1. Choose **Submit**.

1. Repeat steps 2–4 so you have one row per name: **x\_feenix.approval\_endpoint**, **x\_feenix.api\_key**, and **x\_feenix.uuid\_key**.

## Step 2: Find the business rule
<a name="connector-servicenow-step-2-find-business-rule"></a>

1. Choose **All**, and in the filter box type *Business Rules*.

1. Open **Business Rules** under **System Definition**.

1. Filter the list by **Name** so it shows *Name contains Feenix*.

1. Confirm the rule **Feenix – approval callback** is listed, with:


<table>
<thead>
  <tr><th>Column</th><th>Value</th></tr>
</thead>
<tbody>
  <tr><td><b>Active</b></td><td><i>true</i></td></tr>
  <tr><td><b>Table</b></td><td><b>Options [sc_item_option]</b>, the Requested Item Variable table. That's where a ticked checkbox actually lands.</td></tr>
  <tr><td><b>Application</b></td><td><i>Global</i></td></tr>
  <tr><td><b>Order</b></td><td><i>100</i></td></tr>
</tbody>
</table>


**How the rule behaves:**
+ **When:** *after*, it runs after the record is written, **on insert and on update**. So a tick from the form and a tick from an automation both reach Storefront.
+ **What it sends:** exactly 2 fields, the **order ID** and the **ticket number**, and nothing else.
+ **How it authenticates:** it reads the endpoint, API key, and UUID from the three **x\_feenix** system properties described earlier.

You can open the rule's **Script** field to read the exact script the connector pastes in. It reads **x\_feenix.approval\_endpoint** and **x\_feenix.api\_key** with `gs.getProperty(...)`.

## Step 3: Check the catalog item and its variables
<a name="connector-servicenow-step-3-check-catalog-item"></a>

This is the other side of the field mapping (see [Mapping the ServiceNow fields](connector-servicenow-map-fields.md)), in your own ServiceNow instance. It's the catalog item you already have, or one Storefront helps you create.

1. Open the catalog item **AWS Marketplace Private Offer** (for example, from **Catalogs** *Service Catalog*, **Category** *Software*). Its **Short description** reads *Feenix-managed AWS Marketplace private offer request*.

1. Open its **Variables** list (*Catalog item = AWS Marketplace Private Offer*), sorted by **Order**.

1. Confirm the variables are there.They're ordered the way the ticket shows them: what was ordered, then who ordered it. Each is **Type** *Single Line Text*.


<table>
<thead>
  <tr><th>Order</th><th>Name</th><th>Question</th></tr>
</thead>
<tbody>
  <tr><td>100</td><td>product_id</td><td>Product Id</td></tr>
  <tr><td>200</td><td>order_id</td><td>Order Id</td></tr>
  <tr><td>300</td><td>aws_account_id</td><td>Aws Account Id</td></tr>
  <tr><td>400</td><td>storefront</td><td>Storefront</td></tr>
  <tr><td>500</td><td>purchase_price_tcv</td><td>Purchase Price Tcv</td></tr>
  <tr><td>600</td><td>private_offer_id</td><td>Private Offer Id</td></tr>
  <tr><td>700</td><td>short_description</td><td>Short Description</td></tr>
  <tr><td>800</td><td>request_date</td><td>Request Date</td></tr>
  <tr><td>900</td><td>product_title</td><td>Product Title</td></tr>
  <tr><td>1,000</td><td>requested_by</td><td>Requested By</td></tr>
  <tr><td>1,100</td><td>status</td><td>Status</td></tr>
  <tr><td>1,200</td><td>special_instructions</td><td>Special Instructions</td></tr>
  <tr><td>1,300</td><td>long_description</td><td>Long Description</td></tr>
  <tr><td>1,400</td><td>contract_start_date</td><td>Contract Start Date</td></tr>
  <tr><td>1,500</td><td>contract_end_date</td><td>Contract End Date</td></tr>
  <tr><td>1,600</td><td>contract_duration</td><td>Contract Duration</td></tr>
  <tr><td>1,700</td><td>agreement_id</td><td>Agreement Id</td></tr>
  <tr><td>1,800</td><td>acceptance_status</td><td>Acceptance Status</td></tr>
  <tr><td>1,900</td><td>acceptance_timestamp</td><td>Acceptance Timestamp</td></tr>
  <tr><td>2,000</td><td>eula_reference</td><td>Eula Reference</td></tr>
  <tr><td>2,100</td><td>acceptance_url</td><td>Acceptance Url</td></tr>
  <tr><td>2,200</td><td>offer_creation_date</td><td>Offer Creation Date</td></tr>
  <tr><td>2,300</td><td>offer_expiration_date</td><td>Offer Expiration Date</td></tr>
</tbody>
</table>
