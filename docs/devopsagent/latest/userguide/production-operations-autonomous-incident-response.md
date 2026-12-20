

# Autonomous incident response

## Starting Investigations
<a name="starting-investigations"></a>

Incident response investigations can be started in one of three ways.
+ **Built-in integrations** - You can connect an Ops Agent Space to ticketing systems like ServiceNow using built-in integrations. Once connected, Ops Agent incident response investigations will be automatically triggered from support tickets, and your Ops Agent will provide updates of its key findings, root cause analyses, and mitigation plans into the originating ticket.
+ **Webhooks** - You can use webhooks to send events to AWS Ops Agent. For example you can use webhooks to trigger incident response investigations from PagerDuty tickets or Grafana alarms.
+ **Manually** - You can manually start incident response investigations from the Incident Response tab of any Ops Agent Space web app. You can either enter free form text that describes the incident you want your Ops Agent to investigate, and it will create an investigation plan, collect findings, attempt to determine a root cause, and create a mitigation plan when a change is needed. You can also choose from several pre-configured starting points to quickly begin your Investigation: Latest alarm to investigate your most recent triggered alarm and analyze the underlying metrics and logs to determine the root cause, High CPU usage to investigate high CPU utilization metrics across your compute resources and identify which processes or services are consuming excessive resources, or Error rate spike to investigate the recent increase in application error rates by analyzing metrics, application logs, and identifying the source of failures.

