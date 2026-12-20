

# Connect an existing AWS Ops Agent for FinOps agent to Data Hub

An agent created before the preview doesn't read Data Hub yet.

**To connect an existing agent to Data Hub**

1. Open the AWS Ops Agent for FinOps console in the account that runs the agent.

1. On the **Agents** page, choose the agent to open it.

1. Choose the **Data Hub** tab.

1. Choose **Connect**.

**Note**  
Connecting an agent doesn't create a dataset. If the account has no **Active** dataset, the agent answers at the service and account level. To create one, see [Create a Data Hub dataset from the Data Hub page](gs-dataset.md).

After the dataset is **Active**, the agent answers at the individual resource level. If this agent is connected to an Agent Space in AWS Ops Agent, answers in AWS Ops Agent chat change the same way.