

# Actions defined by AWS Assurance

You can use the following AWS Assurance actions in the `Action` element of an IAM policy. Each action has the `assurance` prefix. The **Resource type** column shows the resource that you can specify in the `Resource` element. For actions that don’t support a resource type, specify `"*"`. For more information, see [How AWS Assurance works with IAM](security-iam-service-with-iam.md).


| Action | Description | Resource type | 
| --- | --- | --- | 
|  `assurance:AcceptInvitation`  | Accept an invitation to connect an account to an environment |  `environment`  | 
|  `assurance:AssignPermissionSet`  | Assign a permission set to a principal |  `environment`  | 
|  `assurance:BatchGetComment`  | Retrieve multiple comments in a single request |  `environment`  | 
|  `assurance:BatchGetControl`  | Retrieve multiple controls in a single request |  `environment`  | 
|  `assurance:BatchGetTask`  | Retrieve multiple tasks in a single request |  `environment`  | 
|  `assurance:Chat`  | Start a streaming chat session with the AWS Assurance chat agent |  `environment`  | 
|  `assurance:CreateComment`  | Add a new comment to a specific control |  `environment`  | 
|  `assurance:CreateControl`  | Create a control within a custom framework |  `environment`  | 
|  `assurance:CreateControlGroup`  | Create a control group within a custom framework |  `environment`  | 
|  `assurance:CreateEnvironment`  | Create a new environment. Condition keys: `aws:RequestTag/${TagKey}`, `aws:TagKeys`. Dependent actions: `iam:CreateServiceLinkedRole`, `organizations:DescribeOrganization`, `organizations:ListAWSServiceAccessForOrganization`. Also requires `iam:PassRole` for each role that you specify, and `assurance:TagResource` when you specify tags | None (use `"*"`) | 
|  `assurance:CreateEnvironmentConnection`  | Create an environment connection | None (use `"*"`) | 
|  `assurance:CreateFramework`  | Create a custom customer-owned framework |  `environment`  | 
|  `assurance:CreateInvitation`  | Invite an account to connect to an environment |  `environment`  | 
|  `assurance:CreatePermissionSet`  | Create a permission set in an environment |  `environment`  | 
|  `assurance:CreateProject`  | Create a project |  `environment`  | 
|  `assurance:DeleteComment`  | Delete a specific comment by its identifying fields |  `environment`  | 
|  `assurance:DeleteControl`  | Delete a custom control |  `environment`  | 
|  `assurance:DeleteControlGroup`  | Delete a control group |  `environment`  | 
|  `assurance:DeleteEnvironment`  | Delete an environment |  `environment`  | 
|  `assurance:DeleteEnvironmentConnection`  | Delete an environment connection | None (use `"*"`) | 
|  `assurance:DeleteEvidence`  | Remove an evidence item |  `environment`  | 
|  `assurance:DeleteFramework`  | Delete a custom framework |  `environment`  | 
|  `assurance:DeleteInvitation`  | Delete an invitation or unlink a connected account |  `environment`  | 
|  `assurance:DeletePermissionSet`  | Delete a permission set |  `environment`  | 
|  `assurance:DeleteProject`  | Delete a project and all its associated resources |  `environment`  | 
|  `assurance:DeregisterOrganizationDelegatedAdmin`  | Deregister the delegated administrator for AWS Assurance in the caller’s organization | None (use `"*"`) | 
|  `assurance:DisableFramework`  | Disable a previously enabled framework for a specific project |  `environment`  | 
|  `assurance:EnableFramework`  | Enable a framework for a project |  `environment`  | 
|  `assurance:GetAnnotation`  | Retrieve the annotation for a specific piece of evidence |  `environment`  | 
|  `assurance:GetAssessment`  | Retrieve a single assessment |  `environment`  | 
|  `assurance:GetAssessmentReportContent`  | Retrieve the content of a prepared assessment report |  `environment`  | 
|  `assurance:GetAssessmentReportExport`  | Retrieve the state of an assessment report export |  `environment`  | 
|  `assurance:GetChatMessages`  | Get messages for a chat session in chronological order |  `environment`  | 
|  `assurance:GetComment`  | Retrieve a specific comment by its identifying fields |  `environment`  | 
|  `assurance:GetControl`  | Retrieve a single control within a framework version |  `environment`  | 
|  `assurance:GetControlGroup`  | Retrieve a single control group within a framework version |  `environment`  | 
|  `assurance:GetControlStatus`  | Retrieve the effective compliance status of a control |  `environment`  | 
|  `assurance:GetEnvironment`  | Retrieve an environment by ARN or domain |  `environment`  | 
|  `assurance:GetEvidence`  | Retrieve metadata for an evidence item |  `environment`  | 
|  `assurance:GetEvidenceContent`  | Retrieve the content of an evidence item |  `environment`  | 
|  `assurance:GetFramework`  | Retrieve a framework resource by type and key fields |  `environment`  | 
|  `assurance:GetInvitation`  | Retrieve an invitation |  `environment`  | 
|  `assurance:GetPermissionSet`  | Retrieve a permission set |  `environment`  | 
|  `assurance:GetProject`  | Retrieve a project |  `environment`  | 
|  `assurance:GetResourceActivitiesQueryResults`  | Retrieve the results of an AI agent activity query |  `environment`  | 
|  `assurance:GetTask`  | Retrieve a specific task by its identifying fields |  `environment`  | 
|  `assurance:ListAssessmentAnnotations`  | List the annotations on one assessment |  `environment`  | 
|  `assurance:ListAssessmentJournalRecords`  | List assessment journal records |  `environment`  | 
|  `assurance:ListAssessmentOutcomes`  | List a compliance score over time |  `environment`  | 
|  `assurance:ListAssessments`  | List assessments |  `environment`  | 
|  `assurance:ListChatSessions`  | List chat sessions for the calling user in an environment |  `environment`  | 
|  `assurance:ListComments`  | List comments in an environment |  `environment`  | 
|  `assurance:ListConnectionItems`  | List the contents of an environment connection |  `environment`  | 
|  `assurance:ListControlGroups`  | List control groups in a framework version |  `environment`  | 
|  `assurance:ListControlResources`  | List in-scope resources for a control |  `environment`  | 
|  `assurance:ListControls`  | List controls within a control group |  `environment`  | 
|  `assurance:ListDiscoveredResources`  | List the resources in scope for an environment or project |  `environment`  | 
|  `assurance:ListEnabledFrameworks`  | List enabled frameworks for an environment |  `environment`  | 
|  `assurance:ListEnvironmentConnections`  | List environment connections in an environment | None (use `"*"`) | 
|  `assurance:ListEnvironments`  | List all environments with optional pagination | None (use `"*"`) | 
|  `assurance:ListEvidence`  | List evidence items |  `environment`  | 
|  `assurance:ListEvidenceAnnotations`  | List the annotations on one version of a piece of evidence within a project |  `environment`  | 
|  `assurance:ListFrameworks`  | List frameworks |  `environment`  | 
|  `assurance:ListInboundInvitations`  | List invitations addressed to the caller’s account | None (use `"*"`) | 
|  `assurance:ListOutboundInvitations`  | List invitations extended from an owned environment |  `environment`  | 
|  `assurance:ListPermissionSetAssignments`  | List permission set assignments in an environment |  `environment`  | 
|  `assurance:ListPermissionSets`  | List permission sets in an environment |  `environment`  | 
|  `assurance:ListProjects`  | List all projects within an environment |  `environment`  | 
|  `assurance:ListTagsForResource`  | List tags for a resource |  `environment`  | 
|  `assurance:ListTaskHistory`  | List task history for a task |  `environment`  | 
|  `assurance:ListTasks`  | List all tasks within an environment |  `environment`  | 
|  `assurance:PublishFramework`  | Publish a custom framework |  `environment`  | 
|  `assurance:PutControlStatusOverride`  | Declare or remove an applicability override on a control or requirement |  `environment`  | 
|  `assurance:PutEvidence`  | Add evidence, or a new version of existing evidence, to support a compliance assessment |  `environment`  | 
|  `assurance:RegisterOrganizationDelegatedAdmin`  | Register a delegated administrator for AWS Assurance in the caller’s organization | None (use `"*"`) | 
|  `assurance:RejectInvitation`  | Reject an invitation |  `environment`  | 
|  `assurance:RevokePermissionSet`  | Revoke a permission set assignment |  `environment`  | 
|  `assurance:StartAssessment`  | Begin a new assessment for a control or framework |  `environment`  | 
|  `assurance:StartAssessmentReportExport`  | Start preparing an assessment report |  `environment`  | 
|  `assurance:StartResourceActivitiesQuery`  | Start a query of the AWS API calls that an AI agent made |  `environment`  | 
|  `assurance:TagResource`  | Add or overwrite tags on a resource. Condition keys: `aws:RequestTag/${TagKey}`, `aws:TagKeys`  |  `environment`  | 
|  `assurance:UntagResource`  | Remove tags from a resource. Condition keys: `aws:TagKeys`  |  `environment`  | 
|  `assurance:UpdateComment`  | Modify the content of an existing comment |  `environment`  | 
|  `assurance:UpdateControl`  | Update a custom control |  `environment`  | 
|  `assurance:UpdateControlGroup`  | Update a control group |  `environment`  | 
|  `assurance:UpdateEnvironment`  | Update an environment. Dependent actions: `iam:CreateServiceLinkedRole`, `organizations:DescribeOrganization`, `organizations:ListAWSServiceAccessForOrganization`. Also requires `iam:PassRole` for each role that you specify |  `environment`  | 
|  `assurance:UpdateEvidence`  | Update evidence metadata and manage control links |  `environment`  | 
|  `assurance:UpdateFramework`  | Update a custom framework |  `environment`  | 
|  `assurance:UpdatePermissionSet`  | Update a permission set |  `environment`  | 
|  `assurance:UpdateProject`  | Update a project |  `environment`  | 
|  `assurance:UpdateTask`  | Update a task |  `environment`  | 