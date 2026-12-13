

# Macie administrator and member account relationships

If you centrally manage multiple Amazon Macie accounts as an organization, the Macie administrator has access to Amazon Simple Storage Service (Amazon S3) inventory data, policy findings, and certain Macie settings and resources for associated member accounts. The administrator can also enable automated sensitive data discovery and run sensitive data discovery jobs to detect sensitive data in S3 buckets that member accounts own. Support for specific tasks varies based on whether a Macie administrator account is associated with a member account through AWS Organizations or by invitation.

The following table provides details about the relationship between Macie administrator and member accounts. It indicates the default permissions for each type of account. To further restrict access to Macie features and operations, you can use custom [AWS Identity and Access Management (IAM) policies](security-iam.md).

In the table:
+ **Self** indicates that the account can't perform the task for any associated accounts.
+ **Any** indicates that the account can perform the task for an individual associated account.
+ **All** indicates that the account can perform the task and the task applies to all associated accounts.

A dash (–) indicates that the account can’t perform the task.


<table>
<tbody>
  <tr><th rowspan="2"><b>Task</b></th><th colspan="2"><b>Through AWS Organizations</b></th><th colspan="2"><b>By invitation</b></th></tr>
  <tr><th><b>Administrator</b></th><th><b>Member</b></th><th><b>Administrator</b></th><th><b>Member</b></th></tr>
  <tr><td>Enable Macie</td><td>Any</td><td>–</td><td>Self</td><td>Self</td></tr>
  <tr><td>Review the organization's account inventory <sup><a href="#accounts-mgmt-relationships-note-inventory">1</a></sup></td><td>All</td><td>–</td><td>All</td><td>–</td></tr>
  <tr><td>Add a member account</td><td>Any</td><td>–</td><td>Any</td><td>–</td></tr>
  <tr><td>Review statistics and metadata for S3 buckets</td><td>All</td><td>Self</td><td>All</td><td>Self</td></tr>
  <tr><td>Review policy findings</td><td>All</td><td>Self</td><td>All</td><td>Self</td></tr>
  <tr><td>Suppress (archive) policy findings <sup><a href="#accounts-mgmt-relationships-note-suppress-policy">2</a></sup></td><td>All</td><td>–</td><td>All</td><td>–</td></tr>
  <tr><td>Publish policy findings <sup><a href="#accounts-mgmt-relationships-note-publish-policy">3</a></sup></td><td>Self</td><td>Self</td><td>Self</td><td>Self</td></tr>
  <tr><td>Configure a repository for sensitive data discovery results <sup><a href="#accounts-mgmt-relationships-note-sddr">4</a></sup></td><td>Self</td><td>Self</td><td>Self</td><td>Self</td></tr>
  <tr><td>Create and use allow lists</td><td>Self</td><td>Self</td><td>Self</td><td>Self</td></tr>
  <tr><td>Create and use custom data identifiers</td><td>Self</td><td>Self</td><td>Self</td><td>Self</td></tr>
  <tr><td>Configure automated sensitive data discovery settings</td><td>All</td><td>–</td><td>All</td><td>–</td></tr>
  <tr><td>Enable or disable automated sensitive data discovery</td><td>Any</td><td>–</td><td>Any</td><td>–</td></tr>
  <tr><td>Review automated sensitive data discovery statistics, data, and results <sup><a href="#accounts-mgmt-relationships-note-asdd-sdfs">5</a></sup></td><td>All</td><td>Self</td><td>All</td><td>Self</td></tr>
  <tr><td>Create and run sensitive data discovery jobs <sup><a href="#accounts-mgmt-relationships-note-jobs">6</a></sup></td><td>Any</td><td>Self</td><td>Any</td><td>Self</td></tr>
  <tr><td>Review the details of sensitive data discovery jobs <sup><a href="#accounts-mgmt-relationships-note-job-details">7</a></sup></td><td>Self</td><td>Self</td><td>Self</td><td>Self</td></tr>
  <tr><td>Review sensitive data findings <sup><a href="#accounts-mgmt-relationships-note-jobs-sdfs">8</a></sup></td><td>Self</td><td>Self</td><td>Self</td><td>Self</td></tr>
  <tr><td>Suppress (archive) sensitive data findings <sup><a href="#accounts-mgmt-relationships-note-jobs-sdfs">8</a></sup></td><td>Self</td><td>Self</td><td>Self</td><td>Self</td></tr>
  <tr><td>Publish sensitive data findings <sup><a href="#accounts-mgmt-relationships-note-jobs-sdfs">8</a></sup></td><td>Self</td><td>Self</td><td>Self</td><td>Self</td></tr>
  <tr><td>Configure Macie to retrieve sensitive data samples for findings</td><td>Self</td><td>Self</td><td>Self</td><td>Self</td></tr>
  <tr><td>Retrieve sensitive data samples for findings <sup><a href="#accounts-mgmt-relationships-note-sdsamples">9</a></sup></td><td>Self</td><td>Self</td><td>Self</td><td>Self</td></tr>
  <tr><td>Configure publication destinations for findings</td><td>Self</td><td>Self</td><td>Self</td><td>Self</td></tr>
  <tr><td>Set the publication frequency for findings</td><td>All</td><td>Self</td><td>All</td><td>Self</td></tr>
  <tr><td>Create sample findings</td><td>Self</td><td>Self</td><td>Self</td><td>Self</td></tr>
  <tr><td>Review account quotas and estimated usage costs</td><td>All</td><td>Self</td><td>All</td><td>Self</td></tr>
  <tr><td>Suspend Macie <sup><a href="#accounts-mgmt-relationships-note-suspend">10</a></sup></td><td>Any</td><td>–</td><td>Any</td><td>Self</td></tr>
  <tr><td>Disable Macie <sup><a href="#accounts-mgmt-relationships-note-disable">11</a></sup></td><td>Self</td><td>Self</td><td>Self</td><td>Self</td></tr>
  <tr><td>Remove (disassociate) a member account</td><td>Any</td><td>–</td><td>Any</td><td>–</td></tr>
  <tr><td>Disassociate from an administrator account</td><td>–</td><td>–</td><td>–</td><td>Self</td></tr>
  <tr><td>Delete an association with another account <sup><a href="#accounts-mgmt-relationships-note-delete">12</a></sup></td><td>Any</td><td>–</td><td>Any</td><td>Self</td></tr>
