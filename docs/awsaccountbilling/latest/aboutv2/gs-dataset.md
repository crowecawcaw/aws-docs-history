

# Create a Data Hub dataset from the Data Hub page

You can create a dataset on the Data Hub page at any time, whether or not an agent exists. To create a dataset, you need the Data Hub actions for the person who creates it, described in [Identity-based policy examples for Data Hub](security-iam.md#sec-policies).

**To create a dataset**

1. Open the AWS Billing and Cost Management console in the account that holds the dataset, and choose **Data Hub** in the navigation pane.

1. Choose **Create dataset**.

1. For **Name**, enter a name of 1 to 64 characters, using lowercase letters, digits, and underscores and starting with a letter or a digit. AWS Ops Agent for FinOps reads the name when it lists datasets.

1. For **Schema name**, choose `cost_usage`.

1. (Optional) For **Tags**, add a key and value. A dataset can have up to 50 tags.

1. Choose **Create dataset**.

**Important**  
Provisioning takes up to 24 hours. When agents can query the dataset, **Status** shows **Active**.

**Note**  
If provisioning doesn't finish, **Status** shows **Failed**, and the status reason on the dataset detail page says why. A dataset that hasn't finished provisioning still counts against the quota of one dataset per account. Read the status reason, delete the dataset, and create it again. If the same reason repeats, contact AWS Support.

On the **Data Hub** page, choose the dataset name to open its detail page, which reports the following:


**Dataset detail page fields**  

| Field | What it reports | 
| --- | --- | 
| Status | The dataset status, which reads Provisioning, Active, or Failed, with the status reason beside it when provisioning didn't complete. An Active dataset returns to Provisioning when AWS finds a problem with the data. Agents can't query it until it's Active again. | 
| Schema name | cost\_usage. | 
| Data | The period the dataset covers, which is 13 months of resource-level cost and usage in the AWS Cost and Usage Report (CUR) 2.0 schema. | 
| Last refreshed | When the data behind an answer was last updated. | 
| Tags | The tags on the dataset, with Manage tags to change them. | 

You can change the name and the tags after creation. Choose **Edit** on the dataset detail page. A change to the name or the tags leaves the provisioned data in place. The schema, the coverage, and the account are fixed at creation. To change any of those, delete the dataset and create a new one. The new dataset loads 13 months of history again, which takes up to 24 hours.

**Note**  
The dataset detail page doesn't list the agents that read the dataset. For an organization-wide agent, the agents run in the delegated administrator account, so the management account can't see them.