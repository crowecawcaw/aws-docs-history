

# Flows

Flows are multi-step workflows in AWS Quick that automate repetitive tasks without writing code. You describe a process in chat the way you would explain it to a new teammate, and Quick builds the flow. You then run and refine the flow through conversation, and, after you [publish](flows-publishing.md) it, share it with your teammates. For example, you can ask Quick to pull last week's numbers from your sales data, write a summary in your team's report template, and email it to your team. You can then run the same flow every week on a [routine](flows-running-monitoring.md#flows-run-on-routine).

You can build and run flows in AWS Quick on desktop and on the web. From the mobile app and browser extension, you can start a flow and follow its progress, but you can't build or edit one. You manage your flows from **Customize** > **Flows**.

## When to use a flow
<a name="flows-when-to-use"></a>

Skills and flows both shape how work gets done in AWS Quick. The difference is who decides the steps. With a skill, the agent decides the steps as it works. With a flow, you set the steps in advance.
+ Skills give an agent guidance on how to do a task, such as your team's standards and templates. What you reuse is the guidance. Use a skill when you know how the work should be done but the steps can vary. For more information, see [Skills](working-with-skills.md).
+ Flows set the exact steps, their order, and the checks between them. What you reuse is the process itself. Use a flow when the steps are well-defined and repeatable.

Flows suit processes that combine judgment with exact work:
+ Reporting, where you build a monthly business review from a template and data sources and share it with your team.
+ Customer support, where you classify each incoming request, route it to the right team, and draft a reply for review.
+ Operations, where you read incoming claim documents, summarize each case, and route high-priority cases for senior review.

Skills and flows work together. A flow can include several agents, and each one can use skills. You can start with a skill and move to a flow as the process becomes more defined.