

# Delete a Data Hub dataset

**Warning**  
Deleting the dataset stops every agent that reads it from answering at the individual resource level. If you create the dataset again, it loads 13 months of history again, which takes up to 24 hours.

**Before you delete**
+ The confirmation doesn't list the agents that use the dataset.
+ If your agents run in a delegated administrator account, you can't see those agents from the management account.
+ AWS doesn't notify the teams that use agents in other accounts when you delete a dataset. Ask your FinOps team who uses AWS Ops Agent for FinOps, including through the FinOps specialist in AWS Ops Agent, and tell those teams before you delete the dataset.

**To delete a Data Hub dataset**

1. Open the [AWS Billing and Cost Management console](https://console.aws.amazon.com/billing/home#/bills) in the account that holds the dataset, and choose **Data Hub** in the navigation pane.

1. On the **Data Hub** page, choose the dataset name.

1. Choose **Delete**.

1. To confirm, type `delete` in the text field, then choose **Delete**.

Without the dataset, agents keep answering cost, anomaly, and optimization questions from AWS Cost Explorer and their other AWS APIs, but without detail at the individual resource level. Each agent's Data Hub preference and its connection stay in place, so the delegated administrator account needs no change when you create a dataset again. Teams that use agents in other accounts see that the dataset is gone on the agent's **Data Hub** tab, or notice that answers return less detail.

**Note**  
You can delete a dataset only on the Data Hub page in the AWS Billing and Cost Management console, in the account that holds the dataset. You can't delete a dataset from AWS Ops Agent for FinOps or from AWS Ops Agent.  
Disconnecting Data Hub on an agent's **Data Hub** tab removes that agent's Data Hub connection. That one agent stops answering at the individual resource level, and the dataset stays in place. See [Turn off Data Hub for one AWS Ops Agent for FinOps agent](q-turnoff.md).