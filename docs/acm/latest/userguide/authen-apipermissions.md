

# ACM API permissions: Actions and resources reference

When you set up access control and write permissions policies that you can attach to an IAM user or role, you can use the following table as a reference. The first column in the table lists each AWS Certificate Manager API operation. You specify actions in a policy's `Action` element. The remaining columns provide the additional information: 

 You can use the IAM policy elements in your ACM policies to express conditions. For a complete list, see [Available Keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html#AvailableKeys) in the *IAM User Guide*. 

**Note**  
 To specify an action, use the `acm:` prefix followed by the API operation name (for example, `acm:RequestCertificate`). 

Use the scroll bars to see the rest of the table.


**ACM API operations and permissions**  

| ACM API Operations | Required Permissions (API Operations) | Resources | 
| --- | --- | --- | 
| [AddTagsToCertificate](https://docs.aws.amazon.com/acm/latest/APIReference/API_AddTagsToCertificate.html) | `acm:AddTagsToCertificate` | `arn:aws:acm:{{region}}:{{account}}:certificate/{{certificate_ID}}` | 
| [DeleteCertificate](https://docs.aws.amazon.com/acm/latest/APIReference/API_DeleteCertificate.html) | `acm:DeleteCertificate` | `arn:aws:acm:{{region}}:{{account}}:certificate/{{certificate_ID}}` | 
| [DeleteMemberCertificate](https://docs.aws.amazon.com/acm/latest/APIReference/API_DeleteMemberCertificate.html) | `acm:DeleteMemberCertificate` | `*` (all resources) | 
| [DeleteMemberCertificateAuthority](https://docs.aws.amazon.com/acm/latest/APIReference/API_DeleteMemberCertificateAuthority.html) | `acm:DeleteMemberCertificateAuthority` | `*` (all resources) | 
| [DescribeCertificate](https://docs.aws.amazon.com/acm/latest/APIReference/API_DescribeCertificate.html) | `acm:DescribeCertificate` | `arn:aws:acm:{{region}}:{{account}}:certificate/{{certificate_ID}}` | 
| [ExportCertificate](https://docs.aws.amazon.com/acm/latest/APIReference/API_ExportCertificate.html) | `acm:ExportCertificate` | `arn:aws:acm:{{region}}:{{account}}:certificate/{{certificate_ID}}` | 
| [GetAccountConfiguration](https://docs.aws.amazon.com/acm/latest/APIReference/API_GetAccountConfiguration.html) | `acm:GetAccountConfiguration` | `*` (all resources) | 
| [GetCertificate](https://docs.aws.amazon.com/acm/latest/APIReference/API_GetCertificate.html) | `acm:GetCertificate` | `arn:aws:acm:{{region}}:{{account}}:certificate/{{certificate_ID}}` | 
| [GetInventoryConfiguration](https://docs.aws.amazon.com/acm/latest/APIReference/API_GetInventoryConfiguration.html) | `acm:GetInventoryConfiguration` | `*` (all resources) | 
| [GetInventoryInsights](https://docs.aws.amazon.com/acm/latest/APIReference/API_GetInventoryInsights.html) | `acm:GetInventoryInsights` | `*` (all resources) | 
| [ImportCertificate](https://docs.aws.amazon.com/acm/latest/APIReference/API_ImportCertificate.html) | `acm:ImportCertificate` | `arn:aws:acm:{{region}}:{{account}}:certificate/*`<br />or<br />`*` (all resources) | 
| [ListCertificates](https://docs.aws.amazon.com/acm/latest/APIReference/API_ListCertificates.html) | `acm:ListCertificates` | `*` (all resources) | 
| [ListInventoryFindings](https://docs.aws.amazon.com/acm/latest/APIReference/API_ListInventoryFindings.html) | `acm:ListInventoryFindings` | `*` (all resources) | 
| [ListInventoryRelatedResources](https://docs.aws.amazon.com/acm/latest/APIReference/API_ListInventoryRelatedResources.html) | `acm:ListInventoryRelatedResources` | `*` (all resources) | 
| [ListInventoryUsages](https://docs.aws.amazon.com/acm/latest/APIReference/API_ListInventoryUsages.html) | `acm:ListInventoryUsages` | `*` (all resources) | 
| [ListTagsForCertificate](https://docs.aws.amazon.com/acm/latest/APIReference/API_ListTagsForCertificate.html) | `acm:ListTagsForCertificate` | `arn:aws:acm:{{region}}:{{account}}:certificate/{{certificate_ID}}` | 
| [ListTagsForResource](https://docs.aws.amazon.com/acm/latest/APIReference/API_ListTagsForResource.html) | `acm:ListTagsForResource` | `arn:aws:acm:{{region}}:{{account}}:{{resource-type}}/{{resource_ID}}` | 
| [PutAccountConfiguration](https://docs.aws.amazon.com/acm/latest/APIReference/API_PutAccountConfiguration.html) | `acm:PutAccountConfiguration` | `*` (all resources) | 
| [PutInventoryConfiguration](https://docs.aws.amazon.com/acm/latest/APIReference/API_PutInventoryConfiguration.html) | `acm:PutInventoryConfiguration` | `*` (all resources) | 
| [RemoveTagsFromCertificate](https://docs.aws.amazon.com/acm/latest/APIReference/API_RemoveTagsFromCertificate.html) | `acm:RemoveTagsFromCertificate` | `arn:aws:acm:{{region}}:{{account}}:certificate/{{certificate_ID}}` | 
| [RenewMemberCertificate](https://docs.aws.amazon.com/acm/latest/APIReference/API_RenewMemberCertificate.html) | `acm:RenewMemberCertificate` | `*` (all resources) | 
| [RequestCertificate](https://docs.aws.amazon.com/acm/latest/APIReference/API_RequestCertificate.html) | `acm:RequestCertificate` | `arn:aws:acm:{{region}}:{{account}}:certificate/*`<br />or<br />`*` (all resources) | 
| [ResendValidationEmail](https://docs.aws.amazon.com/acm/latest/APIReference/API_ResendValidationEmail.html) | `acm:ResendValidationEmail` | arn:aws:acm:{{region}}:{{account}}:certificate/{{certificate\_ID}} | 
| [RestoreMemberCertificateAuthority](https://docs.aws.amazon.com/acm/latest/APIReference/API_RestoreMemberCertificateAuthority.html) | `acm:RestoreMemberCertificateAuthority` | `*` (all resources) | 
| [RevokeMemberCertificate](https://docs.aws.amazon.com/acm/latest/APIReference/API_RevokeMemberCertificate.html) | `acm:RevokeMemberCertificate` | `*` (all resources) | 
| [RevokeMemberIssuedCertificate](https://docs.aws.amazon.com/acm/latest/APIReference/API_RevokeMemberIssuedCertificate.html) | `acm:RevokeMemberIssuedCertificate` | `*` (all resources) | 
| [SearchCertificates](https://docs.aws.amazon.com/acm/latest/APIReference/API_SearchCertificates.html) | `acm:SearchCertificates` | `*` (all resources) | 
| [SearchInventory](https://docs.aws.amazon.com/acm/latest/APIReference/API_SearchInventory.html) | `acm:SearchInventory` | `*` (all resources) | 
| [TagResource](https://docs.aws.amazon.com/acm/latest/APIReference/API_TagResource.html) | `acm:TagResource` | `arn:aws:acm:{{region}}:{{account}}:{{resource-type}}/{{resource_ID}}` | 
| [UntagResource](https://docs.aws.amazon.com/acm/latest/APIReference/API_UntagResource.html) | `acm:UntagResource` | `arn:aws:acm:{{region}}:{{account}}:{{resource-type}}/{{resource_ID}}` | 
| [UpdateCertificateOptions](https://docs.aws.amazon.com/acm/latest/APIReference/API_UpdateCertificateOptions.html) | `acm:UpdateCertificateOptions` | `arn:aws:acm:{{region}}:{{account}}:certificate/{{certificate_ID}}` | 
| [UpdateMemberCertificateAuthority](https://docs.aws.amazon.com/acm/latest/APIReference/API_UpdateMemberCertificateAuthority.html) | `acm:UpdateMemberCertificateAuthority` | `*` (all resources) | 
| [UpdateMemberCertificateOptions](https://docs.aws.amazon.com/acm/latest/APIReference/API_UpdateMemberCertificateOptions.html) | `acm:UpdateMemberCertificateOptions` | `*` (all resources) | 

The operations of certificate actions for organizations, such as `RenewMemberCertificate` and `DeleteMemberCertificateAuthority`, all use the `acm` namespace, including the operations that change AWS Private CA resources. An existing `acm:*` allow includes them, and an `acm-pca:*` deny doesn't match them. For more information, see [Manage certificates across your organization](acm-certificate-actions.md).

All eight member operations support the condition keys `acm:MemberAccountId`, `acm:MemberRegion`, and `acm:MemberResourceArn`, for the account, Region, and ARN of the target resource. For more information, see [How ACM authorizes a member operation](acm-certificate-actions.md#acm-certificate-actions-authz).