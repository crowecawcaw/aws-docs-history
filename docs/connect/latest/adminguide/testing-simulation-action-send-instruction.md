

# Send instruction actions

Send Instruction actions to simulate customer inputs during your test, allowing you to mimic how a real customer would interact with your contact center experience.

## DTMF input (keypad presses)
<a name="testing-simulation-action-dtmf"></a>

Simulates a customer pressing keys on their phone keypad. This is commonly used for IVR menu navigation where customers select options by pressing numbers.

Configuration options:
+ **Action** – Select "Send Instruction" from the dropdown
+ **Input type** – Choose "DTMF Input"
+ **Parameter** – Enter the key(s) to press (numbers 0-9, \*, or \#)

Use cases:
+ Navigating through menu options ("Press 1 for Sales, Press 2 for Support")
+ Entering account numbers or reference codes
+ Confirming selections with \# or \*

![Action block configuration showing Send Instruction with DTMF Input type selected.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-action-dtmf-input.png)


## Text and voice input
<a name="testing-simulation-action-text-voice"></a>

Simulates customer speaking or typing text responses. This is essential for testing conversational AI, chatbots, and voice-enabled flows.

Configuration options:

Action  
Select "Send Instruction" from the dropdown.

Input type  
Choose "Text/Utterance input".

Prompt  
Provide the customer's response using plain text that the customer would say or type, written in the language you want to simulate, such as "Ich möchte meinen Kontostand wissen."

Language (voice only, optional)  
Choose the language of the response. English (United States) is selected by default. The **Voice** list shows only the voices for this language.

Voice (voice only, optional)  
Choose the Amazon Polly voice the customer speaks with, such as Vicki for German (Germany). If you don't choose a voice, the response is spoken with the default voice, Joanna (English, US).

Engine (voice only, optional)  
Choose the engine for the selected voice: Standard, Neural, or Generative. You must choose a voice before you can choose an engine, and only the engines the voice supports are shown. If you don't choose an engine, Standard is used.

**Note**  
**Language**, **Voice**, and **Engine** don't appear for chat test cases. The voice must support the engine you choose. For the voices and engines available in each language, see [Available voices](https://docs.aws.amazon.com/polly/latest/dg/available-voices.html) in the Amazon Polly Developer Guide. If you import a test case where the voice doesn't support the engine, or the voice name isn't valid, the response isn't spoken, and the observation that expects it fails when the test times out.

![A Send instruction action configured with Text/Utterance input, Language German (Germany), Voice Vicki, and Engine Neural.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-action-send-instruction-language.png)


Use cases:
+ Validating that a Lex bot recognizes intents from Spanish-speaking callers
+ Validating that a German-language IVR responds with the correct German prompts
+ Validating how your experience handles a caller who switches languages partway through the call

![Action block configuration showing Send Instruction with Text/Utterance input type selected.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-action-text-voice-input.png)


## Disconnect
<a name="testing-simulation-action-disconnect"></a>

Simulates a customer ending the call. This is useful for testing how your flow handles customer-initiated disconnections at various points.

Configuration options:
+ **Action** – Select "Send Instruction" from the dropdown
+ **Input type** – Choose "Disconnect"

Use cases:
+ Testing disconnect processes when customers hang up
+ Ensuring no errors occur during unexpected disconnections

![Action block configuration showing Send Instruction with Disconnect input type selected.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-action-disconnect.png)


## Use send instructions with a synthetic customer
<a name="testing-simulation-action-send-instruction-synthetic"></a>

Some steps must happen the same way on every run, such as selecting a specific IVR menu option so a specific branch of your flow always runs. In a test case that uses a synthetic customer, a Send instruction action takes over the customer's side for that one turn. The synthetic customer then continues the conversation from there.

Configuration options:

Observe  
Select "Message received" and enter the prompt to watch for, such as "Press 3 for billing".

Action  
Select "Send instruction".

Input type  
Choose "Dtmf input" to press keys, or "Text/Utterance input" to send an exact response.

Prompt  
Enter the exact text to send. For DTMF input, enter the keys to press in the **DTMF input** field.

Use cases:
+ Pressing 3 at the main menu so the billing branch runs on every test run
+ Sending an exact phrase when the agent asks a specific question, to validate how the agent handles that phrase
+ Entering a fixed account number on the keypad before the AI agent conversation starts

**Note**  
Use a Send instruction action for anything that must be exact, rather than describing it in the reason for contact. The reason for contact guides the synthetic customer, but it doesn't guarantee a specific input.

![The What we checked section with the Expected outcome result and the Functional checks table.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-run-what-we-checked.png)
