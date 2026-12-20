

# Flow definition

A flow is made up of inputs and outputs. Steps do the work, flow logic decides the path, and each step uses capabilities. A flow can combine agents, skills, and tools, and work with your structured data, knowledge, and apps.

## Inputs and outputs
<a name="flows-def-inputs-outputs"></a>

Inputs are what a flow needs to start. Outputs are what it returns. Because you define them in advance, users know what to provide and what they get back. With a routine, you can supply inputs each run, and another flow can use the results. A flow can have up to 50 inputs and up to 50 outputs.

Each input has the following settings:
+ A name and a description, which are shown on the run form.
+ A type: text, number, true/false, list, a group of related values (for example, an address with street, city, and ZIP code), or file.
+ A required or optional setting. A required input is marked with an asterisk.
+ A default value, which is prefilled and which you can change. A file input can have a default file.

Each output has the following settings:
+ A name.
+ A value, which is the result of a step, such as a file, text, or a list.

An output appears in the conversation and in the run's details when the run finishes. A flow that runs this flow can use its outputs.

For example, a contract review flow takes two inputs (the contract and an optional review standard) and returns two outputs (a marked-up copy and a list of issues).

## Step types
<a name="flows-def-step-types"></a>

Two kinds of steps do the work in a flow:
+ Agent steps handle work that needs judgment, such as summarizing a sales call or drafting a reply to a support ticket.
+ Deterministic steps handle exact work, such as calculations and comparisons. AWS Quick writes the code for the step, so its logic is consistent and verifiable.

Deterministic steps are good for exact work such as removing duplicate records, joining two spreadsheets on a shared ID, or calculating week-over-week changes.

A deterministic step can also call a connector when the specific call and its values are set when you build the flow, not decided while it runs. For example, a step can send an email through an Outlook connector. The code can't reach the internet directly. For the libraries it can use, see [Built-in system tools](system-tools.md).

An agent step can have validations, which are rules its output must meet before the flow continues. For more information, see [Adding validations](flows-editing.md#flows-edit-validations).

## Flow logic
<a name="flows-def-flow-logic"></a>

Flow logic decides the path a flow takes:
+ A condition step chooses a path based on a test, such as an expense over the approval limit. When no test is true, the flow takes the Everything else path.
+ A match step chooses a path based on a category, such as the region of a lead. When nothing matches, the flow takes the Other path.
+ A loop step repeats work for each item in a list, such as each new hire, and gathers the results. By default, a loop processes one item at a time; you can raise its concurrency to process several at once.
+ A while step repeats work for as long as a condition is true, up to a limit. For example, it can request quotes until you have three. It checks the condition before every pass, including the first.
+ A parallel step runs independent work at the same time, such as gathering opportunities, support tickets, and product usage for an account review, and continues when every branch finishes.

## Capabilities
<a name="flows-def-capabilities"></a>

You choose what each step can use. For more information, see [Choosing what a step can use](flows-editing.md#flows-edit-capabilities). A flow uses the published version of each skill, agent, and flow it uses. When an owner publishes an update, the flow uses the new version on its next run. If a dependency is unpublished, the flow asks you to publish it before it can run. A flow and its steps can use the following capabilities:

**Agents**  
each agent step uses the Quick agent by default, or a custom agent, and follows that agent's instructions. The agent's connectors and skills aren't included by default. The step uses only the ones on its own Capabilities tab. For more information, see [Agents in AWS Quick](working-with-agents.md).

**Skills**  
your team's guidance for a task, so the step's output follows your team's way of working every run. For more information, see [Teach agents with skills](working-with-skills.md).

**Connectors**  
the apps you use, where steps can read data and take actions, such as posting to Slack. With cloud connectors, including remotely hosted Model Context Protocol (MCP) servers, you can work from any device. Local connectors run on your own computer, and only while the desktop app is open and connected; a routine skips a run that needs them. For more information, see [Work with integrations in AWS Quick](working-with-integrations.md).

**System tools**  
built-in tools for searching the web, running code, and creating documents. For more information, see [Built-in system tools](system-tools.md).

**Spaces and knowledge bases**  
your team's content, such as policies and past proposals. A step can also save results to a space. For more information, see [Organize, collaborate, and share resources with spaces in AWS Quick](working-with-spaces.md).

**Data**  
datasets and dashboards, so a flow works from the same numbers your team reports on. For more information, see [Working with datasets](working-with-datasets.md).

**Other flows**  
flows that this flow runs as a step, so you can reuse a process across flows. For more information, see [Running another flow](#flows-def-running-another).

## Running another flow
<a name="flows-def-running-another"></a>

A flow can run another flow as one of its steps. When it does, it runs the latest published version of that flow. To add this step, describe it in chat and tell Quick which flow to run.