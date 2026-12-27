

# Actions, resources, and condition keys for AWS IAM CredentialBroker

AWS IAM CredentialBroker (service prefix: `credentialbroker`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/IAM/latest/UserGuide/credential-broker.html).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/credentialbroker/latest/APIReference/).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/credential-broker.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/credentialbroker/credentialbroker.json) to retrieve structured authorization metadata.

**Topics**
+ [API operations defined by AWS IAM CredentialBroker](#list_credentialbroker-operations)
+ [Actions defined by AWS IAM CredentialBroker](#list_credentialbroker-actions-as-permissions)
+ [Resource types defined by AWS IAM CredentialBroker](#list_credentialbroker-resources-for-iam-policies)
+ [Condition keys for AWS IAM CredentialBroker](#list_credentialbroker-policy-keys)

## API operations defined by AWS IAM CredentialBroker
<a name="list_credentialbroker-operations"></a>

The following table maps API operations to the IAM actions they authorize. Only condition keys that have static values for the given API and action are listed; for the full set of condition keys supported by each action, see the [Actions table](#list_credentialbroker-actions-as-permissions).




- **   CompleteOAuthSessionBinding  **
  - **SDK client:** credentialbroker
  - **IAM action:**  [credentialbroker:CompleteOAuthSessionBinding](#list_credentialbroker-action-CompleteOAuthSessionBinding) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   GetApiKey  **
  - **SDK client:** credentialbroker
  - **IAM action:**  [credentialbroker:GetApiKey](#list_credentialbroker-action-GetApiKey) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetOAuthToken  **
  - **SDK client:** credentialbroker
  - **IAM action:**  [credentialbroker:GetOAuthToken](#list_credentialbroker-action-GetOAuthToken) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartOAuthSession  **
  - **SDK client:** credentialbroker
  - **IAM action:**  [credentialbroker:StartOAuthSession](#list_credentialbroker-action-StartOAuthSession) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateCredentialProvider  **
  - **SDK client:** credentialbroker-control
  - **IAM action:**  [credentialbroker:CreateCredentialProvider](#list_credentialbroker-action-CreateCredentialProvider)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [credentialbroker:TagResource](#list_credentialbroker-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateCredentialProviderPool  **
  - **SDK client:** credentialbroker-control
  - **IAM action:**  [credentialbroker:CreateCredentialProviderPool](#list_credentialbroker-action-CreateCredentialProviderPool)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [credentialbroker:TagResource](#list_credentialbroker-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   DeleteCredentialProvider  **
  - **SDK client:** credentialbroker-control
  - **IAM action:**  [credentialbroker:DeleteCredentialProvider](#list_credentialbroker-action-DeleteCredentialProvider) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteCredentialProviderPool  **
  - **SDK client:** credentialbroker-control
  - **IAM action:**  [credentialbroker:DeleteCredentialProviderPool](#list_credentialbroker-action-DeleteCredentialProviderPool) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   GetCredentialProvider  **
  - **SDK client:** credentialbroker-control
  - **IAM action:**  [credentialbroker:GetCredentialProvider](#list_credentialbroker-action-GetCredentialProvider) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCredentialProviderPool  **
  - **SDK client:** credentialbroker-control
  - **IAM action:**  [credentialbroker:GetCredentialProviderPool](#list_credentialbroker-action-GetCredentialProviderPool) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListCredentialProviderPools  **
  - **SDK client:** credentialbroker-control
  - **IAM action:**  [credentialbroker:ListCredentialProviderPools](#list_credentialbroker-action-ListCredentialProviderPools) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListCredentialProviders  **
  - **SDK client:** credentialbroker-control
  - **IAM action:**  [credentialbroker:ListCredentialProviders](#list_credentialbroker-action-ListCredentialProviders) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListTagsForResource  **
  - **SDK client:** credentialbroker-control
  - **IAM action:**  [credentialbroker:ListTagsForResource](#list_credentialbroker-action-ListTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   TagResource  **
  - **SDK client:** credentialbroker-control
  - **IAM action:**  [credentialbroker:TagResource](#list_credentialbroker-action-TagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UntagResource  **
  - **SDK client:** credentialbroker-control
  - **IAM action:**  [credentialbroker:UntagResource](#list_credentialbroker-action-UntagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UpdateCredentialProvider  **
  - **SDK client:** credentialbroker-control
  - **IAM action:**  [credentialbroker:UpdateCredentialProvider](#list_credentialbroker-action-UpdateCredentialProvider) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateCredentialProviderPool  **
  - **SDK client:** credentialbroker-control
  - **IAM action:**  [credentialbroker:UpdateCredentialProviderPool](#list_credentialbroker-action-UpdateCredentialProviderPool) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write



## Actions defined by AWS IAM CredentialBroker
<a name="list_credentialbroker-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.




- **   [Authorize](https://docs.aws.amazon.com/credentialbroker/latest/APIReference/API_Authorize.html)  **
  - **Description:** Grants permission to start the browser authorization step of an interactive consent flow
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Write

- **   [Callback](https://docs.aws.amazon.com/credentialbroker/latest/APIReference/API_Callback.html)  **
  - **Description:** Grants permission to receive the authorization server callback for an interactive consent flow
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Write

- **   [CompleteOAuthSessionBinding](https://docs.aws.amazon.com/credentialbroker/latest/APIReference/API_CompleteOAuthSessionBinding.html)  **
  - **Description:** Grants permission to complete the session binding for a consent session
  - **Resource types (\*required):** [credentialprovider\*](#list_credentialbroker-resource-credentialprovider)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreateCredentialProvider](https://docs.aws.amazon.com/credentialbroker-control/latest/APIReference/API_CreateCredentialProvider.html)  **
  - **Description:** Grants permission to create a credential provider under a parent credential provider pool
  - **Resource types (\*required):** [credentialprovider\*](#list_credentialbroker-resource-credentialprovider) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_credentialbroker-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_credentialbroker-aws_TagKeys)
  - **Resource types (\*required):** [credentialproviderpool\*](#list_credentialbroker-resource-credentialproviderpool) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_credentialbroker-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_credentialbroker-aws_TagKeys)
  - **Access level:** Write

- **   [CreateCredentialProviderPool](https://docs.aws.amazon.com/credentialbroker-control/latest/APIReference/API_CreateCredentialProviderPool.html)  **
  - **Description:** Grants permission to create a credential provider pool
  - **Resource types (\*required):** [credentialproviderpool\*](#list_credentialbroker-resource-credentialproviderpool)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_credentialbroker-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_credentialbroker-aws_TagKeys)
  - **Access level:** Write

- **   [DeleteCredentialProvider](https://docs.aws.amazon.com/credentialbroker-control/latest/APIReference/API_DeleteCredentialProvider.html)  **
  - **Description:** Grants permission to delete a credential provider
  - **Resource types (\*required):** [credentialprovider\*](#list_credentialbroker-resource-credentialprovider) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [credentialproviderpool\*](#list_credentialbroker-resource-credentialproviderpool) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteCredentialProviderPool](https://docs.aws.amazon.com/credentialbroker-control/latest/APIReference/API_DeleteCredentialProviderPool.html)  **
  - **Description:** Grants permission to delete a credential provider pool
  - **Resource types (\*required):** [credentialproviderpool\*](#list_credentialbroker-resource-credentialproviderpool)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [GetApiKey](https://docs.aws.amazon.com/credentialbroker/latest/APIReference/API_GetApiKey.html)  **
  - **Description:** Grants permission to retrieve the API key held by an API key credential provider
  - **Resource types (\*required):** [credentialprovider\*](#list_credentialbroker-resource-credentialprovider)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetCredentialProvider](https://docs.aws.amazon.com/credentialbroker-control/latest/APIReference/API_GetCredentialProvider.html)  **
  - **Description:** Grants permission to get details of a credential provider
  - **Resource types (\*required):** [credentialprovider\*](#list_credentialbroker-resource-credentialprovider) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [credentialproviderpool\*](#list_credentialbroker-resource-credentialproviderpool) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetCredentialProviderPool](https://docs.aws.amazon.com/credentialbroker-control/latest/APIReference/API_GetCredentialProviderPool.html)  **
  - **Description:** Grants permission to get details of a credential provider pool
  - **Resource types (\*required):** [credentialproviderpool\*](#list_credentialbroker-resource-credentialproviderpool)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetOAuthToken](https://docs.aws.amazon.com/credentialbroker/latest/APIReference/API_GetOAuthToken.html)  **
  - **Description:** Grants permission to retrieve an OAuth access token from a credential provider
  - **Resource types (\*required):** [credentialprovider\*](#list_credentialbroker-resource-credentialprovider)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [ListCredentialProviderPools](https://docs.aws.amazon.com/credentialbroker-control/latest/APIReference/API_ListCredentialProviderPools.html)  **
  - **Description:** Grants permission to list credential provider pools
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListCredentialProviders](https://docs.aws.amazon.com/credentialbroker-control/latest/APIReference/API_ListCredentialProviders.html)  **
  - **Description:** Grants permission to list the credential providers in a credential provider pool
  - **Resource types (\*required):** [credentialproviderpool\*](#list_credentialbroker-resource-credentialproviderpool)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListTagsForResource](https://docs.aws.amazon.com/credentialbroker-control/latest/APIReference/API_ListTagsForResource.html)  **
  - **Description:** Grants permission to list the tags attached to a credential provider pool or a credential provider
  - **Resource types (\*required):** [credentialprovider](#list_credentialbroker-resource-credentialprovider) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [credentialproviderpool](#list_credentialbroker-resource-credentialproviderpool) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [StartOAuthSession](https://docs.aws.amazon.com/credentialbroker/latest/APIReference/API_StartOAuthSession.html)  **
  - **Description:** Grants permission to start a consent session for a credential provider
  - **Resource types (\*required):** [credentialprovider\*](#list_credentialbroker-resource-credentialprovider)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [TagResource](https://docs.aws.amazon.com/credentialbroker-control/latest/APIReference/API_TagResource.html)  **
  - **Description:** Grants permission to add or replace tags on a credential provider pool or a credential provider
  - **Resource types (\*required):** [credentialprovider](#list_credentialbroker-resource-credentialprovider) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_credentialbroker-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_credentialbroker-aws_TagKeys)
  - **Resource types (\*required):** [credentialproviderpool](#list_credentialbroker-resource-credentialproviderpool) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_credentialbroker-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_credentialbroker-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UntagResource](https://docs.aws.amazon.com/credentialbroker-control/latest/APIReference/API_UntagResource.html)  **
  - **Description:** Grants permission to remove tags from a credential provider pool or a credential provider
  - **Resource types (\*required):** [credentialprovider](#list_credentialbroker-resource-credentialprovider) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_credentialbroker-aws_TagKeys)
  - **Resource types (\*required):** [credentialproviderpool](#list_credentialbroker-resource-credentialproviderpool) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_credentialbroker-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UpdateCredentialProvider](https://docs.aws.amazon.com/credentialbroker-control/latest/APIReference/API_UpdateCredentialProvider.html)  **
  - **Description:** Grants permission to update a credential provider
  - **Resource types (\*required):** [credentialprovider\*](#list_credentialbroker-resource-credentialprovider) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [credentialproviderpool\*](#list_credentialbroker-resource-credentialproviderpool) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateCredentialProviderPool](https://docs.aws.amazon.com/credentialbroker-control/latest/APIReference/API_UpdateCredentialProviderPool.html)  **
  - **Description:** Grants permission to update a credential provider pool
  - **Resource types (\*required):** [credentialproviderpool\*](#list_credentialbroker-resource-credentialproviderpool)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_)
  - **Access level:** Write



## Resource types defined by AWS IAM CredentialBroker
<a name="list_credentialbroker-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [credentialprovider](https://docs.aws.amazon.com/credentialbroker-control/latest/APIReference/API_CreateCredentialProvider.html)  | arn:${Partition}:credentialbroker:${Region}:${Account}:credentialproviderpool/${CredentialProviderPoolId}/credentialprovider/${CredentialProviderId} | [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_) | 
|  [credentialproviderpool](https://docs.aws.amazon.com/credentialbroker-control/latest/APIReference/API_CreateCredentialProviderPool.html)  | arn:${Partition}:credentialbroker:${Region}:${Account}:credentialproviderpool/${CredentialProviderPoolId} | [aws:ResourceTag/${TagKey}](#list_credentialbroker-aws_ResourceTag___TagKey_) | 

## Condition keys for AWS IAM CredentialBroker
<a name="list_credentialbroker-policy-keys"></a>

AWS IAM CredentialBroker defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [aws:RequestTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-requesttag)  | Filters access by a tag's key and value in a request | String | 
|   [aws:ResourceTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-resourcetag)  | Filters access by the tags associated with the resource | String | 
|   [aws:TagKeys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-tagkeys)  | Filters access by the tag keys in a request | ArrayOfString | 