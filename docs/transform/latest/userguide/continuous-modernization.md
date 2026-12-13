

# AWS Transform continuous modernization

## What is AWS Transform continuous modernization?
<a name="ct-what-is"></a>

Technical debt builds up every day. Runtimes reach end of support, dependencies fall behind, new vulnerabilities are disclosed, and AWS Health notices arrive with deadlines. Most teams still clear it in periodic projects, and by then the backlog is large and every upgrade is harder.

AWS Transform continuous modernization makes that work continuous. It analyzes every repository that you connect on a schedule, groups findings across repositories by the problem they share, and remediates each group with pull requests that you review. It's built for central platform teams that keep many repositories current at once.

![Four benefits of continuous modernization. See everything: findings across all your repositories, by severity. Remediate at scale: one problem, one plan, every affected repository. Beat deadlines: AWS Health notices traced to the code behind them. Stay in control: runs in your account, and every change is a pull request.](https://docs.aws.amazon.com/transform/latest/userguide/images/cmod-benefits-tiles.png)


All analysis and remediation run in your AWS account with your credentials, and your source code stays under your control. Nothing in your repositories changes until you merge a pull request.

## What you can do
<a name="ct-key-capabilities"></a>
+ **See the state of every repository.** The **Dashboard** shows findings by severity across all connected repositories, and how many AWS Transform can remediate automatically.
+ **Remediate one problem everywhere at once.** Findings that share a problem, such as the same library upgrade, form a group. One remediation plan remediates the group in every affected repository, with one pull request for each repository.
+ **Get ahead of AWS Health deadlines.** AWS Health readiness traces planned lifecycle events, such as a Lambda runtime reaching end of support, to the code that pins the version.
+ **Cover problems that no transformation handles yet.** When no managed or custom transformation covers a group, AWS Transform generates a specialized skill for it. You review it before it runs.
+ **Stay current without starting over.** Recurring analyses find new issues and mark resolved findings obsolete, so that your findings always reflect the code as it is.
+ **Apply your own standards.** Run a custom transformation definition as an analysis to find issues specific to your organization, and remediate them with your own transformations.
+ **Ask about your estate.** Chat answers questions about your sources, analyses, findings, and remediations, and can propose actions such as starting a remediation.

## You stay in control
<a name="ct-in-control"></a>
+ **Your account, your credentials.** Analyses and remediations run in your AWS account. Your source code stays under your control.
+ **Every change is a pull request.** Nothing reaches your repositories until you review and merge.
+ **You approve each recommendation.** Groups don't remediate until you approve their transformation or specialized skill. Auto-approve is a setting that you turn on.
+ **Risks are flagged first.** Before you remediate, AWS Transform checks for cross-repository dependencies, mixed environments, and multiple transformations for the same change, and tells you which ones a group misses.
+ **Chat acts only on your say.** Chat proposes one action at a time, runs it only when you choose its button, and uses your IAM permissions.

## Get started
<a name="ct-overview-get-started"></a>

Setup is one page in the AWS Transform web application: connect GitHub, GitLab, or Bitbucket, and choose which analyses keep running. Analyses run with nothing to deploy, except security analyses, which need a stack in your account. To remediate, you deploy a stack in your account once. See [Getting started](ct-getting-started.md).

You can also start from the AWS Health Dashboard (see [Starting from the AWS Health console](ct-aws-health.md#ct-aws-health-start)) or from your IDE or terminal (see [Developer tools](ct-developer-tools.md)).

## Ways to use continuous modernization
<a name="ct-ways-to-use"></a>


| Interface | Use it for | Where to start | 
| --- | --- | --- | 
| **AWS Transform web application (recommended)** | Setting up sources and recurring analyses, reviewing findings, remediating with remediation plans, and asking questions in chat | [Getting started](ct-getting-started.md) | 
| **Agent (Kiro Power, agent plugin)** | Driving continuous modernization from your IDE through conversation | [Developer tools](ct-developer-tools.md) | 
| **AWS Transform CLI** | Scripting, CI pipelines, local repositories, and remote execution options | [Developer tools](ct-developer-tools.md) | 

All three work on the same sources, analyses, findings, and remediations.

## Analysis types
<a name="ct-analysis-types"></a>


| Analysis type (web app) | CLI value | What it finds | 
| --- | --- | --- | 
| Tech debt (rapid) | rapid-techdebt-analysis | Stale versions in package manifests (pom.xml, package.json, requirements.txt). It doesn't analyze source code. | 
| Tech debt (comprehensive) | tech-debt-comprehensive | Debt patterns, code quality issues, architecture concerns, and improvement opportunities in source code. | 
| Security | security | Insecure patterns such as SQL injection, hardcoded secrets, and unsafe deserialization, using AWS Security Agent. Runs on customer-owned infrastructure. | 
| Agentic readiness | agentic-readiness | Readiness for AI agents, scored on 56 criteria in five categories. | 
| Modernization readiness | modernization-readiness | Candidates for containerization, serverless migration, and platform upgrades. | 
| Graviton readiness | graviton-readiness | AWS Graviton (Arm64) compatibility of Java applications: native libraries, dependencies, architecture-specific code, Dockerfiles, build configuration, and JVM flags. | 
| AWS Health readiness | aws-health-readiness | The code behind your AWS Health planned lifecycle events. See [Upgrading resources in AWS Health planned lifecycle events](ct-aws-health.md). | 
| Custom | custom | Issues defined by your own transformation definition. See [Custom analysis](ct-working-with.md#ct-custom-analysis). | 

## Key concepts
<a name="ct-key-concepts"></a>
+ **Source:** Where your repositories live: a GitHub organization or user, a GitLab group or user, a Bitbucket Cloud workspace or Data Center project, or a local directory (CLI only).
+ **Repository:** A repository discovered in a source. You choose which repositories each analysis covers.
+ **Analysis:** One run of one analysis type over a set of repositories. Statuses: pending, running, complete, cancelled, and failed.
+ **Finding:** An issue in one repository, with a severity (high, medium, or low) and a status (open, change ready, dismissed, or obsolete).
+ **Group:** Findings across repositories that share a problem. AWS Transform creates and maintains groups. Findings outside a group are standalone.
+ **Remediation:** Applies a transformation to findings in a repository, and opens a pull request (GitHub, Bitbucket) or merge request (GitLab). A remediation plan remediates several groups together.
+ **Transformation definition:** The instructions for a code change. AWS managed definitions start with `AWS/`, for example `AWS/java-version-upgrade`. Custom definitions are ones that you publish to your account.
+ **Specialized skill:** Instructions that AWS Transform generates for a group when no transformation covers it.

Analyses, except `security` analyses, run on infrastructure that AWS Transform manages, with nothing to deploy. Security analyses and remediations run on a stack that you deploy in your account. See [Infrastructure](ct-working-with.md#ct-infrastructure).