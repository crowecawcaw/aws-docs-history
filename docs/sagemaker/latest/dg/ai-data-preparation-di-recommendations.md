

# Data improvement recommendations

## What it is
<a name="ai-data-preparation-di-recommendations-overview"></a>

A gap analysis report tells you which records fail, what kinds of failure they share, and whether the answers are healthy; the recommendations turn that report into the data actions to take next. The AI and ML skill in your coding assistant reads the report and recommends the data actions that address the largest failure categories, ranked by their severity in the report:


| Recommended action | Meaning | Carried out with | 
| --- | --- | --- | 
| Add data (add\_data) | Generate records for a failure category that data can address, anchored on the labeled failing records of that category among your seed or train\_probe records; or collect more labeled data for it. | Synthetic data generation, or data discovery | 
| Repair data (repair\_data) | Repair, filter, or re-tag records that the report shows as the source of a category, for example conflicting expected answers. | Data transformation | 

Each recommended action names the category it addresses, the file of record IDs that is its evidence, what it should move and by about how much, what it costs, and whether it is reversible. The assistant also lists the alternatives it considered and why it did not choose them.

The assistant does not recommend data when the evidence says the problem is not the data. Instead it returns one of the following and points you to the step that owns the fix:


| Outcome | When | Points you to | 
| --- | --- | --- | 
| Fix the measurement (fix\_measurement) | The checks on the measurement failed: for example the budget gate tripped because answers were cut off by the token limit, so the failures measure the token budget, not the data. | Model evaluation | 
| Fix the evaluator (fix\_evaluator) | The judge found scorer defects: correct answers marked wrong (scorer\_false\_negative) or wrong answers let through (scorer\_false\_positive). | Model evaluation and the evaluation criteria | 
| Stop (stop) | The failures are mostly noise in the expected answers (ground\_truth\_noise), no data action qualifies, or you decide to stop. | Nothing | 

The same skill can also take you beyond data improvement: it can recommend optimizing the prompt of a model served from Amazon Bedrock (`optimize_prompt`) or customizing the model (`train`), and hands you to those workflows.

The recommendations are not executed. The step that carries out an action, for example a synthetic data generation job, is a separate, billed action that asks for its own approval.

### When to use it
<a name="ai-data-preparation-di-recommendations-overview-when"></a>
+ You have a completed gap analysis job and want to know what to do with its report.
+ You evaluated a model and ask the assistant "what should I try next?", "training didn't help, what now?", or "should I keep training or stop?". If no gap analysis has run on that evaluation yet, the assistant first runs one through the gap analysis workflow, with your approval, and then recommends.

