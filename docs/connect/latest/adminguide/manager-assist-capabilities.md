

# Capabilities overview for manager assist

Manager assist answers questions about your contact center in plain language. You can ask about performance metrics, look up specific contacts, investigate why a metric changed, and get guidance on setting up Connect Customer. Manager assist follows your security profile for every question, so it returns only data that you already have permission to view.

When you open the assistant, the welcome screen shows prompt cards that summarize current performance.

![The Connect Customer assistant welcome screen, with three prompt cards that summarize current contact center performance.](https://docs.aws.amazon.com/connect/latest/adminguide/images/manager-assistant-capabilities-welcome.png)


## How it works
<a name="manager-assist-how-it-works"></a>

Each question goes through the following steps:

1. **Ask** – you type a question in plain language.

1. **Interpret** – manager assist works out what you're asking about: metrics, contacts, customers, resources, and the time range. If you open manager assist from a dashboard or report, it uses what's on that page. For example, you can ask **What's driving the drop in this chart?** or **Add abandonment rate to this dashboard.**

1. **Retrieve** – manager assist gets the data that you have permission to view. Depending on the question, it uses metrics, your contact records and the links between them (such as contacts, evaluations, and cases), the configuration of your resources, or Connect Customer guidance.

1. **Respond** – manager assist returns an answer, with a chart or table when it helps.

1. **Follow up** – you ask a follow-up question or choose a suggested next step.

## What you can do
<a name="manager-assist-what-you-can-do"></a>


| Capability | What you can do | Example question | 
| --- | --- | --- | 
| [Ask about metrics](manager-assist-metrics.md) | Look up, trend, compare, and rank more than 150 standard metrics and your custom metrics, with up to three months of data. Ask what's on a dashboard. | **How did service level for the Billing queue this month compare to last month?** | 
| [Query your data](manager-assist-query-data.md) | Find specific contacts, evaluations, and other records, and patterns that standard metrics don't cover. | **Which contacts were transferred more than twice yesterday?** | 
| [Get Connect Customer guidance](manager-assist-guidance.md) | Learn how features work, and check your resources against recommended practices. | **How should I configure my Billing queue to handle more contacts?** | 
| [Investigations and recommendations](manager-assist-investigations.md) | Find out why a metric changed, and get the likely causes and recommendations. | **Why did average handle time go up yesterday?** | 
| [Visualizations](manager-assist-visualizations.md) | Show results as charts and tables, and change how they're shown. | **Show that as a line chart.** | 

**Important**  
Responses might contain inaccuracies. Before you make business decisions, validate important insights against your Connect Customer dashboards and reports.

## Give feedback
<a name="manager-assist-feedback"></a>

During your conversation, manager assist asks for feedback from time to time, with a question such as *How useful was the data I provided?* Choose **Helpful**, **Somewhat helpful**, or **Not helpful**. If something didn't work well, choose what went wrong, such as an inaccurate or incomplete answer, a misunderstood question, an issue with sources, or a slow response. Add details in the text box, and then choose **Submit**. To skip it, choose **Cancel** or close the prompt.

We use your feedback to continuously improve manager assist, including the accuracy and completeness of its answers, how well it understands questions, and how quickly it responds. The more specific your details, the more useful your feedback is.

The following image shows the feedback form with a rating selected and details entered.

![The feedback form with Somewhat helpful selected, Incomplete answer chosen under What didn't work well?, details typed in the text box, and the Cancel and Submit buttons.](https://docs.aws.amazon.com/connect/latest/adminguide/images/manager-assistant-feedback-panel.png)
