

# Deleting an intermediate table

You can remove an intermediate table from a collaboration by deleting it as the owner. Other collaboration actions can cause an intermediate table to reach an unusable state without deleting the resource (such as `DISALLOWED_BY_DATA_PROVIDER` or `BASE_TABLE_REMOVED`). In any of these deletion scenarios, AWS Clean Rooms deletes the stored data, and storage-based billing stops.

**Warning**  
Deleting an intermediate table permanently deletes the stored data in AWS Clean Rooms. You can't undo this action.

**To delete an intermediate table**

1. Open the AWS Clean Rooms console at [https://console.aws.amazon.com/cleanrooms](https://console.aws.amazon.com/cleanrooms/home).

1. In the left navigation pane, choose **Collaborations**.

1. Choose the collaboration, and then choose the **Tables** tab.

1. Choose the intermediate table that you want to delete.

1. Choose **Delete**.

1. To confirm deletion, choose **Delete**.

## Other deletion triggers
<a name="delete-intermediate-table-other-triggers"></a>

In addition to explicit owner deletion, an intermediate table can become unusable through the following triggers. These triggers delete the corresponding stored data in AWS Clean Rooms from the intermediate table.

### Data provider disallowing
<a name="delete-intermediate-table-data-provider-disallowing"></a>

A data provider can disallow a specific intermediate table that references their base table. This deletes the corresponding stored data in AWS Clean Rooms from the intermediate table. AWS Clean Rooms changes the intermediate table status to `DISALLOWED_BY_DATA_PROVIDER`. The data provider can optionally cascade the disallow action to descendant intermediate tables by using the `includeDescendants` flag. This flag deletes the corresponding data stored in AWS Clean Rooms from descendant tables.

### Cascading behavior
<a name="delete-intermediate-table-cascading-behavior"></a>

When base tables (configured table associations or ID mapping tables) are removed from a collaboration, dependent intermediate tables become unusable with a status of `BASE_TABLE_REMOVED`. The corresponding data stored in AWS Clean Rooms is deleted from the dependent intermediate tables. The owner must call `DeleteIntermediateTable` to remove the resource.