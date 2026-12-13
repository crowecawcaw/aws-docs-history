

AWS Ops Agent for FinOps is in preview release and is subject to change.

# What is AWS Ops Agent for FinOps (preview)?

**Note**  
**Powered by Amazon Bedrock**: AWS Ops Agent for FinOps is built on Amazon Bedrock and includes [automated abuse detection](https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html) implemented in Amazon Bedrock to enforce safety, security, and the responsible use of AI.

AWS Ops Agent for FinOps (formerly AWS FinOps Agent) brings FinOps expertise to AWS Ops Agent as a specialist. It monitors costs, investigates anomalies, and finds savings across your AWS accounts, for FinOps practitioners and finance teams.

You can use AWS Ops Agent for FinOps in two ways. Use its own console and web application to create an agent space, chat with the agent, run automations and recurring reports, and connect Jira and Slack. Or, if your team uses AWS Ops Agent, add the FinOps specialist to an Agent Space in AWS Ops Agent and ask cost questions in AWS Ops Agent chat; the connected FinOps agent space answers them. For more information, see [Adding the FinOps specialist to AWS Ops Agent](connecting-to-ops-agent.md).

AWS Ops Agent for FinOps provides:
+ **Event-triggered investigation.** Configure the agent to listen for AWS Cost Anomaly Detection events or AWS Budgets alert thresholds and produce a consolidated investigation report, delivered to Jira or Slack.
+ **Cost inquiry in natural language.** Ask cost questions about your workloads and get answers using your cost and usage data.
+ **Recurring cost reporting.** Schedule recurring cost reports (for example, daily, weekly, or monthly) rendered in a downloadable, presentation-ready format in HTML, PDF, or PPT.
+ **Optimization opportunities in one place.** Pull recommendations from AWS Cost Optimization Hub and AWS Compute Optimizer, and summarize them into a Jira ticket so the engineering team can pick up the work in the tool they already use.
+ **Organization-wide coverage.** Read cost and usage data across every account in your AWS organization from your management account or a delegated administrator account, including accounts added later. For more information, see [Setting up organization-wide access and a delegated administrator](setting-up-organization-access.md).
+ **Resource-level cost attribution with Data Hub.** Connect the agent to a Data Hub dataset to attribute cost to individual resources, charge spend back to the teams that own them, and track unit cost over time, without building a cost data pipeline. For more information about Data Hub, see [Data Hub](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/data-hub.html) in the *AWS Billing User Guide*.
+ **Cost questions in AWS Ops Agent.** Add the FinOps specialist to an Agent Space in AWS Ops Agent, and engineers can ask cost questions in AWS Ops Agent chat while they work on an incident or a deployment. Answers come from the connected FinOps agent space and follow its permissions. For more information, see [Adding the FinOps specialist to AWS Ops Agent](connecting-to-ops-agent.md).
+ **Context files and memory.** Upload organization-specific context files. The agent applies them to its answers and remembers your preferences across sessions.

For how to use each feature, see [Chatting with AWS Ops Agent for FinOps](chatting-with-finops-agent.md), [Task management](task-management.md), and [Context files and memory](context-files-and-memory.md).

## Related services
<a name="related-services"></a>

AWS Ops Agent for FinOps integrates with AWS services that you permit during the [agent creation](creating-an-agent.md) process, or through the service-linked role for organization-wide agents. For the full list of IAM actions, see the [AWS Ops Agent for FinOps IAM setup guide](setting-up.md).
+ **AWS Cost Explorer**. Cost and usage data retrieval, forecasting, Savings Plans and Reserved Instance analysis.
+ **AWS Cost Anomaly Detection**. Anomaly monitoring and detection.
+ **AWS Cost Optimization Hub**. Optimization recommendations and savings estimates.
+ **AWS Compute Optimizer**. Detailed rightsizing and resource recommendations.
+ **AWS CloudTrail**. API activity logs for identifying infrastructure changes during anomaly investigations.
+ **AWS Organizations**. Organization-wide access and delegated administrator registration.
+ **AWS Ops Agent**. Connect an Agent Space in AWS Ops Agent to a FinOps agent space to answer cost questions in AWS Ops Agent chat. For more information, see [FinOps specialist](https://docs.aws.amazon.com/devopsagent/latest/userguide/specialists-finops-specialist.html) in the *AWS Ops Agent User Guide*.
+ **Data Hub**. A managed, SQL-based data layer over your cost and usage data that the agent queries for resource-level attribution, chargeback, and unit cost. For more information, see [Data Hub](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/data-hub.html) in the *AWS Billing User Guide*.

To get started, see [Creating an agent](creating-an-agent.md).