</tbody>
</table>


1. <a name="accounts-mgmt-relationships-note-inventory"></a>The administrator for an organization in AWS Organizations can review all accounts in the organization, including accounts that haven’t enabled Macie. The administrator for an invitation-based organization can review only those accounts that they add to their inventory.

1. <a name="accounts-mgmt-relationships-note-suppress-policy"></a>Only an administrator can suppress policy findings. If an administrator creates a suppression rule, Macie applies the rule to policy findings for all accounts in the organization unless the rule is configured to exclude specific accounts. If a member creates a suppression rule, Macie doesn’t apply the rule to policy findings for the member’s account.

1. <a name="accounts-mgmt-relationships-note-publish-policy"></a>Only the account that owns an affected resource can publish policy findings for the resource to AWS Security Hub CSPM. Both administrator and member accounts automatically publish policy findings for an affected resource to Amazon EventBridge.

1. <a name="accounts-mgmt-relationships-note-sddr"></a>If an administrator enables automated sensitive data discovery or configures a job to analyze objects in S3 buckets that a member account owns, Macie stores the sensitive data discovery results in the repository for the administrator account.

1. <a name="accounts-mgmt-relationships-note-asdd-sdfs"></a>Only an administrator can access sensitive data findings that automated sensitive data discovery produces. Both an administrator and a member can review other types of data that automated sensitive data discovery produces for the member's account.

1. <a name="accounts-mgmt-relationships-note-jobs"></a>A member can configure a job to analyze objects only in S3 buckets that their account owns. An administrator can configure a job to analyze objects in buckets that their account owns or a member account owns. For information about how quotas are applied and costs are calculated for multiple-account jobs, see [Understanding estimated usage costs](account-mgmt-costs-calculations.md).

1. <a name="accounts-mgmt-relationships-note-job-details"></a>Only the account that creates a job can access the job's details. This includes job-related details in the S3 bucket inventory.

1. <a name="accounts-mgmt-relationships-note-jobs-sdfs"></a>Only the account that creates a job can access, suppress, or publish sensitive data findings that the job produces. Only an administrator can access, suppress, or publish sensitive data findings that automated sensitive data discovery produces.

1. <a name="accounts-mgmt-relationships-note-sdsamples"></a>If a sensitive data finding applies to an S3 object that a member account owns, the administrator might be able to retrieve samples of sensitive data reported by the finding. This depends on the source of the finding, and configuration settings and resources in the administrator account and the member account. For more information, see [Configuration options for retrieving sensitive data samples](findings-retrieve-sd-options.md).

1. <a name="accounts-mgmt-relationships-note-suspend"></a>For an administrator to suspend Macie for their own account, the administrator must first disassociate their account from all member accounts.

1. <a name="accounts-mgmt-relationships-note-disable"></a>For an administrator to disable Macie for their own account, the administrator must first disassociate their account from all member accounts, and delete the associations between their account and all of those accounts. The administrator for an organization in AWS Organizations can do this by working with the organization's management account to designate a different account as the administrator account.

   For a member of an AWS Organizations organization to disable Macie, the administrator must first disassociate the member's account from their administrator account. In an invitation-based organization, the member can disassociate their account from its administrator account, and then disable Macie.

1. <a name="accounts-mgmt-relationships-note-delete"></a>The administrator for an organization in AWS Organizations can delete an association with a member account after they disassociate the account from their administrator account. The account continues to appear in the administrator's account inventory, but its status indicates that it's not a member account. In an invitation-based organization, an administrator and a member can delete an association with another account after they disassociate their account from the other account. The other account then stops appearing in their account inventory.