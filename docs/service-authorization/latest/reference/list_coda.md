

# Actions, resources, and condition keys for AWS IAM CODA

AWS IAM CODA (service prefix: `coda`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/coda/latest/userguide/).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/coda/latest/APIReference/Welcome.html).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/coda/latest/userguide/security-iam.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/coda/coda.json) to retrieve structured authorization metadata.

**Topics**
+ [API operations defined by AWS IAM CODA](#list_coda-operations)
+ [Actions defined by AWS IAM CODA](#list_coda-actions-as-permissions)
+ [Resource types defined by AWS IAM CODA](#list_coda-resources-for-iam-policies)
+ [Condition keys for AWS IAM CODA](#list_coda-policy-keys)

## API operations defined by AWS IAM CODA
<a name="list_coda-operations"></a>

The following table maps API operations to the IAM actions they authorize. Only condition keys that have static values for the given API and action are listed; for the full set of condition keys supported by each action, see the [Actions table](#list_coda-actions-as-permissions).




- **   AcceptDelegation  **
  - **IAM action:**  [coda:AcceptDelegation](#list_coda-action-AcceptDelegation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   AcceptDelegationRenewal  **
  - **IAM action:**  [coda:AcceptDelegationRenewal](#list_coda-action-AcceptDelegationRenewal) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   AssociateCapabilityGrant  **
  - **IAM action:**  [coda:AssociateCapabilityGrant](#list_coda-action-AssociateCapabilityGrant) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   CancelDelegation  **
  - **IAM action:**  [coda:CancelDelegation](#list_coda-action-CancelDelegation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   CreateAccessGroup  **
  - **IAM action:**  [coda:CreateAccessGroup](#list_coda-action-CreateAccessGroup)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [coda:TagResource](#list_coda-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateCapability  **
  - **IAM action:**  [coda:CreateCapability](#list_coda-action-CreateCapability)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [coda:TagResource](#list_coda-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateDelegation  **
  - **IAM action:**  [coda:CreateDelegation](#list_coda-action-CreateDelegation)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [coda:TagResource](#list_coda-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateDelegationRenewal  **
  - **IAM action:**  [coda:CreateDelegationRenewal](#list_coda-action-CreateDelegationRenewal) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   CreatePackage  **
  - **IAM action:**  [coda:CreatePackage](#list_coda-action-CreatePackage)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [coda:TagResource](#list_coda-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   DeleteAccessGroup  **
  - **IAM action:**  [coda:DeleteAccessGroup](#list_coda-action-DeleteAccessGroup) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteCapability  **
  - **IAM action:**  [coda:DeleteCapability](#list_coda-action-DeleteCapability) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeletePackage  **
  - **IAM action:**  [coda:DeletePackage](#list_coda-action-DeletePackage) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DisassociateCapabilityGrant  **
  - **IAM action:**  [coda:DisassociateCapabilityGrant](#list_coda-action-DisassociateCapabilityGrant) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   GetAccessGroup  **
  - **IAM action:**  [coda:GetAccessGroup](#list_coda-action-GetAccessGroup) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetAccessGroupPolicy  **
  - **IAM action:**  [coda:GetAccessGroupPolicy](#list_coda-action-GetAccessGroupPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCapability  **
  - **IAM action:**  [coda:GetCapability](#list_coda-action-GetCapability) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCapabilityGrant  **
  - **IAM action:**  [coda:GetCapabilityGrant](#list_coda-action-GetCapabilityGrant) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetDelegation  **
  - **IAM action:**  [coda:GetDelegation](#list_coda-action-GetDelegation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetLinkedAccount  **
  - **IAM action:**  [coda:GetLinkedAccount](#list_coda-action-GetLinkedAccount) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetPackage  **
  - **IAM action:**  [coda:GetPackage](#list_coda-action-GetPackage) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetSettings  **
  - **IAM action:**  [coda:GetSettings](#list_coda-action-GetSettings) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListAccessGroups  **
  - **IAM action:**  [coda:ListAccessGroups](#list_coda-action-ListAccessGroups) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListCapabilities  **
  - **IAM action:**  [coda:ListCapabilities](#list_coda-action-ListCapabilities) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListCapabilityGrants  **
  - **IAM action:**  [coda:ListCapabilityGrants](#list_coda-action-ListCapabilityGrants) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListDelegations  **
  - **IAM action:**  [coda:ListDelegations](#list_coda-action-ListDelegations) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListLinkedAccounts  **
  - **IAM action:**  [coda:ListLinkedAccounts](#list_coda-action-ListLinkedAccounts) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListPackages  **
  - **IAM action:**  [coda:ListPackages](#list_coda-action-ListPackages) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListTagsForResource  **
  - **IAM action:**  [coda:ListTagsForResource](#list_coda-action-ListTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   PutAccessGroupPolicy  **
  - **IAM action:**  [coda:PutAccessGroupPolicy](#list_coda-action-PutAccessGroupPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   RejectDelegation  **
  - **IAM action:**  [coda:RejectDelegation](#list_coda-action-RejectDelegation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   RejectDelegationRenewal  **
  - **IAM action:**  [coda:RejectDelegationRenewal](#list_coda-action-RejectDelegationRenewal) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   RevokeDelegation  **
  - **IAM action:**  [coda:RevokeDelegation](#list_coda-action-RevokeDelegation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   TagResource  **
  - **IAM action:**  [coda:TagResource](#list_coda-action-TagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UntagResource  **
  - **IAM action:**  [coda:UntagResource](#list_coda-action-UntagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UpdateAccessGroup  **
  - **IAM action:**  [coda:UpdateAccessGroup](#list_coda-action-UpdateAccessGroup) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateLinkedAccount  **
  - **IAM action:**  [coda:UpdateLinkedAccount](#list_coda-action-UpdateLinkedAccount) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateSettings  **
  - **IAM action:**  [coda:UpdateSettings](#list_coda-action-UpdateSettings) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write



## Actions defined by AWS IAM CODA
<a name="list_coda-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.




- **   [AcceptDelegation](https://docs.aws.amazon.com/coda/latest/APIReference/API_AcceptDelegation.html)  **
  - **Description:** Grants permission to accept a delegation that targets your account or organization
  - **Resource types (\*required):** [delegation\*](#list_coda-resource-delegation)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [AcceptDelegationRenewal](https://docs.aws.amazon.com/coda/latest/APIReference/API_AcceptDelegationRenewal.html)  **
  - **Description:** Grants permission to accept the renewal of a delegation that targets your account or organization
  - **Resource types (\*required):** [delegation\*](#list_coda-resource-delegation)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [AssociateCapabilityGrant](https://docs.aws.amazon.com/coda/latest/APIReference/API_AssociateCapabilityGrant.html)  **
  - **Description:** Grants permission to add a capability grant to an access group
  - **Resource types (\*required):** [access-group\*](#list_coda-resource-access-group)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [CancelDelegation](https://docs.aws.amazon.com/coda/latest/APIReference/API_CancelDelegation.html)  **
  - **Description:** Grants permission to cancel a delegation that you offered before it is accepted
  - **Resource types (\*required):** [delegation\*](#list_coda-resource-delegation)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [CreateAccessGroup](https://docs.aws.amazon.com/coda/latest/APIReference/API_CreateAccessGroup.html)  **
  - **Description:** Grants permission to create an access group. Requires coda:TagResource when tags are specified
  - **Resource types (\*required):** [access-group\*](#list_coda-resource-access-group)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_coda-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_coda-aws_TagKeys)
  - **Access level:** Write

- **   [CreateCapability](https://docs.aws.amazon.com/coda/latest/APIReference/API_CreateCapability.html)  **
  - **Description:** Grants permission to create a capability. Requires coda:TagResource when tags are specified
  - **Resource types (\*required):** [capability\*](#list_coda-resource-capability)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_coda-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_coda-aws_TagKeys)
  - **Access level:** Write

- **   [CreateDelegation](https://docs.aws.amazon.com/coda/latest/APIReference/API_CreateDelegation.html)  **
  - **Description:** Grants permission to create a delegation that offers a package to a customer account or organization. Requires coda:TagResource when tags are specified
  - **Resource types (\*required):** [delegation\*](#list_coda-resource-delegation)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_coda-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_coda-aws_TagKeys)
  - **Access level:** Write

- **   [CreateDelegationRenewal](https://docs.aws.amazon.com/coda/latest/APIReference/API_CreateDelegationRenewal.html)  **
  - **Description:** Grants permission to request the renewal of a delegation that you offered
  - **Resource types (\*required):** [delegation\*](#list_coda-resource-delegation)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [CreatePackage](https://docs.aws.amazon.com/coda/latest/APIReference/API_CreatePackage.html)  **
  - **Description:** Grants permission to create a package. Requires coda:TagResource when tags are specified
  - **Resource types (\*required):** [package\*](#list_coda-resource-package)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_coda-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_coda-aws_TagKeys)
  - **Access level:** Write

- **   [DeleteAccessGroup](https://docs.aws.amazon.com/coda/latest/APIReference/API_DeleteAccessGroup.html)  **
  - **Description:** Grants permission to delete an access group
  - **Resource types (\*required):** [access-group\*](#list_coda-resource-access-group)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteCapability](https://docs.aws.amazon.com/coda/latest/APIReference/API_DeleteCapability.html)  **
  - **Description:** Grants permission to delete a capability
  - **Resource types (\*required):** [capability\*](#list_coda-resource-capability)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeletePackage](https://docs.aws.amazon.com/coda/latest/APIReference/API_DeletePackage.html)  **
  - **Description:** Grants permission to delete a package
  - **Resource types (\*required):** [package\*](#list_coda-resource-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DisassociateCapabilityGrant](https://docs.aws.amazon.com/coda/latest/APIReference/API_DisassociateCapabilityGrant.html)  **
  - **Description:** Grants permission to remove a capability grant from an access group
  - **Resource types (\*required):** [access-group\*](#list_coda-resource-access-group)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [GetAccessGroup](https://docs.aws.amazon.com/coda/latest/APIReference/API_GetAccessGroup.html)  **
  - **Description:** Grants permission to get the details of an access group
  - **Resource types (\*required):** [access-group\*](#list_coda-resource-access-group)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetAccessGroupPolicy](https://docs.aws.amazon.com/coda/latest/APIReference/API_GetAccessGroupPolicy.html)  **
  - **Description:** Grants permission to get the resource policy of an access group
  - **Resource types (\*required):** [access-group\*](#list_coda-resource-access-group)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetCapability](https://docs.aws.amazon.com/coda/latest/APIReference/API_GetCapability.html)  **
  - **Description:** Grants permission to get the details of a capability
  - **Resource types (\*required):** [capability\*](#list_coda-resource-capability)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetCapabilityGrant](https://docs.aws.amazon.com/coda/latest/APIReference/API_GetCapabilityGrant.html)  **
  - **Description:** Grants permission to get the details of a capability grant
  - **Resource types (\*required):** [capability-grant\*](#list_coda-resource-capability-grant)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetDelegation](https://docs.aws.amazon.com/coda/latest/APIReference/API_GetDelegation.html)  **
  - **Description:** Grants permission to get the details of a delegation
  - **Resource types (\*required):** [delegation\*](#list_coda-resource-delegation)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetLinkedAccount](https://docs.aws.amazon.com/coda/latest/APIReference/API_GetLinkedAccount.html)  **
  - **Description:** Grants permission to get the details of a linked account
  - **Resource types (\*required):** [linked-account\*](#list_coda-resource-linked-account)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetPackage](https://docs.aws.amazon.com/coda/latest/APIReference/API_GetPackage.html)  **
  - **Description:** Grants permission to get the details of a package
  - **Resource types (\*required):** [package\*](#list_coda-resource-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetSettings](https://docs.aws.amazon.com/coda/latest/APIReference/API_GetSettings.html)  **
  - **Description:** Grants permission to get the settings of your account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ListAccessGroups](https://docs.aws.amazon.com/coda/latest/APIReference/API_ListAccessGroups.html)  **
  - **Description:** Grants permission to list the access groups in your account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListCapabilities](https://docs.aws.amazon.com/coda/latest/APIReference/API_ListCapabilities.html)  **
  - **Description:** Grants permission to list capabilities in an ownership scope
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListCapabilityGrants](https://docs.aws.amazon.com/coda/latest/APIReference/API_ListCapabilityGrants.html)  **
  - **Description:** Grants permission to list capability grants
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListDelegations](https://docs.aws.amazon.com/coda/latest/APIReference/API_ListDelegations.html)  **
  - **Description:** Grants permission to list the delegations offered by or targeting your account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListLinkedAccounts](https://docs.aws.amazon.com/coda/latest/APIReference/API_ListLinkedAccounts.html)  **
  - **Description:** Grants permission to list the linked accounts in your account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListPackages](https://docs.aws.amazon.com/coda/latest/APIReference/API_ListPackages.html)  **
  - **Description:** Grants permission to list the packages visible to your account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListTagsForResource](https://docs.aws.amazon.com/coda/latest/APIReference/API_ListTagsForResource.html)  **
  - **Description:** Grants permission to list the tags on a resource
  - **Resource types (\*required):** [access-group\*](#list_coda-resource-access-group) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [capability\*](#list_coda-resource-capability) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [capability-grant\*](#list_coda-resource-capability-grant) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [delegation\*](#list_coda-resource-delegation) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [linked-account\*](#list_coda-resource-linked-account) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [package\*](#list_coda-resource-package) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [PutAccessGroupPolicy](https://docs.aws.amazon.com/coda/latest/APIReference/API_PutAccessGroupPolicy.html)  **
  - **Description:** Grants permission to set the resource policy of an access group
  - **Resource types (\*required):** [access-group\*](#list_coda-resource-access-group)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [RejectDelegation](https://docs.aws.amazon.com/coda/latest/APIReference/API_RejectDelegation.html)  **
  - **Description:** Grants permission to reject a delegation that targets your account or organization
  - **Resource types (\*required):** [delegation\*](#list_coda-resource-delegation)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [RejectDelegationRenewal](https://docs.aws.amazon.com/coda/latest/APIReference/API_RejectDelegationRenewal.html)  **
  - **Description:** Grants permission to reject the renewal of a delegation that targets your account or organization
  - **Resource types (\*required):** [delegation\*](#list_coda-resource-delegation)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [RevokeDelegation](https://docs.aws.amazon.com/coda/latest/APIReference/API_RevokeDelegation.html)  **
  - **Description:** Grants permission to revoke a delegation that you offered or that targets your account or organization
  - **Resource types (\*required):** [delegation\*](#list_coda-resource-delegation)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [TagResource](https://docs.aws.amazon.com/coda/latest/APIReference/API_TagResource.html)  **
  - **Description:** Grants permission to add or overwrite tags on a resource
  - **Resource types (\*required):** [access-group](#list_coda-resource-access-group) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_coda-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_coda-aws_TagKeys)
  - **Resource types (\*required):** [capability](#list_coda-resource-capability) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_coda-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_coda-aws_TagKeys)
  - **Resource types (\*required):** [capability-grant](#list_coda-resource-capability-grant) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_coda-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_coda-aws_TagKeys)
  - **Resource types (\*required):** [delegation](#list_coda-resource-delegation) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_coda-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_coda-aws_TagKeys)
  - **Resource types (\*required):** [linked-account](#list_coda-resource-linked-account) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_coda-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_coda-aws_TagKeys)
  - **Resource types (\*required):** [package](#list_coda-resource-package) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_coda-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_coda-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UntagResource](https://docs.aws.amazon.com/coda/latest/APIReference/API_UntagResource.html)  **
  - **Description:** Grants permission to remove tags from a resource
  - **Resource types (\*required):** [access-group](#list_coda-resource-access-group) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_coda-aws_TagKeys)
  - **Resource types (\*required):** [capability](#list_coda-resource-capability) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_coda-aws_TagKeys)
  - **Resource types (\*required):** [capability-grant](#list_coda-resource-capability-grant) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_coda-aws_TagKeys)
  - **Resource types (\*required):** [delegation](#list_coda-resource-delegation) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_coda-aws_TagKeys)
  - **Resource types (\*required):** [linked-account](#list_coda-resource-linked-account) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_coda-aws_TagKeys)
  - **Resource types (\*required):** [package](#list_coda-resource-package) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_coda-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UpdateAccessGroup](https://docs.aws.amazon.com/coda/latest/APIReference/API_UpdateAccessGroup.html)  **
  - **Description:** Grants permission to update the name or description of an access group
  - **Resource types (\*required):** [access-group\*](#list_coda-resource-access-group)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateLinkedAccount](https://docs.aws.amazon.com/coda/latest/APIReference/API_UpdateLinkedAccount.html)  **
  - **Description:** Grants permission to update the display name of a linked account
  - **Resource types (\*required):** [linked-account\*](#list_coda-resource-linked-account)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateSettings](https://docs.aws.amazon.com/coda/latest/APIReference/API_UpdateSettings.html)  **
  - **Description:** Grants permission to update the settings of your account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Write



## Resource types defined by AWS IAM CODA
<a name="list_coda-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [access-group](https://docs.aws.amazon.com/coda/latest/userguide/security-iam.html)  | arn:${Partition}:coda::${Account}:access-group/${AccessGroupId} | [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_) | 
|  [capability](https://docs.aws.amazon.com/coda/latest/userguide/security-iam.html)  | arn:${Partition}:coda::${Account}:capability/${CapabilityId} | [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_) | 
|  [capability-grant](https://docs.aws.amazon.com/coda/latest/userguide/security-iam.html)  | arn:${Partition}:coda::${Account}:capability-grant/${CapabilityGrantId} | [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_) | 
|  [delegation](https://docs.aws.amazon.com/coda/latest/userguide/security-iam.html)  | arn:${Partition}:coda::${Account}:delegation/${DelegationId} | [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_) | 
|  [linked-account](https://docs.aws.amazon.com/coda/latest/userguide/security-iam.html)  | arn:${Partition}:coda::${Account}:linked-account/${LinkedAccountId} | [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_) | 
|  [package](https://docs.aws.amazon.com/coda/latest/userguide/security-iam.html)  | arn:${Partition}:coda::${Account}:package/${PackageId} | [aws:ResourceTag/${TagKey}](#list_coda-aws_ResourceTag___TagKey_) | 

## Condition keys for AWS IAM CODA
<a name="list_coda-policy-keys"></a>

AWS IAM CODA defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [aws:RequestTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-requesttag)  | Filters access by a tag's key and value in a request | String | 
|   [aws:ResourceTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-resourcetag)  | Filters access by the tags associated with the resource | String | 
|   [aws:TagKeys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-tagkeys)  | Filters access by the tag keys in a request | ArrayOfString | 