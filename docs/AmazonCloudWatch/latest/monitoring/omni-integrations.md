

# Integrations in CloudWatch Omni

With integrations, you connect CloudWatch Omni to tools that your team already uses. You can send alert notifications to Slack and PagerDuty, ask the Omni agent questions in Slack, show what your code does on the application map, and hand investigations to an investigation agent.

You connect and manage integrations in **Settings**, on the **Integrations** page. Each connection applies to your whole space. One person connects, and everyone in the space can use the connection.

## Available integrations
<a name="omni-integrations-available"></a>

The following table lists the integrations that you can connect and what each one does.


| Integration | What you can do | Topic | 
| --- | --- | --- | 
| GitHub | See what each service does on the application map, and see pushes, pull requests, deployments, and workflow runs as change events. | [Connect GitHub](omni-connect-github.md) | 
| Slack | Send alert notifications to Slack channels, and ask the Omni agent questions in Slack. | [Connect Slack](omni-connect-slack.md) | 
| PagerDuty | Page your on-call responders through your PagerDuty services when an alert changes state. | [Connect PagerDuty](omni-connect-pagerduty.md) | 
| AWS DevOps Agent | Start a root cause investigation from an alert, a chart, or a thread. | [Investigate with the AWS DevOps Agent](omni-investigate-with-the-aws-devops-agent.md) | 
| AWS Partner agents | Start an investigation with an investigation agent from an AWS Partner. | [Investigate with AWS Partner agents](omni-investigate-with-partner-agents.md) | 

## How integrations work
<a name="omni-integrations-how-they-work"></a>
+ **Each topic lists its limits** – Each integration topic describes how many connections you can add and in which Regions the integration is available.
+ **Access profiles control use** – An alert or the Omni agent can use an integration only when its access profile has a grant for `cloudwatch:InvokeIntegration` on that integration. For information about access profiles, see [Access profiles](omni-access-profiles.md).
+ **You approve the access** – When you connect, you approve what the integration can access in the other tool. Each integration topic describes what Omni can read and do.

## Who can manage integrations
<a name="omni-integrations-who-can-manage"></a>

A member's grants decide whether they can connect, change, or disconnect an integration: the integration create, update, and delete actions. To see the targets of a connected integration, such as PagerDuty services, a member also needs `cloudwatch:ListIntegrationTargets`. For information about these actions, see [Custom grant actions](omni-custom-grant-actions.md).