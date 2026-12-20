

This service is in preview release and is subject to change.

# Setting up AWS Greenlight for Agents

Complete these steps once on each computer. Then follow [Add your first policies to an AI agent](getting-started.md) to add policies to your agent.

 **Time to complete:** About 5 minutes, plus a few minutes while Rust builds the Dogwood CLI. The help desk sample adds about 7 minutes, plus up to 15 minutes the first time.

**Topics**
+ [Prerequisites](#setting-up-prerequisites)
+ [Step 1: Install Rust and the Dogwood CLI](#setting-up-dogwood)
+ [Step 2: Install AWS Greenlight](#setting-up-install)
+ [Step 3: Set up your coding agent](#setting-up-coding-agent)
+ [Step 4: Check the install](#setting-up-check)
+ [Step 5: Get your agent ready](#setting-up-agent)
+ [Step 6: Give your AWS profile permissions](#setting-up-permissions)
+ [What AWS Greenlight creates for you](#setting-up-resources)

## Prerequisites
<a name="setting-up-prerequisites"></a>

You need the following before you start.
+ A Mac or a Linux computer. Windows isn’t supported. On a Mac, install Apple’s command line tools with `xcode-select --install`. On Linux, install gcc, unzip, tar, and curl.
+ A coding agent, such as the Kiro CLI, Claude Code, or Codex. AWS Greenlight runs on your coding agent’s model. We recommend using Claude Opus 5.5, OpenAI GPT-6.1 Sol, Claude Sonnet 5.5, or OpenAI GPT-6.1 Terra.
+ An AWS account, and an AWS CLI profile for it. If you don’t have the AWS CLI yet, the installer in Step 2 installs it, and Step 4 checks the profile.
+ One of the following AWS Regions: US East (N. Virginia) `us-east-1`, US East (Ohio) `us-east-2`, US West (Oregon) `us-west-2`, Europe (Frankfurt) `eu-central-1`, Europe (Ireland) `eu-west-1`, Europe (Stockholm) `eu-north-1`, or Asia Pacific (Sydney) `ap-southeast-2`.
+ Permission to attach an AWS Identity and Access Management (IAM) policy to the IAM user or role that your profile signs in as.
+ Your agent, behind an AgentCore gateway or in a Strands Box, as described in [Step 5: Get your agent ready](#setting-up-agent). If you don’t have one, you can try the help desk sample, which sets up a gateway for you.

**Note**  
Your coding agent sends what it reads to its AI model provider. That includes your agent’s recorded tool calls, and values such as email addresses and card numbers in them. Before you use real customer data, read [Data handling](data-handling.md).

## Step 1: Install Rust and the Dogwood CLI
<a name="setting-up-dogwood"></a>

With the Dogwood CLI, AWS Greenlight checks each policy against your agent’s schema and explains it in plain language. You build version 1.1.0 from source with Rust.

To install Rust and the Dogwood CLI, complete the following steps:

1. If you don’t have Rust, install it with rustup from the [rustup website](https://rustup.rs).

   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   ```

1. Install Rust 1.97.1. AWS Greenlight supports the Dogwood CLI built with this toolchain.

   ```bash
   rustup toolchain install 1.97.1
   ```

1. Build the Dogwood CLI and install it in `~/policy-builder-deps`. Building takes a few minutes.

   ```bash
   cargo +1.97.1 install --locked --root ~/policy-builder-deps dogwood-cli@1.1.0
   ```

   If your `cargo` isn’t rustup’s, such as one from a Linux distribution or Homebrew, leave out `+1.97.1`. To replace a Dogwood CLI that’s already in `~/policy-builder-deps/bin`, add `--force`.

## Step 2: Install AWS Greenlight
<a name="setting-up-install"></a>

To install AWS Greenlight,

1. Open a command terminal and run the following command:

   ```bash
   curl -fsSL https://downloads.aws.com/aws-greenlight/plugins/LTS/latest/install.sh | bash
   ```

1. Review the plan that the installer displays, and then press Return to continue.

1. When the installer finishes, review its last lines. If they show a line to add to your shell’s startup file, add it, and then open a new terminal window.

**Note**  
AWS Greenlight for Agents is AWS Content under the [AWS Intellectual Property License](https://aws.amazon.com/legal/aws-ip-license-terms/). The `LICENSE` file in each download has the license text, and `THIRD-PARTY-NOTICES.md` lists the third-party software that it uses.

The installer doesn’t need sudo, and it waits for you to press Return before it makes any changes. When you continue, the installer does the following:
+ Downloads AWS Greenlight, checks it against the SHA-256 checksum published with the release, and unzips it to `~/aws-greenlight-for-agents`.
+ Installs the tools that AWS Greenlight needs, if they’re missing: uv and the AWS CLI. It checks each download against a pinned SHA-256 checksum. The installer doesn’t install Rust or build anything.
+ Checks for the Dogwood CLI 1.1.0 in `~/policy-builder-deps/bin`, and links it into `~/.local/bin` so that you can run `dogwood` without its full path. If it’s missing, the installer lists it as `[you install]` in the plan and prints the commands from Step 1 when it finishes. After you run them, run the installer again to add the link. AWS Greenlight finds the Dogwood CLI in `~/policy-builder-deps/bin` without the link.
+ Checks whether `~/.local/bin` is on your `PATH`. It never changes your shell’s startup files. If the folder isn’t on your `PATH`, its last lines show the line to add, `export PATH="$HOME/.local/bin:$PATH"`, and the file to add it to, such as `~/.zshrc`.
+ Asks about each coding agent that it finds, and installs AWS Greenlight in each one that you choose.

The installer never changes your AWS configuration or credentials, and it passes none of your `AWS_*` variables to the tools that it downloads.

## Step 3: Set up your coding agent
<a name="setting-up-coding-agent"></a>

 **Kiro** – Start Kiro with `kiro-cli chat`. If you’ve set Kiro to use its v2 engine, start it with `kiro-cli chat --v3` instead, because only v3 loads AWS Greenlight. Kiro asks before it runs each command. Don’t start Kiro with `--trust-all-tools` or run `/tools trust-all`, because then it runs AWS Greenlight’s approve and apply commands without asking. To always be asked before those commands, add the following to `~/.kiro/settings/permissions.yaml`.

```yaml
rules:
  - capability: shell
    match:
      - "*scripts/run project.approval approve*"
      - "*scripts/run agentcore.deploy apply*"
      - "*scripts/run strands_box.deploy apply*"
      - "*scripts/run sample.new_agent deploy*"
    effect: ask
```

If you use a custom Kiro agent, turn on installed powers for it. AWS Greenlight installs in Kiro as a power, and a custom agent loads installed powers only when its configuration sets `includePowers` to `true`. Add this field to your agent’s configuration file, `~/.kiro/agents/your-agent.json` for a global agent or `.kiro/agents/your-agent.json` in the project.

```json
{
  "name": "your-agent",
  "includePowers": true
}
```

For more information about custom agent configuration, see [Agent configuration reference](https://kiro.dev/docs/custom-agents/configuration-reference/) on the Kiro website.

 **Claude Code** – You don’t need to change any settings. Start a new `claude` session. Claude Code asks before it runs each AWS Greenlight script. Approve it, and choose not to be asked again for that command. Claude Code still asks before each command that approves a policy set or changes what’s enforced on your agent. Allow it only if that’s what you chose. Don’t run AWS Greenlight in `dontAsk` or `bypassPermissions` mode.

 **Codex** – By default, Codex blocks network access and only lets commands write inside your project. AWS Greenlight needs to call AWS and to write to uv’s cache. To allow this, add the following lines at the top of `~/.codex/config.toml`, before any line that begins with `[`.

```toml
sandbox_mode = "workspace-write"

[sandbox_workspace_write]
network_access = true
writable_roots = ["~/.cache/uv", "~/.aws/login"]
```

These settings apply to every command in the session, not only the ones that AWS Greenlight runs. They let commands reach the network and replace your cached `aws login` credentials. Don’t list `~/.aws` instead, which would also let commands rewrite your AWS configuration. Only use these settings in a session that you trust with your AWS profile.

With these settings, Codex runs commands without asking, including the ones that approve your policies and turn them on. To be asked first, add the following to `~/.codex/rules/default.rules`. Don’t start Codex with `--yolo` or `--approve-for-me`.

```python
prefix_rule(
    pattern = ["sh", "scripts/run", "project.approval", "approve"],
    decision = "prompt",
    justification = "AWS Greenlight approves a policy set",
)
prefix_rule(
    pattern = ["sh", "scripts/run", ["agentcore.deploy", "strands_box.deploy"], "apply"],
    decision = "prompt",
    justification = "AWS Greenlight changes what is enforced on your target",
)
prefix_rule(
    pattern = ["sh", "scripts/run", "sample.new_agent", "deploy"],
    decision = "prompt",
    justification = "AWS Greenlight deploys a sample's stack",
)
```

Then start a new Codex session.

## Step 4: Check the install
<a name="setting-up-check"></a>

To check the installation, run the following commands:

1. Check the Dogwood CLI. The command shows `dogwood 1.1.0`.

   ```bash
   ~/policy-builder-deps/bin/dogwood --version
   ```

   If the installer linked `dogwood` into `~/.local/bin`, `dogwood --version` works too when `~/.local/bin` is on your `PATH`.

1. Check your AWS profile. The command shows your account ID.

   ```bash
   aws sts get-caller-identity --profile your-profile
   ```

1. Check your coding agent. The installer’s last lines list each coding agent that it installed AWS Greenlight in. To check later, run `claude plugin list` in Claude Code or `codex plugin list` in Codex, and look for `greenlight-for-agents@aws-greenlight`. In Kiro, run `ls ~/.kiro/powers/installed/greenlight-for-agents`.

## Step 5: Get your agent ready
<a name="setting-up-agent"></a>

AWS Greenlight governs an agent behind an AgentCore gateway or in a Strands Box. Set up yours as described in one of the following sections. If you don’t have an agent, use the help desk sample.

### Behind an AgentCore gateway
<a name="setting-up-gateway"></a>

The gateway must be in the same Region, and set up as follows:
+ A policy engine is attached to the gateway.
+ The gateway sends its application logs to Amazon CloudWatch Logs.
+ Your agent sends the `x-amzn-bedrock-agentcore-policy-session-id` header with every call to the gateway. Use a new ID for each task, such as a UUID.

If your gateway has no recorded calls, you can still start. AWS Greenlight can write policies from the rules that you give it.

### With the help desk sample
<a name="setting-up-sample"></a>

The help desk sample’s setup script creates a sample gateway in a test account. The gateway has nine help desk tools, a policy engine, and a week of recorded tool calls, and the sample includes two help desk procedures and a one-page quick reference. Setup creates IAM roles, an AWS Lambda function, and the gateway, so it needs an administrator role. Use a test account. Setup takes about 7 minutes, plus up to 15 minutes the first time while the gateway’s log delivery starts.

To set up the help desk sample:

1. Download and unzip the sample folder from the toolkit zip, `aws-greenlight-toolkit.zip`. These commands unzip only the sample folder, so they don’t overwrite your installed `~/aws-greenlight-for-agents`.

   ```bash
   cd ~
   curl -fsSLO https://downloads.aws.com/aws-greenlight/plugins/LTS/latest/aws-greenlight-toolkit.zip &&
     unzip -qo aws-greenlight-toolkit.zip 'aws-greenlight-help-desk-sample/*'
   ```

1. Follow the `README.md` in the `~/aws-greenlight-help-desk-sample` folder to set up the sample.

In a test account, the administrator profile that you used for the sample also works for AWS Greenlight, so you can skip Step 6 and go to [Add your first policies to an AI agent](getting-started.md). If your coding agent uses another profile, complete Step 6 first.

### In a Strands Box
<a name="setting-up-box"></a>

Set up the box as follows:
+ The box’s `box.toml` file is on the computer that runs your coding agent. The box itself can run there or on Amazon Bedrock AgentCore Runtime.
+ The Strands Box CLI, version 0.3.0, is on your `PATH`. The installer doesn’t install it; to build it from source, see the following steps.
+ The box writes a decision log to a local file, an S3 bucket, or Amazon CloudWatch Logs (as a box on AgentCore Runtime does). AWS Greenlight learns from this log.

To build the Strands Box CLI from source with the Rust that you installed in Step 1:

1. Clone the [Strands Box repository](https://github.com/strands-agents/box) on GitHub, and check out `v0.3.0`.

1. Run `cargo build --release --locked -p strands-box -p strands-box-containment`.

1. Copy `strands-box`, `strands-box-sock-alias`, and `strands-box-contain-trampoline` from `target/release/` to a folder on your `PATH`, such as `~/.local/bin`.

## Step 6: Give your AWS profile permissions
<a name="setting-up-permissions"></a>

AWS Greenlight signs its AWS calls with your AWS profile. The profile needs two IAM policies:
+  **read** lets AWS Greenlight read your gateway and your agent’s logs, run its checks, and create the S3 bucket for test results if you ask it to.
+  **enforce** lets AWS Greenlight add and remove its policies on your gateway, switch the policy engine’s mode, put the gateway’s Amazon CloudWatch dashboard, and run the network check.

AWS Greenlight prints both policies for you, filled in with your own details. Replace the example values in the following commands, then run the commands for your agent.

For an AgentCore gateway, you need the gateway’s ID and the ARN of its role. To find the ID, run this command:

```bash
aws bedrock-agentcore-control list-gateways --profile your-profile
```

To find the role, run the following command.

```bash
aws bedrock-agentcore-control get-gateway --gateway-identifier your-gateway-id --query roleArn --output text --profile your-profile
```

Then print the policies.

```bash
cd ~/aws-greenlight-for-agents/plugins/greenlight-for-agents/skills/agent-policies
sh scripts/run aws.permissions policy --target-type agentcore \
  --account 111122223333 --region us-east-1 \
  --gateway-id your-gateway-id \
  --gateway-role arn:aws:iam::111122223333:role/your-gateway-role > ~/greenlight-policies.json
```

For a Strands Box, run the following command. Leave out `--logs-bucket` if the box keeps its decision log on your computer.

```bash
cd ~/aws-greenlight-for-agents/plugins/greenlight-for-agents/skills/agent-policies
sh scripts/run aws.permissions policy --target-type strands-box \
  --account 111122223333 --region us-east-1 \
  --logs-bucket your-logs-bucket > ~/greenlight-policies.json
```

If you already have an S3 bucket for test results, add `--results-bucket your-bucket-name` to the command. If you leave it out, **read** includes the permission to create one bucket, named `greenlight-results-account-id-region`.

The policies cover every policy engine and log group in the account and Region. The file’s `notes` say so. To narrow them to your gateway’s, add `--policy-engine-id your-policy-engine-id` and `--log-group your-log-group` to the command.

Attach both policies to the IAM role that your profile signs in as. To see which role, run `aws sts get-caller-identity --profile your-profile`.

```bash
jq .read ~/greenlight-policies.json > ~/greenlight-read.json
jq .enforce ~/greenlight-policies.json > ~/greenlight-enforce.json
aws iam put-role-policy --role-name your-role --policy-name greenlight-read \
  --policy-document file://$HOME/greenlight-read.json --profile your-profile
aws iam put-role-policy --role-name your-role --policy-name greenlight-enforce \
  --policy-document file://$HOME/greenlight-enforce.json --profile your-profile
```

For an IAM user, use `aws iam put-user-policy --user-name your-user` instead. If `jq` isn’t installed, ask your coding agent to split the file.

For a gateway, to run the network check (see [Check your agent’s stack (AgentCore gateway only)](getting-started.md#getting-started-step6-stack)), also attach AWS’s managed policy `AmazonVPCNetworkAccessAnalyzerFullAccessPolicy` to the same role.

```bash
aws iam attach-role-policy --role-name your-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonVPCNetworkAccessAnalyzerFullAccessPolicy --profile your-profile
```

In a production account, you can attach **enforce** to a separate role with its own profile instead. The section "Two policies: reading and enforcing" in `~/aws-greenlight-for-agents/plugins/greenlight-for-agents/README.md` explains how. Don’t use an administrator role.

## What AWS Greenlight creates for you
<a name="setting-up-resources"></a>

As you work, AWS Greenlight creates an S3 bucket for test results, in the same AWS account and Region. When AWS Greenlight asks for one, it offers to create it, named `greenlight-results-account-id-region`. You can also use a bucket that you already have.

It doesn’t change your IAM permissions. It prints the policies that it needs, and you attach them in Step 6.