

# Ops Agent Spaces, Insights & Statistics Dashboard (OASIS)

## Introduction
<a name="introduction"></a>

The Ops Agent Spaces, Insights & Statistics Dashboard (OASIS) gives operations, platform, and engineering leaders a single pane of glass for [AWS Ops Agent](https://aws.amazon.com/devops-agent/) across one or many AWS organizations. It shows where the agent is used, how much work it does, how well its investigations go, and what would help it do more. The data comes from the journal that the agent writes while it works, collected from every account of each organization in scope and from every Region in scope, into one set of tables. AWS Ops Agent was formerly named AWS DevOps Agent; its API, IAM service prefix, and resource names still use `devops-agent` and `aidevops`.

The dashboard covers:
+ Agent runs, accounts and Agent Spaces using the agent, and active agent hours, with month-over-month trends, a **Show** switch between agent runs and active agent hours, and a **Group by** control
+ Code change risk analysis verdicts, and the tools and skills the agent uses most
+ Investigation results: root causes identified, time to first finding and to conclusion, and a flow chart between two dimensions of your choice
+ How investigations start: from an agent recommendation, from an integration or alarm through a webhook, or by a person in the console
+ Gaps recorded by the agent grouped by the action you can take, patterns across investigations without a confirmed cause, and tool errors grouped by cause
+ Investigation progress by stage, resources that appear most often across investigations, mitigations proposed by the agent, and the reasoning trail of each investigation
+ Chat usage: intent, conversation depth, time of day, tools, AWS services, skills and custom agents used, and actions taken from chat
+ Metered hours per month as reported by AWS, next to the hours measured from the journal
+ Questions about the data in plain language with the AWS Quick chat agent

Explore the [demo dashboard with synthetic data](https://cid.workshops.aws.dev/demo?dashboard=oasis&sheet=default) to see each tab in action.

Key capabilities:

**Example**  

------
#### [ Executive Summary ]
See how much AWS Ops Agent is used across the organization. An *agent run* is an investigation, evaluation, code change risk analysis, custom agent run, or chat started by your users or integrations. Background system learning and grader runs are left out.  
+ KPIs: agent runs and their trend, accounts and Agent Spaces using the agent, investigations with findings, active and billed agent hours, and failed runs
+ Agent runs or active agent hours per month, and their share, by run type, account, Region, Agent Space, payer, or status (**Show** and **Group by** controls)
+ Metered hours per month as reported by AWS, and the most active accounts and Agent Spaces
+ Code change risk analysis verdicts, and the most used tools and skills  
![The Executive Summary tab showing KPI tiles for agent runs, accounts, Agent Spaces, investigations, and active and billed agent hours, and agent runs per month and their share, grouped by run type.](https://docs.aws.amazon.com/guidance/latest/cloud-intelligence-dashboards/images/images/dashboards/oasis-executive-summary.png)

------
#### [ Investigations ]
See what investigations achieve and how to help the agent do more.  
+ KPIs: investigations, cause identified, minutes to conclusion, investigation hours, started from a recommendation, and canceled or failed
+ Monthly and weekly outcomes by result, and a flow chart between two dimensions you choose, such as Account → Result or Origin → Result
+ How investigations start, the AWS services investigated, and the time to first finding and to conclusion
+ Gaps grouped by the fix needed, patterns behind investigations without a cause, and tool errors by cause
+ Progress by stage, hot spots, the mitigations the agent proposed, and the reasoning trail of each investigation  
![The Investigations tab showing KPI tiles for investigations, cause identified, minutes to conclusion, investigation hours, investigations started from a recommendation, and canceled or failed investigations, and investigation outcomes per month by result.](https://docs.aws.amazon.com/guidance/latest/cloud-intelligence-dashboards/images/images/dashboards/oasis-investigations.png)

------
#### [ Chats ]
See how your teams use chat with the agent. *Intent* groups chats by keywords in the first user message.  
+ KPIs: chats and their trend, Agent Spaces using chat, user messages, tool calls, custom skill use, and chats where the agent asked back
+ Chats per week and their share by intent, account, Agent Space, conversation depth, skill or custom agent use, and more (**Group chats by** control)
+ What people ask for, who started the chat, and when people chat
+ The tools, AWS services, skills, and custom agents used, tool errors by cause, and the actions taken from chat
+ The first user message of each chat  
![The Chats tab showing KPI tiles for chats, messages and tool calls, the most common intents, and weekly chats grouped by intent.](https://docs.aws.amazon.com/guidance/latest/cloud-intelligence-dashboards/images/images/dashboards/oasis-chats.png)

------
#### [ Ask with AWS Quick ]
After you deploy the dashboard, you can ask the AWS Quick chat agent about the OASIS datasets in plain language, for example "What are the top incident reasons across my organization?". The agent runs code over the datasets, answers with tables and charts, and suggests follow-up questions. For more about using generative AI with the dashboards, see [Generative AI with CID](generative-ai.md).  

![Animated walkthrough of the AWS Quick chat agent answering two questions about OASIS data. For the first question, about the top incident reasons across the organization, the agent runs code over the OASIS datasets, ranks the root causes, describes the patterns behind them, and suggests follow-up questions. For the second question, a follow-up that breaks root causes down by agent space or account, the agent returns tables by account and by Agent Space, a chart of root causes by account, and an explanation of what to fix first.](https://docs.aws.amazon.com/guidance/latest/cloud-intelligence-dashboards/images/images/dashboards/oasis-ai-walkthrough.gif)


------

All tabs share the filter controls for period (the last 6 months by default), payer, account name, account ID, Region, and Agent Space. The Executive Summary tab also has a **Run Type** filter, and the Investigations tab an **Investigation** filter. Select a bar, a slice, or a row to focus the tab on that value.

**Note**  
 **Active agent hours** are the hours the agent spent working, measured from the journal: the sum of gaps of 30 minutes or less between the records of a run. They include code change risk analysis, which is not billed until February 2, 2027.
 **Billed hours** and **Metered hours** are the values reported by AWS through the `GetAccountUsage` API, summed across Regions. Billed hours cover investigations, evaluations, and on-demand work. System learning and grader hours are metered but not billed, and code change risk analysis is not metered until February 2027. The values are reported per account, so the Agent Space and Run Type filters do not apply to them.

## Architecture
<a name="architecture"></a>

The AWS Ops Agent module is part of the [Data Collection Stack](data-collection.md) and uses the same pattern as other organization-wide modules.

![Animated architecture diagram of the OASIS Dashboard. In the Data Collection account](https://docs.aws.amazon.com/guidance/latest/cloud-intelligence-dashboards/images/data-collection/oasis-architecture.gif)


The data flows as follows:

1. An Amazon EventBridge Scheduler schedule in the Data Collection account starts the module’s AWS Step Functions state machine daily.

1. The Account Collector reads the account list from AWS Organizations in each management account configured in the Data Collection Stack, or from an account list file in Amazon S3. With several management accounts, the accounts of all organizations are collected into the same tables.

1. A distributed map runs the collection Lambda function once per account. The function assumes the read-only cross-account role in the member account.

1. For each Region in `RegionsInScope`, the function reads the account usage, the Agent Spaces, the backlog tasks with their executions, the journal records of each task, and the chats discovered through those journals.

1. The function parses each journal record once and writes the fields the dashboard needs as JSONL to the Data Collection bucket. An AWS Glue crawler registers the new partitions.

1. When you deploy the dashboard, `cid-cmd` creates the Athena views that deduplicate the raw tables and add derived measures. The Amazon Quick datasets refresh daily from these views.

The module is read-only in member accounts and does not change your Agent Spaces.

## Prerequisites
<a name="prerequisites"></a>

1. Deploy one or more of the foundational dashboards: [CUDOS, Cost Intelligence, or KPI Dashboard](cudos-cid-kpi.md). This deployment enables the required Amazon Athena and Amazon Quick resources for this dashboard, including the `account_map` view that gives account names.

1. Use AWS Ops Agent in at least one Agent Space in an account in scope.

## Deployment
<a name="deployment"></a>

### Step 1: Deploy or Update Data Collection
<a name="oasis-step-1-deploy-or-update-data-collection"></a>

1.  [Deploy](data-collection-deployment.md) or [update](data-collection-update.md) the [Data Collection Stack](data-collection.md) to version v3.14.13 or later.

1. Set **IncludeOpsAgentModule** to `yes` in both the Data Collection Stack and the read-permissions stack (or StackSet) of the member accounts that use AWS Ops Agent.

1. In **RegionsInScope** of the Data Collection Stack, list every Region where you have Agent Spaces, separated by commas. The default is the deployment Region only. Regions where AWS Ops Agent is not available are skipped.

1. (Optional) Set **OpsAgentIncludeMessageText** to `no` to store counts, statuses, and identifiers only, without chat and finding text. For details, see [Security Considerations](#oasis-security-considerations).

The first collection runs on the daily schedule. To collect right away, start the `CID-DC-ops-agent-StateMachine` state machine in the [AWS Step Functions](https://console.aws.amazon.com/states/home) console. If the `ops_agent_tasks_data` table stays empty, check the CloudWatch Logs of `CID-DC-ops-agent-Lambda` for the counters `account_not_in_scope` (the cross-account role is missing or not trusted), `regions_not_enabled` (the role has no `aidevops` permissions), or `regions_unsupported` (AWS Ops Agent is not available in the Region).

### Step 2: Deploy the Dashboard
<a name="oasis-step-2-deploy-the-dashboard"></a>

During deployment, `cid-cmd` creates the Athena views of the dashboard. The views read the last 6 months of collected data, the current month included.

**Example**  

------
#### [ CloudFormation ]
 **Prerequisite**: To install this dashboard using CloudFormation, you need to install Foundational Dashboards CFN with version v4.0.0 or above as described [here](deployment-in-global-regions.md#deployment-in-global-region-deploy-dashboard) 

1. Sign in to your **Data Collection** account. Choose the following Launch Stack button to open the **pre-populated stack template** in your CloudFormation.

    [![Launch Stack button that opens the pre-populated CloudFormation stack for the OASIS Dashboard](https://docs.aws.amazon.com/guidance/latest/cloud-intelligence-dashboards/images/LaunchStack.svg)](https://console.aws.amazon.com/cloudformation/home#/stacks/create/review?templateURL=https://aws-managed-cost-intelligence-dashboards.s3.amazonaws.com/cfn/cid-plugin.yml&stackName=Ops-Agent-Spaces-Insights-Statistics-Dashboard&param_DashboardId=ops-agent-spaces-insights-statistics&param_RequiresDataCollection=yes) 

1. (Optional) Change the **Stack name** for your template.

1. Leave **Parameters** values as they are.

1. Review the configuration and choose **Create stack**.

1. The stack starts in **CREATE\_IN\_PROGRESS** status. When complete, the stack shows **CREATE\_COMPLETE**.

1. Check the stack output for the dashboard URL.
**Note**  
 **Troubleshooting:** If you see the error `No export named cid-CidExecArn found` during stack deployment, make sure you have completed the prerequisite steps.

------
#### [ Command Line ]

1. Sign in to your **Data Collection** account.

1. Open a command-line interface with permissions to run API requests in your AWS account. We recommend [AWS CloudShell](https://console.aws.amazon.com/cloudshell/home).

1. Run the following command to download and install the CID CLI tool:

   ```bash
   pip3 install --upgrade cid-cmd
   ```

1. Run the following command to deploy the dashboard:

   ```bash
   cid-cmd deploy --dashboard-id ops-agent-spaces-insights-statistics
   ```

   Follow the instructions from the deployment wizard. For more information about command line options, see the [README](https://github.com/aws-solutions-library-samples/cloud-intelligence-dashboards-framework/?tab=readme-ov-file#command-line-tool-cid-cmd) or run `cid-cmd --help`.

------

## Adding New Accounts and Regions
<a name="adding-new-accounts-and-regions"></a>

To start collecting AWS Ops Agent data from additional accounts or Regions:

1. In each new account, update the read-permissions stack with **IncludeOpsAgentModule** set to `yes`.

1. For a new Region, add it to **RegionsInScope** by updating the Data Collection Stack.

You do not need to redeploy the dashboard. New accounts, Regions, and Agent Spaces appear after the next collection and the next Amazon Quick SPICE refresh.

## Update
<a name="update"></a>

When a new version of the dashboard template is released, update your dashboard by running the following command:

```bash
cid-cmd update --dashboard-id ops-agent-spaces-insights-statistics
```

## Data Schema
<a name="data-schema"></a>

The module writes four tables to the Data Collection database. All tables have the columns `account_id`, `account_name`, `region`, and `collection_time`, and the partition keys `payer_id`, `year`, and `month`.


| Table | Content | 
| --- | --- | 
|  `ops_agent_tasks_data`  | One row per backlog task per collection, joined with its primary execution, plus one row per discovered chat (`task_type = CHAT`). Task types include `INVESTIGATION`, `EVALUATION`, `SYSTEM_LEARNING`, `RELEASE_READINESS_REVIEW`, `CUSTOM`, and `CHAT`. | 
|  `ops_agent_journal_records_data`  | One row per journal record: messages, findings with their type and resolution, symptoms, observations, investigation gaps, mitigations, and summaries. The largest table. | 
|  `ops_agent_tool_usage_data`  | One row per tool call, with its status, the AWS service and operation called, the error class for errors, the skill used, and CloudWatch Logs Insights statistics. | 
|  `ops_agent_account_usage_data`  | One row per account and Region per collection with the hours of the current billing period, per category, from `GetAccountUsage`. | 

The following Athena views are created: `ops_agent_tasks_view`, `ops_agent_journal_records_view`, `ops_agent_tool_usage_view`, `ops_agent_account_usage_view`, `ops_agent_task_summary_view`, `ops_agent_findings_view`, and `ops_agent_resources_view`. The views keep the latest snapshot of each task and record. `ops_agent_task_summary_view` adds one row per run with derived measures such as active minutes, findings, gaps, minutes to first finding and to conclusion, tool calls, and the skills used.

**Note**  
 **Chats** are discovered through the journal of the agent’s periodic System Learning runs, because the AWS Ops Agent API lists chats only for the calling identity. A chat appears after the next System Learning run in its Agent Space, and chats in spaces where that run does not happen are not collected.
 **With `OpsAgentIncludeMessageText` set to `no` **, counts, statuses, and identifiers are collected. The length of each text (`text_length`) is always stored, so user messages are still counted. Everything derived from the text is not available: chat and task titles, chat intents, and the gap and mitigation categories show as unclassified, and the lists of questions, findings, and mitigations show no text.
 **Account usage** comes from `GetAccountUsage`, which returns the current billing period only. Metered hours of months before the module was deployed cannot be collected.

## Security Considerations
<a name="oasis-security-considerations"></a>
+  **Read-only access**: With **IncludeOpsAgentModule** set to `yes`, the cross-account role gets only `aidevops:ListAgentSpaces`, `aidevops:ListBacklogTasks`, `aidevops:ListExecutions`, `aidevops:ListJournalRecords`, and `aidevops:GetAccountUsage` on `Resource: "*"` (these actions do not support resource-level permissions). If an Agent Space is encrypted with a customer managed AWS KMS key, the role also needs `kms:Decrypt` on that key through the `aidevops` service. The module does not change your Agent Spaces.
+  **Customer content**: With `OpsAgentIncludeMessageText` set to `yes` (the default), the tables store content written by your users and by the agent: task and chat titles, chat messages (up to 500 characters), finding, gap, and mitigation text (up to 2,000 characters), and tool error messages (up to 200 characters). This is chat and incident content. Anyone with access to the Data Collection bucket, the Athena tables, or the dashboard datasets can read it. Limit access to people who may see that content.
+  **Turning text off**: Set `OpsAgentIncludeMessageText` to `no` to write the free-text columns as null. The change applies to new collections only. To remove text already stored, delete the existing files under `s3://<data-collection-bucket>/ops-agent/`.
+  **Always stored**: Identifiers and metadata such as account, Agent Space, task and execution IDs, statuses, timestamps, tool names, AWS services and operations, error classes, the IAM action named in an access-denied error, log group names, and the resource ARNs or names listed in findings.

## Authors
<a name="authors"></a>
+ Ines Attia, Technical Account Manager
+ Yuriy Prykhodko, Principal Technical Account Manager

## Feedback & Support
<a name="oasis-dashboard-feedback-support"></a>

For feedback and support, see the [Feedback and Support](feedback-support.md) guide.

**Note**  
These dashboards and their content: (a) are for informational purposes only, (b) represent current AWS product offerings and practices, which are subject to change without notice, and (c) does not create any commitments or assurances from AWS and its affiliates, suppliers or licensors. AWS content, products or services are provided "as is" without warranties, representations, or conditions of any kind, whether express or implied. The responsibilities and liabilities of AWS to its customers are controlled by AWS agreements, and this document is not part of, nor does it modify, any agreement between AWS and its customers.