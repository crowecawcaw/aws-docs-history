

# Actions, resources, and condition keys for AWS Telco Network Builder

AWS Telco Network Builder (service prefix: `tnb`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/tnb/latest/ug/how-tnb-works.html).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/tnb/latest/APIReference/Welcome.html).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/tnb/latest/ug/security-iam.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/tnb/tnb.json) to retrieve structured authorization metadata.

**Topics**
+ [Actions defined by AWS Telco Network Builder](#list_tnb-actions-as-permissions)
+ [Resource types defined by AWS Telco Network Builder](#list_tnb-resources-for-iam-policies)
+ [Condition keys for AWS Telco Network Builder](#list_tnb-policy-keys)

## Actions defined by AWS Telco Network Builder
<a name="list_tnb-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.




- **   [CancelSolNetworkOperation](https://docs.aws.amazon.com/tnb/latest/APIReference/API_CancelSolNetworkOperation.html)  **
  - **Description:** Grants permission to cancel a network operation
  - **Resource types (\*required):** [network-operation\*](#list_tnb-resource-network-operation)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreateSolFunctionPackage](https://docs.aws.amazon.com/tnb/latest/APIReference/API_CreateSolFunctionPackage.html)  **
  - **Description:** Grants permission to create a function package
  - **Resource types (\*required):** [function-package\*](#list_tnb-resource-function-package)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_tnb-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Access level:** Write

- **   [CreateSolNetworkInstance](https://docs.aws.amazon.com/tnb/latest/APIReference/API_CreateSolNetworkInstance.html)  **
  - **Description:** Grants permission to create a network instance
  - **Resource types (\*required):** [network-instance\*](#list_tnb-resource-network-instance) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_tnb-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Resource types (\*required):** [network-package\*](#list_tnb-resource-network-package) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_tnb-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Access level:** Write

- **   [CreateSolNetworkPackage](https://docs.aws.amazon.com/tnb/latest/APIReference/API_CreateSolNetworkPackage.html)  **
  - **Description:** Grants permission to create a network package
  - **Resource types (\*required):** [network-package\*](#list_tnb-resource-network-package)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_tnb-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Access level:** Write

- **   [DeleteSolFunctionPackage](https://docs.aws.amazon.com/tnb/latest/APIReference/API_DeleteSolFunctionPackage.html)  **
  - **Description:** Grants permission to delete a function package
  - **Resource types (\*required):** [function-package\*](#list_tnb-resource-function-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteSolNetworkInstance](https://docs.aws.amazon.com/tnb/latest/APIReference/API_DeleteSolNetworkInstance.html)  **
  - **Description:** Grants permission to delete a network instance
  - **Resource types (\*required):** [network-instance\*](#list_tnb-resource-network-instance)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteSolNetworkPackage](https://docs.aws.amazon.com/tnb/latest/APIReference/API_DeleteSolNetworkPackage.html)  **
  - **Description:** Grants permission to delete a network package
  - **Resource types (\*required):** [network-package\*](#list_tnb-resource-network-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [GetSolFunctionInstance](https://docs.aws.amazon.com/tnb/latest/APIReference/API_GetSolFunctionInstance.html)  **
  - **Description:** Grants permission to get a function instance
  - **Resource types (\*required):** [function-instance\*](#list_tnb-resource-function-instance)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetSolFunctionPackage](https://docs.aws.amazon.com/tnb/latest/APIReference/API_GetSolFunctionPackage.html)  **
  - **Description:** Grants permission to get a function package
  - **Resource types (\*required):** [function-package\*](#list_tnb-resource-function-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetSolFunctionPackageContent](https://docs.aws.amazon.com/tnb/latest/APIReference/API_GetSolFunctionPackageContent.html)  **
  - **Description:** Grants permission to get a function package contents
  - **Resource types (\*required):** [function-package\*](#list_tnb-resource-function-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetSolFunctionPackageDescriptor](https://docs.aws.amazon.com/tnb/latest/APIReference/API_GetSolFunctionPackageDescriptor.html)  **
  - **Description:** Grants permission to get a function package descriptor
  - **Resource types (\*required):** [function-package\*](#list_tnb-resource-function-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetSolNetworkInstance](https://docs.aws.amazon.com/tnb/latest/APIReference/API_GetSolNetworkInstance.html)  **
  - **Description:** Grants permission to get a network instance
  - **Resource types (\*required):** [network-instance\*](#list_tnb-resource-network-instance)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetSolNetworkOperation](https://docs.aws.amazon.com/tnb/latest/APIReference/API_GetSolNetworkOperation.html)  **
  - **Description:** Grants permission to get a network operation
  - **Resource types (\*required):** [network-operation\*](#list_tnb-resource-network-operation)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetSolNetworkPackage](https://docs.aws.amazon.com/tnb/latest/APIReference/API_GetSolNetworkPackage.html)  **
  - **Description:** Grants permission to get a network package
  - **Resource types (\*required):** [network-package\*](#list_tnb-resource-network-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetSolNetworkPackageContent](https://docs.aws.amazon.com/tnb/latest/APIReference/API_GetSolNetworkPackageContent.html)  **
  - **Description:** Grants permission to get a network package contents
  - **Resource types (\*required):** [network-package\*](#list_tnb-resource-network-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetSolNetworkPackageDescriptor](https://docs.aws.amazon.com/tnb/latest/APIReference/API_GetSolNetworkPackageDescriptor.html)  **
  - **Description:** Grants permission to get a network package descriptor
  - **Resource types (\*required):** [network-package\*](#list_tnb-resource-network-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [InstantiateSolNetworkInstance](https://docs.aws.amazon.com/tnb/latest/APIReference/API_InstantiateSolNetworkInstance.html)  **
  - **Description:** Grants permission to instantiate a network instance
  - **Resource types (\*required):** [network-instance\*](#list_tnb-resource-network-instance)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_tnb-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Access level:** Write

- **   [ListSolFunctionInstances](https://docs.aws.amazon.com/tnb/latest/APIReference/API_ListSolFunctionInstances.html)  **
  - **Description:** Grants permission to list function instances
  - **Resource types (\*required):** [function-instance\*](#list_tnb-resource-function-instance)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListSolFunctionPackages](https://docs.aws.amazon.com/tnb/latest/APIReference/API_ListSolFunctionPackages.html)  **
  - **Description:** Grants permission to list function packages
  - **Resource types (\*required):** [function-package\*](#list_tnb-resource-function-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListSolNetworkInstances](https://docs.aws.amazon.com/tnb/latest/APIReference/API_ListSolNetworkInstances.html)  **
  - **Description:** Grants permission to list network instances
  - **Resource types (\*required):** [network-instance\*](#list_tnb-resource-network-instance)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListSolNetworkOperations](https://docs.aws.amazon.com/tnb/latest/APIReference/API_ListSolNetworkOperations.html)  **
  - **Description:** Grants permission to list network operations
  - **Resource types (\*required):** [network-operation\*](#list_tnb-resource-network-operation)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListSolNetworkPackages](https://docs.aws.amazon.com/tnb/latest/APIReference/API_ListSolNetworkPackages.html)  **
  - **Description:** Grants permission to list network packages
  - **Resource types (\*required):** [network-package\*](#list_tnb-resource-network-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListTagsForResource](https://docs.aws.amazon.com/tnb/latest/APIReference/API_ListTagsForResource.html)  **
  - **Description:** Grants permission to return a list of tags for a resource
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [PutSolFunctionPackageContent](https://docs.aws.amazon.com/tnb/latest/APIReference/API_PutSolFunctionPackageContent.html)  **
  - **Description:** Grants permission to upload function package content
  - **Resource types (\*required):** [function-package\*](#list_tnb-resource-function-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [PutSolNetworkPackageContent](https://docs.aws.amazon.com/tnb/latest/APIReference/API_PutSolNetworkPackageContent.html)  **
  - **Description:** Grants permission to upload network package content
  - **Resource types (\*required):** [network-package\*](#list_tnb-resource-network-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [TagResource](https://docs.aws.amazon.com/tnb/latest/APIReference/API_TagResource.html)  **
  - **Description:** Grants permission to add tags to the specified resource
  - **Resource types (\*required):** [function-instance](#list_tnb-resource-function-instance) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_tnb-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Resource types (\*required):** [function-package](#list_tnb-resource-function-package) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_tnb-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Resource types (\*required):** [network-instance](#list_tnb-resource-network-instance) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_tnb-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Resource types (\*required):** [network-operation](#list_tnb-resource-network-operation) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_tnb-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Resource types (\*required):** [network-package](#list_tnb-resource-network-package) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_tnb-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [TerminateSolNetworkInstance](https://docs.aws.amazon.com/tnb/latest/APIReference/API_TerminateSolNetworkInstance.html)  **
  - **Description:** Grants permission to terminate a network instance
  - **Resource types (\*required):** [network-instance\*](#list_tnb-resource-network-instance)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_tnb-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Access level:** Write

- **   [UntagResource](https://docs.aws.amazon.com/tnb/latest/APIReference/API_UntagResource.html)  **
  - **Description:** Grants permission to remove tags from the specified resource
  - **Resource types (\*required):** [function-instance](#list_tnb-resource-function-instance) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Resource types (\*required):** [function-package](#list_tnb-resource-function-package) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Resource types (\*required):** [network-instance](#list_tnb-resource-network-instance) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Resource types (\*required):** [network-operation](#list_tnb-resource-network-operation) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Resource types (\*required):** [network-package](#list_tnb-resource-network-package) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UpdateSolFunctionPackage](https://docs.aws.amazon.com/tnb/latest/APIReference/API_UpdateSolFunctionPackage.html)  **
  - **Description:** Grants permission to update a function package
  - **Resource types (\*required):** [function-package\*](#list_tnb-resource-function-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateSolNetworkInstance](https://docs.aws.amazon.com/tnb/latest/APIReference/API_UpdateSolNetworkInstance.html)  **
  - **Description:** Grants permission to update a network instance
  - **Resource types (\*required):** [function-instance\*](#list_tnb-resource-function-instance) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_tnb-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Resource types (\*required):** [network-instance\*](#list_tnb-resource-network-instance) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_tnb-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_tnb-aws_TagKeys)
  - **Access level:** Write

- **   [UpdateSolNetworkPackage](https://docs.aws.amazon.com/tnb/latest/APIReference/API_UpdateSolNetworkPackage.html)  **
  - **Description:** Grants permission to update a network package
  - **Resource types (\*required):** [network-package\*](#list_tnb-resource-network-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [ValidateSolFunctionPackageContent](https://docs.aws.amazon.com/tnb/latest/APIReference/API_ValidateSolFunctionPackageContent.html)  **
  - **Description:** Grants permission to validate function package content
  - **Resource types (\*required):** [function-package\*](#list_tnb-resource-function-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [ValidateSolNetworkPackageContent](https://docs.aws.amazon.com/tnb/latest/APIReference/API_ValidateSolNetworkPackageContent.html)  **
  - **Description:** Grants permission to validate network package content
  - **Resource types (\*required):** [network-package\*](#list_tnb-resource-network-package)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_)
  - **Access level:** Write



## Resource types defined by AWS Telco Network Builder
<a name="list_tnb-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [function-instance](https://docs.aws.amazon.com/tnb/latest/ug/function-packages.html)  | arn:${Partition}:tnb:${Region}:${Account}:function-instance/${FunctionInstanceId} | [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_) | 
|  [function-package](https://docs.aws.amazon.com/tnb/latest/ug/function-packages.html)  | arn:${Partition}:tnb:${Region}:${Account}:function-package/${FunctionPackageId} | [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_) | 
|  [network-instance](https://docs.aws.amazon.com/tnb/latest/ug/network-instances.html)  | arn:${Partition}:tnb:${Region}:${Account}:network-instance/${NetworkInstanceId} | [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_) | 
|  [network-operation](https://docs.aws.amazon.com/tnb/latest/ug/network-operations.html)  | arn:${Partition}:tnb:${Region}:${Account}:network-operation/${NetworkOperationId} | [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_) | 
|  [network-package](https://docs.aws.amazon.com/tnb/latest/ug/network-packages.html)  | arn:${Partition}:tnb:${Region}:${Account}:network-package/${NetworkPackageId} | [aws:ResourceTag/${TagKey}](#list_tnb-aws_ResourceTag___TagKey_) | 

## Condition keys for AWS Telco Network Builder
<a name="list_tnb-policy-keys"></a>

AWS Telco Network Builder defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [aws:RequestTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-requesttag)  | Filters access by checking the presence of tag key-value pairs in the request | String | 
|   [aws:ResourceTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-resourcetag)  | Filters access by checking tag key-value pairs attached to the resource | String | 
|   [aws:TagKeys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-tagkeys)  | Filters access by presence of tag keys in the request | ArrayOfString | 