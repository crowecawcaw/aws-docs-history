

# Working with continuous modernization

This section describes each part of continuous modernization in the web application. For the AWS Transform CLI commands for the same tasks, see [CLI tasks](ct-developer-tools.md#ct-cli-tasks).

## AWS Transform web application
<a name="ct-web-application"></a>

The continuous modernization page in the web application has six tabs. A chat pane sits on the right of every tab (see [Chat about continuous modernization](#ct-web-application-chat)).
+ **Dashboard** – An overview of your findings, analyses, and remediations. This tab opens first.
+ **Findings** – Findings, grouped by the problem they share or listed one by one. See [Reviewing grouped findings](ct-remediation-plans.md#ct-finding-groups).
+ **Remediations** – Remediation plans and remediations, with links to their pull requests.
+ **Analyses** – Analyses and schedules. Run or schedule an analysis here.
+ **Sources** – Connected sources and their repositories.
+ **Settings** – Links to deploy and update customer-owned infrastructure.

If your account has no analyses yet, the page offers **Get started**, which sets up continuous analysis on one page. See [Step 4: Choose what keeps running, and begin](ct-getting-started.md#ct-get-started-web).

Before you use the web application, your organization must enable your user identity to access AWS Transform. For more information about setting up AWS Transform, see [Setting up AWS Transform](https://docs.aws.amazon.com/transform/latest/userguide/transform-setup.html).

### Sign in
<a name="ct-web-application-sign-in"></a>

Open the web application with its **Web application URL (with IAM)**, which is on the **Service management** page of the AWS Transform console. You can also choose **Go to web application** on the AWS Transform console page. Sign in with the IAM credentials of the AWS account where AWS Transform is set up. Continuous modernization doesn't appear when you sign in with IAM Identity Center.

To check your access setting, open **Service management** and choose the **Users** tab. It shows the **Access model** and whether **IAM access** is **Enabled**.

In the web application, choose **Continuous modernization** on the home page or in the left navigation.

## Connecting sources
<a name="ct-source-management"></a>

A source connects AWS Transform to the repositories in one organization, group, or workspace. To add one, open the **Sources** tab and choose **Connect new source**. You can also connect a source from **Run new analysis**, or from the **Get started** page.


| Provider | Connects | Authentication | 
| --- | --- | --- | 
| **GitHub (OAuth)** (recommended) | An organization or user on github.com | Browser sign-in with the AWS Transform app. No token is stored. | 
| **GitHub** | An organization or user on github.com | Personal access token (classic) with the `repo` and `workflow` scopes. Read-only access is enough for analysis. Remediation needs full repository access. | 
| **GitLab (OAuth)** (recommended) | The projects your GitLab account is a member of, on gitlab.com only | Browser sign-in with the aws-transform-custom application. No token is stored. | 
| **GitLab** | A group or user on gitlab.com or a self-managed instance | Personal access token with `api` scope. For a self-managed instance, also enter its **Instance URL**. | 
| **Bitbucket** | A Bitbucket Cloud workspace or a Data Center project | Cloud: API token with the `read:repository:bitbucket`, `write:repository:bitbucket`, `read:pullrequest:bitbucket`, and `write:pullrequest:bitbucket` scopes. Data Center: HTTP access token and the **Instance URL**. | 
| Local | A parent directory of git repositories | CLI only. See [Connecting sources with the CLI](ct-developer-tools.md#ct-cli-sources). | 

AWS Transform stores access tokens in AWS Secrets Manager in your account. Anyone in the account who can read that secret can use the token, so use the narrowest scope you need, and revoke the token when you remove the source.

### Connect a source
<a name="ct-source-web"></a>

The **Get started** page connects your first source. To connect another one:

The **Organization / group / workspace** field is optional for GitHub and GitLab. If you leave it blank, you can discover every repository that the token can access. If you enter a name, you limit discovery to that organization, group, or user, even when the name is the same as the source name. The field is required for Bitbucket.

1. On the **Sources** tab, choose **Connect new source**. You can also choose **Connect a new source** in **Run new analysis**.

1. For **Provider**, choose **GitHub (OAuth)**, **GitHub**, **GitLab (OAuth)**, **GitLab**, or **Bitbucket**. Use an OAuth entry when you can, because no token is stored.

1. Enter a **Source name**.

1. For **Organization / group / workspace**, enter where to discover repositories. For Bitbucket, enter the Cloud workspace or the Data Center project key.

1. For a token provider, paste the **Access token** with the scopes in the table above. For a self-managed GitLab host or Bitbucket Data Center, also enter the **Instance URL**. For GitHub, clear **Include public repositories** to list only private repositories.

1. (Optional) Set the **Branch name template**, **Commit message template**, **Git commit author name**, and **Git commit author email**. See [Repository conventions](#ct-source-conventions).

1. Choose **Connect**.
   + For **GitHub (OAuth)**, an authorization page opens. Choose **Install on GitHub**, and then choose the organization or account.
   + For **GitLab (OAuth)**, GitLab.com opens. Authorize the aws-transform-custom application, and GitLab sends you back.

When the source connects, its page opens with its repositories listed. To change a source's token or pull request settings later, open the source and choose **Update source**. Leave **Access token** blank to keep the stored token. To remove sources, select them on the **Sources** tab and choose **Remove**. Removing a source also deletes its repositories and findings, and can't be undone.

### Repository conventions
<a name="ct-source-conventions"></a>

Repositories can enforce rules that reject a push at the end of a remediation. For example, they can require a commit message format (GitLab push rules, Bitbucket commit hooks, GitHub rulesets), a branch namespace, or a known commit author. Record those conventions on the source so remediation commits and result branches are written in the shape the repositories require. Set them when you connect a source, or later with **Update source**. In a template, `{PLACEHOLDER}` is replaced with the generated branch name or a description of the change. With the AWS Transform CLI, see [Connecting sources with the CLI](ct-developer-tools.md#ct-cli-sources).

## Choosing repositories
<a name="ct-repository-discovery"></a>

AWS Transform discovers a source's repositories when you connect it. In the web application, open a source from the **Sources** tab to see its repositories, with their branch, visibility, and language. On the source's page, you can do the following:
+ To pick up repositories added since you connected the source, choose the refresh button. If repositories no longer exist at the provider, AWS Transform offers to remove them.
+ To leave repositories out of continuous modernization, select them and choose **Exclude**.
+ To analyze some repositories, select them and choose **Run analysis**.

Repository labels, such as a team or migration wave, can be set with the AWS Transform CLI, or by asking chat. The web application doesn't edit labels.

## Running analyses
<a name="ct-running-analysis"></a>

To set up several analyses at once, each on its own schedule, use the **Get started** page (see [Step 4: Choose what keeps running, and begin](ct-getting-started.md#ct-get-started-web)). To run one analysis:

1. On the **Analyses** tab, choose **Run new analysis**.

1. For **Analysis type**, choose the type. For what each type finds, see [Analysis types](continuous-modernization.md#ct-analysis-types). For **Custom**, also choose the **Transformation definition**. Only transformation definitions in the `analysis` category are listed.

1. (Optional) Enter an **Analysis name**.

1. For **Connected source**, choose **Use an existing source**, or **Connect a new source**. Then choose **Next**.

1. Under **Choose repositories**, select the repositories to analyze.

1. For **Infrastructure**, choose **AWS managed**, or **Customer owned** and the stack to run on. A security analysis runs on customer-owned infrastructure.

1. For **Schedule**, choose **Run once**, or **Recurring** to also schedule it. For the schedule options, see [Scheduling recurring analysis](#ct-scheduling).

1. Choose **Run analysis**, or for a recurring analysis, **Run now and schedule**.

The **Analyses** tab lists each analysis with its status, repositories, findings, and infrastructure. Open an analysis to see each repository's status, findings, agent minutes, and report, and to view its findings or logs. From the analysis's **Actions** menu, you can cancel it, rename it, run it again as a new analysis, or schedule it.

### Custom analysis
<a name="ct-custom-analysis"></a>

A **custom analysis** runs one of your own transformation definitions against your repositories to look for the issues you care about. To run one:

1. Write a transformation definition that describes what to look for and how to report it. See [Write a transformation definition for analysis](custom.md#custom-analysis-definitions).

1. Publish it with the `analysis` category. See [Transformation definition categories](custom.md#custom-transformation-categories).

1. In **Run new analysis**, choose the **Custom** analysis type and your transformation definition. Run it once or on a schedule. With the AWS Transform CLI, see [Running analyses with the CLI](ct-developer-tools.md#ct-cli-analyses).

## Scheduling recurring analysis
<a name="ct-scheduling"></a>

A schedule runs an analysis automatically on a recurring cadence, and each run starts a new analysis. You can schedule analyses, but not remediations.

In the web application, you create schedules in the following ways:
+ The **Get started** page creates a schedule for each analysis that you choose. See [Step 4: Choose what keeps running, and begin](ct-getting-started.md#ct-get-started-web).
+ When you run a new analysis, choose **Recurring**. See [Running analyses](#ct-running-analysis).
+ To schedule an analysis that already ran, choose **Schedule analysis** above the schedules list, or **Schedule recurring analysis** in the analysis's row.

For a recurring analysis, enter a **Schedule name**, and choose how often it repeats (**Daily**, **Weekly**, or **Monthly**) and the day it runs. On customer-owned infrastructure, also choose the start date, start time, and time zone. On AWS managed infrastructure, choose an execution role. See [Execution role for AWS managed schedules](#ct-schedule-execution-role).

An AWS managed schedule runs at about the time of day that you create it. Weekly and monthly days are UTC days, so a run can land on the day before or after in your time zone. A customer-owned schedule runs at the start date, time, and time zone that you choose.

Your schedules are listed on the **Analyses** tab, below your analyses, with their frequency, infrastructure, and next run. Turn a schedule on or off with its **Status** toggle. Open a schedule to see its run history, or to enable, disable, or delete it.

You can't edit a schedule. To change one, delete it and create it again.

## Reviewing findings
<a name="ct-managing-findings"></a>

In the web application, open the **Findings** tab. The **Recommended** and **Groups** views show findings grouped by the problem they share (see [Reviewing grouped findings](ct-remediation-plans.md#ct-finding-groups)). To work with findings one at a time, choose **All findings**, where you can do the following:
+ **Filter** – Search, or filter by status, analysis type, repository, or fix type (**Auto-fixable** or **Manual only**).
+ **View details** – Choose a finding's title to see its description, recommendation, and affected files.
+ **Dismiss** – Select findings, choose **Dismiss**, and choose a **Reason for dismissal**: **Accepted risk**, **False positive**, **Fixed externally**, **Not applicable**, **Will not fix**, or **Other**. To reopen a dismissed finding, choose the undo button in its **Status** column.
+ **Add a note** – Choose **Add note** in a finding's **Notes** column. To clear notes, delete their text.
+ **Change the transformation** – For an open finding, choose another transformation in its **Transformation** column: an AWS managed transformation, one of your transformation definitions, or **No remediation**.

### Matching findings to transformations
<a name="ct-finding-transformations"></a>

An analysis generates findings, and each finding can be matched to a transformation that remediates it. A remediation then runs the matched transformation on the finding's repository.

Findings from tech-debt analyses (`rapid-techdebt-analysis` and `tech-debt-comprehensive`) and from custom analyses can be matched to an AWS managed transformation or to one of your own transformation definitions with the `remediation` category. Findings from other analysis types are matched to AWS managed transformations only.

A finding is matched to a transformation only when that transformation performs the change needed to remediate it. Your own transformation definitions are judged by what their content says they change. Their names and descriptions don't need to describe the change. Neither kind of transformation is preferred: when more than one fits, the finding is matched to the one that most exactly performs the change. When no transformation fits, the finding isn't matched to one. The finding still describes the change to make (in its `recommendation` field), so you can make the change yourself.

In `atx ct findings get` and `atx ct findings list --json`, the matched transformation is the `fix.transform_name` field.

To list the findings matched to one of your transformation definitions:

```bash
atx ct findings list --fix-transform {{my-transformation-name}} --json
```
+ `{{my-transformation-name}}` – The name of your transformation definition.

A findings-based remediation (`atx ct remediation create --ids`) runs each finding's matched transformation. To make one of your transformation definitions eligible to be matched, see [Transformation definition categories](custom.md#custom-transformation-categories).

### Finding statuses
<a name="ct-finding-statuses"></a>


| Status | Set by | Meaning | 
| --- | --- | --- | 
| **Open** | AWS Transform | Active. New findings start here. | 
| **Dismissed** | You | Dismissed with a reason. Set it back to open to reopen it. | 
| **Obsolete** | AWS Transform | A later analysis no longer reports it. Kept for audit, and can't be reopened. | 
| **Change ready** | AWS Transform | A remediation succeeded for the finding's repository. You can still dismiss it. | 

### Finding obsolescence
<a name="ct-finding-obsolescence"></a>

When a later analysis of the same type no longer finds an issue, for example because you merged its fix, AWS Transform marks the finding `obsolete`. You can't reopen an obsolete finding. It's kept as a record of the issue and when it was resolved.

## Creating remediations
<a name="ct-creating-remediations"></a>

A remediation fixes findings by running a transformation on their repositories, and opens a pull request in each repository. To remediate groups of findings together, use a remediation plan (see [Remediating groups with a remediation plan](ct-remediation-plans.md#ct-plans)).

To create a remediation in the web application, you need a customer-owned stack (see [Deploying stacks from the Settings tab](#ct-web-application-prerequisites)).

1. On the **Findings** tab, choose **All findings**, and select the findings to fix. Each finding is fixed with the transformation in its **Transformation** column.

1. Choose **Create remediation**.

1. (Optional) Enter a **Remediation name**.

1. For **Select infrastructure**, choose the stack to run on, and then choose **Create**.

The **Remediations** tab lists your remediations with their status and outcome. To open the pull requests, choose the count in the **Outcome** column, and then choose **Review change** for a repository. To stop a remediation, choose **Cancel**. To retry or delete a remediation, use the AWS Transform CLI.

Each remediation delivers its change as a GitHub pull request, a GitLab merge request, a Bitbucket pull request, or, for a local source, a local branch. A single remediation can include up to 250 findings.

**Note**  
To open pull requests and merge requests, the source's token or OAuth connection needs write access to the repository.

**Important**  
Remote remediations for `graviton-readiness` findings run on x86 infrastructure (Amazon EC2 or AWS Batch). The remediation makes the code changes needed for Arm64, but it can't build or test them on Arm64. Build and test the changes in your Arm64 pipeline before you merge them.

## Chat about continuous modernization
<a name="ct-web-application-chat"></a>

Use the chat pane on the right side of the continuous modernization page to ask about your sources, repositories, analyses, findings, and remediations. In a narrow browser window, choose **Open chat** to show the chat pane. Chat is available only when you sign in with IAM credentials. For more information about signing in, see [Sign in](#ct-web-application-sign-in).

To make a change, ask chat. Chat replies with a description of one action and a button for it, such as **Run analysis** or **Start remediation**. It can run or cancel an analysis, start or cancel a remediation, dismiss or reopen findings, set or clear notes, and create a schedule on customer-owned infrastructure.

For an action that runs on customer-owned infrastructure, chat first uses your own permissions to check which of your continuous modernization stacks are deployed. If chat finds no deployed stack, or finds several and you didn't name one, it tells you what to do instead of proposing the action. If chat can't read your stacks, it still proposes the action, and AWS Transform checks the stack when you choose the button.

Nothing changes until you choose the button. AWS Transform then makes the change with your own IAM credentials.

After you choose the button, AWS Transform tells you if you don't have permission for the action. If the items that the action applies to changed after chat proposed it, AWS Transform makes no change, and you can ask chat for an up-to-date proposal.

Use the page to connect sources, delete resources, or enable or disable schedules. Chat doesn't do these tasks.

Chat reads and acts with your own IAM permissions. For the permissions it needs, see [Permissions for chat](#ct-chat-permissions).

## Infrastructure
<a name="ct-infrastructure"></a>

AWS managed infrastructure runs analyses with nothing to deploy. Everything else needs stacks that you deploy from the **Settings** tab.

### Compute options
<a name="ct-compute-details"></a>

Analyses and remediations run on one of the following compute options. Whichever you choose, the work runs for your AWS account with permissions that you grant, and your source code stays under your control.

![Diagram of where continuous modernization runs. You work in the web application, chat, the AWS Transform CLI, or agent skills, which all use the same AWS Transform data. AWS Transform submits analyses to AWS Transform-managed infrastructure, or dispatches analyses and remediations to an AWS Batch or Amazon EC2 stack in your AWS account, which also holds AWS Security Agent, Secrets Manager source tokens, and CloudWatch Logs. Both clone your GitHub, GitLab, or Bitbucket repositories, and your stack opens pull requests. Local runs happen on your machine with the CLI.](https://docs.aws.amazon.com/transform/latest/userguide/images/cmod-compute-options.png)



| Option | What you deploy | Analyses | Remediations | Best for | 
| --- | --- | --- | --- | --- | 
| AWS Transform-managed | Nothing | Yes, except `security` | No | Getting started, and scheduled analysis without infrastructure to manage. The default in the web application. | 
| AWS Batch (Fargate) | A stack in your account | Yes | Yes | Remediation, security analysis, and large portfolios that need parallel jobs. Recommended for customer-owned infrastructure. | 
| Amazon EC2 | A stack in your account | Yes | Yes | Networks with few free IP addresses, because the instance uses one address for up to 5 parallel workers. | 
| Local | Nothing | Yes | Yes | Trying out the AWS Transform CLI, local repositories, and small portfolios. The default in the CLI. | 

### Stacks
<a name="ct-infrastructure-stacks"></a>


| Stack | Type | Needed for | 
| --- | --- | --- | 
| `AtxDispatcherStack` | Dispatcher (**Queue infrastructure**) | Always. Deploy it first. | 
| `AtxInfrastructureStack` | AWS Batch (recommended) | Customer-owned analyses, remediations, and specialized skills | 
| `atx-runner` | Amazon EC2 | The same as AWS Batch, for constrained networks | 
| `atx-scheduler` | Scheduler | Recurring analyses on customer-owned infrastructure | 
| `AtxSecurityAgentStack-{{region}}` | Security agent | Security analysis | 

### Deploying stacks from the Settings tab
<a name="ct-web-application-prerequisites"></a>

When you run an analysis, choose where it runs:
+ **AWS managed** – Runs on infrastructure that AWS Transform manages. There's nothing to deploy. This is the default for every analysis type except security.
+ **Customer owned** – Runs on a stack that you deploy in your own AWS account. Security analyses, remediations, remediation plans, and specialized skills need customer-owned infrastructure.

To deploy customer-owned infrastructure, open the **Settings** tab. The **How to provision infrastructure** section explains each stack, and the **Infrastructure** table lists the stacks deployed in your account, with their status and version.

1. On the **Settings** tab, choose **Deploy infrastructure**.

1. Choose each stack that you need, in this order. Each one opens an AWS CloudFormation quick-create page in a new tab.

   1. **Queue infrastructure** – The dispatcher that sends jobs to your stack. Always required.

   1. **Analysis and remediation infrastructure (Batch)** (recommended) or **Analysis and remediation infrastructure (EC2)** – The compute stack. Enter the VPC ID, subnet IDs, and security group ID, and then choose **Deploy**. For network requirements, see [Networking](ct-developer-tools.md#ct-remote-network).

   1. **Scheduling infrastructure** – Required for recurring analyses on customer-owned infrastructure.

   1. **Security analysis infrastructure** – Required only for security analysis.

1. In AWS CloudFormation, create the stack. Stacks that are already deployed show **Already deployed**.

When a newer version of a stack is available, its version in the **Infrastructure** table shows **Update required**. Choose **Update infrastructure** to update it. Remediation plans and specialized skills need up-to-date stacks.

To provision from the command line instead, see [Provisioning infrastructure](ct-developer-tools.md#ct-remote-provision).

### Security analysis setup
<a name="ct-security-agent-setup"></a>

**Note**  
The `security` analysis isn't available in Canada (Central) (`ca-central-1`), Europe (London) (`eu-west-2`), and Asia Pacific (Seoul) (`ap-northeast-2`). The other analysis types are available there.

To run security analyses, deploy **Security analysis infrastructure** (`AtxSecurityAgentStack-{{region}}`) from the **Settings** tab. For the resources it creates and the permissions setup needs, see [Setting up the security agent with the CLI](ct-developer-tools.md#ct-cli-security-agent).

### Networking and sizing
<a name="ct-networking-summary"></a>

AWS Batch and Amazon EC2 stacks have the following network requirements:
+ **Subnets** – Private subnets in two Availability Zones, with outbound access through a NAT gateway or interface endpoints. Public subnets are rejected.
+ **Security group** – Outbound rules only. No inbound rules are needed.
+ **IP addresses** – Each AWS Batch job uses one private IP address. Your capacity is the smallest number of free addresses in any one subnet, not the total across them.
+ **Amazon EC2 for constrained networks** – One IP address in total, but at most 5 repositories in parallel.


| Job type | Concurrent jobs in each account and Region | Minimum dedicated subnet | 
| --- | --- | --- | 
| Security analysis | 5 | `/27` | 
| All other analyses and non-security remediations (one shared pool) | 50 | `/25` | 
| Security remediation | 128 | `/24` | 
| All types at their limits | 183 | `/24` | 

A single submission can include up to 5,000 repositories. To change the concurrency limits, contact AWS Support. For the details, and for the CLI provisioning and network commands, see [Remote execution](ct-developer-tools.md#ct-remote-execution).

## Access control
<a name="ct-access-control"></a>

### Sign-in requirement
<a name="ct-access-sign-in"></a>

Continuous modernization requires IAM sign-in, not IAM Identity Center. See [Sign in](#ct-web-application-sign-in).

### Managed policies
<a name="ct-access-policies"></a>
+ `AWSTransformCustomFullAccess` – Use continuous modernization.
+ `AWSTransformInfrastructureExecutorAccessBatch` or `AWSTransformInfrastructureExecutorAccessEC2` – Run on stacks that are already deployed.
+ `AWSTransformSecurityAgentExecutorAccess` – Run security analyses after setup.

### Execution role for AWS managed schedules
<a name="ct-schedule-execution-role"></a>

A schedule on AWS Transform-managed infrastructure needs an execution role that AWS Transform assumes each time the schedule runs.

In the web application, under **Execution role** in **Run new analysis**, choose **Create one for me**, and then choose **Create role**. AWS Transform creates a least-privilege role from an AWS managed role template, once for each account and Region. To see what it grants, expand **View permission details**. To use a role that an administrator created, choose **Use an existing role**.

The role's name starts with `AWSTransformCMod-ScheduleRole-`, and later schedules offer it as **Use AWS Transform Created Role**. To create the role, you must sign in with IAM credentials and have the `iam:AcquireRole` permission, plus `iam:CreateRole` and `iam:PutRolePolicy` for the role that it creates.

With the AWS Transform CLI, pass the role's ARN with `--execution-role`. To create the role yourself, configure it as follows:
+ The identity creating the schedule must have `iam:PassRole` permission on the execution role.
+ The role's trust policy must allow the `transform-custom.amazonaws.com` service principal to assume it.
+ At a minimum, the role must have the AWS managed policy [`AWSTransformCustomFullAccess`](security-iam-awsmanpol.md#security-iam-awsmanpol-AWSTransformCustomFullAccess) attached, plus `secretsmanager:GetSecretValue` and `secretsmanager:DescribeSecret` permissions on secrets under the `atx/*` prefix so that scheduled runs can retrieve the source clone credentials.
+ For an `aws-health-readiness` schedule, the role also needs the AWS Health read permissions in [Permissions and AWS Support plan](ct-aws-health.md#ct-aws-health-permissions). Without them, the findings don't name your affected resources.

The following inline policy grants the AWS Secrets Manager access that scheduled runs need to retrieve source clone credentials. Attach it to the execution role alongside the [`AWSTransformCustomFullAccess`](security-iam-awsmanpol.md#security-iam-awsmanpol-AWSTransformCustomFullAccess) managed policy, replacing {{region}} and {{account-id}} with the AWS Region and account the schedule runs in.

```json
{
  "Version": "2012-10-17", 		 	 	 
  "Statement": [
    {
      "Sid": "AtxSourceCredentials",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": "arn:aws:secretsmanager:{{region}}:{{account-id}}:secret:atx/*"
    }
  ]
}
```

### Permissions for chat
<a name="ct-chat-permissions"></a>

Chat reads your data with your own IAM permissions, so your IAM policies apply. Lists and details in chat show only what you can view on the continuous modernization pages. To read your data, chat needs the following permissions:
+ `transform-custom:ListSources`
+ `transform-custom:GetSource`
+ `transform-custom:ListRepositories`
+ `transform-custom:GetRepository`
+ `transform-custom:ListAnalyses`
+ `transform-custom:GetAnalysis`
+ `transform-custom:ListFindings`
+ `transform-custom:GetFinding`
+ `transform-custom:GetFindingGroups`
+ `transform-custom:ListRemediations`
+ `transform-custom:GetRemediation`

Without these permissions, chat tells you that you don't have permission instead of showing data.

When you choose the button, AWS Transform needs the permissions for that action, in addition to the read permissions:


| Action | Permissions | 
| --- | --- | 
| Run an analysis | `transform-custom:CreateAnalysis` and `transform-custom:GetRepository` on each repository in the analysis. On customer-owned infrastructure, also `transform-custom:UpdateAnalysis`. | 
| Start a remediation | `transform-custom:CreateRemediation`, `transform-custom:UpdateRemediation`, `transform-custom:GetFinding` on each finding, and `transform-custom:GetRepository` on each repository | 
| Dismiss findings, reopen findings, set notes, or clear notes | `transform-custom:BatchUpdateFindings` | 
| Cancel an analysis | `transform-custom:UpdateAnalysis` | 
| Cancel a remediation | `transform-custom:UpdateRemediation` | 
| Create a schedule | `transform-custom:CreateAnalysis`, `transform-custom:GetRepository` on each repository, `scheduler:CreateSchedule`, and `iam:PassRole` on the `AtxSchedulerInvocationRole-{{region}}` role for `scheduler.amazonaws.com` | 

For an analysis or remediation that uses a custom transformation, AWS Transform also needs `transform-custom:ListTransformationPackageMetadata`.

A remediation, a schedule, and an analysis on customer-owned infrastructure run on your continuous modernization stack. For these actions, chat and AWS Transform also need `cloudformation:ListStacks` and `cloudformation:DescribeStacks` to find your stack, and `sqs:SendMessage` to send the job to it. Grant `cloudformation:DescribeStacks` on all stacks, because for a security analysis AWS Transform finds the stack by listing all your stacks.

The AWS managed policy [AWSTransformCustomFullAccess](security-iam-awsmanpol.md#security-iam-awsmanpol-AWSTransformCustomFullAccess) includes all the `transform-custom` permissions in this section. The AWS managed policies [AWSTransformInfrastructureExecutorAccessBatch](security-iam-awsmanpol.md#security-iam-awsmanpol-AWSTransformInfrastructureExecutorAccessBatch) and [AWSTransformInfrastructureExecutorAccessEC2](security-iam-awsmanpol.md#security-iam-awsmanpol-AWSTransformInfrastructureExecutorAccessEC2) include the other permissions for your compute mode. To grant only what chat uses, create a policy with the permissions for the actions you need.

### Tags
<a name="ct-access-tags"></a>

Tag sources, analyses, remediations, infrastructure, and credentials with `key=value` pairs, and use IAM tag conditions so that each team sees only its own resources. The **Analyses** list filters by tag. To apply tags, use the AWS Transform CLI. See [Tagging and access control](ct-developer-tools.md#ct-tagging).