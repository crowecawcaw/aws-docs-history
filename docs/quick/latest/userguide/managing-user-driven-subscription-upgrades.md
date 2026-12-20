

# Managing user-driven subscription upgrades in AWS Quick

With user-driven subscription upgrades, users can request a higher subscription tier from inside AWS Quick when their work needs it. When a user tries a feature that needs a higher tier, or reaches a usage limit, AWS Quick shows an upgrade prompt so the user can keep working. As an administrator, you decide whether users can upgrade and whether each upgrade needs your approval.

## Upgrade paths
<a name="available-upgrade-paths"></a>

Users can request upgrades along the following paths. Each subscription is listed with its AWS Quick Sight equivalent:
+ Essentials (AWS Quick Sight Reader) to Professional (AWS Quick Sight Reader Pro), which adds advanced analytics, custom visualizations, and expanded sharing.
+ Professional (AWS Quick Sight Reader Pro) to Enterprise (AWS Quick Sight Author Pro), which adds enterprise features, including advanced security, governance, and administrative controls.

After approval, the user gets the new features immediately. Usage limits increase to match the new subscription, and current usage carries over instead of resetting. Billing changes take effect according to your organization's billing cycle, as [Monitoring upgrades and billing](#monitoring-upgrades) describes.

## What triggers an upgrade prompt
<a name="feature-based-upgrades"></a>

When users try to use a feature that their tier doesn't include, AWS Quick shows a prompt that explains what the higher tier adds and guides them through the request. Common triggers include the following:
+ Accessing advanced visualization types
+ Using AI features
+ Creating or modifying certain dashboard elements
+ Accessing enterprise security or governance features

Users also see a prompt when they approach or exceed a usage limit for their tier. The prompt shows current usage, the limit, and what the next tier adds. Usage limits that trigger a prompt include the following:
+ Data source connection limits
+ Dashboard or analysis creation limits
+ User or sharing limits
+ Storage or compute usage thresholds

## Turning on upgrades and choosing approval
<a name="administrator-configuration"></a>

Any user with an active AWS Quick account can request an upgrade after you turn on the feature, if they meet the eligibility criteria for the requested subscription. Before users can request upgrades, turn on the feature in your account settings and choose whether upgrades need your approval. Then allow upgrades for the users or roles that you choose with a custom permissions profile.

<a name="access-administrator-settings"></a>

**To choose automatic or administrator approval**

1. Sign in to AWS Quick as an administrator.

1. Choose **Manage account**.

1. Find the **User upgrades** section.

1. Turn **Automatically approve upgrades** on or off.

You can set upgrades to one of the following:
+ Turned off. Users can't request upgrades.
+ Admin approval, the default for IAM Identity Center and Active Directory. Users request upgrades, and you approve them.
+ User-driven upgrades, the default for IdP accounts. Users upgrade without approval.

To choose which users or roles can upgrade, create or edit a custom permissions profile and, under **Restrictions**, set the **User Upgrades** option **Allow users to upgrade or request upgrades**. Any option that you don't choose is allowed. In accounts that use Quick-managed users, you can also open custom permissions from **Manage users** by choosing **Manage custom permissions**. For the full steps, see [Creating a custom permissions profile in AWS Quick](creating-custom-permissions-profile.md). After you save the profile, record its name and give it to API users so that they can apply it to roles or users.

