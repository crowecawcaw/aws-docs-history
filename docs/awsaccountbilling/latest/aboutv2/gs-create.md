

# Connect AWS Ops Agent for FinOps to Data Hub

To use AWS Billing and Cost Management Data Hub with AWS Ops Agent for FinOps, you create a dataset and then connect an agent to the dataset. Creating an agent doesn't create a dataset.

Setting up Data Hub takes two parts:

1. Create a dataset. You can create it on the Data Hub page in the AWS Billing and Cost Management console, during organization-wide setup in the management account, or in the creation wizard in the AWS Ops Agent for FinOps console when you create a single-account agent.

   Create the dataset in the management account for an organization-wide agent, or in the agent's own account for a single-account agent. For steps, see [Create a Data Hub dataset from the Data Hub page](gs-dataset.md).

1. Connect an agent to the dataset. When you create an agent, select **Use Data Hub for this agent** in the wizard. For an agent you already have, choose **Connect** on the agent's **Data Hub** tab. For the wizard, see [Creating an agent](https://docs.aws.amazon.com/finops-agent/latest/userguide/creating-an-agent.html) in the *AWS Ops Agent for FinOps User Guide*.

Choose the setup for the type of agent that you run:
+ Organization-wide agent: see [Set up Data Hub in the management account for organization-wide agents](setup-trusted.md), and then [Create an organization-wide AWS Ops Agent for FinOps agent that uses Data Hub](gs-da.md).
+ Single-account agent: see [Set up Data Hub for a single account](gs-single.md).
+ Existing agent: see [Connect an existing AWS Ops Agent for FinOps agent to Data Hub](gs-existing.md).

For more setup tasks, see the following topics:
+ [Create a Data Hub dataset from the Data Hub page](gs-dataset.md)
+ [Use Data Hub from AWS Ops Agent chat](gs-create-ops-agent.md)