

# Investigations and recommendations with manager assist

When a metric moves in a way you didn't expect, ask manager assist why. It compares the change with an earlier period, finds what drove it, and recommends what to do next. Every number in the answer comes from your data.

**Important**  
Responses generated during investigations might contain inaccuracies. Investigations identify correlations in your data, and cannot confirm definitive root causes. Always validate investigation findings before you make operational decisions.

## Start an investigation
<a name="manager-assist-investigations-start"></a>

You can start an investigation in either of the following ways:
+ **Ask why, or how to improve** – for example, **Why did average handle time go up yesterday?** or **How can I reduce abandonment on the Billing queue?**
+ **Choose an Investigate follow-up** – when an answer shows a clear anomaly in your data, such as a spike or a sudden drop, manager assist offers a follow-up prompt that starts with **Investigate**, for example **Investigate June 5 spike**. Choose it to investigate that anomaly. Manager assist passes the details of the anomaly for you.

Manager assist offers an Investigate follow-up only when the data shows a clear anomaly.

While manager assist investigates, the panel shows what it's doing, for example *Comparing against the prior two days*.

![The investigation request Investigate dip in contacts handled Nov 23–24, with the status Comparing against the prior two days.](https://docs.aws.amazon.com/connect/latest/adminguide/images/manager-assistant-investigation-start.png)


## How manager assist investigates
<a name="manager-assist-investigations-how"></a>

When you ask an investigative question, manager assist does the following:

1. **Confirms the change** – manager assist compares the period that you asked about with the period of the same length just before it. If the change is small or within normal variation, it tells you so.

1. **Breaks the metric into parts** – for a metric made of components, it finds the component that moved. For example, handle time is made of talk time, hold time, and after-contact work time.

1. **Finds where the change is concentrated** – it breaks the change down by queue, agent, channel, routing profile, or hour. If a few queues or agents drive most of the change, it names them. If the change is spread across many, it points to a wider cause, such as a process, configuration, or contact mix change, instead of individual agents.

1. **Checks with a second signal** – it confirms a finding with an independent measure. For example, it checks evaluation scores before it attributes a change to agent performance, and transfers before it attributes a change to routing.

1. **Concludes** – it states the main cause and the evidence, and what it ruled out. If the data is incomplete or conflicting, it says what's unknown instead of guessing, and can point you to example contacts to review.

## What the answer includes
<a name="manager-assist-investigations-answer"></a>

![The start of an investigation answer: a summary of the dip compared with the prior two days, followed by Major Contributors ranked by impact.](https://docs.aws.amazon.com/connect/latest/adminguide/images/manager-assistant-investigation-contributors.png)

+ **Major contributors** – what drove the result, ranked by impact, each with how much it contributed.
+ **Gaps** – what the investigation couldn't check, such as a breakdown that wasn't available, so you know what's still unconfirmed.
+ **Recommended actions** – up to three actions, each tied to a specific finding, such as a queue or a group of agents. Manager assist matches the action to the cause. For example, it suggests callbacks or overflow routing for a spike in volume, and targeted coaching only when the change is concentrated in a few agents and confirmed by their evaluation scores. When an action depends on a setting, manager assist checks the resource's current configuration or tells you which setting to check. It also says what to watch after you make the change.
+ **The period analyzed** – the start and end of the period, and whether the data is daily or hourly.

If nothing in the data is actionable, manager assist doesn't recommend an action. It names the next step to investigate instead.

![The end of an investigation answer: Gaps that the investigation couldn't check, a recommended action with where, risk, and why, what to check first, what to watch, and follow-up prompts.](https://docs.aws.amazon.com/connect/latest/adminguide/images/manager-assistant-investigation-actions.png)


## Defaults
<a name="manager-assist-investigations-defaults"></a>

If your question doesn't say, manager assist uses the following:


| Setting | Default | 
| --- | --- | 
| Period | The last 14 days | 
| Comparison period | The 14 days before that | 
| Granularity | Daily for more than one day, hourly for a single day | 
| Scope | All queues, agents, and channels, unless you name some | 

## What you can investigate
<a name="manager-assist-investigations-areas"></a>


| Area | Examples | 
| --- | --- | 
| Handle time | Talk time, hold time, after-contact work time | 
| Queue wait and abandonment | Speed of answer, wait time, service level, abandonment | 
| Capacity | Contact volume, staffing, occupancy, concurrency | 
| Agent performance | Agents who stand out from their peers | 
| Transfers and repeat contacts | Transfer rates, repeat contacts, first-contact resolution | 
| Evaluations | Evaluation scores, as the result you're investigating or as supporting evidence | 
| Flows and bots | Flow drop-off, IVR, bot intents | 
| AI agents | Goal success, handoffs to agents, automation opportunities | 
| Cases | Cases metrics | 
| Outbound campaigns | Outbound campaign metrics | 

## Tips
<a name="manager-assist-investigations-tips"></a>
+ Name the metric and the period, for example **Why did service level drop on the Support queue last Tuesday?** If you've just asked about a metric, you can ask **Why?** as a follow-up.
+ Name a queue, agent, or channel to keep the investigation focused on it.
+ Investigations use only data that you have permission to view.

## Example questions
<a name="manager-assist-investigations-examples"></a>


| Goal | Example question | 
| --- | --- | 
| Explain a change | **Why did average handle time go up yesterday?** | 
| Explain a trend | **What caused abandonment to rise over the last two weeks?** | 
| Improve a metric | **How can I reduce wait time on the Billing queue?** | 
| Look into a resource | **Dig into the Support queue's service level this week.** | 
| Investigate AI agents | **Why are more contacts being handed off from our AI agent to agents?** | 

## Important considerations
<a name="manager-assist-investigations-considerations"></a>
+ Investigations are read-only. They cannot make changes to your contact center configuration.
+ When the available data is insufficient to support a conclusion, the response states that explicitly instead of speculating.