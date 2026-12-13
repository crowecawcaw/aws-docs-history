

# Receiving query results

**Note**  
The **Results destination in Amazon S3** can't be within the same Amazon S3 bucket as any data source.

The results of the query are located in the **Results settings defaults** section of the **Analysis** tab in the AWS Clean Rooms console.

**To receive query results**

1. Sign in to the AWS Management Console and open the [AWS Clean Rooms console](https://console.aws.amazon.com/cleanrooms/home) with your AWS account (if you haven't yet done so).

1. In the left navigation pane, choose **Collaborations**.

1. Choose the collaboration that has **Your member abilities** status of **Receive results**.

1. To receive the query results directly from AWS Clean Rooms, on the **Analysis** tab, under **Analyses**, select **All queries** from the dropdown, and then under the **Protected query ID** column, select the query.

1. On the **Query details** page, under **Results**, do one of the following:
   + **Copy** – Copy the results.
   + **Download** – Download the results. By default, the downloaded file's name is the corresponding `Query id` that was displayed when the query was run in AWS Clean Rooms.
   + **View in Amazon S3** – View the results in Amazon S3. The Amazon S3 console opens in a separate tab.

1. If you're using encrypted data, you can now [decrypt](glossary.md#glossary-decryption) the data tables.

   For more information, see [Decrypting data tables with the C3R encryption client](decrypt-data.md).