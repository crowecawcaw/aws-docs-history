

# Enabling Security Hub

 You can enable Security Hub for any AWS account. This section of the documentation describes all the steps required to enable Security Hub for an AWS Organization, or a standalone account. 

**Important**  
When you enable AWS Security Hub, Security Hub uses the data available to it (including findings, configuration data, software inventory, and other data from your AWS environment) to power the capabilities you turn on. As we enhance existing capabilities or add new ones, Security Hub may draw on additional data already within its reach to deliver a better experience, such as more accurately assessing the real-world impact of exposures in your environment, at no additional cost. You can manage your integrations and enabled capabilities at any time. See the [Security Hub documentation](securityhub-v2-data-use.md) for details, or reach out to your AWS account team or AWS Support with any questions.

## Enable Security Hub for an AWS Organization
<a name="securityhub-v2-enable-management-account"></a>

This section includes three steps: 
+  In **Step 1**, the AWS organization management account designates a delegated administrator for their AWS Organization, creates the delegated administrator policy, and optionally enables Security Hub for their own account. 
+  In **Step 2**, the delegated administrator for the organization enables Security Hub for their own account. 
+  In **Step 3**, the delegated administrator for the organization configures all member accounts in the organization, for Security Hub and other supported security services. 

### Step 1. Delegating an administrator account and optionally enabling Security Hub in the AWS organization management account
<a name="step-1"></a>

**Note**  
 Complete this step in one Region of the organization management account. 

 When assigning the delegated administrator account for Security Hub, the account you can choose for your delegated administrator depends on how you have configured a delegated administrator for Security Hub CSPM. If you have configured a delegated administrator for Security Hub CSPM, and that account is not the organization management account, then that account is automatically set as the Security Hub delegated administrator and a different account cannot be chosen. If the delegated administrator account for Security Hub CSPM is set as the organization management account or is not set at all, you can choose which account to assign as your Security Hub delegated administrator account, except for the organization management account. 

 For information about designating a delegated administrator in Security Hub, see [Designating a delegated administrator account in Security Hub](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-v2-set-da.html). For information about creating the delegated administrator policy in Security Hub, see [Creating the delegated administrator policy in Security Hub](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-v2-policy-statement.html). 

**To designate an administrator for Security Hub**

