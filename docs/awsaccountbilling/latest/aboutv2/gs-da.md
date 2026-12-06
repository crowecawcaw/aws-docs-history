

# Create an organization-wide agent

In the delegated administrator account, after you set up the management account, you create the agent that reads the dataset. A delegated administrator account cannot create an organization-wide dataset, so the Data Hub step in its agent wizard carries the setting and no **Create dataset** button. The agent reads the dataset in your management account.

1. Sign in to the delegated administrator account and open the AWS Ops Agent for FinOps console. On the **Agents** page, choose **Create org-wide agent**.

1. On **Step 3, Set up Billing and Cost Management tools**, leave **Use Data Hub for this agent** selected. The checkbox is selected by default.

1. Finish the remaining steps and, on the **Review and create** step, choose **Create agent**.

To ask questions about this agent's data from AWS Ops Agent chat, add the FinOps specialist to an Agent Space in the delegated administrator account and choose this FinOps agent space. An organization-wide FinOps agent space answers for every account in your organization. For more information, see [Adding the FinOps specialist to AWS Ops Agent](https://docs.aws.amazon.com/finops-agent/latest/userguide/connecting-to-ops-agent.html).