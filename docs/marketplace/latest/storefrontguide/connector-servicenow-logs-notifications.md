

# Viewing logs and notifications

**Who:** Storefront Admin

After you save the field mapping, the **Logs & Notifications** step opens. All 3 steps, **Connect**, **Field Mapping**, and **Logs & Notifications**, show **Status** *Successful*.

The page opens on the **Requests** tab, which shows *No rows* until a buyer requests a product.

## What's on the page
<a name="connector-servicenow-s-page"></a>


| Item | Where | What it shows | 
| --- | --- | --- | 
| Connection status | Under Logs & Notifications | Connected and the Last check date and time. | 
|  |  |  | 
| Requests tab | Tab row | Requests the connector has received. Columns: Created, Request \#, Item \#, Order ID. Right after setup it shows No rows. | 
| Audit Log tab | Tab row | The connector's own audit log. Columns: Created, Action, Status, Details. Choose \+ at the start of a row to expand it. | 
| Failed Tickets tab | Tab row | Right after setup it shows (0). | 
| Rows per page | Bottom of each table | Number of rows shown (default 10). | 

## Check the audit log
<a name="connector-servicenow-check-audit-log"></a>

Choose the **Audit Log** tab. Right after setup it shows 2 entries:


| Action | Status | 
| --- | --- | 
| Connection Test | SUCCESS | 
| ServiceNow Setup Completed | SUCCESS | 

**ServiceNow Setup Completed** is what the connector created in your instance. When the connector connects, it puts its API key and universally unique identifier (UUID) into ServiceNow. It uses the same ServiceNow account that you signed in with. That's how your instance proves which connector is calling. For more information about what was set up, see [Checking the setup in ServiceNow](connector-servicenow-check-was-set-up-servicenow.md).

As requests come in, the **Requests** tab and the **Audit Log** fill in. They show the connection test and the objects that the connector set up. They also show every ticket that it opened.