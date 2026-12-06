

# Simulation concepts

The traditional contact center simulation approaches rely on technical step IDs and transitions that are inconsistent with natural human interaction patterns, creating a disconnect in validation processes. Connect Customer simulation capabilities use an event-driven trigger response model that mirrors natural cause-and-effect reasoning patterns used by QA engineers and business testers. This approach removes the need to know every interaction that are programmed to test and validate the experience. Each test case is constructed as a sequence of observations paired with actions. Dependencies between observations are handled as transitions, creating a logical flow that matches human reasoning while maintaining technical precision. The following terms are used in the test case configuration:

Observations  
Observations represent each complete interaction that includes one observed event expected from the system and many actions to validate or simulate system behaviors.

Events  
Events represent expected behaviors that would come from the system, such as a prompt, a bot message, or a Lambda call.

Actions  
Actions represent what the testing framework should do in response to an event, such as sending DTMF, responding with text, asserting attribute values or ending the test.

Actors  
Actors represent roles to be played in the testing framework. When observing events, actors can be the system or agent, such as a play prompt coming from the system or an agent accepting the contact. When simulating actions, actors can be the customer, system, or agent, such as simulating a customer input DTMF or utterance, or simulating a system response from a Lambda function. 

Synthetic customer  
The synthetic customer is an AI-driven end-customer that plays the customer's side of the conversation. It combines a scenario and a persona, starts at the starting point of your test case, and responds turn by turn to whatever your experience says or sends.

Scenario  
A scenario represents why the customer is contacting you and what success looks like. It includes the reason for contact, the expected outcome, the initial query, stop conditions, and known inputs.

Persona  
A persona represents who is contacting you and how they behave, such as their language, voice, communication style, emotional state, how cooperative they are, and their background.

Known inputs  
Known inputs represent the specific details the synthetic customer shares when your experience asks for them, such as a booking reference, a claim number, or a date of birth. They are name and value pairs, so the synthetic customer gives the exact value you expect instead of inventing one.

Expected outcome  
The expected outcome represents the business result that counts as success, such as the agent confirming a new booking. Unlike an Observe block, the expected outcome isn't tied to a point in the test. It is evaluated throughout the conversation, and the test run ends when it is reached.

Stop conditions  
Stop conditions represent the limits that end a conversation that hasn't reached its expected outcome; a maximum number of turns limit is supported.

## Interaction groups
<a name="testing-simulation-concepts-interaction-groups"></a>

Use interaction groups to create simulated interactions with the contact center. Each interaction group has three defined steps, described as the following blocks: 

Observe  
For each interaction group, you must configure an observe block to validate the expected interaction from the system. There are five event types you can observe: test started, message received, action triggered, action completed, and test completed.  
For voice test cases, Observe matches messages received in the languages you choose in the **Language** field on the **Settings** tab of the test case. You can choose up to five languages, and American English is selected by default. For chat test cases, Observe matches messages in any language, using either **Similar** or **Contains** matching.
![The Observe block in the test simulation configuration.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-observe-block.png)

Check  
This block is optional and is used to validate metadata such as user defined attributes, system attributes, and segment attributes. You can validate more than one attribute in the check block.   
![The Check block in the test simulation configuration.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-check-block.png)

Actions  
This block is optional and is used to override actions, override resources, send instructions, or test control actions. You can use override resources such as Lambda, Lex, Queue, or Hours of Operation with alternative resources or override actions with response values from related actions. You can validate the contact experience without invoking external resources to speed up test execution and prevent real data manipulation, such as preventing replaying a Lambda block that charges a credit card in production environment. You can use send instructions to simulate input to be sent to the contact center experience, such as text/utterance or DTMF tone. Additionally, you can use test control action types to log data and end the test case execution at any point.  
![The Actions block in the test simulation configuration.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-action-block.png)

## How does a synthetic customer differ from scripted customer inputs?
<a name="testing-simulation-concepts-synthetic-vs-scripted"></a>

Both approaches use the same test designer, interaction groups, and test runs. The difference is who supplies the customer's side of the conversation.


|  | Scripted customer inputs | Synthetic customer | 
| --- | --- | --- | 
| Customer's side of the conversation | You add a Send instruction action with the exact input for each turn | The synthetic customer generates each turn from the scenario and persona | 
| Repeatability | Identical on every run | Each run can take a different conversational path toward the same goal | 
| Interaction groups | Required to drive the test using the observe, check, and action blocks | Optional. Use them to validate, mock, or guarantee specific interactions | 
| Pass or fail | Based on your Observe and Check blocks | Based on your expected outcome plus any Observe and Check blocks | 
| Best for | Fixed paths that must produce the same result every time, such as IVR menus and prompts | AI agents, open-ended conversations, and behavior across different types of customers | 

You don't have to choose one or the other. In a single test case, you can send a scripted DTMF input at the main menu so a specific branch always runs, and let the synthetic customer handle the rest of the conversation. For more information, see [Send instruction actions](testing-simulation-action-send-instruction.md).

![An interaction group on the canvas with an Observe block for a received message connected to a Send instruction action, with the synthetic customer enabled.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-synthetic-customer-send-instruction-canvas.png)
