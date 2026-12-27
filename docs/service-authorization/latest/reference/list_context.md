

# Actions, resources, and condition keys for AWS Context

AWS Context (service prefix: `context`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/context/latest/userguide/).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/context/latest/APIReference/).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/context/latest/userguide/security-iam.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/context/context.json) to retrieve structured authorization metadata.

**Topics**
+ [API operations defined by AWS Context](#list_context-operations)
+ [Actions defined by AWS Context](#list_context-actions-as-permissions)
+ [Permission-only actions for AWS Context](#list_context-permission-only-actions)
+ [Resource types defined by AWS Context](#list_context-resources-for-iam-policies)
+ [Condition keys for AWS Context](#list_context-policy-keys)

## API operations defined by AWS Context
<a name="list_context-operations"></a>

The following table maps API operations to the IAM actions they authorize. Only condition keys that have static values for the given API and action are listed; for the full set of condition keys supported by each action, see the [Actions table](#list_context-actions-as-permissions).




- **   AcceptCurationProposal  **
  - **IAM action:**  [context:AcceptCurationProposal](#list_context-action-AcceptCurationProposal) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   AgenticRetrieve  **
  - **IAM action:**  [context:AgenticRetrieve](#list_context-action-AgenticRetrieve) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   AgenticRetrieveStream  **
  - **IAM action:**  [context:AgenticRetrieveStream](#list_context-action-AgenticRetrieveStream) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   AssociateCurationPolicy  **
  - **IAM action:**  [context:AssociateCurationPolicy](#list_context-action-AssociateCurationPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CancelOntologyInduction  **
  - **IAM action:**  [context:CancelOntologyInduction](#list_context-action-CancelOntologyInduction) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CancelTask  **
  - **IAM action:**  [context:CancelTask](#list_context-action-CancelTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateAgentContext  **
  - **IAM action:**  [context:AssociateCurationPolicy](#list_context-action-AssociateCurationPolicy)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [context:CreateAgentContext](#list_context-action-CreateAgentContext)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [context:PassConnection](#list_context-action-PassConnection)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [context:TagResource](#list_context-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** context.amazonaws.com / **Access level:** Write

- **   CreateChangeSet  **
  - **IAM action:**  [context:CreateChangeSet](#list_context-action-CreateChangeSet) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateConnection  **
  - **IAM action:**  [context:CreateConnection](#list_context-action-CreateConnection)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [context:TagResource](#list_context-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** bedrock.amazonaws.com, context.amazonaws.com, glue.amazonaws.com / **Access level:** Write

- **   CreateCurationPolicy  **
  - **IAM action:**  [context:CreateCurationPolicy](#list_context-action-CreateCurationPolicy)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [context:TagResource](#list_context-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateCurationPolicyVersion  **
  - **IAM action:**  [context:CreateCurationPolicyVersion](#list_context-action-CreateCurationPolicyVersion) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateOntology  **
  - **IAM action:**  [context:CreateOntology](#list_context-action-CreateOntology)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [context:TagResource](#list_context-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   DeleteAgentContext  **
  - **IAM action:**  [context:DeleteAgentContext](#list_context-action-DeleteAgentContext) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteConnection  **
  - **IAM action:**  [context:DeleteConnection](#list_context-action-DeleteConnection) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteCurationPolicy  **
  - **IAM action:**  [context:DeleteCurationPolicy](#list_context-action-DeleteCurationPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteOntology  **
  - **IAM action:**  [context:DeleteOntology](#list_context-action-DeleteOntology) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteOntologyInduction  **
  - **IAM action:**  [context:DeleteOntologyInduction](#list_context-action-DeleteOntologyInduction) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteResourcePolicy  **
  - **IAM action:**  [context:DeleteResourcePolicy](#list_context-action-DeleteResourcePolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   DisassociateCurationPolicy  **
  - **IAM action:**  [context:DisassociateCurationPolicy](#list_context-action-DisassociateCurationPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   ExecuteSql  **
  - **IAM action:**  [context:ExecuteSql](#list_context-action-ExecuteSql) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetAgentContext  **
  - **IAM action:**  [context:GetAgentContext](#list_context-action-GetAgentContext) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetChangeSet  **
  - **IAM action:**  [context:GetChangeSet](#list_context-action-GetChangeSet) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetConnection  **
  - **IAM action:**  [context:GetConnection](#list_context-action-GetConnection) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCurationPolicy  **
  - **IAM action:**  [context:GetCurationPolicy](#list_context-action-GetCurationPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCurationProposal  **
  - **IAM action:**  [context:GetCurationProposal](#list_context-action-GetCurationProposal) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetOntology  **
  - **IAM action:**  [context:GetOntology](#list_context-action-GetOntology) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetOntologyInduction  **
  - **IAM action:**  [context:GetOntologyInduction](#list_context-action-GetOntologyInduction) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetResourcePolicy  **
  - **IAM action:**  [context:GetResourcePolicy](#list_context-action-GetResourcePolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetTask  **
  - **IAM action:**  [context:GetTask](#list_context-action-GetTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListAgentContexts  **
  - **IAM action:**  [context:ListAgentContexts](#list_context-action-ListAgentContexts) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListChangeSetOperations  **
  - **IAM action:**  [context:ListChangeSetOperations](#list_context-action-ListChangeSetOperations) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListChangeSets  **
  - **IAM action:**  [context:ListChangeSets](#list_context-action-ListChangeSets) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListConnections  **
  - **IAM action:**  [context:ListConnections](#list_context-action-ListConnections) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListCurationPolicies  **
  - **IAM action:**  [context:ListCurationPolicies](#list_context-action-ListCurationPolicies) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListCurationProposals  **
  - **IAM action:**  [context:ListCurationProposals](#list_context-action-ListCurationProposals) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListOntologies  **
  - **IAM action:**  [context:ListOntologies](#list_context-action-ListOntologies) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListOntologyInductions  **
  - **IAM action:**  [context:ListOntologyInductions](#list_context-action-ListOntologyInductions) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListTagsForResource  **
  - **IAM action:**  [context:ListTagsForResource](#list_context-action-ListTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListTasks  **
  - **IAM action:**  [context:ListTasks](#list_context-action-ListTasks) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   PutResourcePolicy  **
  - **IAM action:**  [context:PutResourcePolicy](#list_context-action-PutResourcePolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   PutTrace  **
  - **IAM action:**  [context:PutTrace](#list_context-action-PutTrace) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   RejectCurationProposal  **
  - **IAM action:**  [context:RejectCurationProposal](#list_context-action-RejectCurationProposal) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   SearchAgentContext  **
  - **IAM action:**  [context:SearchAgentContext](#list_context-action-SearchAgentContext) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   StartOntologyInduction  **
  - **IAM action:**  [context:CreateOntology](#list_context-action-CreateOntology)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [context:GetOntology](#list_context-action-GetOntology)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read
  - **IAM action:**  [context:StartOntologyInduction](#list_context-action-StartOntologyInduction)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [context:TagResource](#list_context-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   StartTask  **
  - **IAM action:**  [context:CreateChangeSet](#list_context-action-CreateChangeSet)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [context:StartTask](#list_context-action-StartTask)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write

- **   TagResource  **
  - **IAM action:**  [context:TagResource](#list_context-action-TagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   TraverseAgentContext  **
  - **IAM action:**  [context:TraverseAgentContext](#list_context-action-TraverseAgentContext) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   UntagResource  **
  - **IAM action:**  [context:UntagResource](#list_context-action-UntagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UpdateAgentContext  **
  - **IAM action:**  [context:PassConnection](#list_context-action-PassConnection)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [context:UpdateAgentContext](#list_context-action-UpdateAgentContext)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** context.amazonaws.com / **Access level:** Write

- **   UpdateChangeSet  **
  - **IAM action:**  [context:UpdateChangeSet](#list_context-action-UpdateChangeSet) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateConnection  **
  - **IAM action:**  [context:UpdateConnection](#list_context-action-UpdateConnection)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** bedrock.amazonaws.com, context.amazonaws.com, glue.amazonaws.com / **Access level:** Write

- **   UpdateCurationPolicy  **
  - **IAM action:**  [context:UpdateCurationPolicy](#list_context-action-UpdateCurationPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write



## Actions defined by AWS Context
<a name="list_context-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.




- **   [AcceptCurationProposal](https://docs.aws.amazon.com/context/latest/APIReference/API_AcceptCurationProposal.html)  **
  - **Description:** Grants permission to accept a curation proposal
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [AgenticRetrieve](https://docs.aws.amazon.com/context/latest/APIReference/API_AgenticRetrieve.html)  **
  - **Description:** Grants permission to retrieve ranked context from an agent context for a natural-language question
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [AgenticRetrieveStream](https://docs.aws.amazon.com/context/latest/APIReference/API_AgenticRetrieveStream.html)  **
  - **Description:** Grants permission to stream an answer to a natural language question from an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [AssociateCurationPolicy](https://docs.aws.amazon.com/context/latest/APIReference/API_AssociateCurationPolicy.html)  **
  - **Description:** Grants permission to associate a curation policy with an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [curation-policy\*](#list_context-resource-curation-policy) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CancelOntologyInduction](https://docs.aws.amazon.com/context/latest/APIReference/API_CancelOntologyInduction.html)  **
  - **Description:** Grants permission to cancel an ontology induction
  - **Resource types (\*required):** [ontology-induction\*](#list_context-resource-ontology-induction)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CancelTask](https://docs.aws.amazon.com/context/latest/APIReference/API_CancelTask.html)  **
  - **Description:** Grants permission to cancel a task
  - **Resource types (\*required):** [task\*](#list_context-resource-task)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreateAgentContext](https://docs.aws.amazon.com/context/latest/APIReference/API_CreateAgentContext.html)  **
  - **Description:** Grants permission to create an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_context-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_context-aws_TagKeys)
  - **Access level:** Write

- **   [CreateChangeSet](https://docs.aws.amazon.com/context/latest/APIReference/API_CreateChangeSet.html)  **
  - **Description:** Grants permission to create a change set for an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreateConnection](https://docs.aws.amazon.com/context/latest/APIReference/API_CreateConnection.html)  **
  - **Description:** Grants permission to create a connection to a data source
  - **Resource types (\*required):** [connection\*](#list_context-resource-connection)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_context-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_context-aws_TagKeys)
  - **Access level:** Write

- **   [CreateCurationPolicy](https://docs.aws.amazon.com/context/latest/APIReference/API_CreateCurationPolicy.html)  **
  - **Description:** Grants permission to create a curation policy
  - **Resource types (\*required):** [curation-policy\*](#list_context-resource-curation-policy)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_context-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_context-aws_TagKeys)
  - **Access level:** Write

- **   [CreateCurationPolicyVersion](https://docs.aws.amazon.com/context/latest/APIReference/API_CreateCurationPolicyVersion.html)  **
  - **Description:** Grants permission to create a version of a curation policy
  - **Resource types (\*required):** [curation-policy\*](#list_context-resource-curation-policy)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreateOntology](https://docs.aws.amazon.com/context/latest/APIReference/API_CreateOntology.html)  **
  - **Description:** Grants permission to create an ontology
  - **Resource types (\*required):** [ontology\*](#list_context-resource-ontology)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_context-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_context-aws_TagKeys)
  - **Access level:** Write

- **   [DeleteAgentContext](https://docs.aws.amazon.com/context/latest/APIReference/API_DeleteAgentContext.html)  **
  - **Description:** Grants permission to delete an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteConnection](https://docs.aws.amazon.com/context/latest/APIReference/API_DeleteConnection.html)  **
  - **Description:** Grants permission to delete a connection
  - **Resource types (\*required):** [connection\*](#list_context-resource-connection)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteCurationPolicy](https://docs.aws.amazon.com/context/latest/APIReference/API_DeleteCurationPolicy.html)  **
  - **Description:** Grants permission to delete a curation policy
  - **Resource types (\*required):** [curation-policy\*](#list_context-resource-curation-policy)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteOntology](https://docs.aws.amazon.com/context/latest/APIReference/API_DeleteOntology.html)  **
  - **Description:** Grants permission to delete an ontology
  - **Resource types (\*required):** [ontology\*](#list_context-resource-ontology)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteOntologyInduction](https://docs.aws.amazon.com/context/latest/APIReference/API_DeleteOntologyInduction.html)  **
  - **Description:** Grants permission to delete an ontology induction
  - **Resource types (\*required):** [ontology-induction\*](#list_context-resource-ontology-induction)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteResourcePolicy](https://docs.aws.amazon.com/context/latest/APIReference/API_DeleteResourcePolicy.html)  **
  - **Description:** Grants permission to delete the resource-based policy of an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [DisassociateCurationPolicy](https://docs.aws.amazon.com/context/latest/APIReference/API_DisassociateCurationPolicy.html)  **
  - **Description:** Grants permission to remove a curation policy from an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [curation-policy\*](#list_context-resource-curation-policy) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [ExecuteSql](https://docs.aws.amazon.com/context/latest/APIReference/API_ExecuteSql.html)  **
  - **Description:** Grants permission to run a SQL query over the data in an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetAgentContext](https://docs.aws.amazon.com/context/latest/APIReference/API_GetAgentContext.html)  **
  - **Description:** Grants permission to retrieve the configuration and status of an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetChangeSet](https://docs.aws.amazon.com/context/latest/APIReference/API_GetChangeSet.html)  **
  - **Description:** Grants permission to retrieve a change set
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetConnection](https://docs.aws.amazon.com/context/latest/APIReference/API_GetConnection.html)  **
  - **Description:** Grants permission to retrieve the configuration and status of a connection
  - **Resource types (\*required):** [connection\*](#list_context-resource-connection)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetCurationPolicy](https://docs.aws.amazon.com/context/latest/APIReference/API_GetCurationPolicy.html)  **
  - **Description:** Grants permission to retrieve a curation policy
  - **Resource types (\*required):** [curation-policy\*](#list_context-resource-curation-policy)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetCurationProposal](https://docs.aws.amazon.com/context/latest/APIReference/API_GetCurationProposal.html)  **
  - **Description:** Grants permission to retrieve a curation proposal
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetOntology](https://docs.aws.amazon.com/context/latest/APIReference/API_GetOntology.html)  **
  - **Description:** Grants permission to retrieve an ontology
  - **Resource types (\*required):** [ontology\*](#list_context-resource-ontology)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetOntologyInduction](https://docs.aws.amazon.com/context/latest/APIReference/API_GetOntologyInduction.html)  **
  - **Description:** Grants permission to retrieve an ontology induction
  - **Resource types (\*required):** [ontology-induction\*](#list_context-resource-ontology-induction)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetResourcePolicy](https://docs.aws.amazon.com/context/latest/APIReference/API_GetResourcePolicy.html)  **
  - **Description:** Grants permission to retrieve the resource-based policy of an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetTask](https://docs.aws.amazon.com/context/latest/APIReference/API_GetTask.html)  **
  - **Description:** Grants permission to retrieve a task
  - **Resource types (\*required):** [task\*](#list_context-resource-task)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ListAgentContexts](https://docs.aws.amazon.com/context/latest/APIReference/API_ListAgentContexts.html)  **
  - **Description:** Grants permission to list the agent contexts in your account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListChangeSetOperations](https://docs.aws.amazon.com/context/latest/APIReference/API_ListChangeSetOperations.html)  **
  - **Description:** Grants permission to list the operations in a change set of an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListChangeSets](https://docs.aws.amazon.com/context/latest/APIReference/API_ListChangeSets.html)  **
  - **Description:** Grants permission to list the change sets of an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListConnections](https://docs.aws.amazon.com/context/latest/APIReference/API_ListConnections.html)  **
  - **Description:** Grants permission to list the connections in your account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListCurationPolicies](https://docs.aws.amazon.com/context/latest/APIReference/API_ListCurationPolicies.html)  **
  - **Description:** Grants permission to list the curation policies in your account, or the ones associated with an agent context
  - **Resource types (\*required):** [agent-context](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListCurationProposals](https://docs.aws.amazon.com/context/latest/APIReference/API_ListCurationProposals.html)  **
  - **Description:** Grants permission to list the curation proposals of an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListOntologies](https://docs.aws.amazon.com/context/latest/APIReference/API_ListOntologies.html)  **
  - **Description:** Grants permission to list the ontologies in your account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListOntologyInductions](https://docs.aws.amazon.com/context/latest/APIReference/API_ListOntologyInductions.html)  **
  - **Description:** Grants permission to list the ontology inductions in your account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListTagsForResource](https://docs.aws.amazon.com/context/latest/APIReference/API_ListTagsForResource.html)  **
  - **Description:** Grants permission to list the tags of an AWS Context resource
  - **Resource types (\*required):** [agent-context](#list_context-resource-agent-context) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [connection](#list_context-resource-connection) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [curation-policy](#list_context-resource-curation-policy) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [ontology](#list_context-resource-ontology) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [ontology-induction](#list_context-resource-ontology-induction) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ListTasks](https://docs.aws.amazon.com/context/latest/APIReference/API_ListTasks.html)  **
  - **Description:** Grants permission to list the tasks of an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [PutResourcePolicy](https://docs.aws.amazon.com/context/latest/APIReference/API_PutResourcePolicy.html)  **
  - **Description:** Grants permission to attach a resource-based policy to an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [PutTrace](https://docs.aws.amazon.com/context/latest/APIReference/API_PutTrace.html)  **
  - **Description:** Grants permission to submit an agent trace as feedback to AWS Context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [RejectCurationProposal](https://docs.aws.amazon.com/context/latest/APIReference/API_RejectCurationProposal.html)  **
  - **Description:** Grants permission to reject a curation proposal
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [SearchAgentContext](https://docs.aws.amazon.com/context/latest/APIReference/API_SearchAgentContext.html)  **
  - **Description:** Grants permission to search an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [StartOntologyInduction](https://docs.aws.amazon.com/context/latest/APIReference/API_StartOntologyInduction.html)  **
  - **Description:** Grants permission to start an ontology induction, which creates an ontology
  - **Resource types (\*required):** [ontology-induction\*](#list_context-resource-ontology-induction)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_context-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_context-aws_TagKeys)
  - **Access level:** Write

- **   [StartTask](https://docs.aws.amazon.com/context/latest/APIReference/API_StartTask.html)  **
  - **Description:** Grants permission to start a task on an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [TagResource](https://docs.aws.amazon.com/context/latest/APIReference/API_TagResource.html)  **
  - **Description:** Grants permission to add tags to an AWS Context resource
  - **Resource types (\*required):** [agent-context](#list_context-resource-agent-context) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_context-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_context-aws_TagKeys)
  - **Resource types (\*required):** [connection](#list_context-resource-connection) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_context-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_context-aws_TagKeys)
  - **Resource types (\*required):** [curation-policy](#list_context-resource-curation-policy) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_context-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_context-aws_TagKeys)
  - **Resource types (\*required):** [ontology](#list_context-resource-ontology) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_context-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_context-aws_TagKeys)
  - **Resource types (\*required):** [ontology-induction](#list_context-resource-ontology-induction) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_context-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_context-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [TraverseAgentContext](https://docs.aws.amazon.com/context/latest/APIReference/API_TraverseAgentContext.html)  **
  - **Description:** Grants permission to traverse an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [UntagResource](https://docs.aws.amazon.com/context/latest/APIReference/API_UntagResource.html)  **
  - **Description:** Grants permission to remove tags from an AWS Context resource
  - **Resource types (\*required):** [agent-context](#list_context-resource-agent-context) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_context-aws_TagKeys)
  - **Resource types (\*required):** [connection](#list_context-resource-connection) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_context-aws_TagKeys)
  - **Resource types (\*required):** [curation-policy](#list_context-resource-curation-policy) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_context-aws_TagKeys)
  - **Resource types (\*required):** [ontology](#list_context-resource-ontology) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_context-aws_TagKeys)
  - **Resource types (\*required):** [ontology-induction](#list_context-resource-ontology-induction) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_context-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UpdateAgentContext](https://docs.aws.amazon.com/context/latest/APIReference/API_UpdateAgentContext.html)  **
  - **Description:** Grants permission to update the configuration of an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateChangeSet](https://docs.aws.amazon.com/context/latest/APIReference/API_UpdateChangeSet.html)  **
  - **Description:** Grants permission to update a change set of an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateConnection](https://docs.aws.amazon.com/context/latest/APIReference/API_UpdateConnection.html)  **
  - **Description:** Grants permission to update the configuration of a connection
  - **Resource types (\*required):** [connection\*](#list_context-resource-connection)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateCurationPolicy](https://docs.aws.amazon.com/context/latest/APIReference/API_UpdateCurationPolicy.html)  **
  - **Description:** Grants permission to update a curation policy
  - **Resource types (\*required):** [curation-policy\*](#list_context-resource-curation-policy)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write



## Permission-only actions for AWS Context
<a name="list_context-permission-only-actions"></a>

The following actions are defined by AWS Context but are not directly invocable through any API operation. They can only be used in IAM policy statements to grant or deny permissions.




- **   [AllowVendedLogDeliveryForResource](https://docs.aws.amazon.com/context/latest/userguide/security-iam.html)  **
  - **Description:** Grants permission to configure vended log delivery for an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [DeleteEvaluation](https://docs.aws.amazon.com/context/latest/userguide/eval-permissions.html)  **
  - **Description:** Grants permission to delete an evaluation
  - **Resource types (\*required):** [evaluation\*](#list_context-resource-evaluation)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [GetAgentContextData](https://docs.aws.amazon.com/context/latest/userguide/security-iam.html)  **
  - **Description:** Grants permission to retrieve an overview of the data in an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetAgentContextGraph](https://docs.aws.amazon.com/context/latest/userguide/security-iam.html)  **
  - **Description:** Grants permission to retrieve the top nodes of an agent context and the edges between them
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetAgentContextStatistics](https://docs.aws.amazon.com/context/latest/userguide/security-iam.html)  **
  - **Description:** Grants permission to retrieve the node, edge, and curation proposal counts of an agent context, its ingestion counts, and the backfill status of its connections
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetAgentContextTraceStatistics](https://docs.aws.amazon.com/context/latest/userguide/security-iam.html)  **
  - **Description:** Grants permission to retrieve the trace analysis statistics of an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetEvaluation](https://docs.aws.amazon.com/context/latest/userguide/eval-permissions.html)  **
  - **Description:** Grants permission to retrieve an evaluation
  - **Resource types (\*required):** [evaluation\*](#list_context-resource-evaluation)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetSampleAgentContextJob](https://docs.aws.amazon.com/context/latest/userguide/security-iam.html)  **
  - **Description:** Grants permission to retrieve the sample agent context job in your account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [IngestAgentContext](https://docs.aws.amazon.com/context/latest/userguide/security-iam.html)  **
  - **Description:** Grants permission to deliver ingestion payloads to the agent contexts subscribed to a data source
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)<br />[context:SourceArn](#list_context-context_SourceArn)
  - **Access level:** Write

- **   [ListEvaluations](https://docs.aws.amazon.com/context/latest/userguide/eval-permissions.html)  **
  - **Description:** Grants permission to list the evaluations of an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [PassConnection](https://docs.aws.amazon.com/context/latest/userguide/security-iam.html)  **
  - **Description:** Grants permission to link a connection to an agent context
  - **Resource types (\*required):** [connection\*](#list_context-resource-connection)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_context-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_context-aws_TagKeys)
  - **Access level:** Write

- **   [StartEvaluation](https://docs.aws.amazon.com/context/latest/userguide/eval-permissions.html)  **
  - **Description:** Grants permission to start an evaluation of an agent context
  - **Resource types (\*required):** [agent-context\*](#list_context-resource-agent-context)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [StartSampleAgentContextJob](https://docs.aws.amazon.com/context/latest/userguide/security-iam.html)  **
  - **Description:** Grants permission to start a job that fills your sample agent context with sample data
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Write

- **   [UpdateOntology](https://docs.aws.amazon.com/context/latest/userguide/security-iam.html)  **
  - **Description:** Grants permission to update an ontology
  - **Resource types (\*required):** [ontology\*](#list_context-resource-ontology)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_)
  - **Access level:** Write



## Resource types defined by AWS Context
<a name="list_context-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [agent-context](https://docs.aws.amazon.com/context/latest/userguide/what-is-key-resources.html)  | arn:${Partition}:context:${Region}:${Account}:agent-context/${AgentContextId} | [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_) | 
|  [connection](https://docs.aws.amazon.com/context/latest/userguide/what-is-key-resources.html)  | arn:${Partition}:context:${Region}:${Account}:connection/${ConnectionId} | [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_) | 
|  [curation-policy](https://docs.aws.amazon.com/context/latest/userguide/what-is-key-resources.html)  | arn:${Partition}:context:${Region}:${Account}:curation-policy/${CurationPolicyId} | [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_) | 
|  [evaluation](https://docs.aws.amazon.com/context/latest/userguide/what-is-key-resources.html)  | arn:${Partition}:context:${Region}:${Account}:agent-context/${AgentContextId}/evaluation/${EvaluationId} | [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_) | 
|  [ontology](https://docs.aws.amazon.com/context/latest/userguide/what-is-key-resources.html)  | arn:${Partition}:context:${Region}:${Account}:ontology/${OntologyId} | [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_) | 
|  [ontology-induction](https://docs.aws.amazon.com/context/latest/userguide/what-is-key-resources.html)  | arn:${Partition}:context:${Region}:${Account}:ontology-induction/${OntologyInductionId} | [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_) | 
|  [task](https://docs.aws.amazon.com/context/latest/userguide/what-is-key-resources.html)  | arn:${Partition}:context:${Region}:${Account}:agent-context/${AgentContextId}/task/${TaskId} | [aws:ResourceTag/${TagKey}](#list_context-aws_ResourceTag___TagKey_) | 

## Condition keys for AWS Context
<a name="list_context-policy-keys"></a>

AWS Context defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [aws:RequestTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-requesttag)  | Filters access by a tag's key and value in a request | String | 
|   [aws:ResourceTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-resourcetag)  | Filters actions based on the presence of tag key-value pairs in the request | String | 
|   [aws:TagKeys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-tagkeys)  | Filters access by the tag keys in a request | ArrayOfString | 
|   [context:SourceArn](https://docs.aws.amazon.com/context/latest/userguide/glue-data-catalog-source.html)  | Filters access by the ARN of the data source that an ingestion payload is delivered from | ARN | 