

# Actions, resources, and condition keys for AWS Cloud Extensions

AWS Cloud Extensions (service prefix: `cloudextensions`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/systems-manager/latest/userguide/cloud-extensions.html).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/systems-manager-cloud-extensions/latest/APIReference/).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/systems-manager/latest/userguide/cloud-extensions-security.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/cloudextensions/cloudextensions.json) to retrieve structured authorization metadata.

**Topics**
+ [API operations defined by AWS Cloud Extensions](#list_cloudextensions-operations)
+ [Actions defined by AWS Cloud Extensions](#list_cloudextensions-actions-as-permissions)
+ [Resource types defined by AWS Cloud Extensions](#list_cloudextensions-resources-for-iam-policies)
+ [Condition keys for AWS Cloud Extensions](#list_cloudextensions-policy-keys)

## API operations defined by AWS Cloud Extensions
<a name="list_cloudextensions-operations"></a>

The following table maps API operations to the IAM actions they authorize. Only condition keys that have static values for the given API and action are listed; for the full set of condition keys supported by each action, see the [Actions table](#list_cloudextensions-actions-as-permissions).




- **   CreateProfile  **
  - **IAM action:**  [cloudextensions:CreateProfile](#list_cloudextensions-action-CreateProfile)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [cloudextensions:TagResource](#list_cloudextensions-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** cloudextensions.amazonaws.com / **Access level:** Write

- **   CreateProfileEntry  **
  - **IAM action:**  [cloudextensions:CreateProfileEntry](#list_cloudextensions-action-CreateProfileEntry)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [cloudextensions:TagResource](#list_cloudextensions-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** cloudextensions.amazonaws.com / **Access level:** Write

- **   DeleteProfile  **
  - **IAM action:**  [cloudextensions:DeleteProfile](#list_cloudextensions-action-DeleteProfile) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteProfileEntry  **
  - **IAM action:**  [cloudextensions:DeleteProfileEntry](#list_cloudextensions-action-DeleteProfileEntry) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   GetExtension  **
  - **IAM action:**  [cloudextensions:GetExtension](#list_cloudextensions-action-GetExtension) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetProfile  **
  - **IAM action:**  [cloudextensions:GetProfile](#list_cloudextensions-action-GetProfile) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetProfileEntry  **
  - **IAM action:**  [cloudextensions:GetProfileEntry](#list_cloudextensions-action-GetProfileEntry) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListExtensionVersions  **
  - **IAM action:**  [cloudextensions:ListExtensionVersions](#list_cloudextensions-action-ListExtensionVersions) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListExtensions  **
  - **IAM action:**  [cloudextensions:ListExtensions](#list_cloudextensions-action-ListExtensions) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListProfileEntries  **
  - **IAM action:**  [cloudextensions:ListProfileEntries](#list_cloudextensions-action-ListProfileEntries) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListProfiles  **
  - **IAM action:**  [cloudextensions:ListProfiles](#list_cloudextensions-action-ListProfiles) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListTagsForResource  **
  - **IAM action:**  [cloudextensions:ListTagsForResource](#list_cloudextensions-action-ListTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   TagResource  **
  - **IAM action:**  [cloudextensions:TagResource](#list_cloudextensions-action-TagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UntagResource  **
  - **IAM action:**  [cloudextensions:UntagResource](#list_cloudextensions-action-UntagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UpdateProfile  **
  - **IAM action:**  [cloudextensions:UpdateProfile](#list_cloudextensions-action-UpdateProfile)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** cloudextensions.amazonaws.com / **Access level:** Write

- **   UpdateProfileEntry  **
  - **IAM action:**  [cloudextensions:UpdateProfileEntry](#list_cloudextensions-action-UpdateProfileEntry)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** cloudextensions.amazonaws.com / **Access level:** Write



## Actions defined by AWS Cloud Extensions
<a name="list_cloudextensions-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.




- **   [CreateProfile](https://docs.aws.amazon.com/systems-manager-cloud-extensions/latest/APIReference/API_CreateProfile.html)  **
  - **Description:** Grants permission to create a profile
  - **Resource types (\*required):** [profile\*](#list_cloudextensions-resource-profile)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_cloudextensions-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_cloudextensions-aws_TagKeys)
  - **Access level:** Write

- **   [CreateProfileEntry](https://docs.aws.amazon.com/systems-manager-cloud-extensions/latest/APIReference/API_CreateProfileEntry.html)  **
  - **Description:** Grants permission to create a profile entry that adds an extension to a profile
  - **Resource types (\*required):** [extension\*](#list_cloudextensions-resource-extension) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_cloudextensions-aws_RequestTag___TagKey_)<br />[aws:TagKeys](#list_cloudextensions-aws_TagKeys)
  - **Resource types (\*required):** [profileentry\*](#list_cloudextensions-resource-profileentry) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_cloudextensions-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_cloudextensions-aws_TagKeys)
  - **Access level:** Write

- **   [DeleteProfile](https://docs.aws.amazon.com/systems-manager-cloud-extensions/latest/APIReference/API_DeleteProfile.html)  **
  - **Description:** Grants permission to delete a profile
  - **Resource types (\*required):** [profile\*](#list_cloudextensions-resource-profile)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteProfileEntry](https://docs.aws.amazon.com/systems-manager-cloud-extensions/latest/APIReference/API_DeleteProfileEntry.html)  **
  - **Description:** Grants permission to remove a profile entry, removing the extension from the profile
  - **Resource types (\*required):** [profileentry\*](#list_cloudextensions-resource-profileentry)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [GetExtension](https://docs.aws.amazon.com/systems-manager-cloud-extensions/latest/APIReference/API_GetExtension.html)  **
  - **Description:** Grants permission to retrieve information about an extension
  - **Resource types (\*required):** [extension\*](#list_cloudextensions-resource-extension)
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetProfile](https://docs.aws.amazon.com/systems-manager-cloud-extensions/latest/APIReference/API_GetProfile.html)  **
  - **Description:** Grants permission to retrieve information about a profile
  - **Resource types (\*required):** [profile\*](#list_cloudextensions-resource-profile)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetProfileEntry](https://docs.aws.amazon.com/systems-manager-cloud-extensions/latest/APIReference/API_GetProfileEntry.html)  **
  - **Description:** Grants permission to retrieve a profile entry by its profile and entry identifiers
  - **Resource types (\*required):** [profileentry\*](#list_cloudextensions-resource-profileentry)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ListExtensionVersions](https://docs.aws.amazon.com/systems-manager-cloud-extensions/latest/APIReference/API_ListExtensionVersions.html)  **
  - **Description:** Grants permission to list versions of an extension
  - **Resource types (\*required):** [extension\*](#list_cloudextensions-resource-extension)
  - **Condition keys:**  
  - **Access level:** List

- **   [ListExtensions](https://docs.aws.amazon.com/systems-manager-cloud-extensions/latest/APIReference/API_ListExtensions.html)  **
  - **Description:** Grants permission to list extensions
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListProfileEntries](https://docs.aws.amazon.com/systems-manager-cloud-extensions/latest/APIReference/API_ListProfileEntries.html)  **
  - **Description:** Grants permission to list profile entries for a given profile
  - **Resource types (\*required):** [profile\*](#list_cloudextensions-resource-profile)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListProfiles](https://docs.aws.amazon.com/systems-manager-cloud-extensions/latest/APIReference/API_ListProfiles.html)  **
  - **Description:** Grants permission to list profiles
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListTagsForResource](https://docs.aws.amazon.com/systems-manager-cloud-extensions/latest/APIReference/API_ListTagsForResource.html)  **
  - **Description:** Grants permission to list the tags of a Cloud Extensions resource
  - **Resource types (\*required):** [profile](#list_cloudextensions-resource-profile) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [profileentry](#list_cloudextensions-resource-profileentry) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [SyncState](https://docs.aws.amazon.com/systems-manager/latest/userguide/cloud-extensions-security.html#cloud-extensions-security-permissions-for-the-runtime)  **
  - **Description:** Grants permission to the Cloud Extensions runtime to sync profile state and retrieve extension artifacts
  - **Resource types (\*required):** [profile\*](#list_cloudextensions-resource-profile)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [TagResource](https://docs.aws.amazon.com/systems-manager-cloud-extensions/latest/APIReference/API_TagResource.html)  **
  - **Description:** Grants permission to add or replace tags on a Cloud Extensions resource
  - **Resource types (\*required):** [profile](#list_cloudextensions-resource-profile) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_cloudextensions-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_cloudextensions-aws_TagKeys)
  - **Resource types (\*required):** [profileentry](#list_cloudextensions-resource-profileentry) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_cloudextensions-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_cloudextensions-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UntagResource](https://docs.aws.amazon.com/systems-manager-cloud-extensions/latest/APIReference/API_UntagResource.html)  **
  - **Description:** Grants permission to remove tags from a Cloud Extensions resource
  - **Resource types (\*required):** [profile](#list_cloudextensions-resource-profile) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_cloudextensions-aws_TagKeys)
  - **Resource types (\*required):** [profileentry](#list_cloudextensions-resource-profileentry) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_cloudextensions-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UpdateProfile](https://docs.aws.amazon.com/systems-manager-cloud-extensions/latest/APIReference/API_UpdateProfile.html)  **
  - **Description:** Grants permission to update a profile
  - **Resource types (\*required):** [profile\*](#list_cloudextensions-resource-profile)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateProfileEntry](https://docs.aws.amazon.com/systems-manager-cloud-extensions/latest/APIReference/API_UpdateProfileEntry.html)  **
  - **Description:** Grants permission to update a profile entry's configuration
  - **Resource types (\*required):** [extension\*](#list_cloudextensions-resource-extension) / **Condition keys:**  
  - **Resource types (\*required):** [profileentry\*](#list_cloudextensions-resource-profileentry) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_)
  - **Access level:** Write



## Resource types defined by AWS Cloud Extensions
<a name="list_cloudextensions-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [extension](https://docs.aws.amazon.com/systems-manager/latest/userguide/cloud-extensions-security.html#cloud-extensions-security-iam-permissions-for-the-cloud-extensions-api)  | arn:${Partition}:cloudextensions::aws:extensions/${ExtensionId} |   | 
|  [profile](https://docs.aws.amazon.com/systems-manager/latest/userguide/cloud-extensions-security.html#cloud-extensions-security-iam-permissions-for-the-cloud-extensions-api)  | arn:${Partition}:cloudextensions:${Region}:${Account}:profiles/${ProfileId} | [aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_) | 
|  [profileentry](https://docs.aws.amazon.com/systems-manager/latest/userguide/cloud-extensions-security.html#cloud-extensions-security-iam-permissions-for-the-cloud-extensions-api)  | arn:${Partition}:cloudextensions:${Region}:${Account}:profiles/${ProfileId}/entries/${ProfileEntryId} | [aws:ResourceTag/${TagKey}](#list_cloudextensions-aws_ResourceTag___TagKey_) | 

## Condition keys for AWS Cloud Extensions
<a name="list_cloudextensions-policy-keys"></a>

AWS Cloud Extensions defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [aws:RequestTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-requesttag)  | Filters access by the tags that are passed in the request | String | 
|   [aws:ResourceTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-resourcetag)  | Filters access by the tags associated with the resource | String | 
|   [aws:TagKeys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-tagkeys)  | Filters access by the tag keys that are passed in the request | ArrayOfString | 