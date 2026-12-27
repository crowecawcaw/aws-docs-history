

# Troubleshooting Well-Architected optimization

This section provides solutions to common issues you may encounter when setting up and using Well-Architected optimization.

## Profile shows `eligibleForScheduledGeneration: false`
<a name="optimization-ts-not-eligible"></a>

**Possible causes and solutions:**
+ **Missing application context:** At least one application context is required per profile. Navigate to **Profile Details**, choose the **Application context** tab, and add an application.
+ **No pillars selected:** Your profile must have at least one optimization pillar. Edit the profile and select one or more pillars.
+ **Access role trust policy not configured:** The access roles in your workload accounts must trust the execution role. Confirm that the execution role ARN format is correct. For more information, see [(Optional) Create access roles in your workload accounts](optimization-getting-started.md#optimization-access-roles).
+ **Execution role does not exist or lacks permissions:** Verify the execution role ARN in your profile details page exists in IAM and has a permissions policy allowing `sts:AssumeRole` on your access roles.
+ **No accounts configured:** Your aggregation configuration must include at least one account. Edit the profile and add accounts to monitor.

To identify the specific issue, call `GetAgentProfile` and check the `fieldErrors` map in the response.

## Cross-account role configuration errors
<a name="optimization-ts-trust-policy"></a>

**Possible causes and solutions:**
+ **Missing service-role/ path prefix:** If you created the execution role using the **Create new role** button in the WA optimization console, the role is placed under the `service-role/` path. Use `arn:aws:iam::{{111122223333}}:role/service-role/ExecutionRoleForWellArchitectedAgent`, not `arn:aws:iam::{{111122223333}}:role/ExecutionRoleForWellArchitectedAgent`. Confirm the exact ARN from your profile details page.
+ **Wrong account ID in trust policy:** The Principal ARN must reference the account where your WA optimization profile is created (the profile-owning account), not the workload account.
+ **Trust policy not applied to all accounts:** Each workload account in your aggregation configuration needs its own access role with the trust policy. Verify every account listed in your profile has a correctly configured access role.
+ **Execution role missing `sts:AssumeRole` permission:** The execution role in your profile account must have a permissions policy that allows `sts:AssumeRole` on your access roles. Verify the execution role's permissions policy includes an `sts:AssumeRole` action with the access role ARNs as resources. If you created the execution role through the WA optimization console, the permissions policy must specify an access role name (for example, `AccessRoleForWellArchitectedAgent`) and cannot use wildcard (`*`) resources.

## No recommendations after 24 hours
<a name="optimization-ts-no-recs"></a>

**Possible causes and solutions:**
+ **Profile not eligible:** Call `GetAgentProfile` and confirm `eligibleForScheduledGeneration` is `true`. If `false`, resolve the `fieldErrors` first.
+ **Missing application context:** At least one application context is required. Check the **Application context** tab in your profile details.
+ **Access role permissions insufficient:** Verify the [`WellArchitectedAgentResourceScanning`](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/WellArchitectedAgentResourceScanning.html) managed policy is attached to each access role.
+ **Recently created profile:** Scheduled recommendations can take up to 24 hours after profile setup is complete. If less than 24 hours have elapsed, wait for the next generation cycle.

## Monitored accounts return only Application-level recommendations (beta)
<a name="optimization-ts-support-plan"></a>

**Possible causes and solutions:**
+ **Member account below Business\+ support plan:** WA optimization requires an active AWS Support plan at Business\+ or higher in every account within the monitoring boundary. If a monitored account has only a Basic or Developer plan, WA optimization cannot call AWS Trusted Advisor APIs for that account and limits its recommendations to Application-level recommendations (beta). Check the support plan entitlement of each member (monitored) account in the profile, and upgrade any account that is below Business\+.

## `ServiceQuotaExceededException` during profile creation
<a name="optimization-ts-quota-exceeded"></a>

**Possible causes and solutions:**
+ **Maximum profiles reached:** You have reached the maximum number of optimization profiles for your support plan tier. For tier-specific limits, see [Well-Architected optimization quotas and limits](optimization-quotas.md). Delete an unused profile or upgrade your support plan tier.

## Access denied for a member account in an organization
<a name="optimization-ts-scp"></a>

If you have the correct IAM permissions but a service control policy (SCP) in AWS Organizations blocks WA optimization, the symptom depends on which actions the SCP omits. You might be unable to create a WA optimization profile, receive an access-denied error, or see empty applications when WA optimization generates recommendations.

**Possible causes and solutions:**
+ **SCP does not allow the WA optimization actions:** SCPs set the maximum available permissions for member accounts and don't grant access on their own. An SCP must allow the `wellarchitected:*` actions at every level between the member account and the organization root. Without these actions, you cannot create an optimization profile. From the management account, update the applicable SCP to allow the `wellarchitected:*` namespace.
+ **SCP does not allow the resource-scanning actions:** The access roles use the [`WellArchitectedAgentResourceScanning`](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/WellArchitectedAgentResourceScanning.html) managed policy so that WA optimization can view your resources. An SCP must allow those actions at every level between the member account and the organization root. If the SCP blocks them, you can create a profile, but recommendation generation returns empty applications because WA optimization cannot view your resources. From the management account, update the applicable SCP to allow those actions.
+ **You cannot edit the SCP:** You manage SCPs from the organization management account. If your account is a member account, contact your management-account administrator to update the policy.
+ **AWS Control Tower Region-deny control:** If your organization uses AWS Control Tower, you might need to add the `wellarchitected:*` actions as an exception to the Region-deny control. Repairing drift in AWS Control Tower can remove manual SCP edits.

## Error message `Caller is not authorized for organization`
<a name="optimization-ts-orgs-auth"></a>

**Possible causes and solutions:**
+  **You have enabled trusted access in the AWS Organizations API prior to enabling trusted access in WA optimization:** WA optimization requires that you first enable the [**Trusted access with AWS Organizations**](optimization-preferences.md#optimization-preferences-trusted-access) setting in WA optimization preferences. If you have enabled trusted access using the Organizations API first, you might receive this error. 
+  **Your account is not the management account:** Only the management account of the AWS Organization can take actions for AWS Organizations in WA optimization. Delegated administrators can only generate organization reports, not create or modify profiles. 