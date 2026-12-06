

# Choose a layout for the agent workspace

A layout controls how components and applications are arranged on the agent workspace. Amazon Connect Customer provides three layouts for the agent workspace:
+ Classic, which matches the original layout of the agent workspace.
+ Modern, which optimizes screen space for different channels.
+ Agentic, where AI agents organize the agent workspace around each customer problem.

You can set a different layout for each workspace, and assign a workspace to different agents. If you do not choose a layout or assign a workspace to an agent, they will continue to see the original layout of the agent workspace. For more information, see [Assign an agent workspace layout to agents](assign-agent-workspace-layout.md).

## Classic layout
<a name="agent-workspace-layouts-classic"></a>

The Classic layout matches the original layout of the agent workspace. The contact list, contact controls, and applications look and behave similarly to how they do in the original layout.

![The Classic layout of the agent workspace during a chat.](https://docs.aws.amazon.com/connect/latest/adminguide/images/agent-workspace-layout-classic-unlabeled.png)


The Classic layout has five components, numbered in the following image:

1. The **header bar**, where agents change their status, update their settings, and sign out.

1. The **contact list**, which lists an agent's active contacts.

1. The **contact controls**, which agents use to handle calls, chats, emails, and tasks.

1. **Application tabs**, which hold first-party applications such as Cases and Customer Profiles, and third-party applications.

1. **Agent assist**, which provides proactive, real-time recommendations.

![The Classic layout of the agent workspace, with five numbered callouts.](https://docs.aws.amazon.com/connect/latest/adminguide/images/agent-workspace-layout-classic.png)


The Classic layout differs from the original layout of the agent workspace in four ways:
+ The status toggle, device settings, and sign-out button are located in the header bar, not above the contact list. For more information, see [Access settings](#agent-workspace-layouts-settings).
+ The contact controls are wider for chat and email contacts by default.
+ The contact controls keep their width when an agent switches between contacts on different channels.
+ Agents can resize agent assist.

## Modern layout
<a name="agent-workspace-layouts-modern"></a>

The Modern layout offers a different placement of components and applications in order to optimize screen space for agents handling contacts of different channels.

![The Modern layout of the agent workspace during a chat.](https://docs.aws.amazon.com/connect/latest/adminguide/images/agent-workspace-layout-modern-unlabeled.png)


The Modern layout has six components, numbered in the following image:

1. The **header bar**, where agents change their status, update their settings, and sign out.

1. The **contact list**, which lists an agent's active contacts.

1. The **contact control bar**, which holds the primary contact controls.

1. The **contact controls**, which include controls specific to each channel, including video calls, chats, emails, and tasks.

1. **Application tabs**, which hold first-party applications such as Cases and Customer Profiles, and third-party applications.

1. **Agent assist**, which provides proactive, real-time recommendations.

![The Modern layout of the agent workspace during a chat, with six numbered callouts.](https://docs.aws.amazon.com/connect/latest/adminguide/images/agent-workspace-layout-modern.png)


### Voice calls
<a name="agent-workspace-layouts-modern-voice"></a>

During a voice call, the contact control bar contains all the voice call controls, including **Mute**, **Hold**, **Transfer**, and **End call**. Agents have the full area beneath the contact control bar to use applications and agent assist. Contact controls appear for a voice call only during after contact work, when a transcript is available, and when video calling is enabled.

![The Modern layout during a voice call, with call actions in the contact control bar.](https://docs.aws.amazon.com/connect/latest/adminguide/images/agent-workspace-layout-modern-voice.png)


When an agent transfers a call, the list of participants and their controls opens from the contact control bar.

![The Modern layout during a transfer, with the participants list open below the contact control bar.](https://docs.aws.amazon.com/connect/latest/adminguide/images/agent-workspace-layout-modern-transfer.png)


### Chats, emails, and tasks
<a name="agent-workspace-layouts-modern-text"></a>

During a chat, email, or task, the contact controls appear to the left of the applications. Compared to the Classic layout, agents have a taller, wider area to read and respond.

![The Modern layout during an email, with the email reply open at full height beside applications.](https://docs.aws.amazon.com/connect/latest/adminguide/images/agent-workspace-layout-modern-email.png)


### Two or more contacts
<a name="agent-workspace-layouts-modern-contact-list"></a>

The contact list appears only when an agent has two or more active contacts. The contact list collapses to a list of icons, one for each contact, and with an icon specific to its channel. Agents can expand the contact list to see the contact names, and for chat contacts, a preview of the most recent message.

![The Modern layout with the contact list expanded, showing a chat and an email.](https://docs.aws.amazon.com/connect/latest/adminguide/images/agent-workspace-layout-modern-contact-list.png)


![The Modern layout with the contact list collapsed to icons, and a preview of a chat contact open beside its icon.](https://docs.aws.amazon.com/connect/latest/adminguide/images/agent-workspace-layout-modern-contact-list-collapsed.png)


### Collapsible components
<a name="agent-workspace-layouts-modern-panels"></a>

Agents can expand, collapse, and resize the contact list, the contact controls, and agent assist.

### No active contacts
<a name="agent-workspace-layouts-modern-no-contacts"></a>

When an agent has no active contacts, the contact control bar shows a welcome message. Agents can use applications without an active contact, or they can start a new contact with the buttons at the top right.

![The Modern layout with no active contacts, showing a welcome message and buttons to start a new contact.](https://docs.aws.amazon.com/connect/latest/adminguide/images/agent-workspace-layout-modern-no-contacts.png)


## Agentic layout
<a name="agent-workspace-layouts-agentic"></a>

In the agentic layout, AI agents follow voice calls and chats as they happen, and list each customer problem with the steps to solve it. Each step opens the view or application that the agent needs to solve that problem.

![The agentic layout of the agent workspace during a chat, with Steps beside a guide for a rebooking problem.](https://docs.aws.amazon.com/connect/latest/adminguide/images/agent-workspace-layout-agentic-unlabeled.png)


The agentic layout has six components, numbered in the following image:

1. The **header bar**, where agents change their status, update their settings, and sign out.

1. The **contact control bar**, which holds the primary contact controls.

1. The **contact controls**, which include controls specific to each channel.

1. **Steps**, a list of customer problems and the steps to solve each one. AI agents detect problems from the ongoing contact and add them to the list.

1. The **application canvas**, the area where a step opens a guide, view, or application. Agents can also open applications from the **Apps** menu.

1. **Agent assist**, at the bottom of the agent workspace. Agents type questions in the **Ask a question** box. When agent assist has a new message, the box shows **New message. Open to view.**

![The agentic layout of the agent workspace during a chat, with six numbered callouts.](https://docs.aws.amazon.com/connect/latest/adminguide/images/agent-workspace-layout-agentic.png)


The contact list, contact control bar, and contact controls appear and behave as they do in the Modern layout. The contact list appears when an agent has two or more active contacts. For more information, see [Modern layout](#agent-workspace-layouts-modern).

On email and task contacts, the agentic layout shows the application canvas without the Steps component.

When an agent opens agent assist, it expands over the application canvas.

![The agentic layout with the agent assist panel open over the application canvas, showing messages about the customer's delayed flight.](https://docs.aws.amazon.com/connect/latest/adminguide/images/agent-workspace-layout-agentic-agent-assist.png)


For information about prerequisites and setup, see [Set up the agentic layout for the agent workspace](set-up-agentic-layout.md).

### Sections of the Steps component
<a name="agent-workspace-layouts-agentic-sections"></a>

The Steps component groups steps into sections. Agents can expand and collapse each section.
+ **Start of contact**: steps for every contact. **Complete assigned workflow** opens the guide set in the inbound flow. When you enable Customer Profiles and Cases on your instance, **Review customer profile** and **Review cases** appear too.
+ One section for each customer problem, named for the problem. Each problem section has a menu with two options. **Not relevant** strikes through the section but keeps it in the list, so the agent can refer to it again. **More info** starts a follow-up conversation about the problem in agent assist.
+ **After contact work**: appears after the contact ends, with a step that opens the after contact work guide.  
![The agentic layout after a chat ends, with the After contact work step selected and the after contact work form open.](https://docs.aws.amazon.com/connect/latest/adminguide/images/agent-workspace-layout-agentic-acw.png)

While AI agents listen to the conversation, the Steps component shows **Listening for context**.

When no guide or application fits a customer problem, the Steps component shows **No suggestion found**.

## Access settings
<a name="agent-workspace-layouts-settings"></a>

In the Classic, Modern, and Agentic layouts, agents can open the drop-down menu in the header bar to change their language, their choice of light or dark mode, and sign out.

![The User settings menu open from the header bar, with Language, Theme mode, Device settings, Download logs, and Sign out.](https://docs.aws.amazon.com/connect/latest/adminguide/images/agent-workspace-layout-user-settings.png)


Choosing **Device settings** opens a dialog where agents can update their camera, speaker, microphone, ringer, and other device settings.

![The Device settings dialog, with video and audio device options.](https://docs.aws.amazon.com/connect/latest/adminguide/images/agent-workspace-layout-device-settings.png)


## Preview a layout
<a name="agent-workspace-layouts-preview"></a>

All three layouts are AWS managed views. To preview a layout before you assign it, go to **UI Management** > **Views**, then open **Agent Workspace - Classic**, **Agent Workspace - Modern**, or **Agent Workspace - Agentic** in the UI builder.