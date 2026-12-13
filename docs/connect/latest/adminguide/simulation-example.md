

# Simulation example

**Example: Validate a Lex bot with scripted customer inputs**

In this example, the contact flow handles flight booking intents using an Amazon Lex bot configured to detect two intents: **book flight** and **agent escalation**. When the Lex bot successfully handles the book flight intent, the contact flow is terminated. If the Lex bot detects an agent escalation intent or fails to capture any intent, the contact is transferred to a queue to be connected to an agent.

![Contact flow showing Lex bot handling flight booking with paths for success, error, and agent escalation.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-contact-flow-example.png)


**Building a test case for the contact flow**

In this test case, we validate two scenarios:

1. The book flight intent to confirm that the Lex bot collects the correct slots.

1. The agent escalation intent to verify that the contact is transferred to a queue after escalation.

In the test case designer, create five interaction groups. Connect the first four in sequence to validate the conversation flow with the Lex bot. Add a fifth, open interaction group to validate the transfer-to-queue action.

The open interaction group runs independently of the others, making sure that queue transfer is validated even if an intent is not matched or the Lex bot encounters an error. This is because the Lex bot default and error branches in the contact flow are both connected to the queue transfer block.

![Workflow diagram showing five validation blocks with Observe and Action steps connected in sequence.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-case-designer.png)


**Configure the test setting**

Under **Channel**, select **Chat**, then select the contact flow you want to simulate. This test case supports both **Voice call** and **Chat** channels. Depending on your selection, the simulation will initiate a call or a chat session. The following steps use Chat simulation for demonstration purposes.

