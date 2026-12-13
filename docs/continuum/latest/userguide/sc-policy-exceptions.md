

# Managing policy exceptions

**Note**  
AWS Continuum for software supply chain is in preview release and is subject to change.

A policy exception suppresses specific rules of one policy for packages that match one package identity. An exception in AWS Continuum for software supply chain never allows a package by itself. It only suppresses rules, and other rules still apply to that package. An exception needs a justification and an expiry. For the concepts that this topic uses, see [Policy exceptions](sc-concepts.md#sc-concepts-exceptions). For the policy that an exception references, see [Managing supply chain policies](sc-policies.md).

You manage exceptions with the AWS Command Line Interface (AWS CLI). Each `aws continuum` command in this topic calls one configuration operation of the Continuum for software supply chain API. For the Regions where Continuum for software supply chain is available, see [Regions and endpoints](software-supply-chain.md#software-supply-chain-regions-endpoints). In the examples, replace {{region}} with one of those Regions, such as `us-east-1`.

## Before you begin
<a name="sc-policy-exceptions-before"></a>

An exception references one policy. This can be your customer managed policy or the service-managed malicious-package baseline. An exception has the following members, and all six are required:
+ `name` – A name for the exception.
+ `policyArn` – The Amazon Resource Name (ARN) of the policy that the exception references, in the same account and AWS Region.
+ `ruleIds` – The rule IDs that the exception suppresses. Every rule ID must exist in the referenced policy. Otherwise, the command to create the exception returns a `ValidationException`.
+ `package` – The package identity that the exception applies to. It has an ecosystem, a name, and optionally a version or version range.
+ `justification` – The reason for the exception.
+ `expiresAt` – The expiry time. It must be in the future and can be up to 365 days after you first create the exception.

Continuum for software supply chain judges the expiry at the time it evaluates a package. After an exception expires, Continuum for software supply chain no longer suppresses the rules that the exception names.

### Exceptions on the malicious-package baseline
<a name="sc-policy-exceptions-before-baseline"></a>

An exception can target the malicious-package baseline. The baseline is a service-managed policy with the managed policy ID `malicious` and a single rule with the rule ID `malicious-package`. You read the baseline with the `aws continuum get-supply-chain-managed-policy --region {{region}} --id malicious` command, which calls the `GetSupplyChainManagedPolicy` operation. For the steps, see [Service-managed policies](sc-policies.md#sc-policies-viewing-service-managed).

Before you create an exception on the baseline, read the warning in [Exception for the baseline](#sc-policy-exceptions-creating-baseline).

## Creating an exception
<a name="sc-policy-exceptions-creating"></a>

You can create an exception in the console or with the AWS CLI. For the console steps, see [Creating an exception using the console](#sc-policy-exceptions-creating-console). To create an exception with the AWS CLI, use the `create-supply-chain-policy-exception` command, which calls the `CreateSupplyChainPolicyException` operation. Save the six required fields of the exception in a JSON file, and pass the file with the `--exception` option. The AWS CLI examples that follow show the file and the command. If a create would raise the number of active exceptions on a rule above the per-rule quota, the command returns a `ValidationException`. For the quota, see [Quotas](#sc-policy-exceptions-limits).

As when you create a policy, if the AWS CLI retries the command, the retry returns the exception that the first attempt created. For more information, see [Creating a policy](sc-policies.md#sc-policies-creating).

You can pass the `--tags` option, as in `--tags {{key1}}={{value1}},{{key2}}={{value2}}`, to tag the exception as you create it. For the permissions that control access to Continuum for software supply chain, see [Identity and access management for AWS Continuum](security-iam.md). For tagging, see [Tagging software supply chain resources](sc-tagging.md).

### Creating an exception using the console
<a name="sc-policy-exceptions-creating-console"></a>

**To create an exception using the console**

1. Open the AWS Continuum console at [https://console.aws.amazon.com/continuum/](https://console.aws.amazon.com/continuum/).

1. In the navigation pane, expand **Software supply chain**, and then choose **Overview**.

1. Choose the **Exceptions** tab, and then choose **Create exception**.

   You can also start from the **Rules** tab, from a policy page, or from a **Blocked** or **Audit** decision.

1. On the **Create exception** page, under **Details**, for **Exception name**, enter a name. For **Policy**, choose the policy. The default is your custom policy, or the **AWS baseline** if you have no custom policy. For **Rules to skip**, choose the rules.

   The exception name and the policy stay fixed after you create the exception.

1. Under **Package**, select the **Ecosystem**, enter the **Package name**, and select the **Versions**. The default for **Versions** is **All versions**.

1. Under **Justification and expiration**, optionally enter a **Ticket ID**. Enter a **Justification**. For **Expires (UTC)**, choose a date up to 365 days from now. There's no default date. The exception ends at 00:00 UTC on that date.

1. Choose **Create exception**.

   The console returns to the page that you started from and displays **Exception created**.

Every field except **Ticket ID** is required. For the number of active exceptions that a rule can have, see [Quotas](#sc-policy-exceptions-limits).

To create an exception for the malicious-package baseline, choose **AWS baseline** for **Policy**. The form warns that the exception lets a known malicious package install. For the risk, see [Exceptions on the malicious-package baseline](#sc-policy-exceptions-before-baseline). You can also start from a decision: on the **Decisions** tab, open a **Blocked** decision whose reason is **Known malicious package**, and then choose **Create exception**. The form is prefilled, so you enter the **Exception name**, the **Justification**, and **Expires (UTC)**.

### Exception for a customer rule
<a name="sc-policy-exceptions-creating-customer"></a>

The following exception suppresses the `deny-high-severity` rule of a customer managed policy for one version of a package. The `policyArn` references the customer managed policy.

Save the following as `exception.json`:

```json
{
  "name": "allow-left-pad-temporarily",
  "policyArn": "arn:aws:continuum:us-east-1:111122223333:supply-chain-policy/{{policy-id}}",
  "ruleIds": ["deny-high-severity"],
  "package": {
    "ecosystem": "npm",
    "name": "left-pad",
    "version": "1.3.0"
  },
  "justification": "Temporary allowance while we remediate the finding.",
  "expiresAt": "2027-01-15T00:00:00Z"
}
```

Create the exception. The output includes the exception's ID and its status:

```bash
PROMPT> aws continuum create-supply-chain-policy-exception \
    --region {{region}} \
    --exception file://exception.json
{
  "id": "{{exception-id}}",
  "arn": "{{exception-arn}}",
  "exception": {
    "name": "allow-left-pad-temporarily",
    ...
  },
  "status": "ACTIVE",
  "createdAt": "{{timestamp}}",
  "updatedAt": "{{timestamp}}"
}
```

**Note**  
If you receive errors when you run AWS CLI commands, see [Troubleshooting errors for the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-troubleshooting.html) in the *AWS CLI User Guide*. Also, make sure that you're using the most recent AWS CLI version.

### Exception for the baseline
<a name="sc-policy-exceptions-creating-baseline"></a>

The following exception targets the malicious-package baseline. The `policyArn` references the managed policy ID `malicious`, and `ruleIds` lists the one rule, `malicious-package`.

Save the following as `baseline-exception.json`:

```json
{
  "name": "allow-flagged-internal-build",
  "policyArn": "arn:aws:continuum:us-east-1:111122223333:supply-chain-managed-policy/malicious",
  "ruleIds": ["malicious-package"],
  "package": {
    "ecosystem": "npm",
    "name": "example-internal-package",
    "version": "2.0.1"
  },
  "justification": "Confirmed safe after review of the flagged internal build.",
  "expiresAt": "2027-01-15T00:00:00Z"
}
```

Create the exception:

```bash
PROMPT> aws continuum create-supply-chain-policy-exception \
    --region {{region}} \
    --exception file://baseline-exception.json
{
  "id": "{{exception-id}}",
  "arn": "{{exception-arn}}",
  "exception": {
    "name": "allow-flagged-internal-build",
    ...
  },
  "status": "ACTIVE",
  "createdAt": "{{timestamp}}",
  "updatedAt": "{{timestamp}}"
}
```

**Warning**  
An active exception on the malicious-package baseline lets the package that it names install even though the package is known to be malicious. The exception applies only to that package and to the `malicious-package` rule, and it expires after the time you set, up to 365 days. You can't turn off or audit the baseline, so an exception on the baseline is the only way to let a specific package install when the baseline matches it.

## Viewing and listing exceptions
<a name="sc-policy-exceptions-viewing"></a>

To read one exception, pass its ID to the `get-supply-chain-policy-exception` command, which calls the `GetSupplyChainPolicyException` operation. The output holds the same fields as the output of the create command, together with the computed status:

```bash
PROMPT> aws continuum get-supply-chain-policy-exception \
    --region {{region}} \
    --id {{exception-id}}
{
  "id": "{{exception-id}}",
  "arn": "{{exception-arn}}",
  "exception": {
    "name": "allow-left-pad-temporarily",
    ...
  },
  "status": "ACTIVE",
  "createdAt": "{{timestamp}}",
  "updatedAt": "{{timestamp}}"
}
```

An unknown ID returns a `ResourceNotFoundException`.

To list the exceptions in your account, use the `list-supply-chain-policy-exceptions` command, which calls the `ListSupplyChainPolicyExceptions` operation. The list takes no filters. The AWS CLI pages through the results automatically. To control paging, use the `--max-items` and `--starting-token` options. Each entry has the `id`, `arn`, `name`, `policyArn`, `ruleIds`, `status`, `expiresAt`, `createdAt`, and `updatedAt` fields:

```bash
PROMPT> aws continuum list-supply-chain-policy-exceptions --region {{region}}
{
  "exceptions": [
    {
      "id": "{{exception-id}}",
      "arn": "{{exception-arn}}",
      "name": "allow-left-pad-temporarily",
      "policyArn": "arn:aws:continuum:us-east-1:111122223333:supply-chain-policy/{{policy-id}}",
      "ruleIds": ["deny-high-severity"],
      "status": "ACTIVE",
      "expiresAt": "2027-01-15T00:00:00Z",
      "createdAt": "{{timestamp}}",
      "updatedAt": "{{timestamp}}"
    }
  ]
}
```

### Viewing exceptions using the console
<a name="sc-policy-exceptions-viewing-console"></a>

**To view an exception using the console**

1. Open the AWS Continuum console at [https://console.aws.amazon.com/continuum/](https://console.aws.amazon.com/continuum/).

1. In the navigation pane, expand **Software supply chain**, and then choose **Overview**.

1. Choose the **Exceptions** tab, and then choose the name of the exception.

   The exception page shows **Details** and **Justification**.

The console shows the status of an exception as **Active**, **Expires soon**, or **Expired**. An active exception with less than 7 days left shows **Expires soon**.

### Status and expiry
<a name="sc-policy-exceptions-viewing-status"></a>

Continuum for software supply chain computes the status of an exception, `ACTIVE` or `EXPIRED`, from its `expiresAt` time, judged when it evaluates a package. For what the status means, see [Scope, expiry, and status](sc-concepts.md#sc-concepts-exceptions-scope).

Continuum for software supply chain keeps an exception until you delete it, or for 45 days after it expires. After 45 days, Continuum for software supply chain removes the expired exception.

## Updating an exception
<a name="sc-policy-exceptions-updating"></a>

To change an active exception, use the `update-supply-chain-policy-exception` command, which calls the `UpdateSupplyChainPolicyException` operation. The `name` and `policyArn` in the file must match the existing exception. The exception ID, ARN, and tags don't change.

**Note**  
You can't update an expired exception. The command returns a `ConflictException` with the following message: `Expired policy exception '<id>' cannot be updated. Create a new exception instead.` To change an expired exception, create a new one.

For example, to change the justification of the exception from [Exception for a customer rule](#sc-policy-exceptions-creating-customer), save the following as `exception.json`:

```json
{
  "name": "allow-left-pad-temporarily",
  "policyArn": "arn:aws:continuum:us-east-1:111122223333:supply-chain-policy/{{policy-id}}",
  "ruleIds": ["deny-high-severity"],
  "package": {
    "ecosystem": "npm",
    "name": "left-pad",
    "version": "1.3.0"
  },
  "justification": "Temporary allowance while we roll out the patched version.",
  "expiresAt": "2027-01-15T00:00:00Z"
}
```

Update the exception:

```bash
PROMPT> aws continuum update-supply-chain-policy-exception \
    --region {{region}} \
    --id {{exception-id}} \
    --exception file://exception.json
{
  "id": "{{exception-id}}",
  "arn": "{{exception-arn}}",
  "exception": {
    "name": "allow-left-pad-temporarily",
    ...
  },
  "status": "ACTIVE",
  "createdAt": "{{timestamp}}",
  "updatedAt": "{{timestamp}}"
}
```

### Updating an exception using the console
<a name="sc-policy-exceptions-updating-console"></a>

**To update an exception using the console**

1. Open the AWS Continuum console at [https://console.aws.amazon.com/continuum/](https://console.aws.amazon.com/continuum/).

1. In the navigation pane, expand **Software supply chain**, and then choose **Overview**.

1. Choose the **Exceptions** tab, and then choose the name of the exception.

1. Choose **Edit exception**.

1. Change **Rules to skip**, **Package**, **Versions**, **Ticket ID**, **Justification**, or **Expires (UTC)**. The **Exception name** and **Policy** are read-only.

1. Choose **Save changes**.

   The console displays **Exception saved**.

You can edit only an active exception. To change an expired exception, create a new one.

### What you can change
<a name="sc-policy-exceptions-updating-changes"></a>

An update can change some parts of an active exception but not others:

You can  
+ Change the rules that the exception suppresses.
+ Change the package.
+ Change the justification and the expiry.

You can't  
+ Change the name or the referenced policy. To change either one, create a new exception.

## Deleting an exception
<a name="sc-policy-exceptions-deleting"></a>

To delete an exception, pass its ID to the `delete-supply-chain-policy-exception` command, which calls the `DeleteSupplyChainPolicyException` operation. The command returns no output.

```bash
PROMPT> aws continuum delete-supply-chain-policy-exception \
    --region {{region}} \
    --id {{exception-id}}
```

After you delete an exception, later package decisions no longer consider it. Deleting an exception also frees its slot for each rule it covers under the per-rule quota. Expired exceptions don't count toward that quota.

Deleting an exception ID that doesn't exist succeeds. If the exception changes while the delete is in progress, the command returns a `ConflictException`.

### Deleting an exception using the console
<a name="sc-policy-exceptions-deleting-console"></a>

**To delete an exception using the console**

1. Open the AWS Continuum console at [https://console.aws.amazon.com/continuum/](https://console.aws.amazon.com/continuum/).

1. In the navigation pane, expand **Software supply chain**, and then choose **Overview**.

1. Choose the **Exceptions** tab, and then choose the name of the exception.

1. Choose **Delete exception**.

1. In the confirmation prompt, choose **Delete**. You don't need to enter any text.

   The console displays **Exception deleted**.

## Quotas
<a name="sc-policy-exceptions-limits"></a>

Exceptions have the following quota during the preview:
+ 10 active exceptions for each policy rule. The 11th `create-supply-chain-policy-exception` command for the same rule returns a `ValidationException`.

Expired exceptions don't count toward this quota, and deleting an active exception frees a slot. You can't increase this quota during the preview. For more information about quotas, see [AWS Continuum quotas](quotas.md).