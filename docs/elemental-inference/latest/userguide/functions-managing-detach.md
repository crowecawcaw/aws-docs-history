

# Stopping and deleting a function

To stop a function without deleting it, either set the function output's `status` to `DISABLED`, or remove the output from the feed with `update-feed`. After the change takes effect, the function doesn't run for that output and doesn't invoke a model. Until then, runs can continue, along with any model invocations that they make. If you disable the output, this can include runs for further windows. A disabled output's stored results, including results from those runs, stay readable while the output remains on the feed, subject to normal retention. Before you remove an output, read the results that you need: `GetMetadata` can stop returning stored results by that name even while runs are still continuing. For more information, see [Reading function results](functions-metadata.md).

To delete the function itself, first release it from every feed that references it: remove its function output from the feed with `update-feed`, or delete the feed. A disabled function output still references the function. So does a feed that was disassociated: its status is `ARCHIVED`, it keeps its outputs, and it can't be updated, so delete it to release the function. When `get-function` shows an empty `references` list, call `delete-function`. In the following command, replace `{{function-id}}` with the ID of the function.

```
aws elementalinference delete-function \
  --region {{us-west-2}} \
  --id {{function-id}}
```

A delete request for a function that a feed still references fails with `ConflictException`, and the message reports how many feeds hold it.

In the console, **Rename** and **Delete** are unavailable while a function is referenced, and the tooltip explains why.