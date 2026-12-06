

# Tracking the request

**Who:** Storefront Admin

## Review the connector's audit log
<a name="connector-servicenow-review-connector-s-audit-log"></a>

1. In AWS Marketplace Storefront, open **Organizations** → **Connectors** → **ServiceNow**.

1. Under **Logs & Notifications** (status **Connected**), choose the **Audit Log** tab. It lists each event with **Created**, **Action**, **Status**, and **Details**, for example:


| Action | Status | Details | 
| --- | --- | --- | 
| Ticket Created | SUCCESS | Order ID: followed by the order ID | 
| Connection Test | SUCCESS | – | 
| ServiceNow Setup Completed | SUCCESS | – | 

The audit log records the connection test, the objects the connector provisioned, and every ticket it opened. The panel also has **Requests** and **Failed Tickets** tabs (for example, *Requests (1)* and *Failed Tickets (0)*).