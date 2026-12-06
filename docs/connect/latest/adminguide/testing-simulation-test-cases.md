

# Create test cases

## Create test case
<a name="testing-simulation-test-case-procedure"></a>

The following procedure shows how to create a test case. 

**To create a test case**

1. Open the Connect Customer console at [https://console.aws.amazon.com/connect/](https://console.aws.amazon.com/connect/).

1. In the main navigation pane, choose **Routing**, and then **Tests** to open the Test case management page.  
![Test case management page showing list of test cases with status, channel, and actions columns.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-management-page.png)

1. Choose **Create test**. The test case opens on the **Designer** tab, with scenario and persona turned on by default.  
![A new test case on the Designer tab with the Configure scenario and persona banner and the scenario and persona panel.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-create-test-case-scenario-persona.png)

1. On the **Settings** tab, under **Simulation**, configure where the test starts.  
Channel  
Choose **Voice call** or **Chat**.  
Language (Voice call only)  
Choose the languages your experience plays during the test. For more information, see [Choose languages for voice test cases](#testing-simulation-choose-languages).  
Starting point  
Choose **Flow** to start at a contact flow, or **Phone number** to start at a phone number claimed in your instance, or choose **Agentic CX Designer** to start at an Agentic CX Designer application. For more information, see [Start a test at an Agentic CX Designer application](#testing-simulation-start-at-agentic-cx).  
Flow  
If the starting point is Flow, choose the contact flow, and optionally an **Alias and Version**. The latest flow version is used by default.  
Incoming phone number (optional)  
Enter the number the simulated contact appears to dial.  
Attributes (optional)  
Enter any contact data to initialize when the test runs.  
![Test settings page showing simulation configuration options including channel, starting point, flow selection.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-settings.png)

1. Choose how to supply the customer's side of the test.  
To use a synthetic customer  
Choose **Configure** in the banner, or **Edit** next to **Scenario** or **Persona** in the **Scenario and persona** panel. Define the scenario, choose **Next**, define the persona, and then choose **Save**. For field details, see [Synthetic customer](testing-simulation-synthetic-customer.md). For guidance on what to write, see [Write effective scenarios and personas](testing-simulation-write-scenarios-personas.md).  
To script each customer input  
In the **Scenario and persona** panel, turn off **Enabled**. You then add each customer input as a Send instruction action when you configure interaction groups.

1. On the **Designer** tab, choose **New interaction** to add interaction groups. For each interaction group, specify an Observe block to validate the expected interaction from the system, then add Check or Action blocks if necessary. Interaction groups are required when you script customer inputs and optional when you use a synthetic customer. For more information, see [Interaction groups](testing-simulation-concepts.md#testing-simulation-concepts-interaction-groups).  
![Designer canvas with New interaction button toolbar.](https://docs.aws.amazon.com/connect/latest/adminguide/images/GIF/test-create-interaction-gif.gif)  
![Interaction 1 designer showing an Observe block with a dropdown menu to add check or action blocks.](https://docs.aws.amazon.com/connect/latest/adminguide/images/GIF/test-add-check-action-block-gif.gif)

1. On the **Details** tab, enter a description and tags. To name the test case, choose the edit icon next to **Enter test case name**.  
![Details tab showing Name, Description , and ARN fields, plus Tags section with Language and Env keys.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-detail.png)

1. Choose **Save**, and then choose **Publish** when the test case is ready to run. The **Test runs** tab becomes available after you run the test case.

## Choose languages for voice test cases
<a name="testing-simulation-choose-languages"></a>

When a voice test case runs, the testing framework transcribes the prompts and messages your experience plays so your Observe blocks can match them. The **Language** field on the **Settings** tab tells the framework which languages to listen for. Choose every language your experience can play during the test, such as both English and Spanish for an IVR that greets callers in English and offers a Spanish option.

**How language detection works:**

One language  
Every prompt is transcribed in that language.

More than one language  
The language of each prompt is identified automatically from the languages you choose.

**Configuration options:**

Language (Voice call only)  
Choose up to five languages. American English is selected by default and counts toward the five, and you can remove it. For the list of supported languages, see [Supported languages for Amazon Transcribe](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html).

![The Settings tab for a voice test case showing selected languages with a Flow starting point and an incoming phone number.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-settings-languages-flow.png)


**Rules for combining languages:**
+ You can choose up to five languages. When you reach five, the other options are unavailable until you remove one.
+ You can choose one dialect per language. For example, if you choose American English, you can't also choose British English, Australian English, or English (India).
+ Some languages, such as Swedish (Sweden) and Vietnamese (Vietnam), can only be used on their own. To choose one of them, remove the other languages first.
+ The Language field doesn't appear for chat test cases.

**Use cases:**
+ Validating an IVR that serves English and Spanish callers
+ Validating that a German-only line plays the correct German prompts
+ Validating a test case whose synthetic customer speaks a language other than English

**Note**  
When you import a test case, blank, duplicate, and unsupported language codes are removed, and no more than five codes are kept.

## Start a test at an Agentic CX Designer application
<a name="testing-simulation-start-at-agentic-cx"></a>

If you build your customer experience in Agentic CX Designer, you can start a test directly at an Agentic CX Designer application instead of at a contact flow or phone number. This enables you to validate the application's conversation with a synthetic customer before you route customers to it from a Connect Customer flow.

**How it works:**

When you choose **Agentic CX Designer** as the starting point, the test doesn't start at one of your contact flows. It starts at `AgenticCXSimulationEntryFlow`, a system-managed flow that Connect Customer creates and maintains for you. This flow contains an Agentic CX block that gives the conversation to the application you select. The Agentic CX session settings on the Settings tab configure that block for the test, so you don't need to build or publish a flow to test the application. You can also create these test cases from the Agentic CX Designer console. For more information, see [Test Agentic CX Designer applications from the Agentic CX Designer console](testing-simulation-agentic-cx-console.md).

**Note**  
`AgenticCXSimulationEntryFlow` doesn't appear in the list of flows in the Connect Customer console, and it's a non-editable, system-managed flow that you can't edit.

### What can you validate when you start at an Agentic CX Designer application?
<a name="testing-simulation-start-at-agentic-cx-validate"></a>

Because the system-managed flow contains only the Agentic CX block, the test focuses on the conversation inside the application. Compare it with starting at a flow or phone number:


|  | Start at a flow or phone number | Start at Agentic CX Designer | 
| --- | --- | --- | 
| Flow that runs | Your contact flow | AgenticCXSimulationEntryFlow, which is a system-managed flow | 
| Observe Message received | Yes | Yes | 
| Send instruction actions | Yes | Yes | 
| Observe flow actions and check contact attributes | Yes | Yes | 
| Override system behavior (mock resources) | Yes | Not applicable | 
| Voice and speech settings | Set by your flow | Set by the Agentic CX session settings | 
| Create a contact | Yes | Yes | 

To validate how your flow hands the contact to the application and what happens after the application returns control, start the test at the contact flow that invokes the application.

### What can you configure in the Agentic CX session?
<a name="testing-simulation-start-at-agentic-cx-session"></a>

When the test starts, the system-managed flow gives conversation control to the application you select. The Agentic CX session settings set up that session for the test, the same way the Agentic CX block in your contact flow sets it up for real customers.

**Configuration options:**

Speech recognition (voice)  
The engine that turns what the synthetic customer says into text the application can understand. Connect Customer agentic voice is recommended. This setting also appears when the channel is Chat, but it has no effect on chat contacts.

Audio filler (voice)  
Select Enable audio filler to play audio while the application works on a slower step, such as an LLM-driven response or an API call, so there's no dead air. Audio filler is off by default. If your production flow uses audio filler, turn it on here too, so the synthetic customer hears what your customers hear.

Idle chat timeout (chat)  
Select Enable idle timeout for chat to set how long a chat contact can be inactive before it's considered idle. If the chat stays inactive longer than the timeout, the test ends.

Language and voice  
The language and voice the application uses for the simulation.    
Language  
The language the application uses for this contact. Defaults to American English. Make sure your application is configured to support the language you choose.  
Voice  
The voice the application speaks with. The list shows only voices available for the language you choose. For the full list, see [Available voices](https://docs.aws.amazon.com/polly/latest/dg/available-voices.html) in the Amazon Polly Developer Guide.  
Engine  
The engine the voice is spoken through, such as Standard, Neural, or Generative. The list shows only engines the voice supports. For more information, see [Amazon Polly voice engines](https://docs.aws.amazon.com/polly/latest/dg/voice-engines.html).

Context variables (optional)  
Choose **Add a context variable** to send key-value pairs to the session when it starts, such as a customer tier or an account ID your flow passes to the application in production.

![The Settings tab with Starting point set to Agentic CX Designer and the Agentic CX session settings.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-settings-agentic-cx.png)


**Important**  
Voice test cases have two Language settings, and they do different jobs. Language under Simulation sets the languages the test listens in (up to five), so your Message received observations can match the application's prompts. Language under Agentic CX session sets the language the application speaks. To test a conversation in one language, choose it in both places, and set the persona's Language to match so the synthetic customer speaks it too.