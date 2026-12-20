

# Analyzing resource-level costs using Data Hub

**Note**  
This is prerelease documentation for a service in preview release. It is subject to change.

Data Hub is a feature of AWS Billing and Cost Management that provides agents with a SQL-based managed data layer over cost and usage data. You create a dataset of your cost and usage data in Data Hub, and the agent queries the dataset.

In public preview, AWS Ops Agent for FinOps (formerly AWS FinOps Agent) queries Data Hub to attribute cost to individual resources, charge spend back to the teams that own the resources, and track how unit cost moves over time, without a dedicated cost data pipeline for you to build or maintain.

AWS provisions the data, refreshes it, stores it in AWS-managed storage, and maintains the schema as new services, commitments, and charge types appear on the bill. Data Hub is offered at no charge during public preview.

If your team uses AWS Ops Agent, you can also ask these questions in AWS Ops Agent chat. For more information, see [Use Data Hub from AWS Ops Agent chat](gs-create-ops-agent.md).

**Topics**
+ [When to use Data Hub for resource-level cost analysis](use-data-hub.md)
+ [Data Hub concepts and terms](what-is-concepts.md)
+ [Which accounts and billing views a Data Hub dataset covers](hiw-scope.md)
+ [Prerequisites for setting up Data Hub](setup-prereq.md)
+ [Connect AWS Ops Agent for FinOps to Data Hub](gs-create.md)
+ [Turn off Data Hub for one AWS Ops Agent for FinOps agent](q-turnoff.md)
+ [Tag a Data Hub dataset to control access](mg-edit.md)
+ [Delete a Data Hub dataset](mg-delete.md)
+ [How Data Hub returns query results and row limits](q-results.md)