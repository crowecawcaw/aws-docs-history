

# Viewing data lineage

You can view the lineage graph in the following places. All of them show the same graph for your account and Region.


| Where | Used by | Permission | 
| --- | --- | --- | 
| AWS Glue console | Working with Data Catalog tables | glue:GetLineageNode | 
| SageMaker AI Studio | Working in projects | glue:GetLineageNode | 
| Lineage APIs | Automation and custom tools | glue:GetLineageNode | 
| Lineage system table | SQL analysis and audits | Lake Formation SELECT on the table | 

## Working with the lineage graph
<a name="working-with-the-lineage-graph"></a>
+ **Nodes.** Datasets and jobs. Choose a node to see its details, such as the name, source identifier, schema, query text, and latest run.
+ **Edges.** Arrows from input datasets to jobs, and from jobs to output datasets.
+ **Expand.** Choose the arrow next to a node to load more upstream or downstream nodes.
+ **Column lineage.** Expand the columns on a dataset node and choose a column to highlight the columns it comes from and feeds.