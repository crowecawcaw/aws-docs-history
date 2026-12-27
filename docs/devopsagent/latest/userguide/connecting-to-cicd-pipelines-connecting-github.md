

# Connecting GitHub

GitHub integration enables AWS Ops Agent to access code repositories and receive deployment events during incident investigations. This integration follows a two-step process: account-level registration of GitHub, followed by connecting specific repositories to individual Agent Spaces.

AWS Ops Agent supports GitHub.com (SaaS), GitHub Enterprise Cloud with data residency (`*.ghe.com`), and GitHub Enterprise Server (self-hosted) instances.

You can register GitHub in two ways. **App registration** installs the AWS DevOps Agent GitHub App in your account or organization. The GitHub App supports webhooks and fine-grained permissions, and we recommend it for most use cases. **Personal access token** authenticates with a token from your GitHub account. Use it for individual access when you do not need webhook-based features. For more information, see [Registering GitHub with a personal access token](#registering-github-with-a-personal-access-token).

With **App registration**, you can also register a GitHub App that you own. AWS Ops Agent creates this private app in your GitHub account or organization. For more information, see [Registering GitHub with a custom GitHub App](#registering-github-with-a-custom-github-app).

## Prerequisites
<a name="prerequisites"></a>

Before you connect GitHub, confirm that you meet the following prerequisites:
+ You have access to the AWS Ops Agent admin console.
+ Your AWS Identity and Access Management (IAM) identity has the permissions to register GitHub and to add repositories. If you use a least-privilege identity, include `aidevops:InitiateServiceRegistration` for the **Submit** step. Registration is an administrative task, and the [Operator policy](aws-devops-agent-security-devops-agent-iam-permissions.md#operator-policy) example does not include this action. Also include `aidevops:SearchServiceAccessibleResource` for the step that adds repositories. The Operator and Read-only policy examples include that action. For more information, see [Agent Space management actions](aws-devops-agent-security-devops-agent-iam-permissions.md#agent-space-management-actions).
+ You have a GitHub user account or organization with admin permissions.
+ For App registration, you have authorization to install GitHub Apps in your account or organization.
+ For personal access token registration, you have a personal access token with the permissions described in [Creating a personal access token](#creating-a-personal-access-token).

For GitHub Enterprise Server, also confirm the following:
+ You have a GitHub Enterprise Server instance (version 3.x or later) that is accessible over HTTPS.
+ You have the HTTPS URL of your GitHub Enterprise Server instance (for example, `https://github.example.com`).
+ (Optional) You have a private connection, if your GitHub Enterprise Server instance is not publicly accessible.

For GitHub Enterprise Cloud with data residency, also confirm the following:
+ You have a GitHub Enterprise Cloud organization with data residency enabled, hosted on your dedicated `*.ghe.com` subdomain.
+ You have organization admin permissions, including permission to create and install GitHub Apps.
+ You have the HTTPS URL of your data residency instance (for example, `https://octocorp.ghe.com`).

## Registering GitHub (account-level)
<a name="registering-github-account-level"></a>

GitHub is registered at the AWS account level and shared among all Agent Spaces in that account. Each registration corresponds to one GitHub user, one organization, or one GitHub Enterprise Server instance.

### Step 1: Navigate to pipeline providers
<a name="step-1-navigate-to-pipeline-providers"></a>

1. Sign in to the AWS Management Console

1. Navigate to the AWS Ops Agent console

1. Go to the **Capabilities** tab

1. In the **Pipeline** section, choose **Add**

1. Select **GitHub** from the list of available providers

If GitHub hasn't been registered yet, you'll be prompted to register it first.

### Step 2: Choose connection type
<a name="step-2-choose-connection-type"></a>

On the **Register GitHub account / organization** screen, under **Connection type**, choose how AWS Ops Agent connects to GitHub:
+ **App registration** (recommended) – Install the AWS DevOps Agent GitHub App in your account or organization. The GitHub App supports webhooks and fine-grained permissions. Continue with [Step 3](#step-3-configure-the-github-app-registration).
+ **Personal access token** – Authenticate with a personal access token from your GitHub account. This option provides individual access and does not support webhooks. Skip the remaining steps in this section and see [Registering GitHub with a personal access token](#registering-github-with-a-personal-access-token).

### Step 3: Configure the GitHub App registration
<a name="step-3-configure-the-github-app-registration"></a>

Select whether you're connecting as a user or organization:
+ **User** – Your personal GitHub account with a username and profile
+ **Organization** – A shared GitHub account where multiple people can collaborate across many projects at once. If you select **Organization**, enter the GitHub organization name. The name must match your GitHub organization name exactly, because you must authorize and install the app on that organization in the following steps.

Select the **GitHub App permissions** for your GitHub App. The permission level determines the actions the GitHub App can perform in your repository:
+ **Read and write** (default): The GitHub App requests both read and write permissions. This enables all features. Ops Agent can post inline pull request comments, propose fixes, and trigger workflows.
+ **Read-only**: The GitHub App requests only read permissions. Ops Agent can view code and pull requests but cannot post comments, propose fixes, or trigger workflows.
+ **Custom app**: AWS Ops Agent creates a private GitHub App in your GitHub account or organization. You own the app and choose its access level when GitHub creates it. For the remaining steps, see [Registering GitHub with a custom GitHub App](#registering-github-with-a-custom-github-app).

#### Verification method
<a name="verification-method"></a>

Under **Verification method**, choose how AWS Ops Agent confirms that the GitHub App is installed in the account or organization you specified:
+ **Browser-based callback** (default) – After you choose **Submit**, AWS Ops Agent redirects you to GitHub to authorize the GitHub App and, if needed, install it. Continue with [Step 4](#step-4-set-up-the-github-app).
+ **Verify with a personal access token** – Enter a personal access token. AWS Ops Agent uses the token once to confirm that the GitHub App is installed in the account or organization you specified, and then discards it. The token is not stored. Registration completes when you choose **Submit**, with no redirect to GitHub.

Use **Verify with a personal access token** when the GitHub App is already installed. For example, use it when you connect the same organization from another AWS account or Region. If the GitHub App is not installed yet, register with **Browser-based callback** first.

The verification token needs the following permissions:
+ For an organization, the token owner must be an organization owner. The token also needs organization read permission. For a classic token, use the `read:org` scope. For a fine-grained token, use the **Administration: Read-only** organization permission.
+ For a personal account, the token needs no additional scopes.

**Note**  
Verification with a personal access token is available only for GitHub.com. For GitHub Enterprise Server and GitHub Enterprise Cloud with data residency, use **Browser-based callback**.

If you are connecting to a GitHub Enterprise Server instance, choose **Use GitHub Enterprise** and enter the HTTPS URL of your instance (for example, `https://github.example.com`).

If your GitHub Enterprise Server instance is not publicly accessible, you can optionally configure a private connection to allow AWS Ops Agent to securely reach your instance. For more information, see [Connecting to privately hosted tools](configuring-integrations-and-knowledge-connecting-to-privately-hosted-tools.md).

**Note**  
** Do not include `/api/v3` or any trailing path in the URL — enter only the base URL.

For GitHub Enterprise Cloud with data residency, choose **Use GitHub Enterprise** and enter the HTTPS URL of your data residency instance (for example, `https://octocorp.ghe.com`).

### Step 4: Set up the GitHub App
<a name="step-4-set-up-the-github-app"></a>

Choose **Submit** to begin the app setup process. The next steps differ depending on whether you connect to GitHub.com, GitHub Enterprise Server, or GitHub Enterprise Cloud with data residency.

If you chose **Verify with a personal access token** in Step 3, registration completes without a redirect. Skip Step 4 and Step 5.

If you chose **Custom app** in Step 3, see [Creating a custom GitHub App](#creating-a-custom-github-app) instead of Step 4.

#### For GitHub.com
<a name="for-githubcom"></a>

1. GitHub redirects you to sign in and authorize AWS Ops Agent.

1. Review the authorization request and authorize AWS Ops Agent.

1. After you authorize, AWS Ops Agent completes the registration. If the GitHub App is not yet installed on the account or organization you specified, you continue to the installation page (see Step 5). If the app is already installed, registration completes without reinstalling it.

1. After installation, AWS Ops Agent receives events from your connected repositories, including deployment events.

**Note**  
** You must authorize and install the app on the same User or Organization you specified during registration. If you authorize or install on a different account or organization, registration fails and you must restart the process, selecting the correct account or organization.

**Note**  
** AWS Ops Agent uses a separate GitHub App for each permission level (Read and write, and Read-only), and each app is authorized independently. GitHub remembers an authorization until you revoke it under Settings > Applications > Authorized GitHub Apps. If you previously authorized the app at this permission level, GitHub might skip the authorization screen. If you change the permission level, GitHub prompts you to authorize the corresponding app the first time.

#### For GitHub Enterprise Server and GitHub Enterprise Cloud with data residency
<a name="for-github-enterprise-server-and-github-enterprise-cloud-with-data-residency"></a>

GitHub Enterprise Server and GitHub Enterprise Cloud with data residency both use the GitHub App Manifest flow, which automatically sets up a new GitHub App on your instance. During setup, your browser is redirected twice: once to your instance and once back to AWS Ops Agent.

1. AWS Ops Agent redirects your browser to your GitHub Enterprise instance's **Create GitHub App** page.

1. The app name is pre-filled. Change the name if needed, then choose **Create GitHub App**.

1. After AWS Ops Agent redirects your browser back, it exchanges the manifest code for app credentials.

### Step 5: Select repositories and complete installation
<a name="step-5-select-repositories-and-complete-installation"></a>

Skip this step if the GitHub App is already installed on your account or organization.

1. The **Install & Authorize** page for the GitHub App appears.

1. Select which repositories to allow the app to access:
   + **All repositories** – Grant access to all current and future repositories
   + **Only select repositories** – Choose specific repositories from your account or organization

1. Choose **Install & Authorize**.

1. You'll be redirected back to the AWS Ops Agent console, where GitHub will appear as registered at the account level.

## Registering GitHub with a personal access token
<a name="registering-github-with-a-personal-access-token"></a>

A personal access token registration connects GitHub without installing the AWS DevOps Agent GitHub App. AWS Ops Agent stores the token and uses it to authenticate GitHub API requests on your behalf. Use this option when you cannot install a GitHub App, or when you need only individual repository access without webhook-based features.

A personal access token registration supports GitHub.com, GitHub Enterprise Server, and GitHub Enterprise Cloud with data residency. For a GitHub Enterprise Server instance that is not publicly accessible, you can use a private connection.

Consider the following limitations before you choose this option:
+ **No webhooks** – GitHub does not send webhook events to a personal access token registration. AWS Ops Agent does not receive real-time events such as pull request, push, or deployment notifications. Automated Code Change Risk Analysis reviews and automatic verification testing do not trigger for repositories connected through a personal access token registration. You can still request Code Change Risk Analysis through Ops Agent chat or through coding agent integrations. For more information, see [Reviewing code changes](code-change-risk-analysis-reviewing-code-changes.md). If you need real-time events, use App registration.
+ **Repository access follows the token** – When you scope the registration to an organization, AWS Ops Agent lists the repositories in that organization that the token can access. When you connect the token owner's personal account, AWS Ops Agent lists only the repositories that the token owner owns. The agent can perform only the operations that the token permits.
+ **No token update** – You cannot update the token of an existing GitHub registration. To replace an expired or rotated token, deregister the registration and register GitHub again with the new token. Then reconnect the repositories to your Agent Spaces.

### Creating a personal access token
<a name="creating-a-personal-access-token"></a>

Create the token in GitHub before you register. You can use a classic token or a fine-grained token.

For a classic token, select the following scopes:
+ `repo` – Required to read repository contents and metadata
+ `read:org` – Required when you scope the registration to an organization. AWS Ops Agent uses it to confirm that the token owner is an active member of the organization.

For a fine-grained token, configure the following:
+ If you scope the registration to an organization, set the **Resource owner** to that organization. Select the repositories that AWS Ops Agent can access.
+ Under **Repository permissions**, grant **Contents: Read-only** and **Metadata: Read-only**.
+ Under **Organization permissions**, grant **Members: Read-only** when you scope the registration to an organization.

Set an expiration that fits your security policy. AWS Ops Agent cannot renew the token. Before the token expires, create a new token, deregister the GitHub registration, and register again.

### Registering with a personal access token
<a name="registering-with-a-personal-access-token"></a>

1. Complete [Step 1: Navigate to pipeline providers](#step-1-navigate-to-pipeline-providers).

1. On the **Register GitHub account / organization** screen, under **Connection type**, choose **Personal access token**.

1. In **Personal access token**, enter your token.

1. (Optional) Configure the following fields:
   + **GitHub organization** – Enter the name of the organization to scope the registration to. The token owner must be an active member of the organization. Leave this field blank to connect the token owner's personal GitHub account. This field is required when you enter a GitHub Enterprise Cloud with data residency URL.
   + **GitHub Enterprise URL** – Enter the HTTPS root URL of your GitHub Enterprise instance (for example, `https://github.example.com` or `https://octocorp.ghe.com`). This applies to GitHub Enterprise Server and GitHub Enterprise Cloud with data residency. Leave this field blank to connect to GitHub.com. Do not include `/api/v3` or any trailing path.
   + **Private connection** – If your GitHub Enterprise Server instance is not publicly accessible, select a private connection. For more information, see [Connecting to privately hosted tools](configuring-integrations-and-knowledge-connecting-to-privately-hosted-tools.md).

1. Choose **Submit**. AWS Ops Agent validates the token with GitHub and confirms the identity of the token owner. When you enter an organization, it also confirms that the token owner is an active member of that organization.

After registration completes, GitHub appears as registered at the account level. Connect repositories to your Agent Spaces as described in [Connecting repositories to an Agent Space](#connecting-repositories-to-an-agent-space).

### Troubleshooting personal access token registration
<a name="troubleshooting-personal-access-token-registration"></a>

If registration with a personal access token fails, compare the error message with the following list.
+ `Invalid GitHub personal access token` – The token is invalid or has expired. Create a new token and try again.
+ `GitHub personal access token does not have sufficient permissions` – Add the `repo` scope to a classic token, or grant read access to the repositories that you intend to use with a fine-grained token.
+ `The GitHub token's user is not a member of organization "<name>"` – Verify the organization name. Confirm that the token has the `read:org` scope (classic) or organization members read access (fine-grained).
+ `membership in organization "<name>" is "<state>", not active` – The token owner has a pending invitation to the organization. Accept the invitation and try again.
+ `Failed to reach GitHub` – Check the GitHub Enterprise URL and your network configuration. For a private connection, see [Troubleshooting private connections](configuring-integrations-and-knowledge-troubleshooting-private-connections.md).
+ `A GitHub service for "<owner>" is already registered with this account` – The AWS account already has a registration for this GitHub account or organization. Use the existing registration, or deregister it first.

The following errors apply to **Verify with a personal access token**:
+ `The DevOps Agent GitHub App is not installed on the requested organization or account` – Register with **Browser-based callback** first to install the GitHub App, and then try again.
+ `You do not have permission to install or access the DevOps Agent GitHub App on this organization` – Use a GitHub account with owner (admin) permissions on the organization.
+ `GitHub App verification is only supported for github.com` – For GitHub Enterprise Server and GitHub Enterprise Cloud with data residency, use **Browser-based callback**.

## Registering GitHub with a custom GitHub App
<a name="registering-github-with-a-custom-github-app"></a>

A custom GitHub App registration connects GitHub through a GitHub App that you own. When you choose **Custom app**, AWS Ops Agent creates this private app in your GitHub account or organization. You administer the app in GitHub. Use this option when your organization requires ownership of every GitHub App that accesses its repositories.

A custom GitHub App supports the same features as the AWS DevOps Agent GitHub App. These features include webhooks, automated Code Change Risk Analysis reviews, and automatic verification testing. A custom GitHub App is available only for GitHub.com. For GitHub Enterprise Server and GitHub Enterprise Cloud with data residency, AWS Ops Agent already creates a GitHub App on your instance during App registration.

When you choose **Custom app**, the console hides the **Verification method**, **Use GitHub Enterprise**, and private connection options. These options do not apply to a custom GitHub App.

### How a custom GitHub App works
<a name="how-a-custom-github-app-works"></a>

AWS Ops Agent uses the GitHub App Manifest flow to create the app. The manifest sets the app name, the webhook URL, and the callback URL. It also sets the permissions for the access level that you choose. The app name has the form `DevOpsAgent-<Region>-<identifier>`, and the app is private to your account or organization.

GitHub returns the app credentials to AWS Ops Agent, which stores them encrypted. You never handle the app private key or the webhook secret.

You choose the access level when AWS Ops Agent creates the app. **Read-only access** grants the read-level permissions listed in [Permissions of a custom GitHub App](#permissions-of-a-custom-github-app). **Read and write access** grants the read and write permissions in the same table. To change the permissions later, edit the app in GitHub, and then accept the new permissions on the installation.

### Prerequisites for a custom GitHub App
<a name="prerequisites-for-a-custom-github-app"></a>

Before you register a custom GitHub App, confirm that you meet the following prerequisites:
+ You connect to GitHub.com. A custom GitHub App does not support a GitHub Enterprise URL or a private connection.
+ For an organization, you are an organization owner. GitHub allows only organization owners to create and install a GitHub App in an organization.
+ For a user account, you can create and install GitHub Apps in your personal GitHub account.
+ You can complete the registration flow within 10 minutes after you choose **Submit**.

### Creating a custom GitHub App
<a name="creating-a-custom-github-app"></a>

1. Complete [Step 1: Navigate to pipeline providers](#step-1-navigate-to-pipeline-providers).

1. On the **Register GitHub account / organization** screen, under **Connection type**, choose **App registration**.

1. Select **User** or **Organization**. For an organization, enter the organization name in **Organization Name**.

1. Under **GitHub App permissions**, choose **Custom app**.

1. Choose **Submit**. The **Create your GitHub App for AWS Ops Agent** page opens.

1. Choose **Read-only access** or **Read and write access**. GitHub opens the **Create GitHub App** page with the app name and settings pre-filled.

1. Review the app name, and then choose **Create GitHub App**. GitHub creates the app and redirects your browser back to AWS Ops Agent.

1. Complete [Step 5: Select repositories and complete installation](#step-5-select-repositories-and-complete-installation). After installation, GitHub appears as registered at the account level.

### Permissions of a custom GitHub App
<a name="permissions-of-a-custom-github-app"></a>

The following table lists the permissions that AWS Ops Agent sets in the app manifest for each access level. GitHub shows these permissions on the Create GitHub App page, and you can review them before you create the app. The app also subscribes to the push, pull request, issues, and workflow run events.


| Permission | Read-only access | Read and write access | 
| --- | --- | --- | 
| Actions | Read | Read and write | 
| Administration | Read | Read | 
| Checks | Not requested | Read and write | 
| Commit statuses | Not requested | Read and write | 
| Contents | Read | Read and write | 
| Issues | Read | Read and write | 
| Metadata | Read | Read | 
| Organization administration | Read | Read | 
| Pull requests | Read | Read and write | 
| Workflows | Not requested | Read and write | 

### Managing a custom GitHub App
<a name="managing-a-custom-github-app"></a>

You administer a custom GitHub App in GitHub. To view or change the app definition, go to **Settings > Developer settings > GitHub Apps** in your account or organization. To change the repositories that the app can access, or to uninstall the app, go to **Settings > Applications > Installed GitHub Apps**.

When you deregister the registration in the AWS Ops Agent console, AWS Ops Agent deletes the stored app credentials and stops receiving webhook events. The app definition and its installation remain in GitHub. To delete the app, go to **Settings > Developer settings > GitHub Apps** and choose the app. On the **Advanced** tab, choose **Delete GitHub App**.

### Troubleshooting custom GitHub App registration
<a name="troubleshooting-custom-github-app-registration"></a>

If registration with a custom GitHub App fails, compare the error message with the following list.
+ `Installation requests from non-admin organization members are not supported. Please use a GitHub account with admin permissions to install the app directly.` – Sign in to GitHub as an organization owner, and then register again.
+ `Failed to register GitHub App` – The registration flow did not complete within 10 minutes, or GitHub did not return the app credentials. Register again and complete the GitHub steps without delay.
+ `A custom GitHub App is only supported for github.com. Omit the target URL.` – A custom GitHub App does not support a GitHub Enterprise URL. For GitHub Enterprise Server or GitHub Enterprise Cloud with data residency, choose **Read and write** or **Read-only** instead.
+ `A private connection is not supported for a custom github.com GitHub App.` – Remove the private connection from the registration. GitHub.com is publicly accessible and does not need a private connection.

## Connecting repositories to an Agent Space
<a name="connecting-repositories-to-an-agent-space"></a>

After registering GitHub at the account level, you can connect specific repositories to individual Agent Spaces:

1. In the AWS Ops Agent console, select your Agent Space

1. Go to the **Capabilities** tab

1. In the **Pipeline** section, choose **Add**

1. Select **GitHub** from the list of available providers

1. Select the GitHub registration that contains the repositories you want to use

1. Select the subset of repositories relevant to this Agent Space

1. Choose **Add** to complete the connection

You can connect different sets of repositories to different Agent Spaces based on your organizational needs. A single Agent Space can use repositories from multiple registrations. To add repositories from another registration, repeat these steps.

## Configuring Code Review and Automated Testing
<a name="configuring-code-review-and-automated-testing"></a>

When you select repositories in the GitHub connection step, they are automatically added to the **Code Review and Automated Testing** section. This section configures which repositories automatically trigger [Code Change Risk Analysis](code-change-risk-analysis-reviewing-code-changes.md) and automated testing capabilities.

**Note**  
Automated triggers depend on webhook events from the GitHub App. For repositories connected through a [personal access token registration](#registering-github-with-a-personal-access-token), automated reviews and automated testing do not run. Request Code Change Risk Analysis through Ops Agent chat or coding agent integrations instead.

The Code Review and Automated Testing configuration includes:
+ **Capabilities** — Choose code review and automated testing capabilities for each repository. The section provides two per-repository settings:
  + **Auto trigger change review** — When enabled for a repository, Ops Agent automatically runs [Code Change Risk Analysis](code-change-risk-analysis-reviewing-code-changes.md) each time a pull request is opened or updated. Review findings appear as inline comments on the pull request. This is enabled by default for all connected repositories.
  + **Automatic verification testing** — When enabled for a repository, Ops Agent builds, runs, and tests your code changes in a managed verification environment during code reviews. This provides functional validation beyond static analysis. For more information, see [Automatic verification testing](code-change-risk-analysis-reviewing-code-changes.md#automatic-verification-testing). This is enabled by default for all connected repositories.
+ **Repository list** — Shows all repositories you selected during the connection step. Use the search field to filter repositories by name. Each repository has independent checkboxes for both capabilities.
+ **Verification environment** (optional) — In **Advanced settings**, associate each repository with a Release Management environment when automatic verification testing requires access to private resources in your VPC. The environment contains the private connection and runtime role that the verification testing environment uses.

To configure automated reviews:

1. After connecting your repositories, navigate to the **Code Review and Automated Testing** section in your GitHub integration settings.

1. For each repository, enable or disable the **Auto trigger change review** capability depending on whether you want automatic pull request reviews.

1. For each repository, enable or disable the **Automatic verification testing** capability depending on whether you want verification testing in a managed environment.

1. If automatic verification testing requires private VPC access, open **Advanced settings** and select a verification environment for the repository. For more information, see [Associating a Release Management environment](#associating-a-release-management-environment).

1. Choose **Save** to apply your configuration.

Once configured, any new pull request in a repository with **Auto trigger change review** enabled will automatically trigger Code Change Risk Analysis. If **Automatic verification testing** is also enabled, the review includes functional validation in a verification environment. For more information about code reviews, see [Reviewing code changes](code-change-risk-analysis-reviewing-code-changes.md).

### Associating a Release Management environment
<a name="associating-a-release-management-environment"></a>

You use a Release Management environment to give automatic verification testing access to private build dependencies and services through your VPC. You can associate one environment with each repository.

Before you begin, create the environment on the **Environments** tab of your Agent Space. For instructions, see [Step 2: Configure Release Management environments for private VPC access (optional)](code-change-risk-analysis-reviewing-code-changes.md#step-2-configure-release-management-environments-for-private-vpc-access-optional).

To associate an environment:

1. In **Code Review and Automated Testing**, enable **Automatic verification testing** for the repository.

1. Open **Advanced settings** and expand the repository.

1. For **Verification environment**, select an existing environment.

1. (Optional) If an environment does not exist, choose **Create environment**. The environment configuration opens in a new browser tab. After creating it, return to the GitHub connection, refresh the environment list, and select the new environment.

1. Choose **Save**.

The **Verification environment** field appears only for repositories with **Automatic verification testing** enabled. To use a different VPC for a repository, create another environment and associate it with that repository.

**Note**  
** A private connection selected when registering GitHub Enterprise Server allows Ops Agent to reach the GitHub instance. A private connection in a Release Management environment allows the code-review verification testing environment to reach private resources needed to build and test your code. Configure each connection for its respective purpose.

### Advanced settings: trigger filters
<a name="advanced-settings-trigger-filters"></a>

By default, a repository with **Auto trigger change review** enabled runs Code Change Risk Analysis on every applicable pull request event, on any target branch. Use **Advanced settings** to add trigger filters that control exactly when automated reviews run for each repository.

Each filter is a *filter group* that combines two conditions:
+ **Target branches** (required) — One or more branch names or patterns, entered as regular expressions (for example, `main` or `release/.*`). The review triggers only when the pull request's target (base) branch matches one of these patterns.
+ **Trigger events** (optional) — The pull request events that trigger a review: **Pull request ready for review** or **Pull request drafted**. Leave this empty to match all applicable events.

Within a filter group, all conditions must match (AND). You can add multiple filter groups, and a review triggers when any group matches (OR).

To configure trigger filters:

1. Open the **Advanced settings** section in the connection flow. (To change filters on an existing connection, select the connection in the **Pipeline** section, choose **Edit**, and then open **Advanced settings**.)

1. Find the repository you want to configure and select the **Change review** tab.

1. Choose **Add filter group**, then define the group's conditions:
   + Under **Target branches**, enter a branch name or pattern and press Enter or choose **Add**. Repeat to add more patterns.
   + (Optional) Under **Trigger events**, select **Pull request ready for review**, **Pull request drafted**, or both. Leave it empty to match all events.

1. (Optional) Choose **Add filter group** again to express alternative conditions.

1. Choose **Save** to apply your configuration.

You can define up to 5 filter groups per repository, with up to 20 patterns per group. Each pattern must be a valid regular expression of up to 256 characters. If you don't add any filter groups, reviews trigger on all applicable events for all target branches.

## Understanding the GitHub App
<a name="understanding-the-github-app"></a>

The AWS DevOps Agent GitHub App:
+ Requests access to your repositories — you can review the specific permissions during GitHub App installation
+ Receives deployment events and other repository events
+ Allows AWS Ops Agent to correlate code changes with operational incidents
+ Can be uninstalled at any time through your GitHub settings

For GitHub Enterprise Server and GitHub Enterprise Cloud with data residency, AWS Ops Agent automatically creates the GitHub App on your instance during registration. You can manage the app's repository access or uninstall it through **Settings > Applications > Installed GitHub Apps**. To delete the app definition entirely, go to **Settings > Developer settings > GitHub Apps**.

For a custom GitHub App on GitHub.com, you own the app and manage it in the same GitHub settings pages. For more information, see [Managing a custom GitHub App](#managing-a-custom-github-app).

## GitHub App permission updates
<a name="github-app-permission-updates"></a>

AWS Ops Agent may request permission updates after you install the GitHub App to support new features. Permission update requests apply to the AWS DevOps Agent GitHub App. A custom GitHub App does not receive these requests, because you own the app and manage its permissions in GitHub. When AWS Ops Agent requests a permission update:

1. You will receive a notification from GitHub regarding the permission update request.

1. Review the update details to understand what new permissions are being requested.

1. Choose **Accept new permissions** to grant the updated permissions.

No changes are required in your service or application. After you accept the updated permissions, the next installation access token that AWS Ops Agent requests from GitHub will automatically include the new permissions.

**Note**  
** Until you accept a permission update, AWS Ops Agent continues to operate with the previously granted permissions. New capabilities that depend on the updated permissions will not be available until you approve the request. The app will retain its current permissions if you choose not to accept the new permissions.

### Requested permissions
<a name="requested-permissions"></a>

The following table describes each permission the AWS DevOps Agent GitHub App requests and why it is needed.

If you selected **Read-only** during registration, the GitHub App requests only read-level access for each permission. The following table lists these permissions. With Read-only permissions, the GitHub App cannot perform write-level actions listed in the **Purpose** column.


| Permission | Access level | Purpose | 
| --- | --- | --- | 
| Checks | Read and write | Post Code Change Risk Analysis results as check runs on pull requests, allowing review status to appear directly in the GitHub UI. | 
| Workflows | Read and write | Read workflow definitions and trigger GitHub Actions workflows in your CI/CD pipelines. | 
| Actions | Read and write | Monitor GitHub Actions workflow runs and access run logs during incident investigations. | 
| Contents | Read and write | Read repository source code for code review analysis and dependency mapping. Write access enables the agent to propose fixes for identified issues. | 
| Pull requests | Read and write | Read pull request details to trigger automated code reviews. Write access enables posting inline review comments with findings and recommended fixes. | 
| Issues | Read and write | Create and manage issues in your connected repositories. | 
| Organization administration | Read | Read the list of applications installed in the target organization to verify that the AWS DevOps Agent GitHub App is installed. | 

## (Optional) Permissions for directed actions
<a name="optional-permissions-for-directed-actions"></a>

To allow approved write actions on GitHub (directed actions), make sure the connection has the permissions below. Directed actions must also be enabled on the agent space, and you approve each action in chat before it runs. For more information, see [Working with directed actions](working-with-devops-agent-working-with-directed-actions.md).

**GitHub App registration**

With the AWS DevOps Agent GitHub App registered at the **Read and write** level, you already have the permissions these actions use (Contents, Issues, Pull requests, and Actions write). A Read-only registration cannot perform write actions.

**Personal access token registration**

The token must allow writes. For a classic token, use the `repo` scope, which grants read and write. For a fine-grained token, grant the following permissions:
+ Issues: Read and write
+ Pull requests: Read and write
+ Contents: Read and write
+ Actions: Read and write
+ Metadata: Read-only
+ Members: Read-only (grant only when you scope the registration to an organization; the classic-token equivalent is the `read:org` scope)

## Troubleshooting
<a name="troubleshooting"></a>

### Code reviews stop after a repository is renamed or transferred
<a name="code-reviews-stop-after-a-repository-is-renamed-or-transferred"></a>

**Symptom**

After you rename a GitHub repository, transfer it to another owner, or rename the organization or user account that owns it, AWS Ops Agent might stop reading the repository's code or posting code review comments to its pull requests. If you deliver [vended logs](configuring-integrations-and-knowledge-vended-logs-and-metrics.md) and the GitHub registration can still access the repository, you also see `WARN` events with the `optional_error_type` `REPOSITORY_NAME_MISMATCH`. They repeat periodically while the association's owner and name don't match and AWS Ops Agent receives events from the repository. If the registration can no longer access the repository, AWS Ops Agent receives no events from it, so none are logged.

**Cause**

GitHub keeps a repository's ID when you rename or transfer the repository or rename its owner. The repository's association with your Agent Space keeps the owner and repository name that it was created with, and AWS Ops Agent doesn't change them for you. Code reviews use the stored owner and name, so they reach the repository only while GitHub redirects the old name.

**Resolution**

As soon as you rename or transfer a repository, or rename its owner, update the association with the repository's current owner and name and the same repository ID. The association keeps its ID and its webhook. The `update-association` command replaces the whole configuration, so start from the association's current configuration.

1. If you transferred the repository to another owner, make sure that the GitHub registration can still access it. AWS Ops Agent checks access by the repository ID when you update the association. If the new owner uses a different GitHub registration, remove the repository from the Agent Space and connect it again from that registration instead.

1. Get the association's current configuration. Replace `<AGENT_SPACE_ID>`, `<ASSOCIATION_ID>`, and `<REGION>` with your values. The vended log event's `optional_association_id` field contains the association ID, and its `optional_details.currentRepository` field contains the repository's current owner and name as `owner/name`. Use the part before the slash as `owner` and the part after it as `repoName`.

```bash aws devops-agent get-association \ --agent-space-id <AGENT_SPACE_ID> \ --association-id <ASSOCIATION_ID> \ --region <REGION> ```

1. Update the association. Change only `owner`, `repoName`, and, if the owner type changed, `ownerType`. Keep every other field from the current configuration; if it has other fields, such as `releaseManagementAssociationId`, add them to the command. Replace `<GITHUB_REPO_ID>` with the value from the current configuration, `<CURRENT_OWNER>` and `<CURRENT_REPO_NAME>` with the repository's current owner and name, and `<OWNER_TYPE>` with `organization` or `user` for the current owner.

```bash aws devops-agent update-association \ --agent-space-id <AGENT_SPACE_ID> \ --association-id <ASSOCIATION_ID> \ --configuration '{ "github": { "repoName": "<CURRENT_REPO_NAME>", "repoId": "<GITHUB_REPO_ID>", "owner": "<CURRENT_OWNER>", "ownerType": "<OWNER_TYPE>" } }' \ --region <REGION> ```

If the command returns `GitHub repository '<name>' (ID: <id>) is not accessible to this GitHub App installation`, the GitHub registration can't access the repository. Add the repository to the GitHub App's repository access for its current owner or, for a personal access token registration, make sure that the token can access the repository, as described in step 1. Then run the command again.

If you manage the association with CloudFormation, update the `Owner` and `RepoName` properties of the `AWS::DevOpsAgent::Association` resource instead.

You can also remove the repository from the Agent Space and connect it again. This creates a new association, so configure Code Review and Automated Testing for the repository again afterward.

## Managing GitHub connections
<a name="managing-github-connections"></a>
+ **Updating repository access** – To change which repositories the GitHub App can access, go to your GitHub account or organization settings. For GitHub Enterprise Server or GitHub Enterprise Cloud with data residency, go to your instance settings. Then navigate to installed GitHub Apps and modify the AWS Ops Agent app configuration.
+ **Viewing connected repositories** – In the AWS Ops Agent console, select your Agent Space and go to the Capabilities tab to view connected repositories in the Pipeline section.
+ **Renaming or transferring a repository** – AWS Ops Agent doesn't update a connected repository's owner or name when you rename or transfer the repository, or rename its owner, in GitHub. Update the association's `owner` and `repoName` with the new owner and name. For instructions on updating the association, see [Code reviews stop after a repository is renamed or transferred](#code-reviews-stop-after-a-repository-is-renamed-or-transferred).
+ **Replacing a personal access token** – You cannot update the token of an existing GitHub registration. To replace a token, deregister the registration from the **Capability Providers** page. Then register GitHub again with the new token, and reconnect the repositories to your Agent Spaces. Revoke the old token in your GitHub settings.
+ **Removing GitHub connection** – To disconnect GitHub from an Agent Space, choose the connection in the Pipeline section, then choose **Remove**. To remove the GitHub registration from your account, navigate to the **Capability Providers** page. Under **Currently registered**, choose **View all** on the **GitHub** card. In **Registrations**, select your registration, and then choose **Deregister** from the **Actions** menu.

To fully remove the GitHub integration, do the following:
+ To uninstall the GitHub App, go to your GitHub account or organization settings.
+ To reconnect, re-register GitHub in the AWS Ops Agent console.

For GitHub Enterprise Server and GitHub Enterprise Cloud with data residency, AWS Ops Agent creates the GitHub App on your instance during registration. To clean up the app entirely, do both of the following:
+ **Uninstall the app** – Go to **Settings > Applications > Installed GitHub Apps**, choose **Configure** on the app, then uninstall it.
+ **Delete the app** – Go to **Settings > Developer settings > GitHub Apps**, choose the app, go to the **Advanced** tab, and choose **Delete GitHub App**. **Warning:** Deleting the GitHub App is permanent and cannot be undone. To create a new app, re-register GitHub in the AWS Ops Agent console.