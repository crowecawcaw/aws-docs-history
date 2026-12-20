

# Creating a flow

To create a flow, describe the process in chat. AWS Quick builds the flow and helps you test and refine it before you publish. As you build, Quick uses your memories and knowledge graph. When steps still need working out, Quick can draft the flow for your review, or run through each step with you and save what worked.

Flow runs don't use memory. Each run works only from its inputs, its steps' instructions, and the capabilities that those steps can use.

<a name="flows-create-from-tab"></a>

**To create a flow from the Flows tab**

1. Choose **Customize**, and then choose **Flows**.

1. Choose **Create**. Quick opens a new chat, where you continue with the following procedure.

Before you test, check what each step does, or use test recipients and sample data. A test run performs every step for real, including steps that send email, post messages, or update other systems.

<a name="flows-create-from-chat"></a>

**To create a flow from chat**

1. In chat, describe the process you want to automate. For example, "Every Monday, find the new job applications in my Recruiting space, score each one against the job description, and email me the top five."

1. Review the flow that Quick builds, and describe any changes in chat.

1. Choose **Run** to test the flow.

1. Building the flow might take a few moments. When the flow works as you expect, publish it. For more information, see [Publishing a flow](flows-publishing.md).

## Flow design considerations
<a name="flows-design-considerations"></a>

Quick takes the following into account when it builds a flow:
+ Steps run in order, so later steps use earlier results. Quick runs independent steps in parallel, or processes list items at once with a loop's concurrency.
+ Each step has its own access. For each capability type, a step can use none, any available item, or only the items you add.
+ Some steps need your computer. Steps that use local files, your desktop browser, or local connectors run on your computer, and only while the desktop app is open and connected. When a routine runs the flow and the app isn't connected, the run is skipped.