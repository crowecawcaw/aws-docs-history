

# Actions, resources, and condition keys for AWS Backup External

AWS Backup External (service prefix: `backup-external`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/backup-external/latest/userguide/).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/backup-external/latest/api/).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/backup-external/latest/userguide/security-iam.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/backup-external/backup-external.json) to retrieve structured authorization metadata.

**Topics**
+ [API operations defined by AWS Backup External](#list_backup-external-operations)
+ [Actions defined by AWS Backup External](#list_backup-external-actions-as-permissions)
+ [Permission-only actions for AWS Backup External](#list_backup-external-permission-only-actions)
+ [Resource types defined by AWS Backup External](#list_backup-external-resources-for-iam-policies)
+ [Condition keys for AWS Backup External](#list_backup-external-policy-keys)

## API operations defined by AWS Backup External
<a name="list_backup-external-operations"></a>

The following table maps API operations to the IAM actions they authorize. Only condition keys that have static values for the given API and action are listed; for the full set of condition keys supported by each action, see the [Actions table](#list_backup-external-actions-as-permissions).




- **   AssociateDisk  **
  - **IAM action:**  [backup-external:AssociateDisk](#list_backup-external-action-AssociateDisk) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateAppliance  **
  - **IAM action:**  [backup-external:CreateAppliance](#list_backup-external-action-CreateAppliance)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [backup-external:TagResource](#list_backup-external-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** backup-external.amazonaws.com / **Access level:** Write

- **   CreateResourceProvider  **
  - **IAM action:**  [backup-external:CreateResourceProvider](#list_backup-external-action-CreateResourceProvider)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [backup-external:TagResource](#list_backup-external-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   DeleteAppliance  **
  - **IAM action:**  [backup-external:DeleteAppliance](#list_backup-external-action-DeleteAppliance) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteNode  **
  - **IAM action:**  [backup-external:DeleteNode](#list_backup-external-action-DeleteNode) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteResourceProvider  **
  - **IAM action:**  [backup-external:DeleteResourceProvider](#list_backup-external-action-DeleteResourceProvider) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteResourceTarget  **
  - **IAM action:**  [backup-external:DeleteResourceTarget](#list_backup-external-action-DeleteResourceTarget) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   GetActivationCredentials  **
  - **IAM action:**  [backup-external:GetActivationCredentials](#list_backup-external-action-GetActivationCredentials) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetAgentDownload  **
  - **IAM action:**  [backup-external:GetAgentDownload](#list_backup-external-action-GetAgentDownload) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetAgentUpgradeSettings  **
  - **IAM action:**  [backup-external:GetAgentUpgradeSettings](#list_backup-external-action-GetAgentUpgradeSettings) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetAppliance  **
  - **IAM action:**  [backup-external:GetAppliance](#list_backup-external-action-GetAppliance) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetApplianceSizingRecommendation  **
  - **IAM action:**  [backup-external:GetApplianceSizingRecommendation](#list_backup-external-action-GetApplianceSizingRecommendation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetNode  **
  - **IAM action:**  [backup-external:GetNode](#list_backup-external-action-GetNode) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetResourceProvider  **
  - **IAM action:**  [backup-external:GetResourceProvider](#list_backup-external-action-GetResourceProvider) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetResourceTarget  **
  - **IAM action:**  [backup-external:GetResourceTarget](#list_backup-external-action-GetResourceTarget) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListAppliances  **
  - **IAM action:**  [backup-external:ListAppliances](#list_backup-external-action-ListAppliances) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListDisks  **
  - **IAM action:**  [backup-external:ListDisks](#list_backup-external-action-ListDisks) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListNodes  **
  - **IAM action:**  [backup-external:ListNodes](#list_backup-external-action-ListNodes) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListResourceProviders  **
  - **IAM action:**  [backup-external:ListResourceProviders](#list_backup-external-action-ListResourceProviders) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListResourceTargets  **
  - **IAM action:**  [backup-external:ListResourceTargets](#list_backup-external-action-ListResourceTargets) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListTags  **
  - **IAM action:**  [backup-external:ListTags](#list_backup-external-action-ListTags) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   PutAgentUpgradeSettings  **
  - **IAM action:**  [backup-external:PutAgentUpgradeSettings](#list_backup-external-action-PutAgentUpgradeSettings) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartResourceProviderAgentUpgrade  **
  - **IAM action:**  [backup-external:StartResourceProviderAgentUpgrade](#list_backup-external-action-StartResourceProviderAgentUpgrade) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartResourceProviderMigration  **
  - **IAM action:**  [backup-external:StartResourceProviderMigration](#list_backup-external-action-StartResourceProviderMigration) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartResourceProviderSync  **
  - **IAM action:**  [backup-external:StartResourceProviderSync](#list_backup-external-action-StartResourceProviderSync) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   TagResource  **
  - **IAM action:**  [backup-external:TagResource](#list_backup-external-action-TagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UntagResource  **
  - **IAM action:**  [backup-external:UntagResource](#list_backup-external-action-UntagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UpdateAppliance  **
  - **IAM action:**  [backup-external:UpdateAppliance](#list_backup-external-action-UpdateAppliance)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** backup-external.amazonaws.com / **Access level:** Write

- **   UpdateResourceProvider  **
  - **IAM action:**  [backup-external:TagResource](#list_backup-external-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write
  - **IAM action:**  [backup-external:UpdateResourceProvider](#list_backup-external-action-UpdateResourceProvider)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write

- **   UpdateResourceTarget  **
  - **IAM action:**  [backup-external:UpdateResourceTarget](#list_backup-external-action-UpdateResourceTarget) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   VerifyNodes  **
  - **IAM action:**  [backup-external:VerifyNodes](#list_backup-external-action-VerifyNodes) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write



## Actions defined by AWS Backup External
<a name="list_backup-external-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.




- **   [AssociateDisk](https://docs.aws.amazon.com/backup-external/latest/api/API_AssociateDisk.html)  **
  - **Description:** Grants permission to associate a disk with a node of an appliance
  - **Resource types (\*required):** [Appliance\*](#list_backup-external-resource-Appliance) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [ApplianceNode\*](#list_backup-external-resource-ApplianceNode) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreateAppliance](https://docs.aws.amazon.com/backup-external/latest/api/API_CreateAppliance.html)  **
  - **Description:** Grants permission to create an appliance, optionally tagging it on create
  - **Resource types (\*required):** [Appliance\*](#list_backup-external-resource-Appliance)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_backup-external-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_backup-external-aws_TagKeys)
  - **Access level:** Write

- **   [CreateResourceProvider](https://docs.aws.amazon.com/backup-external/latest/api/API_CreateResourceProvider.html)  **
  - **Description:** Grants permission to create a resource provider, optionally tagging it on create
  - **Resource types (\*required):** [Appliance\*](#list_backup-external-resource-Appliance) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_backup-external-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_backup-external-aws_TagKeys)
  - **Resource types (\*required):** [ResourceProvider\*](#list_backup-external-resource-ResourceProvider) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_backup-external-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_backup-external-aws_TagKeys)
  - **Resource types (\*required):** [ResourceTarget](#list_backup-external-resource-ResourceTarget) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_backup-external-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_backup-external-aws_TagKeys)
  - **Access level:** Write

- **   [DeleteAppliance](https://docs.aws.amazon.com/backup-external/latest/api/API_DeleteAppliance.html)  **
  - **Description:** Grants permission to delete an appliance
  - **Resource types (\*required):** [Appliance\*](#list_backup-external-resource-Appliance)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteNode](https://docs.aws.amazon.com/backup-external/latest/api/API_DeleteNode.html)  **
  - **Description:** Grants permission to delete a node from an appliance
  - **Resource types (\*required):** [Appliance\*](#list_backup-external-resource-Appliance) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [ApplianceNode\*](#list_backup-external-resource-ApplianceNode) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteResourceProvider](https://docs.aws.amazon.com/backup-external/latest/api/API_DeleteResourceProvider.html)  **
  - **Description:** Grants permission to delete a resource provider
  - **Resource types (\*required):** [ResourceProvider\*](#list_backup-external-resource-ResourceProvider)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteResourceTarget](https://docs.aws.amazon.com/backup-external/latest/api/API_DeleteResourceTarget.html)  **
  - **Description:** Grants permission to delete a resource target
  - **Resource types (\*required):** [ResourceTarget\*](#list_backup-external-resource-ResourceTarget)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [GetActivationCredentials](https://docs.aws.amazon.com/backup-external/latest/api/API_GetActivationCredentials.html)  **
  - **Description:** Grants permission to retrieve activation credentials for an appliance
  - **Resource types (\*required):** [Appliance\*](#list_backup-external-resource-Appliance)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetAgentDownload](https://docs.aws.amazon.com/backup-external/latest/api/API_GetAgentDownload.html)  **
  - **Description:** Grants permission to retrieve the agent installer download for an appliance
  - **Resource types (\*required):** [Appliance\*](#list_backup-external-resource-Appliance)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetAgentUpgradeSettings](https://docs.aws.amazon.com/backup-external/latest/api/API_GetAgentUpgradeSettings.html)  **
  - **Description:** Grants permission to retrieve agent auto-upgrade settings for an appliance
  - **Resource types (\*required):** [Appliance\*](#list_backup-external-resource-Appliance)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetAppliance](https://docs.aws.amazon.com/backup-external/latest/api/API_GetAppliance.html)  **
  - **Description:** Grants permission to retrieve an appliance
  - **Resource types (\*required):** [Appliance\*](#list_backup-external-resource-Appliance)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetApplianceSizingRecommendation](https://docs.aws.amazon.com/backup-external/latest/api/API_GetApplianceSizingRecommendation.html)  **
  - **Description:** Grants permission to calculate appliance sizing for a set of workloads
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetNode](https://docs.aws.amazon.com/backup-external/latest/api/API_GetNode.html)  **
  - **Description:** Grants permission to retrieve a node of an appliance
  - **Resource types (\*required):** [Appliance\*](#list_backup-external-resource-Appliance) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [ApplianceNode\*](#list_backup-external-resource-ApplianceNode) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetResourceProvider](https://docs.aws.amazon.com/backup-external/latest/api/API_GetResourceProvider.html)  **
  - **Description:** Grants permission to retrieve a resource provider
  - **Resource types (\*required):** [ResourceProvider\*](#list_backup-external-resource-ResourceProvider)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetResourceTarget](https://docs.aws.amazon.com/backup-external/latest/api/API_GetResourceTarget.html)  **
  - **Description:** Grants permission to retrieve a resource target
  - **Resource types (\*required):** [ResourceTarget\*](#list_backup-external-resource-ResourceTarget)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ListAppliances](https://docs.aws.amazon.com/backup-external/latest/api/API_ListAppliances.html)  **
  - **Description:** Grants permission to list the appliances in the account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ListDisks](https://docs.aws.amazon.com/backup-external/latest/api/API_ListDisks.html)  **
  - **Description:** Grants permission to list the disks attached to a node of an appliance
  - **Resource types (\*required):** [Appliance\*](#list_backup-external-resource-Appliance) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [ApplianceNode\*](#list_backup-external-resource-ApplianceNode) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ListNodes](https://docs.aws.amazon.com/backup-external/latest/api/API_ListNodes.html)  **
  - **Description:** Grants permission to list the nodes belonging to an appliance
  - **Resource types (\*required):** [Appliance\*](#list_backup-external-resource-Appliance)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ListResourceProviders](https://docs.aws.amazon.com/backup-external/latest/api/API_ListResourceProviders.html)  **
  - **Description:** Grants permission to list the resource providers in the account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ListResourceTargets](https://docs.aws.amazon.com/backup-external/latest/api/API_ListResourceTargets.html)  **
  - **Description:** Grants permission to list the resource targets in the account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ListTags](https://docs.aws.amazon.com/backup-external/latest/api/API_ListTags.html)  **
  - **Description:** Grants permission to list the tags on a resource
  - **Resource types (\*required):** [Appliance](#list_backup-external-resource-Appliance) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [ApplianceNode](#list_backup-external-resource-ApplianceNode) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [ResourceProvider](#list_backup-external-resource-ResourceProvider) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [ResourceTarget](#list_backup-external-resource-ResourceTarget) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [PutAgentUpgradeSettings](https://docs.aws.amazon.com/backup-external/latest/api/API_PutAgentUpgradeSettings.html)  **
  - **Description:** Grants permission to configure agent auto-upgrade settings for an appliance
  - **Resource types (\*required):** [Appliance\*](#list_backup-external-resource-Appliance)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [StartResourceProviderAgentUpgrade](https://docs.aws.amazon.com/backup-external/latest/api/API_StartResourceProviderAgentUpgrade.html)  **
  - **Description:** Grants permission to start an agent upgrade for a resource provider
  - **Resource types (\*required):** [ResourceProvider\*](#list_backup-external-resource-ResourceProvider)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [StartResourceProviderMigration](https://docs.aws.amazon.com/backup-external/latest/api/API_StartResourceProviderMigration.html)  **
  - **Description:** Grants permission to migrate a resource provider to another appliance
  - **Resource types (\*required):** [Appliance\*](#list_backup-external-resource-Appliance) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [ResourceProvider\*](#list_backup-external-resource-ResourceProvider) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [StartResourceProviderSync](https://docs.aws.amazon.com/backup-external/latest/api/API_StartResourceProviderSync.html)  **
  - **Description:** Grants permission to start a sync of the resources under a resource provider
  - **Resource types (\*required):** [ResourceProvider\*](#list_backup-external-resource-ResourceProvider)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [TagResource](https://docs.aws.amazon.com/backup-external/latest/api/API_TagResource.html)  **
  - **Description:** Grants permission to add or overwrite tags on a resource
  - **Resource types (\*required):** [Appliance](#list_backup-external-resource-Appliance) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_backup-external-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_backup-external-aws_TagKeys)
  - **Resource types (\*required):** [ApplianceNode](#list_backup-external-resource-ApplianceNode) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_backup-external-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_backup-external-aws_TagKeys)
  - **Resource types (\*required):** [ResourceProvider](#list_backup-external-resource-ResourceProvider) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_backup-external-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_backup-external-aws_TagKeys)
  - **Resource types (\*required):** [ResourceTarget](#list_backup-external-resource-ResourceTarget) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_backup-external-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_backup-external-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UntagResource](https://docs.aws.amazon.com/backup-external/latest/api/API_UntagResource.html)  **
  - **Description:** Grants permission to remove tags from a resource
  - **Resource types (\*required):** [Appliance](#list_backup-external-resource-Appliance) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_backup-external-aws_TagKeys)
  - **Resource types (\*required):** [ApplianceNode](#list_backup-external-resource-ApplianceNode) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_backup-external-aws_TagKeys)
  - **Resource types (\*required):** [ResourceProvider](#list_backup-external-resource-ResourceProvider) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_backup-external-aws_TagKeys)
  - **Resource types (\*required):** [ResourceTarget](#list_backup-external-resource-ResourceTarget) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_backup-external-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UpdateAppliance](https://docs.aws.amazon.com/backup-external/latest/api/API_UpdateAppliance.html)  **
  - **Description:** Grants permission to update an appliance
  - **Resource types (\*required):** [Appliance\*](#list_backup-external-resource-Appliance)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateResourceProvider](https://docs.aws.amazon.com/backup-external/latest/api/API_UpdateResourceProvider.html)  **
  - **Description:** Grants permission to update a resource provider
  - **Resource types (\*required):** [ResourceProvider\*](#list_backup-external-resource-ResourceProvider) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [ResourceTarget](#list_backup-external-resource-ResourceTarget) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateResourceTarget](https://docs.aws.amazon.com/backup-external/latest/api/API_UpdateResourceTarget.html)  **
  - **Description:** Grants permission to update a resource target
  - **Resource types (\*required):** [ResourceTarget\*](#list_backup-external-resource-ResourceTarget)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [VerifyNodes](https://docs.aws.amazon.com/backup-external/latest/api/API_VerifyNodes.html)  **
  - **Description:** Grants permission to verify the nodes of an appliance
  - **Resource types (\*required):** [Appliance\*](#list_backup-external-resource-Appliance) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [ApplianceNode\*](#list_backup-external-resource-ApplianceNode) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Write



## Permission-only actions for AWS Backup External
<a name="list_backup-external-permission-only-actions"></a>

The following actions are defined by AWS Backup External but are not directly invocable through any API operation. They can only be used in IAM policy statements to grant or deny permissions.




- **   [AppliancePlatform](https://docs.aws.amazon.com/backup-external/latest/userguide/security-iam.html)  **
  - **Description:** Grants permission to a backup appliance to call appliance platform operations
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Write

- **   [StartBackupJob](https://docs.aws.amazon.com/backup-external/latest/userguide/security-iam.html)  **
  - **Description:** Grants permission to start a backup job for a resource target
  - **Resource types (\*required):** [ResourceTarget\*](#list_backup-external-resource-ResourceTarget)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [StartCopyJob](https://docs.aws.amazon.com/backup-external/latest/userguide/security-iam.html)  **
  - **Description:** Grants permission to copy a recovery point
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Write

- **   [StartRestoreJob](https://docs.aws.amazon.com/backup-external/latest/userguide/security-iam.html)  **
  - **Description:** Grants permission to restore a recovery point
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Write



## Resource types defined by AWS Backup External
<a name="list_backup-external-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [Appliance](https://docs.aws.amazon.com/backup-external/latest/api/API_Appliance.html)  | arn:${Partition}:backup-external:${Region}:${Account}:appliance:${ApplianceId} | [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_) | 
|  [ApplianceNode](https://docs.aws.amazon.com/backup-external/latest/api/API_ApplianceNode.html)  | arn:${Partition}:backup-external:${Region}:${Account}:appliance-node:${ApplianceNodeId} | [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_) | 
|  [ResourceProvider](https://docs.aws.amazon.com/backup-external/latest/api/API_ResourceProvider.html)  | arn:${Partition}:backup-external:${Region}:${Account}:resource-provider:${ResourceProviderId} | [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_) | 
|  [ResourceTarget](https://docs.aws.amazon.com/backup-external/latest/api/API_ResourceTarget.html)  | arn:${Partition}:backup-external:${Region}:${Account}:resource-target:${ResourceTargetId} | [aws:ResourceTag/${TagKey}](#list_backup-external-aws_ResourceTag___TagKey_) | 

## Condition keys for AWS Backup External
<a name="list_backup-external-policy-keys"></a>

AWS Backup External defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [aws:RequestTag/${TagKey}](https://docs.aws.amazon.com/backup-external/latest/userguide/security-iam-service-with-iam.htmlreference_policies_condition-keys.html#condition-keys-requesttag)  | Filters access by the tags passed in the request | String | 
|   [aws:ResourceTag/${TagKey}](https://docs.aws.amazon.com/backup-external/latest/userguide/security-iam-service-with-iam.htmlreference_policies_condition-keys.html#condition-keys-resourcetag)  | Filters access by the tags attached to the resource | String | 
|   [aws:TagKeys](https://docs.aws.amazon.com/backup-external/latest/userguide/security-iam-service-with-iam.htmlreference_policies_condition-keys.html#condition-keys-tagkeys)  | Filters access by the tag keys passed in the request | ArrayOfString | 