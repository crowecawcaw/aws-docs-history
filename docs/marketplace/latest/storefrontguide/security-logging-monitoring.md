

# Security event logging and monitoring

AWS Marketplace Storefront records activity in several places. Check them often. Also check them after any change to who has access:
+ **Notifications** – The bell in the console header shows alerts, such as a file that was refused. The Notification Center keeps all of them in one place. See [Notification Center](notification-center.md).
+ **API key history** – The **All keys and history** tab keeps each key and what it did. It keeps them even after you revoke a key. See [Managing API keys](api-keys.md).
+ **Approval history** – The **Approval History** tab lists each approval request and its result. See [Setting up the approval workflow](approval-workflow.md).
+ **Connector logs** – The ServiceNow and HubSpot connectors keep logs of what they do. See [Viewing logs and notifications](connector-servicenow-logs-notifications.md) and [Managing the HubSpot connection](connector-hubspot-manage-connection.md).
+ **AWS CloudTrail** – CloudTrail in your AWS account can show the calls that AWS Marketplace Storefront makes with the role.