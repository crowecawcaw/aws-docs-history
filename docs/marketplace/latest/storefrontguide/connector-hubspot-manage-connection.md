

# Managing the HubSpot connection

After you set up the connector, you can add fields and read the activity log. You can also disconnect HubSpot.

## Add fields later
<a name="connector-hubspot-add-fields-later"></a>

1. On the **Connectors** tab, choose **⋮ → Edit** on **HubSpot Native**. It opens on **Configure** with all 4 steps complete.

1. In **Field mapping**, search for each field you want to add. Expand its row, and choose a **Source**. For example:
   + **AWS account ID**: choose **New field**, set **Object** to *Company*. Keep or edit the prefilled **Label** and **Internal name**.
   + **Additional comments**: choose **New field**, set **Object** to *Deal*, and turn on **Auto-sync**.

1. Choose **Save and apply**. The connector creates only the new fields in HubSpot and keeps your other mappings. The Activity Log shows **Field mapping saved**. (To keep working later without changing HubSpot, choose **Save draft** instead.)

1. Fill in the new properties in HubSpot with the property search box. Enter the account ID in **ACE AWS Account ID** on the company. Then enter text in **ACE Additional Comments** on the deal. Use the labels that you gave the new fields. The next scheduled sync sends the comments. It appears as an **auto synced** entry.

Reopening the mapping confirms the new properties and auto-sync settings are saved. Saving again reuses them without creating duplicates.

## Read the activity log
<a name="connector-hubspot-read-activity-log"></a>

On the **Configure** step, the **Activity Log** lists every connector action. An **Errors** tab is also there. Choose **\+** on any entry to see its data:
+ **Field mapping saved**, a saved mapping change
+ **Webhook received**, the event count and deal IDs from HubSpot
+ **ACE status updated** / **Referral created**, the opportunity reference and write-back values
+ **auto synced**, the fields a scheduled update sent (for example, amount and close date)
+ **auto sync skipped**, why a change wasn't sent (for example, `locked: Submitted`)
+ **Referral failed** (status *FAILURE*), a rejected submission with its full validation error

Entries that start with **API:** (for example, *API: get deal* or *API: patch deal*) are the individual HubSpot calls the connector makes.

## Disconnect
<a name="connector-hubspot-disconnect"></a>

On the **Connectors** tab, choose **⋮ → Edit** on **HubSpot Native** to open **Configure**, then choose **Disconnect**. This removes the connector. To connect again, start from **\+ Add Connector**.