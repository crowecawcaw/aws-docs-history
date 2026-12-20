

# Submitting custom findings

In addition to the findings from its own scans, AWS Continuum can validate and remediate security findings that you bring from other sources. These sources include static analysis tools, other scanners, and manual or AI-assisted code reviews. These are called *custom findings*. When you submit a custom finding to an environment, AWS Continuum checks it against the environment's source code and context. If AWS Continuum confirms the finding, you get an issue and a remediation for it, the same as for a finding from an AWS Continuum scan.

You can submit a custom finding in the AWS Continuum console or with the `CreateCodeFinding` API. Each request submits one finding. A custom finding is an Open Cybersecurity Schema Framework (OCSF) 1.9.0 document. In the console, you can enter the finding in a form, and AWS Continuum builds the document for you.

AWS Continuum records custom findings with the type `CUSTOMER_CODE_VULN`. Findings from AWS Continuum scans have the type `CONTINUUM_CODE_VULN`. In the console, custom findings show **Submitted by you** in the **Source** column.

## Prerequisites
<a name="cv-submitting-findings-prerequisites"></a>

Before you submit a custom finding, make sure that you have the following:
+ An environment with a configured code source. For more information about setting up an environment, see [Getting started with code vulnerabilities](cv-getting-started.md).
+ A successful build that contains the repository that the finding refers to. AWS Continuum creates a build when it scans the environment. For more information about scans, see [Triggering a scan](cv-triggering-scan.md).
+ Permission to submit custom findings. For the console, see [Allowing users to access the AWS Continuum console](security_iam_id-based-policy-examples.md#security_iam_id-based-policy-examples-console). For the API, see [Allowing users to submit custom findings](security_iam_id-based-policy-examples.md#security_iam_id-based-policy-examples-submit-findings).

## Submitting a custom finding in the console
<a name="cv-submitting-findings-console"></a>

You can describe the finding in a form, or paste an OCSF document.

**To submit a custom finding with the form**

1. Open the AWS Continuum console at [https://console.aws.amazon.com/continuum/](https://console.aws.amazon.com/continuum/).

1. In the navigation pane, choose **Environments**, and then choose the environment name.

1. Choose the **Findings** tab.

1. Choose **Create custom finding**.

1. Choose **Form**.

1. For **Title**, summarize the security problem.

1. For **Severity**, choose the severity that you're reporting. If you don't know the severity, choose **Unknown**.

1. For **Identifier**, choose **CWE**, **CVE**, or **Advisory**, and then enter the identifier:
   + For a CWE, enter `CWE` followed by a hyphen and digits, for example `CWE-89`.
   + For a CVE, enter `CVE`, a four-digit year, and at least four digits, for example `CVE-2024-12345`.
   + For an advisory, enter the identifier exactly as its producer supplied it, for example `GHSA-5mrr-rgp6-x4gr`.

1. For **File path**, enter the path of the affected file in your source. For more information about the path format, see [Specifying the file path](#cv-submitting-findings-file-path).

1. (Optional) For **Description**, describe the problem and how it affects your application.

1. (Optional) Expand **Location and remediation**. Enter the **Start line** and **End line** of the affected code, and describe how to fix the problem in **Recommended fix**.

1. Choose **Create custom finding**.

The console opens the finding's details page and shows **Custom finding submitted.** The finding's **Lifecycle status** is **Submitted**. To check its progress, refresh the page. For more information about tracking a finding, see [Reviewing custom findings](#cv-submitting-findings-reviewing).

**To submit a custom finding as an OCSF document**

1. Open the AWS Continuum console at [https://console.aws.amazon.com/continuum/](https://console.aws.amazon.com/continuum/).

1. In the navigation pane, choose **Environments**, and then choose the environment name.

1. Choose the **Findings** tab.

1. Choose **Create custom finding**.

1. Choose **JSON**.

1. In **Finding JSON document**, paste an OCSF 1.9.0 document. To start from a template, expand **Schema reference** and choose **Copy example**. For more information about the document requirements, see [Preparing an OCSF document](#cv-submitting-findings-ocsf).

1. Fix any errors that the editor shows, and then choose **Create custom finding**.

## Submitting a custom finding with the API
<a name="cv-submitting-findings-api"></a>

To submit a custom finding with the AWS Command Line Interface (AWS CLI), save the OCSF document to a file named `finding.json`. Then run the following AWS CLI command.

```bash
PROMPT> aws continuum create-code-finding \
    --environment-id {{environment-id}} \
    --ocsf-document file://finding.json \
    --client-token {{client-token}}
```

In the command, make the following replacements:
+ Replace {{environment-id}} with the ID of your environment.
+ Replace {{client-token}} with a unique value for this request.

A successful response contains the `findingId`, `findingArn`, `title`, `createdAt`, and a `status` of `SUBMITTED`.

For more information about the command options, see [create-code-finding](https://docs.aws.amazon.com/cli/latest/reference/continuum/create-code-finding.html) in the *AWS CLI Command Reference*.

The client token makes the request idempotent. If you retry a request with the same token, AWS Continuum doesn't create another finding. If you use the same client token with a different document, AWS Continuum returns `ConflictException`. To submit the same finding again, for example after you change focus mode, use a new client token. AWS Continuum doesn't use `finding_info.uid` to detect repeated submissions.

To submit several findings, call `CreateCodeFinding` once for each finding. The following Python example uses the AWS SDK for Python (Boto3). It reads a file named `findings.jsonl` that contains one OCSF document per line, and submits each document. It uses each finding's `finding_info.uid` as the client token. This lets you safely run the script again after a failure. The SDK retries throttled requests. The script reports any request that still fails and continues with the next finding.

In the example, replace {{region}} with your AWS Region and {{environment-id}} with the ID of your environment.

```python
import json
import boto3
from botocore.config import Config
from botocore.exceptions import ClientError

client = boto3.client(
    "continuum",
    region_name="{{region}}",
    config=Config(retries={"mode": "adaptive", "max_attempts": 10}),
)

with open("findings.jsonl") as findings:
    for line in findings:
        document = json.loads(line)
        source_id = document["finding_info"]["uid"]
        try:
            response = client.create_code_finding(
                environmentId="{{environment-id}}",
                ocsfDocument=document,
                clientToken=source_id,
            )
            print(source_id, response["findingId"])
        except client.exceptions.ValidationException as error:
            print(source_id, "invalid document:", error.response.get("fieldList"))
        except client.exceptions.ConflictException:
            print(source_id, "client token already used with a different document")
        except ClientError as error:
            print(source_id, "request failed:", error.response["Error"]["Code"])
```

For more information about the method, see [create\_code\_finding](https://docs.aws.amazon.com/boto3/latest/reference/services/continuum/client/create_code_finding.html) in the *AWS SDK for Python (Boto3) API Reference*.

We recommend that you submit a small set of findings first, and then review the results before you submit the rest.

## Preparing an OCSF document
<a name="cv-submitting-findings-ocsf"></a>

AWS Continuum accepts OCSF 1.9.0 documents in the following classes:
+ **Vulnerability Finding** (`class_uid` `2002`)
+ **Application Security Posture Finding** (`class_uid` `2007`)

AWS Continuum validates the document when you submit it. A document must meet the following requirements:
+ Both classes require `activity_id`, `category_uid`, `class_uid`, `finding_info`, `metadata`, `severity_id`, `time`, and `type_uid`. Class `2002` also requires `vulnerabilities`.
+ `finding_info.uid` and `metadata.product.name` must not be empty.
+ `metadata.version` must be `1.9.0`.
+ Set `metadata.profiles` to an empty array when no OCSF profiles apply. If you omit `metadata.profiles`, the document must also contain the `cloud` and `osint` attributes.
+ Each vulnerability must contain exactly one of `cwe`, `cve`, or `advisory`, with a `uid` that isn't empty.
+ The document must identify the affected code in `vulnerabilities[0].affected_code[0].file`, including `name` and `type_id`. Specify `type_id` `1` for a regular file. Provide `path`, or a file name that AWS Continuum can match.
+ The compact serialized document must be 262,144 UTF-8 bytes (256 KiB) or smaller.

To help AWS Continuum process the finding, also include a description in `finding_info.desc`, and the affected lines in `start_line` and `end_line` of `affected_code`.

**Example – Minimal Vulnerability Finding document**  

```json
{
  "class_uid": 2002,
  "category_uid": 2,
  "activity_id": 1,
  "type_uid": 200201,
  "time": 1792022400000,
  "severity_id": 0,
  "metadata": {
    "version": "1.9.0",
    "product": {
      "name": "{{tool-name}}"
    },
    "profiles": []
  },
  "finding_info": {
    "uid": "{{source-finding-id}}",
    "title": "SQL injection in order lookup",
    "desc": "The order ID from the request is concatenated into a SQL query."
  },
  "vulnerabilities": [
    {
      "cwe": {
        "uid": "CWE-89"
      },
      "affected_code": [
        {
          "file": {
            "name": "db.ts",
            "path": "payments/src/db.ts",
            "type_id": 1
          },
          "start_line": 42,
          "end_line": 44
        }
      ]
    }
  ]
}
```

For more information about the OCSF classes and attributes, see the [OCSF 1.9.0 schema](https://schema.ocsf.io/1.9.0/) on the OCSF website.

### Specifying the file path
<a name="cv-submitting-findings-file-path"></a>

AWS Continuum uses the file path to match a custom finding to a repository in a successful build. Specify the path as follows:
+ Use forward slashes. AWS Continuum doesn't match paths that contain backslashes, empty path segments, or `.` or `..` segments.
+ If the build contains one repository, specify the path from the root of the repository, for example `src/db.ts`.
+ If the build contains several repositories, begin the path with the repository name, for example `payments/src/db.ts`.

## Reviewing custom findings
<a name="cv-submitting-findings-reviewing"></a>

**To review custom findings**

1. Open the AWS Continuum console at [https://console.aws.amazon.com/continuum/](https://console.aws.amazon.com/continuum/).

1. In the navigation pane, choose **Environments**, and then choose the environment name.

1. Choose the **Findings** tab.

1. (Optional) To show only custom findings, for the source filter, choose **Submitted by you**. To search, enter a title, ID, severity, or status in **Find findings**.

1. Choose the finding title to open its details.

Search, sorting, and counts include only findings that the console has loaded. When **Load more** appears, choose it to include additional findings.

The details page shows the finding's **Source**, **Product name**, **Reported severity**, and **Lifecycle status**, along with the description, CWE, and affected code that you submitted. When AWS Continuum associates the finding with an issue, choose **View issue** in **Associated issue** to open it. The issue lists the finding in **Contributing findings**. For more information about issues, see [Viewing discovered issues](cv-viewing-issues.md).

To save the finding's details as a JSON file, choose **Download finding**.

To check a custom finding with the API, call `GetCodeFinding`. To list findings, call `ListCodeFindings`. Custom findings have the type `CUSTOMER_CODE_VULN`.

### Findings that are not actionable
<a name="cv-submitting-findings-not-actionable"></a>

A **Lifecycle status** of **Not actionable** means that AWS Continuum didn't associate the finding with an issue. For example, the finding might not describe a security vulnerability in the code at the location that it names. Or the file that it names might not be in the environment's latest build. The console doesn't show the reason. To see it, call `GetCodeFinding` and check `discardReason` and `statusMessage`.

If the file path is wrong, correct it as described in [Specifying the file path](#cv-submitting-findings-file-path), and then submit the finding again. With the API, use a new client token.

## How AWS Continuum processes custom findings
<a name="cv-submitting-findings-processing"></a>

AWS Continuum processes a custom finding when it can match the finding's repository to a successful build. You don't need to queue a scan if a successful build already contains the repository. If no successful build contains the repository yet, the finding stays **Submitted** until the next successful build. If that build doesn't contain the repository either, AWS Continuum discards the finding with the reason `SOURCE_REPO_NOT_FOUND`.

A custom finding has one of the following lifecycle statuses. The console label is shown first, followed by the API value.
+ **Submitted** (`SUBMITTED`) – AWS Continuum accepted the finding and hasn't processed it yet.
+ **Validating** (`VALIDATING`) – AWS Continuum is processing the finding.
+ **Confirmed** (`CONFIRMED`) – AWS Continuum confirmed the finding and associated it with an issue. In the API, `createdIssueId` identifies the issue.
+ **Not actionable** (`DISCARDED`) – AWS Continuum didn't associate the finding with an issue.
+ **Not pursued · Below focus mode** (`NOT_PURSUED`) – The environment uses **Focused** mode and the finding's severity is **Informational**, **Low**, or **Medium**.

**Confirmed**, **Not actionable**, and **Not pursued** are final. After AWS Continuum associates a finding with an issue, the issue tracks remediation and the finding's status doesn't change.

If a custom finding describes the same vulnerability as an open issue that was created from another custom finding, AWS Continuum adds the finding to that issue instead of creating another one. The finding's status is **Confirmed**, **Associated issue** links to the existing issue, and the issue lists the finding in **Contributing findings**.

AWS Continuum assigns each issue a severity from its own assessment of likelihood and impact. An issue's severity can differ from the severity that you reported. The issue's **Risk assessment** explains the rating.

Focus mode also applies to the custom findings that you submit. The issue budget doesn't apply to them. For more information about focus mode and the issue budget, see [Controlling which findings AWS Continuum pursues](cv-focus-mode-issue-budget.md).

The rules for closing an issue after you merge its fix also apply to issues created from custom findings. For more information about how issues close, see [Issue closure after merging a fix](cv-viewing-patches.md#cv-viewing-patches-merge-closure).