

# Integrating AWS Ops Agent with Cloud Intelligence Dashboards

The Ops Agent Spaces, Insights & Statistics Dashboard shows how AWS Ops Agent is used across your accounts, Regions, and AWS organizations. The dashboard is part of the Cloud Intelligence Dashboards framework, which is AWS guidance that you deploy in your own account.

## When to use the dashboard
<a name="when-to-use-the-dashboard"></a>

AWS Ops Agent publishes [Amazon CloudWatch metrics](configuring-integrations-and-knowledge-vended-logs-and-metrics.md) for each [Agent Space](about-aws-devops-agent-what-are-devops-agent-spaces.md). It publishes usage metrics every 5 minutes, and other metrics when the event happens, such as when an investigation ends. Use these metrics to track usage and to create alarms.

If you manage AWS Ops Agent across many accounts, Regions, or organizations, use the dashboard to see them in one place and to get more detail about investigations and chats than the metrics give. By default, the dashboard collects data once a day, mainly from the journal that the agent writes while it works.

## Before you deploy the dashboard
<a name="before-you-deploy-the-dashboard"></a>

Review how the dashboard accesses and stores your data, so that you can decide who can see it. The dashboard uses read-only access and doesn't change your Agent Spaces. By default, it stores chat and finding text in your Data Collection account, so limit who can access its data.

To see what the dashboard shows, see [Ops Agent Spaces, Insights & Statistics Dashboard](https://docs.aws.amazon.com/guidance/latest/cloud-intelligence-dashboards/oasis-dashboard.html) in the Cloud Intelligence Dashboards documentation. To deploy it, see [Deployment](https://docs.aws.amazon.com/guidance/latest/cloud-intelligence-dashboards/oasis-dashboard.html#deployment).