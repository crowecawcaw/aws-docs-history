

# Set up Data Hub for a single account

Use this setup to run an agent in the management account or in a member account. In the wizard, you create the dataset on the Data Hub step, then finish creating the agent.

A dataset created in a member account covers that account. A dataset created in the management account covers the whole organization.

For the Data Hub actions that the person who creates the dataset needs, see [Identity-based policy examples for Data Hub](security-iam.md#sec-policies).

**To set up Data Hub for a single-account agent**

1. Open the AWS Ops Agent for FinOps console in the account that runs the agent. On the **Agents** page, choose **Create agent**.

1. On **Step 4, Set up Billing and Cost Management tools**, if **Dataset status** shows **No dataset**, choose **Create dataset**.
**Note**  
When a dataset already exists in the account, **Dataset status** shows the status of that dataset, and **Create dataset** doesn't appear.

1. In the panel, enter a **Name**, choose `cost_usage` for **Schema name**, and (optional) add tags. For the field rules, see [Create a Data Hub dataset from the Data Hub page](gs-dataset.md).

1. Confirm that **Use Data Hub for this agent** is selected. The checkbox is available only after the account has a dataset. It's selected automatically when you create the dataset.

1. Choose **Next**, and finish the remaining steps. On **Review and create**, choose **Create agent**.

To use this agent from AWS Ops Agent chat, add the FinOps specialist to an Agent Space in the same account. For more information, see [Use Data Hub from AWS Ops Agent chat](gs-create-ops-agent.md).