![Investigation form with description field, suggestion buttons, and Start Investigation button.](https://docs.aws.amazon.com/devopsagent/latest/userguide/images/2f22200ef528.png)


Once you choose "Start Investigation" you'll be asked to provide some additional details to help the agent focus its work. The investigation dialog includes the following fields:
+ **Investigation details** – Pre-filled with your description. You can edit this to refine the investigation scope.
+ **Investigation starting point** – Optionally describe a specific alarm, metric, log snippet, or other starting point for the agent.
+ **Date and time of incident** – Auto-filled with the current time in UTC format. Adjust if the incident occurred earlier.
+ **Name your investigation** – Auto-generated with a timestamp. You can customize this (maximum 400 characters).
+ **Priority** – Select the investigation priority from the dropdown (Medium is the default).

Review and adjust these fields as needed, then choose "Start investigating..." to begin. You will then be taken to the investigation details page where you can see your Ops Agent in action.

### Viewing the investigation summary
<a name="viewing-the-investigation-summary"></a>

The **Summary** tab provides a concise, live view of an investigation. It updates as AWS Ops Agent collects evidence and refines its analysis.

Depending on the investigation and the available evidence, the summary can include:
+ The incident status, severity, and observed impact
+ The current cause hypothesis or confirmed root cause
+ The current investigation focus and next steps
+ Key metrics and an incident timeline
+ Investigation tasks and their status
+ Proposed or completed mitigation actions
+ Expandable findings and supporting evidence, including links to relevant resources

Choose the **Timeline** tab to review the full chronological record of the agent's investigation steps and tool activity.

### Viewing authentication steps
<a name="viewing-authentication-steps"></a>

When AWS Ops Agent authenticates to a downstream system during an investigation, you can see that step directly in the investigation timeline. For each authentication step, you can see its success or error status. If authentication fails, you can see the failure message and the underlying browser steps the agent took. This replaces a silent gap with actionable detail.

### Viewing sub-agent execution timelines
<a name="viewing-sub-agent-execution-timelines"></a>

To investigate faster, AWS Ops Agent can delegate parts of an investigation to parallel sub-agents. For example, it can gather CPU metrics for different compute services at the same time. Each sub-agent appears in the investigation timeline as its own entry, labeled with a name, the number of tool calls it made, and how long it ran, such as `ec2-cpu-metrics · 5 tool calls · 50s`.

You can expand any sub-agent entry to see its complete nested timeline, including the context and task it was given, its individual reasoning steps with timing, the tool calls it made, and its own findings. You can trace exactly how each part of a parallel investigation reached its conclusions. Collapse the entry again to keep the overall timeline readable.

## Fast agent
<a name="fast-agent"></a>

The *Fast agent* is a feature of AWS Ops Agent that gives you a preliminary root cause early, before the full investigation finishes. It starts with each investigation and investigates the same incident with a narrower set of tools. It stops as soon as it can explain the symptoms, and it doesn't propose a mitigation.

An investigation starts the sub-agents described in [Viewing sub-agent execution timelines](#viewing-sub-agent-execution-timelines) to perform specific tasks. The Fast agent is different: it runs on its own, alongside the investigation.

When the Fast agent finds a root cause, the following happens:
+ The cause section of the **Summary** tab shows that root cause, labeled **Preliminary**. When the investigation identifies its own cause, it replaces the preliminary one.
+ The investigation receives the Fast agent's report once and compares it with its own evidence. Its final root cause can differ from the preliminary one.

The Fast agent runs only when an investigation starts, not when you send a message to an investigation that's already running. It stops when the investigation ends.

### Tracking Fast agent time
<a name="tracking-fast-agent-time"></a>

The Fast agent's time is tracked as investigation time, in addition to the investigation's own time. It runs from when the investigation starts until the Fast agent reports or the investigation ends.

### Turning the Fast agent on or off
<a name="turning-the-fast-agent-on-or-off"></a>

The Fast agent is on by default for each Agent Space, including Agent Spaces created before it was available. To turn it off or back on, you need `aidevops:UpdateAgentSpace`. For more information, see [Ops Agent IAM permissions](aws-devops-agent-security-devops-agent-iam-permissions.md).

To turn the Fast agent off or on in the console:

1. Open the AWS Ops Agent console at [https://console.aws.amazon.com/aidevops/home\#/agent-spaces](https://console.aws.amazon.com/aidevops/home#/agent-spaces), and choose your Agent Space.

1. On the **Configuration** tab, in the **Fast agent** section, turn **Enable the Fast agent** off or on.

1. To confirm turning it off, choose **Turn off the Fast agent**.

The change affects only investigations that start after it. A Fast agent that's already running continues until its investigation ends.

## Chat with an investigation
<a name="chat-with-an-investigation"></a>

You can send a message directly to an investigation while it runs. Use this to redirect the agent's focus, give it information it does not have, or ask it to reconsider a hypothesis — without leaving the investigation and without starting a new one.

Messages you send this way go to the investigation agent itself, and it reads them alongside the evidence it has already collected.

### Sending a message
<a name="sending-a-message"></a>

To send a message to an investigation:

1. Open an investigation from the Incident Response tab of your Ops Agent Space web app.

1. Choose **Chat with investigation** at the bottom of the page. This button is available from any tab of the investigation.

1. AWS Ops Agent switches to the **Timeline** tab and opens a message box below the timeline, so you can watch what the agent is doing as you write.

1. Enter your message and send it. Press **Enter** to send, or **Shift\+Enter** to start a new line.

1. To close the message box, choose the button above it, such as **Back to summary**. It returns you to the tab you came from.

The message box shows **Send as** with your name. Every message is attributed to the identity you signed in with, so the investigation record shows who guided it.

A single message can be up to 32,768 characters. If your message is longer, AWS Ops Agent tells you it is too long and does not send it.

### Queued requests
<a name="queued-requests"></a>

Your message does not interrupt the agent in the middle of a step. AWS Ops Agent queues it, and the agent reads the queue between its reasoning steps. This means a message never arrives partway through a tool call, and the agent applies it with a complete picture of what it was doing.

While a message is waiting, it appears in a numbered **Queued requests** list below the timeline. If you send several messages, they queue in order. Each request leaves the list when the agent picks it up, and the agent's response appears in the timeline.

### Messaging a completed investigation
<a name="messaging-a-completed-investigation"></a>

You can also message an investigation that has already finished. When you do, AWS Ops Agent resumes it: the investigation returns to a running state and the agent continues with your message and its full prior context, in the same investigation.

This is useful when an investigation stops short of an answer, or when new information arrives after it completes.

### When you can chat with an investigation
<a name="when-you-can-chat-with-an-investigation"></a>

**Chat with investigation** is available while an investigation is queued, running, waiting, or completed. It is not available for investigations that were canceled, failed, or timed out.

You can also steer an investigation by talking to your Ops Agent in Chat. For more information, see [On-demand DevOps tasks](working-with-devops-agent-on-demand-devops-tasks.md).

## Fork an investigation
<a name="fork-an-investigation"></a>

A fork is a new investigation that starts from a message in an existing investigation's timeline. A fork inherits the history up to that message, then follows a new direction. The original investigation is not affected. Use a fork to test an alternative hypothesis without losing the original analysis.

### Creating a fork
<a name="creating-a-fork"></a>

To create a fork:

1. In an investigation's **Timeline** tab, choose **Fork from here** (the branch icon) beside an agent or user message.

1. For **Fork starting point**, describe what the fork should investigate differently.

1. Choose **Create fork**.

The fork opens with the original's priority and a **Forked from** link back to its parent. Choose **Show parent steps** to view the inherited history.

### Viewing forks from a message
<a name="viewing-forks-from-a-message"></a>

A forked message shows an **N forks from this message** control. Expand it to see each fork's name and status, and choose a fork to open it.

## Incident triage
<a name="incident-triage"></a>

The triage phase is the first stage of AWS Ops Agent's incident response system. When an external event triggers, such as an alarm from Datadog, an incident ticket from ServiceNow, or a problem from Dynatrace, AWS Ops Agent automatically processes it within seconds to determine whether it should be investigated independently or linked to an existing investigation.

During triage, AWS Ops Agent identifies related incidents and consolidates them into one investigation. This avoids duplicate work and resource waste. When a new incident arrives, AWS Ops Agent compares it with existing investigations. It considers only the investigations that can receive a link, within a 20-minute look-back window. For more information, see [Which investigations an incident can link to](#which-investigations-an-incident-can-link-to). Using AI-powered analysis, it examines factors like component similarities, geographic region, and timing patterns to determine relationships between incidents.

AWS Ops Agent makes one of three decisions:
+ **Linked** – Correlates the incident to an existing investigation and sends a steering message to that investigation with context about the new incident.
+ **Skipped** – The incident matches skip criteria defined in a skill and is automatically dismissed without investigation. For more information, see [Ops Agent Skills](about-aws-devops-agent-devops-agent-skills-index.md).
+ **Proceed** – Schedules a new independent investigation for the incident.

### Which investigations an incident can link to
<a name="which-investigations-an-incident-can-link-to"></a>

Triage can link a new incident to an existing investigation only when two conditions are met. The investigation was created inside the look-back window, and it is in a state that accepts a link.

#### Look-back window
<a name="look-back-window"></a>

The look-back window is 20 minutes. AWS Ops Agent sets it, and you can't change it for your Agent Space. The following conditions affect which investigations triage considers:
+ AWS Ops Agent measures the window back from the time that triage processes the incident. This is normally a few seconds after the incident arrives. It is later if triage is delayed.
+ In a very busy Agent Space, triage considers only the most recent investigations, about 50, ordered by investigation priority, highest priority first.
+ A group of linked investigations counts only if its primary investigation was created inside the window.

#### Investigation states
<a name="investigation-states"></a>

An incident can link only to an investigation that is queued, running, or completed. Triage never links an incident to an investigation that is waiting, awaiting approval, canceled, failed, timed out, or skipped.

When triage links an incident to a completed investigation, it queues a steering message with the details of the new incident. It then moves the investigation back to queued. The investigation resumes as the same investigation, with its prior context. This is the same as when you send a chat message to a completed investigation. For more information, see [Messaging a completed investigation](#messaging-a-completed-investigation). The resumed investigation run counts as investigation time.

Chat and triage differ in one way. You can chat with a waiting investigation, but triage never links an incident to one.

#### Timestamps that triage uses
<a name="timestamps-that-triage-uses"></a>
+ **Existing investigation** – Triage uses the time that the investigation was created. It doesn't use the time of the last activity or the time that the investigation completed.
+ **New incident** – The timestamp of the new incident isn't part of the cutoff. The cutoff is the time that triage processes the incident, minus 20 minutes. In practice, this is when the incident reached AWS Ops Agent.
+ **Source system** – AWS Ops Agent doesn't use the time that the alarm fired in the source system.

### Viewing triage decisions
<a name="viewing-triage-decisions"></a>

When incidents are linked, the primary investigation receives a steering message containing the linked incident's details and correlation reasoning. On your AWS Ops Agent Space web app, you'll see a status of **LINKED** along with correlation reasoning explaining why incidents were linked. The primary investigation displays a list of all linked incidents, allowing you to see the full scope of related issues being investigated together. Your external ticket system (for example, ServiceNow and PagerDuty) and communication channel (Microsoft Teams) will receive a notification that the incident was linked along with correlation reasoning. Slack doesn't post a notice when incidents are linked.

When incidents are skipped, the AWS Ops Agent Space web app displays a status of **SKIPPED** along with the reason explaining why the incident was filtered. Your external ticket system and communication channel also receive a notification that the incident was skipped along with the skip reason.

An integration doesn't receive the linked or skipped notification if its notifications are turned off, or if its notification policy filter excludes the incident. For more information about notification policies, see [Notification policies](connecting-to-ticketing-and-chat-notification-policies.md).

### Correcting triage decisions
<a name="correcting-triage-decisions"></a>

If AWS Ops Agent incorrectly links an incident, you can manually unlink it through the AWS Ops Agent Space web app. This reschedules the unlinked incident as an independent investigation. You can also provide custom correlation rules by creating an AWS Ops Agent Skill containing your correlation logic and associating it with the triage stage.

If AWS Ops Agent incorrectly skips an incident, you can manually unskip it through the AWS Ops Agent Space web app. This reschedules the incident for investigation. To adjust which incidents are skipped, modify or deactivate the skill that defines the skip criteria.

## Investigation time limits
<a name="investigation-time-limits"></a>

AWS Ops Agent applies the following time limits to an investigation. One limit caps how long a run can last. The others are waits for Model Context Protocol (MCP) tool calls and for investigations in connected Agent Spaces:
+ **Investigation run** – Each investigation run is capped at 90 minutes. At the limit, the agent stops and the investigation ends as Completed, not Timed out. A new chat message or triage link starts another 90-minute run.
+ **Inactivity** – An investigation with no agent activity for about 5 minutes ends as Timed out.
+ **MCP tool call** – An MCP tool call that does not return within 5 minutes fails. The investigation continues without its result.
+ **Constellation investigation** – An investigation waits up to 2 hours for an investigation in a connected Agent Space to return. After that, it stops waiting and continues without the result. For more information, see [Agent Space Constellations](configuring-integrations-and-knowledge-agent-space-constellations-index.md).

You can't change the MCP tool call and constellation wait limits. They are service defaults.

## Mitigation plans
<a name="mitigation-plans"></a>

When an investigation establishes the root cause, AWS Ops Agent decides whether a change is needed now and, if it is, creates a mitigation plan for it. The plan appears on the **Mitigation plan** tab of the investigation.

The plan lists the changes that mitigate the incident, grouped into stages, with checks before and after the changes. You can review the plan and ask AWS Ops Agent to run it. For more information about mitigation plans, see [Mitigation plans](production-operations-mitigation-plans-index.md).

## Provide feedback on investigations
<a name="provide-feedback-on-investigations"></a>

After an investigation completes, you can provide feedback on the root cause analysis. This feedback improves future investigation accuracy and enables reporting across your Agent Space.

When you mark an investigation incorrect and give the actual root cause, AWS Ops Agent creates a memory in the [reflections](devops-agent-memories-managed-memories.html#reflect-on-investigation-feedback) memory store. Future investigations of the alarm read this memory to avoid the same mistake.

### How to provide feedback
<a name="how-to-provide-feedback"></a>

You can provide feedback through two methods:
+ **Web app** – In a completed investigation, choose **Add feedback** from the investigation details. A feedback modal opens. You can rate the root cause as correct or incorrect. If incorrect, you can provide the actual root cause. You can also indicate whether steering was needed, assess mitigation correctness, and add additional notes.
+ **Chat** – Tell the agent that the investigation root cause was correct or incorrect during conversation. The agent collects structured feedback conversationally, asking follow-up questions one at a time.

### Feedback fields
<a name="feedback-fields"></a>

When providing feedback, you can specify the following:
+ **Verdict** (required) – Whether the root cause was correct or incorrect.
+ **Actual root cause** – The real root cause if the agent's analysis was wrong.
+ **Steering needed** – Whether the agent needed human guidance during the investigation.
+ **Mitigation correctness** – Whether the suggested mitigation was correct. If incorrect, you can describe what the correct mitigation was.
+ **Additional notes** – Free-form notes about the investigation quality.

### Updating feedback
<a name="updating-feedback"></a>

You can update previously submitted feedback at any time. The most recent submission replaces all prior feedback for that investigation.

### Viewing accuracy metrics
<a name="viewing-accuracy-metrics"></a>

You can ask the agent in chat to summarize your feedback history. The agent reports total feedback count, accuracy percentage, and breakdown by verdict.

### Reporting to AWS
<a name="reporting-to-aws"></a>

When providing feedback, you can opt in to share your feedback with AWS for troubleshooting purposes. Before submitting with this option enabled, the system shows the following disclaimer:

We will use the feedback you submit to troubleshoot and fix the issue. Do not enter personal, confidential, or sensitive information. By submitting this feedback, you agree that AWS may access and use the agent traces related to the feedback for troubleshooting purposes to identify and resolve system issues. These agent traces will not be used for model training.

You must explicitly confirm before feedback is shared with AWS.

## Ask for human support
<a name="ask-for-human-support"></a>

AWS Ops Agent can connect directly with AWS Support to streamline your incident response process. When you need additional help from AWS Support, from your Ops Agent Space web app you can create support cases that automatically share investigation context with AWS Support engineers, reducing the time needed to explain your issue.

### How it works
<a name="how-it-works"></a>

When investigating an incident, AWS Ops Agent builds a comprehensive log of its analysis, including:
+ Root cause investigation findings
+ Metrics, logs, and traces analyzed
+ Code changes and deployment history reviewed
+ Remediation actions recommended
+ Timeline of events and system behavior

You can escalate your investigation to AWS Support directly from the AWS Ops Agent Space web app. When you do, AWS Ops Agent automatically passes its investigation log to AWS Support, providing the support engineer with full context about your investigation without requiring you to manually gather and explain the details.

### Chatting with AWS Support
<a name="chatting-with-aws-support"></a>

Once you create a support case, you can communicate with AWS Support in a separate chat window within your AWS Ops Agent Space web app. This allows you to:
+ Discuss your issue with AWS Support engineers alongside your AWS Ops Agent's investigation timeline
+ View both AWS Ops Agent's automated analysis and AWS Support's expert guidance in the same interface
+ Seamlessly share additional information or clarification as needed

The chat experience keeps your AWS Ops Agent investigation and AWS Support conversation readily accessible, enabling faster collaboration and resolution.

### Support case language
<a name="support-case-language"></a>

When you create a support case through AWS Ops Agent, the case is automatically created in the language configured in your Agent Space's **Agent response language** setting. This ensures that your support case is routed to a support engineer who speaks your preferred language.

For example, if your Agent Space language is set to Japanese, your support case will be routed to a Japanese-speaking support engineer. If no language is configured, or if the configured language is not supported by AWS Support for the selected case category, the case defaults to English.

AWS Support currently supports the following languages for case routing: Chinese, English, French, Japanese, Korean, Portuguese, and Spanish. To change the language used for support cases, update the **Agent response language** setting in your Agent Space configuration. For more information, see [Creating an Agent Space](getting-started-with-aws-devops-agent-creating-an-agent-space.md).

### Support plan requirements
<a name="support-plan-requirements"></a>

Your ability to create and interact with support cases through AWS Ops Agent depends on your AWS Support plan. Please refer to the [ Support Plans user guide](https://docs.aws.amazon.com/awssupport/latest/user/aws-support-plans.html) to learn more about your entitlements.

**Note** Basic Support customers cannot create technical support cases and therefore cannot escalate AWS Ops Agent investigations to AWS Support **Developer Support customers** can create cases through AWS Ops Agent, but must visit the [AWS Support Center](https://console.aws.amazon.com/support/) to correspond with Support engineers, as Developer Support does not include chat-based support **All other plans** can use the integrated chat experience within AWS Ops Agent. For complete details about support plan entitlements, including response times and available case severities, see the [AWS Support Plans User Guide](https://docs.aws.amazon.com/awssupport/latest/user/aws-support-plans.html).

### What information is shared with AWS Support
<a name="what-information-is-shared-with-aws-support"></a>

When you create a support case from AWS Ops Agent Space web app, the following information is automatically shared with AWS Support:
+ **Investigation timeline**: Chronological record of AWS Ops Agent's analysis
+ **Resource information**: Affected AWS resources
+ **Observability data**: Relevant metrics, logs, and traces from your integrated monitoring tools
+ **Recent changes**: Code deployments, infrastructure changes, and configuration updates
+ **Remediation attempts**: Actions AWS Ops Agent recommended
+ **Impact assessment**: Scope and severity of the incident

All data shared with AWS Support follows your existing AWS data residency and security configurations. AWS Ops Agent shares only information related to your specific investigation and respects your organization's data governance policies.

### Getting started
<a name="getting-started"></a>

To use AWS Ops Agent's AWS Support integration:

1. Ensure you have an active AWS Support plan.

1. Verify that the IAM permissions for AWS Ops Agent include support case creation (`support:CreateCase`, `support:DescribeCases`).

1. When AWS Ops Agent is investigating an issue and you need AWS Support assistance, choose **Ask for human support ** from your Ops Agent Space web app.

1. Review the investigation summary that will be shared with AWS Support.

1. Select the appropriate case severity based on your support plan entitlements.

1. Submit the case - AWS Ops Agent automatically includes your investigation log.

The chat window opens automatically, allowing you to begin collaborating with AWS Support immediately.