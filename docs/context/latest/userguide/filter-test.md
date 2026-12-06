

# Test a filter before you ingest

 AWS Context doesn’t preview the items that a filter selects. Test a filter in a separate Agent Context first, because narrowing a filter later doesn’t remove data that is already in an Agent Context.

**To test a filter**

1. Create a test Agent Context, and add the connection with the filter that you want to test.

1. After AWS Context ingests the data, open the test Agent Context, and then choose the **Entities** tab. Search for an item that the filter should keep, and then for an item that the filter should exclude.

1. If the results match what you expect, use the same filter in your Agent Context.