

# Working with flows

Flows define the structured paths your conversational AI application follows to help users complete a task, answer a question, or move toward the right next step.

Each flow contains the logic, messages, nodes, variables, and routing behavior needed to support a specific user intent or process. For example, one flow may help a user book a room, while another flow may answer policy questions, authenticate a user, utilize agentic AI to handle most tasks, or route the user to human support.

Flows are built visually in the agentic CX designer Canvas, where you add and connect nodes to map out each step of the experience.

A single application can include multiple flows, and a flow can also be reused across multiple applications in the same workspace.

After a flow is attached to an application and included in a deployed build, the application can execute that flow during conversations.

To access flows, select **Resources** from your workspace menu, then choose **Flows**.

## User intent and flow routing
<a name="acxd-flows-intent"></a>

A user's intent is what they are trying to do.

The following example shows a user intent:

```
"I want to book a room."
```

The application can recognize that the user wants to book a room and route the conversation to a flow designed for that purpose, such as BookRoom.

Inside that flow, the application may ask for details such as check-in date, checkout date, number of guests, and room preference. The flow defines how those details are collected, what systems are called, and what happens next.

A flow can be triggered in several ways.

Use routing descriptions, default behavior, and Redirect nodes together to control when and how users move through flows.


|  |  | 
| --- |--- |
| **Application default behavior** | A flow runs when assigned as the application's Welcome, Unknown, Fallback, or Escalation behavior. | 
| **User input recognition** | A User input node captures what the user says and attempts to match it to one of the flows attached to the application via provided routing data. | 
| **User choice recognition** | A User choice node can route to another flow if the user's response does not match the expected choices but does match another flow attached to the application via provided routing data. | 
| **Redirect node** | A flow deliberately sends the user to another flow or page. | 
| **MCP-enabled flow** | A flow is exposed as a tool that an agent node can invoke. | 

## Creating a flow
<a name="acxd-flows-create"></a>

**To create a flow**

1. Open **Resources** from the workspace menu.

1. Select **Flows**.

1. Select **New flow**.

1. Enter a clear flow name (no spaces or special characters).

1. Select **Create flow**.

## The Canvas
<a name="acxd-flows-canvas"></a>

The Canvas is the visual builder where you create and maintain a flow.

Every flow has its own Canvas. The Canvas begins with a non-editable Start node. Connect the Start node to the first node in the flow so the conversation knows where to begin.

Use the Canvas to:
+ Add nodes
+ Connect paths
+ Create branches
+ Add pages
+ Test the flow
+ Validate flow issues
+ Review in-canvas analytics after deployment
+ Configure flow settings

The Canvas toolbar provides controls for building, testing, and managing a flow.

Toolbar options include:


|  |  | 
| --- |--- |
| **Application** | Switch between applications where the flow is attached. | 
| **Flow** | Switch between flows attached to the selected application. | 
| **Pages** | Create or navigate between pages within the current flow. Pages organize large flows into smaller sections, especially when a flow has many branches, repeated steps, or subprocesses. Use **Extract to new page** from the canvas shortcut menu to move selected nodes into a separate page and automatically create the Redirect nodes needed to connect the conversation path. | 
| **Analytics** | View traffic data for deployed applications and review user paths. | 
| **Validation** | Show issues such as disconnected paths, missing handling, or possible loops. | 
| **Settings** | Configure routing, MCP, attached slots, languages, versions, and flow details. | 
| **Save** | Save changes made on the Canvas. | 
| **Test** | Open the test widget to test from the current flow. | 

## Import and export
<a name="acxd-flows-import-export"></a>

The **Advanced** tab in the flow's settings includes import and export options that help you move or reuse flow designs. Exporting a flow creates a JSON file that preserves the conversation path and Canvas structure so it can be imported later into a workspace.

Use export when you want to back up a flow, share a reusable flow pattern, or move a flow design into another workspace. Use import when you have a previously exported JSON file and want agentic CX designer to recreate that conversation path on the Canvas.

**To import or export a flow**

1. Open the flow.

1. Select **Settings** from the Canvas toolbar.

1. Select the **Advanced** tab.

1. Choose **Export** to download the flow as a JSON file, or choose **Import** to upload a previously exported JSON file.

You can also import a flow by dragging and dropping a supported exported JSON file directly onto the Canvas. After import, review the populated nodes, paths, and configuration before saving, testing, building, and deploying the application.

You may also duplicate a flow when you want to reuse an existing flow structure as a starting point.

**To duplicate a flow**

1. Open the flow.

1. Select **Settings** from the Canvas toolbar.

1. Select the **Advanced** tab.

1. Choose **Duplicate flow**.

1. Enter a name for the duplicated flow.

You can also find the option to delete a flow from the Advanced tab of the flow's settings.

If the flow is attached to an application, update the application, create a new build, and deploy the change so the deployed experience no longer references the deleted flow.

## Canvas controls
<a name="acxd-flows-canvas-controls"></a>

