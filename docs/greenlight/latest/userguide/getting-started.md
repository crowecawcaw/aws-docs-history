

This service is in preview release and is subject to change.

# Add your first policies to an AI agent

In this tutorial, you add your first policies to an agent behind an Amazon Bedrock AgentCore gateway or in a Strands Box. AWS Greenlight works in six steps, and this tutorial follows them: **Agent**, **Sources**, **Clarifications**, **Decisions**, **Approval**, and **Enforcement**. For each step, it opens an HTML page in your browser, with the steps shown across the top.

 **Time to complete:** AWS Greenlight takes about 10 minutes to build your first proposal, plus the time you spend reviewing it.

 **Cost:** You pay for the AWS resources that you use, such as your gateway, Amazon CloudWatch Logs, and an S3 bucket.

**Topics**
+ [Prerequisites](#getting-started-prerequisites)
+ [How a session works](#getting-started-workflow)
+ [Step 1: Choose your agent (Agent)](#getting-started-agent)
+ [Step 2: Choose what to learn from (Sources)](#getting-started-sources)
+ [Step 3: Settle what’s unclear (Clarifications)](#getting-started-clarifications)
+ [Step 4: Review the proposal (Decisions)](#getting-started-decisions)
+ [Step 5: Read the report and approve (Approval)](#getting-started-step5)
+ [Step 6: Turn the policies on (Enforcement)](#getting-started-step6)
+ [What you’ve set up](#getting-started-built)
+ [Next steps](#getting-started-next-steps)

## Prerequisites
<a name="getting-started-prerequisites"></a>

Before you begin this tutorial, complete the steps in [Setting up AWS Greenlight for Agents](setting-up.md). They install AWS Greenlight and the Dogwood CLI, set up your coding agent, and give your AWS profile the permissions that AWS Greenlight needs.

## How a session works
<a name="getting-started-workflow"></a>

You answer AWS Greenlight’s questions in your coding agent. The HTML page shows what’s behind each question, such as the passages from your documents and the recorded calls that a policy would deny. On the Clarifications and Decisions pages, you can also choose your answers in the browser. The page then gives you a reply to copy into your coding agent.

Reply with your answers only. If your reply also asks a question, AWS Greenlight answers the question and records none of your answers. Then it asks again.

You can stop at any time. To continue, start your coding agent in the same folder and say `govern my agent` again. It reuses your saved account, agent, and bucket, and asks again what to learn from and how far back to look. To use another profile, say `change`. A folder keeps one agent. To govern another agent, start in a new folder. If you stopped in the middle of building a proposal, it first asks whether to continue it or start over.

## Step 1: Choose your agent (Agent)
<a name="getting-started-agent"></a>

 Start a session in your coding agent, then tell AWS Greenlight which agent to govern.

### Start a session
<a name="getting-started-start"></a>

To start a session:

1. Choose a folder for the project. This can be your agent’s code repository or an empty folder. Use one folder for each agent that you govern. AWS Greenlight saves its work in a `.greenlight` folder there.

   AWS Greenlight can learn from two kinds of documents: files in this folder, such as documented procedures and rules, and AWS Context, if your company uses it. It reads local files only from inside this folder, so copy in the ones that you want it to use. For a gateway, it can also read your agent’s logs from other AWS accounts. You choose which sources to use.

1. Start your coding agent in that folder, and type the following.

   ```
   govern my agent
   ```

### Choose the agent
<a name="getting-started-questions"></a>

Respond to each prompt in your coding agent. AWS Greenlight asks which agent to govern:
+  **Your AWS account.** It lists up to three AWS profiles, in this order: the one this project uses, the one in `AWS_PROFILE`, `default`, then others. If your profile isn’t listed, type its name. It also asks for a Region if your profile doesn’t set one.
+  **The type of agent.** **AgentCore Gateway**, **Strands Box**, or **No Target**. Choose No Target to write and check policies without deploying them.
+  **Which gateway or box.** It lists up to four gateways that it can govern. These are gateways that are ready, have a policy engine, and have tools that it can read. If yours isn’t listed, type its name, ID, or ARN. If the folder holds an AgentCore CLI project, its gateway is listed near the top. For a box, it looks for the box’s `box.toml` file in the project folder, or you can give its path. It also asks where the box’s decision log is. For a gateway or a box, it might also ask which AgentCore Runtime runs your agent, for the stack check in Step 6. In an AgentCore CLI project’s folder, it lists the project’s Runtimes. You can also choose **Type its ARN** or **Skip**.

Each question shows only a few choices. In Kiro and Codex, questions come as numbered lists. Answer with a number. To skip the questions in this step and Step 2, say what you want in your first message, as in the following example.

```
generate policies for gateway my-gateway in us-west-2 from its logs of the past week and ./docs/refund-procedure.pdf, with profile your-profile
```

It then asks only for what you left out.

## Step 2: Choose what to learn from (Sources)
<a name="getting-started-sources"></a>

AWS Greenlight then asks what to learn from:
+  **Your sources.** Past tool calls, documents, or both, and which documents to use.
+  **How far back to look.** You can type any window from 1 minute to 30 days.
+  **An S3 bucket for test results.** Choose one of your buckets, or let AWS Greenlight create one.

Before it starts, it shows your choices so that you can confirm them.

## Step 3: Settle what’s unclear (Clarifications)
<a name="getting-started-clarifications"></a>

AWS Greenlight lists what’s unclear in your sources on the Clarifications page in your browser, with the passages that each item came from. Most items have a recommended answer. Keep it or choose another. When AWS Greenlight can’t choose, it marks the item **Needs your call**. There are three kinds of item:
+  **Conflict** – Two sources disagree. For example, one procedure says that an approval must come earlier in the same ticket, and another says within the last 24 hours. You choose which one the policies follow.
+  **Assumption** – A source is ambiguous, such as "shortly before the reset." AWS Greenlight suggests what it means. Approve the suggestion or give your own.
+  **The agent’s word** – A rule depends on a value that only the agent supplies, and that no tool call returns. For example, the customer reads out a receipt number, and the agent types it into the refund call. The policies can check that a number is there, but not that it’s real. You choose one of the following:
  +  **Trust the agent** – AWS Greenlight enforces the rule. It stops the agent if it leaves out the receipt number, but not if it makes one up. These policies are marked **Trusts the agent**.
  +  **Don’t trust the agent** – AWS Greenlight enforces only the part that needs no trust. For example, it stops a refund with no receipt number at all. The report lists the rest of the rule with the change that would let it be checked, such as a tool that looks up the receipt.
  +  **Ask me for each requirement** – AWS Greenlight shows you each rule like this, and you choose.

Sometimes two sources are copies or versions of the same procedure, and one of them says that it’s out of date, such as a draft or a superseded version. AWS Greenlight uses the current one, and lists the item as settled so that you can see which copy it used.

When every item is settled, reply with only **Approve all**. If an item still needs your call, choose **Change something** and answer it first. If your reply adds a question or other words, AWS Greenlight answers them and shows the choice again, without approving anything.

Your answers decide how AWS Greenlight writes the policies.

## Step 4: Review the proposal (Decisions)
<a name="getting-started-decisions"></a>

AWS Greenlight then writes the policies and checks them. This takes about 10 minutes. It adds a proposed policy without asking you when the policy comes from your sources and doesn’t deny anything your agent already did. It asks you about any policy that would deny calls your agent already made, that it learned only from your agent’s calls, or that relies on a value it guessed, such as a limit. Rules that it can’t enforce aren’t asked about. The report lists them as **Not enforceable**.

For each policy that it asks about, it shows a scenario on the Decisions page that the policy would deny, usually from your agent’s recorded calls, such as a password reset with no identity check first. It asks **Deny it or allow it?** 

For each scenario, choose one of the following:
+  **Deny it** – The agent shouldn’t do this, so keep the policy. The page shows how many recorded calls the policy would deny.
+  **Allow it** – The agent is allowed to do this, so the policy isn’t added.
+  **Not sure** – The policy is left out for now, and the Approval step lists it so that you can come back to it.
+  **Change the policy** – Say in your own words how the policy should differ, and AWS Greenlight checks the new version again.

To change your answers before you approve, type `decide`.

## Step 5: Read the report and approve (Approval)
<a name="getting-started-step5"></a>

### Read the report
<a name="getting-started-report"></a>

Nothing goes on your agent until you approve it. AWS Greenlight proposes policies and verifies what it can, but it can misread what you meant. Read the report closely. Check that each policy matches your intent, and decide what to do about each rule that it couldn’t enforce.

The report shows the policy set before you approve it. It has four tabs:
+  **Overview** – What the set was built from, how many policies it adds to the ones already on your gateway, and what to review.
+  **Policies** – Each policy, with what it does, the policy in Dogwood, and where it came from.
+  **Properties** – The claims that AWS Greenlight checked across every possible call, such as "the agent never resets a password unless that account’s identity was verified earlier in the same incident." Each one shows the result, the assumptions that it relies on, and what it doesn’t cover. Open **Exact check** to see the condition in Dogwood and the gateway that it was checked on. Each result is **Verified**, **Verified, assuming**, **Verified, not replayed**, **Holds only for these spellings**, **Not verified**, or **Inconclusive**. For what each means, see [Limitations of AWS Greenlight for Agents](limitations.md).
+  **Requirements** – Each rule found in your sources, and whether the set enforces it. Each rule has one of the following statuses:
  +  **In proposal** – A policy in the set enforces it. For an approved version, this reads **In v1**, **In v2**, and so on.
  +  **Not enforced** – The policies don’t fully hold the rule. A check found a sequence of calls that the rule forbids but the policies allow.
  +  **Not in proposal** – Only policies that you left out of the set enforce it.
  +  **Not enforceable** – No policy can enforce it, usually because no tool call shows the facts that the rule needs, or because the rule is about what free text does, such as an SQL query or a command line.
  +  **From a dropped source** – It came from a source that Clarifications left out when it settled an item, such as an older copy of a document.

    For a rule that isn’t enforceable, the report says what would make it enforceable. For example, take a rule that the agent never changes data, for a tool that runs any SQL query. A policy can’t reliably read the query text, so the report suggests giving the tool a read-only database user. When a policy enforces part of a rule, the report names it.

The **Policies** tab shows each policy in Dogwood. For example, the following policy requires an identity check before a password reset. It denies `reset_password` unless, within the last 24 hours of the same session, `verify_identity` returned `verified: true` for the same user.

```
forbid (principal, action == AgentCore::Action::"helpdesk___reset_password", resource is AgentCore::Gateway)
unless temporal {
  formerly within 24h AgentCore::Action::"helpdesk___verify_identity"::response{
    input.user_name: context.input.user_name, output.verified: true, eventResource: resource }
};
```

The summary, the report, and each answer to a check end with a note about the analysis’s limits, such as how it handles decimal values with more than 4 decimal places. For details, see [Limitations of AWS Greenlight for Agents](limitations.md).

### Check the proposal
<a name="getting-started-check"></a>

Before you approve, ask about the cases that matter most to you. AWS Greenlight answers from the proposed policies.

```
check: can the agent ever issue a refund without a manager's approval?
what happens if the agent refunds $2,000 to order 1234 with no approval?
```

A question about whether something can happen is checked across every possible call, and the answer is one of the check results in [Limitations of AWS Greenlight for Agents](limitations.md). A sequence of calls that you describe is replayed as you wrote it, and the answer is **Allowed**, **Denied at call n**, or **Not decided at call n**. You can ask the same questions after you turn the policies on.

### Approve the policies
<a name="getting-started-approve"></a>

When the report looks right, type `approve`. AWS Greenlight shows what approving does and asks you to confirm. The choices are **Approve**, **Check something**, and **Make changes**, plus **Decide scenario n first** if a scenario is still unanswered. Choose **Approve** by its number or its label alone. If you add words of your own, such as "approve, but show me the diff first," AWS Greenlight answers them and asks again, without approving anything.

Before it saves, AWS Greenlight might ask about rounding. The gateway rounds each amount to 4 decimal places, so a call a little over a limit, such as USD $500.00004 on a USD $500.00 cap, can get through. Choose **Keep the cap** to keep the limit as written, and the version records the gap. Choose **Deny 500 or more** to close the gap, which also denies a call of exactly 500. Choose **Make changes** to save nothing and keep working. It asks once for each limit.

AWS Greenlight saves the policies as the next version, version 1 the first time. Approving doesn’t turn them on.

## Step 6: Turn the policies on (Enforcement)
<a name="getting-started-step6"></a>

How you turn policies on depends on whether your agent uses an AgentCore gateway or a Strands Box. To undo the last change at any time, type `roll back`.

### On an AgentCore gateway: log only first
<a name="getting-started-step6-gateway"></a>

In log only mode, the gateway records which calls a policy would deny, but it doesn’t deny them.

1. Type `enforce it in log only`, and choose **Log only (Recommended)**. The other choices are the following:
   +  **Enforce** – Starts denying right away.
   +  **Log only, whole engine** – Puts every policy on the engine in log only, including policies that AWS Greenlight didn’t write.
   +  **Choose per policy** – Lets you choose the mode of each new or changed policy.

1. Let your agent work as usual. Then type `what would it have denied?` 

1. If the results look right, type `promote` and choose **Enforce**. The gateway now denies any call that breaks a policy. To see which policy denied a call, ask `what did it deny?` To wait instead, choose **Keep log only**.

If the gateway’s policy engine is itself in log only mode, the gateway denies nothing until you switch the engine to enforce. AWS Greenlight tells you when this is the case and offers to switch it.

If your gateway also passes requests through to an HTTP endpoint, such as an AgentCore Runtime, AWS Greenlight leaves those requests to you. A raw request has no tool name or inputs to check, so the only policy it could write would allow every request. Once the engine enforces, the gateway denies those requests unless you add a policy of your own that allows the callers and paths that you choose. AWS Greenlight warns you before this happens.

### Check your agent’s stack (AgentCore gateway only)
<a name="getting-started-step6-stack"></a>

After your policies are on the gateway, AWS Greenlight offers to check the rest of your agent’s stack. It asks first, and it changes nothing in the stack.
+  **Permissions check** – Your policies control which tool calls the gateway allows, but your agent’s roles can also reach AWS directly, outside the gateway. This check compares the roles of your AgentCore Runtime and gateway with the permissions that AgentCore recommends, using IAM Access Analyzer. It shows where a role allows more than AgentCore needs, so that you can tighten it. It only reads.
+  **Network check** – If your Runtime can reach the internet or other networks directly, your agent can get around the gateway and its policies. This check uses Network Access Analyzer to find every path in or out beyond AgentCore’s recommended private setup. It takes a few minutes. It creates two Network Access Analyzer queries in your account, one for ingress and one for egress. They’re saved as Network Access Scopes, tagged with the Runtime’s ID, and reused while the Runtime’s network stays the same.

AWS Greenlight asks which Runtime to check. In an AgentCore CLI project’s folder, it offers the project’s Runtime first. Each check lists the first 10 findings and offers to show more. It shows up to 20, and saves the full list in the project’s `.greenlight/access-analysis/last.json` file. The network check signs in with your enforce profile if you use one, or with your profile if you don’t. To check again later, for example after you change the stack’s roles or network, ask AWS Greenlight to check your stack. For what each check can’t see, see [Limitations of AWS Greenlight for Agents](limitations.md).

### In a Strands Box
<a name="getting-started-step6-box"></a>

A Strands Box has no log only mode.

1. Type `enforce`, and choose **Enforce now**, or **Not now** to wait. AWS Greenlight writes the policies into a marked block of the box’s policy file, `policy.dw`. The rest of the file stays the same. If the box has no policy file yet, AWS Greenlight asks before it creates one.

1. The box enforces the policies from the next run that loads the file. On AgentCore Runtime, that’s after you redeploy your agent with `agentcore deploy`. After your agent has worked for a while, type `what did it deny?` AWS Greenlight reads the answer from the box’s decision log.

## What you’ve set up
<a name="getting-started-built"></a>

You now have the following:
+ Your policies, enforced. On a gateway, they’re named starting with `pb_`. If your gateway also has a model target, which lets your agent call its AI model through the gateway, AWS Greenlight adds a policy named starting with `pbmc_` that allows those calls. Without it, your agent’s own model calls would be denied once the engine enforces. In a box, your policies are in the marked block of `policy.dw`.
+ Version 1 of your policies, a report, and a log of each call to the AWS Greenlight service. These are in the project’s `.greenlight` folder.
+ For a gateway, an Amazon CloudWatch dashboard named `PolicyBuilder-gateway-id`. It updates after each change. Amazon CloudWatch charges for each dashboard after the first three in an account.

## Next steps
<a name="getting-started-next-steps"></a>

To build on your first policies, try the following:
+ Add a rule in your own words: `add a policy: a refund needs an approval first` 
+ Learn from more documents: `learn policies from my agent’s logs for the past day and the SOP at ./docs/sop.md` 
+ For common issues, see [Troubleshooting AWS Greenlight for Agents](troubleshooting.md). To remove AWS Greenlight, see [Cleaning up AWS Greenlight for Agents](clean-up.md).