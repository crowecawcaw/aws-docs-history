

# Ask about metrics with manager assist

You can ask about more than 150 standard Connect Customer metrics and the custom metrics defined in your instance. Ask about current performance, trends over time, comparisons, and rankings, using real-time, historical, and forecast data. For the definition of each metric, see [Metric definitions in Connect Customer](metrics-definitions.md).

![Manager assist answers "Show average handle time by day for the last 7 days" with a summary, a line chart, a note, and follow-up prompts.](https://docs.aws.amazon.com/connect/latest/adminguide/images/manager-assistant-metrics-trend-answer.png)


## Historical data
<a name="manager-assist-metrics-history"></a>

You can ask about metrics from up to the last three months. For example: **Compare abandonment rate this month to last month.** For older contact records, ask for a custom view of your contact data instead. For more information, see [Query your data](manager-assist-query-data.md).

## Real-time, historical, and forecast data
<a name="manager-assist-metrics-data-types"></a>

Many metrics are available as real-time, historical, and forecast data. The ways that you can break a metric down, such as by queue, agent, or channel, can differ between them. If you ask for a breakdown that isn't available for a metric, manager assist tells you and offers the breakdowns that are.

## Narrow your question
<a name="manager-assist-metrics-scope"></a>

You can scope a question to the resources that you care about in the following ways:


| Scope by | How to ask | Example question | 
| --- | --- | --- | 
| A specific resource | Name the queue, agent, routing profile, or flow. | **What's the service level for the Billing queue today?** | 
| Tags | Describe a group of queues, agents, routing profiles, or flows by a tag that they share, such as tier or region. | **What's the average handle time for premium queues this week?** | 
| Agent hierarchy | Name a team or group from your agent hierarchy. For more information, see [Set up agent hierarchies](agent-hierarchy.md). | **Show handle time for the Premium Support team by agent.** | 

Manager assist looks up your tags and hierarchy groups before it uses them, so use the names that you see in Connect Customer. You can combine tags and a hierarchy group in one question.

## Supported question types
<a name="manager-assist-query-types"></a>


| Question type | Description | Example | 
| --- | --- | --- | 
| Metric lookup | Retrieve a specific metric value. | What is the average handle time for the Sales queue today? | 
| Trend analysis | View metric changes over time. | Show me abandonment rate for the past 7 days. | 
| Comparison | Compare metrics across queues, agents, or time periods. | Compare service level between Sales and Support this week. | 
| Leaderboard | Rank agents or queues by a metric. | Who are the top 5 agents by contacts handled? | 
| Drill-down | Investigate a specific contact or time period. | What happened during the 2 PM hour today? | 
| Compound question | Ask a multi-part question in one message. | What is our busiest queue, and what is its current service level? | 
| Self-service analysis | Evaluate containment and deflection performance. | What percentage of contacts were resolved without reaching a live representative? | 
| Metric definition | Explain how a metric is calculated. | How is occupancy calculated? | 

## Supported metrics
<a name="manager-assist-metric-categories"></a>

The following table lists the categories of metrics that you can ask about.


| Category | Examples | 
| --- | --- | 
| Agent activity and performance | Handle time, after-contact work time, occupancy, availability, idle time, contacts handled, satisfaction | 
| Queues and service level | Service level and target tracking, speed of answer, queue wait time, contacts in queue | 
| Real-time status | Current agent states, active queue depth, longest wait | 
| Contact volume | Contacts queued, handled, abandoned, and transferred. Hourly and channel breakdowns. | 
| Abandonment, transfers, and escalations | Abandonment rate and patterns, callback metrics, transfer and escalation rates | 
| Channels | Performance by voice, chat, email, and task | 
| AI agents and bots | Self-service resolution rate, containment rate, escalation rate, intent match rate, fallback intent rate, average conversation duration | 
| Flows | Flow completion rate, flow abandonment rate, average time in flow, flow error rate, transfer-out rate | 
| Cases | Cases created, cases resolved, average resolution time, cases reopened, first-contact resolution rate | 
| Outbound campaigns | Contacts attempted, contacts reached, connection rate, right-party contact rate, campaign completion rate | 
| Evaluations and quality | Evaluation scores, completion rates, quality trends | 
| Custom metrics | Any custom metric defined in your instance | 

## Self-service optimization questions
<a name="manager-assist-self-service-questions"></a>

You can evaluate and optimize your self-service strategy. The following table provides example questions.


| Category | Example question | 
| --- | --- | 
| Self-service resolution | What is our self-service resolution rate this week compared to last week? | 
| Transfer out | What percentage of callers opted out of self-service and transferred to a queue? | 
| Flow performance | Which self-service flows have the highest abandonment rate? | 
| Bot effectiveness | Which intents have the lowest resolution rate in our chat bot? | 
| Channel shift | What percentage of our contacts are coming through chat compared to voice this month? | 
| Repeat contacts | What is the repeat contact rate for customers who used self-service first? | 
| Automation opportunity | Which 10 contact reasons could potentially be automated? | 

## When no metric matches
<a name="manager-assist-metrics-no-match"></a>

If you ask for something that no standard or custom metric measures, manager assist says so and names the closest metrics that exist.

## How manager assist keeps answers accurate
<a name="manager-assist-metrics-accuracy"></a>
+ **It says which metric it used** – when more than one metric could fit your question, the answer names the one used. For example, contacts created, contacts queued, and contacts handled are different metrics.
+ **It calculates rates for the whole period** – for a rate over a period, such as service level this month, manager assist uses the value calculated for the whole period. It doesn't average daily values.
+ **It reports only values from your data** – manager assist doesn't calculate its own figures from separate results. If a value isn't available, it says so.
+ **It tells you when there's no data** – if no data exists for the period or resource that you asked about, the answer says so.
+ **It shows times in your time zone** – times appear in your local time zone, with the zone shown.

## Ask about your dashboards
<a name="manager-assist-metrics-dashboards"></a>

You can ask what's on a dashboard. Manager assist lists its widgets, metrics, filters, and time ranges. You can ask about:
+ **The dashboard you're looking at**, including changes that you haven't saved yet. For example: **What widgets are on this dashboard?**
+ **A dashboard that you name.** For example: **What metrics are on my comparison dashboard?** If more than one dashboard matches the name, manager assist lists up to five and asks which one you mean.
+ **A prebuilt dashboard**, such as the agent performance, queue performance, or flows performance dashboard. For example: **What's on the agent performance dashboard?**

![Manager assist lists the 10 widgets on the queue and agent performance dashboard in a table, followed by a note and follow-up prompts.](https://docs.aws.amazon.com/connect/latest/adminguide/images/manager-assistant-dashboard-widgets.png)


## Follow-up prompts
<a name="manager-assist-metrics-follow-ups"></a>

After an answer, manager assist suggests follow-up prompts that take you to a different kind of next step, such as:
+ More data, such as a breakdown, comparison, or trend
+ The records behind a number, such as which contacts or agents
+ Why a metric changed, when the data shows a clear anomaly
+ What Connect Customer recommends for the result, such as a target or a best practice

Choose a prompt to send it as your next question.

![Follow-up prompts after an answer: Investigate Nov 21 AHT spike drivers, Break down AHT by queue, and Compare AHT by agent.](https://docs.aws.amazon.com/connect/latest/adminguide/images/manager-assistant-metrics-follow-ups.png)
