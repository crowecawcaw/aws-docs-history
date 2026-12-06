

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Getting started with AWS Ops Agent for FinOps

To start using AWS Ops Agent for FinOps, sign in to the AWS Management Console, switch to the US East (N. Virginia) Region, and open the AWS Ops Agent for FinOps console page. Create your first agent with the creation wizard. The wizard creates the IAM roles the agent needs and attaches the required policies for you, so you can get started without configuring IAM manually. You can optionally connect Jira and Slack during creation so the agent can create tickets and post messages.

After the agent is created, open its web application to upload your initial context (an account-to-owner mapping and any organization-specific instructions such as known exceptions, prioritization rules, and review cadence), run your first query, and set up your first event-triggered cost anomaly detection automation. The agent acts only on the data sources and integrations you connect during setup.

If your team uses AWS Ops Agent, you can also ask cost questions from AWS Ops Agent chat. Create a FinOps agent space in this console, then add the FinOps specialist to your Agent Space in AWS Ops Agent and choose that FinOps agent space. For more information, see [Adding the FinOps specialist to AWS Ops Agent](connecting-to-ops-agent.md).

If your IAM administrator manages permissions centrally, or if you want to author the agent's roles and policies yourself, see the [AWS Ops Agent for FinOps IAM setup guide](setting-up.md) for the full list of IAM policies, roles, and trust relationships.