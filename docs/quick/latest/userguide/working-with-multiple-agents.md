

# Working with multiple agents in AWS Quick

Some requests need more than one agent. In AWS Quick, the agent you're chatting with can hand part of a request to another agent or start research agents that work in parallel. It can also run a flow or pass coding work to a coding agent. You keep chatting while the work runs, and you can see who did what in **Activity** and **Mission control**.

## Mentioning an agent
<a name="mentions"></a>

When another agent is better suited to part of your request, mention it.

**To mention an agent**

1. In the message box, enter **@**.

1. In **Mention an agent**, choose the agent.

1. Finish your request.

The agent you're chatting with hands that part to the agent you mentioned. That agent works with its own instructions and knowledge. You can keep chatting while it works. When it finishes, its answer appears in the conversation.

The list shows **Quick** and the agents under **My agents** in **Switch agent**. After you install an agent that someone shared with you, it appears in the list. For more information, see [Install a shared agent](use-agents.md#install-shared-agent).

The list can also show coding agents and their sessions, running tasks, and people from your knowledge graph, each under its own heading. When you mention a person, Quick links them to their entry in your knowledge graph, so your request refers to exactly that person.

An agent can also hand work to other agents without a mention, when its builder names those agents in its instructions. For more information, see [Multi-agent orchestration](use-agents.md#multi-agent-orchestration).

## Handing work to a coding agent
<a name="coding-agent-sessions"></a>

A coding agent is an AI coding tool that Quick can hand development work to. It reports back in the conversation. Coding agents work in your projects on your computer, with your access. You add and use them in the AWS Quick desktop application.

Connect only coding agents that your organization approves. For instructions on setting up a coding agent, see [Coding agents](integrations-connectors.md#connectors-coding-agents).

**To add a coding agent**

1. Open the AWS Quick desktop application.

1. In the chat header, choose **Manage data sources and connections**.

1. Under **Coding Agents**, choose **Add coding agent**.

You hand a task to a coding agent the same way that you hand work to any agent.

**To hand a task to a coding agent**

1. In the message box, mention the coding agent with **@**.

1. Describe the task.

The task runs as a coding session. To follow up later in the same conversation, mention the session under **Coding sessions**.

## Running a flow
<a name="chat-flows"></a>

A flow automates a task that you repeat, as a series of steps. You build flows on the **Flows** tab in **Customize**, and you can run one from any conversation.

To run a flow, ask Quick to run it by name. If the flow needs inputs, Quick shows the flow's input form in the conversation. For a file input, upload a file, or choose one **From this chat** or **From space**. Quick runs the flow with your answers, and you can keep chatting in the same conversation. For more information about building flows, see [Flows](working-with-flows.md).

## Researching a topic in depth
<a name="deep-research"></a>

For a question that needs many sources, ask Quick to research it. For example, enter **Do deep research on how teams in our industry price their services**. Quick might first ask about the scope or format of the report. It then plans the research as tracks. Tracks are separate lines of investigation that research agents work on in parallel.

Quick asks you to approve or revise the plan. When the tracks finish, Quick writes a report with citations, or posts the findings in the conversation.

Deep research suits market research and competitive analysis, exploring a technical topic in depth, strategic planning, and looking at a problem from several angles.

A research plan card in the conversation shows the research and its status.

**To follow research**

1. Choose the research plan card.

1. Choose **View research progress**. The plan opens in **Session tabs** and shows the status of each track.

1. To read what a finished track found, choose **View findings**.

For more information about research, see [Using AWS Quick Research](using-amazon-quick-research.md).

## Following the work in Activity and Mission control
<a name="following-agent-work"></a>

When work goes to other agents, you can see who did what. Choose **Activity** in the chat header. The **Activity** panel shows the conversation's work as a tree of steps. The tree includes each task that went to another agent, such as a mentioned agent or a research track, and what the task produced.

To follow work across all your conversations, use **Mission control** in the chat header. It lists your recent runs, and **Needs input** shows the runs that are waiting for you.

**To open a run in Mission Control**

1. In the chat header, choose **Mission control**.

1. Choose **View all in Mission Control**.

1. On the **Mission Control** page, choose a run to open its details.

The run's **Activity** tab shows the same tree. To go back to the conversation, choose **Open in chat**. For more information, see [Monitor and manage agents and flows with Mission Control](mission-control.md).