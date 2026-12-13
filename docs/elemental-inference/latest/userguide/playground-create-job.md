

# Creating a Smart Cropping job

To submit a Smart Cropping job, use the following procedure. To start an All features preview instead, see [Starting a preview](playground-preview-start.md).

1. Open the Elemental Inference console at [https://console.aws.amazon.com/elemental-inference/](https://console.aws.amazon.com/elemental-inference/).

1. In the navigation pane, choose **Playground**, and then choose **Create job**.

1. Under **Features**, choose **Smart Cropping**.

1. Under **Input settings**, for **Input S3 URI**, enter the Amazon S3 URI of an MP4 file. When you choose the empty field, the console suggests your buckets. The suggestions aren't limited to the console's current AWS Region. To process only part of the video, optionally enter **Start time** and **End time** in HH:MM:SS format.

1. Under **Output settings**, for **Destination**, enter the Amazon S3 folder URI where the output is written.

1. Under **Service role**, if the service role doesn't exist yet, choose **Create service role**. If it exists but doesn't cover the buckets you selected, choose **Update role permissions**. If the console says that it doesn't manage the role, it offers neither option. Before you continue, make sure that the role has the permissions described in [Service role](playground-service-role.md).

1. Choose **Create job**. The job appears in the **Playground Jobs** table.