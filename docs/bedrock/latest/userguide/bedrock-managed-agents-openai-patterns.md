

# Common patterns

## Run an agent on a schedule
<a name="bedrock-managed-agents-openai-patterns-run-an-agent-on-a-schedule"></a>

Amazon EventBridge Scheduler can't call the API directly, because Scheduler has no target for this API. Have a schedule invoke an AWS Lambda function that creates the session, as its own role, with the scheduled task as its first input. The function's role needs the BMA actions and `iam:PassRole` on the session role.

Creating a session isn't idempotent, so turn off retries on both the schedule and the function. A retry would start a second run. See the [scheduled-agent example](bedrock-managed-agents-openai-examples.md).

## Score a session with AgentCore Evaluations
<a name="bedrock-managed-agents-openai-patterns-score-a-session-with-agentcore-evaluations"></a>

Amazon Bedrock AgentCore Evaluations can judge an agent's work. It assesses whether the agent reached the user's goal, how helpful its replies were, and whether it chose the right tools in the right order. The evaluation example reads a completed session's items, converts them to OpenTelemetry spans, and sends them to the Evaluate API. Nothing needs to be deployed.