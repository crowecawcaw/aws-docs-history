

# Automatically fill case fields

Amazon Connect Customer populates case fields with information from customer conversations and the case. Agents can review and submit rather than manually typing in each field, saving time and improving data accuracy.

Your agents can use it both when they create a case and when they edit one.

![Edit case page with the Clear form, Generate, and AI auto-fill controls marked 1, 2, and 3.](https://docs.aws.amazon.com/connect/latest/adminguide/images/cases-auto-field-population-controls.png)


![Case fields after population, with a highlighted field marked 4, a suggestion marked 5, and Not enough info marked 6.](https://docs.aws.amazon.com/connect/latest/adminguide/images/cases-auto-field-population-fields.png)


The numbered markers in the preceding images show the following:

1. **Clear form**, which empties every editable field.

1. **Generate**, which populates the case's fields once.

1. The **AI auto-fill** toggle, which populates fields whenever an agent creates or edits a case.

1. The highlight on a field that Amazon Connect Customer populated.

1. A suggestion, shown when a field already holds a value and Amazon Connect Customer found a different one. The human agent accepts or dismisses it.

1. **Not enough info**, shown when neither the case nor the conversation states the value.

## Prerequisites
<a name="cases-ai-auto-field-population-prerequisites"></a>
+ AI agents set up for your instance, with an AI assistant associated with it. For more information, see [Initial set-up for AI agents](ai-agent-initial-setup.md). Without an assistant, the controls do not appear.
+ Cases enabled for your instance. For more information, see [Enable Cases](enable-cases.md).
+ The security profile permissions your agents need. For more information, see [Required permissions](#cases-ai-auto-field-population-permissions).
+ The Connect Customer desktop application. Your agents use this feature there.

## Step 1: Set up the flow
<a name="cases-ai-auto-field-population-setup-flow"></a>

So that Amazon Connect Customer can use the conversation, add the [Connect assistant](connect-assistant-block.md) block to your flows before the contact reaches your agent, and turn on real-time conversational analytics. When your agents create a case, the conversation is the only source available to it.

## Step 2: Set up your case fields
<a name="cases-ai-auto-field-population-setup-fields"></a>

Name and describe your case fields for what they hold. For more information, see [Best practices](#cases-ai-auto-field-population-best-practices).

## What agents see
<a name="cases-ai-auto-field-population-agent-view"></a>

When your agents create or edit a case, they see the following buttons.


| Your agent chooses | What happens | 
| --- | --- | 
| Generate | Amazon Connect Customer populates the case's fields once. | 
| AI auto-fill | Amazon Connect Customer populates fields whenever your agents create or edit a case. | 
| Re-generate | Amazon Connect Customer populates the case's fields again with the latest context, keeping your agent's edits. | 
| Clear form | Empties every editable field, not only the ones Amazon Connect Customer populated. | 

Amazon Connect Customer highlights the values it fills, so your agents can see which values to review.


| On a field that was | Your agent sees | Your agent can | 
| --- | --- | --- | 
| Empty | The value Amazon Connect Customer found, highlighted. | Keep it, or edit it. | 
| Already filled in | The existing value, with Amazon Connect Customer's value offered as a suggestion. | Accept the suggestion, or dismiss it and keep what was there. | 
| Not mentioned in the case or the conversation | Not enough info | Fill it in manually. | 

While Amazon Connect Customer populates the fields, **Save** is unavailable, so your agent reviews the values before the case is saved. A case with more fields takes longer to populate.

## What Amazon Connect Customer populates
<a name="cases-ai-auto-field-population-fields"></a>


| Field type | What Amazon Connect Customer populates | 
| --- | --- | 
| Text (single line) | The value it finds. | 
| Number | The number it finds. | 
| Single select | The value it finds, if that value is one of your field's options. Otherwise it leaves the field empty rather than choose an option your field does not offer. | 
| Checkbox | Selects or clears the box, but only when the case states a yes or a no for that field. | 
| Date/time | The date and the time separately. If the case gives a date but no time, it populates the date and leaves the time as it was. | 

Amazon Connect Customer does not populate URL or multi-line text fields. It also leaves Summary, Assigned User, Assigned Queue, and Customer empty. Case summarization generates the Summary field. For more information, see [Use generative AI-powered case summarization](use-generative-ai-case-summarization.md).

## What Amazon Connect Customer uses
<a name="cases-ai-auto-field-population-sources"></a>

Amazon Connect Customer uses the conversation with the customer, which is the chat or voice transcript, or the email body, plus what the case already records:
+ Field values
+ Field names and descriptions
+ Comments
+ Related contacts
+ SLAs
+ Audit history

**Note**  
Connect Customer retains contact transcripts for 30 days.

We recommend that your agents review generated values to verify accuracy.

What is available depends on when your agent uses it:
+ **Editing a case.** Amazon Connect Customer uses the case, including its fields, comments, related contacts, SLAs, and audit history, plus the transcript of any contact linked to it.
+ **Creating a case.** There is no case yet, so Amazon Connect Customer uses the live conversation only. Your agent needs an active contact, and your flow must capture the transcript. For more information, see [Step 1: Set up the flow](#cases-ai-auto-field-population-setup-flow).

## Required permissions
<a name="cases-ai-auto-field-population-permissions"></a>

Amazon Connect Customer reads a case with your agent's own permissions. Grant your agents these permissions in their security profile.


| Permission | Where | Why your agents need it | 
| --- | --- | --- | 
| View and Edit on Cases | Cases | With this permission, your agent can populate a case and save it. Without either one, the controls don't appear. | 
| View on Audit History | Cases | Includes the case's audit history in what Amazon Connect Customer reads. Without it, your agent still has fields populated, but not from what the case's history records. | 
| View on Connect Assistant | Agent Applications | With this permission, your agent can reach Connect Assistant, which auto-field population runs through. Without it, the controls don't appear. | 

Your agents need **Edit** on Cases in both workflows, including when they create a case. Connect Customer manages the AI agent's own permissions.

**Note**  
Without **View** or **Edit** on Cases, or without **View** on Connect Assistant, the controls do not appear. Check those three first when an agent reports a missing **Generate** control. A missing **View** on Audit History behaves differently: the controls appear and work, and Amazon Connect Customer reads less of the case.

## Troubleshooting case field population
<a name="cases-ai-auto-field-population-troubleshooting"></a>


| Your agent reports | Likely cause | What to do | 
| --- | --- | --- | 
| No Generate control anywhere | A missing permission, or no AI assistant on the instance | Check the required permissions, then check that an AI assistant is associated with your instance | 
| No Generate control when creating a case | No active contact | Creating a case uses the live conversation, so your agent needs a contact in progress | 
| Not enough info on a field | The case and the conversation do not state that value | Expected. Your agent fills it in manually | 
| Fields stay empty when creating a case | Your flow is not capturing the transcript | Add the Connect assistant block and turn on real-time conversational analytics | 
| Nothing is populated | A timeout, or a transient error | Choose Generate again | 
| Values miss something the case history records | The agent does not have View on Audit History | Grant it on their security profile | 
| Save is unavailable | Amazon Connect Customer is still populating the fields | Expected. Save returns when it finishes | 

## Best practices
<a name="cases-ai-auto-field-population-best-practices"></a>
+ **Name and describe your case fields for what they hold.** Amazon Connect Customer reads both a field's name and its description. If a name cannot carry the meaning on its own, use the description to say what the field is for.
+ **Prefer a field type that constrains the value.** A single select, a number, or a date tells Amazon Connect Customer what shape the answer takes, and it checks its answer against your field before it is auto-populated. It can't check free text.
+ **Have your agents review auto-populated values before saving.** Amazon Connect Customer populates the fields, and your agent decides what is stored.
+ **Try it on your own cases first.** Include cases that state nothing about some fields, and cases that are long. This way you see how it behaves before your agents do.
+ **Check your quotas before you enable it broadly.** Auto-field population uses your existing Cases API quotas rather than a pool of its own. **AI auto-fill** uses more of them than **Generate** does, because it runs every time your agents create or edit a case. For more information, see [Connect Customer service quotas](amazon-connect-service-limits.md).