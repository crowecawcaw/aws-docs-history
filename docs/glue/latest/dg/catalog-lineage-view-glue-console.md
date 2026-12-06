

# Viewing lineage in the AWS Glue console

## To view lineage for a table
<a name="to-view-lineage-for-a-table"></a>

1. Open the AWS Glue console at [https://console.aws.amazon.com/glue/](https://console.aws.amazon.com/glue/).

1. In the navigation pane, under **Catalog explorer**, choose **Catalog** > **Database** > **Table** or **Asset**.

1. Choose the table.

1. Choose the **Lineage** tab.

The graph opens centered on the table, with its upstream jobs and datasets on the left and downstream jobs and datasets on the right.

![The lineage graph for a table in the AWS Glue console, centered on the table, with upstream jobs and datasets on the left and downstream jobs and datasets on the right.](https://docs.aws.amazon.com/glue/latest/dg/images/glue-console-lineage.png)


## To explore the graph
<a name="to-explore-the-graph"></a>
+ To load more nodes, choose the double arrow next to the leftmost or rightmost node.
+ To see details, choose a node. Dataset nodes show the name, source identifier, Amazon S3 location, and schema. Job nodes show the job name, platform, query text, and latest run.
+ To see column lineage, expand the columns on a dataset node and choose a column.

## Required permissions
<a name="required-permissions"></a>

The console user needs `glue:GetLineageNode`. To open tables from the graph, the user also needs Data Catalog permissions such as `glue:GetTable`.

A user with `glue:GetLineageNode` sees every node in the graph, including nodes for tables they can't open. See [Data lineage authorization and data access](catalog-lineage-authorization.md).