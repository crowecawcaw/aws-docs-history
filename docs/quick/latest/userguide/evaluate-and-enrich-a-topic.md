

# Evaluate and enrich a Topic


|  | 
| --- |
|  Applies to:  Enterprise Edition  | 


|  | 
| --- |
|    Intended audience:  AWS Quick administrators and authors  | 

The evaluation and enrichment skill also works on Topics. It measures how well Quick answers your users' real questions against a Topic, and shows where answers fall short. It then helps you fill the gaps with the Topic's description and custom instructions, and confirm the improvement before rollout.

## How it works
<a name="evaluate-and-enrich-a-topic-how-it-works"></a>

Evaluating and enriching a Topic follows the same loop as a dataset: run an evaluation, draft metadata, then evaluate again.

![Running evaluation on a topic, showing the Draft metadata and Run evaluation buttons and evaluation results listing each question with a verdict.](https://docs.aws.amazon.com/quick/latest/userguide/images/evaluate-and-enrich-topic-evaluation.jpeg)


**To evaluate and enrich a Topic**

1. **Run evaluation.** Open your Topic and choose **Run evaluation**. Upload up to 50 questions, each with the SQL that produces the correct answer, as a JSON, CSV, or XLSX file. Quick compares the SQL it generates to yours. It reports overall accuracy, whether each answer used the right method, whether Quick answered from the Topic rather than another dataset, and failures grouped by cause.

1. **Draft metadata.** Choose **Draft metadata**. For a Topic, Quick proposes updates to the topic description and the topic custom instructions, which apply your business rules across all of the Topic's datasets. Review and edit the proposals. Nothing is saved until you approve it. For more information about topic custom instructions, see [Adding custom instructions to a Topic](topics-custom-instructions.md).

1. **Evaluate again.** Re-run the same questions and compare the scores to confirm the gaps are closed before you open the Topic to users. Each run also flags any questions that newly fail.

## What is different for Topics
<a name="evaluate-and-enrich-a-topic-differences"></a>

Because a Topic spans multiple datasets, two things matter more than they do on a single dataset:
+ **Routing.** An answer that never uses the Topic never sees the Topic's instructions. A clear topic description matters: it helps the right questions reach the Topic instead of other datasets in the account.
+ **Levels and conflicts.** Put rules that span datasets, such as which dataset owns which metric and shared terms, in the topic custom instructions. Make sure a term isn't defined one way in a dataset and a different way in the Topic. Write each rule in one place. Joins between the Topic's datasets are defined deterministically in the Topic's join configuration, not in custom instructions. For more information, see [Defining relationships between datasets in a Topic](topics-relationships.md).

## Best practices
<a name="evaluate-and-enrich-a-topic-best-practices"></a>

Building the benchmark from real user questions, setting a readiness bar, and holding back questions all apply to Topics too. For these shared practices, see [Evaluate and enrich a dataset](evaluate-and-enrich-a-dataset.md).

One practice matters more for a Topic: hold back a set of questions and score them only at the end. Topics have more room to go wrong, because of joins and shared definitions, so a held-out score is the more honest measure of readiness.