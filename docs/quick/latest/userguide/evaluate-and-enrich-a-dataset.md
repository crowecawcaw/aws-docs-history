

# Evaluate and enrich a dataset

The evaluation and enrichment skill measures how well Quick answers the questions your users actually ask against a dataset. It shows you where the answers fall short and helps you fill the gaps with metadata. You can then confirm the improvement before you roll the dataset out to users.

Business terms and rules often live in people's heads rather than in the data. For example, your team might know what a term means, which rows to exclude, or which date to group by. Without this context, Quick has to guess.

For more information about adding semantic metadata to a dataset, see [Dataset Enrichment overview](dataset-enrichment.md#dataset-enrichment-overview). To evaluate and enrich a topic instead of a dataset, see [Evaluate and enrich a Topic](evaluate-and-enrich-a-topic.md).

## How it works
<a name="evaluate-and-enrich-a-dataset-how-it-works"></a>

Evaluation and enrichment follows a three-step loop. You measure accuracy, add metadata to close the gaps, and then measure again to confirm the improvement. You start from the dataset **Output** view, which provides the **Run evaluation** and **Draft metadata** buttons.

**Note**  
The **Run evaluation** and **Draft metadata** buttons appear only for published datasets. If you don't see them, publish the dataset first.

![The dataset Output tab showing the Draft metadata and Run evaluation buttons.](https://docs.aws.amazon.com/quick/latest/userguide/images/evaluate-and-enrich-dataset-output.jpeg)


1. Open your dataset and choose **Run evaluation**. Upload up to 50 questions as a JSON, CSV, or XLSX file. Include the SQL that produces the correct answer for each question. Quick compares the SQL that it generates to yours and reports the following:
   + Overall accuracy across your questions.
   + Whether each answer used the right method, not just the right number.
   + Whether Quick used the expected dataset.
   + Failures grouped by cause, with the affected questions listed under each cause.  
![Evaluation results listing each question with a pass or fail verdict and the reason for each failure.](https://docs.aws.amazon.com/quick/latest/userguide/images/evaluate-and-enrich-evaluation-results.png)

1. Choose **Draft metadata**. Quick reviews your existing metadata, profiles the data, and proposes a dataset description, column descriptions, and custom instructions. The dataset description helps match relevant questions to the dataset. Column descriptions help Quick pick the right fields. Custom instructions apply your business rules while querying.

   Quick saves nothing until you approve it. You review every proposed change, edit what you want, and choose what to apply.  
![The Draft metadata approval dialog listing a proposed dataset description, column descriptions, and custom instructions to review before applying.](https://docs.aws.amazon.com/quick/latest/userguide/images/evaluate-and-enrich-draft-metadata.png)

1. Re-run the same questions and compare the scores. This confirms that you closed the gaps before you open the dataset to users. Each run also flags any questions that newly fail, so a fix that breaks something else doesn't slip through.

## Best practices
<a name="evaluate-and-enrich-a-dataset-best-practices"></a>

Use the following practices to build a useful benchmark and to turn evaluation results into metadata that improves accuracy.
+ Build your benchmark from how users actually ask questions. Run a short question session with three to five users, and don't show them the columns first. Capture the terms they use and what those terms mean. Draw from questions people already ask, such as support tickets, report requests, and existing dashboards.
+ Mix straightforward and vague questions. Decide what counts as a correct answer for a vague question before you test.
+ Use 20 to 50 questions, and weight them toward common questions. Test each key term more than once, worded differently each time.
+ Set a readiness bar before you roll out the dataset. Pick a target score, name the questions that must pass, and re-check before you open the dataset to a new team.
+ Hold back a few questions for a final check, so you know that the fix generalizes.
+ Put each rule at the right level. For a rule about a single column, use the column description. For a business term or a rule that spans columns, use the dataset custom instructions. Write each rule in one place only.
+ Share documents that define your terms, such as a glossary or a metric definitions document. Quick then captures the rule itself, not just a single example.