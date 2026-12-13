

# Populating an existing ID mapping table

When you add new data to an ID namespace, use this workflow. If you turned on incremental processing when you [created the ID mapping table](create-id-mapping-table.md#create-id-mapping-table-rule-based), you can process only new, updated, or deleted records. You can process these records in either the Source or Target ID namespace. This approach avoids recreating the entire ID mapping table.

**To populate an existing ID mapping table**

1. Sign in to the AWS Management Console and open the AWS Clean Rooms console at [https://console.aws.amazon.com/cleanrooms/](https://console.aws.amazon.com/cleanrooms/).

1. In the left navigation pane, choose **Collaborations**.

1. Choose the collaboration.

1. Go to the **Entity resolution** tab. 

1. Under the **ID mapping tables** section, select an ID mapping table.

1. If you haven't turned on incremental processing for this ID mapping table, choose an ID mapping table.

1. Choose **Populate**.

1. If you have turned on incremental processing for this ID mapping table, choose **Populate with** and then choose one of the following:
   + **Incremental processing** – Processes only new, updated, or deleted records in either the Source or Target ID namespace.

      This option is recommended for frequent updates, daily runs, or real-time data synchronization.
   + **Batch processing** – Processes the entire ID mapping table.

      This option is recommended for initial setup, periodic full refreshes, or when significant changes occur in both Source and Target ID namespaces.
   + **Delete only processing** – Processes only deleted records from the Source ID namespace and updates the Target ID namespace accordingly.

      This option is recommended for quickly synchronizing removals.

The ID mapping workflow process begins. During this process, the ID mapping table is populated with transcoded IDs. The ID mapping workflow might take a few hours to process.

After the ID mapping table is successfully populated, you can [query the ID mapping table](query-id-mapping-tables.md) to join the `sourceId` with the `targetId`.