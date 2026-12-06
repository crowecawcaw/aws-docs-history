

# Connect an existing agent

An agent created before the preview does not read Data Hub yet. Open the agent and connect it to Data Hub on its Data Hub tab.

1. Open the AWS Ops Agent for FinOps console in the account that runs the agent.

1. On the **Agents** page, choose the agent to open it.

1. Choose the **Data Hub** tab.

1. Choose **Connect**.

Connecting an agent does not create a dataset. If the account has no dataset, the agent answers at the service and account level until you create a dataset and the dataset is **Active**. After the dataset is **Active**, the agent answers at the individual resource level. If this agent is the FinOps agent space for an Agent Space in AWS Ops Agent, answers in AWS Ops Agent chat follow the same change.