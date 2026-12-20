

# Editing a flow

You can change any part of a flow in chat, such as adding, removing, or reordering steps, changing a step's instructions or code, or changing the flow's inputs. You can also change many step settings directly on the flowchart. Only an owner of a flow can edit it. Your changes are saved to your draft automatically. The draft is yours. Other users don't see it until you publish, and it's available wherever you sign in to AWS Quick. For more information, see [Publishing a flow](flows-publishing.md).

<a name="flows-edit-in-chat"></a>

**To edit a flow in chat**

1. Open the flow, and then choose **Edit**.

1. In the chat, describe the change. For example, "Also add a column for the account owner to the spreadsheet."

1. Review the change on the flowchart, and then run the flow to test it.

To review a step, choose it on the flowchart. A summary shows what the step does, its type, the agent and capabilities it uses, and its inputs and outputs. To go further, choose **Step settings**. Some settings you can edit directly there, and others you can review and then change through chat. For more information, see [Editing a step's settings](#flows-edit-step-settings).

To give feedback on specific steps, add a revision note to each one. Choose the step, enter your comment or question in **Revision note**, and then choose **Add note**. When you are ready, ask Quick in chat to apply your notes. You can also select steps on the flowchart to add them to the chat as context.

If a change you make could break the flow, such as removing the agent or access that a step depends on, Quick tells you and offers to restore it.

## Editing a step's settings
<a name="flows-edit-step-settings"></a>

Each step works from inputs, which come from the flow or from earlier steps, and returns an output that later steps can use. To open a step's settings, choose the step on the flowchart, and then choose **Step settings**. The settings depend on the step type.

### Agent steps
<a name="flows-edit-step-agent"></a>

Agent steps have **Instructions**, **Capabilities**, and **Validations**. In **Instructions**, you can edit the instructions directly, choose the model tier, and reference the flow's inputs by typing an at sign (@). **Capabilities** sets what the step can use. **Validations** sets the rules its output must meet.

### Deterministic steps
<a name="flows-edit-step-deterministic"></a>

Deterministic steps have **Code** and **Capabilities**. **Code** is read-only, and **Capabilities** lists the connectors and system tools the code uses. The code can't directly reach the internet, so it reaches other systems only through its connectors and system tools. To change the code, describe the change in chat.

### Loop steps
<a name="flows-edit-step-loop"></a>

Loop steps have the list the loop goes through and its concurrency, which is how many items it processes at the same time. By default, a loop processes one item at a time. Process several items at once only when they don't depend on each other, and keep the number low when a connected system limits how many requests it accepts. A loop can also stop early when a condition is met.

### Branching steps
<a name="flows-edit-step-branching"></a>

Condition, match, while, and parallel steps have paths, and each path has a short name and a description that appear on the flowchart. A while step checks its condition before every pass, including the first. To change paths and conditions, describe the change in chat.

## Choosing what a step can use
<a name="flows-edit-capabilities"></a>

A step's **Capabilities** tab sets what the step can use, including skills, connectors, spaces, and other resources such as knowledge bases, datasets, and dashboards. You set each type independently, in one of three ways.
+ **None** means the step can't use any resources of that type. For example, a step with no spaces can't read from any space.
+ **All** means that, with **Let agent choose** turned on, the step can use any resource of that type that is available to the user running the flow.
+ **Specific items** means the step uses only the items you add. When you add a space, the step can also use the dashboards, datasets, and knowledge bases in that space.

Agent steps always include a core set of tools and system skills, subject to the settings that you and your administrator choose for them. These include code execution for calculations and data processing, file operations to read and write files (including PDF, Word, PowerPoint, and image files), date and time with time-zone conversion, transcription of audio and video to text, image generation, and document creation skills for Word, PowerPoint, Excel, and PDF files.

Web search and browser automation are included only when a step is given them. Both reach websites outside your organization, and browser automation can act on those websites, so a step uses them only when they are defined for the step. Connectors, and skills that you or your team created, are also included only when the step's **Capabilities** tab lists them.

<a name="flows-edit-change-capabilities"></a>

**To change the capabilities a step can use**

1. Open the flow, and then choose **Edit**.

1. Choose the step on the flowchart, and then choose **Step settings**.

1. On the **Capabilities** tab, do one of the following.
   + To let the step use a specific skill, connector, space, or other resource, choose **Add** next to the type, and then select the item.
   + To let the step use any resource of that type that is available to the user running the flow, turn on **Let agent choose** for that type.
   + To stop the step from using a capability, choose **Remove** next to the item.

A step can use only what its **Capabilities** tab allows. Each connector and system tool also has permissions that decide whether an action runs automatically or needs your approval first, such as before sending an email. Administrators, connector owners, and you set these permissions, and they apply to every step that uses the capability. These settings also decide what a user can change when they set up a routine for the flow. For more information, see [Running a flow on a routine](flows-running-monitoring.md#flows-run-on-routine).

## Adding validations
<a name="flows-edit-validations"></a>

<a name="flows-edit-add-validation"></a>

**To add a validation**

1. Open the flow, and then choose **Edit**.

1. Choose the agent step, and then choose **Step settings**.

1. On the **Validations** tab, choose **Add**, and then describe the rule. For example, "The quote lists every requested product and states the total price." You can add several rules.

1. (Optional) Set **Max retries**.

1. (Optional) To keep the output even when it fails a validation, turn on **Continue if validations fail**.

1. Run the flow to test the validation.

For what each setting does, review the settings on the **Validations** tab.

## Undoing changes
<a name="flows-edit-undoing"></a>

Each change Quick makes in chat shows a card with **Undo**. Quick also keeps your recent draft versions, so you can ask in chat to see what changed or to go back to an earlier version. Going back adds the earlier version as a new draft version, so you can undo that too. To see every change since you last published, ask Quick to compare your draft with the published version.