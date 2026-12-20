

# Create an organization-wide AWS Ops Agent for FinOps agent that uses Data Hub

After you set up the management account, create the agent in the delegated administrator account. For the management account setup, see [Set up Data Hub in the management account for organization-wide agents](setup-trusted.md).

A delegated administrator account can't create an organization-wide dataset. In the agent wizard, the Data Hub step shows the **Use Data Hub for this agent** checkbox but no **Create dataset** button. The agent reads the dataset in your management account.

**To create an organization-wide agent that uses Data Hub**

1. Sign in to the delegated administrator account and open the AWS Ops Agent for FinOps console. On the **Agents** page, choose **Create org-wide agent**.

1. On **Step 3, Set up Billing and Cost Management tools**, keep **Use Data Hub for this agent** selected. It's selected by default.

1. Finish the remaining steps. On **Review and create**, choose **Create agent**.

To use this agent from AWS Ops Agent chat, add the FinOps specialist to an Agent Space in the delegated administrator account. An organization-wide FinOps agent space answers for every account in your organization. For more information, see [Use Data Hub from AWS Ops Agent chat](gs-create-ops-agent.md).