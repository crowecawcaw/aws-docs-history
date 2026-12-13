

AWS Migration Hub and AWS Application Discovery Service retire on March 31, 2027. To keep your migrations moving forward, move to AWS Transform. With AWS Transform, you can accelerate and simplify transforming infrastructure, applications, and code by using AI agents. For more information about AWS Transform, see [AWS Transform](https://aws.amazon.com/transform) on the AWS website.

# Automation runs in AWS Migration Hub

**Note**  
The AWS Migration Hub Automation feature is in preview release. It is available in US East (N. Virginia). To use this feature, you must set your AWS Region to US East (N. Virginia). You must also set the AWS Migration Hub home Region to US East (N. Virginia). For instructions on how to set the AWS Migration Hub home Region, see [.](home-region.md)  
This is pre-release documentation. Both the AWS Migration Hub Automation feature and the documentation are subject to change.

An automation run is an execution of a managed or custom automation unit. You can run the same automation unit more than once. You can manually specify the same input values or different input values for the different runs of an automation unit. You can also create duplicate runs. A duplicate run uses the same input values that you specified for the run from which you created the duplicate.

**To start an automation run**

1. Sign in to the AWS Management Console and open the Migration Hub console at [https://console.aws.amazon.com/migrationhub/](https://console.aws.amazon.com/migrationhub/). 

1. In the left navigation pane, under **Automate**, choose **Automation units**.

1. Choose the name of the automation unit that you want to run.

1. On the details page of the automation unit, in the **Service role** section, choose **Attach role**.

1. At the top of the page, choose **Run automation**.

**To view automation runs**

1. Sign in to the AWS Management Console and open the Migration Hub console at [https://console.aws.amazon.com/migrationhub/](https://console.aws.amazon.com/migrationhub/). 

1. In the left navigation pane, under **Automate**, choose **Automation runs**.

1. To see the details of an automation run, choose the name of the run in the table that lists all runs.

**To create a duplicate run**

1. Sign in to the AWS Management Console and open the Migration Hub console at [https://console.aws.amazon.com/migrationhub/](https://console.aws.amazon.com/migrationhub/). 

1. In the left navigation pane, under **Automate**, choose **Automation runs**.

1. Choose the name of the run in the table that lists all runs.

1. On the automation run's details page, choose **Create duplicate run**.