To diagnose failures without a recommendation, read the gap analysis report; see [Reading the analysis](ai-data-preparation-gap-analysis.md#ai-data-preparation-gap-analysis-results-read).

## How it works
<a name="ai-data-preparation-di-recommendations-how"></a>

Four concepts carry most of the behavior.

**The measurement comes first.** Before it recommends anything about data, the assistant checks that the evaluation and the gap analysis completed, that the budget gate did not fail (answers cut off by the token limit are not a data problem), and that every scorer-defect lead in the report was inspected: the `scorer_false_positive` verdicts and the `scorer_false_negative` and `ground_truth_noise` categories. A failed check allows only the `fix_measurement`, `fix_evaluator`, or `stop` outcomes. The assistant does not recommend generating data on a measurement it cannot trust.

**The diagnosis is read, not recomputed.** The assistant reads the failure categories ranked by `severity`, their `trend` against the prior round, the per-split scores and passing record IDs, the comparisons with the base model and the previous round with their noise band, and the health checks. A change within the noise band is not a change, and a category marked `data_addressable: false` is a signal to change the lever, never a reason to stop. When a split's failures were sampled for labeling, the assistant sizes its targets from the labeled records, not the estimated count.

**Only training-side records become targets.** Records of a held-out evaluation set (`dev`, `test`, `selection`) are never used as training data or as the source of generated data. A targeted action needs at least a few labeled failing records of the category among the `seed` or `train_probe` records, written to a record-ID file that becomes the action's evidence. `dev` results prioritize or confirm a target; they never originate one.

**The recommendation is a record you approve.** The assistant drafts the recommended actions, checks them against its rules (evidence exists, no held-out record is targeted, an untrusted measurement allows only the measurement outcomes), and records the result as a next-step record in the project's run log. It then shows you each action with its category, evidence, expected effect, cost, and reversibility, and the alternatives. You approve, change, or stop; nothing is launched by recording it.

### Approving a derived threshold
<a name="ai-data-preparation-di-recommendations-how-threshold"></a>

This approval is part of the gap analysis workflow of the AI and ML skill. It runs as soon as the job completes with a derived threshold, before any recommendation. The first gap analysis job of a chain, the base model's own analysis with no prior and no comparison model, can run without a pass condition for the metric in your evaluation criteria. In that case the job derives one from the `dev` records and writes its proposal to `threshold_derivation_{{metric_name}}.json` (see [Where the threshold comes from](ai-data-preparation-gap-analysis.md#ai-data-preparation-gap-analysis-how-thresholds)). Every later job needs the condition in a registered criteria version, so before the next round the assistant takes you through the approval:

1. **Presents the proposal.** The suggested pass condition as the service wrote it, a success condition that a passing record satisfies, for example `squad_f1 >= 0.62`; the method (`binary` when every score is 0 or 1 and no judge ran; `full_credit` or `sweep` with the precision, recall, and F1 against the judge's labels, the number of records judged, and the boundary examples, so that you can check the judge's calls rather than trust a number); and the direction the operator implies, with the evaluator's own direction when the two disagree. The assistant tells you that the approved threshold decides pass and fail for every round from now on, and that revising it later breaks the trend comparisons with the rounds scored before it.

1. **Asks you to approve, tune, or give your own.** You can accept the proposal, change the value or the operator, or state your own per-record pass condition. A target for the whole split, such as "reach 80% accuracy on dev", is not a per-record condition and is not what is being asked. If the criteria already hold a condition for the metric, the approved one replaces it. A tuned or user-given condition means the gap analysis job runs again on the same evaluation with the new criteria version, so that the report you act on was scored with the condition you approved.

1. **Registers the version.** The assistant writes the approved condition as a `PerSamplePassConditions` entry in a new version of the same evaluation criteria and registers it in your hub. It does not edit the criteria document by hand, and the service never writes to your hub.

1. **Records the decision** in the project's run log, with the criteria version it registered.

From then on, every round passes the new version's ARN in `EvaluationCriteriaArn`. The round right after the derivation is the one time in a chain when the criteria version may change; after that the ARN stays fixed.

### Rounds
<a name="ai-data-preparation-di-recommendations-how-rounds"></a>

Each recommendation stands on its own. To see whether the last change helped, run the next gap analysis job with the previous one as the prior, then ask for a recommendation again: the report then carries the trend of each category, and the assistant is required to change a lever whose category did not move rather than repeat it. A change within the noise band, or a category that has not moved for several rounds, is a signal to change the lever, not by itself a reason to stop. The assistant recommends `stop` when the failures are mostly noise in the expected answers, when no data action qualifies, when a scorer defect is confirmed (fix it and start a new chain), or when you say so.

## Inputs
<a name="ai-data-preparation-di-recommendations-inputs"></a>

The recommendations take no new data. Everything the assistant reads already exists in your account or your project:


| Input | Where it comes from | What the assistant reads | 
| --- | --- | --- | 
| The gap analysis report | The completed gap analysis job's output in Amazon S3 (metadata.json and the files it lists), which the assistant copies into the project folder | The category summary (categories, severity, trends, per-split scores, comparisons, noise band, health, provenance), the failing-records file (IDs, splits, categories), the pass-labels file (scorer verdicts), and the pass-samples file (what the model gets right) | 
| Your target | You, in the conversation | The score you want to reach on dev, if you have one; it sets the gap the recommendation closes | 
| A sample of your training records, and your description of them | Your project | What a data action can draw on: the seed records, a few of your training records, raw context documents by location | 
| The previous round | The project's run log | The previous recommendation, what it changed, and what the gap analysis measured afterwards, so that a lever that did not work is changed rather than repeated | 

The assistant reads summaries, record IDs, and a bounded sample of records. It does not load the evaluation's rows in bulk, and it reads nothing from `dev`, `test`, or `selection` records beyond their scores.

## Get data improvement recommendations
<a name="ai-data-preparation-di-recommendations-use"></a>

Run this step with a coding assistant and the AI and ML skill, from the agent environment of your choice. The Amazon SageMaker Python SDK tab explains what the SDK covers instead.

------
#### [ Amazon SageMaker Python SDK ]

Unlike the gap analysis job, the recommendations do not run as a `DataPreparer` job. There is no `JobCategory` for them, and so no `DataPreparer` method to call. Use the Coding assistant with the AI and ML skill tab to get a recommendation.

What the SDK covers is the step before and the step after. Before: `DataPreparer.analyze()` runs the gap analysis job whose report the recommendation reads; see [Use the gap analysis job](ai-data-preparation-gap-analysis.md#ai-data-preparation-gap-analysis-use). After: the recommended action is a synthetic data generation or data transformation job, which you can also submit with the SDK once you have the specification the assistant wrote. The following example prints the fields a synthetic data generation job accepts:

```python
from sagemaker.ai_registry import DatasetJobConfig, JobCategory

DatasetJobConfig.print_schema(JobCategory.SYNTHETIC_DATA_GENERATION)
```

For the specification format and a worked generation job, see [Synthetic data generation](ai-data-preparation-sdg.md).

------
#### [ Coding assistant with the AI and ML skill ]

The AI and ML skill is preinstalled in the JupyterLab and Code Editor spaces in your Studio domain, so open one of your own spaces and ask your coding agent there. Setup steps and how to reach the skill from a local development environment are covered in [Get started with SageMaker AI Data Preparation](ai-data-preparation-getting-started.md).

Name the gap analysis job, or the evaluation, and ask what to do next. The assistant finds the job's report (or runs a gap analysis job first, with your approval), runs the checks, and presents the recommendation.

```
Read the report of gap analysis job support-round1-gap and recommend what
data to generate or change before I fine-tune again. My target is 0.90
accuracy on the dev set.
```

Or, without naming a job:

```
Training didn't help. The fine-tuned model's evaluation is
support-ft-round1-eval and the base model's is support-base-eval.
What should I try next?
```

An approval here approves the recommendation, not the jobs it leads to. The synthetic data generation job, the data transformation job, or the training job that carries out the action asks for its own approval, with its own cost. When you approve an add-data action, the assistant authors or edits the generation specification from the recommendation (see [Results](#ai-data-preparation-di-recommendations-results)) and submits the job after you approve that too.

------

## Results
<a name="ai-data-preparation-di-recommendations-results"></a>

The recommendation comes back in the session where you work with the assistant, and the assistant writes its files to your own project folder on the machine that runs the agent, not to Amazon S3. Four things come back:
+ **The recommendation itself.** Each recommended action with its category, the record-ID file that is its evidence, the expected effect (for example, raise `dev` accuracy by closing `incomplete_multipart_extraction`, the largest category), its cost in jobs, and whether it is reversible; the alternatives considered; and the rationale. For a round where the measurement failed, the outcome and the one-sentence reason for each failed check instead.
+ **The record in the project's run log.** A next-step record: the evaluated model, the evaluation job with its metric, score, record count, and your target, the gap analysis entry it rests on, the measurement checks, the decision, the recommended actions (`levers`), the alternatives, the noise band and minimum detectable effect it used, the handoff (which capability carries out the action and the files it starts from), and the rationale. For an add-data action, the targeting it carries: the failure category, the record-ID file that is its evidence, the minimum number of records or share of the delivery, and the constraints and checks to add to the specification.
+ **The recommendation summary**, `manifests/recommendation_summary_iter_{{N}}.md` in the project folder that your coding assistant tracks, where `{{N}}` is the round number. A readable rendering of the recommendation the assistant recorded: the decision and its rationale, each recommended action with its evidence, expected effect, cost, and reversibility, the generation settings an add-data action hands to synthetic data generation, the alternatives, and the limitations. A revised recommendation is written as a new file with a version suffix, so no earlier summary is overwritten.
+ **A readable summary of the round**, `manifests/gap_analysis_summary_iter_{{N}}.md` in the project folder, where `{{N}}` is the round number, rendered from the gap analysis report and the assistant's interpretation: per-split scores, the comparisons with the previous round and the base model with their noise bands, the categories and their trends, what was fixed and what broke, labeling coverage, and the largest gaps with their `seed` and `train_probe` evidence IDs.

### How a recommendation becomes a synthetic data generation specification
<a name="ai-data-preparation-di-recommendations-results-spec"></a>

The specification is written when you act on an add-data recommendation. The assistant writes the targeted category's labeled failing records (a few at least, all `seed` or `train_probe`) to an input file; authors or edits the specification so that one anchor field selects one of those records for each generated sample and spreads the reuse across them; makes the generated fields condition on the anchor and states what to keep and what to change; adds the recommendation's constraints and checks; and copies the anchor's ID, role, and category into each generated record's metadata, so that the delivery can be checked against the target. The specification format is described in [Synthetic data generation](ai-data-preparation-sdg.md).

## Troubleshooting
<a name="ai-data-preparation-di-recommendations-troubleshoot"></a>

The assistant returns `fix_measurement` instead of a data recommendation  
The gap analysis report's budget gate failed: more than a small share of a split's answers were cut off by the token limit. Raise the model's output token limit, re-evaluate, run gap analysis again, and ask again.

The assistant returns `fix_evaluator`  
The report has `scorer_false_positive` verdicts or `scorer_false_negative` records that the assistant confirmed on inspection. Fix the scorer or the evaluation criteria, re-evaluate, and run gap analysis again; a scorer change starts a new chain.

The assistant says a category cannot be targeted  
The category has too few labeled failing records among the `seed` and `train_probe` records, or the evaluation has no `seed` or `train_probe` records at all (an untagged evaluation is all `dev`). Tag your evaluation dataset so that it carries `seed` records, or evaluate a `train_probe` sample of your training data, and run gap analysis again. Held-out records are never targeted.

The assistant asks for a gap analysis job first  
No completed gap analysis job exists for the evaluation you named. The assistant runs one, with your approval, before it recommends.

The assistant asks you to approve a threshold  
The gap analysis job derived the pass condition because your criteria had none. Approve, tune, or give your own; see [Approving a derived threshold](#ai-data-preparation-di-recommendations-how-threshold).

The recommendation is the same as last round's  
The previous lever did not move the category (its `trend` is `persistent_rate` or `worsening`). The assistant is required to change the lever in that case; tell it which evidence it missed, or ask for the alternatives it listed.

## Where you go next
<a name="ai-data-preparation-di-recommendations-next"></a>

The recommendation names the step that carries it out. Act on it, customize the model on the result, evaluate, and run the next round of gap analysis with this round's job as the prior:
+ [Synthetic data generation](ai-data-preparation-sdg.md) – when the recommended action is to add data: the assistant authors or edits the generation specification from the recommendation's targeting and submits the job. The new records can be checked with [Data quality evaluation](ai-data-preparation-dq.md) and merged into the training set with data transformation.
+ [Data transformation](ai-data-preparation-dt.md) – when the recommended action is to repair data: filter, repair, or re-tag the records the report pointed at, and merge the new records into the training set.
+ Model evaluation – when the outcome is to fix the measurement or the evaluator: fix the scorer or the evaluation data, re-evaluate, and run gap analysis again.
+ [Model customization](customizing-models.md) – when you are satisfied with the gap analysis report and the recommendation, or the data actions are done: fine-tune on the improved data, evaluate, and run the next round of gap analysis with this round's job as the prior.

## Related information
<a name="ai-data-preparation-di-recommendations-related"></a>

The following pages of this guide describe the steps and the concepts around the recommendations:
+ [Data improvement](ai-data-preparation-data-improvement.md) introduces the two steps, the prerequisites, and the split tags that decide which records a recommendation may target.
+ [Gap analysis](ai-data-preparation-gap-analysis.md) describes the report the recommendations read: its files, its keys, and the failure categories.
+ [Synthetic data generation](ai-data-preparation-sdg.md) describes the specification that an add-data recommendation becomes, and the job that generates the records.
+ [Data transformation](ai-data-preparation-dt.md) describes the operations that a repair-data recommendation uses.
+ Model evaluation describes the evaluation jobs and the evaluation criteria, including `PerSamplePassConditions`.
+ [Get started with SageMaker AI Data Preparation](ai-data-preparation-getting-started.md) describes how to install the AI and ML skill in a local environment, and where it is preinstalled in Studio.

The following guide explains the tool that this page uses:
+ The [Agent Toolkit for AWS User Guide](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/) explains how to install the toolkit and its AI and ML skill.