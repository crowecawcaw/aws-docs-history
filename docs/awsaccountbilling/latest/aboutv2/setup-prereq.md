

# Prerequisites for setting up Data Hub

Before you set up Data Hub, check the following.

Permissions  
Two identities need Data Hub actions: the person who creates datasets and the agent role that reads them. With the Data Hub permissions, a member account user can create a dataset for their own account, unless a service control policy denies `bcm-data-hub:CreateDataset`. For the actions each one needs, see [Identity-based policy examples for Data Hub](security-iam.md#sec-policies).

Organization-wide agent  
Agents run in a member account that you register as the delegated administrator, so users don't need access to the management account. Create the dataset in the management account. The dataset covers every account in your organization.  
For steps, see:  
+ [Set up Data Hub in the management account for organization-wide agents](setup-trusted.md)
+ [Create an organization-wide AWS Ops Agent for FinOps agent that uses Data Hub](gs-da.md)

Single-account agent  
You can run a single-account agent in any member account or in the management account. The agent reads the dataset in its own account, so create the dataset in that account. A dataset created in a member account covers that account alone. A dataset created in the management account covers the whole organization.  
For steps, see:  
+ [Set up Data Hub for a single account](gs-single.md)
+ [Connect an existing AWS Ops Agent for FinOps agent to Data Hub](gs-existing.md)

AWS Ops Agent  
To ask Data Hub questions in AWS Ops Agent chat, the Agent Space and the FinOps agent space must be in the same AWS account and in the US East (N. Virginia) Region. For steps, see [Use Data Hub from AWS Ops Agent chat](gs-create-ops-agent.md).

To create the dataset, see [Create a Data Hub dataset from the Data Hub page](gs-dataset.md).