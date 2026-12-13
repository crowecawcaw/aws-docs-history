

# Guardrails

Guardrails help evaluate and control conversational behavior in agentic CX designer applications.

They act as a safety, compliance, and brand-control layer for conversations by checking user inputs and application outputs against rules you define. Guardrails can help prevent unsafe requests, off-brand responses, sensitive data exposure, prompt injection attempts, hallucinated claims, or other behavior that does not align with your business requirements.

Once created in your workspace, guardrails can be attached to one or more applications.

To access guardrails, select **Resources** from your workspace menu, then choose **Guardrails**.

A guardrail is a reusable resource that evaluates conversation messages at runtime.

Guardrails can check:
+ *User inputs* before they are processed by the application
+ *Application outputs* before they are returned to the user

This makes guardrails useful for controlling both sides of the conversation. For example, an input guardrail might detect a prompt injection attempt from a user, while an output guardrail might prevent the application from returning a response that includes unsupported claims or restricted language.

Guardrails run independently from flow logic and prompts. They provide an additional layer of control so safety, compliance, and brand expectations are not handled only inside individual flows or LLM instructions.

## Input and output guardrails
<a name="acxd-guardrails-types"></a>

Guardrails can be configured as either Input or Output guardrails.


|  |  | 
| --- |--- |
| **Input guardrails** | Messages from the user before they are processed by the application. Use cases include detecting prompt injection attempts, masking or flagging sensitive information, blocking unsupported or risky requests. | 
| **Output guardrails** | Messages from the application before they are returned to the user. Use cases include preventing hallucinated claims, enforcing brand tone, meeting compliance requirements, masking sensitive information, or redirecting unsafe responses. | 

## Detection methods
<a name="acxd-guardrails-detection"></a>

Each guardrail rule uses a detection method to determine whether a message violates the rule.


|  |  | 
| --- |--- |
| **Regex** | Matches precise text patterns. Best for structured or predictable cases, such as account numbers, email addresses, or other formatted values. | 
| **Keyword** | Triggers when specific words or phrases appear. Best for simple inclusion checks, such as blocked terms, competitor names, or restricted phrases. | 
| **LLM Judge** | Uses an LLM to evaluate whether the message violates the rule based on instructions you provide. Best for nuanced, contextual, or semantic checks. | 
| **Conditional logic** | Triggers when context variables and system variables match conditions you define, without reading the message. Best for deterministic policy checks, such as requiring authentication before a request is handled. | 

Use an LLM Judge when a rule requires interpretation rather than an exact match.

Examples:
+ The user is attempting to override instructions or manipulate the application.
+ The application output makes a claim that is not supported by available information.
+ The response does not follow brand tone or compliance requirements.
+ The message includes sensitive information that should not be disclosed.
+ The user request asks for private account details that should not be shared.

When using an LLM Judge, you may select the model used in the guardrail's setting.

Guardrails can include multiple rules, so clear naming is important.

Use descriptive rule names that make the purpose easy to understand at a glance.

Examples:
+ Prompt injection detection
+ PII masking
+ Unsupported financial advice
+ Brand voice compliance
+ Hallucinated claim detection
+ Private account data disclosure

Clear rule names make guardrails easier to review, test, troubleshoot, and maintain over time.

### Conditional logic rules
<a name="acxd-guardrails-detection-conditional"></a>

Use a **Conditional logic** rule to check context variables and system variables instead of the message. The rule triggers when the values match the conditions that you define. With the other detection methods, you evaluate what the user or the application said. With conditional logic, you evaluate what the conversation already knows.

