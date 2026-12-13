

# Troubleshooting AWS Organizations

If you encounter issues when working with AWS Organizations, consult the topics in this section.

## Troubleshooting general issues
<a name="orgs_troubleshoot_general"></a>

Use the information here to help you diagnose and fix access-denied or other common issues that you might encounter when working with AWS Organizations.

**Topics**
+ [I get an "access denied" message when I make a request to AWS Organizations](#troubleshoot_general_access-denied-service)
+ [I get an "access denied" message when I make a request with temporary security credentials](#troubleshoot_general_access-denied-temp-creds)
+ [I get an "access denied" message when I try to leave an organization as a member account or remove a member account as the management account](#troubleshoot_general_error-leaving-org)
+ [I get a `ConstraintViolationException` error for a project account](#troubleshoot_general_project-account-constraint-violation)
+ [I get a "quota exceeded" message when I try to add an account to my organization](#troubleshoot_general_error-adding-account)
+ [I get a "this operation requires a wait period" message while adding or removing accounts](#troubleshoot_general_error-wait-req)
+ [I get an "organization is still initializing" message when I try to add an account to my organization](#troubleshoot_general_error-still-init)
+ [I get an "Invitations are disabled" message when I try to invite an account to my organization.](#troubleshoot_general_error-changing-feature-set)
+ [Changes that I make aren't always immediately visible](#troubleshoot_general_eventual-consistency)
+ [I get a “Complete sign-up” message when I try to access an account that is already a part of an organization](#troubleshoot_general_complete-signup)
+ [I don't see default security controls after creating my organization](#troubleshoot_general_scp-not-enabled-on-org-creation)
+ [Troubleshooting one-time passcode (OTP) verification for invitations](#troubleshoot_general_otp-verification)

### I get an "access denied" message when I make a request to AWS Organizations
<a name="troubleshoot_general_access-denied-service"></a>
+ Verify that you have permissions to call the action and resource that you have requested. An administrator must grant permissions by attaching an IAM policy to your user, group, or role. If the policy statements that grant those permissions include any conditions, such as time-of-day or IP address restrictions, you also must meet those requirements when you send the request. For information about viewing or modifying policies for a user, group, or role, see [Working with Policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage.html) in the *IAM User Guide*.
+ If you are signing API requests manually (without using the [AWS SDKs](http://aws.amazon.com/tools/)), verify that you have correctly [signed the request](https://docs.aws.amazon.com/general/latest/gr/signing_aws_api_requests.html).

### I get an "access denied" message when I make a request with temporary security credentials
<a name="troubleshoot_general_access-denied-temp-creds"></a>
+ Verify that the user or role that you are using to make the request has the correct permissions. Permissions for temporary security credentials are derived from an user or role, so the permissions are limited to those granted to the user or role. For more information about how permissions for temporary security credentials are determined, see [Controlling Permissions for Temporary Security Credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_control-access.html) in the *IAM User Guide*.
+ Verify that your requests are being signed correctly and that the request is well formed. For details, see the [toolkit](http://aws.amazon.com/tools/) documentation for your chosen SDK or [Using Temporary Security Credentials to Request Access to AWS Resources](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_use-resources.html) in the *IAM User Guide*.
+ Verify that your temporary security credentials haven't expired. For more information, see [Requesting Temporary Security Credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_request.html) in the *IAM User Guide*. 

### I get an "access denied" message when I try to leave an organization as a member account or remove a member account as the management account
<a name="troubleshoot_general_error-leaving-org"></a>
+ You can remove a member account only after you enable IAM user access to billing in the member account. For more information, see [Activating Access to the Billing and Cost Management Console](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/grantaccess.html#ControllingAccessWebsite-Activate) in the *AWS Billing User Guide*.
+ You can remove an account from your organization only if the account has the information required for it to operate as a standalone account. When you create an account in an organization using the AWS Organizations console, API, or AWS CLI commands, that information isn't automatically collected. For an account that you want to make standalone, you must accept the AWS Customer Agreement, choose a support plan, provide and verify the required contact information, and provide a current payment method. AWS uses the payment method to charge for any billable (not AWS Free Tier) AWS activity that occurs while the account isn't attached to an organization. For more information, see [Leaving an organization from a member account with AWS Organizations](orgs_manage_accounts_leave-as-member.md).

### I get a `ConstraintViolationException` error for a project account
<a name="troubleshoot_general_project-account-constraint-violation"></a>

This error occurs when the account is a project account, which you created as a project in AWS Settings. An AWS Builder ID owns each project account instead of a root user email address. As a result, you can't remove a project account from its organization, and it can't leave or be transferred to another organization. To stop using a project account, close it from the management account. For more information about closing a member account, see [Closing a member account in an organization with AWS Organizations](orgs_manage_accounts_close.md). For more information about project accounts, see [Project accounts after you activate advanced features](https://docs.aws.amazon.com/accounts/latest/reference/activate-advanced-features.html#activate-advanced-features-project-accounts) in the *AWS Account Management Reference Guide*.

### I get a "quota exceeded" message when I try to add an account to my organization
<a name="troubleshoot_general_error-adding-account"></a>

There is a maximum number of accounts that you can have in an organization. Deleted or closed accounts continue to count against this quota.

An invitation to join counts against the maximum number of accounts in your organization. The count is returned if the invited account declines, the management account cancels the invitation, or the invitation expires.
+ Before you close or delete an AWS account, [remove it from your organization](orgs_manage_accounts_remove.md) so that it doesn't continue to count against your quota.
+ See [Maximum and minimum values](orgs_reference_limits.md#min-max-values) for information about how to request a quota increase.

### I get a "this operation requires a wait period" message while adding or removing accounts
<a name="troubleshoot_general_error-wait-req"></a>

Some actions require a wait period due to account quotas. For example, you can't immediately remove newly created accounts. Try the action again in a few days.

For issues with adding accounts, see the quota [Default maximum number of accounts](orgs_reference_limits.md#default-maximum-number-of-accounts). For issues with removing accounts, see the quota [Number of accounts you can close within a 30-day period](orgs_reference_limits.md#number-of-accounts-you-can-close).

### I get an "organization is still initializing" message when I try to add an account to my organization
<a name="troubleshoot_general_error-still-init"></a>

If you receive this error and it's been over an hour since you created the organization, contact [AWS Support](https://console.aws.amazon.com/support/home#/).

### I get an "Invitations are disabled" message when I try to invite an account to my organization.
<a name="troubleshoot_general_error-changing-feature-set"></a>

This happens when you [enable all features in your organization](orgs_manage_org_support-all-features.md). This operation can take some time and requires that all member accounts respond. Until the operation is completed, you can't invite new accounts to join the organization.

### Changes that I make aren't always immediately visible
<a name="troubleshoot_general_eventual-consistency"></a>

As a service that is accessed through computers in data centers around the world, AWS Organizations uses a distributed computing model called [eventual consistency](https://wikipedia.org/wiki/Eventual_consistency). Any change that you make in AWS Organizations takes time to become visible from all possible endpoints. Some of the delay results from the time it takes to send the data from server to server or from replication zone to replication zone. AWS Organizations also uses caching to improve performance, but in some cases this can add time. The change might not be visible until the previously cached data times out.

Design your global applications to account for these potential delays and ensure that they work as expected, even when a change made in one location isn't instantly visible at another.

For more information about how some other AWS services are affected by this, consult the following resources:
+ [Managing Data Consistency](https://docs.aws.amazon.com/redshift/latest/dg/managing-data-consistency.html) in the *Amazon Redshift Database Developer Guide*
+ [Amazon S3 Data Consistency Model](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Introduction.html#ConsistencyModel) in the *Amazon Simple Storage Service User Guide*
+ [Ensuring Consistency When Using Amazon S3 and Amazon Elastic MapReduce for ETL Workflows](https://aws.amazon.com/blogs/big-data/ensuring-consistency-when-using-amazon-s3-and-amazon-elastic-mapreduce-for-etl-workflows/) in the AWS Big Data Blog
+ [EC2 Eventual Consistency](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/query-api-troubleshooting.html#eventual-consistency) in the *Amazon EC2 API Reference*.

### I get a “Complete sign-up” message when I try to access an account that is already a part of an organization
<a name="troubleshoot_general_complete-signup"></a>
+ It may take up to 48 hours for the member account to inherit the management account’s billing details.
+ If the issue persists after 48 hours, you can open a support case to the Account and Billing support team. For more information, see [Creating a support case](https://docs.aws.amazon.com/awssupport/latest/user/case-management.html#creating-a-support-case).

### I don't see default security controls after creating my organization
<a name="troubleshoot_general_scp-not-enabled-on-org-creation"></a>

When you create an organization through the AWS Organizations console, AWS Organizations automatically enables service control policies (SCPs) and attaches a default SCP to the root. This default SCP denies the `organizations:LeaveOrganization` and `account:CloseAccount` actions. In rare cases, an intermittent error might prevent this automatic process from completing.

If you don't see the default SCP attached to your organization root, for instructions on how to manually configure the recommended security controls, see [Default security controls in AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_security_default_controls.html).

### Troubleshooting one-time passcode (OTP) verification for invitations
<a name="troubleshoot_general_otp-verification"></a>

Accepting some invitations to join an organization requires verification with a one-time passcode (OTP). When verification is required, AWS sends an OTP to the primary email address of the invited account. You must enter that OTP to accept the invitation.

#### I didn't receive an OTP
<a name="troubleshoot_general_otp-no-passcode"></a>

Check the inbox for the primary email address of the invited account, including the spam or junk folder. If your organization uses email filtering, confirm that it doesn't block or delay email from AWS. If you still don't find the OTP, choose **Resend** on the invitation page, or call `ResendOneTimePasscode`. Also confirm that the primary email address on the account is current and that someone monitors it.

#### My OTP expired
<a name="troubleshoot_general_otp-expired"></a>

Each OTP is valid for 15 minutes. To get a new OTP, choose **Resend** on the invitation page, or call `ResendOneTimePasscode`.

#### My OTP was rejected
<a name="troubleshoot_general_otp-rejected"></a>

When you request a new OTP, the previous OTP is no longer valid. Make sure that you enter the most recent OTP within 15 minutes of receiving it. If the OTP still doesn't work, request a new one.

#### I can't request another OTP
<a name="troubleshoot_general_otp-cant-request"></a>

You can request a new OTP up to three times for each invitation. After that, the management account of the inviting organization must cancel the invitation and send a new one. The new invitation resets the number of OTPs you can request.

You also can't request an OTP if the invitation was already accepted, declined, or canceled, or if it expired. Invitations expire after 15 days. In these cases, ask the management account of the inviting organization to send a new invitation.

#### The primary email address on the account is out of date
<a name="troubleshoot_general_otp-email-out-of-date"></a>

Update the primary email address of the invited account first. Then ask the management account of the inviting organization to cancel the original invitation and send a new one. AWS sends the OTP for the new invitation to the updated address. For more information, see [Updating the root user email address for a member account with AWS Organizations](orgs_manage_accounts_update_primary_email.md).

#### My team shares the mailbox for the primary email address, and the OTP doesn't work
<a name="troubleshoot_general_otp-shared-mailbox"></a>

If several people can see the mailbox, someone might have requested a new OTP, which replaces the earlier one. Agree on one person to request and enter the OTP.

#### I sign in through IAM Identity Center and don't have access to the primary email address
<a name="troubleshoot_general_otp-identity-center"></a>

AWS always sends the OTP to the primary email address of the invited account, regardless of how you sign in. Work with the person who manages that mailbox. If your team doesn't monitor the address, you can update it to one that your team monitors.

#### My `AcceptHandshake` call from the AWS CLI or an AWS SDK fails
<a name="troubleshoot_general_otp-accepthandshake-fails"></a>

When accepting an invitation requires verification, `AcceptHandshake` requires the `OneTimePasscode` parameter. Update to the latest version of the AWS CLI or AWS SDK, and include the OTP in your request. For more information, see [AcceptHandshake](https://docs.aws.amazon.com/organizations/latest/APIReference/API_AcceptHandshake.html) in the *AWS Organizations API Reference*.

#### My automated account migration fails
<a name="troubleshoot_general_otp-automation-fails"></a>

If your workflow accepts invitations with `AcceptHandshake`, update it to include the `OneTimePasscode` parameter when accepting an invitation requires verification. Your workflow needs a step that retrieves the OTP from the primary email address of the invited account, such as a monitored team mailbox.

#### A partner manages our migration, but we own the primary email address
<a name="troubleshoot_general_otp-partner-migration"></a>

AWS sends the OTP to the primary email address of the invited account. Either share the OTP with your partner, or accept the invitation yourself.

#### I received an OTP or invitation that I didn't expect
<a name="troubleshoot_general_otp-unexpected"></a>

Don't share the OTP with anyone, and don't accept the invitation. If you think someone is trying to access your account without permission, contact [AWS Support](https://console.aws.amazon.com/support/home#/).