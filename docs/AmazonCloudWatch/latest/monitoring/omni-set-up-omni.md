

# Set up Omni

Setting up CloudWatch Omni involves two steps: creating a **domain** (the identity and access boundary for your organization) and creating a **space** (where you work with your telemetry). Depending on your scenario, these steps might happen together in one session or separately across teams.

**Note**  
Enabling Omni does not change or disable anything in CloudWatch. Your existing metrics, logs, alarms, dashboards, and Logs Insights queries keep working.

## Choose your setup path
<a name="omni-set-up-omni-choose-your-setup-path"></a>

How you set up Omni depends on whether you work in a single AWS account or across an AWS Organization.

![With an account-level domain, the domain serves one account, and Region 1 and Region 2 in that account each hold one space reading its own CloudWatch Dataset. With an organization-level domain, one domain serves several accounts: Account A holds a space in Region 1 and in Region 2, and Account B holds a space in Region 1, each reading its own CloudWatch Dataset. There is one space per account and Region.](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/images/omni-setup-domain-modes-compare-reskin.png)



| Capability | Single account | Multiple accounts (AWS Organizations) | 
| --- | --- | --- | 
| Single sign-in URL for your organization | Per account | Yes | 
| Member accounts create spaces without additional domain setup | No — each account creates its own domain | Yes | 
| Centralized identity provider configuration (IAM Identity Center) | Yes — configured per domain | Yes — configured once for the organization | 
| Multiple spaces across accounts share one domain | No | Yes | 
| Accounts that can create this domain | Any individual AWS account | AWS Organizations management account | 

Choose **single account** setup if you operate in one AWS account. Choose **organization** setup if you use multiple AWS accounts and want a single entry point.

### Single account
<a name="omni-set-up-omni-single-account"></a>

You create an Account domain and a space together in your AWS account.

For instructions, see [Set up Omni for a single account](omni-set-up-omni-for-a-single-account.md).

### Multiple accounts (AWS Organizations)
<a name="omni-set-up-omni-multiple-accounts-organizations"></a>

An administrator creates the domain once from the management account. Any member account can then create its own space, which is automatically linked to the domain.

This path requires **trusted access** between AWS Organizations and CloudWatch. You don't have to turn on trusted access first. If it's off for your organization, the CloudWatch Omni setup page turns it on before it creates the Organization domain. When the setup page turns on trusted access, it also turns on trusted access for AWS Config and telemetry configuration auditing. In the same step, it creates the CloudWatch service-linked roles in the management account if they're missing.

For prerequisites and instructions, see [Set up Omni for your organization](omni-set-up-omni-for-your-organization.md).

#### Your organization already has a domain
<a name="omni-set-up-omni-your-organization-already-has-a-domain"></a>

If an Organization domain already exists for your AWS Organization, you do not need to create a domain. Your account is already linked. Skip to space setup in [Set up Omni for your organization](omni-set-up-omni-for-your-organization.md).

## Sign in to the CloudWatch Omni setup page
<a name="omni-set-up-omni-sign-in-to-the-setup-page"></a>

You create and manage Omni domains and spaces on the [CloudWatch Omni setup](https://setup.cloudwatch-omni.global.app.aws/) website. Open the website, choose **Set up Omni**, and then choose how you sign in to your AWS account:
+ **Existing federated identity session** or **Existing IAM Identity Center session** – First open the AWS Management Console for the account in the same browser, from your company sign-in page or your AWS access portal. Then choose **Continue**.
+ **Root user or IAM user** – Choose **Continue to AWS sign-in**, and then sign in.

After you sign in, setup starts if your account and its organization have no domain. Otherwise, your domain page opens.

## After setup
<a name="omni-set-up-omni-after-setup"></a>

After you complete either setup path:
+ Send telemetry from your applications or agents. See [Send telemetry to CloudWatch Omni](omni-send-telemetry.md).
+ Add your team and choose what each person can do. See [Control access to your space](omni-control-access-to-your-space.md).
+ Bring telemetry from more than one account into your space. See the centralization section of [Set up Omni for your organization](omni-set-up-omni-for-your-organization.md).
+ Work with Omni from the AI coding agent you already develop with. See [Use Omni skills](omni-use-omni-skills.md).