

# Actions, resources, and condition keys for AWS Continuum

AWS Continuum (service prefix: `continuum`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/continuum/latest/userguide/what-is-continuum.html).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/continuum/latest/APIReference/).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/continuum/latest/userguide/security-iam.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/continuum/continuum.json) to retrieve structured authorization metadata.

**Topics**
+ [API operations defined by AWS Continuum](#list_continuum-operations)
+ [Actions defined by AWS Continuum](#list_continuum-actions-as-permissions)
+ [Resource types defined by AWS Continuum](#list_continuum-resources-for-iam-policies)
+ [Condition keys for AWS Continuum](#list_continuum-policy-keys)

## API operations defined by AWS Continuum
<a name="list_continuum-operations"></a>

The following table maps API operations to the IAM actions they authorize. Only condition keys that have static values for the given API and action are listed; for the full set of condition keys supported by each action, see the [Actions table](#list_continuum-actions-as-permissions).




- **   AssociateCollector  **
  - **IAM action:**  [continuum:AssociateCollector](#list_continuum-action-AssociateCollector)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** continuum.amazonaws.com / **Access level:** Write

- **   BatchDeletePentests  **
  - **IAM action:**  [continuum:BatchDeletePentests](#list_continuum-action-BatchDeletePentests) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   BatchGetPentestFindings  **
  - **IAM action:**  [continuum:BatchGetPentestFindings](#list_continuum-action-BatchGetPentestFindings) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   BatchGetPentestJobTasks  **
  - **IAM action:**  [continuum:BatchGetPentestJobTasks](#list_continuum-action-BatchGetPentestJobTasks) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   BatchGetPentestJobs  **
  - **IAM action:**  [continuum:BatchGetPentestJobs](#list_continuum-action-BatchGetPentestJobs) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   BatchGetPentestThreatModelRuns  **
  - **IAM action:**  [continuum:BatchGetPentestThreatModelRuns](#list_continuum-action-BatchGetPentestThreatModelRuns) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   BatchGetPentestThreats  **
  - **IAM action:**  [continuum:BatchGetPentestThreats](#list_continuum-action-BatchGetPentestThreats) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   BatchGetPentests  **
  - **IAM action:**  [continuum:BatchGetPentests](#list_continuum-action-BatchGetPentests) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   BatchGetTargetDomains  **
  - **IAM action:**  [continuum:BatchGetTargetDomains](#list_continuum-action-BatchGetTargetDomains) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   CreateCodeFinding  **
  - **IAM action:**  [continuum:CreateCodeFinding](#list_continuum-action-CreateCodeFinding) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateCodeScan  **
  - **IAM action:**  [continuum:CreateCodeScan](#list_continuum-action-CreateCodeScan) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateCollector  **
  - **IAM action:**  [continuum:CreateCollector](#list_continuum-action-CreateCollector)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [continuum:TagResource](#list_continuum-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** collector.continuum.amazonaws.com / **Access level:** Write

- **   CreateEnvironment  **
  - **IAM action:**  [continuum:CreateEnvironment](#list_continuum-action-CreateEnvironment)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [continuum:TagResource](#list_continuum-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** continuum.amazonaws.com / **Access level:** Write

- **   CreateIntegration  **
  - **IAM action:**  [continuum:CreateIntegration](#list_continuum-action-CreateIntegration)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [continuum:TagResource](#list_continuum-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** continuum.amazonaws.com / **Access level:** Write

- **   CreatePentest  **
  - **IAM action:**  [continuum:CreatePentest](#list_continuum-action-CreatePentest) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateSupplyChainPolicy  **
  - **IAM action:**  [continuum:CreateSupplyChainPolicy](#list_continuum-action-CreateSupplyChainPolicy)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [continuum:TagResource](#list_continuum-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateSupplyChainPolicyException  **
  - **IAM action:**  [continuum:CreateSupplyChainPolicyException](#list_continuum-action-CreateSupplyChainPolicyException)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [continuum:TagResource](#list_continuum-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateTargetDomain  **
  - **IAM action:**  [continuum:CreateTargetDomain](#list_continuum-action-CreateTargetDomain)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [continuum:TagResource](#list_continuum-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   DeleteCollector  **
  - **IAM action:**  [continuum:DeleteCollector](#list_continuum-action-DeleteCollector) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteEnvironment  **
  - **IAM action:**  [continuum:DeleteEnvironment](#list_continuum-action-DeleteEnvironment) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteIntegration  **
  - **IAM action:**  [continuum:DeleteIntegration](#list_continuum-action-DeleteIntegration) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteSupplyChainPolicy  **
  - **IAM action:**  [continuum:DeleteSupplyChainPolicy](#list_continuum-action-DeleteSupplyChainPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteSupplyChainPolicyException  **
  - **IAM action:**  [continuum:DeleteSupplyChainPolicyException](#list_continuum-action-DeleteSupplyChainPolicyException) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteTargetDomain  **
  - **IAM action:**  [continuum:DeleteTargetDomain](#list_continuum-action-DeleteTargetDomain) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DisassociateCollector  **
  - **IAM action:**  [continuum:DisassociateCollector](#list_continuum-action-DisassociateCollector) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   GetCodeFinding  **
  - **IAM action:**  [continuum:GetCodeFinding](#list_continuum-action-GetCodeFinding) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCodeIssue  **
  - **IAM action:**  [continuum:GetCodeIssue](#list_continuum-action-GetCodeIssue) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCodeIssueArtifact  **
  - **IAM action:**  [continuum:GetCodeIssueArtifact](#list_continuum-action-GetCodeIssueArtifact) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCodeScan  **
  - **IAM action:**  [continuum:GetCodeScan](#list_continuum-action-GetCodeScan) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCollector  **
  - **IAM action:**  [continuum:GetCollector](#list_continuum-action-GetCollector) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetCollectorDataAccessAuthorization  **
  - **IAM action:**  [continuum:GetCollectorDataAccessAuthorization](#list_continuum-action-GetCollectorDataAccessAuthorization) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetEnvironment  **
  - **IAM action:**  [continuum:GetEnvironment](#list_continuum-action-GetEnvironment) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetIntegration  **
  - **IAM action:**  [continuum:GetIntegration](#list_continuum-action-GetIntegration) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetResourcePolicy  **
  - **IAM action:**  [continuum:GetResourcePolicy](#list_continuum-action-GetResourcePolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetSupplyChainManagedPolicy  **
  - **IAM action:**  [continuum:GetSupplyChainManagedPolicy](#list_continuum-action-GetSupplyChainManagedPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetSupplyChainPolicy  **
  - **IAM action:**  [continuum:GetSupplyChainPolicy](#list_continuum-action-GetSupplyChainPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetSupplyChainPolicyException  **
  - **IAM action:**  [continuum:GetSupplyChainPolicyException](#list_continuum-action-GetSupplyChainPolicyException) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListAssociatedCollectors  **
  - **IAM action:**  [continuum:ListAssociatedCollectors](#list_continuum-action-ListAssociatedCollectors) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListAssociatedEnvironments  **
  - **IAM action:**  [continuum:ListAssociatedEnvironments](#list_continuum-action-ListAssociatedEnvironments) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListCodeFindings  **
  - **IAM action:**  [continuum:ListCodeFindings](#list_continuum-action-ListCodeFindings) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListCodeIssueArtifacts  **
  - **IAM action:**  [continuum:ListCodeIssueArtifacts](#list_continuum-action-ListCodeIssueArtifacts) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListCodeIssues  **
  - **IAM action:**  [continuum:ListCodeIssues](#list_continuum-action-ListCodeIssues) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListCodeScans  **
  - **IAM action:**  [continuum:ListCodeScans](#list_continuum-action-ListCodeScans) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListCollectors  **
  - **IAM action:**  [continuum:ListCollectors](#list_continuum-action-ListCollectors) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListEnvironments  **
  - **IAM action:**  [continuum:ListEnvironments](#list_continuum-action-ListEnvironments) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListIntegrations  **
  - **IAM action:**  [continuum:ListIntegrations](#list_continuum-action-ListIntegrations) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListPentestActorMessages  **
  - **IAM action:**  [continuum:ListPentestActorMessages](#list_continuum-action-ListPentestActorMessages) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListPentestDiscoveredEndpoints  **
  - **IAM action:**  [continuum:ListPentestDiscoveredEndpoints](#list_continuum-action-ListPentestDiscoveredEndpoints) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListPentestFindings  **
  - **IAM action:**  [continuum:ListPentestFindings](#list_continuum-action-ListPentestFindings) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListPentestIntegratedResources  **
  - **IAM action:**  [continuum:ListPentestIntegratedResources](#list_continuum-action-ListPentestIntegratedResources) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListPentestJobTasks  **
  - **IAM action:**  [continuum:ListPentestJobTasks](#list_continuum-action-ListPentestJobTasks) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListPentestJobs  **
  - **IAM action:**  [continuum:ListPentestJobs](#list_continuum-action-ListPentestJobs) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListPentestThreatModelRuns  **
  - **IAM action:**  [continuum:ListPentestThreatModelRuns](#list_continuum-action-ListPentestThreatModelRuns) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListPentestThreats  **
  - **IAM action:**  [continuum:ListPentestThreats](#list_continuum-action-ListPentestThreats) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListPentests  **
  - **IAM action:**  [continuum:ListPentests](#list_continuum-action-ListPentests) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListSupplyChainPolicies  **
  - **IAM action:**  [continuum:ListSupplyChainPolicies](#list_continuum-action-ListSupplyChainPolicies) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListSupplyChainPolicyExceptions  **
  - **IAM action:**  [continuum:ListSupplyChainPolicyExceptions](#list_continuum-action-ListSupplyChainPolicyExceptions) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListTagsForResource  **
  - **IAM action:**  [continuum:ListTagsForResource](#list_continuum-action-ListTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ListTargetDomains  **
  - **IAM action:**  [continuum:ListTargetDomains](#list_continuum-action-ListTargetDomains) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   PutResourcePolicy  **
  - **IAM action:**  [continuum:PutResourcePolicy](#list_continuum-action-PutResourcePolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartIntegrationAuthorization  **
  - **IAM action:**  [continuum:StartIntegrationAuthorization](#list_continuum-action-StartIntegrationAuthorization) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartPentestCodeRemediation  **
  - **IAM action:**  [continuum:StartPentestCodeRemediation](#list_continuum-action-StartPentestCodeRemediation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartPentestJob  **
  - **IAM action:**  [continuum:StartPentestJob](#list_continuum-action-StartPentestJob) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StartPentestThreatModelRun  **
  - **IAM action:**  [continuum:StartPentestThreatModelRun](#list_continuum-action-StartPentestThreatModelRun) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StopPentestJob  **
  - **IAM action:**  [continuum:StopPentestJob](#list_continuum-action-StopPentestJob) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   StopPentestThreatModelRun  **
  - **IAM action:**  [continuum:StopPentestThreatModelRun](#list_continuum-action-StopPentestThreatModelRun) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   TagResource  **
  - **IAM action:**  [continuum:TagResource](#list_continuum-action-TagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UntagResource  **
  - **IAM action:**  [continuum:UntagResource](#list_continuum-action-UntagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UpdateCollector  **
  - **IAM action:**  [continuum:UpdateCollector](#list_continuum-action-UpdateCollector)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** collector.continuum.amazonaws.com / **Access level:** Write

- **   UpdateEnvironment  **
  - **IAM action:**  [continuum:UpdateEnvironment](#list_continuum-action-UpdateEnvironment)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** continuum.amazonaws.com / **Access level:** Write

- **   UpdateIntegration  **
  - **IAM action:**  [continuum:UpdateIntegration](#list_continuum-action-UpdateIntegration)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [iam:PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)  / **Condition key:** iam:PassedToService / **Possible value(s):** continuum.amazonaws.com / **Access level:** Write

- **   UpdatePentest  **
  - **IAM action:**  [continuum:UpdatePentest](#list_continuum-action-UpdatePentest) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdatePentestFinding  **
  - **IAM action:**  [continuum:UpdatePentestFinding](#list_continuum-action-UpdatePentestFinding) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdatePentestIntegratedResources  **
  - **IAM action:**  [continuum:UpdatePentestIntegratedResources](#list_continuum-action-UpdatePentestIntegratedResources) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateSupplyChainPolicy  **
  - **IAM action:**  [continuum:UpdateSupplyChainPolicy](#list_continuum-action-UpdateSupplyChainPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateSupplyChainPolicyException  **
  - **IAM action:**  [continuum:UpdateSupplyChainPolicyException](#list_continuum-action-UpdateSupplyChainPolicyException) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateTargetDomain  **
  - **IAM action:**  [continuum:UpdateTargetDomain](#list_continuum-action-UpdateTargetDomain) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   VerifyTargetDomain  **
  - **IAM action:**  [continuum:VerifyTargetDomain](#list_continuum-action-VerifyTargetDomain) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write



## Actions defined by AWS Continuum
<a name="list_continuum-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.




- **   [AssociateCollector](https://docs.aws.amazon.com/continuum/latest/APIReference/API_AssociateCollector.html)  **
  - **Description:** Grants permission to associate a collector with an environment
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[continuum:CollectorArn](#list_continuum-continuum_CollectorArn)
  - **Access level:** Write

- **   [BatchDeletePentests](https://docs.aws.amazon.com/continuum/latest/APIReference/API_BatchDeletePentests.html)  **
  - **Description:** Grants permission to delete multiple penetration tests in a single request
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [BatchGetPentestFindings](https://docs.aws.amazon.com/continuum/latest/APIReference/API_BatchGetPentestFindings.html)  **
  - **Description:** Grants permission to retrieve multiple penetration test findings in a single request
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [BatchGetPentestJobContentMetadata](https://docs.aws.amazon.com/continuum/latest/APIReference/API_BatchGetPentestJobContentMetadata.html)  **
  - **Description:** Grants permission to retrieve the content metadata of multiple penetration test jobs in a single request
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [BatchGetPentestJobTasks](https://docs.aws.amazon.com/continuum/latest/APIReference/API_BatchGetPentestJobTasks.html)  **
  - **Description:** Grants permission to retrieve multiple penetration test job tasks in a single request
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [BatchGetPentestJobs](https://docs.aws.amazon.com/continuum/latest/APIReference/API_BatchGetPentestJobs.html)  **
  - **Description:** Grants permission to retrieve multiple penetration test jobs in a single request
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [BatchGetPentestLoginValidationRuns](https://docs.aws.amazon.com/continuum/latest/APIReference/API_BatchGetPentestLoginValidationRuns.html)  **
  - **Description:** Grants permission to retrieve multiple login validation runs in a single request
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [BatchGetPentestThreatModelRuns](https://docs.aws.amazon.com/continuum/latest/APIReference/API_BatchGetPentestThreatModelRuns.html)  **
  - **Description:** Grants permission to retrieve multiple threat model runs in a single request
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [BatchGetPentestThreats](https://docs.aws.amazon.com/continuum/latest/APIReference/API_BatchGetPentestThreats.html)  **
  - **Description:** Grants permission to retrieve multiple threats in a single request
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [BatchGetPentests](https://docs.aws.amazon.com/continuum/latest/APIReference/API_BatchGetPentests.html)  **
  - **Description:** Grants permission to retrieve multiple penetration tests in a single request
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [BatchGetTargetDomains](https://docs.aws.amazon.com/continuum/latest/APIReference/API_BatchGetTargetDomains.html)  **
  - **Description:** Grants permission to retrieve multiple target domains in a single request
  - **Resource types (\*required):** [target-domain\*](#list_continuum-resource-target-domain)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [CreateCodeFinding](https://docs.aws.amazon.com/continuum/latest/APIReference/API_CreateCodeFinding.html)  **
  - **Description:** Grants permission to create a code finding in an environment
  - **Resource types (\*required):** [code-findings\*](#list_continuum-resource-code-findings) / **Condition keys:**  
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreateCodeScan](https://docs.aws.amazon.com/continuum/latest/APIReference/API_CreateCodeScan.html)  **
  - **Description:** Grants permission to start a code scan of an environment
  - **Resource types (\*required):** [code-scans\*](#list_continuum-resource-code-scans) / **Condition keys:**  
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreateCollector](https://docs.aws.amazon.com/continuum/latest/APIReference/API_CreateCollector.html)  **
  - **Description:** Grants permission to create a collector
  - **Resource types (\*required):** [collectors\*](#list_continuum-resource-collectors)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_continuum-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Access level:** Write

- **   [CreateEnvironment](https://docs.aws.amazon.com/continuum/latest/APIReference/API_CreateEnvironment.html)  **
  - **Description:** Grants permission to create an environment
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_continuum-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)<br />[continuum:RepositoryName](#list_continuum-continuum_RepositoryName)
  - **Resource types (\*required):** [integrations](#list_continuum-resource-integrations) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_continuum-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)<br />[continuum:RepositoryName](#list_continuum-continuum_RepositoryName)
  - **Access level:** Write

- **   [CreateIntegration](https://docs.aws.amazon.com/continuum/latest/APIReference/API_CreateIntegration.html)  **
  - **Description:** Grants permission to create an integration with an external source provider
  - **Resource types (\*required):** [integrations\*](#list_continuum-resource-integrations) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_continuum-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)<br />[continuum:S3BucketName](#list_continuum-continuum_S3BucketName)
  - **Resource types (\*required):** [private-connections](#list_continuum-resource-private-connections) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_continuum-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)<br />[continuum:S3BucketName](#list_continuum-continuum_S3BucketName)
  - **Access level:** Write

- **   [CreatePackageDecision](https://docs.aws.amazon.com/continuum/latest/APIReference/API_CreatePackageDecision.html)  **
  - **Description:** Grants permission to create a Supply Chain package decision
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Write

- **   [CreatePentest](https://docs.aws.amazon.com/continuum/latest/APIReference/API_CreatePentest.html)  **
  - **Description:** Grants permission to create a penetration test in an environment
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreatePrivateConnection](https://docs.aws.amazon.com/continuum/latest/APIReference/API_CreatePrivateConnection.html)  **
  - **Description:** Grants permission to create a private connection
  - **Resource types (\*required):** [private-connections\*](#list_continuum-resource-private-connections)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_continuum-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Access level:** Write

- **   [CreateSupplyChainPolicy](https://docs.aws.amazon.com/continuum/latest/APIReference/API_CreateSupplyChainPolicy.html)  **
  - **Description:** Grants permission to create a Supply Chain policy
  - **Resource types (\*required):** [supply-chain-policy\*](#list_continuum-resource-supply-chain-policy)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_continuum-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Access level:** Write

- **   [CreateSupplyChainPolicyException](https://docs.aws.amazon.com/continuum/latest/APIReference/API_CreateSupplyChainPolicyException.html)  **
  - **Description:** Grants permission to create a Supply Chain policy exception
  - **Resource types (\*required):** [supply-chain-policy-exception\*](#list_continuum-resource-supply-chain-policy-exception)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_continuum-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Access level:** Write

- **   [CreateTargetDomain](https://docs.aws.amazon.com/continuum/latest/APIReference/API_CreateTargetDomain.html)  **
  - **Description:** Grants permission to register a target domain
  - **Resource types (\*required):** [target-domain\*](#list_continuum-resource-target-domain)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_continuum-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Access level:** Write

- **   [DeleteCollector](https://docs.aws.amazon.com/continuum/latest/APIReference/API_DeleteCollector.html)  **
  - **Description:** Grants permission to delete a collector
  - **Resource types (\*required):** [collectors\*](#list_continuum-resource-collectors)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteEnvironment](https://docs.aws.amazon.com/continuum/latest/APIReference/API_DeleteEnvironment.html)  **
  - **Description:** Grants permission to delete an environment
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteIntegration](https://docs.aws.amazon.com/continuum/latest/APIReference/API_DeleteIntegration.html)  **
  - **Description:** Grants permission to delete an integration
  - **Resource types (\*required):** [integrations\*](#list_continuum-resource-integrations)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeletePrivateConnection](https://docs.aws.amazon.com/continuum/latest/APIReference/API_DeletePrivateConnection.html)  **
  - **Description:** Grants permission to delete a private connection
  - **Resource types (\*required):** [private-connections\*](#list_continuum-resource-private-connections)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteSupplyChainPolicy](https://docs.aws.amazon.com/continuum/latest/APIReference/API_DeleteSupplyChainPolicy.html)  **
  - **Description:** Grants permission to delete a Supply Chain policy
  - **Resource types (\*required):** [supply-chain-policy\*](#list_continuum-resource-supply-chain-policy)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteSupplyChainPolicyException](https://docs.aws.amazon.com/continuum/latest/APIReference/API_DeleteSupplyChainPolicyException.html)  **
  - **Description:** Grants permission to delete a Supply Chain policy exception
  - **Resource types (\*required):** [supply-chain-policy-exception\*](#list_continuum-resource-supply-chain-policy-exception)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteTargetDomain](https://docs.aws.amazon.com/continuum/latest/APIReference/API_DeleteTargetDomain.html)  **
  - **Description:** Grants permission to delete a target domain
  - **Resource types (\*required):** [target-domain\*](#list_continuum-resource-target-domain)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DisassociateCollector](https://docs.aws.amazon.com/continuum/latest/APIReference/API_DisassociateCollector.html)  **
  - **Description:** Grants permission to disassociate a collector from an environment
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[continuum:CollectorArn](#list_continuum-continuum_CollectorArn)
  - **Access level:** Write

- **   [GetCodeFinding](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetCodeFinding.html)  **
  - **Description:** Grants permission to get a code finding
  - **Resource types (\*required):** [code-findings\*](#list_continuum-resource-code-findings)
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetCodeIssue](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetCodeIssue.html)  **
  - **Description:** Grants permission to get a code issue
  - **Resource types (\*required):** [code-issues\*](#list_continuum-resource-code-issues)
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetCodeIssueArtifact](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetCodeIssueArtifact.html)  **
  - **Description:** Grants permission to get an artifact of a code issue
  - **Resource types (\*required):** [code-issues\*](#list_continuum-resource-code-issues)
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetCodeScan](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetCodeScan.html)  **
  - **Description:** Grants permission to get a code scan
  - **Resource types (\*required):** [code-scans\*](#list_continuum-resource-code-scans)
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetCollector](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetCollector.html)  **
  - **Description:** Grants permission to get a collector
  - **Resource types (\*required):** [collectors\*](#list_continuum-resource-collectors)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetCollectorDataAccessAuthorization](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetCollectorDataAccessAuthorization.html)  **
  - **Description:** Grants permission to access the data of a collector from an environment
  - **Resource types (\*required):** [collectors\*](#list_continuum-resource-collectors)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[continuum:EnvironmentArn](#list_continuum-continuum_EnvironmentArn)
  - **Access level:** Read

- **   [GetEnvironment](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetEnvironment.html)  **
  - **Description:** Grants permission to get an environment
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetIntegration](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetIntegration.html)  **
  - **Description:** Grants permission to get an integration
  - **Resource types (\*required):** [integrations\*](#list_continuum-resource-integrations)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetPackageDecision](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetPackageDecision.html)  **
  - **Description:** Grants permission to retrieve a Supply Chain package decision
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetPentestEstimate](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetPentestEstimate.html)  **
  - **Description:** Grants permission to get the estimate for a penetration test
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetPrivateConnection](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetPrivateConnection.html)  **
  - **Description:** Grants permission to get a private connection
  - **Resource types (\*required):** [private-connections\*](#list_continuum-resource-private-connections)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetProviderRegistrationManifest](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetProviderRegistrationManifest.html)  **
  - **Description:** Grants permission to retrieve the provider registration manifest used for browser-based integration registration
  - **Resource types (\*required):** [integrations\*](#list_continuum-resource-integrations)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetResourcePolicy](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetResourcePolicy.html)  **
  - **Description:** Grants permission to get the resource policy attached to a resource
  - **Resource types (\*required):** [collectors\*](#list_continuum-resource-collectors)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetSupplyChainManagedPolicy](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetSupplyChainManagedPolicy.html)  **
  - **Description:** Grants permission to retrieve a service-managed Supply Chain policy
  - **Resource types (\*required):** [supply-chain-managed-policy\*](#list_continuum-resource-supply-chain-managed-policy)
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetSupplyChainPolicy](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetSupplyChainPolicy.html)  **
  - **Description:** Grants permission to retrieve a Supply Chain policy
  - **Resource types (\*required):** [supply-chain-policy\*](#list_continuum-resource-supply-chain-policy)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetSupplyChainPolicyException](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetSupplyChainPolicyException.html)  **
  - **Description:** Grants permission to retrieve a Supply Chain policy exception
  - **Resource types (\*required):** [supply-chain-policy-exception\*](#list_continuum-resource-supply-chain-policy-exception)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetVulnerability](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetVulnerability.html)  **
  - **Description:** Grants permission to retrieve Supply Chain vulnerability metadata
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ListAssociatedCollectors](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListAssociatedCollectors.html)  **
  - **Description:** Grants permission to list the collectors associated with an environment
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListAssociatedEnvironments](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListAssociatedEnvironments.html)  **
  - **Description:** Grants permission to list the environments associated with a collector
  - **Resource types (\*required):** [collectors\*](#list_continuum-resource-collectors)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListCodeFindings](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListCodeFindings.html)  **
  - **Description:** Grants permission to list the code findings in an environment
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListCodeIssueArtifacts](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListCodeIssueArtifacts.html)  **
  - **Description:** Grants permission to list the artifacts of a code issue
  - **Resource types (\*required):** [code-issues\*](#list_continuum-resource-code-issues)
  - **Condition keys:**  
  - **Access level:** List

- **   [ListCodeIssues](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListCodeIssues.html)  **
  - **Description:** Grants permission to list the code issues in an environment
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListCodeScans](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListCodeScans.html)  **
  - **Description:** Grants permission to list the code scans of an environment
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListCollectors](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListCollectors.html)  **
  - **Description:** Grants permission to list collectors
  - **Resource types (\*required):** [collectors\*](#list_continuum-resource-collectors)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListDecisionEvidence](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListDecisionEvidence.html)  **
  - **Description:** Grants permission to list the evidence recorded for a Supply Chain package decision
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ListEnvironments](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListEnvironments.html)  **
  - **Description:** Grants permission to list environments
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListIntegrations](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListIntegrations.html)  **
  - **Description:** Grants permission to list integrations
  - **Resource types (\*required):** [integrations\*](#list_continuum-resource-integrations)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListPackageDecisions](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListPackageDecisions.html)  **
  - **Description:** Grants permission to list Supply Chain package decisions
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [ListPentestActorMessages](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListPentestActorMessages.html)  **
  - **Description:** Grants permission to list the MFA messages received for a penetration test actor at its service-generated address
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListPentestDiscoveredDomains](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListPentestDiscoveredDomains.html)  **
  - **Description:** Grants permission to list the domains discovered by a penetration test
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListPentestDiscoveredEndpoints](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListPentestDiscoveredEndpoints.html)  **
  - **Description:** Grants permission to list the endpoints discovered by a penetration test job
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListPentestFindings](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListPentestFindings.html)  **
  - **Description:** Grants permission to list penetration test findings
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListPentestIntegratedResources](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListPentestIntegratedResources.html)  **
  - **Description:** Grants permission to list the integrated resources of an environment
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListPentestJobTasks](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListPentestJobTasks.html)  **
  - **Description:** Grants permission to list the tasks of a penetration test job
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListPentestJobs](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListPentestJobs.html)  **
  - **Description:** Grants permission to list penetration test jobs
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListPentestResourcesFromIntegration](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListPentestResourcesFromIntegration.html)  **
  - **Description:** Grants permission to list the resources available from an integration
  - **Resource types (\*required):** [integrations\*](#list_continuum-resource-integrations)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListPentestThreatModelRuns](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListPentestThreatModelRuns.html)  **
  - **Description:** Grants permission to list threat model runs
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListPentestThreats](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListPentestThreats.html)  **
  - **Description:** Grants permission to list the threats found by a threat model run
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListPentests](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListPentests.html)  **
  - **Description:** Grants permission to list penetration tests
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListPrivateConnections](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListPrivateConnections.html)  **
  - **Description:** Grants permission to list private connections
  - **Resource types (\*required):** [private-connections\*](#list_continuum-resource-private-connections)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListSupplyChainPolicies](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListSupplyChainPolicies.html)  **
  - **Description:** Grants permission to list Supply Chain policies
  - **Resource types (\*required):** [supply-chain-policy\*](#list_continuum-resource-supply-chain-policy)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListSupplyChainPolicyExceptions](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListSupplyChainPolicyExceptions.html)  **
  - **Description:** Grants permission to list Supply Chain policy exceptions
  - **Resource types (\*required):** [supply-chain-policy-exception\*](#list_continuum-resource-supply-chain-policy-exception)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListTagsForResource](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListTagsForResource.html)  **
  - **Description:** Grants permission to list tags for a Continuum resource
  - **Resource types (\*required):** [collectors](#list_continuum-resource-collectors) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [environments](#list_continuum-resource-environments) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [integrations](#list_continuum-resource-integrations) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [private-connections](#list_continuum-resource-private-connections) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [supply-chain-policy](#list_continuum-resource-supply-chain-policy) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [supply-chain-policy-exception](#list_continuum-resource-supply-chain-policy-exception) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [target-domain](#list_continuum-resource-target-domain) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ListTargetDomains](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ListTargetDomains.html)  **
  - **Description:** Grants permission to list target domains
  - **Resource types (\*required):** [target-domain\*](#list_continuum-resource-target-domain)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [PutResourcePolicy](https://docs.aws.amazon.com/continuum/latest/APIReference/API_PutResourcePolicy.html)  **
  - **Description:** Grants permission to attach a resource policy to a resource
  - **Resource types (\*required):** [collectors\*](#list_continuum-resource-collectors)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [ResumePentestJob](https://docs.aws.amazon.com/continuum/latest/APIReference/API_ResumePentestJob.html)  **
  - **Description:** Grants permission to resume a paused or stopped penetration test job
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [StartIntegrationAuthorization](https://docs.aws.amazon.com/continuum/latest/APIReference/API_StartIntegrationAuthorization.html)  **
  - **Description:** Grants permission to start an OAuth authorization for a new integration
  - **Resource types (\*required):** [private-connections](#list_continuum-resource-private-connections)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [StartPentestCodeRemediation](https://docs.aws.amazon.com/continuum/latest/APIReference/API_StartPentestCodeRemediation.html)  **
  - **Description:** Grants permission to start code remediation for penetration test findings
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [StartPentestEstimationRun](https://docs.aws.amazon.com/continuum/latest/APIReference/API_StartPentestEstimationRun.html)  **
  - **Description:** Grants permission to start an estimation run for a penetration test
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [StartPentestJob](https://docs.aws.amazon.com/continuum/latest/APIReference/API_StartPentestJob.html)  **
  - **Description:** Grants permission to start a penetration test job
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [StartPentestLoginValidationRun](https://docs.aws.amazon.com/continuum/latest/APIReference/API_StartPentestLoginValidationRun.html)  **
  - **Description:** Grants permission to start a login validation run for a penetration test
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [StartPentestThreatModelRun](https://docs.aws.amazon.com/continuum/latest/APIReference/API_StartPentestThreatModelRun.html)  **
  - **Description:** Grants permission to start a threat model run for a penetration test
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [StopPentestEstimationRun](https://docs.aws.amazon.com/continuum/latest/APIReference/API_StopPentestEstimationRun.html)  **
  - **Description:** Grants permission to stop a running estimation run for the penetration test
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [StopPentestJob](https://docs.aws.amazon.com/continuum/latest/APIReference/API_StopPentestJob.html)  **
  - **Description:** Grants permission to stop a running penetration test job
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [StopPentestThreatModelRun](https://docs.aws.amazon.com/continuum/latest/APIReference/API_StopPentestThreatModelRun.html)  **
  - **Description:** Grants permission to stop a running threat model run
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [TagResource](https://docs.aws.amazon.com/continuum/latest/APIReference/API_TagResource.html)  **
  - **Description:** Grants permission to add tags to a Continuum resource
  - **Resource types (\*required):** [collectors](#list_continuum-resource-collectors) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_continuum-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Resource types (\*required):** [environments](#list_continuum-resource-environments) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_continuum-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Resource types (\*required):** [integrations](#list_continuum-resource-integrations) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_continuum-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Resource types (\*required):** [private-connections](#list_continuum-resource-private-connections) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_continuum-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Resource types (\*required):** [supply-chain-policy](#list_continuum-resource-supply-chain-policy) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_continuum-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Resource types (\*required):** [supply-chain-policy-exception](#list_continuum-resource-supply-chain-policy-exception) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_continuum-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Resource types (\*required):** [target-domain](#list_continuum-resource-target-domain) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_continuum-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UntagResource](https://docs.aws.amazon.com/continuum/latest/APIReference/API_UntagResource.html)  **
  - **Description:** Grants permission to remove tags from a Continuum resource
  - **Resource types (\*required):** [collectors](#list_continuum-resource-collectors) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Resource types (\*required):** [environments](#list_continuum-resource-environments) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Resource types (\*required):** [integrations](#list_continuum-resource-integrations) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Resource types (\*required):** [private-connections](#list_continuum-resource-private-connections) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Resource types (\*required):** [supply-chain-policy](#list_continuum-resource-supply-chain-policy) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Resource types (\*required):** [supply-chain-policy-exception](#list_continuum-resource-supply-chain-policy-exception) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Resource types (\*required):** [target-domain](#list_continuum-resource-target-domain) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_continuum-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UpdateCollector](https://docs.aws.amazon.com/continuum/latest/APIReference/API_UpdateCollector.html)  **
  - **Description:** Grants permission to update a collector
  - **Resource types (\*required):** [collectors\*](#list_continuum-resource-collectors)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateEnvironment](https://docs.aws.amazon.com/continuum/latest/APIReference/API_UpdateEnvironment.html)  **
  - **Description:** Grants permission to update an environment
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[continuum:RepositoryName](#list_continuum-continuum_RepositoryName)
  - **Resource types (\*required):** [integrations](#list_continuum-resource-integrations) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)<br />[continuum:RepositoryName](#list_continuum-continuum_RepositoryName)
  - **Access level:** Write

- **   [UpdateIntegration](https://docs.aws.amazon.com/continuum/latest/APIReference/API_UpdateIntegration.html)  **
  - **Description:** Grants permission to update the IAM role of an Amazon S3 integration
  - **Resource types (\*required):** [integrations\*](#list_continuum-resource-integrations)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdatePentest](https://docs.aws.amazon.com/continuum/latest/APIReference/API_UpdatePentest.html)  **
  - **Description:** Grants permission to update a penetration test
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdatePentestDiscoveredDomains](https://docs.aws.amazon.com/continuum/latest/APIReference/API_UpdatePentestDiscoveredDomains.html)  **
  - **Description:** Grants permission to update the classification of domains discovered by a penetration test
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdatePentestFinding](https://docs.aws.amazon.com/continuum/latest/APIReference/API_UpdatePentestFinding.html)  **
  - **Description:** Grants permission to update a penetration test finding
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdatePentestIntegratedResources](https://docs.aws.amazon.com/continuum/latest/APIReference/API_UpdatePentestIntegratedResources.html)  **
  - **Description:** Grants permission to update the integrated resources of an environment
  - **Resource types (\*required):** [environments\*](#list_continuum-resource-environments) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [integrations\*](#list_continuum-resource-integrations) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdatePrivateConnectionCertificate](https://docs.aws.amazon.com/continuum/latest/APIReference/API_UpdatePrivateConnectionCertificate.html)  **
  - **Description:** Grants permission to update the certificate of a private connection
  - **Resource types (\*required):** [private-connections\*](#list_continuum-resource-private-connections)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateSupplyChainPolicy](https://docs.aws.amazon.com/continuum/latest/APIReference/API_UpdateSupplyChainPolicy.html)  **
  - **Description:** Grants permission to update a Supply Chain policy
  - **Resource types (\*required):** [supply-chain-policy\*](#list_continuum-resource-supply-chain-policy)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateSupplyChainPolicyException](https://docs.aws.amazon.com/continuum/latest/APIReference/API_UpdateSupplyChainPolicyException.html)  **
  - **Description:** Grants permission to update a Supply Chain policy exception
  - **Resource types (\*required):** [supply-chain-policy-exception\*](#list_continuum-resource-supply-chain-policy-exception)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateTargetDomain](https://docs.aws.amazon.com/continuum/latest/APIReference/API_UpdateTargetDomain.html)  **
  - **Description:** Grants permission to update a target domain
  - **Resource types (\*required):** [target-domain\*](#list_continuum-resource-target-domain)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [VerifyTargetDomain](https://docs.aws.amazon.com/continuum/latest/APIReference/API_VerifyTargetDomain.html)  **
  - **Description:** Grants permission to verify ownership of a target domain
  - **Resource types (\*required):** [target-domain\*](#list_continuum-resource-target-domain)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_)
  - **Access level:** Write



## Resource types defined by AWS Continuum
<a name="list_continuum-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [code-findings](https://docs.aws.amazon.com/continuum/latest/APIReference/code-findings.html)  | arn:${Partition}:continuum:${Region}:${Account}:environments/${EnvironmentId}/code-findings/${FindingId} |   | 
|  [code-issues](https://docs.aws.amazon.com/continuum/latest/APIReference/code-issues.html)  | arn:${Partition}:continuum:${Region}:${Account}:environments/${EnvironmentId}/code-issues/${IssueId} |   | 
|  [code-scans](https://docs.aws.amazon.com/continuum/latest/APIReference/code-scans.html)  | arn:${Partition}:continuum:${Region}:${Account}:environments/${EnvironmentId}/code-scans/${ScanRunId} |   | 
|  [collectors](https://docs.aws.amazon.com/continuum/latest/APIReference/collectors.html)  | arn:${Partition}:continuum:${Region}:${Account}:collectors/${CollectorId} | [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_) | 
|  [environments](https://docs.aws.amazon.com/continuum/latest/APIReference/environments.html)  | arn:${Partition}:continuum:${Region}:${Account}:environments/${EnvironmentId} | [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_) | 
|  [integrations](https://docs.aws.amazon.com/continuum/latest/APIReference/integrations.html)  | arn:${Partition}:continuum:${Region}:${Account}:integrations/${IntegrationId} | [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_) | 
|  [private-connections](https://docs.aws.amazon.com/continuum/latest/APIReference/integrations.html)  | arn:${Partition}:continuum:${Region}:${Account}:private-connections/${PrivateConnectionId} | [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_) | 
|  [supply-chain-managed-policy](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetSupplyChainManagedPolicy.html)  | arn:${Partition}:continuum:${Region}:${Account}:supply-chain-managed-policy/${ManagedPolicyId} |   | 
|  [supply-chain-policy](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetSupplyChainPolicy.html)  | arn:${Partition}:continuum:${Region}:${Account}:supply-chain-policy/${PolicyId} | [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_) | 
|  [supply-chain-policy-exception](https://docs.aws.amazon.com/continuum/latest/APIReference/API_GetSupplyChainPolicyException.html)  | arn:${Partition}:continuum:${Region}:${Account}:supply-chain-policy-exception/${PolicyExceptionId} | [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_) | 
|  [target-domain](https://docs.aws.amazon.com/continuum/latest/APIReference/API_BatchGetTargetDomains.html)  | arn:${Partition}:continuum:${Region}:${Account}:target-domain/${TargetDomainId} | [aws:ResourceTag/${TagKey}](#list_continuum-aws_ResourceTag___TagKey_) | 

## Condition keys for AWS Continuum
<a name="list_continuum-policy-keys"></a>

AWS Continuum defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [aws:RequestTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-requesttag)  | Filters access by a tag's key and value in a request | String | 
|   [aws:ResourceTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-resourcetag)  | Filters actions based on the presence of tag key-value pairs in the request | String | 
|   [aws:TagKeys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-tagkeys)  | Filters access by the tag keys in a request | ArrayOfString | 
|   [continuum:CollectorArn](https://docs.aws.amazon.com/continuum/latest/userguide/security-iam.html#condition-keys-CollectorArn)  | Filters access by the ARNs of the collectors in an AssociateCollector or DisassociateCollector request | ArrayOfARN | 
|   [continuum:EnvironmentArn](https://docs.aws.amazon.com/continuum/latest/userguide/security-iam.html#condition-keys-EnvironmentArn)  | Filters access by the ARN of the environment that requests access to the data of a collector | ARN | 
|   [continuum:RepositoryName](https://docs.aws.amazon.com/continuum/latest/userguide/security-iam.html#condition-keys-RepositoryName)  | Filters access by the repositories, as lowercase owner/repo values, that a CreateEnvironment or UpdateEnvironment request selects as sources | ArrayOfString | 
|   [continuum:S3BucketName](https://docs.aws.amazon.com/continuum/latest/userguide/security-iam.html#condition-keys-S3BucketName)  | Filters access by the name of the Amazon S3 bucket in a CreateIntegration request | String | 