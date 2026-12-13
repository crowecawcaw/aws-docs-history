

# Set up Omni for a single account

Use this guide to set up CloudWatch Omni in a single AWS account. You create an account-level domain and its first space together in one session on the [CloudWatch Omni setup page](https://setup.cloudwatch-omni.global.app.aws/). When you finish, you have a working Omni space ready to receive telemetry.

If your organization uses multiple AWS accounts, see [Set up Omni for your organization](omni-set-up-omni-for-your-organization.md) instead.

## Prerequisites
<a name="omni-set-up-omni-for-a-single-account-prerequisites"></a>
+ An AWS account and an identity that can sign in to the [CloudWatch Omni setup page](https://setup.cloudwatch-omni.global.app.aws/). You can sign in as the account's root user or an IAM user, or as a federated identity or IAM Identity Center user that has an AWS Management Console session open in the browser that you use for setup.
+ Permission to enable Omni and create a domain and space. Grant this to administrators only.
+ An AWS Region where Omni is available and that your account has enabled. During setup, you choose this Region as the **Domain Region**. Setup creates your domain and its first space in this Region. You can't change the Region of a domain or a space after you create it. For information about the Regions where Omni is available, see [Supported Regions for CloudWatch Omni](omni-supported-regions.md).
+ If you plan to use IAM Identity Center for sign-in, its instance must be in the same AWS Region as your domain.

## Choose your domain name
<a name="omni-set-up-omni-for-a-single-account-choose-your-domain-name"></a>

Your domain name becomes part of a URL your whole team uses, and it identifies your organization in Omni.

The name must meet these requirements:
+ 3–63 characters using lowercase letters, numbers, and hyphens.
+ Must start and end with a letter or number.
+ Cannot contain consecutive hyphens.
+ Certain names are reserved, including AWS service names, Region-like names, and names beginning with `aws-`, `amazon-`, `cloudwatch-`, or `omni-`.
+ Must be unique across all CloudWatch domains.

After you create the domain, it is reachable at `https://<domain-name>.cloudwatch-omni.global.app.aws`.

## Set up your domain and space
<a name="omni-set-up-omni-for-a-single-account-set-up-your-domain-and-space"></a>

On the CloudWatch Omni setup page, you create your account-level domain and its first space together in one session.

1. Open the [CloudWatch Omni setup page](https://setup.cloudwatch-omni.global.app.aws/).

1. Choose **Set up Omni**, and then sign in to your AWS account. For the sign-in options, see [Sign in to the CloudWatch Omni setup page](omni-set-up-omni.md#omni-set-up-omni-sign-in-to-the-setup-page).

   If your account has no domain, the page opens **Create your domain and space** on its **Domain** step.

1. For **Domain type**, choose **Account-level domain**.

1. For **Domain URL**, keep the suggested name or enter another. The page suggests a name from your account alias or account name. For the naming rules, see [Choose your domain name](#omni-set-up-omni-for-a-single-account-choose-your-domain-name).

1. For **Domain Region**, choose the Region where your telemetry is. Setup creates your domain and its first space in this Region, and sign-in to your domain starts there. You can't change the Region of the domain later.

1. (Optional) To let your team sign in with IAM Identity Center, in the **IAM Identity Center** section, turn on **Enable sign-in with IAM Identity Center**. If the account can use more than one instance, choose the **IAM Identity Center instance**.

1. Choose **Next**. On the **Space** step, in the **Space details** section, keep the suggested **Space name** or enter another. The **Space Region** is the Region that you chose for **Domain Region**. To change it, choose **Change Domain Region**.

1. (Optional) Expand **Space permissions** to keep or change the IAM roles that Omni uses. By default, Omni creates the IAM roles it needs on your behalf. The section holds these settings:
   + **Space access role**: choose **Create default role** or **Use another role**. For the default role, expand **Additional space access role permissions** to choose the extra capabilities that the role allows. All of them are selected by default.
   + **Provide Bedrock AgentCore online evaluations role**: on by default. When it is on, choose **Create default role** or **Use another role** for the role that Amazon Bedrock AgentCore assumes to run your online evaluations. To opt out, turn it off.
   + **Dataset execution role**: appears when dataset integration is not on yet in the Region. Omni creates this role, and you cannot choose another one.
   + **Create Experiments execution role**: on by default, so Omni creates the role that CloudWatch assumes to run your experiments. If you manage your own role, turn it off.

   For more information about the space access, dataset execution, online evaluations, and Experiments execution roles, see [IAM roles created during setup](#omni-set-up-omni-for-a-single-account-iam-roles-created-during-setup).

1. (Optional) Expand **Review default configurations** to check or change the capabilities that the space turns on and the permissions that alerts use. Each setting starts on its recommended default.

1. Choose **Next**. On the **Access** step, you are a space admin of the space that you create. If you signed in with an IAM role or as an IAM user, **Space admins** lists you first, marked **You**.

1. (Optional) To add more space admins, choose **Add principals**, select the principals, and then choose **Apply selection**.

1. Choose **Next**, review your choices, and then choose **Create domain and space**.

When setup finishes, your space is ready to receive telemetry. For information about the capabilities that setup turns on in your account and Region, see [Capabilities enabled when you create a space](#omni-set-up-omni-for-a-single-account-capabilities-enabled-when-you-create-a-space).

## Connect your identity provider (optional)
<a name="omni-set-up-omni-for-a-single-account-connect-your-identity-provider-optional"></a>

You configure sign-in for your domain through AWS IAM Identity Center, so your team can use the identities you already manage, including an external provider such as Okta or Microsoft Entra ID connected to IAM Identity Center. You configure this at the domain, not per space.

**Important**  
Your IAM Identity Center instance and your domain must be in the **same AWS Region**. If they are not, you cannot configure sign-in for the domain. Enable [IAM Identity Center multi-Region replication](https://docs.aws.amazon.com/singlesignon/latest/userguide/multi-region-iam-identity-center.html) to include the Region in which your Omni space is hosted.

To connect IAM Identity Center when you create your domain, turn on **Enable sign-in with IAM Identity Center** on the **Domain** step of the [CloudWatch Omni setup page](https://setup.cloudwatch-omni.global.app.aws/).

To connect IAM Identity Center later, sign in to the setup page. On the domain page, choose **Enable** next to **IAM Identity Center**. Optionally, in the **Space admins** section, choose **Add principals** to add IAM Identity Center users and groups as space admins. Then choose **Enable IAM Identity Center**.

If you do not connect an identity provider, your team can sign in to Omni using an IAM user or IAM role (for example, through a deep link from the CloudWatch Omni setup page).

## Capabilities enabled when you create a space
<a name="omni-set-up-omni-for-a-single-account-capabilities-enabled-when-you-create-a-space"></a>

Setting up a space enables the following CloudWatch capabilities in your account and Region. You choose the optional capabilities during setup.


| Capability | What it does | Learn more | 
| --- | --- | --- | 
| CloudWatch Dataset integration | Enables forwarding of your logs and traces to the CloudWatch Dataset, which makes them queryable and correlated together in Omni. You do not manage a separate store or change how you manage existing CloudWatch resources such as log groups. | [CloudWatch Omni](cloudwatch-omni.md) | 
| OTel metrics enrichment | Enriches AWS metrics with resource attributes in OpenTelemetry format and makes them queryable with PromQL. | [CloudWatch OTel metrics enrichment](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTelEnrichment.html) | 
| OTel span ingestion | Enables trace and span ingestion so Omni can receive and correlate distributed traces. | [Enable CloudWatch transaction search](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Enable-TransactionSearch.html) | 

These capabilities apply to telemetry received after you complete space setup. Enabling OTel metrics enrichment and Transaction Search follows existing pricing for those capabilities. See [Amazon CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/).

On the first enablement, Omni backfills your space with up to 7 days of existing CloudWatch logs and traces. Telemetry older than 7 days, and data encrypted with a customer managed AWS KMS key, are not included in the backfill.

## IAM roles created during setup
<a name="omni-set-up-omni-for-a-single-account-iam-roles-created-during-setup"></a>

Space setup creates the following IAM roles in your account. Omni uses these roles to read and correlate your telemetry. Setup adds a numeric suffix to each role name.


| IAM role | Purpose | 
| --- | --- | 
| CloudWatchOmniSpaceAccessRole | Assumed by Omni to manage your space, query telemetry, and configure integrations. | 
| CloudWatchOmniDatasetIntegrationExecutionRole | Assumed by CloudWatch to make your telemetry available in Omni through the Dataset. | 
| AgentCoreEvaluationRole | Assumed by Amazon Bedrock AgentCore to run online AI agent evaluations on your telemetry. This role is optional: during setup you keep the default role, choose an existing role, or opt out. See [Online evaluations](omni-agents-online-evaluations.md). | 
| CloudWatchOmniExperimentsRole | Assumed by CloudWatch to start and follow an experiment's hosted runs in Amazon Bedrock AgentCore and to write their records to your results log group. Setup creates it under the /service-role/ path unless you turn off Create Experiments execution role. | 

For the trust policies of these roles, see [Cross-service confused deputy prevention](omni-cross-service-confused-deputy-prevention.md).

## Configure encryption (optional)
<a name="omni-set-up-omni-for-a-single-account-configure-encryption-optional"></a>

By default, Omni manages the encryption of the data it stores for your space. To control encryption with your own key, configure a customer managed AWS KMS key on the space (when you create the space, or later by updating the space's encryption configuration).

The key must meet these requirements:
+ A symmetric encryption key (`ENCRYPT_DECRYPT` key usage), and enabled.
+ In the same AWS account and Region as the space.
+ The identity attaching the key must have `kms:Decrypt` and `kms:GenerateDataKey` permission on it. Both are checked when you attach the key, so a key granting only one is rejected at attach time rather than failing later on reads or writes. The error names the missing permission.

Data Omni stores for your space, such as dashboards, is encrypted under the key.

The key's own key policy must also allow CloudWatch Omni to use the key. For the statements the service needs and a complete sample key policy, see [Data encryption in CloudWatch Omni](omni-data-encryption-in-cloudwatch-omni.md).

## Next steps
<a name="omni-set-up-omni-for-a-single-account-next-steps"></a>

You now have a working Omni space.
+ **Send telemetry** from your applications or agents. See [Send telemetry to CloudWatch Omni](omni-send-telemetry.md).
+ **Add your team** and choose what each person can do. See [Control access to your space](omni-control-access-to-your-space.md).