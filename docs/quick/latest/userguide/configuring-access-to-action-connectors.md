

# Configuring access to action connectors in AWS Quick

With action connector access, you can set up the *action connectors* that need administrator setup. With an action connector, you can call an application or service to take an action. You set up two kinds in **Manage account**, under **Permissions**:
+ On the **AWS actions** tab, you create AWS service connectors, which call AWS services such as Amazon Bedrock, Amazon Textract, and Amazon Comprehend with an AWS Identity and Access Management (IAM) role. You share them with users and groups, and they work only in AWS Quick Automate.
+ On the **AWS Agent Registry** tab, you link one Agent Registry. Users then see its remote Model Context Protocol (MCP) servers as connector cards on the **Connectors** page and create connectors from them. These connectors work in chat, agents, apps, AWS Quick Flows, and AWS Quick Research.

For the action connectors that people create themselves, see [Connectors](integrations-connectors.md).

**Topics**
+ [Configuring access to AWS service connectors](configuring-access-to-aws-service-connectors.md)
+ [Configuring access to AWS Agent Registry](configuring-access-to-aws-agent-registry.md)