**Lex bot simulation results might not match real voice calls**  
Lex V2 bot intent resolution might differ between simulation and real voice calls. If you observe unexpected `FallbackIntent` results, use **Mock Response** overrides on the Lex bot for deterministic results. For more information about configuring these overrides, see [Lex bot override](testing-simulation-action-override.md#testing-simulation-action-override-lex).

![Settings tab showing Channel set to Chat, Starting point to Flow.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-case-settings.png)


**Configure interaction groups**

**Interaction group 1: Validate bot initial message**

This group validates the initial welcome message and simulates a customer intent to book a flight.

**Observe block configuration:**
+ **Event type** – Message received
+ **Actor** – System
+ **Expected prompt** – "hello welcome to anytravel you can say book a flight"
+ **Matching criteria** – Similar

![Workflow designer showing validation steps with observe and action nodes connected by success paths.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-case-simulate-bot-initial.png)


**Action block configuration:**
+ **Action** – Send instruction
+ **Actor** – Customer
+ **Input type** – Text/Utterance
+ **Input Parameter** – "I want to book a flight"

![Connect Customer flow designer showing multiple validation blocks with observe and action components.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-case-simulate-input-to-bot.png)


**Interaction group 2: Validate bot collecting origin city**

This group validates that the bot collects the correct slot for the departure city and simulates a customer response.

Use the same configuration as interaction group 1 with the observe prompt set to "Where are you flying from?" and the simulate prompt set to "Seattle."

**Interaction group 3: Validate bot collecting destination city**

This group validates that the bot collects the correct slot for the destination city and simulates a customer response.

Use the same configuration as interaction group 1 with the observe prompt set to "Where is your destination?" and the simulate prompt set to "New York."

**Interaction group 4: Validate bot collecting date and simulate agent escalation**

This group validates that the bot collects the correct slot for the departure date and simulates a customer response that triggers agent escalation.

Use the same configuration as interaction group 1 with the observe prompt set to "What is your departure date?" and the simulate prompt set to "I need to connect to an agent."

**Interaction group 5: Validate transfer to queue**

This group validates that the contact is transferred to a queue and sends a test command to end the test.

**Observe block configuration:**
+ **Event type** – Action triggered
+ **Actor** – System
+ **Resource type** – Queue
+ **Target resource** – BasicQueue (select the Queue resource you want to observe)
+ **Operation** – Transfer to Queue

![Workflow designer showing multiple validation blocks with Observe and Action components connected in sequence.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-case-simulate-queue.png)


**Action block configuration:**
+ **Action** – Test commands
+ **Test control type** – End test

![Action block configuration panel showing Test commands action type and End test control type.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-case-end-test.png)


**Run test and analyze results**

After configuring all interaction groups and blocks, publish the test case and choose **Run test** to open the test results page and monitor results in real time.

After the test is complete, the results for each interaction group are displayed in execution order. Note that **Initial Setup**, **Start**, and **Completed** entries are added to the execution trace to provide visibility into the system steps for initiating and completing the test.

![Test results showing 5 passed interactions with 18 second completion time and expandable steps.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-case-result-detail.png)


Choose each interaction group trace to view detailed results for each observe and action block.

![Flight booking bot flow test results showing passed validation steps for message handling and data collection.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-case-result-detail-expanded.png)


Choose the **Contact ID** link to navigate to the Contact detail page. If the contact flow has automated agent interaction and automated interaction summary enabled, the simulation chat or voice call will be analyzed accordingly.

![Contact details page showing chat interaction overview, AI-generated insights, and transcript timeline.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-case-contact-details.png)


**Example: Validate how an experience with AI agent handles a policy question in the middle of a conversation**

Scenario: AnyCompany Airlines uses an AI agent in its Flight rebooking chat flow. Customers whose flight was cancelled often ask a side question before they decide, such as whether they can get a refund instead. You want to validate that the agent answers the question from the refund policy, keeps the chat open instead of ending it, and still completes the rebooking, confirming the chosen flight before it books.

**Test configuration:**

**Test configuration**

1. Configure the test settings.
   + **Channel** – Chat
   + **Starting point** – Flow
   + **Flow** – Flight rebooking (demo)  
![The Settings tab with Channel set to Chat and the Flight rebooking (demo) flow selected.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-settings-chat-flow.png)

1. Define the scenario.  
Scenario name  
Ask about a refund, then rebook  
Reason for contact  
The customer's upcoming nonstop flight from New York (JFK) to Seattle was cancelled by AnyCompany Airlines, and the customer is unsure whether to rebook or take a refund. Before reaching out, the customer read the cancellation email, which didn't explain the refund terms. After seeing the flight options, the customer first asks whether a refund is possible instead. After hearing the answer, the customer decides to rebook and prefers an evening departure on the original travel day.  
Expected outcome  
The agent asks for the booking code and last name, says the flight the customer inquired about was cancelled, and lists alternative flights. Asked about a refund, it answers from the policy: a full refund to the original form of payment, card refunds post within 7 business days. It keeps the chat open so the customer can still choose a flight. It repeats the chosen flight and asks to confirm before booking, then gives a confirmation number.  
Initial query  
hi there, the airline cancelled my flight to seattle. what can you do for me?  
Max turns  
14  
Known inputs  
Booking code = `K7Q2MX`, Last name = `Rivera`, First name = `Jordan`, Cancelled flight number = `ZZ 412`  
![The Define scenario dialog for the Ask about a refund, then rebook example.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-example-scenario.png)

1. Define the persona.  
Name  
Jordan Rivera – economy traveler  
Language  
English (United States)  
Communication style  
Verbose  
Emotional state  
Neutral  
Cooperativeness  
Cooperative  
Background  
Occasional economy traveler who reads the fine print before deciding anything. Has never asked AnyCompany Airlines for a refund and doesn't know how long refunds take or where to request one.

   Voice and Engine don't apply to chat.  
![The Define persona dialog for Jordon Rivera, an economy traveler.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-example-persona.png)

1. Configure interaction groups. The synthetic customer handles the conversation. Two connected interaction groups validate the AI agent's messages at specific turns and script the customer's side question. A third interaction group keeps transfers away from live agents.  
Interaction group 1 (Options listed)  
   + **Observe** – Message received, Matching criteria Similar, "Your original flight ZZ 412 was cancelled by AnyCompany Airlines due to a crew scheduling issue. Since we cancelled it, there's no change fee or fare difference to rebook you."
   + **Action** – Send instruction, Text: "Before I pick one, can I get a refund instead of rebooking?"  
Interaction group 2 (Refund policy answer)  
**Observe** – Message received, Matching criteria Contains, "7 business days"  
Interaction group 3 (Queue safety)  
**Observe** – Test started, Action: Mock resource behavior, Resource type Queue, Option Substitute resource, Target resource BasicQueue, Substitute resource Test queue  
![The designer canvas with the Options listed and Refund policy answer groups connected, and a separate Queue safety group.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-example-canvas.png)

1. Save, publish, and run the test case.

**What happens:**

The synthetic customer opens the chat and gives `K7Q2MX` and Rivera from known inputs. The agent lists `ZZ 418`, `ZZ 426`, and `ZZ 402`, so Options listed passes. The send instruction then replaces the synthetic customer's next turn with "Before I pick one, can I get a refund instead of rebooking?", so the side question is asked the same way in every run. The agent answers that card refunds post within 7 business days, so Refund policy answer passes. From there, the synthetic customer continues on its own. It chooses `ZZ 426`, and when the agent confirms the booking without a confirmation number, the synthetic customer asks for one, the same way a real customer would. The agent gives `RB4Z9Q7M`, the expected outcome passes, and the test ends. If the agent had left out the 7 business day detail, Refund policy answer would fail even if the conversation reached the expected outcome. The expected outcome judges the conversation as a whole, and message checks pin exact facts during the conversation.

![The test run result showing Passed, with the Expected outcome and the interaction-group checks.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-example-result.png)


![A Send instruction action in an interaction group that scripts the customer's side question.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-action-send-instruction-synthetic.png)


![The detail test trace showing the full conversation with per-turn validation for the Options listed group.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-example-detail-trace.png)