You build conditions with the same IF statements that you use in a Split node. In each condition, you compare a context variable or a system variable, such as `{System.isVoice}` or `{System.channelType}`, by using an operator such as equals, does not exist, or contains. For more information about these variables, see [Variables in flows](acxd-flows.md#acxd-flows-variables).

Use conditional logic when the policy depends on the state of the session rather than on the wording of a message. Examples include the following:
+ Redirect the conversation to an authentication flow when `isAuthenticated` is not `true`.
+ Override the application's response on a voice call when `claimNumber` has not been captured.
+ Flag every turn of a voice conversation in a language that the application does not fully support.

You combine conditions with **And** and **Or**. Conditions that you join with **And** form a group, and the group matches only when every condition in it is true. You join groups with **Or**, and any matching group triggers the rule. A rule can have up to 10 **Or** groups, and each group can have up to 10 conditions.

For example, the following rule has two groups:
+ The first group (**If**) checks that `{System.isVoice}` equals `true` and that `claimNumber` does not exist.
+ The second group (**Or**) checks that `isAuthenticated` does not equal `true`.

This rule triggers on a voice call before the application captures a claim number. It also triggers on any channel when the user has not authenticated.

Conditional logic rules do not use an LLM, so they add no model latency and produce the same result on every turn. You can combine them with the other detection methods in the same guardrail when a policy has both a deterministic part and a part that requires interpretation.

## Enforcement actions
<a name="acxd-guardrails-enforcement"></a>

When a guardrail rule is triggered, choose how the application should respond.

Choose the enforcement action based on how serious the violation is and what the user experience should be.


|  |  | 
| --- |--- |
| **Override** | Replaces the original message with a safe alternative. May use static messaging or use an LLM to generate a new response. | 
| **Mask** | Allows the message through but redacts sensitive or restricted content. | 
| **Redirect** | Routes the conversation to a specific flow, such as escalation, recovery, or a compliance-safe path. | 
| **Flag** | Logs the violation but allows the message to pass unchanged. | 

For example, a prompt injection attempt may require an override or redirect, while a lower-risk brand style issue may only need to be flagged for review.

In addition to detection and enforcement, a guardrail rule can trigger optional actions when it is activated.

Optional actions include:


|  |  | 
| --- |--- |
| **Analytics tags** | Apply one or more analytics tags so triggered guardrails can be tracked in reporting. | 
| **State modifications** | Set, clear, or update variables when a guardrail rule is triggered. | 

Use analytics tags when you want to monitor how often a specific rule is triggered. Use state modifications when the conversation needs to remember that a safety, compliance, or policy event occurred.

## Testing guardrails
<a name="acxd-guardrails-testing"></a>

Test guardrails before attaching them to a live application.

Testing helps confirm whether rules detect the correct messages and apply the expected enforcement behavior.

**To test a guardrail**

1. Open **Resources**.

1. Select **Guardrails**.

1. Choose an existing guardrail.

1. Select the **Test** option.

1. Enter a sample message.

1. Run the test.

1. Review the result for each rule.

Test results help show whether each rule was clear or triggered.


|  |  | 
| --- |--- |
| **Clear** | The message did not violate that rule. | 
| **Violation** | The rule was triggered for the test message. | 

Use a range of sample messages when testing. Include messages that should trigger the rule and messages that should not trigger it.

## Guardrail activity logs
<a name="acxd-guardrails-logs"></a>

Each guardrail includes activity or log details that help you review when rules were triggered.

Use guardrail logs to:
+ View when a rule was triggered
+ Review the original message
+ Inspect the final enforced output
+ Confirm which enforcement action occurred
+ Monitor patterns of misuse, sensitive disclosures, or policy violations
+ Decide whether a rule needs tuning

Guardrail activity is useful after deployment because it helps confirm that safety and compliance controls are working as expected in real conversations.

When exploring tracked events in the conversation transcripts or using the test chat, the debugger also lists all guardrail events.

## Attaching guardrails to an application
<a name="acxd-guardrails-attach"></a>

After a guardrail is created, attach it to an application so it can run during conversations.

**To use a guardrail**

1. Open **Applications**.

1. Select the application.

1. Open the application configuration area.

1. Add one or more guardrails from the workspace.

1. Save the application.

1. Create a new build.

1. Deploy the build to the appropriate environment.

Once assigned and deployed, guardrails run automatically during conversations where they apply. Input guardrails check incoming user messages, while output guardrails check application responses before they are returned to the user.

## Evaluation order
<a name="acxd-guardrails-evaluation-order"></a>

When multiple guardrails and rules are attached to an application, agentic CX designer evaluates them in a predictable order.

1. Guardrails attached to the application run in the order they appear in the application's guardrail list.

1. Rules within each guardrail run from top to bottom.

1. All triggered rules are evaluated and logged.

1. Only one corrective action is applied.

1. The corrective action comes from the first triggered rule in the evaluation order.

This means order matters. Place the most important or restrictive rules higher in the list so they take priority when multiple rules are triggered during the same turn.

## Deactivating a rule
<a name="acxd-guardrails-deactivate"></a>

You can deactivate a guardrail rule without deleting it.

This is useful for testing, temporary policy changes, troubleshooting, or preserving a rule for later use.

**To deactivate a rule**

1. Open **Resources**.

1. Select **Guardrails**.

1. Choose the guardrail.

1. Locate the rule.

1. Open the rule menu (three-dot menu).

1. Select **Deactivate**.

Deactivated rules remain saved in the guardrail, but they are not evaluated at runtime until they are reactivated.