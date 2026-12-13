

# Transformation Report

After a transformation job finishes, transformation reports are available for both web console and IDE users.
+ **Web console users:** a transformation report is available for each transformed repository. You can download transformation reports from the dashboard or the **Artifacts** tab.
+ **IDE**: download the transformation report from the **AWS Transform Job Plan** window using the download icon.

## Transformation Report tab
<a name="dotnet-report-tab"></a>

The transformation report is an interactive HTML report. It contains in-depth information about the transformation, including the reasons for file changes and actionable error details. The information is arranged in the following hierarchy:
+ Job Information
+ For each solution:
  + Solution Transformation Summary
  + Transformation Overview
  + Projects
  + For each project:
    + Project Summary
    + Build Errors Summary
    + NuGet package changes
    + File Changes
    + Build Errors

For a walk-through of the transformation detail report sections with examples, refer to the blog post [Announcing AWS Transform for .NET detailed transformation reports](https://aws.amazon.com/blogs/dotnet/announcing-aws-transform-for-net-detailed-transformation-reports/).

## Validation & Testing Results tab
<a name="dotnet-report-validation-testing"></a>

This tab shows the results of testing and validation, arranged as follows:
+ Code validation
+ Unit test results
+ Validation results by project
  + API tests (functional equivalence)
  + UI pages (UI equivalence)