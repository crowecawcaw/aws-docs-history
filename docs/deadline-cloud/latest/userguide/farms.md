

# Deadline Cloud farms

With a Deadline Cloud farm, you can manage users and project resources. A *farm* is a where your project resources are located. Your farm consists of queues and fleets. A *queue* is where submitted jobs are located and scheduled to be rendered. A * fleet* is a group of worker nodes that run tasks to complete jobs. After you create a farm, you can create queues and fleets to meet your project's needs.

A farm is a regional resource. Its queues, fleets, and jobs are all in the farm's AWS Region, which is the farm's home Region. To render in more than one Region, you can configure a service-managed fleet to run workers in additional Regions while the farm and its queues stay in the home Region. For more information, see [Multi-Region fleets](smf-multi-region.md). You can also create a farm in each Region. For help choosing between the two, see [Global rendering across AWS Regions](https://docs.aws.amazon.com/deadline-cloud/latest/developerguide/multi-region.html) in the *Deadline Cloud Developer Guide*.

## Create a farm
<a name="create-farm"></a>

1. From the [Deadline Cloud console](https://console.aws.amazon.com/deadlinecloud/home), choose **Go to Dashboard**. 

1. In the Farms section of the Deadline Cloud dashboard, choose **Actions** → **Create farm**.

   1.  Alternatively, in the left side panel choose **Farms and other resources**, then choose **Create Farm**.

1. Add a **Name** for your farm.

1. For **Description**, enter the farm description. A clear description can help you quickly identify your farm's purpose.

1. (Optional) By default, your data is encrypted with a key that AWS owns and manages for your security. You can choose **Customize encryption settings (advanced)** to use an existing key or to create a new one that you manage.

   If you choose to customize encryption settings using the checkbox, enter a AWS KMS ARN, or create a new AWS KMS by choosing **Create new KMS key**.

   You can't change the farm's key after you create the farm. If you choose a customer managed key and want to use multi-Region fleets in the farm, choose a multi-Region key, which has a key ID that starts with `mrk-`. For more information, see [Requirements and limitations](smf-multi-region.md#smf-multi-region-requirements).

1. (Optional) For **Cost scale factor**, enter a value to adjust how costs are displayed in the usage explorer and budget manager. Values less than 1 represent discounts, values greater than 1 represent premiums, and 1 (the default) leaves costs unchanged. For more information, see [Adjust usage explorer and budget estimates with the cost scale factor](using-usage-explorer.md#cost-scale-factor).

1. (Optional) Choose **Add new tag** to add one or more tags to your farm.

1. Choose **Create farm**. After creation, your farm displays.