

# Actions, resources, and condition keys for AWS Partner Central

AWS Partner Central (service prefix: `partnercentral`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/partner-central/latest/getting-started/).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/partner-central/latest/APIReference/).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/partner-central/latest/APIReference/access-control.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/partnercentral/partnercentral.json) to retrieve structured authorization metadata.

**Topics**
+ [API operations defined by AWS Partner Central](#list_partner-central-operations)
+ [Actions defined by AWS Partner Central](#list_partner-central-actions-as-permissions)
+ [Permission-only actions for AWS Partner Central](#list_partner-central-permission-only-actions)
+ [Resource types defined by AWS Partner Central](#list_partner-central-resources-for-iam-policies)
+ [Condition keys for AWS Partner Central](#list_partner-central-policy-keys)

## API operations defined by AWS Partner Central
<a name="list_partner-central-operations"></a>

The following table maps API operations to the IAM actions they authorize. Only condition keys that have static values for the given API and action are listed; for the full set of condition keys supported by each action, see the [Actions table](#list_partner-central-actions-as-permissions).




- **   AcceptConnectionInvitation  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:AcceptConnectionInvitation](#list_partner-central-action-AcceptConnectionInvitation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   AssociateAwsTrainingCertificationEmailDomain  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:AssociateAwsTrainingCertificationEmailDomain](#list_partner-central-action-AssociateAwsTrainingCertificationEmailDomain) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   AssociateBusinessPlan  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:AssociateBusinessPlan](#list_partner-central-action-AssociateBusinessPlan) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CancelBusinessPlan  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:CancelBusinessPlan](#list_partner-central-action-CancelBusinessPlan) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CancelBusinessPlanSubmissionTask  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:CancelBusinessPlanSubmissionTask](#list_partner-central-action-CancelBusinessPlanSubmissionTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CancelConnection  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:CancelConnection](#list_partner-central-action-CancelConnection) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CancelConnectionInvitation  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:CancelConnectionInvitation](#list_partner-central-action-CancelConnectionInvitation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CancelProfileUpdateTask  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:CancelProfileUpdateTask](#list_partner-central-action-CancelProfileUpdateTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateBusinessPlan  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:CreateBusinessPlan](#list_partner-central-action-CreateBusinessPlan)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateBusinessPlanItem  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:CreateBusinessPlanItem](#list_partner-central-action-CreateBusinessPlanItem) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateConnectionInvitation  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:CreateConnectionInvitation](#list_partner-central-action-CreateConnectionInvitation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreatePartner  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:CreatePartner](#list_partner-central-action-CreatePartner)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   DeleteBusinessPlanAttachment  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:DeleteBusinessPlanAttachment](#list_partner-central-action-DeleteBusinessPlanAttachment) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DisassociateAwsTrainingCertificationEmailDomain  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:DisassociateAwsTrainingCertificationEmailDomain](#list_partner-central-action-DisassociateAwsTrainingCertificationEmailDomain) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   GetAllianceLeadContact  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetAllianceLeadContact](#list_partner-central-action-GetAllianceLeadContact) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetBusinessPlan  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetBusinessPlan](#list_partner-central-action-GetBusinessPlan) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetBusinessPlanAttachment  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetBusinessPlanAttachment](#list_partner-central-action-GetBusinessPlanAttachment) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetBusinessPlanAttachmentImportTask  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetBusinessPlanAttachmentImportTask](#list_partner-central-action-GetBusinessPlanAttachmentImportTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetBusinessPlanItem  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetBusinessPlanItem](#list_partner-central-action-GetBusinessPlanItem) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetBusinessPlanItemSchema  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetBusinessPlanItemSchema](#list_partner-central-action-GetBusinessPlanItemSchema) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetBusinessPlanSettings  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetBusinessPlanSettings](#list_partner-central-action-GetBusinessPlanSettings) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetBusinessPlanSubmissionTask  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetBusinessPlanSubmissionTask](#list_partner-central-action-GetBusinessPlanSubmissionTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetConnection  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetConnection](#list_partner-central-action-GetConnection) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetConnectionInvitation  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetConnectionInvitation](#list_partner-central-action-GetConnectionInvitation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetConnectionPreferences  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetConnectionPreferences](#list_partner-central-action-GetConnectionPreferences) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetPartner  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetPartner](#list_partner-central-action-GetPartner) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetProfileUpdateTask  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetProfileUpdateTask](#list_partner-central-action-GetProfileUpdateTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetProfileVisibility  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetProfileVisibility](#list_partner-central-action-GetProfileVisibility) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetQualificationsAssociationDetails  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetQualificationsAssociationDetails](#list_partner-central-action-GetQualificationsAssociationDetails) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetQualificationsAssociationTask  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetQualificationsAssociationTask](#list_partner-central-action-GetQualificationsAssociationTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetQualificationsDisassociationTask  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetQualificationsDisassociationTask](#list_partner-central-action-GetQualificationsDisassociationTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetVerification  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:GetVerification](#list_partner-central-action-GetVerification) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListBusinessPlanAssociations  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:ListBusinessPlanAssociations](#list_partner-central-action-ListBusinessPlanAssociations) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListBusinessPlanAttachmentImportTasks  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:ListBusinessPlanAttachmentImportTasks](#list_partner-central-action-ListBusinessPlanAttachmentImportTasks) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListBusinessPlanAttachments  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:ListBusinessPlanAttachments](#list_partner-central-action-ListBusinessPlanAttachments) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListBusinessPlanHistory  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:ListBusinessPlanHistory](#list_partner-central-action-ListBusinessPlanHistory) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListBusinessPlanItems  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:ListBusinessPlanItems](#list_partner-central-action-ListBusinessPlanItems) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListBusinessPlanSubmissionTasks  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:ListBusinessPlanSubmissionTasks](#list_partner-central-action-ListBusinessPlanSubmissionTasks) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListBusinessPlans  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:ListBusinessPlans](#list_partner-central-action-ListBusinessPlans) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListConnectionInvitations  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:ListConnectionInvitations](#list_partner-central-action-ListConnectionInvitations) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListConnections  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:ListConnections](#list_partner-central-action-ListConnections) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListPartners  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:ListPartners](#list_partner-central-action-ListPartners) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListTagsForResource  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:ListTagsForResource](#list_partner-central-action-ListTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   PutAllianceLeadContact  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:PutAllianceLeadContact](#list_partner-central-action-PutAllianceLeadContact) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   PutBusinessPlanSettings  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:PutBusinessPlanSettings](#list_partner-central-action-PutBusinessPlanSettings) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   PutProfileVisibility  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:PutProfileVisibility](#list_partner-central-action-PutProfileVisibility) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   RejectConnectionInvitation  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:RejectConnectionInvitation](#list_partner-central-action-RejectConnectionInvitation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   SendEmailVerificationCode  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:SendEmailVerificationCode](#list_partner-central-action-SendEmailVerificationCode) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartBusinessPlanAttachmentImportTask  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:StartBusinessPlanAttachmentImportTask](#list_partner-central-action-StartBusinessPlanAttachmentImportTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartBusinessPlanSubmissionTask  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:StartBusinessPlanSubmissionTask](#list_partner-central-action-StartBusinessPlanSubmissionTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartProfileUpdateTask  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:StartProfileUpdateTask](#list_partner-central-action-StartProfileUpdateTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartQualificationsAssociationTask  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:StartQualificationsAssociationTask](#list_partner-central-action-StartQualificationsAssociationTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartQualificationsDisassociationTask  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:StartQualificationsDisassociationTask](#list_partner-central-action-StartQualificationsDisassociationTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartVerification  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:StartVerification](#list_partner-central-action-StartVerification) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   TagResource  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UntagResource  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:UntagResource](#list_partner-central-action-UntagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UpdateBusinessPlan  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:UpdateBusinessPlan](#list_partner-central-action-UpdateBusinessPlan) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateBusinessPlanItem  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:UpdateBusinessPlanItem](#list_partner-central-action-UpdateBusinessPlanItem) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateConnectionPreferences  **
  - **SDK client:** partnercentral-account
  - **IAM action:**  [partnercentral:UpdateConnectionPreferences](#list_partner-central-action-UpdateConnectionPreferences) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateDataSubscription  **
  - **SDK client:** partnercentral-analytics
  - **IAM action:**  [partnercentral:CreateDataSubscription](#list_partner-central-action-CreateDataSubscription) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteDataSubscription  **
  - **SDK client:** partnercentral-analytics
  - **IAM action:**  [partnercentral:DeleteDataSubscription](#list_partner-central-action-DeleteDataSubscription) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   GetDataSubscription  **
  - **SDK client:** partnercentral-analytics
  - **IAM action:**  [partnercentral:GetDataSubscription](#list_partner-central-action-GetDataSubscription) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListDataSubscriptions  **
  - **SDK client:** partnercentral-analytics
  - **IAM action:**  [partnercentral:ListDataSubscriptions](#list_partner-central-action-ListDataSubscriptions) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListTagsForResource  **
  - **SDK client:** partnercentral-analytics
  - **IAM action:**  [partnercentral:ListTagsForResource](#list_partner-central-action-ListTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   TagResource  **
  - **SDK client:** partnercentral-analytics
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UntagResource  **
  - **SDK client:** partnercentral-analytics
  - **IAM action:**  [partnercentral:UntagResource](#list_partner-central-action-UntagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   AmendBenefitApplication  **
  - **SDK client:** partnercentral-benefits
  - **IAM action:**  [partnercentral:AmendBenefitApplication](#list_partner-central-action-AmendBenefitApplication) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   AssociateBenefitApplicationResource  **
  - **SDK client:** partnercentral-benefits
  - **IAM action:**  [partnercentral:AssociateBenefitApplicationResource](#list_partner-central-action-AssociateBenefitApplicationResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CancelBenefitApplication  **
  - **SDK client:** partnercentral-benefits
  - **IAM action:**  [partnercentral:CancelBenefitApplication](#list_partner-central-action-CancelBenefitApplication) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateBenefitApplication  **
  - **SDK client:** partnercentral-benefits
  - **IAM action:**  [partnercentral:CreateBenefitApplication](#list_partner-central-action-CreateBenefitApplication)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   DisassociateBenefitApplicationResource  **
  - **SDK client:** partnercentral-benefits
  - **IAM action:**  [partnercentral:DisassociateBenefitApplicationResource](#list_partner-central-action-DisassociateBenefitApplicationResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   GetBenefit  **
  - **SDK client:** partnercentral-benefits
  - **IAM action:**  [partnercentral:GetBenefit](#list_partner-central-action-GetBenefit) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetBenefitAllocation  **
  - **SDK client:** partnercentral-benefits
  - **IAM action:**  [partnercentral:GetBenefitAllocation](#list_partner-central-action-GetBenefitAllocation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetBenefitApplication  **
  - **SDK client:** partnercentral-benefits
  - **IAM action:**  [partnercentral:GetBenefitApplication](#list_partner-central-action-GetBenefitApplication) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListBenefitAllocations  **
  - **SDK client:** partnercentral-benefits
  - **IAM action:**  [partnercentral:ListBenefitAllocations](#list_partner-central-action-ListBenefitAllocations) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListBenefitApplications  **
  - **SDK client:** partnercentral-benefits
  - **IAM action:**  [partnercentral:ListBenefitApplications](#list_partner-central-action-ListBenefitApplications) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListBenefits  **
  - **SDK client:** partnercentral-benefits
  - **IAM action:**  [partnercentral:ListBenefits](#list_partner-central-action-ListBenefits) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListTagsForResource  **
  - **SDK client:** partnercentral-benefits
  - **IAM action:**  [partnercentral:ListTagsForResource](#list_partner-central-action-ListTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   RecallBenefitApplication  **
  - **SDK client:** partnercentral-benefits
  - **IAM action:**  [partnercentral:RecallBenefitApplication](#list_partner-central-action-RecallBenefitApplication) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   SubmitBenefitApplication  **
  - **SDK client:** partnercentral-benefits
  - **IAM action:**  [partnercentral:SubmitBenefitApplication](#list_partner-central-action-SubmitBenefitApplication) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   TagResource  **
  - **SDK client:** partnercentral-benefits
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UntagResource  **
  - **SDK client:** partnercentral-benefits
  - **IAM action:**  [partnercentral:UntagResource](#list_partner-central-action-UntagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UpdateBenefitApplication  **
  - **SDK client:** partnercentral-benefits
  - **IAM action:**  [partnercentral:UpdateBenefitApplication](#list_partner-central-action-UpdateBenefitApplication) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   AcceptChannelHandshake  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:AcceptChannelHandshake](#list_partner-central-action-AcceptChannelHandshake) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CancelChannelContract  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:CancelChannelContract](#list_partner-central-action-CancelChannelContract) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CancelChannelHandshake  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:CancelChannelHandshake](#list_partner-central-action-CancelChannelHandshake) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateChannelContract  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:CreateChannelContract](#list_partner-central-action-CreateChannelContract)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:GetProgramManagementAccount](#list_partner-central-action-GetProgramManagementAccount)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read
  - **IAM action:**  [partnercentral:GetRelationship](#list_partner-central-action-GetRelationship)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read

- **   CreateChannelHandshake  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:CreateChannelHandshake](#list_partner-central-action-CreateChannelHandshake)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:GetProgramManagementAccount](#list_partner-central-action-GetProgramManagementAccount)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read
  - **IAM action:**  [partnercentral:GetRelationship](#list_partner-central-action-GetRelationship)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateProgramManagementAccount  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:CreateProgramManagementAccount](#list_partner-central-action-CreateProgramManagementAccount)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateRelationship  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:CreateRelationship](#list_partner-central-action-CreateRelationship)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:GetProgramManagementAccount](#list_partner-central-action-GetProgramManagementAccount)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   DeleteProgramManagementAccount  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:DeleteProgramManagementAccount](#list_partner-central-action-DeleteProgramManagementAccount) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteRelationship  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:DeleteRelationship](#list_partner-central-action-DeleteRelationship) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   GetChannelContract  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:GetChannelContract](#list_partner-central-action-GetChannelContract) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetRelationship  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:GetRelationship](#list_partner-central-action-GetRelationship) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListChannelContracts  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:ListChannelContracts](#list_partner-central-action-ListChannelContracts) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListChannelHandshakes  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:ListChannelHandshakes](#list_partner-central-action-ListChannelHandshakes) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListProgramManagementAccounts  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:ListProgramManagementAccounts](#list_partner-central-action-ListProgramManagementAccounts) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListRelationships  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:ListRelationships](#list_partner-central-action-ListRelationships) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListTagsForResource  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:ListTagsForResource](#list_partner-central-action-ListTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   RejectChannelHandshake  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:RejectChannelHandshake](#list_partner-central-action-RejectChannelHandshake) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   TagResource  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UntagResource  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:UntagResource](#list_partner-central-action-UntagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UpdateProgramManagementAccount  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:UpdateProgramManagementAccount](#list_partner-central-action-UpdateProgramManagementAccount) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateRelationship  **
  - **SDK client:** partnercentral-channel
  - **IAM action:**  [partnercentral:UpdateRelationship](#list_partner-central-action-UpdateRelationship) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   BatchCreateCampaignAsset  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:BatchCreateCampaignAsset](#list_partner-central-action-BatchCreateCampaignAsset) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateCampaign  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:CreateCampaign](#list_partner-central-action-CreateCampaign)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateSocialConnectionAuthorizationUrl  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:CreateSocialConnectionAuthorizationUrl](#list_partner-central-action-CreateSocialConnectionAuthorizationUrl) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeactivateCampaignAsset  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:DeactivateCampaignAsset](#list_partner-central-action-DeactivateCampaignAsset) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteCampaign  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:DeleteCampaign](#list_partner-central-action-DeleteCampaign) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteCampaignAsset  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:DeleteCampaignAsset](#list_partner-central-action-DeleteCampaignAsset) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteSocialConnection  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:DeleteSocialConnection](#list_partner-central-action-DeleteSocialConnection) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   GetCampaign  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:GetCampaign](#list_partner-central-action-GetCampaign) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCampaignAsset  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:GetCampaignAsset](#list_partner-central-action-GetCampaignAsset) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCampaignAssetActivationTask  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:GetCampaignAssetActivationTask](#list_partner-central-action-GetCampaignAssetActivationTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCampaignAssetExportTask  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:GetCampaignAssetExportTask](#list_partner-central-action-GetCampaignAssetExportTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCampaignTemplate  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:GetCampaignTemplate](#list_partner-central-action-GetCampaignTemplate) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListCampaignAssets  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:ListCampaignAssets](#list_partner-central-action-ListCampaignAssets) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListCampaigns  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:ListCampaigns](#list_partner-central-action-ListCampaigns) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListSocialConnections  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:ListSocialConnections](#list_partner-central-action-ListSocialConnections) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListTagsForResource  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:ListTagsForResource](#list_partner-central-action-ListTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   SearchCampaignTemplates  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:SearchCampaignTemplates](#list_partner-central-action-SearchCampaignTemplates) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   StartCampaignAssetActivationTask  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:StartCampaignAssetActivationTask](#list_partner-central-action-StartCampaignAssetActivationTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartCampaignAssetExportTask  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:StartCampaignAssetExportTask](#list_partner-central-action-StartCampaignAssetExportTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   TagResource  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UntagResource  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:UntagResource](#list_partner-central-action-UntagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UpdateCampaign  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:UpdateCampaign](#list_partner-central-action-UpdateCampaign) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateCampaignAsset  **
  - **SDK client:** partnercentral-marketing
  - **IAM action:**  [partnercentral:UpdateCampaignAsset](#list_partner-central-action-UpdateCampaignAsset) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateMarketplaceRevenueShare  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:CreateMarketplaceRevenueShare](#list_partner-central-action-CreateMarketplaceRevenueShare)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateMarketplaceRevenueShareAllocation  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:CreateMarketplaceRevenueShareAllocation](#list_partner-central-action-CreateMarketplaceRevenueShareAllocation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateRevenueAttribution  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:CreateRevenueAttribution](#list_partner-central-action-CreateRevenueAttribution)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   GetMarketplaceRevenueShare  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:GetMarketplaceRevenueShare](#list_partner-central-action-GetMarketplaceRevenueShare) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetMarketplaceRevenueShareAllocation  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:GetMarketplaceRevenueShareAllocation](#list_partner-central-action-GetMarketplaceRevenueShareAllocation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetRevenueAttribution  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:GetRevenueAttribution](#list_partner-central-action-GetRevenueAttribution) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetRevenueAttributionAllocation  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:GetRevenueAttributionAllocation](#list_partner-central-action-GetRevenueAttributionAllocation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetRevenueAttributionAllocationsTask  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:GetRevenueAttributionAllocationsTask](#list_partner-central-action-GetRevenueAttributionAllocationsTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListMarketplaceRevenueShareAllocations  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:ListMarketplaceRevenueShareAllocations](#list_partner-central-action-ListMarketplaceRevenueShareAllocations) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListMarketplaceRevenueShares  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:ListMarketplaceRevenueShares](#list_partner-central-action-ListMarketplaceRevenueShares) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListRevenueAttributionAllocations  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:ListRevenueAttributionAllocations](#list_partner-central-action-ListRevenueAttributionAllocations) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListRevenueAttributions  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:ListRevenueAttributions](#list_partner-central-action-ListRevenueAttributions) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListTagsForResource  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:ListTagsForResource](#list_partner-central-action-ListTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   StartRevenueAttributionAllocationsTask  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:StartRevenueAttributionAllocationsTask](#list_partner-central-action-StartRevenueAttributionAllocationsTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   TagResource  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UntagResource  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:UntagResource](#list_partner-central-action-UntagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UpdateMarketplaceRevenueShare  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:UpdateMarketplaceRevenueShare](#list_partner-central-action-UpdateMarketplaceRevenueShare) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateMarketplaceRevenueShareAllocation  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:UpdateMarketplaceRevenueShareAllocation](#list_partner-central-action-UpdateMarketplaceRevenueShareAllocation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateRevenueAttribution  **
  - **SDK client:** partnercentral-revenue-measurement
  - **IAM action:**  [partnercentral:UpdateRevenueAttribution](#list_partner-central-action-UpdateRevenueAttribution) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   AcceptEngagementInvitation  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:AcceptEngagementInvitation](#list_partner-central-action-AcceptEngagementInvitation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   AssignOpportunity  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:AssignOpportunity](#list_partner-central-action-AssignOpportunity) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   AssociateOpportunity  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:AssociateOpportunity](#list_partner-central-action-AssociateOpportunity) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateCustomerAccount  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:CreateCustomerAccount](#list_partner-central-action-CreateCustomerAccount) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateEngagement  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:CreateEngagement](#list_partner-central-action-CreateEngagement) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateEngagementContext  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:CreateEngagementContext](#list_partner-central-action-CreateEngagementContext)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:GetEngagement](#list_partner-central-action-GetEngagement)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read

- **   CreateEngagementInvitation  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:CreateEngagementInvitation](#list_partner-central-action-CreateEngagementInvitation)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:GetEngagement](#list_partner-central-action-GetEngagement)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read

- **   CreateOpportunity  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:CreateOpportunity](#list_partner-central-action-CreateOpportunity)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateResourceSnapshot  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:CreateResourceSnapshot](#list_partner-central-action-CreateResourceSnapshot)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:GetAwsOpportunitySummary](#list_partner-central-action-GetAwsOpportunitySummary)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read
  - **IAM action:**  [partnercentral:GetOpportunity](#list_partner-central-action-GetOpportunity)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read

- **   CreateResourceSnapshotJob  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:CreateResourceSnapshot](#list_partner-central-action-CreateResourceSnapshot)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:CreateResourceSnapshotJob](#list_partner-central-action-CreateResourceSnapshotJob)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:GetOpportunity](#list_partner-central-action-GetOpportunity)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   DeleteCustomerAccount  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:DeleteCustomerAccount](#list_partner-central-action-DeleteCustomerAccount) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteResourceSnapshotJob  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:DeleteResourceSnapshotJob](#list_partner-central-action-DeleteResourceSnapshotJob) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DisassociateOpportunity  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:DisassociateOpportunity](#list_partner-central-action-DisassociateOpportunity) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   GetAwsOpportunitySummary  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:GetAwsOpportunitySummary](#list_partner-central-action-GetAwsOpportunitySummary) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCustomerAccount  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:GetCustomerAccount](#list_partner-central-action-GetCustomerAccount) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCustomerAccountBulkJob  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:GetCustomerAccountBulkJob](#list_partner-central-action-GetCustomerAccountBulkJob) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCustomerAccountBulkJobReportUrl  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:GetCustomerAccountBulkJobReportUrl](#list_partner-central-action-GetCustomerAccountBulkJobReportUrl) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCustomerAccountStatistics  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:GetCustomerAccountStatistics](#list_partner-central-action-GetCustomerAccountStatistics) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetEngagement  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:GetEngagement](#list_partner-central-action-GetEngagement) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetEngagementInvitation  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:GetEngagementInvitation](#list_partner-central-action-GetEngagementInvitation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetOpportunity  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:GetOpportunity](#list_partner-central-action-GetOpportunity) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetOpportunityBulkJobReportUrl  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:GetOpportunityBulkJobReportUrl](#list_partner-central-action-GetOpportunityBulkJobReportUrl) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetProspectingFromEngagementTask  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:GetProspectingFromEngagementTask](#list_partner-central-action-GetProspectingFromEngagementTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetResourceSnapshot  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:GetResourceSnapshot](#list_partner-central-action-GetResourceSnapshot) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetResourceSnapshotJob  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:GetResourceSnapshotJob](#list_partner-central-action-GetResourceSnapshotJob) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetSellingSystemSettings  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:GetSellingSystemSettings](#list_partner-central-action-GetSellingSystemSettings) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListCustomerAccountBulkJobResults  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListCustomerAccountBulkJobResults](#list_partner-central-action-ListCustomerAccountBulkJobResults) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListCustomerAccountBulkJobs  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListCustomerAccountBulkJobs](#list_partner-central-action-ListCustomerAccountBulkJobs) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListEngagementByAcceptingInvitationTasks  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListEngagementByAcceptingInvitationTasks](#list_partner-central-action-ListEngagementByAcceptingInvitationTasks) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListEngagementFromOpportunityTasks  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListEngagementFromOpportunityTasks](#list_partner-central-action-ListEngagementFromOpportunityTasks) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListEngagementGroups  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListEngagementGroups](#list_partner-central-action-ListEngagementGroups) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListEngagementInvitations  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListEngagementInvitations](#list_partner-central-action-ListEngagementInvitations) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListEngagementMembers  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListEngagementMembers](#list_partner-central-action-ListEngagementMembers) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListEngagementResourceAssociations  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListEngagementResourceAssociations](#list_partner-central-action-ListEngagementResourceAssociations) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListEngagements  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListEngagements](#list_partner-central-action-ListEngagements) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListOpportunities  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListOpportunities](#list_partner-central-action-ListOpportunities) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListOpportunityBulkJobResults  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListOpportunityBulkJobResults](#list_partner-central-action-ListOpportunityBulkJobResults) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListOpportunityBulkJobs  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListOpportunityBulkJobs](#list_partner-central-action-ListOpportunityBulkJobs) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListOpportunityFromEngagementTasks  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListOpportunityFromEngagementTasks](#list_partner-central-action-ListOpportunityFromEngagementTasks) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListProspectingFromEngagementTasks  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListProspectingFromEngagementTasks](#list_partner-central-action-ListProspectingFromEngagementTasks) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListResourceSnapshotJobs  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListResourceSnapshotJobs](#list_partner-central-action-ListResourceSnapshotJobs) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListResourceSnapshots  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListResourceSnapshots](#list_partner-central-action-ListResourceSnapshots) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListSolutions  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListSolutions](#list_partner-central-action-ListSolutions) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListTagsForResource  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:ListTagsForResource](#list_partner-central-action-ListTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   PutSellingSystemSettings  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:PutSellingSystemSettings](#list_partner-central-action-PutSellingSystemSettings)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** resource-snapshot-job.partnercentral-selling.amazonaws.com / **Access level:** Write

- **   RejectEngagementInvitation  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:RejectEngagementInvitation](#list_partner-central-action-RejectEngagementInvitation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   SearchCustomerAccounts  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:SearchCustomerAccounts](#list_partner-central-action-SearchCustomerAccounts) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   SearchEngagements  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:SearchEngagements](#list_partner-central-action-SearchEngagements) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   SearchOpportunities  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:SearchOpportunities](#list_partner-central-action-SearchOpportunities) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   StartCustomerAccountBulkJob  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:StartCustomerAccountBulkJob](#list_partner-central-action-StartCustomerAccountBulkJob) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartEngagementByAcceptingInvitationTask  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:AcceptEngagementInvitation](#list_partner-central-action-AcceptEngagementInvitation)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:CreateOpportunity](#list_partner-central-action-CreateOpportunity)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:CreateResourceSnapshot](#list_partner-central-action-CreateResourceSnapshot)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:CreateResourceSnapshotJob](#list_partner-central-action-CreateResourceSnapshotJob)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:GetEngagementInvitation](#list_partner-central-action-GetEngagementInvitation)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read
  - **IAM action:**  [partnercentral:GetOpportunity](#list_partner-central-action-GetOpportunity)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read
  - **IAM action:**  [partnercentral:StartEngagementByAcceptingInvitationTask](#list_partner-central-action-StartEngagementByAcceptingInvitationTask)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:StartResourceSnapshotJob](#list_partner-central-action-StartResourceSnapshotJob)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:SubmitOpportunity](#list_partner-central-action-SubmitOpportunity)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   StartEngagementFromOpportunityTask  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:CreateEngagement](#list_partner-central-action-CreateEngagement)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:CreateResourceSnapshot](#list_partner-central-action-CreateResourceSnapshot)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:CreateResourceSnapshotJob](#list_partner-central-action-CreateResourceSnapshotJob)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:GetOpportunity](#list_partner-central-action-GetOpportunity)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read
  - **IAM action:**  [partnercentral:StartEngagementFromOpportunityTask](#list_partner-central-action-StartEngagementFromOpportunityTask)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:StartResourceSnapshotJob](#list_partner-central-action-StartResourceSnapshotJob)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:SubmitOpportunity](#list_partner-central-action-SubmitOpportunity)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   StartOpportunityBulkJob  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:StartOpportunityBulkJob](#list_partner-central-action-StartOpportunityBulkJob) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartOpportunityFromEngagementTask  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:CreateEngagementContext](#list_partner-central-action-CreateEngagementContext)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:CreateOpportunity](#list_partner-central-action-CreateOpportunity)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:CreateResourceSnapshot](#list_partner-central-action-CreateResourceSnapshot)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:CreateResourceSnapshotJob](#list_partner-central-action-CreateResourceSnapshotJob)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:GetEngagement](#list_partner-central-action-GetEngagement)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read
  - **IAM action:**  [partnercentral:GetOpportunity](#list_partner-central-action-GetOpportunity)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read
  - **IAM action:**  [partnercentral:StartOpportunityFromEngagementTask](#list_partner-central-action-StartOpportunityFromEngagementTask)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:StartResourceSnapshotJob](#list_partner-central-action-StartResourceSnapshotJob)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   StartProspectingFromEngagementTask  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:StartProspectingFromEngagementTask](#list_partner-central-action-StartProspectingFromEngagementTask) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartResourceSnapshotJob  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:StartResourceSnapshotJob](#list_partner-central-action-StartResourceSnapshotJob) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StopResourceSnapshotJob  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:StopResourceSnapshotJob](#list_partner-central-action-StopResourceSnapshotJob) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   SubmitOpportunity  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:SubmitOpportunity](#list_partner-central-action-SubmitOpportunity) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   TagResource  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:TagResource](#list_partner-central-action-TagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UntagResource  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:UntagResource](#list_partner-central-action-UntagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UpdateCustomerAccount  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:UpdateCustomerAccount](#list_partner-central-action-UpdateCustomerAccount) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateEngagementContext  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:GetEngagement](#list_partner-central-action-GetEngagement)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read
  - **IAM action:**  [partnercentral:UpdateEngagementContext](#list_partner-central-action-UpdateEngagementContext)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write

- **   UpdateOpportunity  **
  - **SDK client:** partnercentral-selling
  - **IAM action:**  [partnercentral:UpdateOpportunity](#list_partner-central-action-UpdateOpportunity) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write



## Actions defined by AWS Partner Central
<a name="list_partner-central-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.




- **   [AcceptChannelHandshake](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_AcceptChannelHandshake.html)  **
  - **Description:** Grants permission to accept channel handshakes in AWS Partner Central
  - **Resource types (\*required):** [ChannelHandshake\*](#list_partner-central-resource-ChannelHandshake)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:ChannelHandshakeType](#list_partner-central-partnercentral_ChannelHandshakeType)
  - **Access level:** Write

- **   [AcceptConnectionInvitation](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_AcceptConnectionInvitation.html)  **
  - **Description:** Grants permission to accept connection invitations in AWS Partner Central
  - **Resource types (\*required):** [ConnectionInvitation\*](#list_partner-central-resource-ConnectionInvitation)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [AcceptEngagementInvitation](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_AcceptEngagementInvitation.html)  **
  - **Description:** Grants permission to accept Engagement Invitations on AWS Partner Central
  - **Resource types (\*required):** [engagement-invitation\*](#list_partner-central-resource-engagement-invitation)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [AmendBenefitApplication](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_benefits_AmendBenefitApplication.html)  **
  - **Description:** Grants permission to amend benefit applications in AWS Partner Central
  - **Resource types (\*required):** [BenefitApplication\*](#list_partner-central-resource-BenefitApplication)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Access level:** Write

- **   [AssignOpportunity](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_AssignOpportunity.html)  **
  - **Description:** Grants permission to assign Opportunities on AWS Partner Central
  - **Resource types (\*required):** [Opportunity\*](#list_partner-central-resource-Opportunity)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [AssociateAwsTrainingCertificationEmailDomain](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_AssociateAwsTrainingCertificationEmailDomain.html)  **
  - **Description:** Grants permission to associate AWS Training and Certification email domains in AWS Partner Central
  - **Resource types (\*required):** [Partner\*](#list_partner-central-resource-Partner)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [AssociateBenefitApplicationResource](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_benefits_AssociateBenefitApplicationResource.html)  **
  - **Description:** Grants permission to associate benefit application resources in AWS Partner Central
  - **Resource types (\*required):** [BenefitAllocation\*](#list_partner-central-resource-BenefitAllocation) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [BenefitApplication\*](#list_partner-central-resource-BenefitApplication) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [Opportunity\*](#list_partner-central-resource-Opportunity) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Access level:** Write

- **   [AssociateBusinessPlan](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_AssociateBusinessPlan.html)  **
  - **Description:** Grants permission to associate business plan items with opportunities or campaigns in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [AssociateOpportunity](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_AssociateOpportunity.html)  **
  - **Description:** Grants permission to associate Opportunities on AWS Partner Central with other entities
  - **Resource types (\*required):** [Opportunity\*](#list_partner-central-resource-Opportunity)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:RelatedEntityType](#list_partner-central-partnercentral_RelatedEntityType)
  - **Access level:** Write

- **   [BatchCreateCampaignAsset](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_BatchCreateCampaignAsset.html)  **
  - **Description:** Grants permission to create assets in a marketing campaign in AWS Partner Central
  - **Resource types (\*required):** [Campaign\*](#list_partner-central-resource-Campaign)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CancelBenefitApplication](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_benefits_CancelBenefitApplication.html)  **
  - **Description:** Grants permission to cancel benefit applications in AWS Partner Central
  - **Resource types (\*required):** [BenefitApplication\*](#list_partner-central-resource-BenefitApplication)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Access level:** Write

- **   [CancelBusinessPlan](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_CancelBusinessPlan.html)  **
  - **Description:** Grants permission to cancel business plans in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:AllowAwsEngagement](#list_partner-central-partnercentral_AllowAwsEngagement)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CancelBusinessPlanSubmissionTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_CancelBusinessPlanSubmissionTask.html)  **
  - **Description:** Grants permission to cancel business plan submission tasks in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:AllowAwsEngagement](#list_partner-central-partnercentral_AllowAwsEngagement)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CancelChannelContract](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_CancelChannelContract.html)  **
  - **Description:** Grants permission to cancel channel contracts in AWS Partner Central
  - **Resource types (\*required):** [ChannelContract\*](#list_partner-central-resource-ChannelContract)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:ChannelContractType](#list_partner-central-partnercentral_ChannelContractType)
  - **Access level:** Write

- **   [CancelChannelHandshake](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_CancelChannelHandshake.html)  **
  - **Description:** Grants permission to cancel channel handshakes in AWS Partner Central
  - **Resource types (\*required):** [ChannelHandshake\*](#list_partner-central-resource-ChannelHandshake)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:ChannelHandshakeType](#list_partner-central-partnercentral_ChannelHandshakeType)
  - **Access level:** Write

- **   [CancelConnection](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_CancelConnection.html)  **
  - **Description:** Grants permission to cancel connections in AWS Partner Central
  - **Resource types (\*required):** [Connection\*](#list_partner-central-resource-Connection)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CancelConnectionInvitation](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_CancelConnectionInvitation.html)  **
  - **Description:** Grants permission to cancel connection invitations in AWS Partner Central
  - **Resource types (\*required):** [ConnectionInvitation\*](#list_partner-central-resource-ConnectionInvitation)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CancelProfileUpdateTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_CancelProfileUpdateTask.html)  **
  - **Description:** Grants permission to cancel profile update tasks in AWS Partner Central
  - **Resource types (\*required):** [Partner\*](#list_partner-central-resource-Partner)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateBenefitApplication](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_benefits_CreateBenefitApplication.html)  **
  - **Description:** Grants permission to create benefit applications in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Access level:** Write

- **   [CreateBusinessPlan](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  **
  - **Description:** Grants permission to create business plans in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:AllowAwsEngagement](#list_partner-central-partnercentral_AllowAwsEngagement)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateBusinessPlanItem](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_CreateBusinessPlanItem.html)  **
  - **Description:** Grants permission to create business plan items in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:AllowAwsEngagement](#list_partner-central-partnercentral_AllowAwsEngagement)<br />[partnercentral:BusinessPlanItemStage](#list_partner-central-partnercentral_BusinessPlanItemStage)<br />[partnercentral:BusinessPlanItemType](#list_partner-central-partnercentral_BusinessPlanItemType)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateCampaign](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_CreateCampaign.html)  **
  - **Description:** Grants permission to create a marketing campaign in AWS Partner Central
  - **Resource types (\*required):** [Campaign\*](#list_partner-central-resource-Campaign)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateChannelContract](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_CreateChannelContract.html)  **
  - **Description:** Grants permission to create channel contracts in AWS Partner Central
  - **Resource types (\*required):** [ChannelContract\*](#list_partner-central-resource-ChannelContract)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:ChannelContractType](#list_partner-central-partnercentral_ChannelContractType)
  - **Access level:** Write

- **   [CreateChannelHandshake](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_CreateChannelHandshake.html)  **
  - **Description:** Grants permission to create channel handshakes in AWS Partner Central
  - **Resource types (\*required):** [ProgramManagementAccount](#list_partner-central-resource-ProgramManagementAccount) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:ChannelHandshakeType](#list_partner-central-partnercentral_ChannelHandshakeType)
  - **Resource types (\*required):** [Relationship](#list_partner-central-resource-Relationship) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:ChannelHandshakeType](#list_partner-central-partnercentral_ChannelHandshakeType)
  - **Access level:** Write

- **   [CreateConnectionInvitation](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_CreateConnectionInvitation.html)  **
  - **Description:** Grants permission to create connection invitations in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateCustomerAccount](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_CreateCustomerAccount.html)  **
  - **Description:** Grants permission to create customer account mappings on AWS Partner Central
  - **Resource types (\*required):** [CustomerAccount\*](#list_partner-central-resource-CustomerAccount)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateDataSubscription](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  **
  - **Description:** Grants permission to create a data subscription that delivers a partner analytics dataset to the caller's own AWS account in AWS Partner Central
  - **Resource types (\*required):** [DataSubscription\*](#list_partner-central-resource-DataSubscription)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateEngagement](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_CreateEngagement.html)  **
  - **Description:** Grants permission to creating engagements in AWS Partner Central
  - **Resource types (\*required):** [Engagement\*](#list_partner-central-resource-Engagement)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateEngagementContext](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_CreateEngagementContext.html)  **
  - **Description:** Grants permission to create engagement contexts in AWS Partner Central
  - **Resource types (\*required):** [Engagement\*](#list_partner-central-resource-Engagement)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateEngagementInvitation](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_CreateEngagementInvitation.html)  **
  - **Description:** Grants permission to creating engagement invitations in AWS Partner Central
  - **Resource types (\*required):** [engagement-invitation\*](#list_partner-central-resource-engagement-invitation)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateMarketplaceRevenueShare](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_prm_CreateMarketplaceRevenueShare.html)  **
  - **Description:** Grants permission to create marketplace revenue shares in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateMarketplaceRevenueShareAllocation](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_prm_CreateMarketplaceRevenueShareAllocation.html)  **
  - **Description:** Grants permission to create marketplace revenue share allocations in AWS Partner Central
  - **Resource types (\*required):** [MarketplaceRevenueShare\*](#list_partner-central-resource-MarketplaceRevenueShare)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateOpportunity](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_CreateOpportunity.html)  **
  - **Description:** Grants permission to create new Opportunities on AWS Partner Central
  - **Resource types (\*required):** [Opportunity\*](#list_partner-central-resource-Opportunity)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreatePartner](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_CreatePartner.html)  **
  - **Description:** Grants permission to create partners in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateProgramManagementAccount](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_CreateProgramManagementAccount.html)  **
  - **Description:** Grants permission to create program management accounts in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateRelationship](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_CreateRelationship.html)  **
  - **Description:** Grants permission to create relationships in AWS Partner Central
  - **Resource types (\*required):** [ProgramManagementAccount\*](#list_partner-central-resource-ProgramManagementAccount)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateResourceSnapshot](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_CreateResourceSnapshot.html)  **
  - **Description:** Grants permission to creating resource snapshots in AWS Partner Central
  - **Resource types (\*required):** [ResourceSnapshot\*](#list_partner-central-resource-ResourceSnapshot)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateResourceSnapshotJob](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_CreateResourceSnapshotJob.html)  **
  - **Description:** Grants permission to creating resource snapshot jobs in AWS Partner Central
  - **Resource types (\*required):** [resource-snapshot-job\*](#list_partner-central-resource-resource-snapshot-job)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateRevenueAttribution](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_prm_CreateRevenueAttribution.html)  **
  - **Description:** Grants permission to create revenue attributions in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [CreateSocialConnectionAuthorizationUrl](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_CreateSocialConnectionAuthorizationUrl.html)  **
  - **Description:** Grants permission to create an authorization URL for connecting a social media account in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [DeactivateCampaignAsset](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_DeactivateCampaignAsset.html)  **
  - **Description:** Grants permission to deactivate an asset of a marketing campaign in AWS Partner Central
  - **Resource types (\*required):** [Campaign\*](#list_partner-central-resource-Campaign)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [DeleteBusinessPlanAttachment](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_DeleteBusinessPlanAttachment.html)  **
  - **Description:** Grants permission to delete business plan attachments in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:AllowAwsEngagement](#list_partner-central-partnercentral_AllowAwsEngagement)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [DeleteBusinessPlanItem](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_DeleteBusinessPlanItem.html)  **
  - **Description:** Grants permission to delete business plan items in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:AllowAwsEngagement](#list_partner-central-partnercentral_AllowAwsEngagement)<br />[partnercentral:BusinessPlanItemStage](#list_partner-central-partnercentral_BusinessPlanItemStage)<br />[partnercentral:BusinessPlanItemType](#list_partner-central-partnercentral_BusinessPlanItemType)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [DeleteCampaign](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_DeleteCampaign.html)  **
  - **Description:** Grants permission to delete a marketing campaign in AWS Partner Central
  - **Resource types (\*required):** [Campaign\*](#list_partner-central-resource-Campaign)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [DeleteCampaignAsset](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_DeleteCampaignAsset.html)  **
  - **Description:** Grants permission to delete an asset of a marketing campaign in AWS Partner Central
  - **Resource types (\*required):** [Campaign\*](#list_partner-central-resource-Campaign)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [DeleteCustomerAccount](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_DeleteCustomerAccount.html)  **
  - **Description:** Grants permission to delete customer account mappings on AWS Partner Central
  - **Resource types (\*required):** [CustomerAccount\*](#list_partner-central-resource-CustomerAccount)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [DeleteDataSubscription](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  **
  - **Description:** Grants permission to delete a data subscription in AWS Partner Central
  - **Resource types (\*required):** [DataSubscription\*](#list_partner-central-resource-DataSubscription)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [DeleteProgramManagementAccount](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_DeleteProgramManagementAccount.html)  **
  - **Description:** Grants permission to delete program management accounts in AWS Partner Central
  - **Resource types (\*required):** [ProgramManagementAccount\*](#list_partner-central-resource-ProgramManagementAccount)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [DeleteRelationship](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_DeleteRelationship.html)  **
  - **Description:** Grants permission to delete relationships in AWS Partner Central
  - **Resource types (\*required):** [Relationship\*](#list_partner-central-resource-Relationship)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [DeleteResourceSnapshotJob](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_DeleteResourceSnapshotJob.html)  **
  - **Description:** Grants permission to deleting resource snapshot jobs on AWS Partner Central
  - **Resource types (\*required):** [resource-snapshot-job\*](#list_partner-central-resource-resource-snapshot-job)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [DeleteSocialConnection](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_DeleteSocialConnection.html)  **
  - **Description:** Grants permission to delete a connected social media account in AWS Partner Central
  - **Resource types (\*required):** [SocialConnection\*](#list_partner-central-resource-SocialConnection)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [DisassociateAwsTrainingCertificationEmailDomain](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_DisassociateAwsTrainingCertificationEmailDomain.html)  **
  - **Description:** Grants permission to disassociate AWS Training and Certification email domains in AWS Partner Central
  - **Resource types (\*required):** [Partner\*](#list_partner-central-resource-Partner)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [DisassociateBenefitApplicationResource](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_benefits_DisassociateBenefitApplicationResource.html)  **
  - **Description:** Grants permission to disassociate benefit application resources in AWS Partner Central
  - **Resource types (\*required):** [BenefitAllocation\*](#list_partner-central-resource-BenefitAllocation) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [BenefitApplication\*](#list_partner-central-resource-BenefitApplication) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [Opportunity\*](#list_partner-central-resource-Opportunity) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Access level:** Write

- **   [DisassociateBusinessPlan](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_DisassociateBusinessPlan.html)  **
  - **Description:** Grants permission to disassociate business plan items from opportunities or campaigns in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [DisassociateOpportunity](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_DisassociateOpportunity.html)  **
  - **Description:** Grants permission to disassociate Opportunities on AWS Partner Central from other entities
  - **Resource types (\*required):** [Opportunity\*](#list_partner-central-resource-Opportunity)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:RelatedEntityType](#list_partner-central-partnercentral_RelatedEntityType)
  - **Access level:** Write

- **   [GetAllianceLeadContact](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_GetAllianceLeadContact.html)  **
  - **Description:** Grants permission to retrieve alliance lead contact information in AWS Partner Central
  - **Resource types (\*required):** [Partner\*](#list_partner-central-resource-Partner)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetAwsOpportunitySummary](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetAwsOpportunitySummary.html)  **
  - **Description:** Grants permission to retrieve AWS Opportunity Summaries for Opportunities on AWS Partner Central
  - **Resource types (\*required):** [Opportunity\*](#list_partner-central-resource-Opportunity)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetBenefit](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_benefits_GetBenefit.html)  **
  - **Description:** Grants permission to retrieve benefit details in AWS Partner Central
  - **Resource types (\*required):** [Benefit\*](#list_partner-central-resource-Benefit)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Access level:** Read

- **   [GetBenefitAllocation](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_benefits_GetBenefitAllocation.html)  **
  - **Description:** Grants permission to retrieve benefit allocation details in AWS Partner Central
  - **Resource types (\*required):** [BenefitAllocation\*](#list_partner-central-resource-BenefitAllocation)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)
  - **Access level:** Read

- **   [GetBenefitApplication](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_benefits_GetBenefitApplication.html)  **
  - **Description:** Grants permission to retrieve benefit application details in AWS Partner Central
  - **Resource types (\*required):** [BenefitApplication\*](#list_partner-central-resource-BenefitApplication)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Access level:** Read

- **   [GetBenefitQualification](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_benefits_GetBenefitQualification.html)  **
  - **Description:** Grants permission to get the qualification status of a benefit in AWS Partner Central
  - **Resource types (\*required):** [Benefit\*](#list_partner-central-resource-Benefit)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Access level:** Read

- **   [GetBusinessPlan](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  **
  - **Description:** Grants permission to retrieve business plan details in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetBusinessPlanAttachment](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_GetBusinessPlanAttachment.html)  **
  - **Description:** Grants permission to retrieve business plan attachment details in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetBusinessPlanAttachmentImportTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_GetBusinessPlanAttachmentImportTask.html)  **
  - **Description:** Grants permission to retrieve business plan attachment import task details in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetBusinessPlanItem](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_GetBusinessPlanItem.html)  **
  - **Description:** Grants permission to retrieve business plan item details in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:BusinessPlanItemStage](#list_partner-central-partnercentral_BusinessPlanItemStage)<br />[partnercentral:BusinessPlanItemType](#list_partner-central-partnercentral_BusinessPlanItemType)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetBusinessPlanItemSchema](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_GetBusinessPlanItemSchema.html)  **
  - **Description:** Grants permission to retrieve the item schema of business plans in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetBusinessPlanSettings](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_GetBusinessPlanSettings.html)  **
  - **Description:** Grants permission to retrieve business plan settings in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetBusinessPlanSubmissionTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_GetBusinessPlanSubmissionTask.html)  **
  - **Description:** Grants permission to retrieve business plan submission task details in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetCampaign](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetCampaign.html)  **
  - **Description:** Grants permission to retrieve a marketing campaign in AWS Partner Central
  - **Resource types (\*required):** [Campaign\*](#list_partner-central-resource-Campaign)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetCampaignAsset](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetCampaignAsset.html)  **
  - **Description:** Grants permission to retrieve an asset of a marketing campaign in AWS Partner Central
  - **Resource types (\*required):** [Campaign\*](#list_partner-central-resource-Campaign)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetCampaignAssetActivationTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetCampaignAssetActivationTask.html)  **
  - **Description:** Grants permission to retrieve the asset activation task of a marketing campaign in AWS Partner Central
  - **Resource types (\*required):** [Campaign\*](#list_partner-central-resource-Campaign)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetCampaignAssetExportTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetCampaignAssetExportTask.html)  **
  - **Description:** Grants permission to retrieve an asset export task of a marketing campaign in AWS Partner Central
  - **Resource types (\*required):** [Campaign\*](#list_partner-central-resource-Campaign)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetCampaignTemplate](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetCampaignTemplate.html)  **
  - **Description:** Grants permission to retrieve a marketing campaign template in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetChannelContract](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_GetChannelContract.html)  **
  - **Description:** Grants permission to retrieve channel contracts in AWS Partner Central
  - **Resource types (\*required):** [ChannelContract\*](#list_partner-central-resource-ChannelContract)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:ChannelContractType](#list_partner-central-partnercentral_ChannelContractType)
  - **Access level:** Read

- **   [GetConnection](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_GetConnection.html)  **
  - **Description:** Grants permission to retrieve connection details in AWS Partner Central
  - **Resource types (\*required):** [Connection\*](#list_partner-central-resource-Connection)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetConnectionInvitation](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_GetConnectionInvitation.html)  **
  - **Description:** Grants permission to retrieve connection invitation details in AWS Partner Central
  - **Resource types (\*required):** [ConnectionInvitation\*](#list_partner-central-resource-ConnectionInvitation)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetConnectionPreferences](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_GetConnectionPreferences.html)  **
  - **Description:** Grants permission to retrieve connection preferences in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetCustomerAccount](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetCustomerAccount.html)  **
  - **Description:** Grants permission to retrieve details of customer account mappings on AWS Partner Central
  - **Resource types (\*required):** [CustomerAccount\*](#list_partner-central-resource-CustomerAccount)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetCustomerAccountBulkJob](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetCustomerAccountBulkJob.html)  **
  - **Description:** Grants permission to retrieve details of customer account bulk jobs on AWS Partner Central
  - **Resource types (\*required):** [CustomerAccountBulkJob\*](#list_partner-central-resource-CustomerAccountBulkJob)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetCustomerAccountBulkJobReportUrl](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetCustomerAccountBulkJobReportUrl.html)  **
  - **Description:** Grants permission to retrieve the report download URL of customer account bulk jobs on AWS Partner Central
  - **Resource types (\*required):** [CustomerAccountBulkJob\*](#list_partner-central-resource-CustomerAccountBulkJob)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetCustomerAccountStatistics](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetCustomerAccountStatistics.html)  **
  - **Description:** Grants permission to retrieve aggregate statistics for customer account mappings on AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetDataSubscription](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  **
  - **Description:** Grants permission to retrieve details of a data subscription in AWS Partner Central
  - **Resource types (\*required):** [DataSubscription\*](#list_partner-central-resource-DataSubscription)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetEngagement](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetEngagement.html)  **
  - **Description:** Grants permission to retrieval of engagement details in AWS Partner Central
  - **Resource types (\*required):** [Engagement\*](#list_partner-central-resource-Engagement)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetEngagementInvitation](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetEngagementInvitation.html)  **
  - **Description:** Grants permission to retrieve details of Engagement Invitations on AWS Partner Central
  - **Resource types (\*required):** [engagement-invitation\*](#list_partner-central-resource-engagement-invitation)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetMarketplaceRevenueShare](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_prm_GetMarketplaceRevenueShare.html)  **
  - **Description:** Grants permission to retrieve marketplace revenue share details in AWS Partner Central
  - **Resource types (\*required):** [MarketplaceRevenueShare\*](#list_partner-central-resource-MarketplaceRevenueShare)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetMarketplaceRevenueShareAllocation](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_prm_GetMarketplaceRevenueShareAllocation.html)  **
  - **Description:** Grants permission to retrieve marketplace revenue share allocation details in AWS Partner Central
  - **Resource types (\*required):** [MarketplaceRevenueShare\*](#list_partner-central-resource-MarketplaceRevenueShare)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetOpportunity](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetOpportunity.html)  **
  - **Description:** Grants permission to retrieve details of Opportunities on AWS Partner Central
  - **Resource types (\*required):** [Opportunity\*](#list_partner-central-resource-Opportunity)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetOpportunityBulkJobReportUrl](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetOpportunityBulkJobReportUrl.html)  **
  - **Description:** Grants permission to retrieve the report download URL of opportunity bulk jobs on AWS Partner Central
  - **Resource types (\*required):** [OpportunityBulkJob\*](#list_partner-central-resource-OpportunityBulkJob)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetPartner](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_GetPartner.html)  **
  - **Description:** Grants permission to retrieve partner details in AWS Partner Central
  - **Resource types (\*required):** [Partner\*](#list_partner-central-resource-Partner)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetPartnerCentralContentDocument](API_content_GetPartnerCentralContentDocument.html)  **
  - **Description:** Grants permission to retrieve a content document in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetPartnerCentralContentMetadata](API_content_GetPartnerCentralContentMetadata.html)  **
  - **Description:** Grants permission to retrieve content metadata in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetPartnerDashboard](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  **
  - **Description:** Grants permission to retrieve partner dashboard information in AWS Partner Central
  - **Resource types (\*required):** [Dashboard\*](#list_partner-central-resource-Dashboard)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetPartnerReportingData](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  **
  - **Description:** Grants permission to execute a structured query against a partner analytics dataset in AWS Partner Central
  - **Resource types (\*required):** [Dataset\*](#list_partner-central-resource-Dataset)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetProfileUpdateTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_GetProfileUpdateTask.html)  **
  - **Description:** Grants permission to retrieve profile update task details in AWS Partner Central
  - **Resource types (\*required):** [Partner\*](#list_partner-central-resource-Partner)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetProfileVisibility](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_GetProfileVisibility.html)  **
  - **Description:** Grants permission to retrieve profile visibility settings in AWS Partner Central
  - **Resource types (\*required):** [Partner\*](#list_partner-central-resource-Partner)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetProspectingFromEngagementTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetProspectingFromEngagementTask.html)  **
  - **Description:** Grants permission to retrieve prospecting from engagement task details in AWS Partner Central
  - **Resource types (\*required):** [ProspectingFromEngagementTask\*](#list_partner-central-resource-ProspectingFromEngagementTask)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetQualificationsAssociationDetails](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_GetQualificationsAssociationDetails.html)  **
  - **Description:** Grants permission to retrieve qualifications association details in AWS Partner Central
  - **Resource types (\*required):** [Partner\*](#list_partner-central-resource-Partner)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetQualificationsAssociationTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_GetQualificationsAssociationTask.html)  **
  - **Description:** Grants permission to retrieve qualifications association task details in AWS Partner Central
  - **Resource types (\*required):** [Partner\*](#list_partner-central-resource-Partner)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetQualificationsDisassociationTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_GetQualificationsDisassociationTask.html)  **
  - **Description:** Grants permission to retrieve qualifications disassociation task details in AWS Partner Central
  - **Resource types (\*required):** [Partner\*](#list_partner-central-resource-Partner)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetRelationship](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_GetRelationship.html)  **
  - **Description:** Grants permission to retrieve relationship details in AWS Partner Central
  - **Resource types (\*required):** [Relationship\*](#list_partner-central-resource-Relationship)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetResourceSnapshot](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetResourceSnapshot.html)  **
  - **Description:** Grants permission to retrieving resource snapshot details in AWS Partner Central
  - **Resource types (\*required):** [ResourceSnapshot\*](#list_partner-central-resource-ResourceSnapshot)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetResourceSnapshotJob](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetResourceSnapshotJob.html)  **
  - **Description:** Grants permission to retrieving resource snapshot job details in AWS Partner Central
  - **Resource types (\*required):** [resource-snapshot-job\*](#list_partner-central-resource-resource-snapshot-job)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetRevenueAttribution](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_prm_GetRevenueAttribution.html)  **
  - **Description:** Grants permission to retrieve revenue attribution details in AWS Partner Central
  - **Resource types (\*required):** [RevenueAttribution\*](#list_partner-central-resource-RevenueAttribution)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetRevenueAttributionAllocation](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_prm_GetRevenueAttributionAllocation.html)  **
  - **Description:** Grants permission to retrieve revenue attribution allocation details in AWS Partner Central
  - **Resource types (\*required):** [RevenueAttribution\*](#list_partner-central-resource-RevenueAttribution)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetRevenueAttributionAllocationsTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_prm_GetRevenueAttributionAllocationsTask.html)  **
  - **Description:** Grants permission to retrieve revenue attribution allocations task details in AWS Partner Central
  - **Resource types (\*required):** [RevenueAttribution\*](#list_partner-central-resource-RevenueAttribution)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetSellingSystemSettings](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetSellingSystemSettings.html)  **
  - **Description:** Grants permission to retrieving selling system settings in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [GetVerification](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_GetVerification.html)  **
  - **Description:** Grants permission to retrieve verification details in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:VerificationType](#list_partner-central-partnercentral_VerificationType)
  - **Access level:** Read

- **   [ListBenefitAllocations](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_benefits_ListBenefitAllocations.html)  **
  - **Description:** Grants permission to list benefit allocations in AWS Partner Central
  - **Resource types (\*required):** [BenefitAllocation\*](#list_partner-central-resource-BenefitAllocation)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)
  - **Access level:** List

- **   [ListBenefitApplications](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_benefits_ListBenefitApplications.html)  **
  - **Description:** Grants permission to list benefit applications in AWS Partner Central
  - **Resource types (\*required):** [BenefitApplication\*](#list_partner-central-resource-BenefitApplication)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Access level:** List

- **   [ListBenefits](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_benefits_ListBenefits.html)  **
  - **Description:** Grants permission to list benefits in AWS Partner Central
  - **Resource types (\*required):** [Benefit\*](#list_partner-central-resource-Benefit)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Access level:** List

- **   [ListBusinessPlanAssociations](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_ListBusinessPlanAssociations.html)  **
  - **Description:** Grants permission to list business plan associations in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListBusinessPlanAttachmentImportTasks](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_ListBusinessPlanAttachmentImportTasks.html)  **
  - **Description:** Grants permission to list business plan attachment import tasks in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListBusinessPlanAttachments](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_ListBusinessPlanAttachments.html)  **
  - **Description:** Grants permission to list business plan attachments in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListBusinessPlanHistory](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_ListBusinessPlanHistory.html)  **
  - **Description:** Grants permission to list the change history of business plans in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListBusinessPlanItems](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_ListBusinessPlanItems.html)  **
  - **Description:** Grants permission to list business plan items in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListBusinessPlanSubmissionTasks](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_ListBusinessPlanSubmissionTasks.html)  **
  - **Description:** Grants permission to list business plan submission tasks in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListBusinessPlans](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  **
  - **Description:** Grants permission to list business plans in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListCampaignAssets](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListCampaignAssets.html)  **
  - **Description:** Grants permission to list the assets of a marketing campaign in AWS Partner Central
  - **Resource types (\*required):** [Campaign\*](#list_partner-central-resource-Campaign)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListCampaigns](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListCampaigns.html)  **
  - **Description:** Grants permission to list marketing campaigns in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListChannelContracts](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_ListChannelContracts.html)  **
  - **Description:** Grants permission to list channel contracts in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:ChannelContractType](#list_partner-central-partnercentral_ChannelContractType)
  - **Access level:** List

- **   [ListChannelHandshakes](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_ListChannelHandshakes.html)  **
  - **Description:** Grants permission to list channel handshakes in AWS Partner Central
  - **Resource types (\*required):** [ChannelHandshake\*](#list_partner-central-resource-ChannelHandshake)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:ChannelHandshakeType](#list_partner-central-partnercentral_ChannelHandshakeType)
  - **Access level:** List

- **   [ListConnectionInvitations](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_ListConnectionInvitations.html)  **
  - **Description:** Grants permission to list connection invitations in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListConnections](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_ListConnections.html)  **
  - **Description:** Grants permission to list connections in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListCustomerAccountBulkJobResults](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListCustomerAccountBulkJobResults.html)  **
  - **Description:** Grants permission to list the per-row results of customer account bulk jobs on AWS Partner Central
  - **Resource types (\*required):** [CustomerAccountBulkJob\*](#list_partner-central-resource-CustomerAccountBulkJob)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListCustomerAccountBulkJobs](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListCustomerAccountBulkJobs.html)  **
  - **Description:** Grants permission to list customer account bulk jobs on AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListDataSubscriptions](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  **
  - **Description:** Grants permission to list data subscriptions in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListEngagementByAcceptingInvitationTasks](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListEngagementByAcceptingInvitationTasks.html)  **
  - **Description:** Grants permission to listing engagements by accepting invitation tasks in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListEngagementFromOpportunityTasks](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListEngagementFromOpportunityTasks.html)  **
  - **Description:** Grants permission to listing engagements from opportunity tasks in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListEngagementGroups](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListEngagementGroups.html)  **
  - **Description:** Grants permission to list engagement groups on AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListEngagementInvitations](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListEngagementInvitations.html)  **
  - **Description:** Grants permission to list Engagement Invitations on AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListEngagementMembers](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListEngagementMembers.html)  **
  - **Description:** Grants permission to listing engagement members in AWS Partner Central
  - **Resource types (\*required):** [Engagement\*](#list_partner-central-resource-Engagement)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [ListEngagementResourceAssociations](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListEngagementResourceAssociations.html)  **
  - **Description:** Grants permission to listing engagement resource associations in AWS Partner Central
  - **Resource types (\*required):** [ResourceSnapshot\*](#list_partner-central-resource-ResourceSnapshot)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Read

- **   [ListEngagements](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListEngagements.html)  **
  - **Description:** Grants permission to listing engagements in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListMarketplaceRevenueShareAllocations](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_prm_ListMarketplaceRevenueShareAllocations.html)  **
  - **Description:** Grants permission to list marketplace revenue share allocations in AWS Partner Central
  - **Resource types (\*required):** [MarketplaceRevenueShare\*](#list_partner-central-resource-MarketplaceRevenueShare)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListMarketplaceRevenueShares](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_prm_ListMarketplaceRevenueShares.html)  **
  - **Description:** Grants permission to list marketplace revenue shares in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListOpportunities](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListOpportunities.html)  **
  - **Description:** Grants permission to list Opportunities on AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListOpportunityBulkJobResults](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListOpportunityBulkJobResults.html)  **
  - **Description:** Grants permission to list the per-row results of opportunity bulk jobs on AWS Partner Central
  - **Resource types (\*required):** [OpportunityBulkJob\*](#list_partner-central-resource-OpportunityBulkJob)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListOpportunityBulkJobs](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListOpportunityBulkJobs.html)  **
  - **Description:** Grants permission to list opportunity bulk jobs on AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListOpportunityFromEngagementTasks](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListOpportunityFromEngagementTasks.html)  **
  - **Description:** Grants permission to list opportunity from engagement tasks in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListPartnerCentralContent](API_content_ListPartnerCentralContent.html)  **
  - **Description:** Grants permission to list content in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListPartners](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_ListPartners.html)  **
  - **Description:** Grants permission to list partners in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListProgramManagementAccounts](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_ListProgramManagementAccounts.html)  **
  - **Description:** Grants permission to list program management accounts in AWS Partner Central
  - **Resource types (\*required):** [ProgramManagementAccount\*](#list_partner-central-resource-ProgramManagementAccount)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListProspectingFromEngagementTasks](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListProspectingFromEngagementTasks.html)  **
  - **Description:** Grants permission to list prospecting from engagement tasks in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListRelationships](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_ListRelationships.html)  **
  - **Description:** Grants permission to list relationships in AWS Partner Central
  - **Resource types (\*required):** [Relationship\*](#list_partner-central-resource-Relationship)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListResourceSnapshotJobs](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListResourceSnapshotJobs.html)  **
  - **Description:** Grants permission to listing resource snapshot jobs in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListResourceSnapshots](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListResourceSnapshots.html)  **
  - **Description:** Grants permission to listing resource snapshots in AWS Partner Central
  - **Resource types (\*required):** [ResourceSnapshot\*](#list_partner-central-resource-ResourceSnapshot)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListRevenueAttributionAllocations](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_prm_ListRevenueAttributionAllocations.html)  **
  - **Description:** Grants permission to list revenue attribution allocations in AWS Partner Central
  - **Resource types (\*required):** [RevenueAttribution\*](#list_partner-central-resource-RevenueAttribution)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListRevenueAttributions](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_prm_ListRevenueAttributions.html)  **
  - **Description:** Grants permission to list revenue attributions in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListSocialConnections](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListSocialConnections.html)  **
  - **Description:** Grants permission to list connected social media accounts in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListSolutions](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListSolutions.html)  **
  - **Description:** Grants permission to list Solutions on AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [ListTagsForResource](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListTagsForResource.html)  **
  - **Description:** Grants permission to list tags for a resource in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Access level:** Read

- **   [PutAllianceLeadContact](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_PutAllianceLeadContact.html)  **
  - **Description:** Grants permission to set alliance lead contact information in AWS Partner Central
  - **Resource types (\*required):** [Partner\*](#list_partner-central-resource-Partner)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [PutBusinessPlanSettings](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_PutBusinessPlanSettings.html)  **
  - **Description:** Grants permission to set business plan settings, including whether AWS can contribute to business plans, in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [PutProfileVisibility](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_PutProfileVisibility.html)  **
  - **Description:** Grants permission to set profile visibility in AWS Partner Central
  - **Resource types (\*required):** [Partner\*](#list_partner-central-resource-Partner)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [PutSellingSystemSettings](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_PutSellingSystemSettings.html)  **
  - **Description:** Grants permission to put selling system settings in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [RecallBenefitApplication](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_benefits_RecallBenefitApplication.html)  **
  - **Description:** Grants permission to recall benefit applications in AWS Partner Central
  - **Resource types (\*required):** [BenefitApplication\*](#list_partner-central-resource-BenefitApplication)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Access level:** Write

- **   [RejectChannelHandshake](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_RejectChannelHandshake.html)  **
  - **Description:** Grants permission to reject channel handshakes in AWS Partner Central
  - **Resource types (\*required):** [ChannelHandshake\*](#list_partner-central-resource-ChannelHandshake)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:ChannelHandshakeType](#list_partner-central-partnercentral_ChannelHandshakeType)
  - **Access level:** Write

- **   [RejectConnectionInvitation](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_RejectConnectionInvitation.html)  **
  - **Description:** Grants permission to reject connection invitations in AWS Partner Central
  - **Resource types (\*required):** [ConnectionInvitation\*](#list_partner-central-resource-ConnectionInvitation)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [RejectEngagementInvitation](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_RejectEngagementInvitation.html)  **
  - **Description:** Grants permission to reject Engagement Invitations on AWS Partner Central
  - **Resource types (\*required):** [engagement-invitation\*](#list_partner-central-resource-engagement-invitation)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [SearchCampaignTemplates](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_SearchCampaignTemplates.html)  **
  - **Description:** Grants permission to search marketing campaign templates in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [SearchCustomerAccounts](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_SearchCustomerAccounts.html)  **
  - **Description:** Grants permission to search customer account mappings on AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [SearchEngagements](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_SearchEngagements.html)  **
  - **Description:** Grants permission to search engagements on AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [SearchOpportunities](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_SearchOpportunities.html)  **
  - **Description:** Grants permission to search Opportunities on AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [SearchPartnerCentralContent](API_content_SearchPartnerCentralContent.html)  **
  - **Description:** Grants permission to search content in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** List

- **   [SendEmailVerificationCode](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_SendEmailVerificationCode.html)  **
  - **Description:** Grants permission to send email verification codes in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [StartBusinessPlanAttachmentImportTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_StartBusinessPlanAttachmentImportTask.html)  **
  - **Description:** Grants permission to initiate tasks that import business plan attachments in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:AllowAwsEngagement](#list_partner-central-partnercentral_AllowAwsEngagement)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [StartBusinessPlanSubmissionTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_StartBusinessPlanSubmissionTask.html)  **
  - **Description:** Grants permission to initiate tasks that submit business plans for review in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:AllowAwsEngagement](#list_partner-central-partnercentral_AllowAwsEngagement)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [StartCampaignAssetActivationTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_StartCampaignAssetActivationTask.html)  **
  - **Description:** Grants permission to activate assets of a marketing campaign in AWS Partner Central
  - **Resource types (\*required):** [Campaign\*](#list_partner-central-resource-Campaign)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [StartCampaignAssetExportTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_StartCampaignAssetExportTask.html)  **
  - **Description:** Grants permission to export the assets of a marketing campaign in AWS Partner Central
  - **Resource types (\*required):** [Campaign\*](#list_partner-central-resource-Campaign)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [StartCustomerAccountBulkJob](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_StartCustomerAccountBulkJob.html)  **
  - **Description:** Grants permission to start bulk jobs that create customer account mappings on AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [StartEngagementByAcceptingInvitationTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_StartEngagementByAcceptingInvitationTask.html)  **
  - **Description:** Grants permission to initiate tasks that start Engagements on AWS Partner Central by accepting an Engagement Invitation
  - **Resource types (\*required):** [engagement-by-accepting-invitation-task\*](#list_partner-central-resource-engagement-by-accepting-invitation-task)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [StartEngagementFromOpportunityTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_StartEngagementFromOpportunityTask.html)  **
  - **Description:** Grants permission to initiate tasks that start Engagements from Opportunities on AWS Partner Central
  - **Resource types (\*required):** [engagement-from-opportunity-task\*](#list_partner-central-resource-engagement-from-opportunity-task)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [StartOpportunityBulkJob](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_StartOpportunityBulkJob.html)  **
  - **Description:** Grants permission to start bulk jobs that create or update Opportunities from a file on AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [StartOpportunityFromEngagementTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_StartOpportunityFromEngagementTask.html)  **
  - **Description:** Grants permission to initiate tasks that start Opportunities from Engagements on AWS Partner Central
  - **Resource types (\*required):** [OpportunityFromEngagementTask\*](#list_partner-central-resource-OpportunityFromEngagementTask)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [StartProfileUpdateTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_StartProfileUpdateTask.html)  **
  - **Description:** Grants permission to start profile update tasks in AWS Partner Central
  - **Resource types (\*required):** [Partner\*](#list_partner-central-resource-Partner)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [StartProspectingFromEngagementTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_StartProspectingFromEngagementTask.html)  **
  - **Description:** Grants permission to initiate tasks that start prospecting from an engagement in AWS Partner Central
  - **Resource types (\*required):** [Engagement\*](#list_partner-central-resource-Engagement)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [StartQualificationsAssociationTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_StartQualificationsAssociationTask.html)  **
  - **Description:** Grants permission to initiate tasks that start qualifications association in AWS Partner Central
  - **Resource types (\*required):** [Partner\*](#list_partner-central-resource-Partner)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [StartQualificationsDisassociationTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_StartQualificationsDisassociationTask.html)  **
  - **Description:** Grants permission to initiate tasks that start qualifications disassociation in AWS Partner Central
  - **Resource types (\*required):** [Partner\*](#list_partner-central-resource-Partner)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [StartResourceSnapshotJob](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_StartResourceSnapshotJob.html)  **
  - **Description:** Grants permission to starting resource snapshot jobs in AWS Partner Central
  - **Resource types (\*required):** [resource-snapshot-job\*](#list_partner-central-resource-resource-snapshot-job)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [StartRevenueAttributionAllocationsTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_prm_StartRevenueAttributionAllocationsTask.html)  **
  - **Description:** Grants permission to initiate tasks that manage revenue attribution allocations in AWS Partner Central
  - **Resource types (\*required):** [RevenueAttribution\*](#list_partner-central-resource-RevenueAttribution)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [StartVerification](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_StartVerification.html)  **
  - **Description:** Grants permission to start verification processes in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:VerificationType](#list_partner-central-partnercentral_VerificationType)
  - **Access level:** Write

- **   [StopResourceSnapshotJob](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_StopResourceSnapshotJob.html)  **
  - **Description:** Grants permission to stopping resource snapshot jobs in AWS Partner Central
  - **Resource types (\*required):** [resource-snapshot-job\*](#list_partner-central-resource-resource-snapshot-job)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [SubmitBenefitApplication](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_benefits_SubmitBenefitApplication.html)  **
  - **Description:** Grants permission to submit benefit applications in AWS Partner Central
  - **Resource types (\*required):** [BenefitApplication\*](#list_partner-central-resource-BenefitApplication)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Access level:** Write

- **   [SubmitOpportunity](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_SubmitOpportunity.html)  **
  - **Description:** Grants permission to submit Opportunities on AWS Partner Central
  - **Resource types (\*required):** [Opportunity\*](#list_partner-central-resource-Opportunity)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [TagResource](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_TagResource.html)  **
  - **Description:** Grants permission to add new tags to a resource. Supported resource: ResourceSnapshotJob
  - **Resource types (\*required):** [BenefitApplication](#list_partner-central-resource-BenefitApplication) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [BusinessPlan](#list_partner-central-resource-BusinessPlan) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [Campaign](#list_partner-central-resource-Campaign) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [ChannelContract](#list_partner-central-resource-ChannelContract) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [ChannelHandshake](#list_partner-central-resource-ChannelHandshake) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [CustomerAccount](#list_partner-central-resource-CustomerAccount) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [DataSubscription](#list_partner-central-resource-DataSubscription) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [MarketplaceRevenueShare](#list_partner-central-resource-MarketplaceRevenueShare) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [Opportunity](#list_partner-central-resource-Opportunity) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [Partner](#list_partner-central-resource-Partner) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [ProgramManagementAccount](#list_partner-central-resource-ProgramManagementAccount) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [Relationship](#list_partner-central-resource-Relationship) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [RevenueAttribution](#list_partner-central-resource-RevenueAttribution) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [resource-snapshot-job](#list_partner-central-resource-resource-snapshot-job) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_partner-central-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Access level:** Tagging, Write

- **   [UntagResource](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_UntagResource.html)  **
  - **Description:** Grants permission to remove tags from a resource. Supported resource: ResourceSnapshotJob
  - **Resource types (\*required):** [BenefitApplication](#list_partner-central-resource-BenefitApplication) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [BusinessPlan](#list_partner-central-resource-BusinessPlan) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [Campaign](#list_partner-central-resource-Campaign) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [ChannelContract](#list_partner-central-resource-ChannelContract) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [ChannelHandshake](#list_partner-central-resource-ChannelHandshake) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [CustomerAccount](#list_partner-central-resource-CustomerAccount) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [DataSubscription](#list_partner-central-resource-DataSubscription) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [MarketplaceRevenueShare](#list_partner-central-resource-MarketplaceRevenueShare) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [Opportunity](#list_partner-central-resource-Opportunity) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [Partner](#list_partner-central-resource-Partner) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [ProgramManagementAccount](#list_partner-central-resource-ProgramManagementAccount) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [Relationship](#list_partner-central-resource-Relationship) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [RevenueAttribution](#list_partner-central-resource-RevenueAttribution) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Resource types (\*required):** [resource-snapshot-job](#list_partner-central-resource-resource-snapshot-job) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_partner-central-aws_TagKeys)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Access level:** Tagging, Write

- **   [UpdateBenefitApplication](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_benefits_UpdateBenefitApplication.html)  **
  - **Description:** Grants permission to update benefit applications in AWS Partner Central
  - **Resource types (\*required):** [BenefitApplication\*](#list_partner-central-resource-BenefitApplication)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)<br />[partnercentral:FulfillmentTypes](#list_partner-central-partnercentral_FulfillmentTypes)<br />[partnercentral:Programs](#list_partner-central-partnercentral_Programs)
  - **Access level:** Write

- **   [UpdateBusinessPlan](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_UpdateBusinessPlan.html)  **
  - **Description:** Grants permission to update business plans in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:AllowAwsEngagement](#list_partner-central-partnercentral_AllowAwsEngagement)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [UpdateBusinessPlanItem](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_UpdateBusinessPlanItem.html)  **
  - **Description:** Grants permission to update business plan items in AWS Partner Central
  - **Resource types (\*required):** [BusinessPlan\*](#list_partner-central-resource-BusinessPlan)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:AllowAwsEngagement](#list_partner-central-partnercentral_AllowAwsEngagement)<br />[partnercentral:BusinessPlanItemStage](#list_partner-central-partnercentral_BusinessPlanItemStage)<br />[partnercentral:BusinessPlanItemType](#list_partner-central-partnercentral_BusinessPlanItemType)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [UpdateCampaign](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_UpdateCampaign.html)  **
  - **Description:** Grants permission to update a marketing campaign in AWS Partner Central
  - **Resource types (\*required):** [Campaign\*](#list_partner-central-resource-Campaign)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [UpdateCampaignAsset](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_UpdateCampaignAsset.html)  **
  - **Description:** Grants permission to update an asset of a marketing campaign in AWS Partner Central
  - **Resource types (\*required):** [Campaign\*](#list_partner-central-resource-Campaign)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [UpdateConnectionPreferences](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_account_UpdateConnectionPreferences.html)  **
  - **Description:** Grants permission to update connection preferences in AWS Partner Central
  - **Resource types (\*required):** 
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [UpdateCustomerAccount](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_UpdateCustomerAccount.html)  **
  - **Description:** Grants permission to update customer account mappings on AWS Partner Central
  - **Resource types (\*required):** [CustomerAccount\*](#list_partner-central-resource-CustomerAccount)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [UpdateEngagementContext](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_UpdateEngagementContext.html)  **
  - **Description:** Grants permission to update engagement contexts in AWS Partner Central
  - **Resource types (\*required):** [Engagement\*](#list_partner-central-resource-Engagement)
  - **Condition keys:** [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [UpdateMarketplaceRevenueShare](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_prm_UpdateMarketplaceRevenueShare.html)  **
  - **Description:** Grants permission to update marketplace revenue shares in AWS Partner Central
  - **Resource types (\*required):** [MarketplaceRevenueShare\*](#list_partner-central-resource-MarketplaceRevenueShare)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [UpdateMarketplaceRevenueShareAllocation](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_prm_UpdateMarketplaceRevenueShareAllocation.html)  **
  - **Description:** Grants permission to update marketplace revenue share allocations in AWS Partner Central
  - **Resource types (\*required):** [MarketplaceRevenueShare\*](#list_partner-central-resource-MarketplaceRevenueShare)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [UpdateOpportunity](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_UpdateOpportunity.html)  **
  - **Description:** Grants permission to update Opportunities on AWS Partner Central
  - **Resource types (\*required):** [Opportunity\*](#list_partner-central-resource-Opportunity)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [UpdateProgramManagementAccount](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_UpdateProgramManagementAccount.html)  **
  - **Description:** Grants permission to update program management accounts in AWS Partner Central
  - **Resource types (\*required):** [ProgramManagementAccount\*](#list_partner-central-resource-ProgramManagementAccount)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [UpdateRelationship](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_UpdateRelationship.html)  **
  - **Description:** Grants permission to update relationships in AWS Partner Central
  - **Resource types (\*required):** [Relationship\*](#list_partner-central-resource-Relationship)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write

- **   [UpdateRevenueAttribution](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_prm_UpdateRevenueAttribution.html)  **
  - **Description:** Grants permission to update revenue attributions in AWS Partner Central
  - **Resource types (\*required):** [RevenueAttribution\*](#list_partner-central-resource-RevenueAttribution)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_)<br />[partnercentral:Catalog](#list_partner-central-partnercentral_Catalog)
  - **Access level:** Write



## Permission-only actions for AWS Partner Central
<a name="list_partner-central-permission-only-actions"></a>

The following actions are defined by AWS Partner Central but are not directly invocable through any API operation. They can only be used in IAM policy statements to grant or deny permissions.



| Actions | Description | Resource types (\*required) | Condition keys | Access level | 
| --- | --- | --- | --- | --- | 
|   [CreateCollaborationChannelMembers](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  | Grants permission to create collaboration channel members in AWS Partner Central |  |   | Write | 
|   [CreateCollaborationChannelRequest](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  | Grants permission to create collaboration channel requests in AWS Partner Central |  |   | Write | 
|   [EnrollInPartnerPath](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  | Grants permission to enroll in partner paths in AWS Partner Central |  |   | Write | 
|   [GetCollaborationChannel](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  | Grants permission to retrieve collaboration channel details in AWS Partner Central |  |   | Read | 
|   [GetPartnerProfile](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  | Grants permission to retrieve public partner profile details in AWS Partner Central |  |   | Read | 
|   [GetProgramManagementAccount](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  | Grants permission to retrieve program management account details in AWS Partner Central |  | [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog) | Read | 
|   [ListCollaborationChannels](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  | Grants permission to list collaboration channels in AWS Partner Central |  |   | List | 
|   [ListPartnerPaths](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  | Grants permission to list partner paths in AWS Partner Central |  |   | List | 
|   [PutBusinessPlan](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  | Grants permission to set business plan in AWS Partner Central. This permission is only for partners using legacy AWS Partner Central |  |   | Write | 
|   [SearchPartnerProfiles](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  | Grants permission to search public partner profiles in AWS Partner Central |  |   | List | 
|   [UseSession](${UserGuideDocPage}controlling-access-in-aws-partner-central.html)  | Grants permission to use Partner Central Agents sessions in AWS Partner Central |  | [partnercentral:Catalog](#list_partner-central-partnercentral_Catalog) | Write | 

## Resource types defined by AWS Partner Central
<a name="list_partner-central-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [Benefit](https://docs.aws.amazon.com/partner-central/latest/APIReference/using-the-benefits-api.html)  | arn:${Partition}:partnercentral:${Region}::catalog/${Catalog}/benefit/${Identifier} |   | 
|  [BenefitAllocation](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-benefit-allocations.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/benefit-allocation/${Identifier} |   | 
|  [BenefitApplication](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-benefit-applications.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/benefit-application/${Identifier} | [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_) | 
|  [BusinessPlan](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-business-plans.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/business-plan/${Identifier} | [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_) | 
|  [Campaign](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_Campaign.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/campaign/${CampaignId} | [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_) | 
|  [ChannelContract](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-channel-management.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/channel-contract/${Identifier} | [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_) | 
|  [ChannelHandshake](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-channel-management.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/channel-handshake/${Identifier} | [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_) | 
|  [Connection](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-account-connections.html)  | arn:${Partition}:partnercentral:${Region}::catalog/${Catalog}/connection/${Identifier} |   | 
|  [ConnectionInvitation](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-account-connections.html)  | arn:${Partition}:partnercentral:${Region}::catalog/${Catalog}/connection-invitation/${Identifier} |   | 
|  [ConnectionPreferences](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-account-connections.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/connection-preferences |   | 
|  [CustomerAccount](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-customer-accounts.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/customer-account/${Identifier} | [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_) | 
|  [CustomerAccountBulkJob](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-customer-accounts.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/customer-account-bulk-job/${Identifier} |   | 
|  [Dashboard](https://docs.aws.amazon.com/partner-central/latest/getting-started/partner-analytics.html)  | arn:${Partition}:partnercentral::${Account}:catalog/${Catalog}/ReportingData/${TableId}/Dashboard/${DashboardId} |   | 
|  [DataSubscription](https://docs.aws.amazon.com/partner-central/latest/getting-started/partner-analytics.html)  | arn:${Partition}:partnercentral::${Account}:catalog/${Catalog}/ReportingData/${Domain}/DataSubscription/${DataSubscriptionId} | [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_) | 
|  [Dataset](https://docs.aws.amazon.com/partner-central/latest/getting-started/partner-analytics.html)  | arn:${Partition}:partnercentral::${Account}:catalog/${Catalog}/ReportingData/${Domain}/Dataset/${DatasetName} |   | 
|  [Engagement](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-multi-partner-opportunities.html)  | arn:${Partition}:partnercentral:${Region}::catalog/${Catalog}/engagement/${Identifier} |   | 
|  [EngagementGroup](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-your-leads.html)  | arn:${Partition}:partnercentral:${Region}::catalog/${Catalog}/engagement-group/${Identifier} |   | 
|  [MarketplaceRevenueShare](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-marketplace-revenue-share.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/marketplace-revenue-share/${MarketplaceRevenueShareId} | [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_) | 
|  [Opportunity](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-your-opportunities.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/opportunity/${Identifier} | [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_) | 
|  [OpportunityBulkJob](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-bulk-jobs.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/opportunity-bulk-job/${Identifier} |   | 
|  [OpportunityFromEngagementTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-multi-partner-opportunities.html)  | arn:${Partition}:partnercentral:${Region}::catalog/${Catalog}/opportunity-from-engagement-task/${TaskId} |   | 
|  [Partner](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-partner-registration.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/partner/${Identifier} | [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_) | 
|  [ProgramManagementAccount](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-channel-management.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/program-management-account/${Identifier} | [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_) | 
|  [ProspectingFromEngagementTask](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-your-leads.html)  | arn:${Partition}:partnercentral:${Region}::catalog/${Catalog}/prospecting-from-engagement-task/${TaskIdentifier} |   | 
|  [Relationship](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-channel-management.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/program-management-account/${ProgramManagementAccountId}/relationship/${RelationshipId} | [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_) | 
|  [ResourceSnapshot](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-multi-partner-opportunities.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/engagement/${EngagementIdentifier}/resource/${ResourceType}/${ResourceIdentifier}/template/${TemplateIdentifier}/resource-snapshot/${SnapshotRevision} |   | 
|  [RevenueAttribution](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-revenue-attribution.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/revenue-attribution/${RevenueAttributionId} | [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_) | 
|  [SocialConnection](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_SocialConnection.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/social-connection/${SocialConnectionId} |   | 
|  [Solution](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_ListSolutions.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/solution/${Identifier} |   | 
|  [engagement-by-accepting-invitation-task](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-multi-partner-opportunities.html)  | arn:${Partition}:partnercentral:${Region}::catalog/${Catalog}/engagement-by-accepting-invitation-task/${TaskId} |   | 
|  [engagement-from-opportunity-task](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-multi-partner-opportunities.html)  | arn:${Partition}:partnercentral:${Region}::catalog/${Catalog}/engagement-from-opportunity-task/${TaskId} |   | 
|  [engagement-invitation](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-multi-partner-opportunities.html)  | arn:${Partition}:partnercentral:${Region}::catalog/${Catalog}/engagement-invitation/${Identifier} |   | 
|  [resource-snapshot-job](https://docs.aws.amazon.com/partner-central/latest/APIReference/working-with-multi-partner-opportunities.html)  | arn:${Partition}:partnercentral:${Region}:${Account}:catalog/${Catalog}/resource-snapshot-job/${Identifier} | [aws:ResourceTag/${TagKey}](#list_partner-central-aws_ResourceTag___TagKey_) | 

## Condition keys for AWS Partner Central
<a name="list_partner-central-policy-keys"></a>

AWS Partner Central defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [aws:RequestTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-requesttag)  | Filters access by the tags that are passed in the request | String | 
|   [aws:ResourceTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-resourcetag)  | Filters access by the tags associated with the resource | String | 
|   [aws:TagKeys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-tagkeys)  | Filters access by the tag keys that are passed in the request | ArrayOfString | 
|   [partnercentral:AllowAwsEngagement](https://docs.aws.amazon.com/partner-central/latest/getting-started/controlling-access-in-aws-partner-central.html#condition-keys-for-aws-partner-central)  | Filters access by whether the partner allows AWS to make changes to their business plans | String | 
|   [partnercentral:BusinessPlanItemStage](https://docs.aws.amazon.com/partner-central/latest/getting-started/controlling-access-in-aws-partner-central.html#condition-keys-for-aws-partner-central)  | Filters access by the stage of a business plan item | String | 
|   [partnercentral:BusinessPlanItemType](https://docs.aws.amazon.com/partner-central/latest/getting-started/controlling-access-in-aws-partner-central.html#condition-keys-for-aws-partner-central)  | Filters access by the type of a business plan item | String | 
|   [partnercentral:Catalog](https://docs.aws.amazon.com/partner-central/latest/getting-started/controlling-access-in-aws-partner-central.html#condition-keys-for-aws-partner-central)  | Filters access by a specific Catalog | String | 
|   [partnercentral:ChannelContractType](https://docs.aws.amazon.com/partner-central/latest/getting-started/controlling-access-in-aws-partner-central.html#condition-keys-for-aws-partner-central)  | Filters access by channel contract types | String | 
|   [partnercentral:ChannelHandshakeType](https://docs.aws.amazon.com/partner-central/latest/getting-started/controlling-access-in-aws-partner-central.html#condition-keys-for-aws-partner-central)  | Filters access by channel handshake types | String | 
|   [partnercentral:FulfillmentTypes](https://docs.aws.amazon.com/partner-central/latest/getting-started/controlling-access-in-aws-partner-central.html#condition-keys-for-aws-partner-central)  | Filters access by benefit fulfillment types | ArrayOfString | 
|   [partnercentral:Programs](https://docs.aws.amazon.com/partner-central/latest/getting-started/controlling-access-in-aws-partner-central.html#condition-keys-for-aws-partner-central)  | Filters access by program | ArrayOfString | 
|   [partnercentral:RelatedEntityType](https://docs.aws.amazon.com/partner-central/latest/getting-started/controlling-access-in-aws-partner-central.html#condition-keys-for-aws-partner-central)  | Filters access by entity types for Opportunity association | String | 
|   [partnercentral:VerificationType](https://docs.aws.amazon.com/partner-central/latest/getting-started/controlling-access-in-aws-partner-central.html#condition-keys-for-aws-partner-central)  | Filters access by the type of verification being performed | String | 