

# Experiments

An experiment tells you whether a change made your agent better or worse before you ship it. It records the runs of one agent against your datasets. Each run tests one version of the agent against one dataset version, scores every test case with the evaluators you declare on the run, and, when the run has a rule, ends with a verdict: `Passed`, `Failed`, or `Did not finish`. To judge a change, you compare a run with a control run, usually an earlier run on the same dataset version, and Omni pairs the two runs case by case.

Evaluators use AI to score your agent's responses. For which results are AI-generated, see [How experiments use AI](omni-experiments-how-experiments-use-ai.md).

Use an experiment when you want a recorded, repeatable comparison that can block a release. To try a change interactively first, use the [Prompt playground](omni-prompt-playground.md). To watch quality in production, see [Online evaluations](omni-agents-online-evaluations.md). For the loop from a production regression to a verified fix, see [Tutorial: Fix a production quality regression](omni-agents-close-the-loop.md).

An experiment can test an agent that runs on any AWS compute or another cloud. You can create experiments, start runs on Omni, and read verdicts in the Omni web UI, without the SDK. To run the cases yourself, use the `experiments` command and Python API of the [Experiments SDK for Amazon CloudWatch Omni](https://github.com/aws-observability/cloudwatch-omni-experiments-sdk-python) on the GitHub website, or your own evaluation code, and run either one as a pipeline step so that a failed verdict fails the step.

**How an experiment is organized**

An experiment is bound to one agent: its service name (the `service.name` on its traces) and environment, and where it runs, such as behind an HTTPS endpoint. The experiment also names an execution role and a results log group, which receives a record of each run in a log stream named after the experiment ID and run ID. The execution role is an IAM role in your account that CloudWatch assumes to write the run records to the results log group, read the agent's spans when trace stats are on, and start runs on Omni. You cannot change the agent after you create the experiment. You can change the experiment's name, description, log groups, execution role, trace stats setting, and baseline run. While a run is in progress, you can change only the experiment's name, description, and baseline run.

Each run carries its own dataset version, evaluators, agent version, and optional rule. A run tests the agent version that the endpoint you name serves when the run starts. For a run from your code, label the version with `--agent-version` so that you can distinguish runs. A run ends as `Completed` or `Did not finish`. You cannot change a run after it ends. To correct one, start a new run.

Two optional settings help you compare runs over time:
+ **Baseline run.** Mark one completed run as the baseline of the experiment. The experiment page then shows the pass rate of a run without a control run as its change from the baseline, when both tested the same dataset; a run with a control run shows its change from that control run. The baseline does not change a run's verdict, which compares only with its control run.
+ **Metadata.** Attach values such as the commit, prompt version, or model ID to a run (`--metadata` from your code, or `Metadata - optional` on `Start run` for a run on Omni) so that you can distinguish runs later.

If you turn on `Enable trace stats` for the experiment, CloudWatch reads the agent's spans for each run's cases after the run ends and attaches the models, tools, calls, tokens, latency, and failures it found, with a hash of the agent's system instructions but never their text. For a run with many cases, trace stats read a fixed sample of the cases, the same cases on every run of the dataset, and are marked as sampled. Trace stats run telemetry queries in your account with the execution role. When a command creates the experiment, `--collect-trace-stats` turns them on.

**Create an experiment**

Before your first run with the SDK or on Omni, you must have a dataset (see [Datasets](omni-agents-datasets.md)), the evaluators you want to score with (see [Evaluators and evaluations](omni-agents-evaluators.md)), and an agent whose traces reach CloudWatch (see [Send AI agent telemetry](omni-send-ai-agent-telemetry.md), and for an agent in another cloud, [Send telemetry to CloudWatch Omni](omni-send-telemetry.md)) and carry the session ID that each run gives it (see [Agent sessions](omni-agent-sessions.md)). To create the experiment, you also need an execution role (step 5).

To create an experiment:

1. In the launcher of the Omni web UI, choose `Experiments`, then choose `Create experiment`.

1. Under `Experiment`, enter a `Name`. Runs from your code find the experiment by this name.

1. Under `Agent`, for `Where does your agent run?`, choose `AgentCore Runtime` or, for an agent that runs anywhere else, `Somewhere else`. For an agent behind an HTTPS endpoint, choose `HTTPS endpoint` under `Type` and enter its `Base URL`, the scheme, host, and port of the URL that your runs call. For any other agent, choose `Other`. Then choose the agent from its traces (`Choose an agent from its traces`) or choose `Enter the agent by hand`. An agent chosen from its traces fills in its `Service name`, `Environment`, and log groups. The service name must match the `service.name` on the agent's traces (see [Send AI agent telemetry](omni-send-ai-agent-telemetry.md)).

1. Under `Results`, choose the `Results log group`, which must start with `/aws/cloudwatch/experiments/` and use the Standard log class. If the group does not exist, CloudWatch creates it when you create the experiment. Then choose the `Trace log groups` that hold the agent's spans, including `aws/spans`. Runs on Omni read the agent's sessions from them.

1. Under `Permissions`, choose the `Execution role`, then choose `Create experiment`. The role's trust policy must allow CloudWatch to assume it. For the trust policy and the permissions the role needs, see *Security for experiments*.

From a pipeline, `experiments run` and `experiments start` create the experiment on first use instead. See Run an experiment.

**Run an experiment**

You start a run in one of three ways. CloudWatch applies the rule the same way for each and shows the verdict on the run page. In a run from your code, with the SDK or with your own evaluation code, the SDK or your code calls the agent wherever it runs and reports the results. A run on Omni is hosted: Omni runs it for an agent on Amazon Bedrock AgentCore Runtime, as an AgentCore batch evaluation. Runs with the SDK and on Omni can use a dataset you create in Omni (see [Datasets](omni-agents-datasets.md)), stored as an Amazon Bedrock AgentCore dataset. Your agent does not need to run on AgentCore to use one.


|  | From your code, with the SDK | From your own evaluation code | On Omni | 
| --- | --- | --- | --- | 
| When to use it | To test an agent wherever it runs, and to gate a pipeline | To gate on scores from your own evaluation code, or to test an agent that the SDK cannot call | To start runs from the Omni web UI, without the SDK, or to compare with a live control run on another endpoint | 
| Agent | An HTTPS endpoint, wherever the agent runs, or an AgentCore Runtime | Any agent your code can call | An agent on AgentCore Runtime | 
| Dataset | A dataset you create in Omni (AgentCore dataset), or a local .jsonl or .csv file | The test cases your code loads, each with a unique ID and an input | A published version of a dataset you create in Omni (AgentCore dataset) | 
| Who calls the agent and scores | The SDK, where you run it, with the run's evaluators and your credentials | Your code, with an evaluation library or your own judge model | Omni, with the run's evaluators and the experiment's execution role | 
| How you start it | experiments run. To get the command, choose Run from your code, then Let the SDK run it, on the experiment page | A Python script. To get it, choose Run from your code, then Report results you have, on the experiment page | Start run on the experiment page, or experiments start | 
| Exit code in a pipeline | experiments run exits with the verdict | The script exits as experiments run does | experiments start --wait and experiments wait exit with the verdict | 

Runs with the SDK and with your own evaluation code need the SDK. To install the SDK and its `experiments` command, run the following shell command. The SDK needs Python 3.10 or later. The `[agentcore]` option adds the libraries the SDK uses to run your dataset's cases and score them with your evaluators. Your agent does not need to run on Amazon Bedrock AgentCore to use the option.

```bash
pip install "omni-experiments[agentcore] @ git+https://github.com/aws-observability/cloudwatch-omni-experiments-sdk-python"
```

**Run from your code with the SDK**

When the SDK runs the cases, it calls your agent for each turn of each case, each case in its own session, and waits for the agent's spans to arrive in the `aws/spans` log group. If your agent writes its spans to another log group, name it with `--event-log-group`. The SDK then scores each case with the run's evaluators, using your credentials.

The SDK finds a case's spans by the session ID that it sends for the case, so your agent must set `session.id` on its spans to that ID (see [Send AI agent telemetry](omni-send-ai-agent-telemetry.md) and [Agent sessions](omni-agent-sessions.md)). Otherwise, every case ends as `Not scored`. An AgentCore Runtime receives the session ID with each call. For an agent behind an HTTPS endpoint, pass an agent spec file to `--agent-endpoint` instead of the URL. The file names the URL, the request and reply shape, where `{{sessionId}}` goes in the request body or a header, and how to authenticate if the agent needs it: a bearer token or API key read from an environment variable, or an AWS Signature Version 4 (SigV4) signature for an AWS Lambda function URL or an Amazon API Gateway API. The file never holds the credential. The SDK calls the URL from where you run it, so run the pipeline step where it can reach the endpoint.

For example, the following spec file passes the session ID in the request body, reads the agent's answer from `result`, and sends the value of the `AGENT_TOKEN` environment variable as a bearer token. The SDK repository documents every field.

```json
{
  "url": "https://agent.example.com/invoke",
  "request": {"template": {"prompt": "{{input}}", "sessionId": "{{sessionId}}"}},
  "response": {"outputPath": "result"},
  "auth": "ENV:AGENT_TOKEN"
}
```

A run from your code names the experiment, the agent and its service name and environment, the dataset version, and the rule. In the following command, replace each value in angle brackets with your own:

```
experiments run \
  --experiment shopping-assistant-release-gate \
  --agent-endpoint <agent spec file or AgentCore Runtime ARN> \
  --service-name <service.name> \
  --environment <environment> \
  --dataset agentcore:<datasetId>@<version> \
  --rule rule.json \
  --control latest-passed \
  --metadata gitCommit="$GIT_SHA"
```

`--dataset` names a dataset you create in Omni as `agentcore:<datasetId>@<version>`. Without `@<version>`, `experiments run` tests the dataset's draft. `experiments run` always needs `--service-name` and `--environment`, and also `--execution-role-arn` when it creates the experiment. Run `experiments check` first. It tells you which service name the agent's traces use.

**Report results from your own evaluation code**

Choose `Run from your code` on the experiment page, and for `How your code runs`, choose `Report results you have`. The panel gives you a Python script that reports the results to CloudWatch. Everything in the script is filled in except the code that loads your test cases, calls your agent, and scores each answer. The code that calls your agent returns its answer and the trace ID of the agent's spans (see [Send AI agent telemetry](omni-send-ai-agent-telemetry.md)). The code that scores an answer returns a score, or a label, for each evaluator that the script declares. Run the script where the SDK is installed, with AWS credentials for the account. The script prints the verdict and exits as `experiments run` does, so in a pipeline you run it as the gate step.

To show your own evaluation results in the evaluation dashboard, trace details, and session details, see *Custom evaluation results*. Results written that way do not change a run's verdict, so report the scores you want to gate on with the script.

**Run on Omni**

A run on Omni calls the agent for each turn of each case of the dataset version, each case in its own session, and scores those sessions. It needs a published dataset version, and the experiment must name the trace log groups that hold the agent's sessions. CloudWatch records the runtime version behind the endpoint that the run names.

To start a run, choose `Start run` on the experiment page. It opens the rule editor that Write the rule describes, where `Compare with` also offers `Last passing run on <endpoint>`, `A specific run…`, and `Another endpoint`. Under `Verdict`, choose `With verdict` to apply the rule, or `Without verdict` to record scores only.

From the command line, `experiments start` takes the same `--experiment`, `--dataset`, `--rule`, `--metadata`, and `--control` options as `experiments run`, with `--agent-endpoint` naming an AgentCore Runtime endpoint. A runtime Amazon Resource Name (ARN) alone names the runtime's `DEFAULT` endpoint, and without `@<version>`, `experiments start` tests the latest published dataset version. Instead of `--control`, `--control-endpoint <endpoint ARN>` runs another endpoint of the agent's runtime at the same time, as a live control run. When `experiments start` creates the experiment, it needs `--service-name`, `--environment`, `--execution-role-arn`, and `--trace-log-group`, repeated for each log group that holds the agent's spans, including `aws/spans`. To gate a pipeline on a run on Omni, use `experiments start --wait`. In step 5 of Gate a pipeline, you can make the first passing run with `Start run` instead.

**Command reference**

The `experiments` command has these subcommands:


| Command | What it does | 
| --- | --- | 
| experiments check | Reads only. Confirms your credentials, your permission to list experiments, the dataset, scoring permissions, and the agent's spans, and, for an AgentCore Runtime ARN, that the runtime is ready. It does not call an agent behind an HTTPS endpoint. With --agent-endpoint and --dataset, it also prints a run command to start from, when every check passes and it finds the agent's service name | 
| experiments run | Runs the dataset's cases where you run the command, scores them, and reports the results. Exits with the verdict | 
| experiments start | Starts a run on Omni (a hosted run). Add --wait to wait for the verdict | 
| experiments wait <experimentId> <runId> | Waits for a run and exits with its verdict | 
| experiments get <experiment ID or name> [runId] | Shows an experiment, or one of its runs | 
| experiments list | Lists experiments, newest first. experiments list <experimentId> lists that experiment's runs and takes the ID only | 
| experiments stop, update, delete, delete-run | Stops a run. Changes an experiment's name, description, or configuration. update replaces the whole configuration, so pass every --trace-log-group you want to keep. Deletes an experiment or a run. Deletion is refused while a run is in progress or while the run is the control run of a run in progress, and a deleted run ID is never reused | 
| experiments agentcore-runtimes, agentcore-datasets, agentcore-evaluators | Lists or shows the agents on AgentCore Runtime, the datasets you create in Omni, and the evaluators that a run can name | 

Every command takes `--profile`, `--region`, and `--output json`. `--region` sets the AWS Region of the Experiments API. It defaults to `us-east-1` and does not read `AWS_REGION`. To use another Region, set `--region` or `OMNI_EXPERIMENTS_REGION`. For an agent behind an HTTPS endpoint, the SDK also reads the dataset, the evaluators, and the agent's spans in this Region, so use the Region your agent's traces reach. The exit codes are the same for `run`, `start --wait`, and `wait`:


| Exit code | Meaning | 
| --- | --- | 
| 0 | The run passed, or has no rule | 
| 1 | The run failed a check | 
| 2 | The run did not finish: It was stopped, the runner failed, the wait timed out, or its live control run did not finish | 
| 3 | Usage, setup, or API error, including no passing run for --control latest-passed | 
| 130 | The command was interrupted | 

**Gate a pipeline**

To use an experiment as a release gate, run it from your code on every change, with a rule and a control run. The run tests what the endpoint named by `--agent-endpoint` serves when the run starts. Have the pipeline deploy the change to that endpoint before the gate step runs, and release it only when the step passes. Write the rule and Choose a control run explain the checks that steps 3, 6, and 7 set.

1. Create the experiment.

1. On the experiment page, choose `Run from your code`, and for `How your code runs`, choose `Let the SDK run it`. For `CI system`, choose `GitHub Actions`, `GitLab CI`, `AWS CodeBuild`, or `Other`.

1. Choose `Edit rule` or `Add a rule`, choose the dataset and its version, set `Compare with` to `No comparison`, set your fixed limits, and choose `Get rule.json for your pipeline` to return to the panel.

1. Copy the command. For an agent behind an HTTPS endpoint, replace the URL after `--agent-endpoint` with your agent spec file, here and in step 7, so that each case's session ID reaches the agent (see Run from your code with the SDK). The panel shows its rule as `rule.json`. Choose `Download rule.json` and save the file where the command runs. The command's `--rule` names it.

1. Where the SDK is installed, with AWS credentials for the account, run `experiments check` with the command's `--agent-endpoint`, `--dataset`, and `--service-name`, and then run the command. The credentials need the experiments permissions in *Security for experiments*, and permission to read the dataset, score with each evaluator, and query the agent's spans. `experiments check` reports which of the last three they lack. This run must pass, so that a passing run exists for `Last passing run`.

1. Choose `Edit rule` again and set `Compare with` to `Last passing run`. The rule becomes `No score regressions`: no evaluator may score any case worse than the control run did. Choose `Get rule.json for your pipeline` to return to the panel.

1. Copy the command and choose `Download rule.json` again. The command now carries `--control latest-passed`, and the rule file carries the `regressedScores` check. To keep a pass-rate floor, add a `passRate` gate to the file. To allow small drops, replace `{"metric": {"regressedScores": {}}}` with a gate that has a `vsControl` bound and a negative `minDelta`, such as `{"metric": {"evaluatorAverage": {"evaluatorId": "Builtin.Correctness"}}, "bound": {"vsControl": {"minDelta": -0.02, "mode": "ABSOLUTE"}}}`, because `regressedScores` fails the run when any case scores worse. Put both in your pipeline.

To gate on your own evaluation code instead, choose `Report results you have` in step 2, and choose it again when you return to the panel in steps 3 and 6. In steps 4, 5, and 7, copy and run the script in place of the command and `rule.json`. The script carries the rule and, after step 6, the control run.

The command's exit code is the verdict. The exit-code table in Command reference lists the codes, and the pipeline step fails on any nonzero exit. The step log starts with the check that decided the verdict, the experiment ID, and the run ID. For a run with a control run, it then lists the checks against the control run and the cases that did not pass. To see every check, run `experiments get <experiment name> <runId>`. A run without a rule has no verdict and exits 0, so a pipeline treats every such run as passing. `experiments get` always exits 0, so do not use it as the gate.

A run from your code derives its run ID from the build ID of the continuous integration (CI) system, for example `ci-<CODEBUILD_BUILD_ID>`, so you can match a run to its build on the run page and in the results log stream. Outside a CI system, the SDK generates an ID that starts with `sdk-` unless you pass `--run-id`.

**Write the rule**

A rule has two layers, and every check in it must hold.
+ **Case checks** decide whether each test case passes: An evaluator's score is at least a minimum (or at most a maximum, for an evaluator where a lower score is better), or its label is one of the labels you accept. Each evaluator appears in at most one case check.
+ **Run checks** decide whether the run passes, from the results of every case in the run.


| Run check, as the rule summary shows it | What it checks | Rule file metric | 
| --- | --- | --- | 
| Pass rate ≥ <n>% | The share of cases that pass | passRate | 
| Not scored ≤ <n>% | The share of cases with no score | notScoredRate | 
| Average <evaluator> ≥ <n> | An evaluator's average score; the limit is a maximum for an evaluator where a lower score is better | evaluatorAverage | 
| Pass rate vs control ≥ <change>, Not scored vs control ≥ <change>, Average <evaluator> vs control ≥ <change> | The change from the control run's value, within an allowed drop or by a required gain | passRate, notScoredRate, or evaluatorAverage, with a vsControl bound | 
| Regressed cases ≤ <n> | Cases that pass on the control run and fail on this run | regressedCases | 
| Fixed cases ≥ <n> | Cases that fail on the control run and pass on this run | fixedCases | 
| Not in both runs ≤ <n>% | The share of cases not judged on both runs | unpairedCaseRate | 
| No score regressions | On every case that both runs scored, no evaluator scores worse than on the control run | regressedScores, which takes no bound | 

The last five rows need a control run. Values compared with the control run are computed over the cases that both runs have. When no run check limits `Not scored`, at most 5% of cases can be unscored. The rule summary in the web UI leaves this default out, and `experiments get <experiment name> <runId>` lists it.

Evaluators you declare on the run but do not name in a case check are tracked: Their scores appear on the run page and never decide a case. A case that lacks a score from a check's evaluator is `Not scored`. The pass rate is the share of all the run's cases that passed, so unscored cases, agent errors, and timeouts lower it. With no case checks, every case the agent completed passes, so the run checks alone decide.

In the web UI, the rule editor opens from `Edit rule` or `Add a rule` on the `Run from your code` panel, and from `Start run`. It sets fixed limits with `No comparison`, or the single check `No score regressions` with a control run. To combine a comparison with fixed limits or an allowed drop, pass a rule file with `--rule`. The web UI saves a rule only when a run uses it, so to keep an edited rule, choose `Get rule.json for your pipeline` and then `Download rule.json`.

The following rule file needs a control run, because of `regressedCases`:

```json
{
  "name": "release-gates",
  "caseCriteria": [
    {"evaluator": {"evaluatorId": "Builtin.Correctness", "threshold": {"minScore": 0.8}}},
    {"evaluator": {"evaluatorId": "Builtin.GoalSuccessRate", "threshold": {"passLabels": ["Yes"]}}}
  ],
  "gates": [
    {"metric": {"passRate": {}}, "bound": {"min": 0.95}},
    {"metric": {"notScoredRate": {}}, "bound": {"max": 0.02}},
    {"metric": {"evaluatorAverage": {"evaluatorId": "Builtin.Helpfulness"}}, "bound": {"min": 0.7}},
    {"metric": {"regressedCases": {}}, "bound": {"max": 0}}
  ]
}
```

A control-relative bound is `vsControl` with `minDelta` and `mode`. `{"vsControl": {"minDelta": -0.02, "mode": "ABSOLUTE"}}` allows the value to be at most 0.02 worse than the control run's value, `0` allows no drop, and a positive value requires a gain. The change is signed so that a positive change is better for every metric. With `"mode": "RATIO"`, `minDelta` is a share of the control run's value, so `0.10` is 10%.

**Choose a control run**

A control run is the run you compare with. It must test the same dataset version with the same evaluators, and CloudWatch judges both runs under this run's case checks, so change only one thing in the agent between them. Choose it in `Compare with`, or with `--control` from your code:
+ `Last passing run` (`--control latest-passed`) – The newest earlier run that passed. If none matches, the run does not start and the command exits 3, so after a new dataset version or an evaluator change, make one passing run with `No comparison` first.
+ `A specific run…` (`--control <runId>`) – Any completed run that is not a control run.
+ `Last passing run on <endpoint>` and `Another endpoint` – For a run on Omni (see Run on Omni). The live control run of `Another endpoint` has no verdict and cannot be the baseline.
+ `No comparison` – Fixed limits only.

CloudWatch pairs the two runs by case ID. A **regressed case** passed on the control run and fails on this run, and a **fixed case** did the opposite. `Not in both runs` is the share of cases that are **not compared**, because either run did not judge them as passed or failed or only one run has them.

**Important**  
Judge models score the same answer differently on each run, so a comparison that allows no drop, such as `No score regressions`, can fail an agent as good as its control run. In the rule file, allow a small drop with a negative `minDelta` on a `vsControl` check, and keep a `passRate` floor, because small drops against the last passing run add up over many runs.

**Read the result**

The run page shows the verdict as the state beside the run's number in its header, such as `Passed` or `Failed`, and the rule as a summary line under the header. Hover over the summary to read the whole rule. The run page does not list the run checks one by one. To see every check, with the one that decided the verdict marked, run `experiments get <experiment name> <runId>`. Every check is evaluated, even after one has failed.

![The run page for a failed run, showing the run's state in its header, the experiment, rule summary, dataset and run ID, and the test cases table with counts of passed and failed cases and each case's result and scores.](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/images/omni-experiment-run-verdict.png)


When the run has a control run, choose `Compare <run> with <control>` in the run page's header to see both runs side by side: each run's verdict and rule, its pass rate with the change in points, its usage, and each case in both runs. For how `Estimated cost` is calculated, see [Agent cost](omni-agent-cost.md).

![The comparison of a failed pipeline run with its control run, showing each run's verdict and rule, pass rate and its change in points, tokens, estimated cost, latency and dataset side by side, and, under the Cases (24) heading, a filter for the one regressed case.](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/images/omni-experiment-run-compared-with.png)


Check the `Regressed` filter as well as the change in points, because a version can raise the pass rate while failing cases that passed on the control run. When the rule is `No score regressions`, the `Regressed` filter instead keeps the cases that an evaluator scored worse than on the control run.

In the run page's `Test cases` table, filter the cases by result, such as `Failed` or, against a control run, `Regressed`. Open the trace behind a failed or regressed case to see what the agent did, or select the case and choose `Compare` to open its trace beside the same case in the previous run, the baseline run, or a run you choose. See [Agent traces](omni-agent-traces.md). Keep a regressed case in the dataset after you fix it, so that later versions are measured against it (see [Datasets](omni-agents-datasets.md)).

You can also ask Omni in the Omni web UI chat about your experiments (see [Ask the Omni agent](omni-ask-the-omni-agent.md)). For example:
+ "Why did the latest run of shopping-assistant-release-gate fail?"
+ "How has the pass rate of shopping-assistant-release-gate changed over its last five runs?"
+ "Which runs tested commit 3f2a9c1, and did they pass?"

A run can also end as `Did not finish`, and the pipeline step exits 2. A run with a rule then has the verdict `Did not finish`. A completed run whose live control run did not finish gets the same verdict and exit code (`CONTROL_DID_NOT_FINISH`).

`Stop run` on the run page, or `experiments stop`, ends the run as `Did not finish` and keeps the cases it already reported. `Stop run` also ends a run that your code reports with the Python API. The cases your code has not reported count as `Not run`.

Every verdict carries a reason code. The command `experiments get <experiment name> <runId>` prints the reason as a sentence on its first line, such as `FAILED: pass rate 67% (required 90%)`. The code is in the run's details from the API and from the same command with `--output json`:


| Reason code | Meaning | 
| --- | --- | 
| PASSED | Every check held | 
| PASS\_RATE\_BELOW\_MIN | The pass rate is below a check's minimum | 
| NOT\_SCORED\_RATE\_ABOVE\_MAX | The share of unscored cases is above a check's maximum | 
| AVERAGE\_BELOW\_MIN | An evaluator's average is below a check's minimum | 
| AVERAGE\_ABOVE\_MAX | An evaluator's average is above a check's maximum, for an evaluator where a lower score is better | 
| BELOW\_CONTROL | A value compared with the control run fell short | 
| REGRESSED\_CASES\_ABOVE\_MAX | More cases regressed than the check allows | 
| FIXED\_CASES\_BELOW\_MIN | Fewer cases were fixed than the check requires | 
| UNPAIRED\_CASE\_RATE\_ABOVE\_MAX | The share of cases not in both runs is above the check's maximum | 
| SCORE\_REGRESSED | An evaluator scored a case worse than on the control run (No score regressions) | 
| CONTROL\_DID\_NOT\_FINISH | The control run did not finish, so there was nothing to compare | 
| STOPPED | The run was stopped before it finished | 
| RUNNER\_FAILED | The run on Omni failed | 
| RESULTS\_WRITE\_DENIED, RESULTS\_WRITE\_FAILED | The run records could not be written to the results log group. The API returns this code, and no run record is written | 
| INTERNAL\_ERROR | CloudWatch could not finish the run | 

A run that is rejected when it starts, for example because no control run can be found or a run on Omni names a draft dataset version, has no verdict: The command reports the reason and exits 3.

**Compare versions by hand**

For an exploratory run, pass `--evaluators` without `--rule` to `experiments run`, or choose `Without verdict` when you start a run on Omni. A run without a rule still compares with its control run, and the runs table shows it as `Test run, no verdict`. A run with neither a rule nor a control run shows as `Completed`. The runs table also shows each run's `Tokens`, `Estimated cost`, and `Avg latency`. Select two completed runs and choose `Compare` to see them side by side, and choose `Set as baseline` on the run you want later runs measured against.

![The Runs table on an experiment page, listing pipeline runs newest first with each run's verdict, rule, the run it was compared with, and its pass rate with the change from that run, with two runs selected for comparison.](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/images/omni-experiment-runs-table.png)


**Share an experiment or a run**

`Copy link` on an experiment page or a run page copies a link to it. The link names a Region but no space: Anyone who opens it signs in, keeps their own space, and reads in that Region.