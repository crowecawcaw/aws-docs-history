

# Create rules that act on self-service AI agent interactions in Connect Customer

When a customer interacts with a self-service AI agent in Connect Customer, Connect Customer produces an *AI agent log*: a record of the automated interaction, including the flows and Amazon Lex bots that were used, the AI agents that participated, and whether the contact was escalated to a human agent. Using Connect Customer rules, you can automatically take action when an AI agent log becomes available—for example, create a task to review interactions that escalated to a human, or submit an automated evaluation of the AI agent's performance.

The AI agents that produce these logs are Connect Customer AI agents powered by Amazon Q in Connect, configured for the self-service use case. AI agent log rules run *after* the self-service portion of a contact completes; they are not applied to past interactions that occurred before you created the rule.

Following are some examples of what you can do with AI agent log rules:
+ Create a task to review self-service interactions that the AI agent escalated to a human agent.
+ Send an in-app notification to a supervisor when a specific AI agent handled a contact, or when the AI agent interaction exceeded a duration that you specify.
+ Send an email notification when a specific Amazon Lex bot intent was invoked during the interaction.
+ Submit an automated evaluation of how a specific AI agent or Amazon Lex bot performed during the interaction.

## Prerequisites
<a name="ai-agent-log-rules-prerequisites"></a>
+ Enable AI agents on your Connect Customer instance. AI agent log rules are available only for self-service AI agents powered by Amazon Q in Connect. If AI agents are not enabled, Connect Customer prompts you to enable them when you add an AI agent condition.
+ Your user account must be assigned the **CallCenterManager** security profile, or a security profile that is enabled for **Rules** permissions.
**Note**  
Starting February 2026, you must have permissions to create or edit rules to access the **Rules** page. If you don't, contact your administrator.
+ To choose specific AI agents by name in a condition, your instance must be associated with an Amazon Q in Connect assistant, and your security profile must allow you to view AI agents.

## Step 1: Define conditions
<a name="ai-agent-log-rules-conditions"></a>

1. Log in to Connect Customer with a user account that is assigned the **CallCenterManager** security profile, or that is enabled for **Rules** permissions.

1. On the navigation menu, choose **Analytics and optimization**, **Rules**.

1. Choose **Create a rule**, **Conversational analytics**.

1. Assign a name to the rule.

1. Under **When**, use the dropdown list to choose **AI agent log is available**.

1. Choose **Add condition**, and then choose one or more of the following conditions. All conditions you add must be met for the rule to run.
   + **AI agent**: Apply the rule when a specific Connect Customer AI agent performed the self-service interaction. You can match a specific AI agent and, optionally, a specific version.
   + **AI Agent - Escalation**: Apply the rule based on whether the AI agent escalated the interaction to a human agent. Choose an **Escalation status** of **Escalated to human** or **Did not escalate to human**.
   + **AI agent interaction duration**: Apply the rule based on how long the AI agent was active during the interaction.
   + **Interaction duration**: Apply the rule based on the total duration of the automated (self-service) interaction.
   + **Contact flow**: Apply the rule when a specific flow was used during the interaction.
   + **Lex bot**: Apply the rule when a specific Amazon Lex bot was used during the interaction.
   + **Lex bot interaction duration**: Apply the rule based on how long the Amazon Lex bot interaction lasted.
   + **Lex bot intents**: Apply the rule when a specific Amazon Lex bot intent was invoked during the interaction.
   + **Contact attributes**, **Contact segment attributes**, and **Initiation method**: Apply the rule only when the contact has attribute values, segment attribute values, or an initiation method that you specify.

1. Choose **Next**.

## Step 2: Define actions
<a name="ai-agent-log-rules-actions"></a>

Define what action Connect Customer takes when the conditions are met. For AI agent log rules you can configure the following actions:
+ [Create a rule that generates a task](contact-lens-rules-create-task.md)
+ [Create rules that send email notifications](contact-lens-rules-email.md)
+ [Create rules that send in-app notifications](contact-lens-rules-in-app-notification.md)
+ [Create a rule in conversational analytics that submits an automated evaluation](contact-lens-rules-submit-automated-evaluation.md)

**Note**  
When you add a **Submit automated evaluation** action to an AI agent log rule, you select which participants the evaluation applies to: choose **All** to evaluate every AI agent and Amazon Lex bot on the contact, or select specific AI agents or Amazon Lex bots. This participant selection is unique to AI agent log rules.

## Step 3: Review and save
<a name="ai-agent-log-rules-save"></a>

1. When you are done, choose **Save**.

1. After you add a rule, it is applied to new self-service AI agent interactions that occur after the rule was added. You cannot apply rules to past interactions.