

# Connecting ServiceNow

**Who:** Storefront Admin

The ServiceNow connector has 3 steps, shown across the top of the connector page: **Connect** (*Configure ServiceNow credentials*) → **Field Mapping** (*Map AWS Marketplace Storefront fields to*) → **Logs & Notifications** (*View activity and notifications*). Each starts with **Status** *Pending*.

## Add the connector
<a name="connector-servicenow-add-connector"></a>

1. In AWS Marketplace Storefront, go to **Organizations** → **Connectors**: open the **Organizations** page, then choose the **Connectors** tab (next to **General**, **Team**, **SSO Configuration**, **Advanced**, and **Storefront Template**). The **Connectors** list shows any connectors you already have, with **Application**, **Account**, **Status**, **Inbound**, **Outbound**, and **Action** columns.

1. Choose **\+ Add Connector**. The **Cloud connectors** list opens.

1. In **Search for apps**, type *ServiceNow*.

1. Next to **ServiceNow**, choose **Connect**. The ServiceNow setup page opens on the **Connect** step.

## Enter the ServiceNow connection details
<a name="connector-servicenow-enter-servicenow-connection-details"></a>

Under **ServiceNow Connection**, fill in the form:


| Field | What to enter | 
| --- | --- | 
| Account list (top of the form, no label) | Select the account for this connector. | 
| Instance Name | Enter the name of your ServiceNow instance (for example, your-instance). | 
| Client ID (Optional) | Leave blank unless your instance requires OAuth (Only needed if your instance requires OAuth). | 
| Client Secret (Optional) | Leave blank unless your instance requires OAuth. | 
| Username | Enter the username of the ServiceNow service account the connector authenticates as. | 
| Password | Type that account's password. | 

## Save and get the connector keys
<a name="connector-servicenow-save-get-connector-keys"></a>

1. Choose **Save**. A **Connector created** message appears, and the **Save** button becomes **Update**.

1. Saving creates the connector's own **API Key** and **UUID**. They appear under *Configure these keys in your ServiceNow instance for webhook callbacks:*, each with a copy icon.
   + These are the credentials ServiceNow uses to call Storefront back when a request is approved. Both are needed, and they are checked together.
   + The key belongs to this connector alone, so a call carrying it can act only on your organization's tickets.
   + The connector keeps them and, when it connects, puts them into your ServiceNow instance for you (see [Viewing logs and notifications](connector-servicenow-logs-notifications.md) and [Checking the setup in ServiceNow](connector-servicenow-check-was-set-up-servicenow.md)).

1. After saving, the **Client Secret** and **Password** fields show *A secret is stored. Leave blank to keep it.* and *A password is stored. Leave blank to keep it.*

## Test the connection
<a name="connector-servicenow-test-connection"></a>

1. Choose **Test Connection**. The connector authenticates against your live instance.

1. A **Connection successful** message appears, and the **Connect** step shows **Status** *Successful*.

1. Choose **Next Step**. *Loading field mapping...* appears, and the **Field Mapping** step opens.