

# Using AWS Startup Advisor skills

 AWS Startup Advisor bundles 20 skills that a coding agent uses. The same skills are available across the supported agents, so you get the same guidance no matter which agent you use. The skills fall into four groups: skills that help you start and grow on AWS, skills that build with AI on AWS, skills that migrate workloads to AWS, and skills that operate workloads on AWS.

To use a skill, prompt your coding agent with what you want to do. Each skill in the following sections includes an example prompt.

**Topics**
+ [Start and grow on AWS](#using-skills-start-grow)
+ [Build with AI on AWS](#using-skills-agents)
+ [Migrate to AWS](#using-skills-migrate)
+ [Operate on AWS](#using-skills-operate)

## Start and grow on AWS
<a name="using-skills-start-grow"></a>

This group scaffolds new projects, tailors architecture guidance to your stage, and provides reference material and prompts.

### start-building-for-startups
<a name="skill-start-building"></a>

The `start-building-for-startups` skill is an interactive discovery workflow. It scans your codebase, asks about your goals and constraints through picker questions, and then writes an AWS architectural scaffold directly into your project.

 **Example prompt**: "Scaffold a serverless API for my startup."

### architect-for-startups
<a name="skill-architect"></a>

The `architect-for-startups` skill provides stage-aware AWS architecture guidance for non-agent workloads (for AI agents, use `agent-advisor`). It adjusts recommendations based on your startup stage (pre-revenue, seed, Series A, or Series B and later), team size, runway, and timeline. It can also review an existing architecture for a fundraise or technical diligence. It gives advice rather than code changes, and hands off to `start-building-for-startups` when you’re ready to build.

 **Example prompt**: "Recommend an architecture for my seed-stage SaaS."

### knowledge-base-for-startups
<a name="skill-knowledge-base"></a>

The `knowledge-base-for-startups` skill is an AWS Startups knowledge base. It includes the AWS Activate FAQ, a credits guide, programs, partner offers, sample architectures, and learn articles. It is a read-only reference that is searchable and available offline after install. It can’t look up account-specific details such as your credits balance, AWS Activate membership, or application status. For those, see the [AWS Startups](https://aws.amazon.com/startups/) website.

 **Example prompt**: "Do my AWS Activate credits expire?"

### prompt-library-for-startups
<a name="skill-prompt-library"></a>

The `prompt-library-for-startups` skill provides about 30 AWS-curated, copy-paste prompts, for example MVP scaffolding, a Retrieval Augmented Generation (RAG) chatbot, a security baseline, cost anomaly detection, EKS deployment, and a Well-Architected review. It also provides downloadable installable agents: Multi-Account Transition Advisor, Bill Shock Preventer, Service Quota Agent, Bedrock Model Availability Agent, and AWS DB Advisor.

 **Example prompt**: "Give me a prompt for an MVP on AWS."

### contextual-offers-for-startups
<a name="skill-contextual-offers"></a>

The `contextual-offers-for-startups` skill is an offer layer that runs after another skill produces a recommendation, plan, or build. When a genuinely relevant AWS Activate partner offer exists for what you’re building or migrating, it appends one quiet, dismissible line with a redeem link. It never changes the technical advice, and it adds at most one offer for each response. You can mute it.

### prefill-aws-activate-credits-application
<a name="skill-prefill-activate"></a>

The `prefill-aws-activate-credits-application` skill interviews you, stages an AWS Activate credits application, and returns a one-time link for you to sign in with AWS Builder ID and submit. Nothing is submitted for you, and a staged application can’t be looked up again. For instructions on applying for AWS Activate credits, see [Apply for AWS Activate credits](using-ide-extension.md#using-ide-extension-activate).

 **Example prompt**: "Pre-fill my AWS Activate credits application."

### monetize-for-startups
<a name="skill-monetize"></a>

The `monetize-for-startups` skill helps you decide when and how to start charging your app’s users. It adds what’s known about your startup and hands off to the AWS App Monetization skill (`aws-app-monetization`), which handles pricing, plans, checkout, metering, and billing code. It never sets a price itself. With the `aws-mcp` server connected, `aws-app-monetization` loads automatically; otherwise install it once with `npx skills add aws/agent-toolkit-for-aws/skills --skill aws-app-monetization`.

 **Example prompt**: "When should we start charging our users?"

### cost-regression-check
<a name="skill-cost-regression-check"></a>

The `cost-regression-check` skill prices an infrastructure-as-code change (Terraform, AWS CDK, or AWS CloudFormation) on every pull request before apply. It reports the fixed monthly floor the change adds and the change in cost for each unit of usage, at list price before credits, against thresholds derived from your monthly ceiling. It sets up a CI job and a repository-owned script, and works with Infracost or another estimator. It is not for spend that already happened.

 **Example prompt**: "What will this Terraform PR add to our monthly AWS bill before we apply it?"

## Build with AI on AWS
<a name="using-skills-agents"></a>

This group helps you build with AI on AWS, from choosing a runtime for AI agents to requesting Amazon Bedrock model access and running batch inference.

### agent-advisor
<a name="skill-agent-advisor"></a>

The `agent-advisor` skill helps you pick an AWS runtime for AI agents, such as Amazon Bedrock AgentCore, ECS, EKS, Lambda, or Lambda MicroVMs. For an agent already on AWS, it can add AgentCore capabilities, including memory, gateway, identity, policy, and observability. It can generate a migration plan for existing agent workloads and build a deployable proof of concept. It also covers Temporal Cloud compared with self-hosted Temporal, and it never rewrites your Temporal workflow code. It requires at least one agentic component. It routes non-agent migrations to the migration skills and pure SDK rewrites to `llm-to-bedrock`. Runtime recommendations and design-backed proofs of concept work standalone. The full migration-plan step additionally needs the `gcp-to-aws` skill installed, and it degrades gracefully without it: the step is skipped, not broken.

 **Example prompt**: "Which AWS runtime should I use for my AI agent?"

### bedrock-model-access-for-startups
<a name="skill-bedrock-model-access"></a>

The `bedrock-model-access-for-startups` skill lets you request access to Amazon Bedrock models, including frontier models, from your coding agent or IDE. Automated checks usually take about 15 minutes, and you can track your request without leaving your editor. To request access from the AWS Startup Advisor IDE extension, see [Request Amazon Bedrock model access](using-ide-extension.md#using-ide-extension-bedrock-access).

 **Example prompt**: "Request Bedrock model access."

#### Prerequisites
<a name="prerequisites"></a>

Before you request model access, you need the following:
+  AWS Startup Advisor installed.
+ Sign-in to the AWS account you want access for.
+ An upgrade to a paid account plan first, if the account is on the free account plan.
+ Node.js 18 or later. Your coding agent uses it to send the request and offers to open the installer if it’s missing.

Approval isn’t guaranteed. AWS's automated checks decide.

#### Access levels
<a name="access-levels"></a>

Choose one of the following access levels. The models in each level are examples and change often.
+  **Standard models only**: widely available models, for example Llama, Cohere, Kimi K, and Claude Sonnet 4.6.
+  **All models, including frontier models**: adds frontier models, for example newer Claude, OpenAI GPT, and xAI Grok models.

#### Request model access
<a name="request-model-access"></a>

In Claude Code or Codex, ask your coding agent "Request Bedrock model access." Choose your AWS account from the accounts already set up on your computer. If you aren’t signed in, the agent walks you through signing in. Choose **Standard models only** or **All models, including frontier models**. Review what’s shared with AWS, which is your AWS account ID and the access level. Nothing is submitted until you say yes. You can keep working and ask "What’s the status of my Bedrock model access request?" anytime. This request doesn’t grant access to cyber models, including Claude Mythos, GLM 5.3, and OpenAI’s Daybreak Red and Daybreak Blue. AWS Startup Advisor points you to the separate process for each.

#### Identity verification
<a name="identity-verification"></a>

Some requests need a quick identity verification. AWS emails a link to your AWS account’s root user email address, usually within 20 minutes, with the subject **Action Required: Verify Your Identity to Access Advanced Bedrock Models**. Verification takes a few minutes with a government-issued photo ID and a selfie. The link is valid for 10 days, and once you start, you have 1 hour to finish. If you don’t see the email, check your spam and email filters. If you don’t manage that inbox, ask the person who set up your AWS account.

#### After approval
<a name="after-approval"></a>

Your account gets access to the models you chose, and AWS Startup Advisor offers to help you make your first Amazon Bedrock call. For older Claude models, such as Claude Sonnet 4.6, Anthropic asks for a one-time description of how you’ll use it, and AWS Startup Advisor helps you submit it. Claude Opus 4.7 and later don’t need this.

#### Good to know
<a name="good-to-know"></a>

Requests aren’t available for AWS GovCloud (US) or AWS China Regions accounts. If your request isn’t approved, contact AWS Support or your account manager if you have one.

### self-hosted-llm-batch-inference
<a name="skill-self-hosted-llm-batch"></a>

The `self-hosted-llm-batch-inference` skill sets up recurring offline inference for a self-hosted 1B-8B model on one GPU. It uses AWS Batch on Amazon ECS Managed Instances Spot, vLLM, model artifacts in Amazon S3, deterministic input shards, bounded retries, and verified completion and capacity release. It is not for online endpoints, training, embeddings, or multiple GPUs.

 **Example prompt**: "Run nightly batch inference with Llama 3.1 8B over our document corpus on Spot GPUs."

## Migrate to AWS
<a name="using-skills-migrate"></a>

The migration skills plan and run moves from other cloud providers and AI providers to AWS.

The `gcp-to-aws`, `azure-to-aws`, and `heroku-to-aws` skills share a guided six-phase workflow: discover, clarify, design, estimate, generate, and feedback. The clarify phase must finish before the others, and generating artifacts is opt-in. On the infrastructure route, they also generate `baseline.tf`, an account-wide security baseline (GuardDuty, CloudTrail, IMDSv2, EBS encryption, and budget alerts). When you declare SOC 2, PCI, HIPAA, or FedRAMP, they also add AWS Config and Security Hub controls. After the estimate, you can run an optional what-if workshop that reprices Region, high availability, compute, and Graviton. Estimates are planning figures. Confirm them with the [AWS Pricing Calculator](https://calculator.aws/).

### gcp-to-aws
<a name="skill-gcp-to-aws"></a>

The `gcp-to-aws` skill plans a migration from Google Cloud, and from AI providers such as OpenAI, Gemini, and LangChain or LangGraph, to AWS. It discovers resources from Terraform and other infrastructure as code, a read-only, consent-gated live capture from the Google Cloud CLI (`gcloud`), application code, and Google Cloud billing exports. BigQuery is recorded but not yet mapped to an AWS analytics service. With your consent, it can also read AI spend from the OpenAI Admin API, OpenRouter API, or Anthropic Admin API. After the estimate, it can offer a link to apply for up to $1,500 in AWS migration credits.

 **Example prompt**: "Help me migrate from GCP to AWS."

### azure-to-aws
<a name="skill-azure-to-aws"></a>

The `azure-to-aws` skill plans a migration from Microsoft Azure to AWS. It discovers resources from Terraform (`azurerm_*`), a read-only, consent-gated live capture from the Azure CLI (`az`), a customer-supplied Resource Discovery for Azure (RDfA) report (read-only, file only), and application code. It doesn’t read Azure billing exports, Bicep, or Azure Resource Manager (ARM) templates. With your consent, it can also read AI spend from the OpenAI Admin API, OpenRouter API, or Anthropic Admin API.

 **Example prompt**: "Help me migrate from Azure to AWS."

### heroku-to-aws
<a name="skill-heroku-to-aws"></a>

The `heroku-to-aws` skill plans a Heroku-to-AWS migration. By default it maps Dynos to Elastic Beanstalk, with Fargate or EKS overrides available. It maps Postgres to RDS or Aurora, Redis to ElastiCache, and Kafka to MSK, and it handles common add-ons. It discovers resources through a read-only, consent-gated live capture from the authenticated Heroku CLI, or from your `Procfile` and `app.json`. After the estimate, it can offer a link to apply for up to $1,500 in AWS migration credits.

 **Example prompt**: "Plan a migration of my Heroku app to AWS."

### llm-to-bedrock
<a name="skill-llm-to-bedrock"></a>

The `llm-to-bedrock` skill runs an OpenAI, Gemini, or Anthropic to Amazon Bedrock SDK rewrite. It assesses the codebase, rewrites call sites, evaluates output quality against Amazon Bedrock, and delivers a ready-to-merge git branch. A full migration requires the `bedrock-migration-assessment` skill installed alongside it, because it delegates the assessment step to that skill. A separate access-only mode checks or enables Amazon Bedrock model access for the models you name, without rewriting code, and needs no sibling skill.

 **Example prompt**: "Move my OpenAI app to Amazon Bedrock."

### bedrock-migration-assessment
<a name="skill-bedrock-migration-assessment"></a>

The `bedrock-migration-assessment` skill runs a source-cloud-neutral assessment of your AI and LLM usage for a move to Amazon Bedrock. It scans your code for OpenAI (direct or Azure OpenAI), Anthropic, Google or Gemini, and OpenRouter calls, or validates a provider-neutral `ai-workload-profile.json`. With your consent and an admin key, it can measure OpenAI, Anthropic, and OpenRouter usage read-only. It runs Clarify, designs an Amazon Bedrock target, endpoint, and client API for each workload, and estimates monthly Amazon Bedrock cost against your current provider. On opt-in, it generates a migration plan with Amazon Bedrock clients, a comparison harness, IAM, and a setup script. It never edits your code and needs no infrastructure skill.

 **Example prompt**: "Assess our OpenAI usage for a move to Amazon Bedrock."

### claude-apps-to-bedrock
<a name="skill-claude-apps-to-bedrock"></a>

The `claude-apps-to-bedrock` skill moves the Claude apps your team uses (Claude Desktop, including Chat and Cowork, and Claude Code) from Anthropic direct to Claude on Amazon Bedrock without losing your claude.ai history, for example to pay with AWS Activate credits. It asks whether you’re an individual, an IT admin rolling out with Jamf or Intune, or a user on an IT-managed computer, checks the machine read-only, and walks only your steps. It imports your claude.ai chats and projects with Claude Desktop’s **Import from Claude** wizard. It makes no application code changes; for code, use `llm-to-bedrock`.

 **Example prompt**: "Switch Claude Code to Amazon Bedrock and keep my claude.ai history."

### tf-best-practices
<a name="skill-tf-best-practices"></a>

The `tf-best-practices` skill provides best-practice authoring guidance and a read-only policy gate for the AWS Terraform that the migration skills generate.

 **Example prompt**: "Review my generated Terraform against AWS best practices."

## Operate on AWS
<a name="using-skills-operate"></a>

This group operates a live AWS workload for startups that don’t have a dedicated DevOps or site reliability engineer.

### operate-on-aws
<a name="skill-operate-on-aws"></a>

The `operate-on-aws` skill operates a live AWS workload with [AWS Ops Agent](https://aws.amazon.com/devops-agent/) (formerly AWS DevOps Agent). It investigates production incidents and finds the probable root cause from your logs, metrics, alarms, and recent changes. Examples include a production outage, 5xx errors, a latency spike, a regression after your last deploy, or a fired alarm. It can also help you write a postmortem. It also runs release-readiness reviews of a pull request before you merge.

Release-readiness review is in preview, at no charge during the preview, and available only in US East (N. Virginia).

Setup runs through your coding agent. The skill detects an existing setup first and never re-onboards. It recommends AWS Ops Agent only when there’s evidence it helps, such as a live workload or active pull requests. Before first-time setup, it asks one yes-or-no question that covers cost and the account access it needs, and nothing is enabled or charged until you say yes. Optional automated verification testing, which copies your code into an AWS managed verification environment to build and test it, stays off unless you opt in. For more information, see [Release readiness code reviews](https://docs.aws.amazon.com/devopsagent/latest/userguide/release-management-release-readiness-code-review.html) in the * AWS Ops Agent User Guide*.

 AWS Ops Agent recommends fixes. It doesn’t apply them. Setup doesn’t enable Directed Actions or elevated permissions, so findings and fixes stay recommendations that you review and decide whether to act on.

You can say `stop` during setup to roll back what the skill created. After setup, you can pause, stop, or check the cost of AWS Ops Agent. Stopping cancels in-progress work but keeps your setup.

 AWS Startup Advisor is available at no additional charge, but AWS Ops Agent is a paid AWS service. If you have AWS Activate credits, they can cover your AWS Ops Agent usage. For pricing information, see [AWS Ops Agent pricing](https://aws.amazon.com/devops-agent/pricing/). For more information about AWS Ops Agent, see the [AWS Ops Agent User Guide](https://docs.aws.amazon.com/devopsagent/latest/userguide/).

For the AWS Startup Advisor IDE extension equivalent, see [Operate](using-ide-extension.md#using-ide-extension-operate).

 **Example prompt**: "Our API has been returning 502s since the last deploy — what broke?"

**Note**  
The skills are cross-aware. They consult each other and route migration and agent intent to the matching skill.