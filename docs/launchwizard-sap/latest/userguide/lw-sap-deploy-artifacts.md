

# Repeat deployments using deployment artifacts

When you deploy an SAP application with Launch Wizard for SAP and set `SaveDeploymentArtifacts` to `Yes`, Launch Wizard for SAP creates a AWS CloudFormation template and associated configuration scripts from the successful deployment. These artifacts are stored in the Amazon S3 bucket that you specify. You can use these artifacts to repeat the deployment using AWS CloudFormation directly, AWS Service Catalog, or third-party tools such as ServiceNow, Jira, or Terraform.

## How it works
<a name="_how_it_works"></a>

Launch Wizard for SAP creates a default Launch Wizard portfolio in AWS Service Catalog and a product for each deployment. The product name corresponds to the Launch Wizard for SAP deployment name. The artifacts include:
+ A root AWS CloudFormation template that provisions the same infrastructure and configuration as the original deployment.
+ Application configuration scripts that configure the operating system and SAP software.
+ A point-in-time snapshot of the deployment code, which you can use as-is for consistent repeated deployments or as a baseline to customise.

To enable artifact creation, set `SaveDeploymentArtifacts` to `Yes` and provide a `DeploymentArtifactsS3Uri` when creating the deployment. For information about the required IAM permissions, see [IAM roles and permissions](lw-sap-prerequisites-iam.md).

## Launch using AWS Service Catalog
<a name="launch_using_shared_aws_service_catalog"></a>

After Launch Wizard for SAP creates the Service Catalog product, you can launch it from the AWS Service Catalog console.

1. Open the [AWS Service Catalog console](https://console.aws.amazon.com/servicecatalog).

1. In the navigation pane, choose **Products**.

1. Locate the product that corresponds to your Launch Wizard for SAP deployment name.

1. Choose **Launch product** and provide the required parameters.

For more information, see [Launching a product](https://docs.aws.amazon.com/servicecatalog/latest/userguide/enduser-launch.html) in the * AWS Service Catalog User Guide*.

### Create a launch constraint
<a name="_create_a_launch_constraint"></a>

To launch Service Catalog products without using your own IAM credentials, create a launch constraint with a role that has the required permissions. For more information, see [AWS Service Catalog launch constraints](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/constraints-launch.html) in the * AWS Service Catalog Administrator Guide*.

## Launch using AWS CloudFormation
<a name="launch_using_shared_aws_cloudformation"></a>

You can launch AWS CloudFormation stacks directly from the templates that Launch Wizard for SAP saved to Amazon S3.

1. Open the [Amazon S3 console](https://console.aws.amazon.com/s3).

1. Navigate to the S3 bucket and folder you specified in `DeploymentArtifactsS3Uri`.

1. Locate the folder named ` <deployment-name>-<deployment-id> `. This folder contains the AWS CloudFormation templates and configuration scripts.

1. Find the root template file named ` <deployment-name>-<deployment-id>-template.json`.

1. Copy the S3 URL for this file.

1. Open the [AWS CloudFormation console](https://console.aws.amazon.com/cloudformation) and create a stack using the copied URL.

For more information, see [Working with AWS CloudFormation templates](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-guide.html) in the * AWS CloudFormation User Guide*.

## Launch using third-party tools
<a name="_launch_using_third_party_tools"></a>

 AWS Service Catalog integrates with third-party tools for launching products. You can use these integrations to deploy SAP applications from your existing IT service management workflows.
+  **ServiceNow** - Use the AWS Service Catalog Connector for ServiceNow to make Launch Wizard for SAP deployment artifacts available as ServiceNow catalog items. For more information, see [AWS Service Catalog Connector for ServiceNow](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/integrations-servicenow.html) in the * AWS Service Catalog Administrator Guide*.
+  **Jira** - Use the AWS Service Catalog Connector for Jira Service Management to launch deployments from Jira. For more information, see [AWS Service Catalog Connector for Jira Service Management](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/integrations-jiraservicedesk.html) in the * AWS Service Catalog Administrator Guide*.
+  **Terraform** - Use the AWS Service Catalog Terraform reference engine to provision Launch Wizard for SAP deployment artifacts with Terraform. For more information, see [Getting started with Terraform](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/getstarted-Terraform.html) in the * AWS Service Catalog Administrator Guide*.