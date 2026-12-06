

# PagerDuty integration

Connect AWS Quick to your PagerDuty system to manage incidents, alerts, schedules, and on-call rotations. You can perform these actions without leaving your AWS Quick environment. For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## What you can do
<a name="pagerduty-integration-capabilities"></a>

With PagerDuty integration, you can perform actions within your PagerDuty systems through the PagerDuty API.

**Connector**  
Create, update, and manage incidents, alerts, schedules, and escalation policies through the PagerDuty API.

## Set up PagerDuty integration
<a name="pagerduty-integration-setup"></a>

Follow these steps to connect AWS Quick to your PagerDuty system.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Create**, and then choose **Cloud connector**.

1. Find and choose **PagerDuty**.

1. Fill in the integration details:
   + **Name** - Enter a descriptive name for your PagerDuty integration.
   + **Description** (Optional) - Describe the purpose of this integration.

1. Choose your connection type:
   + **User authentication** - OAuth for individual user access to PagerDuty.
   + **Service authentication** - API key-based authentication for service-to-service access.

1. Fill in the connection settings based on your selected authentication method (either user or service).

1. Choose **Create and continue**. Choose users to share the integration with, and then choose **Next**.

### What happens next
<a name="pagerduty-integration-setup-results"></a>

After you complete the setup, your PagerDuty integration appears in the integrations list. You can use it in AWS Quick workflows, automations, and AI agents.

## Manage PagerDuty integrations
<a name="pagerduty-integration-management"></a>

You can perform these management tasks for your PagerDuty integrations:
+ **Edit integration** - Update authentication settings or PagerDuty configuration.
+ **Share integration** - Make the integration available to other users in your organization.
+ **Delete integration** - Remove the integration and revoke authentication.