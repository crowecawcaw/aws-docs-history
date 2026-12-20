

# Multi-Region cluster topologies

Aurora DSQL supports two multi-Region cluster topologies. You choose a topology when you create a multi-Region cluster. In both topologies, each peer AWS Region has its own cluster, a Regional endpoint, and a full copy of your data. The following table compares the two topologies.


| Topology | Peer Regions | Witness Region | Regional endpoints | `witnessRegion` value in `GetCluster` | 
| --- | --- | --- | --- | --- | 
| Two peer Regions and a witness Region | Two | One | One in each peer Region | Present | 
| Three peer Regions | Three | None | One in each peer Region | Absent | 

Witness Regions store encrypted transaction log, don't store encryption keys, have no managed endpoints, and don't make data accessible to users.

You choose a cluster's topology when you create it, and it stays fixed for the entire lifecycle of the cluster.