

# Getting started with Continuum for software supply chain

**Note**  
AWS Continuum for software supply chain is in preview release and is subject to change.

In this tutorial, you protect an npm install with AWS Continuum for software supply chain. You run the same install three times and watch the decision change: first with no policy, then with a policy rule in audit mode, then with the rule in enforce mode. You install packages with the Continuum for software supply chain CLI, and you manage the policy and review decisions with the AWS Continuum console or the AWS Command Line Interface (AWS CLI). Steps 3 to 6 give the console steps and the AWS CLI commands. The example package is `lodash` version 4.17.21. In each AWS CLI command, replace {{region}} with an AWS Region where Continuum for software supply chain is available, such as `us-east-1`.

For the terms used in this tutorial, such as policies, rules, enforcement modes, and package decisions, see [AWS Continuum for software supply chain concepts](sc-concepts.md).

## Prerequisites
<a name="sc-getting-started-prerequisites"></a>

Before you start, make sure that you have the following:
+ An AWS account.
+ IAM permissions for the actions that this tutorial uses. The Continuum for software supply chain CLI needs `continuum:CreatePackageDecision`. The policy and decision steps need `continuum:CreateSupplyChainPolicy`, `continuum:UpdateSupplyChainPolicy`, `continuum:DeleteSupplyChainPolicy`, `continuum:ListPackageDecisions`, and `continuum:GetPackageDecision`. The console steps also need the read actions that the console pages call: `continuum:ListSupplyChainPolicies`, `continuum:GetSupplyChainPolicy`, `continuum:GetSupplyChainManagedPolicy`, `continuum:ListSupplyChainPolicyExceptions`, and `continuum:ListDecisionEvidence`. For a policy that grants them, see [Read-only supply chain access](security_iam_id-based-policy-examples.md#security_iam_id-based-policy-examples-sc-read-only). For more information, see [Identity and access management for AWS Continuum](security-iam.md). To grant the permissions from the console, see [Granting supply chain permissions from the console](security_iam_id-based-policy-examples.md#security_iam_id-based-policy-examples-sc-console).
+ The AWS CLI version 2.43.1 or later, installed and configured with credentials for the account and an AWS Region where Continuum for software supply chain is available. For the Regions, see [Regions and endpoints](software-supply-chain.md#software-supply-chain-regions-endpoints). You need the AWS CLI only for the AWS CLI steps.
+ npm, on the machine where you run the install. For the other package managers that the Continuum for software supply chain CLI supports, see [Run a package manager through the CLI](sc-cli.md#sc-cli-run).

## Step 1: Install the Continuum for software supply chain CLI
<a name="sc-getting-started-install"></a>

The Continuum for software supply chain CLI runs a package manager for you and requests a package decision for each package as the package manager downloads it. You put the `cscf` command before a package manager command, as in `cscf npm install {{package}}`. For what the CLI checks, see [Protecting package installs with the Continuum for software supply chain CLI](sc-cli.md).

Install the CLI from npm or from PyPI. Use one of the following commands.

To install from npm:

```bash
PROMPT> npm install --global @aws-continuum/continuum-supply-chain-firewall
```

To install from PyPI:

```bash
PROMPT> pip install aws-continuum-supply-chain-firewall
```

To check the install, print the CLI's version:

```bash
PROMPT> cscf --version
```

The CLI uses the same AWS credentials as the AWS CLI. For more information, see [Credentials](sc-cli-security.md#sc-cli-security-credentials).

## Step 2: Install a package that no rule matches
<a name="sc-getting-started-allow"></a>

Run the install through the Continuum for software supply chain CLI:

```bash
PROMPT> cscf npm install lodash@4.17.21
```

No rule matches the package yet, and the package isn't malicious, so Continuum for software supply chain allows it. The package manager installs the package, and the CLI returns with exit code `0`. For every exit code, see [Exit codes and fail-open behavior](sc-cli.md#sc-cli-exit-codes).

## Step 3: Create a policy in audit mode
<a name="sc-getting-started-audit"></a>

Create a policy with one rule that matches `lodash` version 4.17.21. Start the rule in audit mode, so Continuum for software supply chain records what it would deny without blocking anything.

You can create the policy in the console or with the AWS CLI. Then you run the install again to see the audit decision.

**To create the policy using the console**

1. Open the AWS Continuum console at [https://console.aws.amazon.com/continuum/](https://console.aws.amazon.com/continuum/).

1. In the navigation pane, expand **Software supply chain**, and then choose **Get started**.

1. In the **Custom policy - optional** card, choose **Create custom policy**.

   Alternatively, on the **Overview** page, in the **Custom policy** card, choose **Create custom policy**.

1. On the **Create custom policy** page, under **Details**, for **Policy name**, enter `block-lodash`. Optionally, for **Description**, enter a description.

1. Under **Rules**, open the **Add rule** menu. Under **Start from a template**, choose **Specific package**.

   The template adds a rule with a condition on **Package**. If you choose **Add rule** without a template, the console adds a rule with no conditions. Every rule needs a name and at least one condition.

1. For **Rule name**, enter `deny-lodash`. The console suggests a name from the package, such as `npm-lodash`. Replace it, so that the name matches the AWS CLI steps.

1. For **Mode**, keep **Audit**. It's the default.

1. Under **All of these must match**, in the **Package** condition, for **Ecosystem**, select `npm`. For **Package name**, enter `lodash`. For **Versions**, select **One version**, and enter `4.17.21`. The default is **All versions**.

1. Choose **Create custom policy**.

   The console returns to the page that you started from and displays **Policy created**.

The policy name and the rule names stay fixed after you create the policy, so choose them carefully.

**Note**  
To paste the policy JSON from the AWS CLI steps instead of using the form, choose **Edit as**, and then choose **JSON**. **Form** and **Side by side** switch the view.

**To create the policy using the AWS CLI**

1. Save the following policy as `audit-policy.json`:

   ```json
   {
     "name": "block-lodash",
     "description": "Block lodash 4.17.21 while we evaluate it",
     "rules": [
       {
         "ruleId": "deny-lodash",
         "enforcementMode": "AUDIT",
         "denyWhen": {
           "allOf": [
             {
               "signal": "PACKAGE_IDENTITY",
               "operator": "MATCHES",
               "value": {
                 "packageIdentity": {
                   "ecosystem": "npm",
                   "name": "lodash",
                   "version": "4.17.21"
                 }
               }
             }
           ]
         }
       }
     ]
   }
   ```

1. Create the policy, and note the policy ID in the output for the next steps:

   ```bash
   PROMPT> aws continuum create-supply-chain-policy \
       --region {{region}} \
       --policy file://audit-policy.json
   {
     "id": "{{policy-id}}",
     "arn": "{{policy-arn}}",
     "policy": {
       "name": "block-lodash",
       ...
     },
     "createdAt": "{{timestamp}}",
     "updatedAt": "{{timestamp}}"
   }
   ```
**Note**  
If you receive errors when you run AWS CLI commands, see [Troubleshooting errors for the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-troubleshooting.html) in the *AWS CLI User Guide*. Also, make sure that you're using the most recent AWS CLI version.

**To see the audit decision**

1. Remove the package and clear npm's cache, so that the next install downloads the package again. The Continuum for software supply chain CLI checks only the packages that the package manager downloads:

   ```bash
   PROMPT> npm uninstall lodash
   PROMPT> npm cache clean --force
   ```

1. Run the install again. The rule matches the package, but it runs in audit mode, so the install still runs and the CLI returns with exit code `0`. At the end of the run, the CLI reports that the package would be denied by policy:

   ```bash
   PROMPT> cscf npm install lodash@4.17.21
   ...
   cscf: ⚠ 1 package(s) would be blocked once policy is enforced (audit mode):
       • pkg:npm/lodash@4.17.21 — would be denied by policy: POLICY_RULE_MATCHED (decision {{decision-id}})
   ```

**Note**  
You can create one customer managed policy for each account in each AWS Region. For more information, see [AWS Continuum quotas](quotas.md).

## Step 4: Switch the rule to enforce mode
<a name="sc-getting-started-enforce"></a>

When you're confident that a rule denies only what you expect, switch it to enforce mode.

You can switch the rule in the console or with the AWS CLI. Then you run the install one more time to see the deny decision.

**To switch the rule to enforce mode using the console**

1. In the navigation pane, under **Software supply chain**, choose **Overview**. Or, on the **Get started** page, choose **Go to overview**.

1. In the **Custom policy** card, choose **Edit policy**.

1. On the **Edit block-lodash** page, for the `deny-lodash` rule, change **Mode** to **Enforce**.

   The **Mode** control is in the header of the rule's card. You set the mode on each rule, not on the policy.

1. Choose **Save changes**.

   The console returns to **Overview** and displays **Policy saved**.

**Note**  
Switching a rule from **Audit** to **Enforce** doesn't ask for confirmation. Switching it back from **Enforce** to **Audit** opens **Stop blocking with these rules?**.

**Note**  
A rule that has active exceptions has its **Mode** locked until you delete those exceptions.

**To switch the rule to enforce mode using the AWS CLI**

1. Save a copy of the policy as `enforce-policy.json`, with the rule's `enforcementMode` changed to `ENFORCE`. Keep the policy's `name` and every rule ID the same: an update must use the existing name and include every existing rule.

1. Update the policy, using the policy ID from step 3:

   ```bash
   PROMPT> aws continuum update-supply-chain-policy \
       --region {{region}} \
       --id {{policy-id}} \
       --policy file://enforce-policy.json
   ```

**To see the deny decision**

1. Remove the package and clear npm's cache, so that the next install downloads the package again. The Continuum for software supply chain CLI checks only the packages that the package manager downloads:

   ```bash
   PROMPT> npm uninstall lodash
   PROMPT> npm cache clean --force
   ```

1. Run the install one more time. The rule now runs in enforce mode, so Continuum for software supply chain denies the package. The CLI blocks the install and returns with exit code `1`:

   ```bash
   PROMPT> cscf npm install lodash@4.17.21
   ...
   cscf: ⛔ blocked 1 package(s):
       • pkg:npm/lodash@4.17.21 — denied by the verdict service: POLICY_RULE_MATCHED (decision {{decision-id}})
   ```

   If you review decisions with the AWS CLI in step 5, pass the decision ID from the output to `get-package-decision`.

## Step 5: Review the decisions
<a name="sc-getting-started-review"></a>

Each install that you ran created a package decision. You can review the decisions in the console or with the AWS CLI. The list includes the audit decision from step 3 and the deny decision from step 4.

**To review the decisions using the console**

1. In the navigation pane, under **Software supply chain**, choose **Overview**.

1. The **Overview** page opens on the **Rules** tab. Choose the **Decisions** tab.

   The tab lists the decisions from the last 7 days by default. The columns are **Date**, **Package**, **Outcome**, and **Reason**. The installs from this tutorial show as **Allowed** (step 2), **Audit (would block)** (step 3), and **Blocked** (step 4). The reason for steps 3 and 4 is **Matched your custom policy**.

1. In the row for the blocked decision, in the **Package** column, choose `pkg:npm/lodash@4.17.21`.

   On the decision page, **Why the install was blocked** shows the policy, the rule, the mode, and the conditions that matched. For the audit decision from step 3, the heading is **Why the install would be blocked**. The page also shows **Previous decisions for this package**, **Vulnerabilities**, and **Details**.

To list your recent decisions with the AWS CLI, run the following command. The output includes the audit decision from step 3 and the deny decision from step 4:

```bash
PROMPT> aws continuum list-package-decisions --region {{region}}
{
  "decisions": [
    {
      "decisionId": "{{decision-id}}",
      "evaluatedAt": "{{timestamp}}",
      "completedAt": "{{timestamp}}",
      "canonicalPurl": "pkg:npm/lodash@4.17.21",
      "evaluatedAction": "DENY",
      "enforcementAction": "DENY",
      "enforcementMode": "ENFORCE",
      "reason": "POLICY_RULE_MATCHED"
    },
    {
      "decisionId": "{{decision-id}}",
      "evaluatedAt": "{{timestamp}}",
      "completedAt": "{{timestamp}}",
      "canonicalPurl": "pkg:npm/lodash@4.17.21",
      "evaluatedAction": "DENY",
      "enforcementAction": "ALLOW",
      "enforcementMode": "AUDIT",
      "reason": "POLICY_RULE_MATCHED"
    },
    ...
  ]
}
```

The decision from step 3 has an `evaluatedAction` of `DENY` but an `enforcementAction` of `ALLOW`, because its rule ran in audit mode. Your client acts on `enforcementAction`. For what each field and reason means, see [Decision fields and reasons](sc-concepts.md#sc-concepts-decisions-reasons).

To read one decision again, pass its ID:

```bash
PROMPT> aws continuum get-package-decision \
    --region {{region}} \
    --decision-id {{decision-id}}
```

To get a decision for a package without installing it, request one directly:

```bash
PROMPT> aws continuum create-package-decision \
    --region {{region}} \
    --purl pkg:npm/lodash@4.17.21
```

For decisions, their evidence, and how long Continuum for software supply chain keeps them, see [Reviewing package decisions and evidence](sc-decisions.md).

## Step 6: Clean up
<a name="sc-getting-started-clean-up"></a>

To remove the tutorial policy, delete it in the console or with the AWS CLI.

**To delete the policy using the console**

1. In the navigation pane, under **Software supply chain**, choose **Overview**.

1. In the **Custom policy** card, choose **View policy**.

1. On the **block-lodash** page, choose **Delete policy**.

1. In the confirmation prompt, enter `confirm`, and then choose **Delete**.

   Deleting the policy also deletes its exceptions. The console returns to **Overview** and displays **Policy deleted**.

The following AWS CLI command deletes the policy:

```bash
PROMPT> aws continuum delete-supply-chain-policy --region {{region}} --id {{policy-id}}
```

For more about policies, see [Managing supply chain policies](sc-policies.md).

## Next steps
<a name="sc-getting-started-next-steps"></a>

Now that you've seen allow, audit, and deny decisions, learn more about Continuum for software supply chain:
+ For an overview of Continuum for software supply chain and how a decision works, see [Software supply chain](software-supply-chain.md).
+ For the terms and the way Continuum for software supply chain evaluates a package, see [AWS Continuum for software supply chain concepts](sc-concepts.md).
+ For the permissions that control access to Continuum for software supply chain, see [Identity and access management for AWS Continuum](security-iam.md).
+ To run the Continuum for software supply chain CLI in a CI/CD pipeline and act on its exit codes, see [Protecting package installs with the Continuum for software supply chain CLI](sc-cli.md).
+ To let a specific package install despite a rule, see [Managing policy exceptions](sc-policy-exceptions.md).
+ If something doesn't work as you expect, see [Troubleshooting AWS Continuum for software supply chain](sc-troubleshooting.md).