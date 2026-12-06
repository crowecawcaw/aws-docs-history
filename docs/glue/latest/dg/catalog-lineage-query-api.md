

# Querying lineage with the lineage APIs

Use the `GetLineageNode` API to read a lineage node and its immediate upstream and downstream neighbors. To read a larger part of the graph, call `GetLineageNode` for each neighbor.

## GetLineageNode
<a name="getlineagenode"></a>

### Request
<a name="getlineagenode-request"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
| Identifier | Yes | One of the following: an AWS Glue table ARN, a lineage node ID, a source identifier such as aws://glue/<account-id>/<database>/<table>, or another resource ARN such as a SageMaker AI training job ARN | 

### Response
<a name="getlineagenode-response"></a>


| Field | Description | 
| --- | --- | 
| Id | The node ID | 
| TypeName | JobLineageNode or DatasetLineageNode | 
| Name | The node name | 
| SourceIdentifier | The identifier of the resource the node represents | 
| Description | The description of the node. | 
| EventTimestamp | The time of the latest event that updated the node | 
| UpstreamNodes | The nodes that this node comes from | 
| DownstreamNodes | The nodes that consume this node | 
| FormsOutput | Node details, including the ColumnLineage form for dataset nodes | 

### Example
<a name="getlineagenode-example"></a>

```bash
aws glue get-lineage-node \
  --identifier arn:aws:glue:us-east-1:111122223333:table/analytics/daily_sales \
  --region us-east-1
```

## Walk the graph
<a name="walk-the-graph"></a>

The following Python example finds every upstream node of a table, up to a maximum depth.

```python
import boto3
from collections import deque

glue = boto3.client("glue", region_name="us-east-1")

def upstream(identifier, max_depth=5):
    seen, results = set(), []
    queue = deque([(identifier, 0)])
    while queue:
        node_id, depth = queue.popleft()
        node = glue.get_lineage_node(Identifier=node_id)
        if node["Id"] in seen:
            continue
        seen.add(node["Id"])
        results.append((depth, node["TypeName"], node.get("Name")))
        if depth < max_depth:
            for up in node.get("UpstreamNodes", []):
                queue.append((up["Id"], depth + 1))
    return results

for depth, kind, name in upstream("arn:aws:glue:us-east-1:111122223333:table/analytics/daily_sales"):
    print("  " * depth, kind, name)
```

To find downstream impact, use `DownstreamNodes` instead of `UpstreamNodes`.

## Tips
<a name="tips"></a>
+ Each call returns one hop, so a five-hop traversal can take many calls. Cache results and stop at the depth you need.
+ Use the lineage system table for account-wide questions, such as every job that wrote to a table in the last 30 days.