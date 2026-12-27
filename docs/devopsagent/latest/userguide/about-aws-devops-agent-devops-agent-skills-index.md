

# Ops Agent Skills

AWS Ops Agent Skills are modular instruction sets that extend the agent's capabilities with specialized domain knowledge and investigation methodologies tailored to your infrastructure and operational workflows.

## What are Skills
<a name="what-are-skills"></a>

Skills are self-contained directories containing Markdown instructions that provide specialized capabilities to AWS Ops Agent. AWS Ops Agent supports a subset of the [Agent Skills specification](https://agentskills.io/) —an open standard for packaging agent instructions and resources—supporting only non-executable documents: Markdown instructions, PDFs, images, and data files.

**Note**  
** When you enable Sandbox (preview), a skill can also include executable code that the agent runs in the sandbox environment. For more information, see [Set up a Sandbox](configuring-integrations-and-knowledge-sandbox.md#skills-in-the-sandbox).

Every skill requires a SKILL.md file containing instructions you want to provide for your AWS Ops Agent. In addition to the required SKILL.md file, skills can include:
+ **Investigation workflows** for specific scenarios or infrastructure types.
+ **Reference materials** including architecture patterns and operational procedures.
+ **Agent type targeting** – You can target a skill to specific agent types, such as **Incident Triage** or **Code Change Risk Analysis**, to reduce context consumption and improve agent focus. For the full list of agent types, see [Managing Skills](#managing-skills).

## Why use Skills
<a name="why-use-skills"></a>

Skills transform AWS Ops Agent from a general-purpose assistant into a specialist for your infrastructure and operational workflows. Unlike one-time instructions provided in a chat message, Skills are reusable capabilities that load automatically when relevant to tasks performed by AWS Ops Agent.

**Key benefits:**
+ **Specialize your agent** – Tailor AWS Ops Agent with investigation procedures, best practices, and organizational knowledge specific to your infrastructure and operational patterns.
+ **Reduce repetition** – Create investigation workflows once and AWS Ops Agent uses them automatically across all relevant investigations, eliminating the need to provide the same guidance repeatedly.
+ **Compose capabilities** – Combine multiple Skills to build end-to-end investigation workflows. AWS Ops Agent reads multiple skills during execution, such as a skill to retrieve deployments from your custom CI/CD pipeline and a skill to search your code repositories.
+ **Amplify custom tools** – Create skills that guide AWS Ops Agent in using your custom MCP server tools effectively. Skills can document when to invoke specific tools, what parameters to use for different scenarios, and how to interpret results to accomplish workflows specific to your infrastructure.

## How Skills work
<a name="how-skills-work"></a>

When AWS Ops Agent encounters a relevant task, it loads the appropriate skills and follows the instructions to guide its investigation. For example, a "Database Performance Investigation" skill might include step-by-step procedures for analyzing RDS throttling issues, enabling the agent to systematically check alarm status, analyze connection metrics, and identify slow queries.

## Skill structure
<a name="skill-structure"></a>

A skill is organized as a directory containing:

```
my-skill/
├── SKILL.md              # Main skill instructions
├── references/           # Optional: additional reference documentation
└── assets/               # Optional: images, diagrams, data files
```

### SKILL.md
<a name="skillmd"></a>

The `SKILL.md` is the only mandatory file. It contains the core instructions written in Markdown format. This file should:
+ Describe when and how to use the skill.
+ Provide step-by-step investigation procedures.
+ Include decision trees for different scenarios.
+ Document expected outputs and success criteria.

### Frontmatter
<a name="frontmatter"></a>

Frontmatter is the metadata block at the top of a `SKILL.md` file, enclosed between `---` delimiters. It contains the `name` and `description` fields that AWS Ops Agent uses to determine when to activate the Skill during an investigation or task.

```
---
name: rds-performance-investigation
description: Investigation procedures for RDS performance issues including
  connection exhaustion, slow queries, replication lag, and storage capacity.
  Use this skill when investigating database latency, connection errors, or
  read/write performance degradation.
---
```

**name** – A unique identifier for the Skill. Use lowercase letters, numbers, and hyphens only (maximum 64 characters). Must not start or end with a hyphen.

**description** – A detailed explanation of when and why AWS Ops Agent should use this Skill. AWS Ops Agent evaluates this field to decide whether the Skill is relevant to the current task. A vague or missing description can cause the agent to skip the Skill entirely, even if the instructions are well-written.

**Important** – Write the description from the agent's perspective. Include the specific scenarios, services, error types, or symptoms that should trigger the Skill. For example, "Use this skill when investigating database latency, connection errors, or query timeouts for Amazon RDS instances" is more effective than "RDS skill".

When you create a Skill in the UI, the system generates frontmatter automatically from the name and description you provide. Skills uploaded as zip files must include frontmatter in the `SKILL.md` file.

## Example: Complete skill
<a name="example-complete-skill"></a>

The following example shows a complete, well-formed skill for investigating RDS performance issues. It demonstrates the directory structure, SKILL.md frontmatter, actionable investigation procedures, and a supplementary references file.

**Directory structure:**

```
rds-performance-investigation/
├── SKILL.md
├── references/
│   └── rds-metrics-reference.md
└── assets/
    └── rds-investigation-flowchart.png
```

**SKILL.md:**

```
---
name: rds-performance-investigation
description: Investigation procedures for RDS performance issues including
  connection exhaustion, slow queries, replication lag, and storage capacity.
  Use this skill when investigating database latency, connection errors, or
  read/write performance degradation.
---

# RDS Performance Investigation

Use this skill when customers report database latency, connection errors,
query timeouts, or read/write performance degradation.


## Step 1: Check alarm status

Query CloudWatch for active alarms on the affected RDS instance. Look for:
- `DatabaseConnections` exceeding 80% of max_connections
- `ReadLatency` or `WriteLatency` above 20ms
- `FreeStorageSpace` below 20% of total storage
- `ReplicaLag` above 30 seconds (read replicas only)


## Step 2: Analyze connection metrics

Retrieve `DatabaseConnections` over the past hour. If connections are near
the max_connections limit, check for connection pool misconfiguration or
long-running idle connections.


## Step 3: Identify slow queries

Use Performance Insights (`pi:GetResourceMetrics`) to retrieve the top SQL
statements by average active sessions. Focus on queries with high `db.load`
contribution or frequent I/O waits.


## Step 4: Summarize findings

Provide a summary with:
1. Current performance status (healthy / degraded / critical)
2. Root cause hypothesis with supporting metrics
3. Recommended remediation steps ranked by priority
```

**references/rds-metrics-reference.md:**

```
# RDS CloudWatch Metrics Reference


| Metric | Normal Range | Investigation Threshold |
|---|---|---|
| DatabaseConnections | < 70% max_connections | > 80% max_connections |
| ReadLatency | < 5ms | > 20ms |
| WriteLatency | < 5ms | > 20ms |
| FreeStorageSpace | > 30% total storage | < 20% total storage |
| ReplicaLag | < 5 seconds | > 30 seconds |
| CPUUtilization | < 70% | > 85% |
```

## Example: Incident filtering skill
<a name="example-incident-filtering-skill"></a>

Skills targeted to the **Incident Triage** agent type can define criteria for automatically skipping incidents. Use this to filter incidents that don't require investigation. When a new incident matches the skip criteria, AWS Ops Agent marks it as **Skipped**. The system provides a reason explaining why it was filtered.

The following example shows a skill that skips low-priority incidents during scheduled maintenance:

**SKILL.md:**

```
---
name: skip-scheduled-maintenance
description: Skip low-priority incidents during a scheduled maintenance window.
  Use this skill to automatically filter MEDIUM and LOW severity alarms that
  fire during planned maintenance, avoiding unnecessary investigations for
  expected disruptions.
---

# Skip Scheduled Maintenance

Skip all incidents that meet BOTH of the following criteria:

1. The incident arrived between **2025-03-15 02:00 UTC** and **2025-03-15 06:00 UTC**
2. Severity is MEDIUM or LOW

Do NOT skip HIGH or CRITICAL severity incidents, even during the maintenance window.
```

When you create this skill, select **Incident Triage** as the agent type. This ensures the skill is only evaluated during the triage phase.

## Creating Skills
<a name="creating-skills"></a>

Before creating skills, you must have an Agent Space. For more information, see [Creating an Agent Space](getting-started-with-aws-devops-agent-creating-an-agent-space.md).

You can add skills to your Agent Space in these ways:
+ [Create a skill in the UI](#creating-a-skill-in-the-ui), with its instructions in a single SKILL.md file.
+ [Upload a skill](#uploading-a-skill) as a zip file, which can include reference files and assets.
+ [Import a skill from a repository](#importing-a-skill-from-a-repository) on GitHub, and sync it when the repository changes.
+ [Add a published skill from the Skills Catalog](devops-agent-skills-skills-catalog.md#browsing-the-skills-catalog), without a GitHub account or a zip file.

To manage skills programmatically through the AWS CLI or AWS SDKs, see [Managing assets](about-aws-devops-agent-managing-assets.md).

### Creating a skill in the UI
<a name="creating-a-skill-in-the-ui"></a>

Skills created in the AWS Ops Agent Operator Web App contain a name, description, and instructions in a single SKILL.md file.

**To create a skill in the UI:**
+ Navigate to the **Knowledge** page in your Agent Space Operator Web App and choose the **Skills** tab.
+ Choose **Add skill**.
+ Select **Create skill** from the modal.
+ Fill out the skill form:
  + **Name** – Lowercase letters, numbers, and hyphens only (maximum 64 characters). Must not start or end with a hyphen. Example: `rds-throttling-investigation`
  + **Description** – Brief explanation of when to use this skill (minimum 100 characters recommended, maximum 1,024 characters). This helps the agent determine when to activate the skill.
  + **Status** – Set to Active (default) or Inactive. Inactive skills are not used by the agent.
  + **Agent Type** – Select one or more agent types that can use this skill. **Generic** is selected by default and makes the skill available to all agent types. To target specific agents, deselect Generic and choose from: **On-demand**, **Incident Triage**, **Incident RCA**, **Incident Mitigation**, **Incident UI**, **Evaluation**, or **Code Change Risk Analysis**.
  + **Instructions** – Step-by-step procedures in Markdown format. Be specific and actionable.
+ Choose "Create" to save the skill.

The system automatically generates a SKILL.md file with the proper frontmatter structure.

**To edit a skill created in the UI:**
+ Navigate to the skill on the **Knowledge** page **Skills** tab and choose the skill to open it.
+ Choose **Edit**.
+ Modify the name, description, or instructions.
+ Choose **Save changes** to update the skill.

### Uploading a skill
<a name="uploading-a-skill"></a>

Skills uploaded as zip files contain a SKILL.md file plus additional resources such as reference materials or assets.

**Skill structure:**

```
my-skill.zip
├── SKILL.md              # Required: main skill instructions
├── references/           # Optional: reference documentation
│   ├── architecture.md
│   └── troubleshooting.md
└── assets/               # Optional: images, diagrams, data files
    ├── topology.png
    └── metrics.csv
```

**SKILL.md frontmatter requirements:**

Skills uploaded as zip files must include frontmatter in SKILL.md with `name` and `description` fields. AWS Ops Agent uses these fields to determine when to activate the Skill. For details on writing effective frontmatter, see the Frontmatter section earlier in this topic.

```
---
name: rds-performance-analysis
description: Comprehensive RDS performance investigation procedures
  for connection exhaustion, slow queries, and storage capacity issues.
  Use when investigating database latency or read/write degradation.
---


# RDS Performance Analysis


[Your skill instructions here...]
```

**To create a skill via zip upload:**
+ Create a directory with your skill files following the preceding structure.
+ Ensure SKILL.md includes proper frontmatter (name and description).
+ Compress the directory into a .zip file.
+ Navigate to the **Knowledge** page in your Agent Space Operator Web App and choose the **Skills** tab.
+ Choose **Add skill**.
+ Select **Upload skill** from the modal.
+ Drag and drop your .zip file or choose to browse (ZIP files only, maximum 6 MB).
+ Select one or more agent types that can use this skill (**Generic** is selected by default and applies to all agent types; deselect to target **On-demand**, **Incident Triage**, **Incident RCA**, **Incident Mitigation**, **Incident UI**, **Evaluation**, or **Code Change Risk Analysis** specifically).
+ Review the zip file requirements and validation results.
+ Choose "Upload" to add the skill to your Agent Space.

**Important restrictions for skills uploaded as zip files:**
+ **Scripts are currently not supported** – Skills containing scripts in the `scripts/` directory will be rejected during upload. Script execution will be enabled in a future release once agents have access to a secure coding environment.
+ **Size limit** – Total zip file size must not exceed 6 MB (including all files).
+ **SKILL.md required** – The zip file must contain a SKILL.md file with valid frontmatter.

**Best practices for naming skills:**

Use clear, descriptive names like "rds-throttling-investigation" rather than generic names. A good skill name reflects the specific scenario or service it addresses, making it easier to identify the right skill at a glance.

### Importing a skill from a repository
<a name="importing-a-skill-from-a-repository"></a>

You can import skills directly from a GitHub repository directory. AWS Ops Agent fetches the skill content from the repository, extracts the name and description from the SKILL.md frontmatter, and creates the skill in your Agent Space. This allows you to manage skills in version control and import them with a single action.

**Prerequisites:**
+ A GitHub account associated with your Agent Space. To connect a GitHub account, see [Connecting to GitHub](connecting-to-cicd-pipelines-connecting-github.md). Any GitHub account connection enables importing from public repositories. For private repositories, the associated account must have read access to the repository. GitHub Enterprise Server and GitHub Enterprise Cloud with data residency connections are also supported.
+ A GitHub repository containing a valid skill directory with a SKILL.md file at the root.

**Repository structure:**

The repository directory you import must follow the standard skill structure:

```
my-skill/
├── SKILL.md              # Required: must include name and description in frontmatter
├── references/           # Optional: reference documentation
│   └── runbook.md
└── assets/               # Optional: images, diagrams, data files
    └── architecture.png
```

**To import a skill from a repository:**
+ Navigate to the **Knowledge** page in your Agent Space Operator Web App and choose the **Skills** tab.
+ Choose **Add skill**.
+ Select **Import from repository** from the modal.
+ Enter the GitHub directory URL that contains your SKILL.md file. For example: `https://github.com/my-org/my-repo/tree/main/skills/rds-investigation`. For GitHub Enterprise Server or GitHub Enterprise Cloud with data residency, use the URL of your instance instead, for example `https://github.example.com/my-org/my-repo/tree/main/skills/rds-investigation`.
+ Select one or more agent types that can use this skill.
+ Set the lifecycle status (Active or Inactive).
+ Choose **Import skill**.

AWS Ops Agent fetches the directory contents, reads the SKILL.md frontmatter to extract the skill name and description, and imports all files into your Agent Space.

**Viewing imported skills:**

Imported skills appear in the Custom Skills list with a link to the source repository. In the skill detail view:
+ The skill name and description are read-only (managed by your SKILL.md file).
+ The instructions and resource files are displayed in read-only mode.
+ The status and agent type remain editable.
+ A "Last synced" timestamp shows when the skill was last synced from the repository.

**Syncing imported skills:**

When you update the skill files in your repository, you can sync the imported skill to pull the latest changes:
+ Open the imported skill in the detail view.
+ Choose **Sync**.
+ AWS Ops Agent re-fetches the directory contents from the source repository and updates the skill content.

You can also sync from the skills list view by choosing **Sync** on the imported skill row.

**Note:** Syncing replaces the skill content entirely with the current state of the repository directory. Any local changes to editable fields (status, agent types) are preserved.

**Constraints:**
+ **URL format** – Only GitHub URLs are accepted, including GitHub Enterprise Server and GitHub Enterprise Cloud with data residency. The connected GitHub account must match the URL host. For example, a `github.example.com` connection can only import from `github.example.com` URLs, not from `github.com` URLs. You can point to a directory containing a SKILL.md (for example, `https://github.com/org/repo/tree/main/skills/my-skill`), which imports the entire directory including reference files. If the SKILL.md is at the root of the repository, you can also link directly to the file (for example, `https://github.com/org/repo/blob/main/SKILL.md`), which imports only the SKILL.md.
+ **SKILL.md required** – The directory must contain a SKILL.md file with valid frontmatter (name and description).
+ **Maximum directory size** – Total directory size must not exceed 6 MB.
+ **Maximum files** – A directory can contain up to 100 files.
+ **GitHub account required** – Your Agent Space must have an associated GitHub account to import skills. Any associated GitHub account enables importing from public repositories. For private repositories, the associated account must have read access to the repository.

## Community tools
<a name="community-tools"></a>

The [AWS DevOps Agent Tools repository](https://github.com/aws/tools-for-devops-agent) on the GitHub website contains community-contributed skills, custom agents, and MCP servers you can use as-is or as a starting point for writing your own. The repository is maintained by the AWS Ops Agent service team. All contributions go through the same security review bar before being added, so you get rapid delivery of new capabilities with the assurance that each tool meets AWS quality standards. To browse what's available, see the [community skills gallery](https://aws.github.io/tools-for-devops-agent/skills/) on the GitHub website.

Some partner-managed connectors recommend skills from this repository, which you can install when you add the connector to an Agent Space. For more information, see [Recommended skills](configuring-integrations-and-knowledge-using-partner-managed-connectors.md#recommended-skills).

Available skills include:
+ AWS Health event investigation
+ AWS Support case analysis
+ Amazon Virtual Private Cloud (Amazon VPC) DNS investigation
+ Amazon Managed Streaming for Apache Kafka (Amazon MSK) operations
+ Service quota checks
+ Amazon Elastic Kubernetes Service (Amazon EKS) operational reviews
+ Amazon Relational Database Service (Amazon RDS) operational reviews

To use a community skill:
+ **Add from the Skills Catalog** – Choose **Browse catalog** on the **Skills** tab of the **Knowledge** page, find the skill, and add it without a GitHub account. The Skills Catalog lists the skills published from this repository. For details, see [Skills Catalog](devops-agent-skills-skills-catalog.md).
+ **Import from GitHub** – Copy the skill directory URL and paste it into the "Import from repository" flow in the Operator Web App. For details, see [Importing a skill from a repository](#importing-a-skill-from-a-repository).
+ **Upload as zip** – Clone the repository, zip the skill directory, and upload it using the "Upload skill" flow. For details, see [Uploading a skill](#uploading-a-skill).

Most skills include a README with prerequisites and usage instructions.

The repository also includes community custom agents and deployable MCP servers. For details, see [Community custom agents](custom-agents-creating-a-custom-agent.md#community-custom-agents) and [Community MCP servers](configuring-integrations-and-knowledge-connecting-mcp-servers.md#community-mcp-servers).

## Managing Skills
<a name="managing-skills"></a>

AWS Ops Agent provides comprehensive skill management capabilities through the Operator Web App:

**Listing skills** – View all Skills in your Agent Space. The **Knowledge** page **Skills** tab displays skill name, Active or Inactive status, creation date, last updated date, and available actions.

**Viewing skills** – Choose any skill to see its detail view. Skills created in the UI display editable content. You can modify the name, description, or instructions, and then choose **Save changes**. Skills uploaded as zip files display a file tree showing SKILL.md and any additional directories like references/ and assets/. Choose a file in the tree to view or edit it. Skills imported from a repository display their files in read-only mode. Skills that you added from the Skills Catalog open in their own tab instead, which shows the skill's current version in the catalog. For more information, see [Viewing catalog skills](devops-agent-skills-skills-catalog.md#viewing-catalog-skills).

**Selecting agents for a skill** – Configure which agent types can use each skill when creating or editing it. In the Agent Type dropdown, select one or more agent types using the checkboxes: **Generic** (default — applies to all agent types), **On-demand** (conversational queries), **Incident Triage** (initial incident assessment), **Incident RCA** (root cause analysis), **Incident Mitigation** (automated incident response), **Incident UI** (the investigation summary and the [Slack card and replies](connecting-to-ticketing-and-chat-connecting-slack.md#customizing-the-card-and-replies)), **Evaluation** (proactive recommendations), or **Code Change Risk Analysis** (reviews of code and infrastructure changes, see [Code Change Risk Analysis](working-with-devops-agent-code-change-risk-analysis-index.md)). Generic is selected by default and makes the skill available to all agent types. Skills targeted to specific agents reduce context consumption and improve agent focus. You can't change the agent types of a skill that you added from the Skills Catalog.

**Activating and deactivating skills** – Temporarily disable skills without deleting them. On the **Skills** tab, turn off the toggle on the skill's row. The agent stops loading the skill for new investigations, and its content and configuration stay as they are. In-progress investigations continue using the skill. Turn the toggle back on to make the skill immediately available again. To activate or deactivate skills programmatically, see [Activating and deactivating skills](about-aws-devops-agent-managing-assets.md#activating-and-deactivating-skills) on the Managing assets page.

**Updating skills** – How you update a skill depends on how you added it. For a skill that you created in the UI, open it, choose **Edit**, modify the name, description, or instructions, and choose **Save changes**. For a skill that you uploaded as a zip file, open it, edit, add, or remove its files, and then choose **Save changes**. For a skill that you imported from a repository, update its files in the repository, and then choose **Sync**. You can't edit skills that you added from the Skills Catalog. To update one to its current version in the catalog, choose **Sync** on its row. For more information, see [Syncing catalog skills](devops-agent-skills-skills-catalog.md#syncing-catalog-skills).

**Deleting skills** – Permanently remove skills from your Agent Space. On the **Skills** tab, choose the delete icon (trash can) on the skill's row, and then choose **Delete** to confirm. You can't undo a deletion. Deleting a skill can affect in-progress investigations that try to load it. For skills uploaded as zip files, download the zip file before deleting as a backup. Consider deactivating the skill instead of deleting it if you might need it again.

## Migrating from Runbooks
<a name="migrating-from-runbooks"></a>

Existing Runbooks are automatically migrated to Skills with no customer action required. When your Agent Space transitions to the Skills model, all Runbooks are converted to Skills and appear in your Skills UI. After migration, you can:
+ **Review migrated Skills** – Check that the automatic migration correctly converted your Runbooks.
+ **Update as needed** – Edit Skills directly in the UI to refine instructions, update descriptions, or configure agent type targeting.
+ **Expand with references** – For Skills that would benefit from additional reference materials or architecture diagrams, re-create them as zip upload skills with a references/ or assets/ directory.
+ **Create new Skills** – Add new Skills for investigation workflows not previously covered by Runbooks.

Contact AWS Support if you encounter any issues with automatically migrated Skills or need assistance with post-migration updates.