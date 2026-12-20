

# Exporting AWS Data Exchange asset revisions to an S3 bucket as a provider (console)

**Important**  
End of support notice: On February 28, 2028, AWS will end support for AWS Data Exchange. AWS Data Exchange will not accept new subscribers after January 15, 2027. Existing customers can continue to use AWS Data Exchange until February 28, 2028. After that date, you will no longer be able to access AWS Data Exchange resources. AWS recommends [Data as a Service (DaaS) on AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/userguide/daas-products.html) as an alternative. For more information, see [AWS Data Exchange end of support](https://docs.aws.amazon.com/data-exchange/latest/userguide/data-exchange-end-of-support.html).

As a provider of AWS Data Exchange data products, you can use the AWS Data Exchange console to export AWS Data Exchange assets to an S3 bucket using the following instructions.

**To export a revision to an S3 bucket as a provider (console)**

1. Open your web browser and sign in to the [AWS Data Exchange console](https://console.aws.amazon.com/dataexchange).

1. In the left side navigation pane, for **Publish data**, choose **Owned data sets**.

1. In **Owned data sets**, choose the product that has the revision you want to export.

1. Navigate to the **Products** tab to make sure that the data set is associated with a published product.

1. On the **Revisions** tab, choose the revision.

1. For the **Imported assets **section, select the check box next to the asset name.

1. Select **Export actions** and then choose **Export selected assets to Amazon S3**.

1. Follow the prompts in the **Export to Amazon S3** window and then choose **Export**.

   A job is started to export your asset. After the job is finished, the **State** field in the **Jobs** section is updated to **Completed**.