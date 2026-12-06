

# Quotas for AWS Assurance

This topic lists the quotas and other limits for AWS Assurance. These quotas are fixed, and you can’t request an increase. A request that would exceed a quota fails. Plan your environments, projects, and assessments to stay within these quotas.

You can view the account-level quotas in the Service Quotas console. These include environments per account and the API rate quotas.

Unless otherwise noted, each quota applies per account in each AWS Region.

## Resource quotas
<a name="quotas-resource"></a>

The following table lists the resource quotas for AWS Assurance.


| Resource | Quota | 
| --- | --- | 
| Environments per account | 5 | 
| Projects per environment | 10 | 
| Custom frameworks per environment | 50 | 
| AWS Regions per environment | 50 | 
| Organizational units per environment | 10 | 
| Invitations per environment | 1,000 | 
| Accounts per organization assessment | 2,000 | 
| Resource filters per project | 10 | 
| Tags per resource | 50 | 
| Active chat sessions per environment | 20 | 

A chat session is active for 30 minutes after its most recent message. If an environment already has 20 active chat sessions, a request that starts a new session fails with a `ServiceQuotaExceededException`.

AWS Assurance runs one assessment for each control at a time. If you start an assessment for a control that already has an active assessment, AWS Assurance returns the active assessment instead of starting a new one.

## API rate quotas
<a name="quotas-api-rate"></a>

AWS Assurance applies a rate quota to each API operation, for each account. Each operation has its own quota, so calls to one operation don’t count against the quota of another operation. If you exceed a rate quota, the request fails with a `ThrottlingException`. Retry the request with exponential backoff.

The following table lists the rate quotas for AWS Assurance, in transactions per second (TPS).


| TPS per operation | Operations | 
| --- | --- | 
| 100 |  `BatchGetComment`, `BatchGetControl`, `BatchGetTask`, `GetAnnotation`, `GetAssessment`, `GetAssessmentReportContent`, `GetAssessmentReportExport`, `GetChatMessages`, `GetComment`, `GetControl`, `GetControlGroup`, `GetControlStatus`, `GetEnvironment`, `GetEvidence`, `GetEvidenceContent`, `GetFramework`, `GetInvitation`, `GetPermissionSet`, `GetProject`, `GetResourceActivitiesQueryResults`, `GetTask`, `ListAssessmentAnnotations`, `ListAssessmentJournalRecords`, `ListAssessmentOutcomes`, `ListAssessments`, `ListChatSessions`, `ListComments`, `ListConnectionItems`, `ListControlGroups`, `ListControlResources`, `ListControls`, `ListDiscoveredResources`, `ListEnabledFrameworks`, `ListEnvironmentConnections`, `ListEnvironments`, `ListEvidence`, `ListEvidenceAnnotations`, `ListFrameworks`, `ListInboundInvitations`, `ListOutboundInvitations`, `ListPermissionSetAssignments`, `ListPermissionSets`, `ListProjects`, `ListTagsForResource`, `ListTaskHistory`, `ListTasks`  | 
| 50 |  `CreateComment`, `DeleteComment`, `UpdateComment`, `UpdateTask`  | 
| 20 |  `CreateControl`, `CreateControlGroup`, `DeleteControl`, `DeleteControlGroup`, `DeleteEvidence`, `PutControlStatusOverride`, `PutEvidence`, `StartAssessment`, `UpdateControl`, `UpdateControlGroup`, `UpdateEvidence`  | 
| 5 |  `StartResourceActivitiesQuery`  | 
| 2 |  `AcceptInvitation`, `AssignPermissionSet`, `CreateEnvironment`, `CreateEnvironmentConnection`, `CreateFramework`, `CreateInvitation`, `CreatePermissionSet`, `CreateProject`, `DeleteEnvironment`, `DeleteEnvironmentConnection`, `DeleteFramework`, `DeleteInvitation`, `DeletePermissionSet`, `DeleteProject`, `DeregisterOrganizationDelegatedAdmin`, `DisableFramework`, `EnableFramework`, `PublishFramework`, `RegisterOrganizationDelegatedAdmin`, `RejectInvitation`, `RevokePermissionSet`, `StartAssessmentReportExport`, `TagResource`, `UntagResource`, `UpdateEnvironment`, `UpdateFramework`, `UpdatePermissionSet`, `UpdateProject`  | 
| 1 |  `Chat`  | 

## Throttling of AI model requests
<a name="quotas-model-throttling"></a>

AWS Assurance uses Amazon Bedrock models to run assessments and the chat agent. When model capacity is temporarily limited, AWS Assurance retries the throttled model requests. If capacity is still limited after the retries, the following happens:
+  **Assessments** – The assessment ends with the `ERROR` status. Start the assessment again later.
+  **Chat agent** – The chat agent tells you that it’s handling a lot of requests. Wait a moment, and then send your message again.

For more information about usage and charges, see [Viewing AWS Assurance usage and charges](usage-charges.md). For more information about pricing, see [AWS Assurance pricing](https://aws.amazon.com/assurance/pricing/).

## Other limits
<a name="quotas-other"></a>

The following table lists other limits that apply to AWS Assurance.


| Limit | Value | 
| --- | --- | 
| Maximum evidence file size | 10 MB | 
| Maximum values for each filter in a list request | 20 | 
| Maximum length of a custom control ID | 240 characters | 
| Maximum requirements for each custom control | 100 | 
| Maximum control intents for each custom control | 20 | 
| Maximum length of a tag key | 128 characters | 
| Maximum length of a tag value | 256 characters | 