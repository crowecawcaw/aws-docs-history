

# Reference examples

The examples that you downloaded in [Set up permissions and prerequisites](bedrock-managed-agents-openai-prerequisites.md) (`bedrock-managed-agents-examples.zip`) show common tasks you can give an agent.

**Important**  
Run the examples in a development account. Some create IAM roles, AgentCore Runtimes, and data stores. Some create networking resources, such as a NAT gateway, that are billed by the hour until you delete them.

Each example's `run.py` runs its task, checks the result against known answers, and lists which checks passed and failed. A failed check doesn't always mean something is broken. Review the session items to determine whether the agent used a different valid approach. When a run fails, its session is kept so you can read its items and see what the agent did. For details on each example, see its README.

The following table lists the examples and the environment each one needs.


| Example | What it shows | Environment | 
| --- | --- | --- | 
| first-session | A question and a follow-up that depends on the first answer, then the session and item APIs with paging | None | 
| structured-output | Invoice fields extracted from text in three languages, as JSON that matches a schema | None | 
| images | A shipping label read from a photo, sent inline and from S3 | None | 
| streaming | A reply printed as it streams, then a long turn cancelled and the session reused | None | 
| web-search | A question answered with the managed Web Search Tool behind an AgentCore Gateway | None | 
| scheduled-agent | An EventBridge Scheduler schedule runs a Lambda function that creates a session | None | 
| coding-agent | An agent on your machine fixes a failing test, then checks an invoice with a skill | Self-hosted | 
| warehouse-mcp | An MCP server you run, started over STDIO in the session's environment | Self-hosted | 
| agentcore-runtime | Commands run in your AgentCore Runtime, with skills from its image and a workspace that lasts across turns | AgentCore Runtime | 
| incident-investigation | An on-call agent finds an outage's cause in two hours of logs, writes the postmortem, and answers follow-ups | AgentCore Runtime | 
| contract-review | A coordinator agent hands eight vendor contracts to subagents that record terms and check them against a playbook | AgentCore Runtime | 
| github-repo-agent | An agent clones a private GitHub repository, pushes a branch, and opens a pull request with one-hour tokens from your GitHub App | AgentCore Runtime | 
| s3-files | Notes and skills kept in S3 and mounted with Amazon S3 Files, so they outlast sessions and change without a new image | AgentCore Runtime | 
| evaluation | A completed session scored with Amazon Bedrock AgentCore Evaluations | Any | 

## Before you start
<a name="bedrock-managed-agents-openai-examples-before-you-start"></a>

Complete Set up permissions and prerequisites, including `common/setup-account.sh`, then set up your shell. Replace `{{<a profile for a role with the caller policy>}}` with your own profile name:

```bash
export AWS_PROFILE={{<a profile for a role with the caller policy>}}   # for run.py; use your deployment profile for setup.sh
export AWS_REGION=us-west-2
export BMA_ENDPOINT_URL=https://bedrock.us-west-2.amazonaws.com/openai/v1
```
+ The self-hosted and AgentCore Runtime examples use the `CODEX` and `CODEX_ARM64` variables that you set in Set up permissions and prerequisites.
+ Use two profiles. Run `setup.sh` with your deployment profile, because it creates AWS resources. Run `run.py` with a profile for a role that has the caller policy.

The examples share these files in `common/`:
+ `bma.py`: a small Python client that signs requests to BMA.
+ `setup-account.sh`: the account setup script from Set up permissions and prerequisites.
+ The Dockerfile and build script for the AgentCore Runtime image that every Runtime example uses.

An example that needs AWS resources includes a `template.yaml`. Most provide a `setup.sh` that deploys it as a CloudFormation stack named `bma-<example>`; two examples deploy the template with `aws cloudformation deploy` instead of a `setup.sh`. To use a different model, pass `--model` to any `run.py`.

## Run an example
<a name="bedrock-managed-agents-openai-examples-run-an-example"></a>

Run each example from the examples directory. Use your deployment profile for `setup.sh` and your caller profile for `run.py`, and return to the examples directory before you start the next one:

```bash
cd first-session
AWS_PROFILE={{<caller profile>}} python3 run.py
cd ..

cd incident-investigation
AWS_PROFILE={{<deployment profile>}} ./setup.sh "$CODEX_ARM64"
AWS_PROFILE={{<caller profile>}} python3 run.py
cd ..
```

Examples that don't deploy a CloudFormation stack run in under a minute. Examples that deploy one take longer the first time. The ones with an AgentCore Runtime can take from a few minutes to half an hour. Most of that time builds the image, and for s3-files it also sets up S3 Files.

## Clean up the examples
<a name="bedrock-managed-agents-openai-examples-clean-up-the-examples"></a>

Each example's README has its own steps. Delete `bma-examples-image` last, because every Runtime uses an image from its repository. For more information, see [Clean up resources](bedrock-managed-agents-openai-cleanup.md).

**Important**  
The s3-files example creates a NAT gateway, which is billed by the hour.