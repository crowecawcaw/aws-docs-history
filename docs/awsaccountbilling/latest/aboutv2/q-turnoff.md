

# Turn off Data Hub for one AWS Ops Agent for FinOps agent

The Data Hub setting is per agent. It's the only per-agent control over how much detail an agent returns. The account that runs the agent owns the setting.

Disconnect Data Hub from an agent when you want that agent to answer at the service and account level while other agents in your organization keep answering at the individual resource level.

**To turn off Data Hub for one agent**

1. Open the AWS Ops Agent for FinOps console in the account that runs the agent.

1. On the **Agents** page, choose the agent to open it.

1. Choose the **Data Hub** tab.

1. Choose **Disconnect**.

Disconnecting removes that agent's Data Hub connection. Every dataset stays in place, and no other agent changes. If the agent is connected to an Agent Space in AWS Ops Agent, answers in AWS Ops Agent chat also return detail at the service and account level. To connect the agent again, see [Connect an existing AWS Ops Agent for FinOps agent to Data Hub](gs-existing.md).