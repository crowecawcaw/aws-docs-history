

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Document history for AWS Ops Agent for FinOps

The following table describes the documentation releases for AWS Ops Agent for FinOps.


| Change | Description | Date | 
| --- | --- | --- | 
| AI cost budgets | Added investigating AI cost budgets, including budgets that track spend per user. For more information, see [Investigating AI cost budgets](ai-cost-budget-investigation.md). | December 11, 2026 | 
| Budget alert automations | Added event-based automations that investigate AWS Budgets alerts when they arrive, for account-scoped and organization-wide agents. For more information, see [Investigate budget alerts automatically](budget-investigation.md#budget-investigation-automated). | December 8, 2026 | 
| Renamed to AWS Ops Agent for FinOps and AWS Ops Agent integration | AWS FinOps Agent is now AWS Ops Agent for FinOps, the FinOps specialist in AWS Ops Agent. Added [Adding the FinOps specialist to AWS Ops Agent](connecting-to-ops-agent.md) and [Permissions for AWS Ops Agent](setting-up.md#setting-up-ops-agent-permissions). Resource names such as managed policies, the service-linked role, and the finops-agent action prefix don't change. | December 2, 2026 | 
| [AWS managed policy updates](security-iam-awsmanpol.md#security-iam-awsmanpol-updates) – New policy versions | Documented new versions of FinOpsAgentAgentPolicy and AWSFinOpsAgentServiceRolePolicy. The agent policy update adds data and resource-read permissions and Data Hub query permissions for account-scoped agents. The service-linked role policy update adds Data Hub query permissions and allows the AWS Organizations ListDelegatedAdministrators action only when a request specifies finops-agent.amazonaws.com. | November 19, 2026 | 
| Organization-wide access and Data Hub | Added [organization-wide access with a delegated administrator](setting-up-organization-access.md), the AWSServiceRoleForFinOpsAgent [service-linked role](using-service-linked-roles.md) and AWSFinOpsAgentServiceRolePolicy managed policy, and the Data Hub option for resource-level cost attribution. Updated the agent policy to the current FinOpsAgentAgentPolicy. | November 19, 2026 | 
| Documentation updates | Updated setup and identity guidance for Cost Optimization Hub, Slack and Jira integrations, and IAM access. | August 18, 2026 | 
| Public preview | This is the initial preview release of AWS Ops Agent for FinOps (preview). | June 9, 2026 | 