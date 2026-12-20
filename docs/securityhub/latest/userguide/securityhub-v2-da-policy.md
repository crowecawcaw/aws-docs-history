

# Managing configuration of member accounts in an AWS Organization

 The delegated administrator for an AWS Organization can configure security capabilities across member accounts and Regions. You can currently control configuration for AWS Security Hub, AWS Security Hub CSPM, Amazon Inspector, and Amazon GuardDuty. 

## Security Hub configuration catalog
<a name="securityhub-v2-configuration-catalog"></a>

 The configuration catalog of Security Hub offers multiple options to help configure your AWS Organization accounts for the security capabilities provided by Security Hub. 

 The following table lists the options in the Security Hub configuration catalog. To view the steps for a configuration, choose its name, and then expand its section. 


**Security Hub configuration catalog options**  

| Configuration | Type | Description | 
| --- | --- | --- | 
| [Security Hub](#securityhub-v2-configuration-enable-policy) | Policy | This is the recommended configuration to deploy for Security Hub.<br />It enables Security Hub at no extra charge. You can also add the optional Security Hub Essentials plan, and capabilities such as posture management, threat detection, and vulnerability management. | 
| [Threat analytics from Amazon GuardDuty](#securityhub-v2-configuration-enable-guardduty) | Policy | Turn on selected Amazon GuardDuty capabilities to continuously monitor, analyze, and process AWS data sources and logs in your AWS environment. | 
| [Posture management from AWS Security Hub CSPM](#securityhub-v2-configuration-enable-cspm) | Policy | This configuration turns on Security Hub CSPM's standards and controls, which detect when your AWS accounts and resources deviate from security best practices. | 
| [Vulnerability management from Amazon Inspector](#securityhub-v2-configuration-enable-inspector) | Policy | This configuration turns on selected Amazon Inspector capabilities that automatically discover workloads, instances, container images, and other resources, and scans them for vulnerabilities and network exposure. | 

## Enabling configurations for member accounts
<a name="securityhub-v2-configuration-enable-overview"></a>

 You can create a configuration for your AWS Organization accounts from the configuration catalog. Before you create a configuration, you must create the delegated administrator policy in the AWS Organization management account. For information about creating the delegated administrator policy in Security Hub, see [Creating the delegated administrator policy in Security Hub](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-v2-policy-statement.html). 

**Note**  
 The delegated administrator account aggregates Essentials plan data from member accounts only in Regions where the Essentials plan is enabled for the delegated administrator account. This data includes exposure findings, resources, software and AI inventory, resource trends, and remediation plans. Without the Essentials plan, the delegated administrator account aggregates only findings from integrated AWS services, such as Amazon GuardDuty, Amazon Inspector, and Security Hub CSPM, even for member accounts that have the Essentials plan enabled. Member accounts without the Essentials plan contribute only these findings. Get started enables Security Hub for the delegated administrator account without the Essentials plan. To enable the Essentials plan for it, include the delegated administrator account in a configuration that selects **Essentials plan**. 

 When you create your first configuration, Security Hub automatically enables the required AWS Organizations policy types for your organization. 

 Each configuration starts from the **Configurations** page in the Security Hub console. To open this page, in the navigation pane, choose **Management**, and then choose **Configurations**. 

 We recommend that you use the Security Hub configuration to manage your organization's configuration. It includes configuration options for AWS Security Hub CSPM, Amazon Inspector, and Amazon GuardDuty, so you can manage all of these services from one configuration. To manage only one of these services, use the steps for that service's configuration. 

**Important**  
If you're enabling Security Hub for the first time, you must use the steps in [Enabling a configuration for Security Hub](#securityhub-v2-configuration-enable-policy).

To view the steps for a configuration, expand its section.

### Enabling a configuration for Security Hub
<a name="securityhub-v2-configuration-enable-policy"></a>

 This configuration enables Security Hub at no extra charge in the accounts and Regions that you choose. You can also add the optional Security Hub Essentials plan, and capabilities from Security Hub CSPM, Amazon Inspector, and Amazon GuardDuty. Each capability that you add gets its own step in the console. 

**To create a policy that enables member accounts**

1.  Sign in using your AWS account with your delegated administrator credentials. Open the Security Hub console at [https://console.aws.amazon.com/securityhub/v2/home](https://console.aws.amazon.com/securityhub/v2/home). 

1.  From the navigation pane, choose **Management**, and then choose **Configurations**. 

1.  From the **Configuration catalog**, for **Security Hub**, choose **Configure Security Hub**. 

1.  On the **Configure Security Hub** page, configure the following settings: 

   1.  For **Configuration action**, choose **Enable**. 

   1.  In the **Security Hub** section, keep **Enable Security Hub** selected. Security Hub is available at no extra charge. It includes the console and dashboard, findings in OCSF format, automation rules, Jira Cloud and ServiceNow integrations, cross-Region aggregation, and centralized management. 

   1.  (Optional) In the **Capabilities** section, select the capabilities to add. Each capability that you select gets its own step. To enable only Security Hub, don't select any. 
      + **Essentials plan** – Enables the Security Hub Essentials plan, which Security Hub bills with per-resource pricing. It includes posture management and vulnerability management, so those capabilities are selected and you can't clear them.
      + **Posture management** – Security Hub CSPM standards and controls, billed by Security Hub CSPM.
      + **Vulnerability management** – Amazon Inspector scanning, billed by Amazon Inspector.
      + **Threat detection** – Amazon GuardDuty protection plans, billed by GuardDuty. With the Essentials plan, Security Hub bills it through the threat analytics plan.

       If you select **Essentials plan**, the policy sets the Essentials plan for the accounts that it covers. Otherwise, it sets the **Security Hub** plan, and those accounts use Security Hub without the Essentials plan. 

   1.  For **Account selection**, choose one of the following options: 
      + **All organizational units and accounts** – Applies the configuration to your entire organization.
      + **Specific organizational units and accounts** – Use the search bar or organizational structure tree to select the organizational units and accounts where the policy applies.
      + **No organizational units or accounts** – Does not apply the configuration to any organizational unit or account.

       If you didn't select **Essentials plan**, the console checks the accounts under the targets that you select. If any of them use the Essentials plan today, the console warns you before you continue. To keep the Essentials plan for them, see [Keeping the Essentials plan when you enable Security Hub in more accounts](#securityhub-v2-keep-essentials). 

   1.  For **Region selection**, choose one of the following options: 
      + **Enable in all currently available Regions** – Optionally, select **Auto-enable new Regions**. Auto-enabling new Regions doesn't turn on threat analytics or posture management features in those Regions.
      + **Enable in some Regions** – For **Enabled Regions**, choose the Regions to enable.

   1.  (Optional) For **Advanced settings**, see [Inheritance operators](https://docs.aws.amazon.com/organizations/latest/userguide/policy-operators.html) in the *AWS Organizations User Guide*. 

   1.  For **Details**, enter a **Configuration name**, and optionally a **Description**. Each policy that this configuration creates is named after it, so the name must be unique in your organization. 

   1.  (Optional) For **Resource tags**, add tags as key-value pairs. The tags apply only to Security Hub and Security Hub CSPM, when this configuration enables them. Then, choose **Next**. 

1.  (Optional) On the **Customize Security Hub** page, for **Home Region**, choose **No home Region** or the current Region. To use a different home Region, open Security Hub in that Region. If this page lists existing policies that don't set a plan, see [Keeping the Essentials plan when you enable Security Hub in more accounts](#securityhub-v2-keep-essentials). Then, choose **Next**. 

1.  If you selected **Essentials plan**, choose the security management features on the **Customize Essentials plan** page. Network reachability scanning is included in the plan. You can turn it off on its own, because it sends traffic to your endpoints. Then, choose **Next**. 

1.  If you selected **Essentials plan** or **Posture management**, configure the following settings on the **Configure posture management** page: 

   1.  For **Security standards**, choose the standards to enable. By default, AWS Foundational Security Best Practices v1.0.0 and CIS AWS Foundations Benchmark v5.0.0 are selected. (Optional) For **Advanced settings**, see [Inheritance operators](https://docs.aws.amazon.com/organizations/latest/userguide/policy-operators.html) in the *AWS Organizations User Guide*. 

   1.  For **Controls**, choose one of the following options: 
      + **Enable all controls** – Evaluates all controls in your enabled standards, including newly released controls. We recommend this option.
      + **Customize** – Choose **Enable all by default (disable specific)** or **Disable all by default (enable specific)**. Then, select the controls to disable or enable.

       (Optional) For **Advanced settings**, see [Inheritance operators](https://docs.aws.amazon.com/organizations/latest/userguide/policy-operators.html) in the *AWS Organizations User Guide*. 

   1.  (Optional) For **Custom control parameters**, select **Customize control parameters**. Choose a control, and then set its parameter values. To customize more controls, choose **Customize additional control**. Controls that you don't customize use their default parameter values. 

   1.  (Optional) To apply different settings in specific Regions, in **Region-specific customizations**, choose **Add region customization**. In the dialog box, for **Regions**, choose the Regions. Configure **Security standards**, **Controls**, and **Custom control parameters** as described in the previous substeps. Then, choose **Save**. 

       A customization must differ from the baseline settings before you can save it. Each Region can belong to only one customization. Regions without a customization use the baseline standards and controls. 

   1.  Choose **Next**. 

1.  If you selected **Essentials plan** or **Vulnerability management**, choose the scan targets on the **Configure vulnerability management** page. Then, choose **Next**. 

1.  If you selected **Threat detection**, choose the protection plans on the **Configure threat detection** page. Then, choose **Next**. 

1.  On the **Review and enable** page, review your settings. To change the settings for a step, choose **Edit** for that step. Then, choose **Enable capabilities**. 

    Security Hub creates a separate policy for each capability area. Each policy name is your policy name followed by the capability area. For example, {{name}} - Security management, {{name}} - Vulnerability management, and {{name}} - Posture management. 

    The configuration status of your policy displays at the top of the Policies page. Each capability provides a status indicating whether it was configured successfully. To view the effective policy at the account level, review the **Organization** tab on the **Configurations** page. 

**Note**  
After you enable and configure Security Hub, you can use the following configurations to apply additional settings for individual services.

### Configuring AWS Security Hub CSPM
<a name="securityhub-v2-configuration-enable-cspm"></a>

 This configuration turns on AWS Security Hub CSPM standards and controls, which detect when your AWS accounts and resources deviate from security best practices. 

 To manage this service along with the other Security Hub capabilities, we recommend that you use the steps in [Enabling a configuration for Security Hub](#securityhub-v2-configuration-enable-policy) instead. 

**To create a configuration for AWS Security Hub CSPM**

1.  Sign in using your AWS account with your delegated administrator credentials. Open the Security Hub console at [https://console.aws.amazon.com/securityhub/v2/home](https://console.aws.amazon.com/securityhub/v2/home). 

1.  From the navigation pane, choose **Management**, and then choose **Configurations**. 

1.  From the **Configuration catalog**, choose **Posture management from AWS Security Hub CSPM**. 

1.  On the **Configure CSPM policy** page, configure the following settings: 

   1.  For **Details**, enter a **Name** for the policy, and optionally a **Description**. The name must be unique for all policies in your organization. 

   1.  For **Resource tags**, optionally add tags as key-value pairs to help you identify the configuration. Then, choose **Next**. 

1.  On the **Accounts and Regions** page, configure the following settings: 

   1.  For **Account selection**, choose one of the following options: 
      + **All organizational units and accounts** – Applies the configuration to your entire organization.
      + **Specific organizational units and accounts** – Use the search bar or organizational structure tree to select the organizational units and accounts where the policy applies.
      + **No organizational units or accounts** – Does not apply the configuration to any organizational unit or account.

   1.  For **Regions**, choose one of the following options: 
      + **Enable in all currently available Regions** – Enables AWS Security Hub CSPM in all currently available Regions. We recommend this option. Optionally, select **Auto-enable new Regions** to automatically enable AWS Security Hub CSPM in new Regions.
      + **Specify Regions in which to enable or disable** – Choose the Regions in which to enable or disable AWS Security Hub CSPM.
      + **Disable in all currently available Regions** – Disables AWS Security Hub CSPM in all currently available Regions.

   1.  (Optional) For **Advanced settings**, see [Inheritance operators](https://docs.aws.amazon.com/organizations/latest/userguide/policy-operators.html) in the *AWS Organizations User Guide*. 

   1.  Choose **Next**. 

1.  On the **Standards and controls** page, configure the following settings: 

   1.  For **Security standards**, choose the standards to enable. By default, AWS Foundational Security Best Practices v1.0.0 and CIS AWS Foundations Benchmark v5.0.0 are selected. (Optional) For **Advanced settings**, see [Inheritance operators](https://docs.aws.amazon.com/organizations/latest/userguide/policy-operators.html) in the *AWS Organizations User Guide*. 

   1.  For **Controls**, choose one of the following options: 
      + **Enable all controls** – Evaluates all controls in your enabled standards, including newly released controls. We recommend this option.
      + **Customize** – Choose **Enable all by default (disable specific)** or **Disable all by default (enable specific)**. Then, select the controls to disable or enable.
      + **Disable all controls** – Disables all controls in your enabled standards.

   1.  (Optional) For **Custom control parameters**, select **Customize control parameters**. Choose a control, and then set its parameter values. To customize more controls, choose **Customize additional control**. Controls that you don't customize use their default parameter values. 

   1.  Choose **Next**. 

1.  On the **Regional overrides** page, optionally add Region-specific customizations. To apply different settings in specific Regions, choose **Add region customization**. In the dialog box, for **Regions**, choose the Regions. Configure **Security standards**, **Controls**, and **Custom control parameters** as described in the previous step. Then, choose **Save**. 

    A customization must differ from the baseline settings before you can save it. Each Region can belong to only one customization. Regions without a customization inherit the baseline standards and controls. 

    Choose **Next**. 

1.  On the **Review and create** page, review your settings. To change the settings for a step, choose **Edit** for that step. Then, choose **Create**. 

### Configuring Amazon Inspector
<a name="securityhub-v2-configuration-enable-inspector"></a>

 This configuration turns on selected Amazon Inspector capabilities that automatically discover workloads, instances, container images, and other resources, and scans them for vulnerabilities and network exposure. 

 To manage this service along with the other Security Hub capabilities, we recommend that you use the steps in [Enabling a configuration for Security Hub](#securityhub-v2-configuration-enable-policy) instead. 

**To create a configuration for Amazon Inspector**

1.  Sign in using your AWS account with your delegated administrator credentials. Open the Security Hub console at [https://console.aws.amazon.com/securityhub/v2/home](https://console.aws.amazon.com/securityhub/v2/home). 

1.  From the navigation pane, choose **Management**, and then choose **Configurations**. 

1.  From the **Configuration catalog**, choose **Vulnerability management from Amazon Inspector**. 

1.  On the **Configure vulnerability management policy** page, configure the following settings: 

   1.  For **Capability selection**, select the capabilities for this policy to configure. You can select **EC2 scanning**, **ECR scanning**, **Lambda scanning**, **Lambda code scanning**, **Code security**, and **Machine images**. **Lambda code scanning**, **Code security**, and **Machine images** incur additional charges. For each capability that you select, choose one of the following options for **Policy action**: 
      + **Enable** – Enforces the capability as enabled. Member accounts can't disable it.
      + **Disable** – Enforces the capability as disabled. Member accounts can't enable it.
      + **Custom** – Enables the capability in some Regions and disables it in others.

       To set all capabilities to the same policy action, under **Quick actions**, choose **Enable all** or **Disable all**. You can then change the policy action for individual capabilities. This policy doesn't configure capabilities that you don't select. 

       If you enable **Code security**, it requires additional configuration. For more information, see [Amazon Inspector Code Security](https://docs.aws.amazon.com/inspector/latest/user/code-security-assessments.html) in the *Amazon Inspector User Guide*. 

   1.  For **Account selection**, choose one of the following options: 
      + **All organizational units and accounts** – Applies the configuration to your entire organization.
      + **Specific organizational units and accounts** – Use the search bar or organizational structure tree to select the organizational units and accounts where the policy applies.
      + **No organizational units or accounts** – Does not apply the configuration to any organizational unit or account.

   1.  For **Region selection**, choose how to set Regions: 
      + If all selected capabilities use the same policy action, choose **Across all selected capabilities** to use the same Regions for all capabilities. To set Regions for each capability, choose **Per capability**.
      + If the selected capabilities use different policy actions, the console uses **Per capability**, and **Across all selected capabilities** isn't available. Expand each capability to set its Regions.

       For **Regions**, set the Regions based on the policy action: 
      + **Enable** – Choose **Enable in all currently available Regions** or **Enable in some Regions**. We recommend the first option. Optionally, select **Auto-enable new Regions**.
      + **Disable** – Choose **Disable in all currently available Regions** or **Disable in some Regions**. We recommend the first option. Optionally, select **Auto-disable new Regions**.
      + **Custom** – For **Enabled Regions**, choose **Enable all Regions and auto-enable new Regions** or **Enable specific Regions**. For **Disabled Regions**, choose the Regions to disable. If you select a Region as both enabled and disabled, the Region is disabled.

   1.  (Optional) For **Advanced settings**, see [Inheritance operators](https://docs.aws.amazon.com/organizations/latest/userguide/policy-operators.html) in the *AWS Organizations User Guide*. 

   1.  For **Details**, enter a **Name** for the policy, and optionally a **Description**. The name must be unique for all policies in your organization. 

   1.  For **Resource tags**, optionally add tags as key-value pairs to help you identify the configuration. Then, choose **Next**. 

1.  On the **Review and create** page, review your settings. To change your settings, choose **Edit**. Then, choose **Create**. 

### Configuring Amazon GuardDuty
<a name="securityhub-v2-configuration-enable-guardduty"></a>

 This configuration turns on selected Amazon GuardDuty capabilities to continuously monitor, analyze, and process AWS data sources and logs in your AWS environment. 

 To manage this service along with the other Security Hub capabilities, we recommend that you use the steps in [Enabling a configuration for Security Hub](#securityhub-v2-configuration-enable-policy) instead. 

**To create a configuration for Amazon GuardDuty**

1.  Sign in using your AWS account with your delegated administrator credentials. Open the Security Hub console at [https://console.aws.amazon.com/securityhub/v2/home](https://console.aws.amazon.com/securityhub/v2/home). 

1.  From the navigation pane, choose **Management**, and then choose **Configurations**. 

1.  From the **Configuration catalog**, choose **Threat analytics from Amazon GuardDuty**. 

1.  On the **Configure threat detection policy** page, configure the following settings: 

   1.  For **Region scope**, choose one of the following options: 
      + **Set a default for all Regions** – Applies one default configuration to every AWS Region. You can override specific Regions in **Regional overrides**.
      + **No default — manage only specific Regions** – This policy manages only the Regions that you add in **Regional overrides**. It doesn't manage other Regions. You must add at least one regional override.

   1.  If you chose **Set a default for all Regions**, for **Default configuration**, select the protection plans for this policy to manage. For each protection plan that you select, choose one of the following options for **Policy action**: 
      + **Enable** – Enforces the protection plan as enabled. Member accounts can't disable it.
      + **Disable** – Enforces the protection plan as disabled. Member accounts can't enable it.

       To set all protection plans to the same policy action, under **Quick actions**, choose **Enable all** or **Disable all**. You can then change the policy action for individual protection plans. This policy doesn't manage protection plans that you don't select. **Foundational threat detection** is always selected. It must be enabled if you enable any other protection plan. 

   1.  For **Regional overrides**, choose **Add regional override**. This step is optional if you set a default, and required if you chose **No default — manage only specific Regions**. In the dialog box, choose the Regions for the override. Under **Protection plans**, select the protection plans and policy actions in the same way as for the default configuration. Then, choose **Save**. 

       A regional override fully replaces the default configuration for the Regions that you choose. Specify every protection plan that you want this policy to manage in those Regions. The same configuration applies to all of the Regions in the override. 

   1.  For **Account selection**, choose one of the following options: 
      + **All organizational units and accounts** – Applies the configuration to your entire organization.
      + **Specific organizational units and accounts** – Use the search bar or organizational structure tree to select the organizational units and accounts where the policy applies.
      + **No organizational units or accounts** – Does not apply the configuration to any organizational unit or account.

   1.  For **Details**, enter a **Name** for the policy, and optionally a **Description**. The name must be unique for all policies in your organization. 

   1.  For **Resource tags**, optionally add tags as key-value pairs to help you identify the configuration. Then, choose **Next**. 

1.  On the **Review and create** page, review your settings. To change your settings, choose **Edit**. Then, choose **Create**. 

    After you create the policy, it manages the auto-enable settings for GuardDuty protection plans. While the policy is active, you can't change these settings independently on the **Protection plans** page in the GuardDuty console. 

## Keeping the Essentials plan when you enable Security Hub in more accounts
<a name="securityhub-v2-keep-essentials"></a>

 If accounts in your organization use the Security Hub Essentials plan today, a new policy that enables Security Hub without the Essentials plan can disable the Essentials plan for them. Before you enable Security Hub without the Essentials plan in more accounts, set the Essentials plan in your existing Security Hub policies. 

### How accounts get their plan
<a name="securityhub-v2-keep-essentials-rules"></a>
+  An account gets its plan from the closest policy in its path in your organization that sets a plan. A plan in a policy attached to an account or organizational unit (OU) replaces a plan from a policy attached higher in the organization. The exception is a higher policy that locks the plan with a child control operator. 
+  A policy that doesn't set a plan doesn't change the plan that its accounts get from other policies. If no policy in an account's path sets a plan, the account uses the Essentials plan. Security Hub policies that were created before the Essentials plan became optional don't set a plan. 
+  If more than one policy attached to the same root, OU, or account sets a plan, the policy that was attached first sets the plan. Editing a policy doesn't change its place in that order. 
+  A policy's default plan applies in every Region where Security Hub is enabled for the account, including Regions that other policies enable. A plan that a policy sets for a specific Region takes precedence over a default plan. 

 For example, your policy `org-baseline` is attached to the root and doesn't set a plan, so every account uses the Essentials plan. If you attach a new policy that sets the **Security Hub** plan to the `Dev` OU, the accounts in `Dev` move to Security Hub without the Essentials plan. This happens in every Region where Security Hub is enabled for them. For what that changes, see [Disabling the Security Hub Essentials plan](securityhub-v2-disable.md#securityhub-v2-disable-essentials). 

**To enable Security Hub in more accounts and keep the Essentials plan**

1.  Set the Essentials plan in each existing Security Hub policy that doesn't set a plan. If no other policy gives their accounts a plan, those accounts already use the Essentials plan, so this doesn't change their plan or their bill. Before you change a policy, check the effective policy of a few of its accounts. Its accounts use Security Hub without the Essentials plan today if a policy attached higher in your organization sets the **Security Hub** plan, or if a policy attached later to the same root, OU, or account sets it. Setting the Essentials plan in the policy moves those accounts to the Essentials plan, and Security Hub bills them for it. The console can do this for you when you create the configuration in the next step. To do it yourself, edit each policy and save it with **Essentials** selected under **Security Hub plan**. For more information, see [Editing a configuration policy](#securityhub-v2-configuration-edit). 

1.  Create a Security Hub configuration that enables Security Hub without the Essentials plan. Select the accounts and OUs where you want Security Hub without the Essentials plan. If a target that you select already has a policy that sets a plan, Essentials or **Security Hub**, that policy keeps deciding the plan under that target, because the new policy is attached last. Accounts and OUs under that target that you also select get the new policy directly, unless a policy attached to them already sets a plan. To change the plan under that target, remove the plan from the existing policy, or detach the policy from the target. 

1.  After Security Hub applies the configuration, review the effective policy for a few accounts on the **Organization** tab of the **Configurations** page. 

### What the console checks
<a name="securityhub-v2-keep-essentials-console"></a>

 When you create a Security Hub configuration that enables Security Hub without the Essentials plan, the console checks your targets and your existing policies before it creates the policy: 
+  In **Account selection**, the **Security Hub coverage** column shows the plan of each account, and how many accounts in each OU use the Essentials plan. If a selected account or OU has accounts on the Essentials plan that the new policy reaches, the console marks it **Affects coverage**. It shows **May affect coverage** when it couldn't check. Accounts that a policy attached closer to them decides show **Not changed**. 
+  If the new policy can disable the Essentials plan for accounts under your targets, the console shows the warning **This configuration currently risks disabling the Essentials plan for {{N}} accounts**. It lists those accounts and the Regions where they use the Essentials plan. The coverage data that the console uses can be up to 12 hours old. To keep the Essentials plan for those accounts, exclude them from the configuration, or select **Essentials plan**. To continue without changes, select **I understand that the Security Hub Essentials plan might become disabled for accounts in my selection, in every Region where it's currently enabled**. 
+  If a target that you select already has a policy that sets a plan, the console shows the warning **This configuration won't change accounts under {{target}}**, with a link to each policy that sets a plan. The console doesn't change those policies. 
+  If the console finds accounts on the Essentials plan under your targets, or can't tell, the **Customize Security Hub** page lists your Security Hub policies that don't set a plan, under **Existing policies that don't set a default Security Hub plan**. **Set Security Hub Essentials in these policies** is selected by default. When you enable the configuration, the console first sets the Essentials plan in these policies and keeps their other settings. It creates the new policy only after every update succeeds. If the console finds no accounts on the Essentials plan under your targets, it doesn't list or change these policies. 

**Important**  
 The console sets the Essentials plan in every listed policy. If a listed policy covers accounts that use Security Hub without the Essentials plan today, because a policy attached higher in your organization or attached later to the same root, OU, or account sets the **Security Hub** plan, those accounts move to the Essentials plan, and Security Hub bills them for it. Check the effective policy of those accounts before you continue. To leave the listed policies unchanged, clear **Set Security Hub Essentials in these policies**, and select **I understand Security Hub Essentials may become disabled for accounts under these policies**. 

 The checks don't account for a policy attached higher in your organization that locks the plan with a child control operator, or for plans that a policy sets only for specific Regions. 

 If you manage Security Hub policies with AWS CloudFormation, Terraform, or Landing Zone Accelerator, set the plan in those templates too. Otherwise, the next deployment can remove the plan that the console set. If you change the plan in an existing policy, or attach policies with the AWS Organizations API or AWS CLI, check which accounts the policy covers first. The following example policy enables Security Hub in all supported Regions and sets the Essentials plan: 

```json
{
  "securityhub": {
    "enable_in_regions": { "@@assign": ["ALL_SUPPORTED"] },
    "disable_in_regions": { "@@assign": [] },
    "hub_configurations": {
      "default": { "pricing_plan": { "@@assign": "securityhub_essentials" } }
    }
  }
}
```

 If you select the Essentials plan for a configuration, the policy moves the accounts that it covers to the Essentials plan. This includes accounts that use Security Hub without the Essentials plan today, and Security Hub bills them for the plan. 

## Editing a configuration policy
<a name="securityhub-v2-configuration-edit"></a>

 You can edit the capabilities, Regions, and accounts associated with a configuration policy. When you open a policy for editing, the console displays its current configuration. 

 On the **Configured policies** tab of the **Configurations** page, each policy has a policy type: Security Hub, Security Hub CSPM, Inspector, or GuardDuty. Your organization might have several policies. Choose the policy that you want to edit, and then expand the following section that matches its policy type. 

### Editing a Security Hub policy
<a name="securityhub-v2-configuration-edit-sh"></a>

**To edit a Security Hub policy**

1.  Sign in using your AWS account with your delegated administrator credentials. Open the Security Hub console at [https://console.aws.amazon.com/securityhub/v2/home](https://console.aws.amazon.com/securityhub/v2/home). 

1.  From the navigation pane, choose **Management**, and then choose **Configurations**. 

1.  In the **Configured policies** tab, choose the radio button for the policy you want to edit, and then choose **Edit**. 

1.  On the **Edit security management policy** page, configure the following settings: 

   1.  For **Capability selection**, select the capabilities for this policy to configure. **Security Hub** is always selected. You can also select **Network reachability scanning**. Network reachability scanning requires the Security Hub Essentials plan. For each capability that you select, choose one of the following options for **Policy action**: 
      + **Enable** – Enforces the capability as enabled. Member accounts can't disable it.
      + **Disable** – Enforces the capability as disabled. Member accounts can't enable it.
      + **Custom** – Enables the capability in some Regions and disables it in others.

       To set all capabilities to the same policy action, under **Quick actions**, choose **Enable all** or **Disable all**. You can then change the policy action for individual capabilities. 

       Enabling **Network reachability scanning** grants AWS permissions to run network tests against resources that are supported by this feature. 

   1.  For **Security Hub plan**, choose **Essentials** or **Security Hub**. If the policy doesn't set a plan, the console selects **Essentials** and shows the warning **This policy doesn't specify a plan. Take action to preserve your security coverage.**. Saving the policy sets the Essentials plan in it, so the policy no longer depends on other policies for its plan. To use Security Hub without the Essentials plan instead, choose **Security Hub**. If the policy already sets plans for specific Regions, you can change them here. To add the first plan for a specific Region, use the AWS Organizations API or AWS CLI. 

   1.  For **Account selection**, choose one of the following options: 
      + **All organizational units and accounts** – Applies the configuration to your entire organization.
      + **Specific organizational units and accounts** – Use the search bar or organizational structure tree to select the organizational units and accounts where the policy applies.
      + **No organizational units or accounts** – Does not apply the configuration to any organizational unit or account.

   1.  For **Region selection**, choose how to set Regions: 
      + If all selected capabilities use the same policy action, choose **Across all selected capabilities** to use the same Regions for all capabilities. To set Regions for each capability, choose **Per capability**.
      + If the selected capabilities use different policy actions, the console uses **Per capability**, and **Across all selected capabilities** isn't available. Expand each capability to set its Regions.

       For **Regions**, set the Regions based on the policy action: 
      + **Enable** – Choose **Enable in all currently available Regions** or **Enable in some Regions**. We recommend the first option. Optionally, select **Auto-enable new Regions**.
      + **Disable** – Choose **Disable in all currently available Regions** or **Disable in some Regions**. We recommend the first option. Optionally, select **Auto-disable new Regions**.
      + **Custom** – For **Enabled Regions**, choose **Enable all Regions and auto-enable new Regions** or **Enable specific Regions**. For **Disabled Regions**, choose the Regions to disable. If you select a Region as both enabled and disabled, the Region is disabled.

   1.  (Optional) For **Advanced settings**, see [Inheritance operators](https://docs.aws.amazon.com/organizations/latest/userguide/policy-operators.html) in the *AWS Organizations User Guide*. 

   1.  For **Details**, enter a **Name** for the policy, and optionally a **Description**. The name must be unique for all policies in your organization. Then, choose **Next**. 

1.  On the **Review and apply** page, review your changes. To change your settings, choose **Edit**. Then, choose **Update**. 

### Editing an AWS Security Hub CSPM policy
<a name="securityhub-v2-configuration-edit-cspm"></a>

**To edit an AWS Security Hub CSPM policy**

1.  Sign in using your AWS account with your delegated administrator credentials. Open the Security Hub console at [https://console.aws.amazon.com/securityhub/v2/home](https://console.aws.amazon.com/securityhub/v2/home). 

1.  From the navigation pane, choose **Management**, and then choose **Configurations**. 

1.  In the **Configured policies** tab, choose the radio button for the policy you want to edit, and then choose **Edit**. 

1.  On the **Configure CSPM policy** page, for **Details**, enter a **Name** for the policy, and optionally a **Description**. The name must be unique for all policies in your organization. Then, choose **Next**. 

1.  On the **Accounts and Regions** page, configure the following settings: 

   1.  For **Account selection**, choose one of the following options: 
      + **All organizational units and accounts** – Applies the configuration to your entire organization.
      + **Specific organizational units and accounts** – Use the search bar or organizational structure tree to select the organizational units and accounts where the policy applies.
      + **No organizational units or accounts** – Does not apply the configuration to any organizational unit or account.

   1.  For **Regions**, choose one of the following options: 
      + **Enable in all currently available Regions** – Enables AWS Security Hub CSPM in all currently available Regions. We recommend this option. Optionally, select **Auto-enable new Regions** to automatically enable AWS Security Hub CSPM in new Regions.
      + **Specify Regions in which to enable or disable** – Choose the Regions in which to enable or disable AWS Security Hub CSPM.
      + **Disable in all currently available Regions** – Disables AWS Security Hub CSPM in all currently available Regions.

   1.  (Optional) For **Advanced settings**, see [Inheritance operators](https://docs.aws.amazon.com/organizations/latest/userguide/policy-operators.html) in the *AWS Organizations User Guide*. 

   1.  Choose **Next**. 

1.  On the **Standards and controls** page, configure the following settings: 

   1.  For **Security standards**, choose the standards to enable. By default, AWS Foundational Security Best Practices v1.0.0 and CIS AWS Foundations Benchmark v5.0.0 are selected. (Optional) For **Advanced settings**, see [Inheritance operators](https://docs.aws.amazon.com/organizations/latest/userguide/policy-operators.html) in the *AWS Organizations User Guide*. 

   1.  For **Controls**, choose one of the following options: 
      + **Enable all controls** – Evaluates all controls in your enabled standards, including newly released controls. We recommend this option.
      + **Customize** – Choose **Enable all by default (disable specific)** or **Disable all by default (enable specific)**. Then, select the controls to disable or enable.
      + **Disable all controls** – Disables all controls in your enabled standards.

   1.  (Optional) For **Custom control parameters**, select **Customize control parameters**. Choose a control, and then set its parameter values. To customize more controls, choose **Customize additional control**. Controls that you don't customize use their default parameter values. 

   1.  Choose **Next**. 

1.  On the **Regional overrides** page, optionally add Region-specific customizations. To apply different settings in specific Regions, choose **Add region customization**. In the dialog box, for **Regions**, choose the Regions. Configure **Security standards**, **Controls**, and **Custom control parameters** as described in the previous step. Then, choose **Save**. 

    A customization must differ from the baseline settings before you can save it. Each Region can belong to only one customization. Regions without a customization inherit the baseline standards and controls. 

    Choose **Next**. 

1.  On the **Review and create** page, review your changes. To change the settings for a step, choose **Edit** for that step. Then, choose **Update**. 

### Editing an Amazon Inspector policy
<a name="securityhub-v2-configuration-edit-inspector"></a>

**To edit an Amazon Inspector policy**

1.  Sign in using your AWS account with your delegated administrator credentials. Open the Security Hub console at [https://console.aws.amazon.com/securityhub/v2/home](https://console.aws.amazon.com/securityhub/v2/home). 

1.  From the navigation pane, choose **Management**, and then choose **Configurations**. 

1.  In the **Configured policies** tab, choose the radio button for the policy you want to edit, and then choose **Edit**. 

1.  On the **Edit vulnerability management policy** page, configure the following settings: 

   1.  For **Capability selection**, select the capabilities for this policy to configure. You can select **EC2 scanning**, **ECR scanning**, **Lambda scanning**, **Lambda code scanning**, **Code security**, and **Machine images**. **Lambda code scanning**, **Code security**, and **Machine images** incur additional charges. For each capability that you select, choose one of the following options for **Policy action**: 
      + **Enable** – Enforces the capability as enabled. Member accounts can't disable it.
      + **Disable** – Enforces the capability as disabled. Member accounts can't enable it.
      + **Custom** – Enables the capability in some Regions and disables it in others.

       To set all capabilities to the same policy action, under **Quick actions**, choose **Enable all** or **Disable all**. You can then change the policy action for individual capabilities. This policy doesn't configure capabilities that you don't select. 

       If you enable **Code security**, it requires additional configuration. For more information, see [Amazon Inspector Code Security](https://docs.aws.amazon.com/inspector/latest/user/code-security-assessments.html) in the *Amazon Inspector User Guide*. 

   1.  For **Account selection**, choose one of the following options: 
      + **All organizational units and accounts** – Applies the configuration to your entire organization.
      + **Specific organizational units and accounts** – Use the search bar or organizational structure tree to select the organizational units and accounts where the policy applies.
      + **No organizational units or accounts** – Does not apply the configuration to any organizational unit or account.

   1.  For **Region selection**, choose how to set Regions: 
      + If all selected capabilities use the same policy action, choose **Across all selected capabilities** to use the same Regions for all capabilities. To set Regions for each capability, choose **Per capability**.
      + If the selected capabilities use different policy actions, the console uses **Per capability**, and **Across all selected capabilities** isn't available. Expand each capability to set its Regions.

       For **Regions**, set the Regions based on the policy action: 
      + **Enable** – Choose **Enable in all currently available Regions** or **Enable in some Regions**. We recommend the first option. Optionally, select **Auto-enable new Regions**.
      + **Disable** – Choose **Disable in all currently available Regions** or **Disable in some Regions**. We recommend the first option. Optionally, select **Auto-disable new Regions**.
      + **Custom** – For **Enabled Regions**, choose **Enable all Regions and auto-enable new Regions** or **Enable specific Regions**. For **Disabled Regions**, choose the Regions to disable. If you select a Region as both enabled and disabled, the Region is disabled.

   1.  (Optional) For **Advanced settings**, see [Inheritance operators](https://docs.aws.amazon.com/organizations/latest/userguide/policy-operators.html) in the *AWS Organizations User Guide*. 

   1.  For **Details**, enter a **Name** for the policy, and optionally a **Description**. The name must be unique for all policies in your organization. Then, choose **Next**. 

1.  On the **Review and apply** page, review your changes. To change your settings, choose **Edit**. Then, choose **Update**. 

### Editing an Amazon GuardDuty policy
<a name="securityhub-v2-configuration-edit-guardduty"></a>

**To edit an Amazon GuardDuty policy**

1.  Sign in using your AWS account with your delegated administrator credentials. Open the Security Hub console at [https://console.aws.amazon.com/securityhub/v2/home](https://console.aws.amazon.com/securityhub/v2/home). 

1.  From the navigation pane, choose **Management**, and then choose **Configurations**. 

1.  In the **Configured policies** tab, choose the radio button for the policy you want to edit, and then choose **Edit**. 

1.  On the **Edit threat detection policy** page, configure the following settings: 

   1.  For **Region scope**, choose one of the following options: 
      + **Set a default for all Regions** – Applies one default configuration to every AWS Region. You can override specific Regions in **Regional overrides**.
      + **No default — manage only specific Regions** – This policy manages only the Regions that you add in **Regional overrides**. It doesn't manage other Regions. You must add at least one regional override.

   1.  If you chose **Set a default for all Regions**, for **Default configuration**, select the protection plans for this policy to manage. For each protection plan that you select, choose one of the following options for **Policy action**: 
      + **Enable** – Enforces the protection plan as enabled. Member accounts can't disable it.
      + **Disable** – Enforces the protection plan as disabled. Member accounts can't enable it.

       To set all protection plans to the same policy action, under **Quick actions**, choose **Enable all** or **Disable all**. You can then change the policy action for individual protection plans. This policy doesn't manage protection plans that you don't select. **Foundational threat detection** is always selected. It must be enabled if you enable any other protection plan. 

   1.  For **Regional overrides**, choose **Add regional override**. This step is optional if you set a default, and required if you chose **No default — manage only specific Regions**. In the dialog box, choose the Regions for the override. Under **Protection plans**, select the protection plans and policy actions in the same way as for the default configuration. Then, choose **Save**. 

       A regional override fully replaces the default configuration for the Regions that you choose. Specify every protection plan that you want this policy to manage in those Regions. The same configuration applies to all of the Regions in the override. 

   1.  For **Account selection**, choose one of the following options: 
      + **All organizational units and accounts** – Applies the configuration to your entire organization.
      + **Specific organizational units and accounts** – Use the search bar or organizational structure tree to select the organizational units and accounts where the policy applies.
      + **No organizational units or accounts** – Does not apply the configuration to any organizational unit or account.

   1.  For **Details**, enter a **Name** for the policy, and optionally a **Description**. The name must be unique for all policies in your organization. Then, choose **Next**. 

1.  On the **Review and create** page, review your changes. To change your settings, choose **Edit**. Then, choose **Update**. 

    When you update the policy, you change the auto-enable settings that it manages for GuardDuty protection plans. These settings on the **Protection plans** page in the GuardDuty console remain managed by the policy, and you can't change them independently. 

## Deleting a configuration policy
<a name="securityhub-v2-configuration-delete"></a>

 You can delete a configuration policy. When you delete a policy, the service removes all attached accounts and organizational units from the policy. 

**To delete a configuration policy**

1.  Sign in using your AWS account with your delegated administrator credentials. Open the Security Hub console at [https://console.aws.amazon.com/securityhub/v2/home](https://console.aws.amazon.com/securityhub/v2/home). 

1.  From the navigation pane, choose **Management**, and then choose **Configurations**. 

1.  In the **Configured policies** tab, select the policy you want to delete, and then choose **Delete**. 

1.  Enter `delete` in the confirmation box, and then choose **Delete**. 