

This service is in preview release and is subject to change.

# Troubleshooting AWS Greenlight for Agents

The following sections describe common issues with AWS Greenlight for Agents and how to resolve them.

## A 403 error from AWS Greenlight
<a name="troubleshooting-403-error"></a>

Your AWS profile is missing a `greenlight:` action.

Add the **read** policy from [Step 6: Give your AWS profile permissions](setting-up.md#setting-up-permissions).

## A test fails with `results_bucket_missing` or `results_bucket_refused`
<a name="troubleshooting-results-bucket"></a>

The test-results bucket is missing, or AWS Greenlight can’t write to it.

1. Ask AWS Greenlight to save test results to a bucket in the project’s Region, or to create one.

1. If it can’t write to the bucket, attach the **read** policy from [Step 6: Give your AWS profile permissions](setting-up.md#setting-up-permissions), made with that bucket’s name.

## `sign in again`, or your credentials have expired
<a name="troubleshooting-credentials-expired"></a>

Your credentials have expired.

1. Sign in again with `aws login --profile your-profile`, or the way that your organization uses.

1. Ask again.

## AWS Greenlight says that the Dogwood CLI is missing
<a name="troubleshooting-dogwood-missing"></a>

The installer doesn’t install the Dogwood CLI, so you install it yourself.

1. Install the Rust toolchain.

   ```bash
   rustup toolchain install 1.97.1
   ```

1. Install the Dogwood CLI. If `~/policy-builder-deps/bin/dogwood` is already there, add `--force`.

   ```bash
   cargo +1.97.1 install --locked --root ~/policy-builder-deps dogwood-cli@1.1.0
   ```

AWS Greenlight looks for the Dogwood CLI in `~/policy-builder-deps/bin`, so you don’t need it on your `PATH`. For details, see [Step 1: Install Rust and the Dogwood CLI](setting-up.md#setting-up-dogwood).

## No tool calls in the look-back window
<a name="troubleshooting-no-tool-calls"></a>

AWS Greenlight found no recorded tool calls in the look-back window.

1. Ask AWS Greenlight to look back further, up to 30 days, or to use only your documents.

1. For a gateway, also check that it sends its logs to Amazon CloudWatch Logs, and that your agent sends the session header.

## `policy references unknown action` in a Strands Box
<a name="troubleshooting-unknown-action"></a>

Your Strands Box CLI is older than the version AWS Greenlight supports.

Update the Strands Box CLI to version 0.3.0.

## Claude Code asks before every step
<a name="troubleshooting-claude-code-asks"></a>

Claude Code is asking to run AWS Greenlight scripts.

Approve, and choose not to be asked again.

Claude Code still asks each time AWS Greenlight approves policies or changes what’s enforced, so that only you can confirm those steps. Don’t run AWS Greenlight in `dontAsk` or `bypassPermissions` mode. In `dontAsk` mode, Claude Code refuses those steps.

## AWS Greenlight asks the same question again after you answer
<a name="troubleshooting-repeated-question"></a>

Your reply had words besides the option, so AWS Greenlight answers them, then asks again.

To proceed, type only the option, such as `Approve`.

## A policy denies calls that your agent should be allowed to make
<a name="troubleshooting-policy-denies"></a>

One of your policies is denying calls that your agent should be allowed to make.

To find which policy denied the call, ask what did it deny? AWS Greenlight lists each call that your policies denied since the last deploy, and the policy that denied it. Then choose one of the following, fastest first:
+  **Undo the last deploy.** Type roll back. It offers one choice for each way back: **Back to log only** (on a gateway, when it applies), which keeps logging what your policies would deny, **Back to v1** (your earlier version’s number), **Enforce v1 again**, **Remove ours**, and **Keep it**, which changes nothing. To go back further, type roll back again.
+  **Stop all denying on a gateway, but keep logging.** Ask AWS Greenlight to enforce in log only for the whole engine, and choose **Log only, whole engine**. This stops every policy on the gateway’s engine from denying, including policies that AWS Greenlight didn’t write. To deny again later, type switch the engine.
+  **Fix one policy.** Ask AWS Greenlight to change the policy, or to remove it from your set, for example remove policy 8. Then type approve and enforce the new version. On a gateway, to put a changed policy in log only, choose **Choose per policy**.
+  **Take all of AWS Greenlight’s policies off.** Type remove my policies from the gateway, and choose **Remove**, or **Keep them** to cancel. On a box, AWS Greenlight takes its block out of `policy.dw`.

A Strands Box has no log only mode. A change in a box takes effect from its next run. On AgentCore Runtime, redeploy your agent first.

If the call goes through an HTTP target, such as an AgentCore Runtime, no AWS Greenlight policy denied it. The gateway denies those requests by default once the engine enforces. Add a policy of your own that allows the callers and paths that you choose.

## Codex can’t reach AWS
<a name="troubleshooting-codex-no-aws"></a>

Codex is missing the required settings.

1. Add the settings in [Step 3: Set up your coding agent](setting-up.md#setting-up-coding-agent).

1. Start a new session.

## Kiro doesn’t load AWS Greenlight
<a name="troubleshooting-kiro-no-load"></a>

Kiro isn’t started with the v3 engine, and only v3 loads AWS Greenlight.

1. Start Kiro with `kiro-cli chat --v3`.

1. If you use a custom Kiro agent, also set `includePowers` to `true` in its configuration.

## A check fails with `service_unavailable`
<a name="troubleshooting-service-unavailable"></a>

The service is busy or down.

1. Try again later.

1. If it keeps happening, report the request ID.

When you report a problem, include the AWS Greenlight version, the AWS Region, the step that failed, and the request ID of the call that failed. The request ID is in the service call log, in the project’s `.greenlight` folder.