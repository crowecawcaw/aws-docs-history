

# Getting started with code vulnerabilities

AWS Continuum scans your code sources for security vulnerabilities.

Before you connect a code source, check that your repositories contain supported source files outside the excluded folders. For more information, see [Supported languages and source files](cv-supported-languages.md).

To start using AWS Continuum for code vulnerabilities, use a GitHub, GitLab, or Amazon S3 integration. If you don't have an integration, create one. Then create an environment that uses the integration. An integration connects AWS Continuum to your code source. An environment uses the integration to scan your code. This topic walks through connecting a code source, creating an environment, and following your first scan. When you finish, your environment has run its first scan, and you can review the results on the **Findings** and **Issues** tabs.

By default, you can add up to 10 code repositories to an environment across all of its integrations. Integrations and environments are subject to additional quotas. For more information about quotas and requesting an increase, see [AWS Continuum quotas](quotas.md).

## Connecting a code source
<a name="cv-getting-started-enable"></a>

If you already have an integration, continue to [Creating an environment](#cv-getting-started-s3-environment).

Otherwise, create an integration for your code source. For instructions, see [Integrations](integrations.md):
+ For GitHub, see [GitHub](integrations.md#integrations-github).
+ For GitLab, see [GitLab](integrations.md#integrations-gitlab).
+ For Amazon S3, see [Amazon S3](integrations.md#integrations-s3).

After you create the integration, the console opens **Create environment**. Continue to [Creating an environment](#cv-getting-started-s3-environment).

## Creating an environment
<a name="cv-getting-started-s3-environment"></a>

An environment defines the code sources, scan frequency, and patch delivery settings that AWS Continuum uses to scan your code.

After you create a GitHub, GitLab, or Amazon S3 integration, the console opens **Create environment**.

If you already have an integration, use these steps to open **Create environment**:

**To create an environment**

1. Open the AWS Continuum console at [https://console.aws.amazon.com/continuum/](https://console.aws.amazon.com/continuum/).

1. In the navigation pane, choose **Environments**.

1. Choose **Create environment**.

1. To deliver patches to your code source, keep **Automatically deliver remediation patches** selected. AWS Continuum uploads patches to your Amazon S3 bucket, opens pull requests in your GitHub repositories, or opens merge requests in your GitLab projects.

1. For **Environment name**, enter a name.

1. (Optional) In **Focus mode**, choose which findings AWS Continuum pursues and how many issues each scan can create. For more information, see [Controlling which findings AWS Continuum pursues](cv-focus-mode-issue-budget.md).

1. In **Code sources**, for **Integration**, select the integration that you want to use.

1. Configure the code source:

   1. If you selected a GitHub integration, for **Repositories**, enter the repositories that you want to scan. Enter each repository as `owner/repository`.

   1. If you selected a GitLab integration, for **Projects**, enter the GitLab projects that you want to scan. Enter each project by its path, such as `group/project` or `group/subgroup/project`.

   1. If you selected an Amazon S3 integration, for **Source code base path**, enter the prefix where you uploaded your code. The default is `code/`.

   1. If you selected an Amazon S3 integration and uploaded custom context, enter its prefix in **Knowledge documents base path**. The default is `context/`.

1. Expand **Scan schedule**.

1. In **Scan schedule**, for **Scan frequency**, select one of the following options:
   + **Every day**
   + **Every 2 days**
   + **Every 7 days**
   + **Manual only**

1. (Optional) To change patch delivery or allowed dependency domains, expand **Advanced**.

1. (Optional) Under **Advanced**, select or clear **Automatically deliver remediation patches**.

1. (Optional) Under **Advanced**, for **Allowed dependency domains**, enter additional domains needed to build your code.

1. Choose **Create environment**.

## Following the first scan
<a name="cv-getting-started-first-scan"></a>

After you create the environment, the console opens **Environments**. Creating the environment starts the first build and scan. The selected scan frequency applies to subsequent scans.

**To follow the first scan**

1. On the **Environments** page, find the **Created {{environment-name}}** notification. Choose **View environment details**.

1. Choose the **Scans** tab.

1. On the **Scans** tab, choose the refresh icon (**Refresh scans**) to update the results.

1. Review the **Status** column for the first scan. Refresh the results to check for updates.

When a scan completes successfully, its **Status** changes to **Succeeded**. AWS Continuum might continue processing findings into issues and generating patches after the scan completes.

To follow this processing, choose the **Findings** or **Issues** tab and refresh the results. Open an issue to review its processing status and any available patches.

To stop automatic scans, set **Scan frequency** to **Manual only**. For instructions on changing the scan frequency, see [Triggering a scan](cv-triggering-scan.md).