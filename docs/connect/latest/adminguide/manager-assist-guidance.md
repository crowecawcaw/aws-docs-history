

# Get Connect Customer guidance with manager assist

Ask manager assist how a feature works, how to set something up, or what the recommended approach is. Answers draw on expert knowledge that Connect Customer specialists curate and govern, and include links to the related public documentation when they're available.

## Kinds of guidance
<a name="manager-assist-guidance-kinds"></a>


| Kind | What manager assist does | Example question | 
| --- | --- | --- | 
| How-to questions | Explains how a feature works and the steps to set it up. | **How do I set up a metric for repeat callers?** | 
| Features and terms | Explains what a Connect Customer feature, product, term, or acronym is. | **What is a routing profile?** | 
| Quotas and limits | Explains service quotas and limits that apply to your setup. | **How many queues can a routing profile have?** | 
| Recommendations for your resources | Reads how your resources are configured, compares the setup with recommended practices, and suggests changes. | **How should I configure my Billing queue to handle more contacts?** | 
| Guidance with your data | Answers a metrics question together with what the metric means or what Connect Customer recommends. | **What is average handle time, and what's mine this week?** | 

When manager assist looks up guidance, the panel shows status messages such as **Consulting expert knowledge** and **Searching AWS documentation**.

## Resources manager assist can read
<a name="manager-assist-guidance-resources"></a>

To make recommendations for your resources, manager assist reads the configuration of queues, routing profiles, hours of operation, users, agent hierarchy groups, and tags. It reads only the resources that you have permission to view. If a resource name matches more than one resource, or none, manager assist asks which one you mean.

Guidance answers are about how to set things up. If your question is really about why a metric is high or low, or how to improve it, manager assist investigates your data instead. For more information, see [Investigations and recommendations](manager-assist-investigations.md).

## How manager assist pairs expert guidance with your data
<a name="manager-assist-guidance-how"></a>

When a question needs Connect Customer expertise, manager assist draws on expert knowledge that Connect Customer specialists curate and govern, together with public AWS documentation. Specialists review and approve every article for customer use before manager assist can draw on it. Manager assist sends your question as you wrote it, with a short summary of the recent conversation. For a question about one of your resources, it first reads that resource's configuration and sends it too, so the guidance applies to your setup instead of contact centers in general.

To answer a question about your resources, manager assist does the following:

1. **Reads your configuration** – for example, for **Does my Billing queue follow best practices for overflow?**, it reads the queue and the resources it refers to, such as its hours of operation.

1. **Consults expert guidance** – it consults once per question and includes the configuration that it read.

1. **Checks the guidance against your configuration** – if a recommendation depends on another resource that it can look up, it looks that resource up and applies the same criteria.

1. **Answers as a checklist** – for each recommendation, the response says whether your configuration meets it, doesn't meet it, or doesn't set it, and quotes the value it found. A setting that it couldn't read is reported as unknown.

Resource names in the answer, such as the queue and its hours of operation, link to their pages in Connect Customer, and references link to the related public documentation.

![Manager assist answers Does my Billing queue follow best practices for overflow? with each gap, the action to take, and links to the related documentation.](https://docs.aws.amazon.com/connect/latest/adminguide/images/manager-assistant-guidance-answer.png)


![A best practice checklist for the Billing queue that shows each check and the current value, followed by next-step prompts.](https://docs.aws.amazon.com/connect/latest/adminguide/images/manager-assistant-guidance-checklist.png)


## What to expect
<a name="manager-assist-guidance-expect"></a>
+ Recommended values and limits come from Connect Customer guidance, and the response says so.
+ When you ask about a metric and what it means in the same question, such as **What is average handle time, and what's mine?**, the response gives your value from your data and the definition or recommended target from Connect Customer guidance. Figures from guidance are labeled so they aren't mistaken for your data.
+ After a metrics answer, one of the suggested follow-up prompts can ask what Connect Customer recommends for that result.
+ If manager assist needs more detail before it can give guidance, it asks you a question first and continues when you reply.
+ Guidance answers can take about 30 seconds.
+ Guidance answers never change your configuration.
+ Links in guidance answers go only to public pages, such as AWS documentation and blogs.
+ Guidance covers Connect Customer. It sticks to documented, available features and doesn't compare Connect Customer with other products.
+ Manager assist doesn't quote prices, give telecom regulatory advice, or say that a product meets a compliance standard. For these topics, it points you to the Connect Customer pricing page or your AWS account team.
+ If the approved knowledge doesn't cover your question well enough, manager assist says so and suggests that you contact your AWS account team instead of guessing.

## Example questions
<a name="manager-assist-guidance-examples"></a>


| Topic | Example question | 
| --- | --- | 
| Metric definitions | **How is occupancy calculated?** | 
| Setup | **What do I need to set up before contact categories show up on my dashboards?** | 
| Queue configuration | **Does my Support queue follow best practices for overflow?** | 
| Hours of operation | **Are my Basic Hours set up correctly for after-hours chats?** | 
| Self-service | **What are the best practices for handing off from a chat bot to an agent?** | 
| Coaching | **How can I use evaluations to find coaching opportunities for my agents?** | 