

# Getting started

This walkthrough takes you from a new account to your first pull requests in the AWS Transform web application. Analyses run with nothing to deploy, except security analyses, which need a stack in your account. To work from the CLI or your IDE instead, see [Developer tools](ct-developer-tools.md).

## Before you begin
<a name="ct-prerequisites"></a>
+ Your IAM user or role has the AWS managed policy `AWSTransformCustomFullAccess`.
+ You sign in to the AWS Management Console with IAM credentials. Continuous modernization doesn't appear when you sign in with IAM Identity Center.

## Step 1: Turn on the web application
<a name="ct-gs-enable"></a>

Skip this step if your account already uses the AWS Transform web application.

1. Sign in to the AWS Management Console. In the search bar, enter **AWS Transform**, and then choose **AWS Transform** under **Services**.  
![The AWS Management Console search bar with AWS Transform entered, and AWS Transform listed first under Services.](https://docs.aws.amazon.com/transform/latest/userguide/images/cmod-console-search.png)

1. In the **Get started** panel, choose **Enable web application**.  
![The AWS Transform console page for an account that has not enabled the web application. The Get started panel has an Enable web application button.](https://docs.aws.amazon.com/transform/latest/userguide/images/cmod-console-enable-web-app.png)

1. Choose **Quick start**, and then choose **Enable**. Quick start sets up IAM-only user access, an AWS managed encryption key, and AWS Transform managed storage. To choose your own identity, encryption, or storage settings, choose **Manual setup** instead.  
![The Enable web application page with Quick start selected. It lists IAM-only user access, an AWS managed encryption key, and AWS Transform managed storage, and has an Enable button.](https://docs.aws.amazon.com/transform/latest/userguide/images/cmod-enable-web-app-quick-start.png)
**Important**  
You can't change user access after setup, and changing the encryption key can make existing data inaccessible.

1. The **Service management** page opens and shows **Web application is ready**. It lists your **Web application URL (with IAM)**. Share this URL with your team.

## Step 2: Open continuous modernization
<a name="ct-gs-open"></a>

1. Open the web application. Choose the **Web application URL (with IAM)** on the **Service management** page, or choose **Go to web application** on the AWS Transform console page.

1. On the web application home page, choose **Continuous modernization**.  
![The AWS Transform web application home page, asking What do you want to do today, with tiles for Continuous modernization, Modernize Windows Apps, Modernize Mainframe Apps, Assess Infrastructure, and Migrate workloads.](https://docs.aws.amazon.com/transform/latest/userguide/images/cmod-web-app-home.png)

1. If your account has no analyses yet, choose **Get started**. The **Set up continuous modernization** page opens.  
![The continuous modernization page for a new account. It says See what needs modernizing across your repositories, in minutes, lists two steps, Connect your source and Schedule and run analyses, and has a Get started button.](https://docs.aws.amazon.com/transform/latest/userguide/images/cmod-get-started-landing.png)

## Step 3: Connect your repositories
<a name="ct-gs-connect"></a>

Under **Connect your repositories**, do the following. Nothing in your repositories is changed.

1. Choose a **Provider**: GitHub, GitLab, or Bitbucket.

1. Enter a **Source name**. This is how the connection appears in AWS Transform.

1. Under **How to connect**, choose one of the following:
   + **Sign in with GitHub** (recommended) – Choose **Connect to GitHub**. GitHub opens in a new tab. Approve the AWS Connector app, and then choose your organization and the repositories that AWS Transform can access. There's no token to create or rotate.
   + **Personal access token** – For organizations that don't allow app installs. Paste a personal access token (classic) with the `repo` and `workflow` scopes. AWS Transform verifies the token, shows how many repositories it can access, and stores it encrypted in your account. Optionally, enter an **Organization**. Leave it blank to use every repository that the token can access.

1. Under **Repositories**, AWS Transform lists every repository that the connection can see. To analyze only some of them, choose **Edit**.

![The Connect your repositories section with Personal access token selected. It shows the Source name, an optional Organization, and the Personal access token field being verified.](https://docs.aws.amazon.com/transform/latest/userguide/images/cmod-setup-connect-token.png)


## Step 4: Choose what keeps running, and begin
<a name="ct-get-started-web"></a>

1. Under **Keep them continuously modern**, review the two things that AWS Transform watches. The defaults work for most teams:
   + **Resolve AWS Health notices** – Runs the AWS Health readiness analysis weekly, so that each AWS Health planned lifecycle event is traced to the code behind it.
   + **Your estate** – Runs Tech debt (comprehensive) weekly and Modernization readiness monthly, across every repository.

   To change how often an analysis runs or when runs start, or to add Graviton readiness or Agentic readiness, choose **Change**.  
![The Keep them continuously modern section, with Resolve AWS Health notices and Your estate, each with a Change link, followed by Additional settings and the Begin continuous analysis button.](https://docs.aws.amazon.com/transform/latest/userguide/images/cmod-setup-keep-modern.png)

1. (Optional) Expand **Additional settings** to change where analyses run and how pull requests are named and signed.

1. Choose **Begin continuous analysis**.

The **Analyses** tab opens. It lists the analyses that started, running on AWS managed infrastructure, and a schedule for each. Each schedule repeats at about the time of day that you began, on UTC days. On the **Analyses** tab, the AWS Health readiness analysis is listed as **Health analysis**.

![The Analyses tab after setup. A notification says that Health analysis, Tech debt (comprehensive), and Modernization readiness started. All three analyses are running on AWS managed infrastructure, each with a schedule.](https://docs.aws.amazon.com/transform/latest/userguide/images/cmod-analyses-started.png)


## Next steps
<a name="ct-gs-next-steps"></a>
+ **Review findings and remediate them** – See [Remediating grouped findings with remediation plans](ct-remediation-plans.md). Remediation needs a stack in your account. See [Infrastructure](ct-working-with.md#ct-infrastructure).
+ **Add more sources or analyses** – See [Working with continuous modernization](ct-working-with.md).
+ **Act on AWS Health notices** – See [Upgrading resources in AWS Health planned lifecycle events](ct-aws-health.md).
+ **Automate from your IDE or CI** – See [Developer tools](ct-developer-tools.md).