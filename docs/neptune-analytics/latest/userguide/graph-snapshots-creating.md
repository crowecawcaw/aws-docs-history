

# Creating a graph snapshot

**Note**  
Snapshots aren't supported for Neptune Graph Sessions. The tasks on this page apply to provisioned graphs.

 Creating a graph snapshot is a crucial step in managing and maintaining your data within the Neptune graph database. This process allows you to capture a point-in-time snapshot of your graph, which can be useful for various purposes such as backup, restoration, or analysis. The provided instructions outline the steps to create a graph snapshot using either the AWS Command Line Interface (CLI) or the AWS SDK, as well as the Neptune console. By following these steps, you can easily identify the graph you want to snapshot, provide a unique name for the snapshot, and initiate the creation process. 

------
#### [ CLI/SDK ]

**Find the id of your graph**

```bash
aws neptune-graph list-graphs
```

 This command will give you a list of your graphs. Find the graph id of the graph you want to take a snapshot of and write it down. 

 **Create a graph snapshot** 

```bash
aws neptune-graph create-graph-snapshot \
--graph-identifier <GRAPH_ID> \
--snapshot-name <SNAPSHOT_NAME>
```

 Parameters: 

1.  `graph-identifier` - The graph id you want to take the snapshot from. 

1.  `snapshot-name` - The name you want to use for your graph snapshot. 

------
#### [ Neptune Console ]

1.  Select the graph you want to take a snapshot of in **Analytics**, **Graphs**. 

1.  Choose **Actions**, and choose **Create snapshot**.   
![Image showing the selection process of creating a snapshot.](https://docs.aws.amazon.com/neptune-analytics/latest/userguide/images/snapshots/create-step-2.png)

1.  Give the snapshot a name and choose **Create Analytics Snapshot**.   
![Analytics snapshot name field with Tags section showing no tags and Add new tag button.](https://docs.aws.amazon.com/neptune-analytics/latest/userguide/images/snapshots/create-step-3.png)

------