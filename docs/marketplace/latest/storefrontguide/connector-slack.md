

# Slack connector

Use the Slack connector to send notifications and alerts from AWS Marketplace Storefront to channels in your Slack workspace.

## Prerequisites
<a name="slack-prerequisites"></a>
+ A Slack workspace where you have permission to install apps.
+ The Owner or Admin role at the organization level.

## To connect Slack
<a name="slack-to-connect-slack"></a>

1. In the top-right corner, choose your profile avatar, choose **Organization Settings**, then choose the **Connectors** tab.

1. Find **Slack** and choose **Connect**.

1. After you authorize your Slack workspace, the panel shows a **Connected** indicator with the workspace name and the permissions that you granted. To set up channels, choose **Next Step**.

## Configuration
<a name="slack-configuration"></a>

The following sections describe channel assignment and the notification format.

### Channel assignment
<a name="slack-channel-assignment"></a>

On the channel step, choose an **Account**, a **Notifications** type, a **Channel**, and a **Sync Frequency**: Instant, Daily, or Weekly. Choose **Add** to create the rule. Repeat for each rule, then choose **Save**.

The rules table has the columns in the following table.


| Account | Notifications | Channel | Sync Schedule | Sync Hour | Sync Day | Actions | 
| --- | --- | --- | --- | --- | --- | --- | 
| (account name) | (notification type) | (channel name) | (frequency) | (hour) | (day) | (action menu) | 

### Notification format
<a name="slack-notification-format"></a>

Slack notifications include:
+ Event type and severity
+ Key details (buyer name, amount, product)
+ Direct link to the relevant page in the Storefront console
+ Timestamp

## What triggers Slack notifications
<a name="slack-what-triggers-slack-notifications"></a>

The events in your organization's notification settings trigger Slack notifications. The Slack connector delivers them.

## To disconnect
<a name="slack-to-disconnect"></a>

1. Choose **Disconnect** in the connector settings.

1. Confirm. The Slack app stays in your workspace but stops getting messages.

To remove it fully, also uninstall the app from your Slack workspace settings.

## Related topics
<a name="slack-related-topics"></a>
+ [Connector overview](connectors-overview.md)
+ [Notification Center](notification-center.md)