1.  Sign in to your AWS account with your AWS organization management account credentials. Open the Security Hub console at [https://console.aws.amazon.com/securityhub/v2/home](https://console.aws.amazon.com/securityhub/v2/home). 

1.  From the Security Hub homepage, choose **Security Hub**, and then choose **Get started**. 

1.  In the **Delegated administrator** section, choose an administrator account based on the provided options. As a best practice, use the same delegated administrator across security services for consistent governance. 

1.  Choose the **Trusted access** checkbox. Choosing this option grants your delegated administrator account the ability to configure certain capabilities, such as GuardDuty Malware Protection, on member accounts. If you uncheck this option, Security Hub cannot enable these features on your behalf and you must enable them directly through the service that the feature is associated with. 

1.  (Optional) For **Account enablement**, select the box to enable Security Hub for your AWS account. 

1.  For **Delegated administrator policy**, choose one of the following options to add the policy statement. 

   1.  (Option 1) Choose **Update this for me**. Select the box under the policy statement to confirm that Security Hub automatically creates a delegation policy granting all required permission to the delegated administrator. 

   1.  (Option 2) Choose **I want to attach this manually**. Choose **Copy and attach**. In the AWS Organizations console, under **Delegated administrator for AWS Organizations**, choose **Delegate**, and paste the resource policy in the delegation policy editor. Choose **Create Policy**. Open the tab where you are in the Security Hub console. 

1.  Choose **Configure**. 

### Step 2. Enable Security Hub in the delegated administrator account
<a name="step-2"></a>

 The delegated administrator account completes this step. After the AWS Organization management account designates a delegated administrator for their organization, the delegated administrator must enable Security Hub for their own account before enabling for the entire AWS Organization. 

**To enable Security Hub in the delegated administrator account**

1.  Sign in to your AWS account with your delegated administrator credentials. Open the Security Hub console at [https://console.aws.amazon.com/securityhub/v2/home](https://console.aws.amazon.com/securityhub/v2/home). 

1.  From the Security Hub homepage, choose **Get started**. 

1.  On the **Enable Security Hub** page, review what Security Hub includes. Security Hub is available at no extra charge. This procedure enables Security Hub without the Essentials plan, in the current Region only. 

    To aggregate exposure findings, resources, and other Essentials plan data from member accounts, the delegated administrator account needs the Essentials plan in each Region where it aggregates them. In Step 3, include the delegated administrator account in a configuration that selects **Essentials plan**. 

1.  (Optional) For **Resource tags**, add tags as key-value pairs. 

1.  Choose **Enable Security Hub** to finish enabling Security Hub. 

1.  (Recommended) from the popup choose **Configure my organization** and proceed to Step 3. 

### Step 3. Create a policy that enables Security Hub in all member accounts
<a name="step-3"></a>

 After enabling Security Hub in the delegated administrator account for an organization you need to create a policy that defines which services and capabilities are enabled in the organization member accounts. For more information, see [Enabling a configuration for Security Hub](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-v2-da-policy.html#securityhub-v2-configuration-enable-policy). 

**Important**  
 If accounts in your organization already use the Security Hub Essentials plan, a policy that enables Security Hub without the Essentials plan can disable the Essentials plan for them. Before you enable Security Hub without the Essentials plan in more accounts, set the Essentials plan in your existing Security Hub policies. For more information, see [Keeping the Essentials plan when you enable Security Hub in more accounts](securityhub-v2-da-policy.md#securityhub-v2-keep-essentials). 

 After you enable Security Hub, the following resources are created in your account: 
+  A service-linked role called [AWSServiceRoleForSecurityHubV2](https://docs.aws.amazon.com/securityhub/latest/userguide/security-iam-awsmanpol.html#security-iam-awsmanpol-awssecurityhubv2servicerolepolicy). 
+  Service-linked configuration recorders. See [Service-linked recorder](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-v2-concepts.html#concept-slcr) in the Security Hub concepts documentation for more details. 
+  A service-linked analyzer. See [Service-linked analyzer](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-v2-concepts.html#concept-sla) in the Security Hub concepts documentation for more details. 

 Without the Essentials plan, Security Hub creates only one service-linked configuration recorder in each Region, which it uses for account coverage. It creates the other service-linked configuration recorders and the service-linked analyzer when the Essentials plan is enabled. 

## Enable Security Hub in a standalone account
<a name="securityhub-v2-enable-standalone-account"></a>

 This procedure describes how to enable Security Hub in a standalone account. A standalone account is an AWS account that has not enabled AWS organizations. 

**To enable Security Hub in a standalone account**

1.  Sign in to your AWS account with your account credentials. Open the Security Hub console at [https://console.aws.amazon.com/securityhub/v2/home](https://console.aws.amazon.com/securityhub/v2/home). 

1.  From the Security Hub homepage, choose **Get started**. 

1.  On the **Select capabilities** page, configure the following settings: 

   1.  In the **Security Hub** section, **Enable Security Hub** is selected, and you can't clear it. Security Hub is available at no extra charge. It includes the console and dashboard, findings in OCSF format, automation rules, Jira Cloud and ServiceNow integrations, cross-Region aggregation, and centralized management. 

   1.  (Optional) In the **Capabilities** section, select the capabilities to add. Each capability that you select gets its own step. To enable only Security Hub, don't select any. 
      + **Essentials plan** – Enables the Security Hub Essentials plan, which Security Hub bills with per-resource pricing. It includes posture management and vulnerability management, so those capabilities are selected and you can't clear them.
      + **Posture management** – Security Hub CSPM standards and controls, billed by Security Hub CSPM.
      + **Vulnerability management** – Amazon Inspector scanning, billed by Amazon Inspector.
      + **Threat detection** – Amazon GuardDuty protection plans, billed by GuardDuty. With the Essentials plan, Security Hub bills it through the threat analytics plan.

       If you select **Essentials plan**, Security Hub uses the Essentials plan in the Regions that you choose. Otherwise, it uses Security Hub without the Essentials plan. Posture management uses the default Security Hub CSPM security standards. You can change them after you enable Security Hub. 

   1.  In the **Regions** section, choose **Enable in all Regions** or **Enable specific Regions**. If you choose **Enable specific Regions**, choose the Regions, and include the current Region. 

   1.  (Optional) For **Resource tags**, add tags as key-value pairs. The tags apply only to Security Hub and Security Hub CSPM, when they're enabled. Then, choose **Next**. 

1.  (Optional) On the **Customize Security Hub** page, for **Home Region**, choose the current Region or **No home Region**. Then, choose **Next**. 

1.  If you selected **Essentials plan**, choose the security management features on the **Customize Essentials plan** page. Network reachability scanning is included in the plan. You can turn it off on its own, because it sends traffic to your endpoints. Then, choose **Next**. 

1.  If you selected **Essentials plan** or **Vulnerability management**, choose the scan targets on the **Configure vulnerability management** page. Then, choose **Next**. 

1.  If you selected **Threat detection**, choose the protection plans on the **Configure threat detection** page. Then, choose **Next**. 

1.  On the **Review and enable** page, review your settings. To change the settings for a step, choose **Edit** for that step. Then, choose **Enable capabilities**. 

 After you enable Security Hub, the following resources are created in each account where you enabled the service: 
+  A service-linked role called [AWSServiceRoleForSecurityHubV2](https://docs.aws.amazon.com/securityhub/latest/userguide/security-iam-awsmanpol.html#security-iam-awsmanpol-awssecurityhubv2servicerolepolicy). 
+  Service-linked configuration recorders. See [Service-linked recorder](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-v2-concepts.html#concept-slcr) in the Security Hub concepts documentation for more details. 
+  A service-linked analyzer. See [Service-linked analyzer](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-v2-concepts.html#concept-sla) in the Security Hub concepts documentation for more details. 

 Without the Essentials plan, Security Hub creates only one service-linked configuration recorder in each Region, which it uses for account coverage. It creates the other service-linked configuration recorders and the service-linked analyzer when the Essentials plan is enabled. 