

# Actions, resources, and condition keys for AWS Amplify UI Builder

AWS Amplify UI Builder (service prefix: `amplifyuibuilder`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/amplify/latest/userguide/).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/amplify/latest/userguide/security-iam.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/amplifyuibuilder/amplifyuibuilder.json) to retrieve structured authorization metadata.

**Topics**
+ [API operations defined by AWS Amplify UI Builder](#list_amplifyuibuilder-operations)
+ [Actions defined by AWS Amplify UI Builder](#list_amplifyuibuilder-actions-as-permissions)
+ [Resource types defined by AWS Amplify UI Builder](#list_amplifyuibuilder-resources-for-iam-policies)
+ [Condition keys for AWS Amplify UI Builder](#list_amplifyuibuilder-policy-keys)

## API operations defined by AWS Amplify UI Builder
<a name="list_amplifyuibuilder-operations"></a>

The following table maps API operations to the IAM actions they authorize. Only condition keys that have static values for the given API and action are listed; for the full set of condition keys supported by each action, see the [Actions table](#list_amplifyuibuilder-actions-as-permissions).




- **   CreateComponent  **
  - **IAM action:**  [amplifyuibuilder:CreateComponent](#list_amplifyuibuilder-action-CreateComponent)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [amplifyuibuilder:TagResource](#list_amplifyuibuilder-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateForm  **
  - **IAM action:**  [amplifyuibuilder:CreateForm](#list_amplifyuibuilder-action-CreateForm)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [amplifyuibuilder:TagResource](#list_amplifyuibuilder-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateTheme  **
  - **IAM action:**  [amplifyuibuilder:CreateTheme](#list_amplifyuibuilder-action-CreateTheme)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [amplifyuibuilder:TagResource](#list_amplifyuibuilder-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   DeleteComponent  **
  - **IAM action:**  [amplifyuibuilder:DeleteComponent](#list_amplifyuibuilder-action-DeleteComponent) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteForm  **
  - **IAM action:**  [amplifyuibuilder:DeleteForm](#list_amplifyuibuilder-action-DeleteForm) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteTheme  **
  - **IAM action:**  [amplifyuibuilder:DeleteTheme](#list_amplifyuibuilder-action-DeleteTheme) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   ExchangeCodeForToken  **
  - **IAM action:**  [amplifyuibuilder:ExchangeCodeForToken](#list_amplifyuibuilder-action-ExchangeCodeForToken) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   ExportComponents  **
  - **IAM action:**  [amplifyuibuilder:ExportComponents](#list_amplifyuibuilder-action-ExportComponents) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ExportForms  **
  - **IAM action:**  [amplifyuibuilder:ExportForms](#list_amplifyuibuilder-action-ExportForms) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ExportThemes  **
  - **IAM action:**  [amplifyuibuilder:ExportThemes](#list_amplifyuibuilder-action-ExportThemes) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCodegenJob  **
  - **IAM action:**  [amplifyuibuilder:GetCodegenJob](#list_amplifyuibuilder-action-GetCodegenJob) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetComponent  **
  - **IAM action:**  [amplifyuibuilder:GetComponent](#list_amplifyuibuilder-action-GetComponent) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetForm  **
  - **IAM action:**  [amplifyuibuilder:GetForm](#list_amplifyuibuilder-action-GetForm) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetMetadata  **
  - **IAM action:**  [amplifyuibuilder:GetMetadata](#list_amplifyuibuilder-action-GetMetadata) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetTheme  **
  - **IAM action:**  [amplifyuibuilder:GetTheme](#list_amplifyuibuilder-action-GetTheme) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListCodegenJobs  **
  - **IAM action:**  [amplifyuibuilder:ListCodegenJobs](#list_amplifyuibuilder-action-ListCodegenJobs) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListComponents  **
  - **IAM action:**  [amplifyuibuilder:ListComponents](#list_amplifyuibuilder-action-ListComponents) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListForms  **
  - **IAM action:**  [amplifyuibuilder:ListForms](#list_amplifyuibuilder-action-ListForms) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListTagsForResource  **
  - **IAM action:**  [amplifyuibuilder:ListTagsForResource](#list_amplifyuibuilder-action-ListTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListThemes  **
  - **IAM action:**  [amplifyuibuilder:ListThemes](#list_amplifyuibuilder-action-ListThemes) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   PutMetadataFlag  **
  - **IAM action:**  [amplifyuibuilder:PutMetadataFlag](#list_amplifyuibuilder-action-PutMetadataFlag) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   RefreshToken  **
  - **IAM action:**  [amplifyuibuilder:RefreshToken](#list_amplifyuibuilder-action-RefreshToken) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartCodegenJob  **
  - **IAM action:**  [amplifyuibuilder:StartCodegenJob](#list_amplifyuibuilder-action-StartCodegenJob) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   TagResource  **
  - **IAM action:**  [amplifyuibuilder:TagResource](#list_amplifyuibuilder-action-TagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UntagResource  **
  - **IAM action:**  [amplifyuibuilder:UntagResource](#list_amplifyuibuilder-action-UntagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UpdateComponent  **
  - **IAM action:**  [amplifyuibuilder:UpdateComponent](#list_amplifyuibuilder-action-UpdateComponent) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateForm  **
  - **IAM action:**  [amplifyuibuilder:UpdateForm](#list_amplifyuibuilder-action-UpdateForm) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateTheme  **
  - **IAM action:**  [amplifyuibuilder:UpdateTheme](#list_amplifyuibuilder-action-UpdateTheme) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write



## Actions defined by AWS Amplify UI Builder
<a name="list_amplifyuibuilder-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.




- **   [CreateComponent](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_CreateComponent.html)  **
  - **Description:** Grants permission to create a component
  - **Resource types (\*required):** 
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_amplifyuibuilder-aws_RequestTag___TagKey_)<br />[aws:TagKeys](#list_amplifyuibuilder-aws_TagKeys)
  - **Access level:** Write

- **   [CreateForm](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_CreateForm.html)  **
  - **Description:** Grants permission to create a form
  - **Resource types (\*required):** 
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_amplifyuibuilder-aws_RequestTag___TagKey_)<br />[aws:TagKeys](#list_amplifyuibuilder-aws_TagKeys)
  - **Access level:** Write

- **   [CreateTheme](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_CreateTheme.html)  **
  - **Description:** Grants permission to create a theme
  - **Resource types (\*required):** 
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_amplifyuibuilder-aws_RequestTag___TagKey_)<br />[aws:TagKeys](#list_amplifyuibuilder-aws_TagKeys)
  - **Access level:** Write

- **   [DeleteComponent](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_DeleteComponent.html)  **
  - **Description:** Grants permission to delete a component
  - **Resource types (\*required):** [ComponentResource\*](#list_amplifyuibuilder-resource-ComponentResource)
  - **Condition keys:** [amplifyuibuilder:ComponentResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceAppId)<br />[amplifyuibuilder:ComponentResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceEnvironmentName)<br />[amplifyuibuilder:ComponentResourceId](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteForm](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_DeleteForm.html)  **
  - **Description:** Grants permission to delete a form
  - **Resource types (\*required):** [FormResource\*](#list_amplifyuibuilder-resource-FormResource)
  - **Condition keys:** [amplifyuibuilder:FormResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_FormResourceAppId)<br />[amplifyuibuilder:FormResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_FormResourceEnvironmentName)<br />[amplifyuibuilder:FormResourceId](#list_amplifyuibuilder-amplifyuibuilder_FormResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteTheme](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_DeleteTheme.html)  **
  - **Description:** Grants permission to delete a theme
  - **Resource types (\*required):** [ThemeResource\*](#list_amplifyuibuilder-resource-ThemeResource)
  - **Condition keys:** [amplifyuibuilder:ThemeResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceAppId)<br />[amplifyuibuilder:ThemeResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceEnvironmentName)<br />[amplifyuibuilder:ThemeResourceId](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [ExchangeCodeForToken](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_ExchangeCodeForToken.html)  **
  - **Description:** Grants permission to exchange a code for a token
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Write

- **   [ExportComponents](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_ExportComponents.html)  **
  - **Description:** Grants permission to export components
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ExportForms](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_ExportForms.html)  **
  - **Description:** Grants permission to export forms
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ExportThemes](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_ExportThemes.html)  **
  - **Description:** Grants permission to export themes
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetCodegenJob](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_GetCodegenJob.html)  **
  - **Description:** Grants permission to get an existing codegen job
  - **Resource types (\*required):** [CodegenJobResource\*](#list_amplifyuibuilder-resource-CodegenJobResource)
  - **Condition keys:** [amplifyuibuilder:CodegenJobResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_CodegenJobResourceAppId)<br />[amplifyuibuilder:CodegenJobResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_CodegenJobResourceEnvironmentName)<br />[amplifyuibuilder:CodegenJobResourceId](#list_amplifyuibuilder-amplifyuibuilder_CodegenJobResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetComponent](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_GetComponent.html)  **
  - **Description:** Grants permission to get an existing component
  - **Resource types (\*required):** [ComponentResource\*](#list_amplifyuibuilder-resource-ComponentResource)
  - **Condition keys:** [amplifyuibuilder:ComponentResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceAppId)<br />[amplifyuibuilder:ComponentResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceEnvironmentName)<br />[amplifyuibuilder:ComponentResourceId](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetForm](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_GetForm.html)  **
  - **Description:** Grants permission to get an existing form
  - **Resource types (\*required):** [FormResource\*](#list_amplifyuibuilder-resource-FormResource)
  - **Condition keys:** [amplifyuibuilder:FormResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_FormResourceAppId)<br />[amplifyuibuilder:FormResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_FormResourceEnvironmentName)<br />[amplifyuibuilder:FormResourceId](#list_amplifyuibuilder-amplifyuibuilder_FormResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetMetadata](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_GetMetadata.html)  **
  - **Description:** Grants permission to get an existing metadata
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetTheme](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_GetTheme.html)  **
  - **Description:** Grants permission to get an existing theme
  - **Resource types (\*required):** [ThemeResource\*](#list_amplifyuibuilder-resource-ThemeResource)
  - **Condition keys:** [amplifyuibuilder:ThemeResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceAppId)<br />[amplifyuibuilder:ThemeResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceEnvironmentName)<br />[amplifyuibuilder:ThemeResourceId](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ListCodegenJobs](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_ListCodegenJobs.html)  **
  - **Description:** Grants permission to list codegen jobs
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListComponents](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_ListComponents.html)  **
  - **Description:** Grants permission to list components
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListForms](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_ListForms.html)  **
  - **Description:** Grants permission to list forms
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListTagsForResource](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_ListTagsForResource.html)  **
  - **Description:** Grants permission to list tags for a specified Amazon Resource Name (ARN)
  - **Resource types (\*required):** [CodegenJobResource](#list_amplifyuibuilder-resource-CodegenJobResource) / **Condition keys:** [amplifyuibuilder:CodegenJobResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_CodegenJobResourceAppId)<br />[amplifyuibuilder:CodegenJobResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_CodegenJobResourceEnvironmentName)<br />[amplifyuibuilder:CodegenJobResourceId](#list_amplifyuibuilder-amplifyuibuilder_CodegenJobResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [ComponentResource](#list_amplifyuibuilder-resource-ComponentResource) / **Condition keys:** [amplifyuibuilder:ComponentResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceAppId)<br />[amplifyuibuilder:ComponentResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceEnvironmentName)<br />[amplifyuibuilder:ComponentResourceId](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [FormResource](#list_amplifyuibuilder-resource-FormResource) / **Condition keys:** [amplifyuibuilder:FormResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_FormResourceAppId)<br />[amplifyuibuilder:FormResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_FormResourceEnvironmentName)<br />[amplifyuibuilder:FormResourceId](#list_amplifyuibuilder-amplifyuibuilder_FormResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [ThemeResource](#list_amplifyuibuilder-resource-ThemeResource) / **Condition keys:** [amplifyuibuilder:ThemeResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceAppId)<br />[amplifyuibuilder:ThemeResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceEnvironmentName)<br />[amplifyuibuilder:ThemeResourceId](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListThemes](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_ListThemes.html)  **
  - **Description:** Grants permission to list themes
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [PutMetadataFlag](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_PutMetadataFlag.html)  **
  - **Description:** Grants permission to put an existing metadata
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Write

- **   [RefreshToken](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_RefreshToken.html)  **
  - **Description:** Grants permission to refresh an access token
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Write

- **   [ResetMetadataFlag](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_ResetMetadataFlag.html)  **
  - **Description:** Grants permission to reset an existing metadata
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Write

- **   [StartCodegenJob](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_StartCodegenJob.html)  **
  - **Description:** Grants permission to start a codegen job
  - **Resource types (\*required):** 
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_amplifyuibuilder-aws_RequestTag___TagKey_)<br />[aws:TagKeys](#list_amplifyuibuilder-aws_TagKeys)
  - **Access level:** Write

- **   [TagResource](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_TagResource.html)  **
  - **Description:** Grants permission to tag the resource with a tag key and value
  - **Resource types (\*required):** [CodegenJobResource](#list_amplifyuibuilder-resource-CodegenJobResource) / **Condition keys:** [amplifyuibuilder:CodegenJobResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_CodegenJobResourceAppId)<br />[amplifyuibuilder:CodegenJobResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_CodegenJobResourceEnvironmentName)<br />[amplifyuibuilder:CodegenJobResourceId](#list_amplifyuibuilder-amplifyuibuilder_CodegenJobResourceId)<br />[aws:RequestTag/${TagKey}](#list_amplifyuibuilder-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_amplifyuibuilder-aws_TagKeys)
  - **Resource types (\*required):** [ComponentResource](#list_amplifyuibuilder-resource-ComponentResource) / **Condition keys:** [amplifyuibuilder:ComponentResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceAppId)<br />[amplifyuibuilder:ComponentResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceEnvironmentName)<br />[amplifyuibuilder:ComponentResourceId](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceId)<br />[aws:RequestTag/${TagKey}](#list_amplifyuibuilder-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_amplifyuibuilder-aws_TagKeys)
  - **Resource types (\*required):** [FormResource](#list_amplifyuibuilder-resource-FormResource) / **Condition keys:** [amplifyuibuilder:FormResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_FormResourceAppId)<br />[amplifyuibuilder:FormResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_FormResourceEnvironmentName)<br />[amplifyuibuilder:FormResourceId](#list_amplifyuibuilder-amplifyuibuilder_FormResourceId)<br />[aws:RequestTag/${TagKey}](#list_amplifyuibuilder-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_amplifyuibuilder-aws_TagKeys)
  - **Resource types (\*required):** [ThemeResource](#list_amplifyuibuilder-resource-ThemeResource) / **Condition keys:** [amplifyuibuilder:ThemeResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceAppId)<br />[amplifyuibuilder:ThemeResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceEnvironmentName)<br />[amplifyuibuilder:ThemeResourceId](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceId)<br />[aws:RequestTag/${TagKey}](#list_amplifyuibuilder-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_amplifyuibuilder-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UntagResource](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_UntagResource.html)  **
  - **Description:** Grants permission to untag a resource with a specified Amazon Resource Name (ARN)
  - **Resource types (\*required):** [CodegenJobResource](#list_amplifyuibuilder-resource-CodegenJobResource) / **Condition keys:** [amplifyuibuilder:CodegenJobResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_CodegenJobResourceAppId)<br />[amplifyuibuilder:CodegenJobResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_CodegenJobResourceEnvironmentName)<br />[amplifyuibuilder:CodegenJobResourceId](#list_amplifyuibuilder-amplifyuibuilder_CodegenJobResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_amplifyuibuilder-aws_TagKeys)
  - **Resource types (\*required):** [ComponentResource](#list_amplifyuibuilder-resource-ComponentResource) / **Condition keys:** [amplifyuibuilder:ComponentResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceAppId)<br />[amplifyuibuilder:ComponentResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceEnvironmentName)<br />[amplifyuibuilder:ComponentResourceId](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_amplifyuibuilder-aws_TagKeys)
  - **Resource types (\*required):** [FormResource](#list_amplifyuibuilder-resource-FormResource) / **Condition keys:** [amplifyuibuilder:FormResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_FormResourceAppId)<br />[amplifyuibuilder:FormResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_FormResourceEnvironmentName)<br />[amplifyuibuilder:FormResourceId](#list_amplifyuibuilder-amplifyuibuilder_FormResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_amplifyuibuilder-aws_TagKeys)
  - **Resource types (\*required):** [ThemeResource](#list_amplifyuibuilder-resource-ThemeResource) / **Condition keys:** [amplifyuibuilder:ThemeResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceAppId)<br />[amplifyuibuilder:ThemeResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceEnvironmentName)<br />[amplifyuibuilder:ThemeResourceId](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_amplifyuibuilder-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UpdateComponent](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_UpdateComponent.html)  **
  - **Description:** Grants permission to update a component
  - **Resource types (\*required):** [ComponentResource\*](#list_amplifyuibuilder-resource-ComponentResource)
  - **Condition keys:** [amplifyuibuilder:ComponentResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceAppId)<br />[amplifyuibuilder:ComponentResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceEnvironmentName)<br />[amplifyuibuilder:ComponentResourceId](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateForm](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_UpdateForm.html)  **
  - **Description:** Grants permission to update a form
  - **Resource types (\*required):** [FormResource\*](#list_amplifyuibuilder-resource-FormResource)
  - **Condition keys:** [amplifyuibuilder:FormResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_FormResourceAppId)<br />[amplifyuibuilder:FormResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_FormResourceEnvironmentName)<br />[amplifyuibuilder:FormResourceId](#list_amplifyuibuilder-amplifyuibuilder_FormResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateTheme](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_UpdateTheme.html)  **
  - **Description:** Grants permission to update a theme
  - **Resource types (\*required):** [ThemeResource\*](#list_amplifyuibuilder-resource-ThemeResource)
  - **Condition keys:** [amplifyuibuilder:ThemeResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceAppId)<br />[amplifyuibuilder:ThemeResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceEnvironmentName)<br />[amplifyuibuilder:ThemeResourceId](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_)
  - **Access level:** Write



## Resource types defined by AWS Amplify UI Builder
<a name="list_amplifyuibuilder-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [CodegenJobResource](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_CodegenJob.html)  | arn:${Partition}:amplifyuibuilder:${Region}:${Account}:app/${AppId}/environment/${EnvironmentName}/codegen-jobs/${Id} | [amplifyuibuilder:CodegenJobResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_CodegenJobResourceAppId)<br />[amplifyuibuilder:CodegenJobResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_CodegenJobResourceEnvironmentName)<br />[amplifyuibuilder:CodegenJobResourceId](#list_amplifyuibuilder-amplifyuibuilder_CodegenJobResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_) | 
|  [ComponentResource](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_Component.html)  | arn:${Partition}:amplifyuibuilder:${Region}:${Account}:app/${AppId}/environment/${EnvironmentName}/components/${Id} | [amplifyuibuilder:ComponentResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceAppId)<br />[amplifyuibuilder:ComponentResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceEnvironmentName)<br />[amplifyuibuilder:ComponentResourceId](#list_amplifyuibuilder-amplifyuibuilder_ComponentResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_) | 
|  [FormResource](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_Form.html)  | arn:${Partition}:amplifyuibuilder:${Region}:${Account}:app/${AppId}/environment/${EnvironmentName}/forms/${Id} | [amplifyuibuilder:FormResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_FormResourceAppId)<br />[amplifyuibuilder:FormResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_FormResourceEnvironmentName)<br />[amplifyuibuilder:FormResourceId](#list_amplifyuibuilder-amplifyuibuilder_FormResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_) | 
|  [ThemeResource](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_Theme.html)  | arn:${Partition}:amplifyuibuilder:${Region}:${Account}:app/${AppId}/environment/${EnvironmentName}/themes/${Id} | [amplifyuibuilder:ThemeResourceAppId](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceAppId)<br />[amplifyuibuilder:ThemeResourceEnvironmentName](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceEnvironmentName)<br />[amplifyuibuilder:ThemeResourceId](#list_amplifyuibuilder-amplifyuibuilder_ThemeResourceId)<br />[aws:ResourceTag/${TagKey}](#list_amplifyuibuilder-aws_ResourceTag___TagKey_) | 

## Condition keys for AWS Amplify UI Builder
<a name="list_amplifyuibuilder-policy-keys"></a>

AWS Amplify UI Builder defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [amplifyuibuilder:CodegenJobResourceAppId](https://docs.aws.amazon.com/amplify/latest/APIReference/API_App.html)  | Filters access by the app ID | String | 
|   [amplifyuibuilder:CodegenJobResourceEnvironmentName](https://docs.aws.amazon.com/amplify/latest/APIReference/API_BackendEnvironment.html)  | Filters access by the backend environment name | String | 
|   [amplifyuibuilder:CodegenJobResourceId](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_CodegenJob.html)  | Filters access by the codegen job ID | String | 
|   [amplifyuibuilder:ComponentResourceAppId](https://docs.aws.amazon.com/amplify/latest/APIReference/API_App.html)  | Filters access by the app ID | String | 
|   [amplifyuibuilder:ComponentResourceEnvironmentName](https://docs.aws.amazon.com/amplify/latest/APIReference/API_BackendEnvironment.html)  | Filters access by the backend environment name | String | 
|   [amplifyuibuilder:ComponentResourceId](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_Component.html)  | Filters access by the component ID | String | 
|   [amplifyuibuilder:FormResourceAppId](https://docs.aws.amazon.com/amplify/latest/APIReference/API_App.html)  | Filters access by the app ID | String | 
|   [amplifyuibuilder:FormResourceEnvironmentName](https://docs.aws.amazon.com/amplify/latest/APIReference/API_BackendEnvironment.html)  | Filters access by the backend environment name | String | 
|   [amplifyuibuilder:FormResourceId](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_Form.html)  | Filters access by the form ID | String | 
|   [amplifyuibuilder:ThemeResourceAppId](https://docs.aws.amazon.com/amplify/latest/APIReference/API_App.html)  | Filters access by the app ID | String | 
|   [amplifyuibuilder:ThemeResourceEnvironmentName](https://docs.aws.amazon.com/amplify/latest/APIReference/API_BackendEnvironment.html)  | Filters access by the backend environment name | String | 
|   [amplifyuibuilder:ThemeResourceId](https://docs.aws.amazon.com/amplifyuibuilder/latest/APIReference/API_Theme.html)  | Filters access by the theme ID | String | 
|   [aws:RequestTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-requesttag)  | Filters access by the tags that are passed in the request | String | 
|   [aws:ResourceTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-resourcetag)  | Filters access by the tags associated with the resource | String | 
|   [aws:TagKeys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-tagkeys)  | Filters access by the tag keys that are passed in the request | ArrayOfString | 