To apply the profile, see [Assigning a custom permissions profile in AWS Quick](assigning-custom-permissions-profile.md). To apply it to a role or a user with the AWS Quick API, see [Apply custom permissions profile to role](https://docs.aws.amazon.com/quicksight/latest/user/customizing-permissions-to-the-quicksight-console-apply-role.html) and [Apply custom permissions profile to user](https://docs.aws.amazon.com/quicksight/latest/user/customizing-permissions-to-the-quicksight-console-apply-iam-user.html).

## How users request an upgrade
<a name="how-users-upgrade-license"></a>

Users can request an upgrade from the AWS Quick home page, from the notification that appears when they reach a usage limit, or from the tier comparison that any upgrade prompt opens. The following steps show what users see, so you know what to expect before their requests reach you.

<a name="upgrade-from-home-page"></a>

**To upgrade from the home page**

1. Go to the AWS Quick home page.

1. Find the "Explore the powerful new features of AWS Quick" section at the top of the page.

1. If needed, choose **Show More** to view all feature cards.

1. Choose a feature card, such as AI features or Automation.

1. Review the feature description in the dialog box that opens.

1. Choose **Request an upgrade to Professional** or **Request an upgrade to Enterprise**.

1. Choose **Confirm Upgrade**.

If automatic approval is on, the user sees "Your access is being upgraded. Check back in 10 min to continue." The upgrade completes in about 10 minutes. If the upgrade needs your approval, the user sees "Your request has been sent. An email will be sent when approved." and the request waits for you.

<a name="upgrade-when-reaching-usage-limits"></a>

**To upgrade when reaching a usage limit**

1. When the notification appears in the current workflow, review current usage and the limits of the next tier.

1. Choose **Upgrade Now**.

1. Review the pricing and features of the new tier.

1. Choose **Confirm Upgrade**.

<a name="view-and-compare-license-tiers"></a>

**To compare subscription tiers and upgrade**

1. From any upgrade prompt, choose **View License Tiers**.

1. Compare the features and pricing of the current tier with the available upgrades.

1. Choose the tier that fits, and then choose **Upgrade**.

To move a user to a lower subscription, downgrade the user yourself, as described in [Downgrading from Enterprise to Professional](purchasing-and-changing-subscriptions.md#downgrade-to-professional). Users can request only upgrades.

To see their current subscription tier, users choose the profile icon in the upper-right corner. The tier appears in the profile menu.

## Managing upgrade requests
<a name="managing-upgrade-requests"></a>

When upgrades need your approval, requests wait in the admin console until you act on them. With automatic approval, an upgrade completes in about 10 minutes. With administrator approval, it typically takes 1–2 business days, depending on how quickly an administrator responds. How you complete a request depends on your account's identity method.

<a name="viewing-upgrade-requests"></a>

**To view upgrade requests**

1. Sign in to AWS Quick as an administrator.

1. Choose **Manage account** in the upper-right corner.

1. Go to the **User upgrades** section.

1. Review the **Upgrade requests** table. It shows the user name, current role, requested role, request date, and available actions for each pending request.

<a name="idp-identity-requests"></a>

**To approve or deny a request in an account that uses an IdP**

1. In the **Upgrade requests** table, choose **View details** for the request.

1. Review the request, and then choose **Approve** to grant the upgrade immediately, or **Deny** to reject it.

1. Confirm your choice. AWS Quick shows a success message and removes the request from the pending list.

<a name="sso-ad-identity-requests"></a>

**To complete a request in an account that uses IAM Identity Center or Active Directory**

1. In the **Upgrade requests** table, choose **View details** for the request.

1. Note the group names that the dialog box lists for the requested tier.

1. In IAM Identity Center or Active Directory, add the user to one of those groups.

1. Return to the admin console and choose **Verify**. AWS Quick checks the user's group membership and completes the upgrade if the check succeeds.

To reject a request without changing groups, choose **Deny**.

An upgrade request has one of the following statuses:
+ Pending: the request is waiting for an administrator.
+ Approved: an administrator approved the request, and the user's subscription is upgraded.
+ Denied: an administrator rejected the request.
+ Verified: in IAM Identity Center or Active Directory accounts, the user is in the required group and the upgrade is complete.

## Monitoring upgrades and billing
<a name="monitoring-upgrades"></a>

AWS CloudTrail logs record every upgrade request and approval, so you can audit upgrades after users start requesting them.

**Important**  
You pay for each user's highest subscription tier in each billing period. For the month of an upgrade, AWS prorates the charge. For example, if a user upgrades from Essentials to Professional, you're billed at the Professional rate from the upgrade until the end of that billing month. If the user then upgrades to Enterprise in the same month, you're billed at the Enterprise rate from the second upgrade until the end of the month. For subscription prices, see [User roles and subscription types in AWS Quick](user-roles-and-subscription-types.md).

For related information, see [User roles and subscription types in AWS Quick](user-roles-and-subscription-types.md), [Managing subscriptions in AWS Quick](managing-subscriptions.md), [Managing user access in AWS Quick](managing-user-access.md), and [Creating a custom permissions profile in AWS Quick](creating-custom-permissions-profile.md).