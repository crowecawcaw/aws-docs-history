

# Custom evaluation results

You can show your own evaluation results in Omni: results from your own evaluation code, third-party evaluation tools, or human reviewers. Write each result to CloudWatch Logs as an OpenTelemetry `gen_ai.evaluation.result` event. Omni shows the result in the evaluation dashboard, in trace details, and in session details, next to the results from Amazon Bedrock AgentCore Evaluations.

There is no separate API. You write results with the CloudWatch Logs `PutLogEvents` action or the CloudWatch Logs OpenTelemetry Protocol (OTLP) endpoint. In the IDE extension's local mode, your tool appends results to a file in your project instead, and nothing leaves your machine. See [Results in local mode](#omni-agents-byo-eval-local-mode).

## How it works
<a name="omni-agents-byo-eval-how-it-works"></a>

1. Your evaluator scores an agent session, trace, or span.

1. Your code sends one log event for each result to a CloudWatch Logs log group in the same account and Region as the agent's traces.

1. Omni reads the result, links it to the session, trace, or span from the IDs in the record, and shows it in the evaluation dashboard, trace details, and session details.

## Prerequisites
<a name="omni-agents-byo-eval-prerequisites"></a>
+ **Agent traces in CloudWatch.** Omni links each result to the traces your agent sends. See [Send AI agent telemetry](omni-send-ai-agent-telemetry.md).
+ **A log group.** Use any log group except those under `/aws/bedrock-agentcore/evaluations/`, which Amazon Bedrock AgentCore Evaluations uses. You can write results to the same log group as your traces. The log group must be one that your Dataset integration forwards to Omni. By default, that is every log group except log groups in the Delivery log class. See [Forwarding to the Dataset](omni-send-telemetry.md#omni-send-telemetry-forwarding-to-the-dataset).
+ **Permissions.** The identity that writes results needs `logs:CreateLogStream` and `logs:PutLogEvents` on the log group.

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Action": ["logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:REGION:ACCOUNT_ID:log-group:LOG_GROUP_NAME:*"
    }]
  }
  ```

## Record format
<a name="omni-agents-byo-eval-record-format"></a>

Each result is one JSON log event. Set the CloudWatch Logs event timestamp and `timeUnixNano` to the time the evaluation ran, not the time of the trace. CloudWatch Logs rejects events that are more than 14 days old.

The following table lists the required fields.


| Field | Value | Description | 
| --- | --- | --- | 
| name | gen\_ai.evaluation.result | Identifies the record as an evaluation result. | 
| timeUnixNano | Nanoseconds since the Unix epoch | The time the evaluation ran. | 
| severityNumber | 9 or 17 | 9 for a result. 17 for an evaluation that failed. | 
| resource.attributes.service.name | String | The evaluated agent. Use the same name as in its traces. | 
| attributes.gen\_ai.evaluation.name | String | The name of your evaluator. Do not start it with Builtin. or ThirdParty.. A name that is empty or only spaces counts as missing. | 
| attributes.session.id | String | The evaluated session. | 
| attributes.gen\_ai.evaluation.score.value or attributes.gen\_ai.evaluation.score.label | Number or string | The score, the label, or both. For an evaluation that failed, set attributes.error.type instead. | 

The IDs that you set decide where the result appears, as the following table shows.


| Result for | Set | 
| --- | --- | 
| A session | attributes.session.id | 
| A trace | traceId (32 hexadecimal characters) and attributes.session.id | 
| A span | traceId, spanId (16 hexadecimal characters), and attributes.session.id | 

The following table lists the optional fields.


| Field | Value | Default | Effect in Omni | 
| --- | --- | --- | --- | 
| attributes.gen\_ai.evaluation.explanation | String | None | Shown in the result details. Keep it under 10 KB. | 
| attributes.error.type, attributes.error.message | String | None | Shown as the reason that a failed evaluation has no score. | 
| resource.attributes.deployment.environment.name | String | None | Environment filter. | 
| attributes.aws.evaluation.score.min, attributes.aws.evaluation.score.max | Number | 0, 1 | Score bins, sliders, and chart axes use your range. | 
| attributes.aws.evaluation.score.direction | maximize, minimize | maximize | Which scores show as good, and which evaluators rank as the worst. | 
| attributes.aws.evaluation.score.rating\_scale | NUMERICAL, CATEGORICAL | NUMERICAL when a score value is set | A score distribution, or a count for each label. | 
| attributes.aws.evaluation.level | SESSION, TRACE, SPAN | From the IDs you set | Where the result appears. | 
| attributes.aws.evaluation.type | llm\_judge, deterministic, human | llm\_judge | Shown as the evaluator type in the evaluator details. | 

The score labels `pass` and `fail` give the evaluator a pass rate. Most optional fields are the same for every result of an evaluator, so set them once in your code's configuration. Use the same range and direction for every result of one evaluator. Omni does not reconcile results that state different ones.

Omni colors a score as good or bad by where it falls in the range. A score outside the range, such as 1.7 on the default 0–1 range, shows without a color and does not count toward the evaluator's good or bad results. If `aws.evaluation.score.min` is not less than `aws.evaluation.score.max`, or the direction is not one of the listed values, Omni uses the defaults. Labels, including `pass` and `fail`, show without a color, as they do for Amazon Bedrock AgentCore Evaluations results.

Write `score.value` as a number. A number written as text, such as `"0.9"`, is read as that number. Any other text, or a `true` or `false` value, cannot be shown as a score; Omni leaves the result out and counts it in a note that some results are not shown.

**Note**  
Do not write the `aws.bedrock_agentcore.evaluator.arn`, `aws.bedrock_agentcore.online_evaluation_config.arn`, or `aws.bedrock_agentcore.evaluation_job.arn` attributes, and do not start the evaluator name with `Builtin.` or `ThirdParty.`. Omni treats a record that has any of these as an Amazon Bedrock AgentCore Evaluations result, not as a custom result.

The following JSON example is a trace evaluation result on a 1–5 scale:

```json
{
  "name": "gen_ai.evaluation.result",
  "timeUnixNano": 1790700000000000000,
  "severityNumber": 9,
  "traceId": "6ab2b71638b4da900f121a254be922d6",
  "resource": { "attributes": {
    "service.name": "support-agent",
    "deployment.environment.name": "prod"
  }},
  "attributes": {
    "session.id": "sess-8f2c",
    "gen_ai.evaluation.name": "RefundPolicyCompliance",
    "gen_ai.evaluation.score.value": 4,
    "gen_ai.evaluation.score.label": "pass",
    "gen_ai.evaluation.explanation": "The agent quoted the 30-day window but omitted the restocking fee.",
    "aws.evaluation.score.min": 1,
    "aws.evaluation.score.max": 5,
    "aws.evaluation.score.direction": "maximize",
    "aws.evaluation.type": "llm_judge"
  }
}
```

The following JSON example is a session evaluation result from a human reviewer:

```json
{
  "name": "gen_ai.evaluation.result",
  "timeUnixNano": 1790703600000000000,
  "severityNumber": 9,
  "resource": { "attributes": { "service.name": "support-agent" }},
  "attributes": {
    "session.id": "sess-8f2c",
    "gen_ai.evaluation.name": "ReviewerVerdict",
    "gen_ai.evaluation.score.label": "fail",
    "gen_ai.evaluation.explanation": "The customer had to ask twice for the refund status.",
    "aws.evaluation.score.rating_scale": "CATEGORICAL",
    "aws.evaluation.type": "human"
  }
}
```

## Write results
<a name="omni-agents-byo-eval-write-results"></a>

The following Python example writes one trace evaluation result with the AWS SDK for Python (Boto3):

```python
import json, time, boto3

