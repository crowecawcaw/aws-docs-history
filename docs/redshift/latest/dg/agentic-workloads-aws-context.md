

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Best practices for AWS Context integration

Use AWS Context to give your agents one shared view of your Amazon Redshift data. Amazon Redshift publishes the metadata of every cluster and workgroup in your account and Region to the AWS Glue Data Catalog, with no crawlers or export jobs to maintain. AWS Context turns that metadata into a context graph. You create an Agent Context, connect it to your sources, and agents search it through Model Context Protocol (MCP) tools and APIs. Using AWS Context has three benefits:
+ **One place to search** – Agents search every cluster and workgroup together, instead of connecting to each one.
+ **Discovery stays off your warehouses** – Agents find tables in the catalog, so metadata queries don't compete with your production workloads.
+ **Definitions in one place** – You define a business term once, and every agent that uses the Agent Context reads the same definition.

Agents built with Amazon Bedrock AgentCore, AWS Quick, or any framework that supports MCP can use the Agent Context. The following best practices cover what is specific to Amazon Redshift. For general information about building and curating context, see [What is AWS Context and how it works](https://docs.aws.amazon.com/context/latest/userguide/what-is-service.html) in the *AWS Context User Guide*.

**Topics**
+ [How Amazon Redshift works with AWS Context](agentic-workloads-aws-context-how-it-works.md)
+ [Set up Amazon Redshift for AWS Context](agentic-workloads-aws-context-setup.md)