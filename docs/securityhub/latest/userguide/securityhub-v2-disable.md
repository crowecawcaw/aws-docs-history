

# Disabling Security Hub

If you want to stop paying for the Security Hub Essentials plan, disable the Essentials plan instead of disabling Security Hub. Security Hub without the Essentials plan is available at no extra charge, and it keeps ingesting and aggregating findings, running automation rules, and sending findings to Jira Cloud and ServiceNow. Amazon Inspector, Security Hub CSPM, and Amazon GuardDuty stay enabled and bill at their own prices. To keep Security Hub CSPM checks running, you need a customer-managed AWS Config recorder. See [Disabling the Security Hub Essentials plan](#securityhub-v2-disable-essentials).

## Disabling Security Hub for a single account
<a name="securityhub-v2-disable-single"></a>

If your account is not part of an organization, you can disable Security Hub in the Security Hub console at any time or use [DisableSecurityHubV2 API](https://docs.aws.amazon.com/securityhub/1.0/APIReference/API_DisableSecurityHubV2.html). When you disable Security Hub, it stops ingesting findings from detection engines, you also lose access to existing findings, integrations and configurations.

 When you disable Security Hub for your account in all Regions, Security Hub also deletes the service-linked IAM Access Analyzer that was created when you enabled the service. If automatic deletion fails, you can delete the analyzer by calling the IAM Access Analyzer `DeleteServiceLinkedAnalyzer` API operation. This operation succeeds only after Security Hub is fully disabled for your account. If you disable Security Hub in a single Region but remain enabled in other Regions, the unused access analyzer continues to run and findings continue to be replicated to your remaining enabled Regions. 

**To disable Security Hub**

1. Sign in to your AWS account with your credentials, and open the Security Hub console at [https://console.aws.amazon.com/securityhub/v2/home](https://console.aws.amazon.com/securityhub/v2/home).

1. From the navigation pane, choose **General**.

1. In Security Hub, choose **Disable**. In the pop-up window, enter **Disable**, and choose **Disable**.

## Disabling Security Hub across an organization
<a name="securityhub-v2-disable-organization"></a>

If you are the delegated administrator for an AWS Organization, you have two options for disabling Security Hub across member accounts.

### Option 1: Disabling Security Hub with detection engines
<a name="securityhub-v2-disable-with-engines"></a>

You can use the **Security Hub (essential and add-on capabilities)** deployment and policy from the policy catalog in your delegated administrator account to disable Security Hub along with Amazon Inspector for specific organizational units, accounts, or Regions.

**To disable Security Hub and Amazon Inspector across member accounts using a policy**

1. Sign in using your AWS account with your delegated administrator credentials. Open the Security Hub console at [https://console.aws.amazon.com/securityhub/v2/home](https://console.aws.amazon.com/securityhub/v2/home).

1. From the navigation pane, choose **Management**, and then choose **Configurations**.

1. Choose **Security Hub (essential and add-on capabilities)** from the Configuration catalog.

1. On the **Configure Security Hub** page in the **Details** section, enter a name and description for the policy (for example, "Security Hub Disablement Policy").

1. In the **Account selection** section, select one of the following options. Choose **All organizational units and accounts** if you want to apply the disablement to all organizational units and accounts. Choose **Specific organizational units and accounts** if you want to apply the disablement to specific organizational units and accounts. If you choose this option, use the search bar or organizational structure tree to specify the target organizational units and accounts.

1. In the **Regions** section, choose **Disable all Regions** to disable Security Hub in all Regions. Optionally choose whether to automatically disable new Regions. Choose **Specify Regions** to choose which specific Regions you want to disable.

1. (Optional) For **Advanced settings**, refer to the guidance from AWS Organizations.

1. (Optional) For **Resource tags**, add tags as key-value pairs to help you easily identify the configuration.

1. Choose **Next**.

1. Review your changes, and then choose **Apply**. Your target accounts are configured based on the policy. The configuration status of your policy displays at the top of the Policies page.

**Disabling Amazon GuardDuty and AWS Security Hub CSPM**  
For GuardDuty and Security Hub CSPM capabilities, you must manually disable the capabilities from the respective delegated administrator accounts. GuardDuty and Security Hub CSPM use deployments (one-time actions) rather than policies, so disablement must be performed manually from their respective consoles.

### Option 2: Disabling Security Hub only
<a name="securityhub-v2-disable-only"></a>

If you have an existing Security Hub policy and want to disable Security Hub only, without affecting Amazon Inspector, GuardDuty, or Security Hub CSPM, follow these steps.

**To disable Security Hub only across member accounts**

1. Sign in using your AWS account with your delegated administrator credentials. Open the Security Hub console at [https://console.aws.amazon.com/securityhub/v2/home](https://console.aws.amazon.com/securityhub/v2/home).

1. From the navigation pane, choose **Management**, and then choose **Configurations**.

1. Choose any of your **Security Hub policies** from the **Configured policies**.

1. Choose **Edit policy** and in the **Account selection** section, select one of the following options. Choose **All organizational units and accounts** if you want to apply the disablement to all organizational units and accounts. Choose **Specific organizational units and accounts** if you want to apply the disablement to specific organizational units and accounts. If you choose this option, use the search bar or organizational structure tree to specify the target organizational units and accounts.

1. In the **Regions** section, choose **Disable all Regions** to disable Security Hub in all Regions. Optionally choose whether to automatically disable new Regions. Choose **Specify Regions** to choose which specific Regions you want to disable.

1. (Optional) For **Advanced settings**, refer to the guidance from AWS Organizations.

1. (Optional) For **Resource tags**, add tags as key-value pairs to help you easily identify the configuration.

1. Choose **Next**.

1. Review your changes, and then choose **Apply**. Your target accounts are configured based on the policy. The configuration status of your policy displays at the top of the Configurations page.

**Impact on other security services**  
Disabling Security Hub through an Security Hub policy has **no impact** on Security Hub CSPM, GuardDuty, and Amazon Inspector configurations. Disabling the Essentials plan also has no impact on these services.

If you need to disable Amazon Inspector only across member accounts, you can use the **Vulnerability management** policy from the Security Hub configuration catalog. Navigate to the Security Hub Configuration page, choose **Vulnerability management from Amazon Inspector**, and create a disable policy following steps similar to the Security Hub disable procedure above.

## Disabling the Security Hub Essentials plan
<a name="securityhub-v2-disable-essentials"></a>

You can disable the Security Hub Essentials plan for an account in a Region and keep using Security Hub at no extra charge. When you disable the Essentials plan, the following happens in that Region:

**Important**  
 Disabling the Essentials plan doesn't disable Amazon Inspector, Security Hub CSPM, or Amazon GuardDuty. Those services stay enabled and bill at their own prices. To keep Security Hub CSPM checks running, you need a customer-managed AWS Config recorder. If you no longer want these services, disable them in their consoles or with a Security Hub configuration policy. 
+ Billing for the Essentials plan stops within the hour. The Essentials plan is billed by the hour, and any part of an hour counts as a full hour.
+ Security Hub turns off Network Scanning. If an AWS Organizations policy manages Network Scanning for the account, the change fails. Change the policy first.
+ Security Hub deletes the Azure and Google Cloud integrations that you created in Security Hub, including the service-linked integrations that Security Hub created in Security Hub CSPM and Amazon Inspector. Integrations that you created directly in Security Hub CSPM or Amazon Inspector aren't affected.
+ Security Hub stops recording resources. Resources are removed from the **Resources** page within about 6 hours and deleted within 24 hours. Resources replicated from linked Regions are removed within 60 days.
+ Security Hub stops generating exposure findings, unused access findings, and software inventory. Existing exposure findings and unused access findings remain until they age out. Existing software inventory is removed within 7 days.
+ Security Hub replaces the service-linked configuration recorders that the Essentials plan uses in that Region with one recorder for account coverage. Security Hub CSPM stops using a service-linked recorder there, so to keep Security Hub CSPM checks running, you need a customer-managed AWS Config recorder.
+ If the Essentials plan is no longer enabled in any Region of the account, Security Hub also deletes the service-linked IAM Access Analyzer and the service-linked configuration recorder for global resource types.
+ Security Hub keeps ingesting findings at no extra charge. Your findings, automation rules, cross-Region aggregation settings, Jira Cloud and ServiceNow integrations, and AWS Organizations configuration are kept.

**To disable the Essentials plan for an account**

1.  Open the Security Hub console in the Region where you want to disable the Essentials plan. 

1.  From the navigation pane, choose **General**. 

1.  In the **AWS Security Hub** section, choose **Configure**. 

1.  In the **Change plan** dialog box, choose **Security Hub**, and then choose **Change plan**. 

    The change applies only in the current Region. To disable the Essentials plan in another Region, repeat these steps in that Region. 

 To disable the Essentials plan with the Security Hub API, call the `UpdateSecurityHubV2` operation in each Region, with `SecurityHubPlan` set to `SECURITYHUB`. 

 If an AWS Organizations policy manages Security Hub for the account, the change can fail. In an organization, change the plan in the policy instead. Edit the Security Hub policy, and choose **Security Hub** under **Security Hub plan**. For more information, see [Editing a configuration policy](securityhub-v2-da-policy.md#securityhub-v2-configuration-edit). Don't use the **Disable** configuration action with **Essentials plan** selected for this. A policy that disables capabilities doesn't set a plan, so it also disables Security Hub. 