logs = boto3.client("logs")
LOG_GROUP, LOG_STREAM = "my-eval-results", "deepeval-run-42"

try:
    logs.create_log_stream(logGroupName=LOG_GROUP, logStreamName=LOG_STREAM)
except logs.exceptions.ResourceAlreadyExistsException:
    pass  # The stream exists from an earlier run.

def write_result(service, session_id, trace_id, name, score, explanation):
    now_ns = time.time_ns()
    record = {
        "name": "gen_ai.evaluation.result",
        "timeUnixNano": now_ns,
        "severityNumber": 9,
        "traceId": trace_id,
        "resource": {"attributes": {"service.name": service}},
        "attributes": {
            "session.id": session_id,
            "gen_ai.evaluation.name": name,
            "gen_ai.evaluation.score.value": score,
            "gen_ai.evaluation.explanation": explanation,
        },
    }
    logs.put_log_events(
        logGroupName=LOG_GROUP,
        logStreamName=LOG_STREAM,
        logEvents=[{"timestamp": now_ns // 1_000_000, "message": json.dumps(record)}],
    )

write_result("support-agent", "sess-8f2c", "6ab2b71638b4da900f121a254be922d6",
             "RefundPolicyCompliance", 0.75, "The agent quoted the refund window correctly.")
```

Boto3 retries throttled calls automatically. Other errors, such as a log group that does not exist, raise `botocore.exceptions.ClientError`.

If your evaluation harness uses an OpenTelemetry SDK, emit the event with the logs API and export it to the CloudWatch Logs OTLP endpoint. To add the optional `aws.evaluation.*` fields without changing your evaluation tool, set them in a log record processor, or in an OpenTelemetry Collector `transform` processor.

The OpenTelemetry GenAI semantic conventions include reference examples that show how to emit `gen_ai.evaluation.result` events from [Azure AI Evaluation](https://github.com/open-telemetry/semantic-conventions-genai/tree/main/reference/scenarios/azure-ai-evaluation), [DeepEval](https://github.com/open-telemetry/semantic-conventions-genai/tree/main/reference/scenarios/deepeval), and [DSPy](https://github.com/open-telemetry/semantic-conventions-genai/tree/main/reference/scenarios/dspy) results. The examples are on the GitHub website.

## Results in local mode
<a name="omni-agents-byo-eval-local-mode"></a>

In local mode, the IDE extension reads the traces and results on your machine, and nothing leaves it. See [Develop with the IDE extension](omni-develop-with-the-ide-extension.md). To show your own results there, your evaluation tool appends them to `{{workspace}}/.omni/evaluation-results.jsonl`. The extension only reads this file, so your tool owns it. It needs no credentials, no log group, and the extension does not need to be open when it writes.

The file is UTF-8 JSON Lines: one result for each line, appended. A line is either one OpenTelemetry Protocol (OTLP) JSON logs batch (`{"resourceLogs":[…]}`) or one flat record, whose keys are the attribute names without the `attributes.` prefix, as the following table shows. A resource attribute such as `service.name` is a flat key too.


| Key | Required | Description | 
| --- | --- | --- | 
| gen\_ai.evaluation.name | Yes | The name of your evaluator. | 
| timestamp | Yes | The time the evaluation ran, as ISO 8601 text or milliseconds since the Unix epoch. | 
| trace\_id, span\_id, or session.id | One of them | What the result scores. The level follows from the IDs you set, as in the cloud records. traceId and spanId are read too. | 
| gen\_ai.evaluation.score.value or gen\_ai.evaluation.score.label | One of them | The score, the label, or both. | 
| gen\_ai.evaluation.explanation, service.name, error.type, error.message, and the aws.evaluation.\* keys | No | The same meaning as in the cloud records. | 

The following command appends one trace evaluation result:

```bash
echo '{"gen_ai.evaluation.name":"Faithfulness","timestamp":"2026-11-12T18:04:05Z","trace_id":"6914f0c2a1b2c3d4e5f60718293a4b5c","gen_ai.evaluation.score.value":0.82,"gen_ai.evaluation.explanation":"2 unsupported claims"}' >> .omni/evaluation-results.jsonl
```

A malformed line, or one with no evaluator name or no usable time, is skipped; the other lines still read. A line whose `score.value` cannot be read as a number is left out and counted in the same note that the Omni web UI shows. Scoring the same subject again with the same evaluator adds a new run, and the earlier result is kept.

If your evaluation harness exports over OTLP instead, point it at the local collector that the extension runs. The collector writes those results to `.omni/logs.jsonl`, and the extension reads them the same way.

Local results appear in the extension's evaluation dashboard, trace details, and session details, as cloud results do. With a relative time range such as `Past 3 hours`, a result written after the page loaded appears when you choose **Refresh**.

## View your results
<a name="omni-agents-byo-eval-view-results"></a>
+ **Evaluation dashboard** — your evaluator appears in the evaluator filter and in the trend charts, on its own scale. A **Custom** badge marks it, and the **Producer** filter shows only custom or only Amazon Bedrock AgentCore Evaluations results.
+ **Trace details** — trace and span results appear on the matching trace or span, with a **Custom** badge.
+ **Session details** — session results appear on the session. For an evaluator that scores with labels only, the session shows how many times each label was given, for example `positive 4 · neutral 3`.

When an evaluator scores the same trace, span, or session more than once, every run is kept. The evaluation dashboard counts every run. Trace details and session details show the newest result, with the earlier runs listed under it.

A result can arrive hours or days after its trace. Omni links a result to its trace for up to 7 days after the trace.

## Troubleshooting
<a name="omni-agents-byo-eval-troubleshooting"></a>


| Symptom | Cause | Fix | 
| --- | --- | --- | 
| The result does not appear. | name or gen\_ai.evaluation.name is missing, or the event timestamp is outside the time range you view. | Set both fields. Set the event timestamp to the time the evaluation ran. | 
| Omni shows that some results are not shown. | Omni found the result but cannot show it, for example because score.value is text that is not a number, or is true or false. | Write score.value as a number. Put text in score.label. | 
| The result appears on the session, not on the trace. | traceId is missing or is not 32 hexadecimal characters. | Set traceId to the ID of the trace. | 
| Scores look inverted, or show without a color. | The scale is not 0–1, a lower score is better, or the score is outside the range you set. | Set aws.evaluation.score.min, aws.evaluation.score.max, and aws.evaluation.score.direction. | 

## OpenTelemetry alignment
<a name="omni-agents-byo-eval-opentelemetry"></a>

The record is the standard OpenTelemetry `gen_ai.evaluation.result` event. The `aws.evaluation.*` attributes carry information that OpenTelemetry does not define. When OpenTelemetry adds an equivalent attribute, Omni reads it first and continues to read the `aws.evaluation.*` attribute, so results that you already wrote continue to work.