Use Canvas controls to navigate and organize your flow.

Common controls include:


|  |  | 
| --- |--- |
| **Zoom** | Zoom in or out of the Canvas. | 
| **Pan** | Move around the Canvas. | 
| **Magic layout** | Align nodes into a cleaner layout. | 
| **Search** | Find nodes or trigger quick commands. | 
| **Add note** | Add internal notes for builders. | 
| **Undo/Redo** | Reverse or restore recent Canvas changes. | 
| **Bookmark or highlight** | Mark important nodes or areas for easier review. | 

You can also right-click the Canvas or an individual node to open shortcut menu options.

## Flow settings
<a name="acxd-flows-settings"></a>

Flow settings define how a flow is recognized, reused, translated, and configured for use in an application or agentic experience.

**To access flow settings**

1. Open a flow.

1. Select **Settings** from the Canvas toolbar.

1. Choose the tab you want to configure.

Settings include:
+ Routing
+ MCP
+ Attached slots
+ Languages
+ Versions
+ Advanced settings

## Routing
<a name="acxd-flows-routing"></a>

Routing helps agentic CX designer understand when a user's intent should match a flow.

The most important routing field is the *AI description*.

Use the AI description to explain what the flow does and when it should be used.

The following example shows a flow description:

```
Use this flow when the user wants to update, modify, or cancel an
existing hotel reservation.
```

A strong AI description should be:
+ Concise
+ Specific
+ Action-oriented
+ Written from the user's intent
+ Distinct from other flow descriptions

The following examples show effective flow descriptions:

```
Use this flow when the user wants to check the status of an order.

Use this flow when the user wants to book, reschedule, or cancel an
appointment.

Use this flow when the user has a billing question or needs help
understanding a charge.
```

If a flow is only assigned as default behavior or only reached through a Redirect node, routing can be left blank.

## MCP
<a name="acxd-flows-mcp"></a>

MCP lets you make a flow available as a tool that an agent can invoke.

Use MCP when a Generative Journey or Live Sync agent should call the flow as part of completing a larger task.

**To enable MCP on a flow**

1. Open the flow.

1. Select **Settings** from the Canvas toolbar.

1. Open the **MCP** tab.

1. Enable the **MCP** toggle.

1. Add an input schema, if the flow requires values from the agent.

1. Save the flow.

MCP input schema defines the values the agent should collect or pass into the flow before invoking it.

Use an input schema when the flow needs specific information to run correctly.

Example:

A restaurant recommendation flow may need:
+ cuisine
+ location
+ partySize

For each input field:

1. Use a short input name with no spaces or special characters.

1. Choose the appropriate property type.

1. Add a clear description.

1. Save the schema.

Example input schema descriptions:


|  |  | 
| --- |--- |
| **cuisine** | The type of food the user wants, such as Italian, Thai, or Mexican. | 
| **location** | The area where the user wants to find a restaurant. | 

