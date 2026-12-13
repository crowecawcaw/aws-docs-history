

# Set up Omni for your organization

Use this guide to set up CloudWatch Omni across an AWS Organization. An administrator creates the Organization domain once, from the management account. After that, a space can be created either by the member account itself or by an organization administrator on its behalf, and the space is automatically linked to the domain. See [Part 2: Create a space in a member account](#omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account).

This provides a single sign-in URL for your organization and centralized identity provider configuration, and removes the need for each account to configure its own domain.

If you operate in a single AWS account, see [Set up Omni for a single account](omni-set-up-omni-for-a-single-account.md) instead.

**Note**  
Enabling Omni does not change or disable anything in CloudWatch. Your existing metrics, logs, alarms, dashboards, and Logs Insights queries keep working.

## Who does what
<a name="omni-set-up-omni-for-your-organization-who-does-what"></a>

Organization domain setup involves the following roles:
+ **Organization administrator** — Creates the Organization domain from the AWS Organizations management account, chooses the domain name, and configures the identity provider. Optionally, creates spaces for member accounts from the management account or a delegated administrator account. For steps, see [Option A: Create the space from the management account or a delegated administrator account](#omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-option-a).
+ **Account owner (member account)** — Creates a space in their own account and Region, unless an organization administrator has already created one for them. The space is automatically linked to the Organization domain.

## Part 1: Create the domain (Organization administrator)
<a name="omni-set-up-omni-for-your-organization-part-1-create-the-domain-organization-administrator"></a>

### Prerequisites
<a name="omni-set-up-omni-for-your-organization-part-1-create-the-domain-organization-administrator-prerequisites"></a>
+ Access to the AWS Organizations **management account** with permission to enable Omni and create a domain.
+ **Trusted access** between AWS Organizations and CloudWatch. If trusted access isn't on for your organization, the CloudWatch Omni setup page turns it on before it creates the Organization domain. To turn it on, the identity that you use to sign in to the management account needs the `observabilityadmin:StartTelemetryEvaluationForOrganization`, `organizations:EnableAWSServiceAccess`, and `iam:CreateServiceLinkedRole` permissions. See [Amazon CloudWatch and AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/services-that-can-integrate-cloudwatch.html).
+ An AWS Region for your domain, which you choose as the **Domain Region** during setup. Sign-in to the domain starts in this Region. You can't change the Region of the domain after you create it.
+ **Note:** If you plan to use IAM Identity Center, the Organization domain must be created in the same Region as the primary Region of IAM Identity Center. Your member accounts can still create spaces in other Regions. For the two ways to support that, see [Create a space in a Region where your IAM Identity Center instance is not available](#omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-identity-center-region).

### Choose your domain name
<a name="omni-set-up-omni-for-your-organization-part-1-create-the-domain-organization-administrator-choose-your-domain-name"></a>

Your domain name becomes part of a URL your whole team uses, and it identifies your organization in Omni.

The name must meet these requirements:
+ 3–63 characters using lowercase letters, numbers, and hyphens.
+ Must start and end with a letter or number.
+ Cannot contain consecutive hyphens.
+ Certain names are reserved, including AWS service names, Region-like names, and names beginning with `aws-`, `amazon-`, `cloudwatch-`, or `omni-`.
+ Must be unique across all CloudWatch domains.

After you create the domain, it is reachable at `https://<domain-name>.cloudwatch-omni.global.app.aws`.

### Create the domain
<a name="omni-set-up-omni-for-your-organization-part-1-create-the-domain-organization-administrator-create-the-domain"></a>

1. Open the [CloudWatch Omni setup page](https://setup.cloudwatch-omni.global.app.aws/).

1. Choose **Set up Omni**, and then sign in to the AWS Organizations management account. For the sign-in options, see [Sign in to the CloudWatch Omni setup page](omni-set-up-omni.md#omni-set-up-omni-sign-in-to-the-setup-page).

1. On the **Domain** step of **Create a domain for your organization**, in the **Domain type** section, keep **Organization-level domain**. If trusted access for CloudWatch is disabled for your organization, the page notes that setup turns it on before it creates the domain.

1. For **Domain URL**, enter your domain name.

1. For **Domain Region**, choose the Region for your domain. If you plan to use IAM Identity Center, choose the primary Region of your IAM Identity Center instance.

1. For **Domain access role**, keep **Create default role**. Omni creates the IAM roles it needs on your behalf. To use a role that you already have, choose **Use another role** instead.

1. (Optional) To let your team sign in with IAM Identity Center, in the **IAM Identity Center** section, turn on **Enable sign-in with IAM Identity Center**.

1. Choose **Next**.

1. (Optional) To add domain admins, on the **Domain admins** step, choose **Add principals**. Select IAM roles and users in this account or, if you turned on sign-in with IAM Identity Center, IAM Identity Center users and groups, and then choose **Apply selection**. The principal that you signed in with is always a domain admin.

1. (Optional) If your organization has a CloudWatch delegated administrator, you can add domain admins from its account. In the **Domain admins from your delegated administrator account - optional** section, choose **Add roles** on the **IAM roles** tab or **Add users** on the **IAM users** tab, select the principals, and then choose **Apply selection**.

1. Choose **Next**, review your choices, and then choose **Create domain**. Setup does not create a space. For instructions on creating a space in a member account, see [Part 2: Create a space in a member account](#omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account).

1. When domain creation finishes, record your **domain name** and **domain URL**.

### Connect your identity provider
<a name="omni-set-up-omni-for-your-organization-part-1-create-the-domain-organization-administrator-connect-your-identity-provider"></a>

You configure sign-in for your domain through AWS IAM Identity Center, so your team uses the identities you already manage, including an external provider such as Okta or Microsoft Entra ID connected to IAM Identity Center. You configure this at the domain, not per space.

**Important**  
Your IAM Identity Center instance and your domain must be in the **same AWS Region**. If they are not, you cannot configure sign-in for the domain. Your member accounts can still create spaces in other Regions. See [Create a space in a Region where your IAM Identity Center instance is not available](#omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-identity-center-region).

To connect IAM Identity Center when you create the Organization domain, turn on **Enable sign-in with IAM Identity Center** on the **Domain** step of the [CloudWatch Omni setup page](https://setup.cloudwatch-omni.global.app.aws/).

To connect IAM Identity Center after you create the domain:

1. Sign in to the setup page as a domain administrator in the management account. A domain administrator has full administrator access to the domain. The principal that creates the domain becomes a domain administrator automatically. The page that opens shows your Organization domain.

1. In the **IAM Identity Center** section, which reads **Not enabled**, choose **Enable**.

1. (Optional) Choose the IAM Identity Center users and groups that become domain administrators.

1. Choose **Enable IAM Identity Center**.

If you do not connect an identity provider, your team can sign in to Omni using an IAM user or IAM role (for example, through a deep link from the CloudWatch Omni setup page).

### Share the domain with your team
<a name="omni-set-up-omni-for-your-organization-part-1-create-the-domain-organization-administrator-share-the-domain-with-your-team"></a>

Domain setup is complete. Member accounts can now create their own spaces on the [CloudWatch Omni setup page](https://setup.cloudwatch-omni.global.app.aws/), or an organization administrator can create them (see [Option A: Create the space from the management account or a delegated administrator account](#omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-option-a)). An account owner signs in to the setup page with the member account and chooses **Create space**. Each space is automatically linked to this domain.

Share the setup page with account owners who need to create spaces. Share the domain URL (`https://<domain-name>.cloudwatch-omni.global.app.aws`) with people who sign in to Omni.

## Part 2: Create a space in a member account
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account"></a>

Each member account can have **one space** in each Region, and each space is automatically linked to the Organization domain. You can create a member account's space in either of two ways:
+ **Option A:** An organization administrator creates the space from the management account or a delegated administrator account, without signing in to the member account.
+ **Option B:** An account owner signs in to the member account and creates the space there.

### Option A: Create the space from the management account or a delegated administrator account
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-option-a"></a>

With this option, you create the space on the [CloudWatch Omni setup page](https://setup.cloudwatch-omni.global.app.aws/). CloudWatch first creates the IAM roles that Omni needs in the member account. The setup page then uses temporary credentials for that account, called provisioning credentials, to create the space and turn on its Dataset integration.

#### Prerequisites
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-option-a-prerequisites"></a>
+ An Organization domain. For instructions on creating one, see [Part 1: Create the domain (Organization administrator)](#omni-set-up-omni-for-your-organization-part-1-create-the-domain-organization-administrator).
+ A member account that is active in the organization. It can't be the management account.
+ An IAM user or role in the management account or a delegated administrator account that has:
  + A domain admin access grant on the domain.
  + Permission for `cloudwatch:CreateProvisioningRolesForOrganization` and `cloudwatch:GetSpaceCredentialsForOrganization`.

#### Create the space on the CloudWatch Omni setup page
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-option-a-console"></a>

1. Open the [CloudWatch Omni setup page](https://setup.cloudwatch-omni.global.app.aws/).

1. Choose **Set up Omni**, and then sign in to the management account or a delegated administrator account. For the sign-in options, see [Sign in to the CloudWatch Omni setup page](omni-set-up-omni.md#omni-set-up-omni-sign-in-to-the-setup-page).

   Use the IAM user or role that the prerequisites describe.

1. On the domain page, in the **Spaces** section, choose **Create space**.

1. On the **Space** step, in the **Space details** section, for **Space account**, choose the member account. You can also enter its 12-digit account ID.

1. Keep the suggested **Space name** or enter another, and choose the **Space Region**.

1. If cross-Region IAM Identity Center access is on for your domain, keep or choose an **IAM Identity Center Region**. For more information about IAM Identity Center Regions, see [Create a space in a Region where your IAM Identity Center instance is not available](#omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-identity-center-region).

1. (Optional) To choose the permissions that you want for the space, expand **Space permissions**. To review the capabilities that the space turns on and the permissions that alerts use, expand **Review default configurations**.

1. Choose **Next**. On the **Access** step, you're a space admin of the space that you create.

1. Choose **Next**, review your choices, and then choose **Create space**. When setup finishes, the domain page opens and confirms that setup created the space.

If setup fails, see [Troubleshooting space setup](#omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-option-a-troubleshooting).

#### If the member account's Dataset uses a customer managed key
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-option-a-cmk"></a>

If the member account's `default` CloudWatch Dataset in the space's Region is encrypted with a customer managed key, the Dataset integration role needs permission to use that key. The role that CloudWatch creates doesn't include AWS KMS permissions, so you must add them before you turn on the Dataset integration.

Provisioning credentials don't include IAM permissions, so you can't make this change with them. Someone with IAM access in the member account must make it instead, for example by using a role that an organization administrator can assume in that account.

To grant access to the key, add an inline policy to the `CloudWatchOmniDatasetIntegrationRole-Org-{{suffix}}` role that allows `kms:Decrypt` on the key. In the following example policy, replace the Region, account ID, and key ID with your own values.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DecryptDatasetCmk",
      "Effect": "Allow",
      "Action": "kms:Decrypt",
      "Resource": "arn:aws:kms:us-west-2:444455556666:key/1234abcd-12ab-34cd-56ef-1234567890ab",
      "Condition": {
        "StringEquals": {
          "kms:EncryptionContext:aws:cloudwatch:arn": "arn:aws:cloudwatch:us-west-2:444455556666:dataset/default",
          "kms:ViaService": "cloudwatch.us-west-2.amazonaws.com"
        }
      }
    }
  ]
}
```

### Option B: Create the space from the member account
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-option-b"></a>

This option is for **account owners** in member accounts. You create a space in your own account and Region.

#### Prerequisites
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-prerequisites"></a>
+ An Organization domain for your organization. If one doesn't exist, ask an organization administrator to create it. For steps, see Part 1.
+ Permission to create a space. Grant this permission only to administrators.
+ A Region for the space. Each space belongs to one Region. By default, users sign in to a space through IAM Identity Center in the space's Region, so your organization's IAM Identity Center instance must be available there. If it isn't, see [Create a space in a Region where your IAM Identity Center instance is not available](#omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-identity-center-region).

#### Create a space
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-create-a-space"></a>

1. Open the [CloudWatch Omni setup page](https://setup.cloudwatch-omni.global.app.aws/).

1. Choose **Set up Omni**, and then sign in with your member account. For the sign-in steps, see [Sign in to the CloudWatch Omni setup page](omni-set-up-omni.md#omni-set-up-omni-sign-in-to-the-setup-page).

   The domain page shows your organization's domain in a container titled **Sign in to {{domain-name}}**, with **Managed by management account {{account-id}}** under the title.

1. In that container, choose **Create space**.

   If your account already has a space in the domain, choose **Create another space** in the **Space** container instead. If it has more than one space, choose **Create space** in the **Spaces** container.

   The page doesn't offer **Create space** until trusted access for CloudWatch is turned on for your organization. If it's off, ask your organization's administrator to turn it on from the management account.

1. On the **Space** step, in the **Space details** section, enter a **Space name**.

1. For **Space Region**, choose a Region.

   You can't choose a Region that shows one of the following reasons:
   + **Already has a space** – Your account already has a space in the Region.
   + **Not enabled in this account** – Your account hasn't enabled the Region.
   + **Not served by IAM Identity Center** – Your organization's domain signs in with IAM Identity Center, and its IAM Identity Center instance doesn't serve the Region. To use the Region, ask your organization's administrator to replicate IAM Identity Center to it.

1. (Optional) If cross-Region IAM Identity Center access is on for your domain, choose an **IAM Identity Center Region**. See [Create a space in a Region where your IAM Identity Center instance is not available](#omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-identity-center-region).

1. (Optional) To change the IAM roles that the space uses, expand **Space permissions**. To change the settings that setup turns on, expand **Review default configurations**.

1. Choose **Next**.

1. On the **Access** step, you're a space admin of the space that you create.

1. (Optional) To add more space admins, in the **Space admins** section, choose **Add principals**. Select the principals in the **Select principals** dialog box, and then choose **Apply selection**.

1. Choose **Next**, review your choices, and then choose **Create space**. When setup finishes, your space is ready to receive telemetry. For information about the capabilities that setup turns on in your account and Region, see [Capabilities enabled when you create a space](#omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-capabilities-enabled-when-you-create-a-space).

### Create a space in a Region where your IAM Identity Center instance is not available
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-identity-center-region"></a>

A space signs in through IAM Identity Center in a Region where your organization's instance is available: its **primary Region**, or an **additional Region** that the instance is replicated to. By default, a space signs in through its own Region.

If you need a space in a Region where your instance is not available, a domain administrator has two options. The following table compares them.


| Option | Where people sign in | 
| --- | --- | 
| Replicate IAM Identity Center into the space Region (recommended) | In the space's own Region. | 
| Turn on cross-Region IAM Identity Center access | In another Region where the instance is available. This adds the latency of a cross-Region request to sign-in, and sign-in depends on that other Region staying available. | 

#### Replicate IAM Identity Center into the space Region (recommended)
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-identity-center-region-replicate"></a>

Replicate your IAM Identity Center instance into the Region you need. The space then signs in through its own Region, and nothing changes on the domain or the space.

This is the recommended option, because sign-in for the space does not take on the latency of a request to another Region and does not depend on another Region staying available.

For instructions on setting up multi-Region replication, see [Multi-Region replication](https://docs.aws.amazon.com/singlesignon/latest/userguide/multi-region-iam-identity-center.html) in the *AWS IAM Identity Center User Guide*. You cannot create a space in the Region until replication to it finishes.

#### Turn on cross-Region IAM Identity Center access
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-identity-center-region-cross-region"></a>

With cross-Region IAM Identity Center access, you can create a space in a Region where your organization's IAM Identity Center instance is not available. People sign in to that space through a Region where the instance is available, and you do not replicate IAM Identity Center into the space Region.

This is not the recommended option, because sign-in for the space then takes on the latency of a request to another Region and stops working if that Region becomes unavailable.

This setting applies to the whole domain and is **off** by default. It is available for Organization domains only, and only a domain administrator can change it. If you work in a member account, ask a domain administrator to turn it on for you.

To turn on the setting, complete the following steps:

1. Open the [CloudWatch Omni setup page](https://setup.cloudwatch-omni.global.app.aws/).

1. Choose **Set up Omni**, and then sign in to the management account or a delegated administrator account. For the sign-in options, see [Sign in to the CloudWatch Omni setup page](omni-set-up-omni.md#omni-set-up-omni-sign-in-to-the-setup-page).

1. In the **Sign in to {{domain-name}}** container for your Organization domain, choose **Actions**, and then choose **Turn on cross-Region IAM Identity Center access**.

1. In the **Turn on cross-Region IAM Identity Center access?** dialog box, select the acknowledgment check box, and then choose **Turn on**. The setting might take a few minutes to take effect. If creating a space fails right afterward, wait a few minutes and try again.

After the setting is on, whoever creates the space chooses an **IAM Identity Center Region**: the Region that the space uses for sign-in. You can choose any Region where your instance is available and in which CloudWatch Omni is available. Sign-in and access to the space's data go through that Region, and the space's telemetry stays in the space Region.

**Important**  
If a domain administrator later turns off the setting, IAM Identity Center sign-in stops working for each space that signs in through another Region. You also cannot add IAM Identity Center users or groups to those spaces.  
People who are already signed in can keep reading data for up to an hour. Turning the setting back on restores sign-in.

To turn off the setting, on the same **Actions** menu, choose **Turn off cross-Region IAM Identity Center access**.

### Capabilities enabled when you create a space
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-capabilities-enabled-when-you-create-a-space"></a>

Setting up a space turns on the following CloudWatch capabilities in your account and Region. These are telemetry features, not permissions. For the IAM roles that space setup creates, see the "IAM roles created during space setup" section of this page.


| Capability | What it does | Learn more | 
| --- | --- | --- | 
| CloudWatch Dataset integration | Enables forwarding of your logs and traces to the CloudWatch Dataset, which makes them queryable and correlated together in Omni. You do not manage a separate store or change how you manage existing CloudWatch resources such as log groups. | [CloudWatch Omni](cloudwatch-omni.md) | 
| OTel metrics enrichment | Enriches AWS metrics with resource attributes in OpenTelemetry format and makes them queryable with PromQL. | [CloudWatch OTel metrics enrichment](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTelEnrichment.html) | 
| OTel span ingestion | Enables trace and span ingestion so Omni can receive and correlate distributed traces. | [Enable CloudWatch transaction search](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Enable-TransactionSearch.html) | 

These capabilities apply to telemetry received after you complete space setup. Enabling these capabilities does not incur charges on its own. Costs begin when telemetry flows through them. See [Amazon CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/).

On the first enablement, Omni backfills your space with up to 7 days of existing CloudWatch logs and traces. Telemetry older than 7 days, and data encrypted with a customer managed AWS KMS key, are not included in the backfill.

### IAM roles created during space setup
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-iam-roles-created-during-space-setup"></a>

Space setup creates the following IAM roles in the account that holds the space. Omni uses these roles to read and correlate your telemetry:
+ `CloudWatchOmniSpaceDataAccessRole` — Omni assumes this role to manage your space, query telemetry, and configure integrations.
+ `CloudWatchOmniDatasetIntegrationExecutionRole` — CloudWatch assumes this role to make your telemetry available in Omni through the Dataset.
+ `AgentCoreEvaluationRole` — Amazon Bedrock AgentCore assumes this role to run online AI agent evaluations on your telemetry. This role is optional: during setup you keep the default role, choose an existing role, or opt out. See [Online evaluations](omni-agents-online-evaluations.md).

When an organization administrator creates the space for you, CloudWatch creates these same three roles, from role templates that AWS owns, under the `/service-role/` path. Their names include `-Org-` and a suffix that identifies the setup request. CloudWatch also creates one additional role, `CloudWatchOmniProvisioningRole`, which is what lets the management account or a delegated administrator account create the space on your behalf. CloudWatch creates that role once per account and reuses it for later requests. See [Service roles used for setup](omni-identity-and-access-management-for-cloudwatch-omni.md#omni-identity-and-access-management-for-cloudwatch-omni-service-roles-used-for-setup) and [Permissions in CloudWatchOmniProvisioningPolicy](omni-iam-policies-to-use-cloudwatch-omni.md#omni-iam-policies-to-use-cloudwatch-omni-permissions-in-cloudwatchomniprovisioningpolicy).

### Centralize telemetry across accounts and Regions
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-centralize-telemetry-across-accounts-and-regions"></a>

If your workloads span several AWS accounts, you can aggregate telemetry from those accounts into the account and Region that hosts your space. After centralization, you can monitor and investigate your telemetry across all of the source accounts and Regions from the same space.

You aggregate telemetry by creating [CloudWatch centralization rules](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatchLogs_Centralization.html). A centralization rule specifies the **source accounts** and **source Regions** to collect from, and the **destination account** and Region to replicate into. Set the destination to the account and Region that hosts your space. Centralization rules require AWS Organizations and must be created from the management account or by a delegated administrator.

You can create centralization rules before or after you create the space. Centralized telemetry is available in the space after both the space and the rule are active.

For setup instructions, see [Cross-account cross-Region log centralization](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatchLogs_Centralization.html) and [Cross-account cross-Region metrics centralization](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatchMetrics_Centralization.html).

### What centralization adds to your space
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-what-centralization-adds-to-your-space"></a>
+ **Logs and metrics from all source accounts and Regions in one place** — Analyze and act on telemetry across all your accounts and Regions from the centralized account. See [Explore and query your telemetry](omni-explore-and-query-your-telemetry.md) and [Alerts](omni-alerts.md).
+ **Application map spans accounts** — The application map includes services discovered from all source accounts (when Context Graph is enabled as part of your centralization rules), so you see cross-account dependencies. See [Monitor applications](omni-monitor-applications-with-the-application-map.md).

### What to know
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-what-to-know"></a>
+ **Centralization does not backfill** — Only telemetry generated after the centralization rule is active is replicated to the destination.
+ **Cross-space queries are not supported** — Each space sees the telemetry centralized into its own account and Region. If you need to query across accounts, centralize their telemetry into one account rather than creating separate spaces.
+ **Trace centralization requires Transaction Search enablement for each source account** — To centralize traces, enable Transaction Search in all your source accounts. Trace centralization then happens automatically when logs centralization is enabled.
+ **Costs** — Centralization replicates telemetry into the destination account. Standard CloudWatch pricing applies to the replicated data. See [Amazon CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/).

### Configure encryption (optional)
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-configure-encryption-optional"></a>

By default, Omni manages the encryption of the data it stores for your space. To control encryption with your own key, configure a customer managed AWS KMS key on the space (when you create the space, or later by updating the space's encryption configuration).

The key must meet these requirements:
+ A symmetric encryption key (`ENCRYPT_DECRYPT` key usage), and enabled.
+ In the same AWS account and Region as the space.
+ The identity attaching the key must have `kms:Decrypt` and `kms:GenerateDataKey` permission on it. Both are checked when you attach the key, so a key granting only one is rejected at attach time rather than failing later on reads or writes. The error names the missing permission.

Data Omni stores for your space, such as dashboards, is encrypted under the key.

The key's own key policy must also allow CloudWatch Omni to use the key. For the statements the service needs and a complete sample key policy, see [Data encryption in CloudWatch Omni](omni-data-encryption-in-cloudwatch-omni.md).

### Troubleshooting space setup
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-option-a-troubleshooting"></a>

The following table lists common errors when an organization administrator creates a member account's space, and how to fix them. For each problem, the table gives the [CloudWatch Omni setup page](https://setup.cloudwatch-omni.global.app.aws/) message and, where one applies, the API and AWS CLI error.


| Problem | Cause and fix | 
| --- | --- | 
| Create space is unavailable, or setup stops. The page says You're not a domain admin, so you can't create a space in a member account. The API and the AWS CLI return AuthorizationException, which says that the caller doesn't have an ADMIN access grant on the domain. | Ask a domain admin to add your IAM user or role in the Domain admins section of the domain page. New domain admin access grants might take a few minutes to take effect. Wait a few minutes, reload the setup page, and then try again. | 
| The Space account field says Account {{account-name}} isn't in your organization or Account {{account-name}} isn't active. The API and the AWS CLI return AuthorizationException, which says that the target account isn't a member of the organization, or is suspended. | Choose an active member account. | 
| Setup stops and says CloudWatch Omni couldn't use its service-linked role in account {{account-name}}, so it couldn't create the space's IAM roles there. The API and the AWS CLI return ValidationException, which says that CloudWatch can't assume the CloudWatch Omni service-linked role in the target account. | Turn on trusted access between AWS Organizations and CloudWatch, and then choose Retry setup. | 
| Setup stops and says The IAM role {{role-name}} already exists in account {{account-name}}, and CloudWatch Omni didn't create it. The API and the AWS CLI return ConflictException, which says that a role already exists but wasn't created by CloudWatch for this organization. | Make sure that nothing uses the role that the message names. Delete the role in IAM in the member account, and then choose Retry setup. | 
| Setup stops and says Account {{account-name}} has reached its limit of IAM roles that CloudWatch Omni creates for spaces. It can also say Account {{account-name}} has reached an IAM quota. The API and the AWS CLI return ServiceQuotaExceededException. | The member account has reached a limit of IAM roles, or of the IAM roles that CloudWatch Omni creates for spaces. The API error message names the type of role. In IAM in the member account, delete the roles of that type that nothing uses, and then choose Retry setup. | 
| Setup stops with a message in the Space Region or IAM Identity Center Region field. The message says The provisioning role in account {{account-name}} couldn't check that your organization's IAM Identity Center serves {{region}}. It then asks you to choose another Region. The API and the AWS CLI return ValidationException, which says that CreateSpace is unable to validate IAM Identity Center availability for the Region. | Your IAM Identity Center instance isn't available in the IAM Identity Center Region that you chose for the space. In the field that shows the message, choose another Region, or add the Region to your instance. Then choose Retry setup. | 
| Setup stops and says CloudWatch Omni created the IAM roles in account {{account-name}}, but couldn't use its provisioning role there yet. | New IAM roles might take a few minutes to take effect. Wait a few minutes, and then choose Retry setup. | 
| The domain page shows Space {{space-name}} created in account {{account-name}} and says Your space is ready, but these steps didn't finish. | Some setup steps failed after the space was created. Choose Try these steps again to repeat only the incomplete steps, or choose View {{space-name}} to finish them later. | 

### Next steps
<a name="omni-set-up-omni-for-your-organization-part-2-create-a-space-in-a-member-account-next-steps"></a>
+ **Send telemetry** from your applications or agents. See [Send telemetry to CloudWatch Omni](omni-send-telemetry.md).
+ **Add your team** and choose what each person can do. See [Control access to your space](omni-control-access-to-your-space.md).