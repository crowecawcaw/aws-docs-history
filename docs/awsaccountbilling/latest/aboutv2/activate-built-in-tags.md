

# Activating AWS-generated tags cost allocation tags

Management account owners can activate the AWS-generated tags in the Billing and Cost Management console. When a management account owner activates the tag, it's also activated for all member accounts. This tag is visible only in the Billing and Cost Management console and reports.

**Note**  
You can activate the `createdBy` tag in the Billing and Cost Management console. This tag is available in specific AWS Regions. For more information, see [Using AWS-generated tags](aws-tags.md).

<a name="activate-built-in-tag"></a>

**To activate the AWS-generated tags**

1. Sign in to the AWS Management Console and open the AWS Billing and Cost Management console at [https://console.aws.amazon.com/costmanagement/](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, choose **Cost allocation tags**.

1. Under **AWS-generated cost allocation tags**, choose the `createdBy` tag.

1. Choose **Activate**.

The status changes immediately. AWS Cost Explorer, Data Exports, and the AWS Cost and Usage Report show the change after their next data refresh, which can take up to 24 hours.