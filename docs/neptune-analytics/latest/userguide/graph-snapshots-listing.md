

# Listing existing graph snapshots

**Note**  
Snapshots aren't supported for Neptune Graph Sessions. The tasks on this page apply to provisioned graphs.

 The following information outlines the various methods and commands for managing graph snapshots in the Amazon Neptune database service. It covers the steps to list all existing graph snapshots, as well as how to retrieve details of a specific snapshot. The information also explains the different status states that a graph snapshot can have, such as "CREATING," "AVAILABLE," "FAILED," and "DELETING." 

------
#### [ CLI/SDK ]

**List all graph snapshots**

```bash
aws neptune-graph list-graph-snapshots
```

**Look up a single graph snapshot**

```bash
aws neptune-graph get-graph-snapshot \
--snapshot-identifier <SNAPSHOT_ID>
```

Status:
+  CREATING: The snapshot is currently being created. 
+  AVAILABLE: The snapshot is available and can be restored from. 
+  FAILED: The snapshot failed to create. 
+  DELETING: The snapshot is currently being deleted. 

------
#### [ Neptune Console ]

 You can view your snapshots by expanding **Analytics** and choosing **Snapshots**. 

![Expanded Analytics menu showing Graphs, Snapshots, and Import tasks options.](https://docs.aws.amazon.com/neptune-analytics/latest/userguide/images/snapshots/listing-via-console.png)


------