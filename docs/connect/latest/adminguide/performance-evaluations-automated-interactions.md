

# Performance evaluations of self-service interactions in Connect Customer

Connect Customer provides you with the ability to automatically evaluate the quality of self-service interactions and get aggregated insights to improve customer experience. Managers can define custom criteria to assess the quality of self-service interactions, that can be filled manually or automatically using insights from conversational analytics, and other Connect Customer data. For example, you can automatically assess if the AI agent repeatedly fails to understand the customer, resulting in poor customer sentiment and transfer to a human agent. Managers can review these insights in aggregate and on individual contacts, alongside self-service interaction recordings and transcripts, to identify opportunities to improve bot or AI agent performance.

**Note**  
Performance evaluations of self-service interactions is only available as part of Connect Customer (with unlimited AI). For more information, see [Connect Customer pricing](https://aws.amazon.com/connect/pricing/).

To automatically evaluate self-service interactions, you need to first [Enable conversational analytics in Connect Customer conversational analytics](enable-analytics.md) (automated interactions include self-service and post-call workflows like surveys). Performance evaluations can evaluate the entire self-service interaction, irrespective of whether it's handled by touch tone, Lex bots, Connect Customer AI agents or custom bots within Connect Customer. The steps to set up automated evaluations of self-service interactions are as follows:
+ [Step 1: Create a draft evaluation form](#step-create-draft-form-self-service)
+ [Step 2: Set up automation](#step-setup-automation-self-service)
+ [Step 3: Set up a rule to automatically submit evaluations of self-service interactions](#step-setup-rule-self-service)

After setting up automation on an evaluation form (step 2), you can use the same form for AI-assisted (human-in-the loop) evaluations. You can manually start an evaluation at which point AI fills the answers automatically. You can then review or revise answers before submission. With this approach, you can also test and optimize automation before you set up rules to automatically submit evaluations (step 3). 

## Step 1: Create a draft evaluation form
<a name="step-create-draft-form-self-service"></a>

You can define custom criteria to evaluate self-service interactions. These criteria can measure self-service resolution, customer experience or bot/AI agent behaviors. To evaluate self-service interactions, set **Contact interaction type ** as automated interaction under additional settings: 

**How to set the contact interaction type**  
When creating or editing an evaluation form, choose **Additional settings**, then under **Contact interaction type**, select **Automated interaction**. If you do not set this, the form defaults to agent interaction and cannot be used to evaluate automated (self-service) contacts.

![Additional settings tab showing Form language dropdown and Contact interaction type with Automated interaction selected.](https://docs.aws.amazon.com/connect/latest/adminguide/images/self-service-eval-form-configuration_1.png)


**How to set the automated participant**  
After you select **Automated interaction**, choose the **Automated participant** that the form evaluates.

Overall  
Evaluates the entire self-service interaction, regardless of which participant handled it (Lex bots, Connect Customer AI agents, or custom bots). This is the default and matches the existing behavior of automated-interaction forms, so forms created before **Automated participant** was available continue to work unchanged.

AI agent  
Scopes the form to a Connect Customer AI agent participant, and makes AI agent-specific metrics available in your questions. When you evaluate a contact with this form, you must specify the ARN of the AI agent to evaluate.

Lex bot  
Scopes the form to a Lex bot participant, and makes Lex bot-specific metrics available in your questions. When you evaluate a contact with this form, you must specify the ARN of the Lex bot to evaluate.

**Important**  
A self-service interaction can involve more than one automated participant, for example a Lex bot and a Connect Customer AI agent in the same session. When a form's automated participant is **AI agent** or **Lex bot**, the evaluation scores that one participant rather than the session as a whole, so you must identify which participant to evaluate by passing its ARN when you start the evaluation. Forms with the **Overall** participant evaluate the session as a whole and do not require a participant ARN.

**Note**  
Participant-specific metrics are only available when the form targets the matching automated participant. For example, an AI agent metric can be used only on a form whose automated participant is **AI agent**. Metrics that apply to the overall interaction (such as session- and tool-level AI metrics) can be used with any automated participant, including **Overall**.

An example evaluation form is as follows:

Section 1: Self-service success  
+ **1.1** Was the contact handled during self-service, without transferring to a human agent? (Single selection)
+ **1.2** Was the customer able to self-serve at least one of their needs? (Single selection)

Section 2: Customer experience  
+ **2.1** What was the overall customer sentiment score during self-service? (Number)
+ **2.2** Did the customer express frustration during self-service? (Single selection)

Section 3: AI agent behaviors  
+ **3.1** Did the AI agent fail to understand the customer and asked them to repeat themselves? (Single selection)
+ **3.2** Was the AI agent rude or aggressive towards the customer at any point? (Single selection)

For additional details, see [Create an evaluation form in Connect Customer](create-evaluation-forms.md).

## How participant scoping works
<a name="self-service-eval-participant-scope"></a>

When a form's **Automated participant** is **AI agent** or **Lex bot**, the evaluation is scoped to the part of the self-service interaction that the selected participant was responsible for, rather than the whole session. Connect Customer builds the transcript that the evaluation sees from the turns attributed to that participant, together with the customer turns in that exchange, so both sides of the conversation are present. Turns that belong to other automated participants are left out. Forms with the **Overall** participant are not scoped and see the entire self-service interaction.

AI agent  
The evaluation includes the turns the selected AI agent produced, along with the customer turns directed to it. When more than one AI agent is active on the same contact, each turn is attributed to a single owning agent, so evaluating one AI agent does not pull in another agent's turns.

Lex bot  
The evaluation includes every turn that occurred under the selected Lex bot, including turns produced by a Connect Customer AI agent that the Lex bot invoked. When a Lex bot calls an AI agent to handle part of the conversation, that AI agent's turns count as part of the Lex bot's interaction, so evaluating the Lex bot covers the full self-service portion handled under that bot.

Connect Customer AI agents can work together on a single contact in two ways, and Connect Customer attributes the turns as follows:

Delegation  
An AI agent can call another AI agent to help produce a response while keeping control of the conversation. These turns are attributed to the controlling (delegating) AI agent, because from the customer's perspective the response is still that agent's. The delegated agent is not treated as the owner of the turn, so scoping a form to a delegated agent returns none of its turns.

Handoff  
An AI agent can transfer control of the conversation to another AI agent. Turns after the transfer are attributed to the agent that took over, while the turn that performs the transfer stays with the agent that handed off. Scoping a form to each agent therefore evaluates only that agent's own portion of the conversation.

**Note**  
Because an **AI agent**-scoped evaluation sees only that agent's own turns, it is best suited to questions about that agent's behavior. Questions about the outcome of the whole session (for example, whether the customer resolved every need without transferring to a human agent) are best evaluated with the **Overall** participant, which sees the entire interaction.

## Step 2: Set up automation
<a name="step-setup-automation-self-service"></a>

You can automatically fill evaluations of self-service interactions using integrated generative AI within evaluation forms, rules and integrated metrics such as customer sentiment.

### Automation using integrated generative AI
<a name="automation-using-integrated-generative-ai"></a>

Type in the question, questions instructions and answer options to be used by AI for evaluating performance of self-service interactions. Under Automation for a question, select ** Option 3: Generative AI**. The AI interprets the text of the question, question instructions, and analyzes the self-service interaction transcript to fill one of the answer options.

Use @ to enter keywords that generative AI can understand - the words system, AI agent and bot refer to any non-human participant that is interacting with the customer. You can use these words interchangeably. 

![Automation tab showing Option 3: Generative AI selected for evaluating AI agent behavior.](https://docs.aws.amazon.com/connect/latest/adminguide/images/self-service-question-gen-ai-automation.png)


### Automation using rules
<a name="automation-using-rules"></a>

Start with setting up a rule:

1. On the navigation menu, choose **Analytics and optimization**, **Rules**.

1. Select **Create a rule**, **Conversational analytics**.

1. Under **When**, use the dropdown list to choose **post-call analysis** or **post-chat analysis**.

Example rules that you can create:

Self-service containment  
+ Add a new condition checking that the queue was not assigned and the contact was handled during the automated interaction.
+ You can also use natural language intent to confirm that the customer did not request for a human agent during the automated interaction with the Lex bot or AI agent.
Connect Customer understands the following keywords within semantic match rules:  
+ **System:** Denotes a bot or AI agent
+ **Agent:** Refers to the human agent
+ **Customer:** The person interacting with the contact center
+ **Automated interaction:** Part of the customer interaction where human agent was not present on the conversation, including self-service interaction with bot or AI agent, and wait time in the queue
+ **Human agent interaction:** Customer interaction with the human agent

![Rule configuration interface showing conditions for conversational analytics post-chat analysis, queue assignment.](https://docs.aws.amazon.com/connect/latest/adminguide/images/self-service-eval-containment-rule.png)

+ If you are using a Connect Customer AI agent, you can also check if the AI agent for self-service escalated to a human or not.

![Define conditions step showing AI Agent Escalation condition with Self service, SalesAgent, and Escalated to human dropdowns.](https://docs.aws.amazon.com/connect/latest/adminguide/images/self-service-eval-ai-agent-escalation-check.png)


Self-service success for at least one intent  
Create a rule using **natural language - semantic match** condition:  
"During the automated interaction, the system successfully fulfilled at least one of the customer requests, such as providing information or completing another service request."

Bot/AI agent failing to understand the customer  
Create a rule using **natural language - semantic match** condition:  
"The system failed to understand the customer and asked the customer to repeat themselves."

Customer expressed frustration  
Create a rule using **natural language - semantic match** condition:  
"Customer expressed frustration during the automated interaction."

After you set up a rule you can use it to answer single selection or multiple selection questions in your evaluation form. For example, if you created a rule to check for self-service containment, then you can use that to answer a question on whether the contact was handled during self-service.

![Automation tab showing Option 2 Contact categories selected with condition and default answer.](https://docs.aws.amazon.com/connect/latest/adminguide/images/self-service-eval-use-rules-in-form.png)


### Automation using metrics
<a name="automation-using-metrics"></a>

You can use contact metrics to automatically answer questions on the self-service experience. For example, you can check for customer sentiment during the automated interaction. To use metrics, make sure that the Question Type is chosen as Number.

![Automation tab showing Option 2: Contact metrics selected with customer sentiment score field.](https://docs.aws.amazon.com/connect/latest/adminguide/images/self-service-eval-metrics-automation.png)


After you have set up automation on every question, you toggle on **Enable automated submission of evaluations** and activate the form. You would then be guided to create a rule to automatically submit the evaluation form.

For additional details, see [Step 6: Enable automated evaluations](create-evaluation-forms.md#step-automate).

## Step 3: Set up a rule to automatically submit evaluations of self-service interactions
<a name="step-setup-rule-self-service"></a>

For self-service interactions handled by an Connect Customer AI agent, create this rule under **Conversational analytics** and, under **When**, choose the **AI agent log is available** event source. This event source runs after a self-service AI agent interaction completes and supports the **Submit automated evaluation** action. For more information about this event source and the conditions it supports, see [Create rules that act on self-service AI agent interactions in Connect Customer](ai-agent-log-rules.md).

You can use the following conditions to identify specific self-service interactions.

AI Agent  
To trigger a self-service interaction evaluation, you can identify if specific AI agent(s) were active on the contact. You can also check for a specific AI agent version.  

![AI Agent condition with Self service selected and SalesAgent specified as the AI agent.](https://docs.aws.amazon.com/connect/latest/adminguide/images/self-service-eval-ai-agent-identification.png)


Custom contact attributes and contact segment attributes  
You can also use **custom contact attributes** and **contact segment attributes** set within flows to identify specific workflows, bots, customer intents or outcomes. For example, you might set a contact attribute within flows, `pizzaOrderBot = true` if a Lex bot called "Pizza Order Bot" is invoked during the conversation.  

![Define conditions page showing pizzaOrderBot contact attribute equals true condition.](https://docs.aws.amazon.com/connect/latest/adminguide/images/self-service-eval-custom-contact-attributes.png)


After you have defined conditions:

1. On the **Define actions** page, provide a category name to identify the rule.

1. Choose **Add action**, select **Submit automated evaluation**, and select the form that you want to use for automatically submitting an evaluation. (This action is already selected on the page if you created the rule when you activate the form.)

**Note**  
For a rule that uses the **AI agent log is available** event source, you must also select the AI agent or Amazon Lex bot participant that the evaluation applies to.

For more information, see [Create a rule in conversational analytics that submits an automated evaluation](contact-lens-rules-submit-automated-evaluation.md).