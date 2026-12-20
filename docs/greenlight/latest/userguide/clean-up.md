

This service is in preview release and is subject to change.

# Cleaning up AWS Greenlight for Agents

To remove AWS Greenlight for Agents and the resources that it created, complete the following steps.

1. Ask AWS Greenlight to remove its policies from your gateway or box, for example `remove my policies from the gateway`.
**Note**  
This also removes the `pbmc_` policies that let your agent’s model calls through. If the engine still enforces afterward, AWS Greenlight warns you which calls will start being denied before it removes anything. (`roll back` undoes only the last change.)

1. If you used the help desk sample, remove it. Its teardown deletes the sample’s gateway, policy engine, AWS Lambda function, IAM roles, log groups, and dashboard. It lists what it deletes, then asks.

   ```bash
   cd ~/aws-greenlight-help-desk-sample/agentcore && ./demo.sh teardown --profile your-profile
   ```

   Teardown leaves your test results bucket, which a later step deletes. If you used only the sample, skip the next step.

1. If your agent uses an AgentCore gateway, delete its Amazon CloudWatch dashboard. If your agent runs in a Strands Box, skip this step. To find its name, run the following command:

   ```bash
   aws cloudwatch list-dashboards --dashboard-name-prefix PolicyBuilder- --region us-east-1 --profile your-profile
   ```

   Delete the one named for your gateway:

   ```bash
   aws cloudwatch delete-dashboards --dashboard-names PolicyBuilder-your-gateway-id --region us-east-1 --profile your-profile
   ```
**Note**  
The dashboard is in the gateway’s Region.

1. If you ran the network check, delete its Network Access Analyzer queries. To find them, run the following command:

   ```bash
   aws ec2 describe-network-insights-access-scopes --filters Name=tag-key,Values=PolicyBuilderTarget --region us-east-1 --profile your-profile
   ```

   Delete each scope with `aws ec2 delete-network-insights-access-scope`. If AWS says the scope still has analyses, delete them first with `aws ec2 delete-network-insights-access-scope-analysis`.
**Note**  
In the console and the AWS CLI, these queries are Network Access Scopes, tagged `PolicyBuilderTarget` (your Runtime’s ID) and `PolicyBuilderScope` (`ingress` or `egress`).

1. Delete the test results:

   ```bash
   aws s3 rm s3://your-bucket-name/greenlight/ --recursive --profile your-profile
   ```
**Note**  
If the bucket was only for AWS Greenlight, delete the bucket instead. The bucket that AWS Greenlight creates has versioning turned on, so empty it and delete it in the Amazon S3 console, or delete every object version before you delete the bucket.

1. Remove the IAM policies that you attached in [Step 6: Give your AWS profile permissions](setting-up.md#setting-up-permissions). Use the role or user and profile that you attached them to.

   ```bash
   aws iam delete-role-policy --role-name your-role --policy-name greenlight-read --profile your-profile
   aws iam delete-role-policy --role-name your-role --policy-name greenlight-enforce --profile your-profile
   ```

   If you attached the network check’s managed policy, detach it too.

   ```bash
   aws iam detach-role-policy --role-name your-role \
     --policy-arn arn:aws:iam::aws:policy/AmazonVPCNetworkAccessAnalyzerFullAccessPolicy --profile your-profile
   ```

   For an IAM user, use `aws iam delete-user-policy --user-name your-user` and `aws iam detach-user-policy --user-name your-user` instead. If you attached **enforce** to a separate role, remove it from that role.

1. Remove AWS Greenlight from each coding agent that has it.

   In Kiro:

   ```bash
   kiro-cli powers uninstall greenlight-for-agents
   ```

   In Claude Code:

   ```bash
   claude plugin uninstall greenlight-for-agents@aws-greenlight
   claude plugin marketplace remove aws-greenlight
   ```

   In Codex:

   ```bash
   codex plugin remove greenlight-for-agents@aws-greenlight
   codex plugin marketplace remove aws-greenlight
   ```

1. Undo the coding agent settings that you added in [Step 3: Set up your coding agent](setting-up.md#setting-up-coding-agent).
   + In Kiro, remove the AWS Greenlight rules from `~/.kiro/settings/permissions.yaml`. If you set `includePowers` to `true` only for AWS Greenlight, remove it from your custom agent’s configuration.
   + In Codex, remove the `sandbox_mode` line and the `[sandbox_workspace_write]` section from `~/.codex/config.toml`, and the three `prefix_rule` entries from `~/.codex/rules/default.rules`.
**Important**  
With the Codex settings, every command in every Codex session can reach the network. Remove them unless you use them for other work.

1. Delete AWS Greenlight’s Python environments:

   ```bash
   c="$(sh ~/aws-greenlight-for-agents/plugins/greenlight-for-agents/skills/agent-policies/scripts/tool uv cache dir)" && [ -n "$c" ] && rm -rf "$c/greenlight-for-agents"
   ```
**Note**  
Do this before the next step, while the toolkit that finds uv is still there. It deletes nothing if it can’t find uv.

1. Delete AWS Greenlight’s files:

   ```bash
   rm -rf ~/aws-greenlight-for-agents ~/policy-builder-deps ~/.local/bin/dogwood
   rm -rf ~/aws-greenlight-help-desk-sample ~/aws-greenlight-toolkit.zip
   rm -f ~/greenlight-policies.json ~/greenlight-read.json ~/greenlight-enforce.json
   ```
**Note**  
This removes the toolkit, the Dogwood CLI in `~/policy-builder-deps`, and the installer’s `~/.local/bin/dogwood` link. If you added the `PATH` line that the installer printed, you can delete it from your shell’s startup file, such as `~/.zshrc`. An older installer added the line for you, under `# added by Policy Builder install.sh`. This also removes the help desk sample’s folder and the toolkit zip, if you downloaded them, and the policy files from [Step 6: Give your AWS profile permissions](setting-up.md#setting-up-permissions). uv and the AWS CLI stay installed, and so does Rust. To remove the Rust toolchain that the Dogwood CLI used, run `rustup toolchain uninstall 1.97.1`.

1. Delete the project’s `.greenlight` folder, or check what’s in it before you share it or add it to source control.
**Note**  
The `.greenlight` folder holds copies of your agent’s tool calls.