Inside the MCP-enabled flow, type { in supported fields to reference MCP input variables in messages, Data request payloads, Split conditions, and other node configurations.

The following example shows a message:

```
I'll look for {cuisine} restaurants near {location}.
```

## Attached slots
<a name="acxd-flows-slots"></a>

Slots must be attached to a flow before the flow can use them.

Attach slots when the flow needs to collect or reference structured values from the user, such as a date, time, email, name, room type, or yes/no response.

**To attach a slot**

1. Open the flow.

1. Select **Settings** from the Canvas toolbar.

1. Open the **Attached slots** tab.

1. Select **Attach new slot**.

1. Choose a custom or built-in slot.

1. Enter the name that should be used for the slot in this flow.

1. Save the flow.

Only slots attached to the flow appear for selection in supported nodes, such as User choice and Generative Journey.

Use *custom slots* for business-specific values that you define.

Examples:
+ Yes / No
+ Small / Medium / Large
+ Billing / Technical support / Account access

Use *built-in slots* for common input types that agentic CX designer already supports.

Examples:
+ Date
+ Time
+ Email
+ Name
+ Number
+ Phone number
+ URL
+ Freeform text

Custom slots are created from **Resources > Slots**. Built-in slots are selected when attaching slots to a flow.

## Languages
<a name="acxd-flows-languages"></a>

The **Languages** tab lets you manage which languages are assigned to the flow.

Use flow-level languages when a flow needs specific localization support or when you need to override workspace-level language settings.

**To add a language to a flow**

1. Open the flow.

1. Select **Settings** from the Canvas toolbar.

1. Open the **Languages** tab.

1. Select **Add new language**.

1. Choose the language or locale.

1. Save the flow.

After adding languages, manage translations for flow messages and other translatable content.

Create a new application build after updating translations that should be included in testing or deployment.

## Variables in flows
<a name="acxd-flows-variables"></a>

Variables let your flow use dynamic information instead of hardcoded text.

A variable may come from user input, a slot, a Data request, a context variable, a system variable, a generated output, a knowledge base response, or an MCP input.

To reference a variable, type { in a supported text field and choose from the placeholder menu.

Use variables in:
+ Messages
+ Data request payloads
+ Split conditions
+ Prompt fields
+ Modality payloads
+ Knowledge base questions
+ Agent instructions

The following example shows a confirmation message:

```
Thanks, {firstName}. I found your reservation for {checkInDate}.
```

The following table describes the common variable types.


| Variable type | Description | Color | 
| --- | --- | --- | 
| **Slot variables** | Values captured from the user through attached slots. | Green | 
| **Data request variables** | Values returned from a Data request node. | Orange | 
| **Context variables** | Values available across flows during a conversation session. | Pink | 
| **Local variables** | Values created inside a flow, such as Define, Loop, Generative text, or Knowledge base outputs. | Purple | 
| **System variables** | Values tracked automatically by Agentic CX Designer, such as the latest utterance or conversation ID. | Blue | 
| **MCP input variables** | Values passed into an MCP-enabled flow by an agent. | Pink | 
| **Secrets** | Reusable secure values that can be referenced in supported Data request fields. | Black | 

### Slot variables
<a name="acxd-flows-variables-slot"></a>

Slot variables store values captured from user responses.

Examples:
+ `{CheckInDate}`
+ `{CheckoutDate}`
+ `{RoomType}`
+ `{CustomerEmail}`

Slots are local to the flow where they are attached. If the same slot may be captured again later in the same session, clear or update the value using state modifications before asking again.

To make a captured slot available in other flows, set it as a context variable.

### Data request variables
<a name="acxd-flows-variables-data-request"></a>

Data request variables are returned by a Data request node.

Use them after the Data request node has successfully run.

Examples:
+ `{CustomerProfile.firstName}`
+ `{OrderStatus.status}`
+ `{AppointmentAvailability.times}`
+ `{Reservation.confirmationNumber}`

If the Data request response contains a list, you may need to use a Loop or Transform node before referencing individual values or presenting them in a User choice node or modality.

If the data may change during the session, enable Always retrigger on the Data request node so the latest values are fetched when the node is revisited.

### Context variables
<a name="acxd-flows-variables-context"></a>

Context variables are available across flows during a conversation session.

Use context variables when a value captured in one flow needs to be referenced later in another flow.

Examples:
+ Authentication status
+ Customer profile
+ Selected reservation
+ Preferred language
+ Current task state

Context variables begin empty unless they are set by another process, such as a Data request, Connect Customer contact flow, or state modification.

### Local variables
<a name="acxd-flows-variables-local"></a>

Local variables are created inside a flow and are available while the user is active in that flow.

Examples include outputs from:
+ Define nodes
+ Loop nodes
+ Generative text nodes
+ Knowledge base nodes
+ Transform nodes

Use local variables when the value only matters inside the current flow. Use a context variable when the value needs to persist across flows.

### System variables
<a name="acxd-flows-variables-system"></a>

System variables are tracked automatically by agentic CX designer.

These include:


| System variable | Use | 
| --- | --- | 
| `{System.utterance}` | The latest message from the user. | 
| `{System.conversationId}` | The unique ID for the current conversation. | 
| `{System.userId}` | User identifier for the conversation. Voice interactions use the customer's phone number. Chat interactions can populate this value when `nlx_userId` is passed on the Agentic CX block in a Connect Customer flow. | 
| `{System.transcript}` | The conversation transcript, with sensitive information redacted where supported. | 
| `{System.channelType}` | The channel the user is using. | 
| `{System.isVoice}` | Whether the user is communicating through voice. | 
| `{System.language}` | The detected or configured language. | 
| `{System.liveSyncTimeoutType}` | The reason for a Live Sync timeout (sessionStart = user did not engage; inactivity = user did not respond between steps) | 
| `{System.locale}` | The detected or configured locale. | 
| `{System.environment}` | The deployment environment. | 
| `{System.applicationName}` | The application using the flow. | 
| `{System.scopeTags}` | The scope tags that control which tools and actions the agent can use in a Generative Journey or Live Sync node. | 

Use system variables in Split logic, messages, prompts, and Data request payloads when the flow needs conversation-level context.

**Topics**
+ [User intent and routing](#acxd-flows-intent)
+ [Creating a flow](#acxd-flows-create)
+ [The Canvas](#acxd-flows-canvas)
+ [Import and export](#acxd-flows-import-export)
+ [Canvas controls](#acxd-flows-canvas-controls)
+ [Flow settings](#acxd-flows-settings)
+ [Routing](#acxd-flows-routing)
+ [MCP](#acxd-flows-mcp)
+ [Attached slots](#acxd-flows-slots)
+ [Languages](#acxd-flows-languages)
+ [Variables](#acxd-flows-variables)
+ [Nodes](acxd-nodes.md)
+ [Generative Journey](acxd-generative-journey.md)
+ [Live Sync](acxd-live-sync.md)
+ [Escalations](acxd-escalations.md)